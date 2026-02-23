# .NET Core 3.0 Performance Patterns Reference

Distilled from Stephen Toub's [Performance Improvements in .NET Core 3.0](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-core-3-0/) blog post. These are the foundational optimizations that later .NET versions built upon.

---

## 1. Span and Memory Improvements

### Memory\<T\>.Span Optimization

.NET Core 3.0 removed a branch from `Memory<T>.Span` by using `Unsafe.As` to cast the internal `_object` field, relying on GC's ability to handle interior pointers into non-array objects:

```csharp
// .NET Core 2.1: Branch per access — checked if _object was array or MemoryManager
public Span<T> Span
{
    get
    {
        if (_object is T[] array)
            return new Span<T>(array, _index, _length);
        else if (_object is MemoryManager<T> manager)
            return manager.GetSpan().Slice(_index, _length);
        // ... more branches
    }
}

// .NET Core 3.0: Branchless — unified via Unsafe.As and pinning
// Result: Fewer branches, better JIT codegen for hot paths
```

### GetPinnableReference Inlining

`Span<T>.GetPinnableReference` was changed from a conditional (return `ref _pointer` or `ref Unsafe.AsRef<T>(null)`) to always return `ref MemoryMarshal.GetReference(span)`. The JIT inlines the fast path, avoiding null-ref branching on every `fixed` statement.

### SequenceCompareTo Vectorization

`Span<byte>.SequenceCompareTo` gained AVX2 (32 bytes at a time) and SSE2 (16 bytes at a time) fast paths — massive speedup for large span comparisons used throughout networking and I/O.

### IndexOfAny Vectorization

`IndexOfAny` for `byte` was vectorized first, then extended to `char` and other same-size primitives. The runtime detects hardware support and dispatches to SIMD-optimized paths automatically:

```csharp
// All of these benefit from .NET Core 3.0 vectorization:
ReadOnlySpan<byte> data = ...;
int pos = data.IndexOfAny((byte)',', (byte)';', (byte)' ');

ReadOnlySpan<char> text = ...;
int charPos = text.IndexOfAny(',', ';', ' ');
```

### ToUpperInvariant/ToLowerInvariant Vectorization

`ToUpperInvariant` and `ToLowerInvariant` for ASCII ranges gained vectorized implementations, processing multiple characters per SIMD instruction. This benefits all case-insensitive comparison and normalization paths.

### Trim Optimization

`Span<char>.Trim()` was optimized to avoid allocating trimmed substrings, processing the span in-place.

---

## 2. Array and String Optimizations

### Array.Reverse via ref Locals

`Array.Reverse` was rewritten using C# 7.2/7.3 `ref` locals for direct element swapping instead of boxing/unboxing through `object`:

```csharp
// Conceptual improvement in .NET Core 3.0:
// Instead of: object temp = array[i]; array[i] = array[j]; array[j] = temp;
// Now uses: ref T left = ref array[i]; ref T right = ref array[j]; swap via refs
// Result: No boxing for value types, better locality
```

### Array.Clear Alignment Fix

A bug fix for buffer alignment in `Array.Clear` yielded up to 2x throughput improvement for clearing large arrays.

### Array/String IndexOf Vectorization

`Array.IndexOf<byte>`, `Array.IndexOf<char>`, and `String.IndexOf(char)` gained vectorized implementations, scanning 16-32 elements per iteration:

```csharp
// These all benefit from SIMD acceleration in .NET Core 3.0:
int bytePos = Array.IndexOf(byteArray, targetByte);
int charPos = Array.IndexOf(charArray, targetChar);
int strPos = someString.IndexOf('x'); // Vectorized for ordinal search
```

### String.IndexOf Ordinal — Allocation Removal

`String.IndexOf(string, StringComparison.Ordinal)` was changed to avoid allocating a `CompareInfo` object on every call. Combined with vectorization, ordinal string searches became dramatically faster.

### String.GetHashCode OrdinalIgnoreCase

The case-insensitive hash code computation was optimized with vectorized case folding and better loop structure, improving dictionary lookups with `StringComparer.OrdinalIgnoreCase`.

### String.Equals OrdinalIgnoreCase Vectorization

`String.Equals(string, StringComparison.OrdinalIgnoreCase)` was vectorized to compare 2 characters at a time with bitwise case folding:

```csharp
// .NET Core 3.0: Compares pairs of chars simultaneously
// Uses (c | 0x20) trick to fold case without branching
// ~2x faster for long case-insensitive string comparisons
bool eq = string.Equals(a, b, StringComparison.OrdinalIgnoreCase);
```

### ReadOnlySpan\<byte\> Metadata Blob Pattern

C# 7.3 + .NET Core 3.0 enabled the compiler to store `ReadOnlySpan<byte>` initialized from `new byte[] { ... }` directly in the PE metadata section — zero allocation, zero copy:

```csharp
// Stored in PE data section, not heap-allocated — zero GC pressure
private static ReadOnlySpan<byte> HexChars => new byte[]
{
    (byte)'0', (byte)'1', (byte)'2', (byte)'3',
    (byte)'4', (byte)'5', (byte)'6', (byte)'7',
    (byte)'8', (byte)'9', (byte)'a', (byte)'b',
    (byte)'c', (byte)'d', (byte)'e', (byte)'f'
};

// Use as a lookup table — zero allocation per access
char HexChar(int nibble) => (char)HexChars[nibble & 0xF];
```

### StringBuilder Removal Pattern

.NET Core 3.0 systematically removed `StringBuilder` from many internal APIs, replacing with `string.Create`, `Span<char>`, or format-specific optimizations:

```csharp
// Before (.NET Core 2.1): StringBuilder-based
public override string ToString()
{
    var sb = new StringBuilder();
    sb.Append(part1);
    sb.Append(separator);
    sb.Append(part2);
    return sb.ToString(); // Allocates StringBuilder + internal char[] + final string
}

// After (.NET Core 3.0): string.Create or Span<char>
public override string ToString()
{
    return string.Create(part1.Length + 1 + part2.Length, (part1, part2), (span, state) =>
    {
        state.part1.AsSpan().CopyTo(span);
        span[state.part1.Length] = separator;
        state.part2.AsSpan().CopyTo(span.Slice(state.part1.Length + 1));
    }); // Single allocation — the final string
}
```

Applied to: `Dns.GetHostName`, `PhysicalAddress.ToString`, `X509Certificate.ToString`, Hebrew date formatting, and many more.

### String.Concat ReadOnlySpan\<char\> Overloads

New `String.Concat(ReadOnlySpan<char>, ...)` overloads avoid `Substring` allocations:

```csharp
// Before: Substring allocations
string result = part1.Substring(0, 5) + separator + part2.Substring(2);

// After: ReadOnlySpan<char> concat — zero intermediate allocations
string result = string.Concat(
    part1.AsSpan(0, 5),
    separator.AsSpan(),
    part2.AsSpan(2));
```

Used in `Uri.DnsSafeHost`, `Path.ChangeExtension`, and throughout the BCL.

### Encoding Overhaul (UTF-8 / ASCII)

`UTF8Encoding` and `ASCIIEncoding` were substantially rewritten for .NET Core 3.0:
- Custom managed `GetBytes`/`GetChars`/`GetByteCount`/`GetCharCount` implementations replacing natively-dispatched helpers
- Vectorized ASCII detection and conversion paths
- Better buffer management avoiding unnecessary allocations

---

## 3. Parsing and Formatting Optimizations

### Integer Parsing Fast Paths

`Int32.Parse`, `Int64.Parse`, `UInt32.Parse`, `UInt64.Parse`, and `Byte.Parse` gained fast paths for common cases (no leading whitespace, no sign for unsigned types, no overflow):

```csharp
// .NET Core 3.0: Fast path avoids culture lookup and extensive validation
// for simple numeric strings like "12345"
int value = int.Parse("12345"); // ~30% faster for simple cases

// Hex parsing also optimized
int hex = int.Parse("FF", NumberStyles.HexNumber); // Dedicated hex fast path
```

### Decimal Managed Implementation

`System.Decimal` arithmetic moved from native C++ code to fully managed C# in .NET Core 3.0. This enables JIT optimization, inlining, and avoids native interop overhead:

```csharp
// .NET Core 2.1: Decimal.Add → P/Invoke to native VarDecAdd
// .NET Core 3.0: Fully managed implementation — JIT can optimize
decimal result = a + b; // No native call overhead
```

### Decimal Formatting Optimization

`Decimal.ToString()` was optimized with buffer reuse and reduced allocation, yielding significant throughput improvements for financial/numeric formatting.

### Single-Digit String Cache

The formatter caches strings `"0"` through `"9"` so formatting single-digit integers returns a cached instance:

```csharp
// .NET Core 3.0: Returns cached string, zero allocation
string s = 5.ToString(); // Returns cached "5" — no allocation
string z = 0.ToString(); // Returns cached "0" — no allocation

// Applies to Int32, Int64, UInt32, etc. for values 0-9
```

### Enum.Parse and Enum.ToString Optimization

`Enum.Parse`/`TryParse` gained faster lookup. `Enum.ToString()` for `[Flags]` enums was optimized to avoid intermediate `StringBuilder` allocations:

```csharp
// .NET Core 3.0: Faster Flags ToString — uses string.Create instead of StringBuilder
[Flags]
enum Perms { Read = 1, Write = 2, Execute = 4 }
string s = (Perms.Read | Perms.Write).ToString(); // "Read, Write" — less allocation
```

### DateTime Roundtrip Format Parsing

Parsing `DateTime` with `"o"` (roundtrip) and `"r"` (RFC 1123) specifiers was significantly optimized — dedicated parsers instead of the general-purpose path:

```csharp
// .NET Core 3.0: Dedicated fast parser for roundtrip format
DateTime dt = DateTime.ParseExact(
    "2023-09-01T12:00:00.0000000Z",
    "o", CultureInfo.InvariantCulture); // ~2-3x faster

// RFC 1123 format also optimized
DateTime rfc = DateTime.ParseExact(
    "Fri, 01 Sep 2023 12:00:00 GMT",
    "r", CultureInfo.InvariantCulture);
```

### DateTime Default Formatting

`DateTime.ToString()` with default format was optimized to use `Span<char>` internally instead of `StringBuilder`.

### TimeSpan Formatting

`TimeSpan.ToString()` with standard format specifiers gained optimized paths avoiding `StringBuilder`.

### Guid Parsing and Formatting Vectorization

`Guid.ToString()` in the default `"D"` format gained a vectorized implementation, and `Guid.Parse` was optimized:

```csharp
// .NET Core 3.0: Vectorized Guid formatting
Guid g = Guid.NewGuid();
string s = g.ToString(); // Vectorized hex conversion
string d = g.ToString("D"); // "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

---

## 4. Regular Expressions Improvements

### ref struct Builder

The regex engine's internal string builder was replaced with a `ref struct` builder that uses `Span<char>` and `stackalloc`, eliminating `StringBuilder` caching and allocation:

```csharp
// Internal to Regex — benefits all regex operations
// Before: StringBuilder cached per-thread, lock contention on cache
// After: ref struct with Span<char>, stack-allocated for small matches
// Result: Less lock contention, fewer allocations, better cache locality
```

### Span-Based Regex Operations

More regex internal operations moved to `Span<char>`-based processing, reducing substring allocations during match evaluation.

### Compiled Regex Culture Access Elimination

`Regex` with `RegexOptions.IgnoreCase | RegexOptions.Compiled` previously accessed `Thread.CurrentThread.CurrentCulture` on every match to determine case-folding rules. .NET Core 3.0 caches the culture at construction time:

```csharp
// .NET Core 2.1: Every compiled regex match accessed thread-local culture
// .NET Core 3.0: Culture captured at Regex construction, no per-match lookup
var regex = new Regex("pattern", RegexOptions.IgnoreCase | RegexOptions.Compiled);
// Subsequent IsMatch/Match calls no longer touch CurrentCulture
```

---

## 5. Threading and Synchronization

### IThreadPoolWorkItem Interface

.NET Core 3.0 made `IThreadPoolWorkItem` public, enabling zero-allocation thread pool work items by reusing objects:

```csharp
// Implement IThreadPoolWorkItem for reusable, zero-alloc work items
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
        var callback = _callback;
        var state = _state;
        _callback = null;
        _state = null;
        callback!(state);
    }
}

// Queue directly — no Task/delegate allocation
var workItem = pool.Get(); // rent from object pool
workItem.Initialize(ProcessData, context);
ThreadPool.UnsafeQueueUserWorkItem(workItem, preferLocal: false);
```

The runtime used this internally across Channels, Sockets (Unix), Pipelines, and the async state machine.

### Channels Zero-Allocation Pattern

`System.Threading.Channels` was redesigned to implement both `IValueTaskSource` and `IThreadPoolWorkItem` on the same object, enabling zero-allocation async read/write:

```csharp
// .NET Core 3.0: Channel<T> read/write operations allocate nothing
// when the channel is already in the desired state
var channel = Channel.CreateUnbounded<int>();

// Write doesn't allocate when channel has capacity
channel.Writer.TryWrite(42); // Zero allocation

// Async read reuses internal objects via IValueTaskSource + IThreadPoolWorkItem
int value = await channel.Reader.ReadAsync(); // Zero allocation steady-state
```

### Async State Machine IThreadPoolWorkItem

The async state machine's `AsyncTaskMethodBuilder` box implements `IThreadPoolWorkItem`, eliminating a `Task` allocation for the continuation:

```csharp
// .NET Core 2.1: await on incomplete Task allocated a MoveNextRunner
// .NET Core 3.0: State machine box IS the work item — no extra allocation

// This benefits ALL async/await code automatically:
async Task DoWorkAsync()
{
    await Task.Yield(); // .NET Core 3.0: Zero extra allocation for continuation
    await SomeOperationAsync(); // Continuation queued via IThreadPoolWorkItem
}
```

### Task.Yield Zero Allocation

`Task.Yield` was redesigned to avoid allocating a `Task` for the continuation by using the state machine box's `IThreadPoolWorkItem` implementation and fixing a race condition in the `YieldAwaitable`.

### Timer Partitioning

`System.Threading.Timer` was redesigned with partitioned near/far timer lists, reducing lock contention by 99% under high-timer-count workloads:

```csharp
// .NET Core 2.1: Single global queue — all timers contend on one lock
// .NET Core 3.0: Partitioned into near-list and far-list
// Near timers (firing within ~333ms) in active list
// Far timers in a separate list, promoted to near when threshold crossed
// Result: 99% reduction in lock contention for timer-heavy workloads

