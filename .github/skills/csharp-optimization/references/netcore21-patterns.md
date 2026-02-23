# .NET Core 2.1 Performance Patterns Reference

Distilled from Stephen Toub's [Performance Improvements in .NET Core 2.1](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-core-2-1/) blog post. These are the earliest foundational optimizations that every later release built upon — the introduction of `Span<T>`, async state machine consolidation, managed SocketsHttpHandler, and the JIT devirtualization/boxing-elimination pipeline.

---

## 1. JIT Improvements

### EqualityComparer\<T\>.Default Devirtualization

The JIT learned to recognize `EqualityComparer<T>.Default` as an intrinsic. When code calls `EqualityComparer<T>.Default.Equals(...)`, the JIT devirtualizes and inlines the underlying type-specific equality method. For `Int32`, the entire call collapses to a simple integer comparison:

```csharp
// .NET Core 2.0: Virtual dispatch through GenericEqualityComparer<int>.Equals
// .NET Core 2.1: JIT devirtualizes + inlines → direct int comparison
bool result = EqualityComparer<int>.Default.Equals(a, b);
// ~2.5x speedup

// Dictionary<TKey, TValue> benefits automatically:
// ContainsKey, TryGetValue, indexer all use EqualityComparer<TKey>.Default internally
var dict = new Dictionary<int, string>();
dict.ContainsValue("test"); // ~2.25x speedup from devirt + inline
```

Impact: Every collection type using `EqualityComparer<T>.Default` (Dictionary, HashSet, List.Contains, LINQ Contains) benefits automatically.

### Enum.HasFlag JIT Intrinsic

`Enum.HasFlag` became a JIT intrinsic — the JIT generates the same code as manual bitwise testing, eliminating boxing and virtual dispatch:

```csharp
[Flags]
enum Permissions { Read = 1, Write = 2, Execute = 4 }

// .NET Core 2.0: 48 bytes allocated per call (boxing), ~50x slower
bool has = perms.HasFlag(Permissions.Write);

// .NET Core 2.1: Zero allocation, ~50x throughput improvement
// JIT emits: test eax, 2 — identical to manual (perms & Permissions.Write) != 0
bool has = perms.HasFlag(Permissions.Write); // Now efficient — use freely
```

### Loop Body Layout Optimization

The JIT rearranges basic blocks inside loops to avoid branch misprediction. Early exits from within loops no longer generate suboptimal code layout, eliminating the need for hand-written `goto`-based loop patterns:

```csharp
// .NET Core 2.0: JIT generated suboptimal code for early loop exits
// Developers had to use goto to work around poor code layout
for (int i = 0; i < s1.Length; i++)
{
    if (s1[i] != s2[i]) return false; // Early exit
}
// .NET Core 2.1: ~2x throughput — JIT rearranges blocks for better branch prediction
```

### BT Instruction Lowering

The JIT generates the more efficient BT (Bit Test) instruction instead of TEST+LSH sequences for bit testing operations — ~40% faster for bit flag checks.

### Boxing Elimination for Interface Cast + Dispatch

When a generic method casts `T` to an interface and calls a method on it, the JIT eliminates the boxing, devirtualizes, and inlines the callee:

```csharp
interface IAnimal { string MakeSound(); }
struct Dog : IAnimal { public string MakeSound() => "Bark"; }

static string GetSound<T>(T animal) where T : struct
{
    if (animal is IAnimal a)
        return a.MakeSound();
    // .NET Core 2.0: Boxing T → IAnimal, virtual dispatch, allocated
    // .NET Core 2.1: No boxing, devirtualized, inlined → zero allocation
    return "";
}
```

### Composite JIT Optimization Pipeline

All JIT optimizations compose: devirtualization → boxing removal → unboxed entry → inlining → struct promotion → copy propagation → dead code elimination. A chain of interface dispatches through value types can collapse to a single constant return.

---

