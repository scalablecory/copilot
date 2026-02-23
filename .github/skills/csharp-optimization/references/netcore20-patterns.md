# .NET Core 2.0 Performance Patterns Reference

Comprehensive reference for performance improvements introduced in .NET Core 2.0 (June 2017).
Based on Stephen Toub's [Performance Improvements in .NET Core](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-core/).

> **Key theme**: Foundational rewrites of core data structures (ConcurrentQueue, ConcurrentBag, Lazy, LINQ operators) and broad optimizations across collections, text processing, networking, compression, cryptography, and concurrency primitives. Many improvements came from community contributors.

---

## 1. Collection Improvements

### Queue\<T\> Enqueue/Dequeue (~2x)

```csharp
// PR dotnet/corefx#2515: Removed expensive modulus operation from Enqueue/Dequeue
// The modulus dominated queue operation costs — replaced with faster arithmetic
var queue = new Queue<int>();
for (int i = 0; i < 100_000_000; i++)
{
    queue.Enqueue(i);
    queue.Dequeue();
}
// .NET 4.7: ~0.94s → .NET Core 2.0: ~0.55s (~2x improvement)
```

### SortedSet\<T\> Constructor Duplicates (O(N²) → O(N), ~600x)

```csharp
// PR dotnet/corefx#1955: Fixed O(N²) duplicate-handling algorithm
// Creating SortedSet from enumerable with duplicates was accidentally quadratic
var data = Enumerable.Range(0, 400_000).Select(i => i % 10);
var sorted = new SortedSet<int>(data);
// .NET 4.7: ~7.7s → .NET Core 2.0: ~0.013s (~600x improvement)
// Improvement scales with input size (algorithmic complexity fix)
```

### SortedSet\<T\>.Min / SortedSet\<T\>.Max (~13x)

```csharp
// PR dotnet/corefx#11968: Min/Max now traverse to relevant node instead of walking entire tree
var sortedSet = new SortedSet<int>(Enumerable.Range(0, 100_000));
for (int i = 0; i < 10_000_000; i++)
{
    _ = sortedSet.Min;
    _ = sortedSet.Max;
}
// .NET 4.7: ~1.14s → .NET Core 2.0: ~0.086s (~13x improvement)
```

### List\<T\>.Add (~30% faster)

```csharp
// PR dotnet/coreclr#9539 + JIT improvements: Better inlining of core List<T> operations
var list = new List<int>();
for (int i = 0; i < 100_000_000; i++)
{
    list.Add(i);
    list.RemoveAt(list.Count - 1);
}
// .NET 4.7: ~0.44s → .NET Core 2.0: ~0.32s (~30% improvement)
```

### ConcurrentQueue\<T\> Rewrite (3.5x throughput, zero GC)

```csharp
// PR dotnet/corefx#14254: Complete rewrite with growing circular buffer segments
// Old: Linked list of fixed-size arrays (thrown away → GC pressure)
// New: Linked list of growing segments with circular buffers

// Serial throughput: ~30% faster
// Producer-consumer throughput: ~3.5x faster
// GC: 162 Gen0 collections → 0 Gen0 collections

var cq = new ConcurrentQueue<int>();
for (int i = 0; i < 100_000_000; i++)
{
    cq.Enqueue(i);
    cq.TryDequeue(out _);
}
// Zero GC pressure — segments grow and reuse via circular buffers
```

### ConcurrentBag\<T\> Rewrite (~30% faster, zero GC)

```csharp
// PR dotnet/corefx#14126: Complete rewrite — linked list nodes → array-based queues
// Old: Per-element linked list node allocation
// New: Array-based work-stealing queues (amortized allocation-free)

var bag = new ConcurrentBag<int>();
for (int i = 0; i < 100_000_000; i++)
{
    bag.Add(i);
    bag.TryTake(out _);
}
// .NET 4.7: ~6.6s, 953 Gen0 → .NET Core 2.0: ~4.3s, 0 Gen0
```

---

## 2. LINQ Improvements

### Enumerable.Concat Chaining (~30x)

```csharp
// PR dotnet/corefx#6131: Concat chains now grow linearly instead of exponentially
// Old: Each Concat wraps in nested iterators → O(N²) MoveNext calls
// New: Single flat iterator tracks all concatenated enumerables

// 10,000 enumerables × 10 elements each:
// .NET 4.7: ~4.12s → .NET Core 2.0: ~0.14s (~30x improvement)
IEnumerable<int> result = Array.Empty<int>();
for (int i = 0; i < 10_000; i++)
    result = result.Concat(Enumerable.Range(i * 10, 10));
foreach (var item in result) { /* linear traversal */ }
```