// Pattern: Timer-heavy code (HTTP connection timeouts, retry policies)
// benefits automatically — no code changes needed
using var timer = new Timer(callback, state, dueTime, period);
```

### Task.Delay Size Reduction

`Task.Delay` internals were reduced by 24 bytes per instance through `TimerQueueTimer` implementing `IThreadPoolWorkItem` directly and inlining the callback.

### CancellationTokenSource Timer Optimization

`CancellationTokenSource` with a timeout of `0` (immediate cancellation) gained a fast path that avoids creating a timer entirely:

```csharp
// .NET Core 3.0: Immediate cancellation — no timer allocated
var cts = new CancellationTokenSource(TimeSpan.Zero);
// Immediately canceled, no background timer needed
```

### Thread.CurrentThread ThreadStatic

`Thread.CurrentThread` was changed from a native call (`[MethodImpl(MethodImplOptions.InternalCall)]`) to a `[ThreadStatic]` field read:

```csharp
// .NET Core 2.1: Thread.CurrentThread → native interop call (GetCurrentThread)
// .NET Core 3.0: Thread.CurrentThread → read [ThreadStatic] field
// Result: Much faster access (single field read vs. native call)
Thread current = Thread.CurrentThread; // Now a simple field read
```

### Docker CPU Limit Compliance

.NET Core 3.0 improved thread pool and GC to respect Docker/container CPU limits, scaling thread count and GC resources appropriately for constrained environments.

### SemaphoreSlim Sync + Async Mixing

`SemaphoreSlim` was optimized for workloads that mix synchronous `Wait()` and asynchronous `WaitAsync()` calls, reducing lock contention and improving throughput in hybrid scenarios.

---

## 6. Collections Optimizations

### ConcurrentDictionary.IsEmpty Lock-Free Fast Path

`ConcurrentDictionary.IsEmpty` was changed from acquiring all segment locks to a lock-free `Count == 0` check:

```csharp
// .NET Core 2.1: IsEmpty acquired all locks to ensure consistency
// .NET Core 3.0: Lock-free fast path — checks count without locking
var dict = new ConcurrentDictionary<string, int>();
if (dict.IsEmpty) { /* lock-free check */ }
```

### ConcurrentQueue.Count Fix

`ConcurrentQueue<T>.Count` no longer "freezes" segments to get an accurate count, eliminating severe performance degradation when `Count` is called frequently:

```csharp
// .NET Core 2.1: Count froze all segments — O(n) pause
// .NET Core 3.0: Lock-free count that doesn't block producers/consumers
var queue = new ConcurrentQueue<int>();
int count = queue.Count; // No segment freezing, no blocking
```

### ImmutableDictionary Lookup Optimization

`ImmutableDictionary<TKey, TValue>` lookup was rewritten from recursive tree traversal to iterative, with the inner `HashBucket` scan made inlinable:

```csharp
// .NET Core 2.1: Recursive AVL tree traversal — not inlinable
// .NET Core 3.0: Iterative traversal + inlinable HashBucket.TryGetValue
var dict = ImmutableDictionary.CreateRange(items);
dict.TryGetValue(key, out var value); // ~30% faster lookups
```

### BitArray Vectorization

`BitArray` construction, `Get`, and `Set` were optimized. Bulk operations (`Or`, `And`, `Xor`, `Not`) gained vectorized implementations processing 32 elements at a time using hardware SIMD:

```csharp
// .NET Core 3.0: Vectorized bulk operations
var bits1 = new BitArray(10000);
var bits2 = new BitArray(10000);

// Or/And/Xor/Not use SIMD — process 128-256 bits per instruction
bits1.Or(bits2);   // Vectorized
bits1.And(bits2);  // Vectorized
bits1.Xor(bits2);  // Vectorized
bits1.Not();       // Vectorized
```

### SortedSet.GetViewBetween Optimization

`SortedSet<T>.GetViewBetween` was optimized with node-count tracking, improving subset operations.

### Enum Comparer Overhaul

`EqualityComparer<T>` and `Comparer<T>` for enum types were overhauled using CoreRT's approach — eliminating boxing and virtual dispatch for enum comparisons:

```csharp
// .NET Core 2.1: EqualityComparer<MyEnum>.Default used boxing internally
// .NET Core 3.0: Specialized comparer — no boxing, direct integer comparison
var dict = new Dictionary<MyEnum, string>(); // Uses optimized enum comparer
dict[MyEnum.Value] = "test"; // No boxing on lookup
```

---

## 7. Networking Optimizations

### HttpClient Large-Response Buffer Sizing

`HttpClient.GetStringAsync` / `GetByteArrayAsync` for large responses gained smarter initial buffer sizing based on `Content-Length`, avoiding repeated array resizing.

### SslStream Handshake Allocation Reduction

`SslStream` TLS handshake was optimized to reduce allocations during the negotiation phase — important for HTTPS-heavy workloads.

### Socket Async Unix Zero-Allocation

On Unix, every asynchronous socket operation (send, receive, connect, accept) allocated a `SocketAsyncEventArgs` wrapper. .NET Core 3.0 made `SocketAsyncContext` implement `IThreadPoolWorkItem`, eliminating per-operation allocations:

```csharp
// .NET Core 2.1 Unix: Each async socket op → 1 allocation
// .NET Core 3.0 Unix: SocketAsyncContext is IThreadPoolWorkItem → 0 allocations

