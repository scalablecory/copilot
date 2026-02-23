# .NET 6 Performance Patterns — Detailed Reference

New optimization patterns, APIs, and JIT improvements introduced in .NET 6. Distilled from Stephen Toub's [Performance Improvements in .NET 6](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-6/).

## 1. Profile-Guided Optimization (PGO)

Dynamic PGO teaches the JIT to optimize based on actual runtime behavior.

### Enabling PGO

```csharp
// .NET 6: opt-in via environment variable
// DOTNET_TieredPGO=1

// .NET 7+: enabled by default

// In .csproj (for .NET 7+):
// <TieredPGO>true</TieredPGO>
```

### What PGO Enables

```csharp
// 1. Guarded Devirtualization
// Without PGO: interface dispatch (slow virtual call)
IEnumerator<int> e = Enumerable.Range(0, 100).GetEnumerator();
e.MoveNext(); // Virtual call through interface dispatch

// With PGO: JIT sees 95% of calls are RangeIterator, emits:
//   if (obj is RangeIterator r) r.MoveNext(); // Direct call (fast)
//   else obj.MoveNext();                       // Fallback (rare)

// 2. Hot Branch Optimization
// PGO profiles switch cases. A dominant branch (≥30% frequency)
// gets a dedicated if-check before the switch, avoiding switch overhead.
switch (input)
{
    case 'A': /* hot path */ break;  // PGO moves this to an if-check above
    case 'B': /* ... */ break;
    case 'C': /* ... */ break;
}

// 3. Inlining Based on Call-Site Frequency
// PGO boosts inlining profitability for frequently-called methods
// Methods called from hot loops are more aggressively inlined
```

### Tiered Compilation Behavior

```
Tier 0: Minimal optimization, fast compile (startup)
  ↓ (method called enough times)
Tier 1: Full optimization + PGO data from Tier 0
  - static readonly fields become constants
  - branches profiled from Tier 0 guide optimization
  - interface dispatch sites profiled for devirtualization
```

## 2. Interpolated String Handlers (C# 10)

The compiler rewrites `$"..."` expressions to avoid boxing, format-string parsing, and `params` array allocation.

### Before vs After

```csharp
// C# 9 compiler output for: $"{major}.{minor}.{build}.{revision}"
static string OldWay(int major, int minor, int build, int revision)
{
    var array = new object[4];      // params array allocation
    array[0] = major;               // boxing
    array[1] = minor;               // boxing
    array[2] = build;               // boxing
    array[3] = revision;            // boxing
    return string.Format("{0}.{1}.{2}.{3}", array); // format string parsing at runtime
}

// C# 10 compiler output:
static string NewWay(int major, int minor, int build, int revision)
{
    var h = new DefaultInterpolatedStringHandler(3, 4); // 3 literal chars, 4 holes
    h.AppendFormatted(major);     // No boxing — generic overload
    h.AppendLiteral(".");
    h.AppendFormatted(minor);
    h.AppendLiteral(".");
    h.AppendFormatted(build);
    h.AppendLiteral(".");
    h.AppendFormatted(revision);
    return h.ToStringAndClear();   // Single string allocation
}
```

### string.Create with Stackalloc Buffer

```csharp
// Even fewer allocations — use stack buffer for intermediate work
static string FormatVersion(int major, int minor, int build)
{
    return string.Create(null, stackalloc char[64], $"{major}.{minor}.{build}");
    // Formats into stack buffer, then creates final string — one allocation total
}
```

### Custom Interpolated String Handlers

```csharp
// StringBuilder now accepts interpolated strings efficiently
StringBuilder sb = new();
sb.Append($"Value: {value}"); // No string allocation — appends directly to builder

// Debug.Assert with deferred evaluation
Debug.Assert(condition, $"Failed for {ComputeExpensiveDebugInfo()}");
// Message is only formatted if assertion fails (handler short-circuits)

// MemoryExtensions.TryWrite for span-based formatting
Span<char> buffer = stackalloc char[128];
buffer.TryWrite($"{timestamp:O}: {message}", out int written);
// Formats directly into span — zero allocations
```