## 2. Threading and Async Improvements

### Thread Static Access Optimization

Thread static field access overhead was significantly reduced. Since many hot paths (e.g., `Int32.Parse` looking up `CurrentCulture`) depend on thread statics, this has broad impact across all code:

```csharp
// .NET Core 2.0: Thread static access had higher overhead
// .NET Core 2.1: Significantly faster thread static reads
[ThreadStatic] static int s_cachedValue;
int val = s_cachedValue; // Much faster access
```

### Monitor / lock Contention Reduction

`Monitor.Enter`/`Exit` (used by C#'s `lock` statement) was optimized for contended scenarios, reducing the overhead when multiple threads compete for the same lock.

### ReaderWriterLockSlim Scalability

`ReaderWriterLockSlim` was improved for better reader-side scalability, reducing overhead when many threads hold the read lock concurrently.

### Timer Lock Partitioning

`System.Threading.Timer` operations (create, modify, fire, remove) previously required a single global lock. .NET Core 2.1 partitions timers across multiple locks to reduce contention:

```csharp
// .NET Core 2.0: All timer operations contend on a single global lock
// .NET Core 2.1: Partitioned across multiple locks
// Result: Significant throughput improvement under concurrent timer usage
// (HTTP connection timeouts, retry policies, connection pools)
using var timer = new Timer(callback, state, dueTime, period);
```

### CancellationTokenSource Rewrite

`CancellationTokenSource` was rewritten from lock-free algorithms (scalable but high allocation/throughput cost) to striped locking (optimized for the common serial usage pattern):

```csharp
// .NET Core 2.0: Lock-free CTS — scalable but high allocation
// .NET Core 2.1: Striped locking — 2x+ throughput, 50%+ allocation reduction
// Still very scalable, but optimized for the common case of serial Register/Unregister

var cts = new CancellationTokenSource();
var reg = cts.Token.Register(() => { /* callback */ });
reg.Dispose(); // Much less allocation in .NET Core 2.1
```

### Async State Machine Consolidation (4 → 1 Allocation)

The most impactful threading change: async methods that suspend now allocate **one object instead of four**:

```csharp
// .NET Core 2.0 async completion allocations:
// 1. Task/Task<T> — the returned task object
// 2. State machine box — boxing the compiler-generated state machine struct
// 3. Action delegate — continuation passed to awaiter
// 4. MoveNextRunner — stores ExecutionContext + state machine reference

// .NET Core 2.1: All four consolidated into a single object
// The state machine box IS the Task, IS the continuation, holds ExecutionContext
async Task DoWorkAsync()
{
    await Task.Yield(); // 4 objects → 1 object, ~50% total allocation reduction
    await SomeOperationAsync();
}

// For synchronous completions, overhead reduced ~30% via JIT + thread static improvements
```

This is the single most impactful allocation reduction for async-heavy code.

### Async Method Invocation Overhead Reduction

The overhead of calling an async method and awaiting it (especially for synchronous completions) was reduced ~30% through JIT improvements, thread static optimizations, and runtime changes.

---

## 3. String Improvements

### String.Equals Vectorization

`String.Equals` was vectorized by delegating to `Span<T>.SequenceEqual` internally:

```csharp
// .NET Core 2.1: Vectorized string comparison
bool equal = string.Equals(str1, str2, StringComparison.Ordinal);
// Uses SIMD-accelerated SequenceEqual internally — significant speedup for long strings
```

### String.IndexOf / LastIndexOf Vectorization

`String.IndexOf(char)` and `String.LastIndexOf(char)` were vectorized for ordinal character search:

```csharp
int pos = myString.IndexOf('x');     // Vectorized in .NET Core 2.1
int last = myString.LastIndexOf('x'); // Vectorized in .NET Core 2.1
```

### String.IndexOfAny Fast Paths

`String.IndexOfAny` gained fast paths for common lengths of the `anyOf` characters array (1, 2, 3 characters):

```csharp
// .NET Core 2.1: Optimized for 1-3 character anyOf arrays
int pos = text.IndexOfAny(new[] { ',', ';', ' ' }); // Fast path for 3 chars
int pos2 = text.IndexOfAny(new[] { '\r', '\n' });    // Fast path for 2 chars
```

### String.ToLower/ToUpper ASCII Fast Path

`String.ToLower`, `ToUpper`, `ToLowerInvariant`, and `ToUpperInvariant` gained managed ASCII fast paths, avoiding calls to the native globalization library for ASCII-only strings:

```csharp
// .NET Core 2.0: Always calls native globalization library
// .NET Core 2.1: ASCII fast path in managed code — avoids native call
string lower = "HELLO WORLD".ToLower(); // Fast managed path for ASCII

// When string is already in target casing: zero allocation
string same = "hello".ToLower(); // Returns "hello" — no new string allocated
```

### String.Split Allocation Reduction

`String.Split` replaced its `int[]` internal tracking array with `stackalloc` or `ArrayPool<int>.Shared`:

```csharp
// .NET Core 2.0: Allocated int[] for split positions
// .NET Core 2.1: stackalloc for short strings, ArrayPool for long strings
string[] parts = text.Split(','); // Less allocation, higher throughput
```

### String.Concat(IEnumerable\<char\>) Optimization

`String.Concat<T>(IEnumerable<T>)` special-cases `T == char` for better throughput and fewer allocations.

---

## 4. Formatting and Parsing Improvements

### String.Format / StringBuilder.AppendFormat via Span\<T\>

`StringBuilder.AppendFormat` (used internally by `String.Format`) now uses `Span<T>`-based `TryFormat` to format values directly into the builder's buffer instead of allocating intermediate strings:

```csharp
// .NET Core 2.0: String.Format → allocates intermediate string per argument
// .NET Core 2.1: Formats directly into buffer via Span<T>-based TryFormat
string s = string.Format("{0} is {1} years old", name, age);
// Less allocation, higher throughput
```

### StringBuilder.Append TryFormat

`StringBuilder.Append` for numeric types formats the value directly into the builder's char buffer via `TryFormat`, eliminating an intermediate `string` allocation per append:

```csharp
var sb = new StringBuilder();
sb.Append(42);           // Direct TryFormat into buffer — no string allocated
sb.Append(3.14);         // Direct TryFormat into buffer
sb.Append(DateTime.Now); // Direct TryFormat into buffer
```

### Numeric Parsing/Formatting Moved to Managed Code

Most numeric parsing and formatting code was moved from native C++ to managed C#. This enables JIT optimization, inlining, and sharing between `string`-based and `Span<T>`-based APIs:

```csharp
// .NET Core 2.0: Int32.ToString() → native C++ implementation
// .NET Core 2.1: Fully managed C# — JIT can optimize/inline
string s = 42.ToString();   // ~2x throughput improvement
int n = int.Parse("12345"); // >20% improvement
```

### Double/Single Formatting (Unix)

`Single.ToString()` and `Double.ToString()` received an entirely new managed implementation on Unix, replacing a slow native path:

```csharp
// Massive improvement on Unix (Linux/macOS):
double d = 3.14159;
string s = d.ToString(); // New managed impl — many times faster on Unix
```

### BigInteger Formatting

`BigInteger.ToString()` was optimized for 10x throughput and 10x allocation reduction.

### DateTime/DateTimeOffset "r" and "o" Format Optimization

`DateTime.ToString("r")` (RFC 1123) and `DateTime.ToString("o")` (roundtrip) gained optimized fast paths:

```csharp
// .NET Core 2.1: Dedicated fast paths for common server formats
string rfc = dt.ToString("r"); // RFC 1123 — optimized
string roundtrip = dt.ToString("o"); // Roundtrip — optimized
```

### Base64 Parsing Speedup

`Convert.FromBase64String` and `Convert.FromBase64CharArray` were significantly optimized for throughput.

---

## 5. Networking Improvements

### Dns.GetHostAddressAsync True Async (Windows)

`Dns.GetHostAddressAsync` was reimplemented with a true asynchronous implementation on Windows, instead of wrapping synchronous calls via the thread pool.

### IPAddress.HostToNetworkOrder Optimization

`IPAddress.HostToNetworkOrder` / `NetworkToHostOrder` was redirected to an optimized endian-reversing routine:

```csharp
// .NET Core 2.1: Optimized endian reversal
int networkOrder = IPAddress.HostToNetworkOrder(hostValue);
// Much faster than .NET Core 2.0 implementation
```

### Uri Allocation Reduction

`Uri` construction and property access were optimized to reduce allocations, benefiting all HTTP and URL-based code.

### Socket Overhaul (Unix)

Socket operations on Unix were completely overhauled — 2x throughput improvement for the common async receive→send pattern:

```csharp
// .NET Core 2.0 Unix: Higher overhead per socket operation
// .NET Core 2.1 Unix: Overhauled implementation — 2x throughput
int bytes = await socket.ReceiveAsync(buffer, SocketFlags.None);
await socket.SendAsync(response, SocketFlags.None);
```

### SslStream Improvements

`SslStream` gained significant allocation reductions plus a Unix scalability fix that eliminated a concurrency bottleneck. Combined with socket improvements, HTTPS performance improved dramatically.

### SocketsHttpHandler — Managed HttpClient Implementation

The most impactful networking change: `HttpClient` gained a completely new managed implementation (`SocketsHttpHandler`) built on top of `System.Net.Sockets` and `System.Net.Security`, replacing the platform-specific WinHTTP (Windows) and libcurl (Unix) backends:

```csharp
// .NET Core 2.0: HttpClient → WinHTTP (Windows) / libcurl (Unix)
// .NET Core 2.1: HttpClient → SocketsHttpHandler (fully managed C#)
// Benefits:
// - Consistent cross-platform behavior
// - 12.7x throughput improvement for concurrent HTTPS on Windows
// - Huge GC reduction (despite being entirely managed code)
// - Configurable via SocketsHttpHandler properties

var handler = new SocketsHttpHandler
{
    PooledConnectionLifetime = TimeSpan.FromMinutes(5),
    MaxConnectionsPerServer = 100
};
var client = new HttpClient(handler);
```

---

## 6. File System and I/O Improvements

### File System Enumeration Overhaul

`Directory.EnumerateFiles` / `EnumerateDirectories` was overhauled for lower allocation and higher throughput:

```csharp
// .NET Core 2.1: 3x throughput, 50% allocation reduction on Windows
// 15% throughput, 45% allocation reduction on Linux
foreach (string file in Directory.EnumerateFiles(path, "*", SearchOption.AllDirectories))
{
    // Much faster and less GC pressure
}
```

### Rfc2898DeriveBytes Span-Based

`Rfc2898DeriveBytes` (PBKDF2) eliminated per-iteration `byte[]` allocations by using `Span<T>`-based `HashAlgorithm.TryComputeHash`:

```csharp
// .NET Core 2.0: Each iteration allocated a byte[]
// .NET Core 2.1: Zero per-iteration allocation via Span<T>
var deriveBytes = new Rfc2898DeriveBytes(password, salt, iterations: 100_000);
byte[] key = deriveBytes.GetBytes(32);
// Dramatic savings for high iteration counts — zero intermediate allocations
```

### Guid.NewGuid() Unix Improvement

`Guid.NewGuid()` on Unix was significantly faster after removing the libuuid library dependency and implementing directly via the cryptographic random number generator.

### Regex.Compiled Restored

`RegexOptions.Compiled` was restored in .NET Core 2.1 (it was exposed but ignored in .NET Core 2.0), bringing back in-memory IL generation for regex patterns:

```csharp
// .NET Core 2.0: RegexOptions.Compiled was ignored — interpreted only
// .NET Core 2.1: Full Compiled support restored
var regex = new Regex(@"\d+", RegexOptions.Compiled);
// Interpreted → Compiled gives significant throughput improvement
```

---

## 7. Miscellaneous Improvements

### Array Processing

Array operations received various improvements, including better internal use of span-based methods.

### LINQ Improvements

Various LINQ operators were optimized, including improvements enabled by the `EqualityComparer<T>.Default` JIT devirtualization (e.g., `Enumerable.Contains`).

### Environment Improvements

`Environment` property access was optimized (e.g., faster `Environment.TickCount`, `Environment.ProcessorCount`).

### Collection Improvements

Various collection internals were optimized, benefiting from JIT devirtualization of `EqualityComparer<T>.Default` and reduced allocation patterns.

---

## 8. Patterns Summary Table

| Category | Pattern | Impact |
|----------|---------|--------|
| JIT | `EqualityComparer<T>.Default` devirtualization | ~2.5x faster Dictionary/collection operations |
| JIT | `Enum.HasFlag` intrinsic | ~50x throughput, zero allocation (was 48 bytes) |
| JIT | Loop body layout optimization | ~2x throughput for loops with early exits |
| JIT | BT instruction lowering | ~40% faster bit flag checks |
| JIT | Boxing elimination for interface cast | Zero allocation for generic T→interface dispatch |
| JIT | Composite optimization pipeline | Entire interface chains collapse to constants |
| Threading | Thread static access speedup | Broad impact — all culture/context lookups faster |
| Threading | `Monitor` contention reduction | Better `lock` performance under contention |
| Threading | Timer lock partitioning | Less contention for concurrent timer workloads |
| Threading | `CancellationTokenSource` rewrite | 2x+ throughput, 50%+ allocation reduction |
| Threading | Async 4→1 allocation | ~50% allocation reduction for async completions |
| Threading | Async invocation overhead | ~30% faster synchronous-completing async calls |
| String | `String.Equals` vectorized | SIMD-accelerated for long strings |
| String | `String.IndexOf/LastIndexOf` vectorized | SIMD single-char search |
| String | `IndexOfAny` fast paths | Optimized for 1-3 character searches |
| String | `ToLower/ToUpper` ASCII fast path | Managed path, zero alloc when no change needed |
| String | `String.Split` allocation reduction | stackalloc/ArrayPool for split indices |
| Formatting | `String.Format` Span-based TryFormat | Direct buffer formatting, less allocation |
| Formatting | Numeric parsing/formatting managed | ~2x `Int32.ToString`, >20% `Int32.Parse` |
| Formatting | `Double.ToString` Unix rewrite | Many times faster on Linux/macOS |
| Formatting | `BigInteger.ToString` | 10x throughput, 10x allocation reduction |
| Formatting | DateTime "r"/"o" fast paths | Optimized for common server formats |
| Formatting | Base64 parsing speedup | Significant throughput improvement |
| Networking | `SocketsHttpHandler` managed HttpClient | 12.7x concurrent HTTPS throughput (Windows) |
| Networking | Socket Unix overhaul | 2x throughput for async socket operations |
| Networking | `SslStream` Unix scalability fix | Eliminated concurrency bottleneck |
| Networking | `Uri` allocation reduction | Less GC for all HTTP/URL code |
| I/O | File enumeration overhaul | 3x throughput, 50% allocation (Windows) |
| I/O | `Rfc2898DeriveBytes` Span-based | Zero per-iteration allocation for PBKDF2 |
| I/O | `Guid.NewGuid()` Unix improvement | Removed libuuid dependency, faster |
| Regex | `Regex.Compiled` restored | IL generation restored (was ignored in 2.0) |