// All async socket operations benefit automatically:
int bytesRead = await socket.ReceiveAsync(buffer, SocketFlags.None);
await socket.SendAsync(data, SocketFlags.None);
// Zero steady-state allocation per operation on Unix
```

### Dns.GetHostName StringBuilder Removal

`Dns.GetHostName()` replaced `StringBuilder`-based marshaling with `stackalloc` + direct string creation.

### IPAddress.HostToNetworkOrder BSWAP Intrinsic

`IPAddress.HostToNetworkOrder` was redirected to `BinaryPrimitives.ReverseEndianness`, which the JIT recognizes and emits as a single `BSWAP` instruction:

```csharp
// .NET Core 3.0: Single BSWAP instruction instead of manual byte swapping
int networkOrder = IPAddress.HostToNetworkOrder(hostValue);
// JIT: bswap eax

// Prefer BinaryPrimitives directly for new code:
int reversed = BinaryPrimitives.ReverseEndianness(value);
// JIT: bswap eax — same single instruction
```

---

## 8. System.IO Optimizations

### zlib-Intel Update

.NET Core 3.0 shipped zlib-intel 1.2.11, a performance-optimized fork of zlib that uses SSE4.2 CRC32 instructions and PCLMULQDQ for faster compression/decompression.

### DeflateStream.CopyTo Optimization

`DeflateStream` gained a virtual `CopyTo` override that avoids the base `Stream.CopyTo` overhead.

### BrotliStream Buffer Pooling

`BrotliStream` gained:
- `ArrayPool<byte>` buffer pooling instead of `new byte[]` allocations
- Virtual `ReadByte()`/`WriteByte()` overrides to avoid single-byte buffer allocation

```csharp
// .NET Core 3.0: BrotliStream uses pooled buffers
await using var brotli = new BrotliStream(responseStream, CompressionMode.Decompress);
await brotli.CopyToAsync(outputStream); // Uses pooled internal buffers
```

### StreamWriter Optimization

`StreamWriter.Write(string)` for formatted output was optimized with span-based formatting to avoid intermediate allocations.

### BinaryReader MemoryStream Specialization

`BinaryReader` gained a fast path when the underlying stream is `MemoryStream`, reading directly from the internal buffer instead of going through the `Stream.Read` virtual dispatch:

```csharp
// .NET Core 3.0: BinaryReader detects MemoryStream and reads internal buffer directly
using var ms = new MemoryStream(data);
using var reader = new BinaryReader(ms);
int value = reader.ReadInt32(); // Direct buffer access, no virtual Read call
```

### StringWriter StringBuilder Overrides

`StringWriter` gained virtual overrides for `Write(ReadOnlySpan<char>)` and related methods, avoiding character-by-character appending.

### System.IO.Pipelines Improvements

Pipelines gained multiple optimizations:
1. **MemoryPool bypass** — Default `Pipe` instances use `ArrayPool<byte>` directly instead of going through `MemoryPool<byte>`, removing an indirection layer
2. **IThreadPoolWorkItem** — Continuation scheduling uses zero-alloc work items
3. **Default buffer tuning** — Default segment sizes tuned for common HTTP/networking patterns

```csharp
// .NET Core 3.0: Pipelines are faster out of the box
var pipe = new Pipe(); // Uses ArrayPool directly, not MemoryPool wrapper
// Continuation callbacks queued via IThreadPoolWorkItem — zero alloc
```

---

## 9. System.Console and System.Diagnostics

### Console Unix Cursor Position Caching

On Unix, `Console.CursorLeft`/`CursorTop` previously sent ANSI escape sequences and waited for terminal response on EVERY read. .NET Core 3.0 caches the cursor position and tracks it through write operations:

```csharp
// .NET Core 2.1 Unix: 1000 reads of CursorLeft → 18 seconds (terminal roundtrip each time)
// .NET Core 3.0 Unix: 1000 reads of CursorLeft → 0.06 seconds (cached)
int col = Console.CursorLeft; // Cached value, no terminal roundtrip
```

### Console Buffer Size Increase

Standard input buffer was increased from 256 to 4096 characters, reducing per-char overhead for bulk input operations.

### Process.Start vfork on Unix

`Process.Start` on Unix switched from `fork()` to `vfork()`, avoiding the cost of copying the parent process's entire virtual page table:

```csharp
// .NET Core 2.1 Unix: fork() copies parent's virtual memory page table
// .NET Core 3.0 Unix: vfork() shares parent's memory until exec()
// Result: Much faster Process.Start on Unix systems with large processes
var process = Process.Start("myapp", "--arg"); // Uses vfork on Unix
```

---

## 10. LINQ Optimizations

### TakeLast IPartition Integration

`TakeLast()` was integrated with the `IPartition<T>` interface, enabling optimized paths when the source supports direct skipping (e.g., arrays, lists):

```csharp
// .NET Core 3.0: TakeLast on arrays/lists uses direct index access
int[] data = Enumerable.Range(0, 1000).ToArray();
var last10 = data.TakeLast(10).ToArray(); // Direct array copy, no queue buffering
```

### Range.Select Optimization

`Enumerable.Range(0, n).Select(f)` was optimized to use direct loop iteration instead of creating intermediate `RangeIterator` + `SelectEnumerableIterator` objects.

### Empty\<T\> Better Composition

`Enumerable.Empty<T>()` composition with other LINQ operators was optimized to short-circuit (e.g., `Empty<T>().Concat(source)` returns `source` directly).

---

## 11. Interop Optimizations

### SafeHandle Managed Implementation

`SafeHandle.DangerousAddRef`, `DangerousRelease`, and `DangerousGetHandle` were moved from native `InternalCall` methods to fully managed C# implementations:

```csharp
// .NET Core 2.1: SafeHandle methods → native interop calls
// .NET Core 3.0: Fully managed → JIT can inline ref-counting operations
// Benefits every P/Invoke that uses SafeHandle (FileStream, Socket, etc.)
```

### StringBuilder Marshaling Optimization

P/Invoke marshaling for `StringBuilder` parameters was optimized to avoid unnecessary allocations during conversion.

### MemoryMarshal for Struct Reading

`Process` and other system types use `MemoryMarshal.Read<T>` to read native structs from byte buffers without `Marshal.PtrToStructure`:

```csharp
// Before: Marshal.PtrToStructure<MyStruct>(ptr) — slow, allocating
// After: MemoryMarshal.Read<MyStruct>(span) — fast, zero-alloc for blittable types
ReadOnlySpan<byte> buffer = stackalloc byte[Unsafe.SizeOf<MyStruct>()];
var s = MemoryMarshal.Read<MyStruct>(buffer);
```

---

## 12. Peanut Butter Optimizations

Small, widely-applied optimizations that collectively yield significant gains.

### Array.Copy Lower Bounds

`Array.Copy` gained an overload that avoids negative-index checks when `sourceIndex` and `destIndex` are provably non-negative (common pattern: `0, 0`).

### List\<T\>.ToArray Instead of CopyTo

Internal code was changed from `list.CopyTo(array, 0)` to `list.ToArray()` where appropriate, as `ToArray` has a more optimal implementation.

### Nullable\<T\>.GetValueOrDefault Instead of .Value

Replacing `.Value` with `.GetValueOrDefault()` avoids the `HasValue` check + `InvalidOperationException` throw in `Value`:

```csharp
// .Value throws if !HasValue — JIT can't eliminate the check
int val = nullable.Value; // Always emits HasValue check