### When It Matters

| Scenario | Before (C# 9) | After (C# 10) |
|----------|---------------|----------------|
| `$"{int}.{int}.{int}"` | 3 boxes + object[] + format parse | Zero boxing, zero array, no parse |
| `sb.Append($"...")` | Creates temp string, then appends | Appends directly to builder |
| `Debug.Assert(..., $"...")` | Always formats message string | Only formats on failure |
| `span.TryWrite($"...")` | N/A — required manual formatting | Formats directly to span |

## 3. PoolingAsyncValueTaskMethodBuilder

Pools async state machine objects instead of allocating new ones.

### Usage

```csharp
using System.Runtime.CompilerServices;
using System.Threading.Tasks;

// Apply per method — compiler uses pooling builder instead of default
[AsyncMethodBuilder(typeof(PoolingAsyncValueTaskMethodBuilder<>))]
public async ValueTask<int> ReadAsync(Memory<byte> buffer)
{
    // First async suspension: state machine rented from pool (not allocated)
    int count = await _stream.ReadAsync(buffer);
    return count;
    // On completion: state machine returned to pool
}

// void-returning variant
[AsyncMethodBuilder(typeof(PoolingAsyncValueTaskMethodBuilder))]
public async ValueTask ProcessAsync()
{
    await Step1Async();
    await Step2Async();
}
```

### When to Use

```csharp
// ✅ GOOD: High-throughput method that frequently suspends
[AsyncMethodBuilder(typeof(PoolingAsyncValueTaskMethodBuilder))]
static async ValueTask A() => await B().ConfigureAwait(false);

// ❌ BAD: Method that usually completes synchronously
// (pooling overhead outweighs savings when no suspension occurs)
[AsyncMethodBuilder(typeof(PoolingAsyncValueTaskMethodBuilder<>))]
public async ValueTask<int> GetCachedAsync()
{
    if (_cache.TryGetValue(key, out var val)) return val; // Usually hits
    return await LoadAsync();
}

// Benchmark results from the blog for a chain of 4 async methods (A→B→C→D):
// NonPooling: 865ms, 3.07 GB allocated
// Pooling:    628ms, 0.95 GB allocated   (27% faster, 69% less allocation)
```

### Trade-offs

| Benefit | Cost |
|---------|------|
| Eliminates async state machine allocation | Per-method pool maintenance overhead |
| Reduces GC pressure under high concurrency | Pooled objects in Gen2 → slower GC write barriers |
| Lower total memory allocation | Increased working set from pool |
| Must consume `ValueTask` exactly once | Breaking misuse patterns silently |

## 4. Sealed Classes — Deep Dive

2300+ internal classes in dotnet/runtime were sealed in .NET 6 for these JIT benefits.

### Devirtualization

```csharp
public class BaseType { public virtual int M() => 1; }
public sealed class SealedType : BaseType { public override int M() => 2; }
public class NonSealedType : BaseType { public override int M() => 2; }

// JIT for NonSealed: virtual dispatch through vtable (slow)
// mov rax,[rcx]        ; load vtable
// mov rax,[rax+40]     ; load method slot
// call qword ptr [rax+20] ; indirect call

// JIT for Sealed: direct call, constant-folded to return value
// mov eax,2C           ; result inlined as constant
// ret
```

### Array Store Covariance Check Elimination

```csharp
// Non-sealed reference types: every array store checks type compatibility
NonSealedType[] arr1 = new NonSealedType[1_000_000];
for (int i = 0; i < arr1.Length; i++)
    arr1[i] = instance; // Each store: runtime covariance check

// Sealed types: JIT knows no derived type exists, skips check
SealedType[] arr2 = new SealedType[1_000_000];
for (int i = 0; i < arr2.Length; i++)
    arr2[i] = instance; // No covariance check — ~2x faster
```

### Span<T> Constructor Optimization

```csharp
// Span<T> constructor includes this check for reference types:
// if (!typeof(T).IsValueType && array.GetType() != typeof(T[]))
//     ThrowArrayTypeMismatchException();

// For sealed T: JIT proves array.GetType() == typeof(T[]) always true
// → Entire check eliminated (35 bytes vs 64 bytes of assembly)
public Span<SealedType> Sealed() => _sealedArray;    // Check removed
public Span<NonSealedType> NonSealed() => _array;     // Check present
```

### Rule of Thumb

```
Seal ALL classes that are:
- internal or private (98% of cases)
- public but not designed for inheritance
- Implementing interfaces (sealed + interface = devirtualizable)
```

## 5. FileStream Rewrite

FileStream was entirely rewritten in .NET 6, fixing years of performance issues.

### Key Improvements

```csharp
// Before .NET 6:
// - ReadAsync often blocked synchronously (sync-over-async)
// - Flushing buffered data always did synchronous writes
// - Overlapped I/O implementation had race condition workarounds
// - Code was tangled — synchronous and async paths intertwined

// After .NET 6:
// - Truly async I/O with no hidden blocking
// - IValueTaskSource-based implementation (amortized allocation-free)
// - PoolingAsyncValueTaskMethodBuilder for buffered async paths
// - Separate strategies for sync I/O, async I/O, and buffering
```

### RandomAccess — Concurrent File I/O

```csharp
using Microsoft.Win32.SafeHandles;

// Open a handle directly — no FileStream overhead
using SafeFileHandle handle = File.OpenHandle(
    path, FileMode.Open, FileAccess.Read,
    FileShare.Read, FileOptions.Asynchronous);

// Read at specific offset — supports concurrent access to same handle
byte[] buffer = new byte[4096];
int bytesRead = RandomAccess.Read(handle, buffer, fileOffset: 0);

// Async variant
int bytesRead = await RandomAccess.ReadAsync(handle, buffer, fileOffset: 0);

// Scatter/gather I/O with multiple buffers
IReadOnlyList<Memory<byte>> buffers = new Memory<byte>[] { buf1, buf2, buf3 };
long totalRead = await RandomAccess.ReadAsync(handle, buffers, fileOffset: 0);
```

### When to Use What

| Scenario | API |
|----------|-----|
| Standard sequential file I/O | `FileStream` (rewritten, now fast) |
| Concurrent/parallel file reads | `RandomAccess` + `File.OpenHandle` |
| Memory-mapped files | `MemoryMappedFile` |
| Simple read-all / write-all | `File.ReadAllBytesAsync` / `File.WriteAllTextAsync` |

## 6. System.Text.Json Source Generation

Compile-time code generation for JSON serialization — eliminates reflection.

### Setup

```csharp
using System.Text.Json.Serialization;

// 1. Define your types
public class BlogPost
{
    public string? Title { get; set; }
    public string? Author { get; set; }
    public int PublicationYear { get; set; }
}

// 2. Create a partial JsonSerializerContext
[JsonSerializable(typeof(BlogPost))]
[JsonSerializable(typeof(List<BlogPost>))]
internal partial class AppJsonContext : JsonSerializerContext { }
```

### Usage

```csharp
// Metadata-based (uses generated type info, no reflection)
string json = JsonSerializer.Serialize(post, AppJsonContext.Default.BlogPost);
BlogPost? obj = JsonSerializer.Deserialize(json, AppJsonContext.Default.BlogPost);

// Fast-path serialization (writes directly to Utf8JsonWriter, no indirection)
using var writer = new Utf8JsonWriter(stream);
AppJsonContext.Default.BlogPost.Serialize(writer, post);
writer.Flush();
```

### Performance Comparison

| Mode | Characteristics |
|------|----------------|
| Default (reflection) | Runtime type analysis, reflection emit, slower startup |
| Source gen (metadata) | Compile-time type info, no reflection, faster startup |
| Source gen (fast path) | Direct Utf8JsonWriter calls, ~40% faster serialization |

### Generated Fast-Path Code

The source generator emits code equivalent to:

```csharp
// What the generator produces (conceptually):
private static void BlogPostSerialize(Utf8JsonWriter writer, BlogPost value)
{
    writer.WriteStartObject();
    writer.WriteString("Title"u8, value.Title);
    writer.WriteString("Author"u8, value.Author);
    writer.WriteNumber("PublicationYear"u8, value.PublicationYear);
    writer.WriteEndObject();
}
// No reflection, no boxing, no string allocation for property names
```

## 7. Bounds Check Elimination Improvements (.NET 6)

### Span Length Guard Recognition

```csharp
// .NET 5: Each index generates a separate bounds check after the guard
// .NET 6: JIT recognizes the guard covers ALL subsequent accesses
private static bool TryFormatTrue(Span<char> destination)
{
    if (destination.Length >= 4)
    {
        destination[0] = 't'; // No bounds check (.NET 6+)
        destination[1] = 'r'; // No bounds check (.NET 6+)
        destination[2] = 'u'; // No bounds check (.NET 6+)
        destination[3] = 'e'; // No bounds check (.NET 6+)
        return true;
    }
    return false;
}
```

### Inlined Method Bounds Check Fix

```csharp
// .NET 5 bug: Inlining a method could PREVENT bounds check removal
// .NET 6: Fixed — inlined methods no longer interfere

static void Store(Span<long> span, DateTime value)
{
    if (!span.IsEmpty)
        span[0] = value.Ticks; // .NET 5: bounds check (bug), .NET 6: no bounds check
}
```

### Loop Cloning for byte[] and Struct Arrays

```csharp
// .NET 5: Loop cloning only worked for int[], long[], etc.
// .NET 6: Also works for byte[], struct[], and multidimensional arrays

public static int Sum(byte[] array, int length)
{
    int sum = 0;
    for (int i = 0; i < length; i++)
        sum += array[i]; // .NET 6: bounds check eliminated via loop cloning
    return sum;
}
```

### static readonly Array Optimization

```csharp
// .NET 5: static readonly T[] fields caused bounds checks (JIT wasn't sure array was invariant)
// .NET 6: JIT recognizes the pattern and eliminates bounds checks
private static readonly int[] s_data = new int[] { 1, 2, 3, 4 };

public static int Sum()
{
    int[] arr = s_data; // Store in local — helps JIT prove invariance
    if (arr.Length >= 4)
        return arr[0] + arr[1] + arr[2] + arr[3]; // No bounds checks (.NET 6)
    return 0;
}
```

## 8. Constant Folding Enhancements (.NET 6)

### Null Check Folding with Inlining

```csharp
// JIT folds null checks when constant strings are passed through inlining
protected ConsoleFormatter(string name)
{
    Name = name ?? throw new ArgumentNullException(nameof(name));
}

// When called with: base("json")
// JIT sees "json" is not null → eliminates null check + ArgNullException entirely
// Result: Name = "json" (single assignment, no branch)
```

### Math.Pow Constant Folding

```csharp
// JIT now folds Math.Pow and Math.Sqrt with constant arguments
static double GetHeight()
{
    // .NET 5: 5+ calls to Math.Pow at runtime (179 bytes of assembly)
    // .NET 6: Entire computation folded to a single constant (12 bytes)
    return Math.Sqrt(
        Math.Pow(a1 - a2, 2) + Math.Pow(b1 - b2, 2) +
        Math.Pow(c1 - c2, 2) + Math.Pow(d1 - d2, 2));
}
// .NET 6 JIT output: vmovsd xmm0,[constant]; ret
```

### BitOperations Folding

```csharp
// PopCount with constant input folded at JIT time
int count = BitOperations.PopCount(42);
// .NET 5: popcnt eax,eax (runtime instruction)
// .NET 6: mov eax,3       (constant, computed at compile time)
```

## 9. Threading Improvements

### ThreadPool Rewrite

```csharp
// .NET 6: ThreadPool implementation moved entirely to C#
// (Previously native code in coreclr)
// Enables faster iteration on improvements in future releases

// .NET 6: Faster starvation detection
// Old: Inject 1-2 threads/second when starvation detected
// New: Ramps up much faster to reach needed thread count
```

### Task.FromResult Caching

```csharp
// .NET 6: Task.FromResult<T> now consults a cache for common values
Task<bool> t1 = Task.FromResult(true);   // Cached — no allocation
Task<bool> t2 = Task.FromResult(false);  // Cached — no allocation
Task<int> t3 = Task.FromResult(0);       // Cached — no allocation
Task<int> t4 = Task.FromResult(1);       // Cached — no allocation

// Previously: Each call allocated a new Task<T>
```

### Parallel.ForEachAsync

```csharp
// New API for async parallel enumeration
await Parallel.ForEachAsync(urls, new ParallelOptions { MaxDegreeOfParallelism = 10 },
    async (url, ct) =>
    {
        var response = await httpClient.GetAsync(url, ct);
        // Process response...
    });

// Also works with IAsyncEnumerable<T>
await Parallel.ForEachAsync(asyncEnumerable, cancellationToken,
    async (item, ct) => await ProcessAsync(item, ct));
```

## 10. New Collection APIs and Improvements

### PriorityQueue<TElement, TPriority>

```csharp
// New data structure — min-heap based priority queue
var pq = new PriorityQueue<string, int>();
pq.Enqueue("low priority", 3);
pq.Enqueue("high priority", 1);
pq.Enqueue("medium priority", 2);

while (pq.TryDequeue(out string element, out int priority))
    Console.WriteLine($"{element} (priority: {priority})");

// Output: high priority (1), medium priority (2), low priority (3)
```

### EnsureCapacity

```csharp
// Pre-size collections when final count is known but items aren't available yet
List<int> list = new();
list.EnsureCapacity(expectedCount); // Single allocation, avoid repeated resizing

Stack<int> stack = new();
stack.EnsureCapacity(depth);

Queue<int> queue = new();
queue.EnsureCapacity(batchSize);
```

### LINQ Internal Improvements

```csharp
// .NET 6: LINQ replaced internal Set<T> with HashSet<T>
// Distinct, Union, Intersect, Except all benefit from HashSet improvements
var distinct = data.Distinct().Count(); // Faster due to optimized HashSet<T>

// New API: Enumerable.TryGetNonEnumeratedCount
if (Enumerable.TryGetNonEnumeratedCount(source, out int count))
{
    var list = new List<Item>(count); // Pre-size to avoid resizes
    list.AddRange(source);
}

// New: Range overload for Take
foreach (int i in source.Take(1000..1010)) { } // Equivalent to Skip(1000).Take(10)

// New: Zip with three sources
var zipped = source1.Zip(source2, source3); // No intermediate tuple unpacking
```

## 11. ArrayPool Improvements

### Raised Caching Limit

```csharp
// .NET 5: ArrayPool<T>.Shared caches up to ~1M elements (1024*1024)
// .NET 6: Caches up to ~1B elements (1024*1024*1024)

// Before (.NET 5): Falls off a performance cliff at 1M+1 elements
ArrayPool<byte>.Shared.Rent(1024 * 1024);     // ✅ Fast (cached)
ArrayPool<byte>.Shared.Rent(1024 * 1024 + 1); // ❌ Slow (allocates new array!)

// After (.NET 6): Both are fast
ArrayPool<byte>.Shared.Rent(10_000_000);       // ✅ Fast (cached)
```

### Better Trimming Heuristics

```csharp
// .NET 6: Improved trimming of pooled arrays
// - Thread-local storage arrays are culled if unused for too long
// - Memory pressure detection triggers more aggressive trimming
// - Reduced overhead for Rent/Return operations (fewer bounds checks,
//   common-case-first ordering)
```

## 12. New Interop APIs

### NativeMemory

```csharp
using System.Runtime.InteropServices;

unsafe
{
    // Faster than Marshal.AllocHGlobal (direct to C runtime malloc)
    void* ptr = NativeMemory.Alloc(100);
    NativeMemory.Free(ptr);

    // Zero-initialized allocation
    void* zeroed = NativeMemory.AllocZeroed(100);
    NativeMemory.Free(zeroed);

    // Aligned allocation (for SIMD)
    void* aligned = NativeMemory.AlignedAlloc(1024, alignment: 64);
    NativeMemory.AlignedFree(aligned);

    // Reallocation
    ptr = NativeMemory.Alloc(100);
    ptr = NativeMemory.Realloc(ptr, 200);
    NativeMemory.Free(ptr);
}
```

### MemoryMarshal.CreateReadOnlySpanFromNullTerminated

```csharp
// Safely create a span from a null-terminated native string
// Uses vectorized search for the null terminator — much faster than manual loop

unsafe
{
    byte* nativeUtf8String = GetNativeString();

    // Old way: manual loop to find null terminator
    int byteCount = 0;
    for (byte* p = nativeUtf8String; *p != 0; p++) byteCount++;
    ReadOnlySpan<byte> old = new(nativeUtf8String, byteCount);

    // New way: single call, vectorized
    ReadOnlySpan<byte> span = MemoryMarshal.CreateReadOnlySpanFromNullTerminated(nativeUtf8String);

    // Also works with char* for null-terminated UTF-16 strings
    char* nativeWideString = GetNativeWideString();
    ReadOnlySpan<char> wideSpan = MemoryMarshal.CreateReadOnlySpanFromNullTerminated(nativeWideString);
}
```

## 13. "Peanut Butter" Patterns — Small Wins That Add Up

### Use BinaryPrimitives Instead of Manual Byte Manipulation

```csharp
using System.Buffers.Binary;

// BAD: Manual byte-shifting (error-prone, not portable)
int value = (buffer[0] << 24) | (buffer[1] << 16) | (buffer[2] << 8) | buffer[3];

// GOOD: Optimized, endian-aware, bounds-checked
int value = BinaryPrimitives.ReadInt32BigEndian(buffer);
long bigEndian = BinaryPrimitives.ReadInt64BigEndian(buffer);
BinaryPrimitives.WriteUInt32LittleEndian(output, result);
```

### Prefer Span over Substring

```csharp
// BAD: Allocates a new string
int arity = int.Parse(typeName.Substring("VariantArray".Length));

// GOOD: Zero allocations — parses from span slice
int arity = int.Parse(typeName.AsSpan("VariantArray".Length));
```

### Prefer Interpolation over string.Format for String Concat

```csharp
// BAD: Parses format string at runtime
return string.Format("{0}/{1}", left, right);

// GOOD: Compiler generates efficient Concat (for string-only interpolation)
return $"{left}/{right}";
```

### Use uint for Non-Negative Formatting

```csharp
// int.TryFormat has extra code path for negative numbers
// If value is known non-negative, cast to uint for slightly faster formatting
Span<char> buffer = stackalloc char[10];
((uint)processId).TryFormat(buffer, out int written);
```

### ReadOnlySpan<byte> for Static Data

```csharp
// BAD: ~50 static readonly byte[] fields → 50 heap allocations at startup
private static readonly byte[] Magic = new byte[] { 0x89, 0x50, 0x4E, 0x47 };

// GOOD: Zero allocation — data stored in PE assembly data section
private static ReadOnlySpan<byte> Magic => new byte[] { 0x89, 0x50, 0x4E, 0x47 };
```

### Use Regex.ValueSpan (.NET 6+)

```csharp
// New: Get matched content as ReadOnlySpan<char> instead of allocating a string
Match match = regex.Match(input);
if (match.Success)
{
    ReadOnlySpan<char> captured = match.ValueSpan; // No string allocation
}
```