### OrderBy.Skip.First (~8x)

```csharp
// PR dotnet/corefx#2401: OrderBy + Skip + First avoids full sort
// Recognizes that only top-N elements need to be found
var data = Enumerable.Range(0, 10_000_000).Reverse();
int fifth = data.OrderBy(i => i).Skip(4).First();
// .NET 4.7: ~1.39s → .NET Core 2.0: ~0.18s (~8x improvement)
```

### Select.ToList (~4x)

```csharp
// PR dotnet/corefx#3429: ToList uses known-length optimization when source has Count
var list = Enumerable.Range(0, 10_000_000).Select(i => i).ToList();
// .NET 4.7: ~0.13s → .NET Core 2.0: ~0.035s (~4x improvement)
// Pre-allocates exact capacity, avoids list growing
```

### ToArray (~6x, half GC)

```csharp
// PR dotnet/corefx#11208: Better internal buffer growth strategy
// Reduces intermediate array copies and final trim allocations
int[] arr = Enumerable.Range(0, 100_000_000).ToArray();
// .NET 4.7: ~1.05s, 2 Gen2 → .NET Core 2.0: ~0.17s, 1 Gen2
```

---

## 3. Compression Improvements

### DeflateStream Compress + Decompress (~4x)

```csharp
// PR dotnet/corefx#2906: Use zlib for decompression (was unoptimized managed code)
// PR dotnet/corefx#5674: Intel-optimized zlib build

using var ms = new MemoryStream();
using (var deflate = new DeflateStream(ms, CompressionLevel.Optimal, leaveOpen: true))
    deflate.Write(data, 0, data.Length);

ms.Position = 0;
using (var deflate = new DeflateStream(ms, CompressionMode.Decompress))
    deflate.CopyTo(Stream.Null);
// .NET 4.7: ~0.80s → .NET Core 2.0: ~0.19s (~4x improvement)
```

---

## 4. Cryptography Improvements

### SHA256 Native Implementation (~2x)

```csharp
// SHA256.Create() returns OS-native implementation (CNG/OpenSSL) instead of managed
using var sha = SHA256.Create();
byte[] hash = sha.ComputeHash(largeData); // 100MB array
// .NET 4.7: ~0.76s (managed) → .NET Core 2.0: ~0.40s (native CNG/OpenSSL) (~2x)
```

---

## 5. Math Improvements

### BigInteger.ModPow (~4.4x)

```csharp
// PR dotnet/corefx#2182: Optimized BigInteger arithmetic operations
var big1 = BigInteger.Parse("123456789" + new string('0', 1000));
var big2 = BigInteger.Parse("987654321" + new string('0', 1000));
var result = BigInteger.ModPow(big1, big2, big1 + 1);
// .NET 4.7: ~5.6s → .NET Core 2.0: ~1.27s (~4.4x improvement)
```

### Math.DivRem (~2x)

```csharp
// PR dotnet/coreclr#8125: Faster DivRem implementation
for (int i = 0; i < 1_000_000_000; i++)
    Math.DivRem(i, 7, out _);
// .NET 4.7: ~1.41s → .NET Core 2.0: ~0.75s (~2x improvement)
```

---

## 6. Text Processing Improvements

### Regex Allocation Reduction (~25% throughput, ~70% GC)

```csharp
// PR dotnet/corefx#231: Improved internal data caching for Regex
var regex = new Regex(@"\d{3}-\d{3}-\d{4}", RegexOptions.Compiled);
for (int i = 0; i < 10_000_000; i++)
    regex.IsMatch("555-867-5309");
// .NET 4.7: ~5.4s, 820 Gen0 → .NET Core 2.0: ~4.0s, 248 Gen0
// Note: Regex.Compiled was IGNORED in .NET Core 2.0 (restored in 2.1)
```

### Encoding.UTF8.GetBytes (~50% faster)

```csharp
// PR dotnet/coreclr#10124: Optimized encoding loops for built-in Encoding types
byte[] bytes = Encoding.UTF8.GetBytes(asciiString);
// .NET 4.7: ~2.40s → .NET Core 2.0: ~1.61s (~50% faster for ASCII input)
```