// .GetValueOrDefault() returns default(T) — no throw, JIT can optimize
int val = nullable.GetValueOrDefault(); // Simpler codegen
```

### More Array.Empty\<T\>()

Replaced `new T[0]` / `Array.Empty<T>()` throughout the codebase to reuse a single cached empty array instance.

### beforefieldinit Static Constructors

Removed explicit static constructors (`static ClassName() { }`) where they prevented the JIT from applying `beforefieldinit` optimization. Without `beforefieldinit`, the JIT must check whether the static constructor has run before every member access:

```csharp
// BAD: Explicit static cctor prevents beforefieldinit
class BadExample
{
    static readonly int Value = ComputeValue();
    static BadExample() { } // Prevents beforefieldinit — adds check-per-access
}

// GOOD: No explicit static cctor → JIT can apply beforefieldinit
class GoodExample
{
    static readonly int Value = ComputeValue();
    // No static cctor → beforefieldinit → JIT hoists/eliminates type-init checks
}
```

### IndexOf → Contains

Replaced `str.IndexOf('x') != -1` with `str.Contains('x')` for clearer intent and potentially faster code:

```csharp
// Before: Manual index check
if (text.IndexOf('x') != -1) { ... }

// After: Clearer and enables future optimizations
if (text.Contains('x')) { ... }
```

### DateTime.UtcNow → Environment.TickCount

Replaced `DateTime.UtcNow` with `Environment.TickCount`/`Environment.TickCount64` for elapsed-time measurements where wall-clock accuracy isn't needed:

```csharp
// DateTime.UtcNow: Higher overhead, system call
// Environment.TickCount64: Lower overhead, sufficient for relative timing
long start = Environment.TickCount64;
DoWork();
long elapsed = Environment.TickCount64 - start;
```

### CancellationToken.UnsafeRegister

.NET Core 3.0 added `CancellationToken.UnsafeRegister` to skip `ExecutionContext` flow for cancellation callbacks, avoiding the cost of capturing and flowing context:

```csharp
// .Register() captures and flows ExecutionContext — allocations + overhead
token.Register(callback, state);

