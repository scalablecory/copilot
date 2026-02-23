# C# Performance: Async, Threading & I/O Patterns

> Part of the [csharp-optimization](../SKILL.md) skill. Covers async optimization, FileStream/I/O, Lock, IThreadPoolWorkItem, Channels, SocketsHttpHandler, and automatic runtime improvements.

## Async Optimization

```csharp
// Return Task.CompletedTask or ValueTask for sync-completing methods
public ValueTask ProcessAsync()
{
    if (TryFastPath()) return ValueTask.CompletedTask;
    return ProcessSlowAsync();
}

// Avoid async state machine when not awaiting
public Task<int> GetAsync()
{
    if (_cache.TryGet(out var val)) return Task.FromResult(val);
    return GetSlowAsync(); // Only allocate state machine on slow path
}

// ConfigureAwait(false) in library code
await stream.ReadAsync(buffer).ConfigureAwait(false);
```

**PoolingAsyncValueTaskMethodBuilder (.NET 6+)** — Pool async state machines to eliminate allocations:

```csharp
using System.Runtime.CompilerServices;
using System.Threading.Tasks;

// Opt-in per method: pools and reuses the state machine object
[AsyncMethodBuilder(typeof(PoolingAsyncValueTaskMethodBuilder<>))]
public async ValueTask<int> ReadAsync(Memory<byte> buffer)
{
    // State machine object is rented from pool, not allocated
    var count = await _stream.ReadAsync(buffer);
    return count;
}

// Use only when:
// 1. Method frequently completes asynchronously
// 2. Benchmarks show allocation reduction helps throughput
// 3. ValueTask is consumed exactly once (no multi-await)
// Warning: Pooled objects in Gen2 can slow GC via write barriers
```

**Task.WaitAsync (.NET 6+)** — Timeout and cancellation without extra allocations:

```csharp
// Replaces manual CancellationTokenSource + Task.Delay patterns
Task result = await longRunningTask.WaitAsync(TimeSpan.FromSeconds(30));
Task result = await longRunningTask.WaitAsync(cancellationToken);
```

**CancellationTokenSource.TryReset (.NET 6+)** — Reuse CTS instances:

```csharp
// Avoid allocating a new CTS per operation (e.g., per request in a server)
private CancellationTokenSource _cts = new();

public void StartNewRequest()
{
    if (!_cts.TryReset())
    {
        _cts.Dispose();
        _cts = new CancellationTokenSource();
    }
    // Use _cts.Token for the new request
}
```

## FileStream and I/O Optimization (.NET 6+)

```csharp
// FileStream was entirely rewritten in .NET 6
// Async I/O is now truly async (no hidden sync-over-async)
// Use async APIs for scalability:
await using var fs = new FileStream(path, FileMode.Open, FileAccess.Read,
    FileShare.Read, bufferSize: 4096, useAsync: true);
await fs.ReadAsync(buffer);

// Use RandomAccess for concurrent file I/O without FileStream overhead
using SafeFileHandle handle = File.OpenHandle(path, FileMode.Open, FileAccess.Read);
int bytesRead = RandomAccess.Read(handle, buffer, fileOffset: 0);
// Supports parallel reads/writes on the same handle

// Use File.OpenHandle + RandomAccess instead of FileStream when:
// - You don't need Stream interface
// - You want concurrent reads/writes at different offsets
// - You want minimal overhead
```

## System.Threading.Lock (.NET 9+)

Lighter-weight synchronization:

```csharp
// New Lock type — smaller and faster than lock(object)
private readonly Lock _lock = new();

public void Update()
{
    lock (_lock) // Uses Lock.EnterScope() — optimized by JIT
    {
        // Critical section
    }
}
// Avoids Monitor overhead; JIT recognizes Lock type and emits optimal code
```

## IThreadPoolWorkItem and Zero-Allocation Threading (.NET Core 3.0+)

**IThreadPoolWorkItem** — Public interface for reusable, zero-allocation thread pool work items. The runtime uses this internally across Channels, Sockets, Pipelines, and async/await:

```csharp
// Implement IThreadPoolWorkItem for zero-alloc work items
public sealed class ReusableWorkItem : IThreadPoolWorkItem
{
    private Action<object?>? _callback;
    private object? _state;

    public void Initialize(Action<object?> callback, object? state)
    {
        _callback = callback;
        _state = state;
    }

    public void Execute()
    {
        var cb = _callback;
        var s = _state;
        _callback = null;
        _state = null;
        cb!(s);
    }
}

// Queue directly — no Task/delegate allocation
var item = objectPool.Get();
item.Initialize(ProcessData, context);
ThreadPool.UnsafeQueueUserWorkItem(item, preferLocal: false);
```

**Channels zero-allocation** — `Channel<T>` implements both `IValueTaskSource` and `IThreadPoolWorkItem` on the same object, enabling zero-allocation async read/write:

```csharp
var channel = Channel.CreateUnbounded<int>();
channel.Writer.TryWrite(42);                    // Zero allocation when capacity available
int value = await channel.Reader.ReadAsync();     // Zero allocation steady-state
```

**CancellationToken.UnsafeRegister** — Skips `ExecutionContext` flow for internal/perf-sensitive callbacks (avoids capturing context when not needed).

> For additional automatic runtime improvements in .NET Core 3.0 (timer partitioning, Thread.CurrentThread ThreadStatic, SemaphoreSlim async mixing, and more), see [.NET Core 3.0 patterns](./netcore3-patterns.md).

## SocketsHttpHandler (.NET Core 2.1+)

**SocketsHttpHandler** — Completely new managed `HttpClient` implementation replacing WinHTTP (Windows) and libcurl (Unix):

```csharp
// .NET Core 2.1: 12.7x throughput improvement for concurrent HTTPS (Windows)
// Consistent cross-platform behavior, huge GC reduction
var handler = new SocketsHttpHandler
{
    PooledConnectionLifetime = TimeSpan.FromMinutes(5),
    MaxConnectionsPerServer = 100
};
var client = new HttpClient(handler);

// Enabled by: Socket Unix overhaul (2x throughput),
// SslStream allocation reduction + Unix scalability fix,
// managed implementation fully optimizable by JIT
```

## Automatic Runtime Improvements (.NET Core 2.0–3.0)

The following runtime versions include significant **free performance improvements** that benefit existing code without any code changes — simply upgrading the target framework unlocks them:

- **[.NET Core 2.0](./netcore20-patterns.md)**: ConcurrentQueue/ConcurrentBag rewrites (zero GC), LINQ operator rewrites (Concat ~30x, ToArray ~6x), Lazy\<T\> ~5x, SocketAsyncEventArgs sync completion (~3.6x), DeflateStream/SHA256 native (~2–4x), String/DateTime/Enum.Parse improvements, SpinLock fast-fail ~6x
- **[.NET Core 2.1](./netcore21-patterns.md)**: Async 4→1 allocation consolidation (~50% fewer allocations), EqualityComparer\<T\>.Default devirtualization (~2.5x Dictionary), Enum.HasFlag JIT intrinsic (~50x, zero allocation), boxing elimination for interface dispatch, CancellationTokenSource rewrite (~2x), String.Equals/IndexOf vectorization, managed numeric formatting (~2x Int32.ToString)
- **[.NET Core 3.0](./netcore3-patterns.md)**: Timer partitioning (99% lock contention reduction), Thread.CurrentThread ThreadStatic, SemaphoreSlim async mixing, struct copy elimination, span vectorization (IndexOfAny AVX2/SSE2), socket async zero-alloc (Unix), Pipelines ArrayPool direct, vfork on Unix

## See Also

- [.NET 6 patterns](./net6-patterns.md) — FileStream rewrite, PoolingAsyncValueTaskMethodBuilder
- [.NET 9 patterns](./net9-patterns.md) — Lock class
- [.NET Core 3.0 patterns](./netcore3-patterns.md) — IThreadPoolWorkItem, Channels, Timer partitioning
- [.NET Core 2.1 patterns](./netcore21-patterns.md) — Async 4→1 alloc, SocketsHttpHandler
- [.NET Core 2.0 patterns](./netcore20-patterns.md) — ConcurrentQueue/ConcurrentBag rewrites, LINQ rewrites