### Enum.Parse (~33% faster, ~25x fewer GC)

```csharp
// PR dotnet/coreclr#2933: Improved Enum.Parse efficiency
for (int i = 0; i < 10_000_000; i++)
    Enum.Parse<DayOfWeek>("Thursday");
// .NET 4.7: ~0.94s, 293 Gen0 → .NET Core 2.0: ~0.64s, 11 Gen0
```

### DateTime.ToString "o"/"r" (~3x, ~90% GC reduction)

```csharp
// PR dotnet/coreclr#7836 ("o") and #7891 ("r"): Optimized round-trip and RFC1123 formatting
var dt = DateTime.UtcNow;
for (int i = 0; i < 10_000_000; i++)
{
    _ = dt.ToString("o");
    _ = dt.ToString("r");
}
// .NET 4.7: ~3.6s, 950 Gen0 → .NET Core 2.0: ~1.37s, 88 Gen0
```

### String.IndexOf(char) (~2x)

```csharp
// PR dotnet/coreclr#5327: Optimized character search in strings
string longString = new string('a', 10000) + "b";
for (int i = 0; i < 10_000_000; i++)
    longString.IndexOf('b');
// .NET 4.7: ~5.97s → .NET Core 2.0: ~3.09s (~2x improvement)
```

### String.StartsWith Ordinal (~2x)

```csharp
// PR dotnet/coreclr#2825: Optimized ordinal string comparison
for (int i = 0; i < 100_000_000; i++)
    longString.StartsWith("prefix", StringComparison.Ordinal);
// .NET 4.7: ~1.31s → .NET Core 2.0: ~0.62s (~2x improvement)
```

### WebUtility.UrlDecode (faster + fewer allocs)

```csharp
// PR dotnet/corefx#7671: Fast path for input that needs no decoding
string decoded = WebUtility.UrlDecode("no-special-chars-here");
// .NET 4.7: ~1.67s, 648 Gen0 → .NET Core 2.0: ~1.23s, 133 Gen0
```

---

## 7. File System Improvements

### FileStream Async Read/Write (~30% faster, fewer GC)

```csharp
// PR dotnet/corefx#11569: Specialized CopyToAsync for FileStream
// PR dotnet/corefx#2929: Improved async write handling

await using var source = new FileStream(path, FileMode.Open, FileAccess.Read, 
    FileShare.Read, 4096, useAsync: true);
await using var dest = new FileStream(destPath, FileMode.Create, FileAccess.Write, 
    FileShare.None, 4096, useAsync: true);
await source.CopyToAsync(dest);
// .NET 4.7: ~9.4s, 14 Gen0 → .NET Core 2.0: ~6.4s, 4 Gen0
```

---

## 8. Networking Improvements

### SocketAsyncEventArgs Synchronous Completion (~3.6x, zero GC)

```csharp
// PR dotnet/corefx#15141: Sync completion for ALL async operations (not just failures)
// Old: Only operations that FAILED completed synchronously
// New: Any operation that completes immediately returns synchronously

// 1,000,000 async send/receive operations on connected sockets:
// .NET 4.7: ~20.5s, 42 Gen0 → .NET Core 2.0: ~5.6s, 0 Gen0
```

### NetworkStream WriteAsync + CopyToAsync (~5x, zero GC)

```csharp
// PR dotnet/corefx#16502: Socket Task-based Send/ReceiveAsync on SocketAsyncEventArgs
// PR dotnet/corefx#12664: Specialized CopyToAsync for NetworkStream

// 1,000,000 writes of 1KB data + CopyToAsync read:
// .NET 4.7: ~24.8s, 220 Gen0 → .NET Core 2.0: ~4.9s, 0 Gen0 (~5x)
```

### SslStream Allocation Reduction (~85% GC reduction)

```csharp
// PR dotnet/corefx#12935 + #13274: Significant allocation reduction in SslStream
// Same test with SslStream wrapped around NetworkStream:
// .NET 4.7: ~21.1s, 470 Gen0 → .NET Core 2.0: ~5.6s, 74 Gen0
// 85% GC reduction + ~3.7x throughput improvement
```

---

## 9. Concurrency Improvements

### ThreadPool QueueUserWorkItem (~40% faster, huge GC reduction)