// .UnsafeRegister() skips ExecutionContext flow — faster for internal use
token.UnsafeRegister(callback, state);
// Use when callback doesn't need ambient context (most internal scenarios)
```

### BitOperations Class

`System.Numerics.BitOperations` was introduced with JIT-intrinsic bit manipulation methods:

```csharp
using System.Numerics;

// All methods compile to single hardware instructions when available:
int popcount = BitOperations.PopCount(0xFFu);        // POPCNT → 8
int lz = BitOperations.LeadingZeroCount(0x80u);      // LZCNT → 24
int tz = BitOperations.TrailingZeroCount(0x10u);      // TZCNT → 4
int log2 = BitOperations.Log2(256u);                  // BSR → 8
bool isPow2 = BitOperations.IsPow2(64);              // true
uint rot = BitOperations.RotateLeft(0x12345678u, 8);  // ROL

// Used throughout the runtime for hash computation, power-of-2 rounding,
// buffer sizing, and bit manipulation in collections
```

---

## 13. GC Improvements

### Lock and Free List Improvements

GC internal locking was optimized to reduce contention, and free list management was improved for faster object allocation.

### Large Pages / Huge Pages Support

.NET Core 3.0 added support for large memory pages (2MB on Linux, 2MB/1GB on Windows), reducing TLB misses for large-heap applications:

```ini
# Enable large pages for .NET applications
# Windows: Requires "Lock pages in memory" privilege
DOTNET_GCLargePages=1

# Linux: Configure hugepages
echo 1024 > /proc/sys/vm/nr_hugepages
DOTNET_GCLargePages=1
```

### Write Barrier Optimization

GC write barriers were optimized for common patterns, reducing the per-reference-store overhead.

### 64+ CPU Improvements

GC and thread pool were improved for machines with more than 64 logical processors, properly distributing work across processor groups.

### Container Environment Improvements

GC heap size, thread pool size, and other runtime parameters now correctly respect container (Docker/cgroup) memory and CPU limits instead of reading physical machine resources.

---

## 14. JIT Compiler Improvements

### Tiered Compilation

.NET Core 3.0 shipped tiered compilation as the default compilation strategy:

```
Tier-0 (Quick JIT): Fast compilation, minimal optimization
  ↓ (method called enough times, or loop iterations > threshold)
Tier-1 (Optimized): Full optimization — inlining, dead code removal, etc.
```

Benefits:
- **Faster startup**: All methods start at Tier-0 (quick compile)
- **Full throughput for hot code**: Frequently-called methods promote to Tier-1
- **Works with Ready-to-Run (R2R)**: Pre-compiled code serves as initial tier
- **Enables PGO**: Tier-0 collects profile data, Tier-1 uses it for optimization

```ini
# Tiered compilation is ON by default in .NET Core 3.0+
# To disable (not recommended):
DOTNET_TieredCompilation=0

# Quick JIT for loops (enabled by default starting .NET 7):
DOTNET_TC_QuickJitForLoops=1
```

### static readonly Devirtualization

The JIT recognizes `static readonly` fields containing a base-class reference that actually points to a derived type, devirtualizing calls through the known concrete type:

```csharp
class Base
{
    public virtual int GetValue() => 0;
}

sealed class Derived : Base
{
    public override int GetValue() => 42;
}

// JIT devirtualizes because it sees the concrete type:
static readonly Base s_instance = new Derived();
int value = s_instance.GetValue();
// Tier-1 JIT: direct call to Derived.GetValue() — no virtual dispatch
// If method is small: inlined → `mov eax, 42`
```

### ArrayPool\<T\>.Shared Devirtualization

`ArrayPool<T>.Shared` is a `static readonly` field containing a `TlsOverPerCoreLockedStacksArrayPool<T>`. The JIT devirtualizes `Rent`/`Return` calls through the known concrete type:

```csharp
// ArrayPool<T>.Shared is static readonly with known derived type
byte[] buf = ArrayPool<byte>.Shared.Rent(1024);
// JIT: devirtualizes Rent → direct call to TlsOverPerCoreLockedStacksArrayPool.Rent
// Then inlines the fast TLS path — significant speedup

try { /* use buffer */ }
finally { ArrayPool<byte>.Shared.Return(buf); }
// JIT: devirtualizes Return → direct call, may inline TLS return path
```

### Locals Zeroing Optimization

The JIT avoids unnecessary zeroing of locals that don't contain references. For reference-containing locals, zeroing is still required for GC safety but is minimized:

```csharp
// JIT optimization: only zero locals that contain refs, skip pure value-type locals
void Process()
{
    int x; // Not zeroed — pure value type, will be assigned before use
    Span<byte> buffer = stackalloc byte[256]; // Not zeroed — Span is ref struct
    MyRefStruct s; // Zeroed — contains reference fields for GC safety
}
```

### Struct Copy Elimination

The JIT eliminates unnecessary struct copies when wrapping one struct inside another (e.g., `ValueTask<T>` wrapping `Task<T>` or a value):

```csharp
// ValueTask<T> wraps Task<T> internally — JIT eliminates the copy
ValueTask<int> vt = new ValueTask<int>(42);
ValueTaskAwaiter<int> awaiter = vt.GetAwaiter();
// JIT: no struct copy — awaiter reads directly from vt's memory
```

### initlocals Cleared

`[module: SkipLocalsInit]` was applied to the entire coreclr and corefx assemblies, avoiding unnecessary zeroing of locals in the runtime's own code. Application code can opt in:

```csharp
// Apply to your assembly to skip zeroing of locals (requires unsafe context)
[module: System.Runtime.CompilerServices.SkipLocalsInit]

// Per-method application:
[SkipLocalsInit]
static unsafe void FastMethod()
{
    Span<byte> buffer = stackalloc byte[1024];
    // buffer contents are undefined — must write before read
}
```

---

## 15. Patterns Summary Table

| Category | Pattern | Impact |
|----------|---------|--------|
| Span | `Memory<T>.Span` branchless access | Fewer branches per span access |
| Span | `IndexOfAny` vectorization | 4-16x faster multi-value search |
| Span | `SequenceCompareTo` AVX2/SSE2 | 4-8x faster span comparison |
| Strings | `ReadOnlySpan<byte>` metadata blob | Zero allocation for constant data |
| Strings | `StringBuilder` → `string.Create` | Eliminate intermediate allocations |
| Strings | `String.Concat(ReadOnlySpan<char>)` | Zero intermediate substring alloc |
| Strings | `OrdinalIgnoreCase` vectorization | 2x faster case-insensitive equality |
| Parsing | Integer parsing fast paths | ~30% faster for simple numbers |
| Parsing | Decimal managed implementation | JIT-optimizable, no native interop |
| Parsing | Single-digit string cache ("0"-"9") | Zero allocation for 0-9.ToString() |
| Parsing | Guid vectorized formatting | Faster GUID-to-string conversion |
| Regex | ref struct builder | Less allocation, no lock contention |
| Threading | `IThreadPoolWorkItem` | Zero-alloc reusable work items |
| Threading | Channels `IValueTaskSource` | Zero-alloc async channel operations |
| Threading | Timer partitioning | 99% lock contention reduction |
| Threading | `Task.Yield` zero-alloc | No Task allocation for continuation |
| Threading | `Thread.CurrentThread` ThreadStatic | Field read instead of native call |
| Collections | `ConcurrentDictionary.IsEmpty` | Lock-free fast path |
| Collections | `ConcurrentQueue.Count` | No segment freezing |
| Collections | `BitArray` Or/And/Xor vectorized | 4-8x faster bulk bit operations |
| Collections | Enum comparer overhaul | No boxing for enum dictionary keys |
| Networking | Socket async Unix zero-alloc | 0 allocations per async socket op |
| Networking | `BinaryPrimitives.ReverseEndianness` | Single BSWAP instruction |
| I/O | zlib-Intel 1.2.11 | Faster compression/decompression |
| I/O | `BrotliStream` buffer pooling | Reduced allocation in decompression |
| I/O | `BinaryReader` MemoryStream fast path | Direct buffer access |
| I/O | Pipelines `ArrayPool` direct | Removed MemoryPool indirection |
| Console | Cursor position caching (Unix) | 18s → 0.06s for 1000 reads |
| Process | `vfork` instead of `fork` (Unix) | Faster Process.Start, less memory |
| LINQ | `TakeLast` IPartition | Direct access for arrays/lists |
| Interop | `SafeHandle` managed implementation | JIT-inlinable ref counting |
| Interop | `MemoryMarshal.Read<T>` over Marshal | Zero-alloc struct reading |
| Peanut Butter | `beforefieldinit` cctor removal | Eliminates per-access type checks |
| Peanut Butter | `Nullable.GetValueOrDefault()` | Simpler codegen than `.Value` |
| Peanut Butter | `CancellationToken.UnsafeRegister` | Skip ExecutionContext flow |
| Peanut Butter | `BitOperations` class | Hardware-intrinsic bit manipulation |
| GC | Large Pages support | Reduced TLB misses for large heaps |
| GC | Container CPU/memory compliance | Correct scaling in Docker/pods |
| JIT | Tiered compilation (default) | Fast startup + full throughput |
| JIT | `static readonly` devirtualization | Virtual → direct call → inline |
| JIT | `ArrayPool.Shared` devirtualization | Direct call to concrete Rent/Return |
| JIT | Struct copy elimination | No copy for ValueTask wrapping |
| JIT | `[SkipLocalsInit]` | Skip unnecessary local zeroing |