```csharp
// PR dotnet/coreclr#3157: Reduced object sizes for QueueUserWorkItem
// PR dotnet/coreclr#9234: Global queue uses rewritten ConcurrentQueue (less sync, less alloc)

// Multi-threaded work item queueing benchmark:
// .NET 4.7: ~3.6s, 225 Gen0, 51 Gen1, 16 Gen2
// .NET Core 2.0: ~2.1s, 153 Gen0, 0 Gen1, 0 Gen2
```

### SpinLock TryEnter(0) Fast Fail (~6x)

```csharp
// PR dotnet/coreclr#6952: Optimized fail-fast path for try-acquire with timeout 0
var spinLock = new SpinLock();
spinLock.Enter(ref lockTaken); // hold the lock
// From another thread:
for (int i = 0; i < 100_000_000; i++)
{
    spinLock.TryEnter(0, ref lockTaken); // instant fail path
}
// .NET 4.7: ~2.31s → .NET Core 2.0: ~0.39s (~6x improvement)
```

### Lazy\<T\>.Value Rewrite (~5x)

```csharp
// PR dotnet/coreclr#8963: Rewritten to minimize steady-state access cost
// Initialization happens once, but .Value is called millions of times after
var lazy = new Lazy<int>(() => 42);
_ = lazy.Value; // initialize
for (int i = 0; i < 1_000_000_000; i++)
    _ = lazy.Value;
// .NET 4.7: ~2.68s → .NET Core 2.0: ~0.54s (~5x improvement)
```

---

## 10. Serialization Improvements

### BinaryFormatter Large Input (~12x)

```csharp
// PR dotnet/corefx#17949: Raised internal array size threshold
// Prevents O(N²) fallback for large serialized objects
// Deserializing large object graphs:
// .NET 4.7: ~76.7s → .NET Core 2.0: ~6.4s (~12x improvement)
// Note: BinaryFormatter is not recommended for new code
```

---

## Patterns Summary Table

| Area | Improvement | Speedup | Allocation Impact |
|------|------------|---------|-------------------|
| Queue\<T\> Enqueue/Dequeue | Removed modulus operation | ~2x | — |
| SortedSet\<T\> ctor (duplicates) | O(N²) → O(N) algorithm fix | ~600x | — |
| SortedSet\<T\>.Min/Max | Tree walk → direct traversal | ~13x | — |
| List\<T\>.Add | JIT inlining improvements | ~30% | — |
| ConcurrentQueue\<T\> | Complete rewrite (circular buffers) | 3.5x (P/C) | 162 Gen0 → 0 |
| ConcurrentBag\<T\> | Array-based work-stealing queues | ~30% | 953 Gen0 → 0 |
| Enumerable.Concat chains | Flat iterator (linear vs exponential) | ~30x | — |
| OrderBy.Skip.First | Partial sort optimization | ~8x | — |
| Select.ToList | Known-length pre-allocation | ~4x | — |
| ToArray | Better buffer growth strategy | ~6x | Half GC |
| DeflateStream | Native zlib + Intel optimized build | ~4x | — |
| SHA256.ComputeHash | OS-native (CNG/OpenSSL) | ~2x | — |
| BigInteger.ModPow | Optimized arithmetic | ~4.4x | — |
| Math.DivRem | Faster implementation | ~2x | — |
| Regex.IsMatch | Improved caching | ~25% | ~70% GC reduction |
| Encoding.UTF8.GetBytes | Optimized loops | ~50% | — |
| Enum.Parse | Improved efficiency | ~33% | ~25x fewer GC |
| DateTime.ToString "o"/"r" | Optimized formatters | ~3x | ~90% GC reduction |
| String.IndexOf(char) | Optimized search | ~2x | — |
| String.StartsWith ordinal | Optimized comparison | ~2x | — |
| FileStream async | Specialized CopyToAsync + write | ~30% | ~70% GC reduction |
| SocketAsyncEventArgs | Sync completion for all ops | ~3.6x | 42 Gen0 → 0 |
| NetworkStream | Task-based + CopyToAsync | ~5x | 220 Gen0 → 0 |
| SslStream | Allocation reduction | ~3.7x | ~85% GC reduction |
| ThreadPool | ConcurrentQueue-based global queue | ~40% | Gen1/Gen2 → 0 |
| SpinLock TryEnter(0) | Fast fail path optimization | ~6x | — |
| Lazy\<T\>.Value | Rewritten for steady-state perf | ~5x | — |
| BinaryFormatter | Raised array threshold (avoid O(N²)) | ~12x | — |
