# .NET 9 Performance Patterns and APIs

Patterns and APIs introduced or significantly improved in .NET 9.

## 1. PGO for Casts and Integer Profiling

Dynamic PGO now profiles type casts (`is`/`as`) and common integer values:

```csharp
// .NET 9: PGO tracks most-common type at cast sites
// JIT speculates on the dominant type and emits a fast-path check
private object _obj = "hello";
public bool IsInstanceOf() => _obj is Tests;
// JIT: cmp [obj+MethodTable], expectedType → fast path for dominant type

// .NET 9: PGO profiles integer values for Buffer.Memmove / SequenceEqual
// If length=16 is common, JIT unrolls the copy/compare for exactly 16 bytes
// Applies to Span.CopyTo, string.Equals, and similar length-dependent operations
```

## 2. Loop Optimizations — Strength Reduction and Down-Counting

The JIT performs loop strength reduction and converts upward-counting to downward-counting loops:

```csharp
// Strength reduction: eliminates multiply in loop body
// Before: array[i] requires computing base + i * sizeof(T) each iteration
// After: JIT introduces a pointer induction variable, incrementing by sizeof(T)
int[] array = GetArray();
int sum = 0;
for (int i = 0; i < array.Length; i++)
    sum += array[i];
// .NET 9: single `add` instruction per iteration instead of `imul` + `add`

// Down-counting: JIT converts `for (i = 0; i < N; i++)` to count down
// Eliminates the compare against N — just compare against zero (often free via flags)
// Only when the iteration variable isn't used for data-dependent operations
```

## 3. Improved Bounds Check Elimination

More patterns of bounds checks are eliminated in .NET 9:

```csharp
// Pattern: uint cast guard with < (worked in .NET 8) vs <= (NEW in .NET 9)
ReadOnlySpan<int> lookup = [1, 2, 3, 5, 8, 13, 21];
int Test1(int i) => (uint)i < 7 ? lookup[i] : -1;   // ✅ Elided in .NET 8+
int Test2(int i) => (uint)i <= 6 ? lookup[i] : -1;   // ✅ Elided in .NET 9 (NEW)

// Pattern: Bitwise complement index expressions
int Test(int i) => rva[7 - (i & 7)]; // ✅ .NET 9 proves this is in bounds

// Pattern: Span.Length == 0 check before indexing [0]
if (values.Length <= 1) return values.Length == 0 ? null : values[0];
// ✅ .NET 9 elides bounds check on values[0] — proved by Length check

// Pattern: ulong < array.Length guarding (uint)ulong index
if (ulongValue < (ulong)names.Length) return names[(uint)ulongValue];
// ✅ .NET 9 recognizes ulong guard covers uint index
```

## 4. Arm64 Improvements

Better code generation for Arm64 targets:

```csharp
// Better volatile writes: stlur (Store-Release) instead of dmb+str pair
// Better switch statements: tbz (Test bit and Branch if Zero)
// Better conditionals: expanded csel (Conditional Select) and csinc usage
// Better multiplies: madd/msub/mneg single instructions instead of mul+add
// Better loads: ldp (Load Pair) for consecutive memory accesses

// Arm SVE (Scalable Vector Extension) — experimental in .NET 9
// Variable-width SIMD: hardware determines vector width (128-2048 bits)
// [Experimental] — shape may change; restricted to 128-bit width in .NET 9
if (Sve.IsSupported)
{
    // Predicate-based: mask controls which elements are active
    // Will enable more flexible vectorization in future releases
}
```

## 5. AVX512 Codegen Improvements

Better AVX-512 code generation in the JIT:

```csharp
// Broadcast optimization: repeated 16-byte patterns stored once, broadcast via vbroadcasti32x4
Vector512<byte> table = Vector512.Create("0123456789abcdef0123456789abcdef..."u8);
// .NET 8: stores all 64 bytes as data, loads with vmovups
// .NET 9: stores 16 bytes, broadcasts with vbroadcasti32x4 — smaller binary

// vpternlog: JIT recognizes Boolean operation trees and emits single vpternlogd
// Replaces sequences of and/or/xor/not with one instruction + control byte
public static Vector512<byte> Exp(Vector512<byte> a, Vector512<byte> b, Vector512<byte> c)
    => Vector512.ConditionalSelect(a, b + c, b - c);
// .NET 9: Uses AVX512 masked operations (vpaddb{k1}) instead of vpternlogd
// Even fewer instructions than .NET 8

// Better zeroing: unrolled zmm-register stores for large struct initialization
// .NET 8: may use a loop for 256+ byte zeroing
// .NET 9: unrolls with vmovdqu32 zmm-stores — loop-free for common sizes

// double-to-ulong vectorized conversion using AVX512 vcvttpd2uqq
```

## 6. Vectorization — Merged Stores and SIMD Multiply

```csharp
// Merged consecutive stores: JIT combines sequential char/byte writes into one mov
// Example: writing "True" as four chars
destination[0] = 'T'; destination[1] = 'r'; destination[2] = 'u'; destination[3] = 'e';
// .NET 8: four separate `mov word ptr` instructions
// .NET 9: one `mov rax, 0x65007500720054` + one `mov [dest], rax`

// SIMD byte multiplication: Vector128<byte> * Vector128<byte> now hardware-accelerated
Vector128<byte> v1 = Vector128.Create((byte)2);
Vector128<byte> result = v1 * v1; // .NET 8: slow software fallback; .NET 9: true SIMD

// SIMD long/ulong multiplication: improved without AVX512
Vector256<long> a = Vector256.Create(1L, 2, 3, 4);
Vector256<long> b = Vector256.Create(5L, 6, 7, 8);
var product = Vector256.Multiply(a, b); // .NET 9: significantly faster on non-AVX512 hardware
// Benefits XxHash128 and similar algorithms heavily
```

## 7. SearchValues\<string\> — Multi-String Search

Vectorized multi-string search with multiple algorithm strategies:

```csharp
using System.Buffers;

// Single string — uses SingleStringSearchValuesThreeChars
// Picks 3 statistically-rare characters for frequency-based vectorized search
private static readonly SearchValues<string> s_earth =
    SearchValues.Create(["earth"], StringComparison.Ordinal);

// Few strings — uses Teddy algorithm (Intel Hyperscan-derived)
// Maintains 8-bit bitmaps per nibble position, processes 16-64 chars at a time via SIMD
private static readonly SearchValues<string> s_daysOfWeek = SearchValues.Create(
    ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"],
    StringComparison.OrdinalIgnoreCase);

// Many/long strings — uses Aho-Corasick (trie-based finite automaton)
// Linear time O(N) in input length regardless of number of needles

// Very short strings — uses Rabin-Karp rolling hash

// All: 105x faster than naive iteration, several times faster than SearchValues<char> workarounds
int idx = text.AsSpan().IndexOfAny(s_daysOfWeek);
bool found = text.AsSpan().ContainsAny(s_daysOfWeek);

// Even 2 strings benefit: faster than two separate Contains calls
private static readonly SearchValues<string> s_warningError =
    SearchValues.Create(["warning", "error"], StringComparison.OrdinalIgnoreCase);
```

## 8. SearchValues\<char\> Improvements

Existing `SearchValues<char>` gets faster in .NET 9:

```csharp
// ASCII case-insensitive pair optimization:
// SearchValues.Create(['A', 'a']) or SearchValues.Create("@`")
// .NET 8: two vector comparisons + OR
// .NET 9: OR input with 0x20, single vector comparison — faster

// Four-char pair variant also optimized:
// SearchValues.Create("@`^~") → single OR + two comparisons (instead of full ASCII searcher)

// ProbabilisticMap improvements:
// - IndexOfAnyExcept now O(1) per char (was O(Needle)) via perfect hash
// - Large character sets (e.g., Greek) use non-probabilistic bitmap — no false positives
// - AVX512 support for probabilistic map — VPERMB instruction for faster lookups
// - LastIndexOfAny now vectorized (was scalar in .NET 8)
// - ContainsAny optimized to skip index computation on match
```

## 9. Regex Improvements

All Regex engines (except interpreter) now use `SearchValues<string>`:

```csharp
// .NET 9: GeneratedRegex uses SearchValues<string> for TryFindNextPossibleStartingPosition
[GeneratedRegex("(Monday|Tuesday|Wednesday|Thursday|Friday|Saturday|Sunday): (.*)",
    RegexOptions.IgnoreCase)]
public static partial Regex ParseEntry();
// Generated code: IndexOfAny(SearchValues<string>) instead of char-based search + manual validation

// Even single-string patterns use SearchValues<string> for better char selection:
[GeneratedRegex(@"\bearth\b")]
public static partial Regex FindEarth();
// Uses SearchValues.Create(["earth"]) — picks better search characters than IndexOf("earth")

// literal-after-loop optimization improved:
// Now sees through capture groups and atomic groups
// Pattern `[\w]+://...` — finds "://" via literal-after-loop, then walks back

// New EnumerateSplits API — allocation-free regex splitting:
ReadOnlySpan<char> text = "apple,banana,cherry";
foreach (Range r in Regex.EnumerateSplits(text, @","))
{
    ReadOnlySpan<char> segment = text[r]; // No string[] allocation
}

// Non-backtracking engine improvements:
// - Fewer minterms (byte instead of ushort for <256 minterms)
// - Reduced timeout check frequency
// - Optimized inner matching loop
// - IndexOfAny{Except}InRange for range-starting patterns
```

## 10. TensorPrimitives

Vectorized bulk mathematical operations on spans:

```csharp
using System.Numerics.Tensors;

// Over 100 operations, all auto-vectorized (Vector128→256→512):
// Abs, Acosh, Add, BitwiseAnd, Cbrt, Ceiling, CopySign, Cos, Cosh,
// CosineSimilarity, Distance, Divide, Dot, Exp, Floor, HammingDistance,
// IndexOfMax, IndexOfMin, Lerp, Log, Max, Min, Multiply, Negate, Norm,
// Pow, ProductOfSums, Reciprocal, Sigmoid, Sin, SoftMax, Sqrt,
// Subtract, Sum, SumOfSquares, Tanh, Truncate, Xor, and many more

float[] source = new float[1024];
float[] destination = new float[1024];

// Element-wise operations
TensorPrimitives.Cosh<float>(source, destination);      // ~10x faster than loop
TensorPrimitives.Exp<float>(source, destination);

// Reduction operations
float sum = TensorPrimitives.Sum<float>(source);
float dot = TensorPrimitives.Dot<float>(source, destination);

// Distance/similarity for ML embeddings
float cosine = TensorPrimitives.CosineSimilarity<float>(embedding1, embedding2);
int hamming = TensorPrimitives.HammingDistance<byte>(bytes1, bytes2);

// Works with any INumber<T> — int, double, Half, etc.
// Same operations being added to Vector128<T>, Vector256<T>, Vector512<T>
```

## 11. Dictionary AlternateLookup

Span-based dictionary lookups without string allocation:

```csharp
// GetAlternateLookup enables lookups with ReadOnlySpan<char> instead of string
var counts = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase);
var lookup = counts.GetAlternateLookup<ReadOnlySpan<char>>();

// Word counting without allocating strings
foreach (ValueMatch match in WordRegex().EnumerateMatches(text))
{
    ReadOnlySpan<char> word = text.AsSpan(match.Index, match.Length);
    lookup[word] = lookup.TryGetValue(word, out int count) ? count + 1 : 1;
}
// Massive allocation reduction — no string created per word

// Combined with CollectionsMarshal for single-lookup pattern:
ref int val = ref CollectionsMarshal.GetValueRefOrAddDefault(lookup, word, out bool exists);
if (!exists) val = 0;
val++;

// C# 13 enables ref struct as generic parameter (allows ref struct):
// Dictionary<string, int>.AlternateLookup<ReadOnlySpan<char>> is valid
// because ReadOnlySpan<char> is a ref struct and TAlternate has `allows ref struct`

// Also available on: HashSet<T>, ConcurrentDictionary, FrozenDictionary
// JSON: System.Text.Json uses AlternateLookup for enum deserialization cache
```

## 12. params ReadOnlySpan\<T\> (C# 13)

Compiler uses stack-allocated InlineArrays for params when ReadOnlySpan overload exists:

```csharp
// Before: params T[] always allocated an array
public static string Join(params string[] paths) { ... }
Path.Join("a", "b", "c", "d", "e"); // Allocates string[5]

// .NET 9: params ReadOnlySpan<T> overload added
public static string Join(params ReadOnlySpan<string> paths) { ... }
Path.Join("a", "b", "c", "d", "e"); // Stack-allocated InlineArray, zero heap alloc

// Compiler generates:
// <>y__InlineArray5<string> buffer = default;
// InlineArrayElementRef(ref buffer, 0) = "a";
// ...
// Join(InlineArrayAsReadOnlySpan(ref buffer, 5));
```

## 13. Span Splitting

Allocation-free splitting returning Range enumerators:

```csharp
// Split by single separator
foreach (Range r in "a,b,c".AsSpan().Split(','))
{
    ReadOnlySpan<char> segment = "a,b,c".AsSpan()[r];
}

// Split by string separator
foreach (Range r in input.AsSpan().Split("::"))
{
    // Process segment
}

// SplitAny by multiple separators
foreach (Range r in input.AsSpan().SplitAny(",; "))
{
    // Process segment
}

// SplitAny with SearchValues
private static readonly SearchValues<char> s_separators = SearchValues.Create(",;|");
foreach (Range r in data.AsSpan().SplitAny(s_separators)) { ... }

// .NET 9 also vectorizes string.Split with 256-bit and 512-bit vectors
// for the existing string[]-returning overloads (up to 4x faster separator search)
```

## 14. LINQ Improvements

```csharp
// SegmentedArrayBuilder: reduces temporary array allocations in ToArray/ToList
// Uses pooled segments instead of doubling-array strategy
int[] result = source.Where(x => x > 0).ToArray(); // Fewer intermediate allocations

// Order().First() / Order().Last() — vectorized min/max search
int[] values = GetValues();
int max = values.Order().Last(); // .NET 9: vectorized Max search, no sort

// Min/Max specialized for char, Int128, UInt128
Int128[] data = GetInt128Data();
Int128 max = data.Max(); // .NET 9: fast path for array/list, avoids enumerator

// Min/Max AVX512 support — 512-bit vectorized for all numeric primitives
int[] largeArray = new int[10_000];
int result = largeArray.Max(); // AVX512: processes 16 ints per iteration

// DefaultIfEmpty optimization — non-empty arrays pass through unwrapped
int[] arr = { 1, 2, 3 };
arr.DefaultIfEmpty().Select(i => i * 2).ToArray(); // No wrapper overhead

// Enumerable.Any() — uses GetCount instead of GetEnumerator when possible
bool hasItems = source.Any(); // Avoids enumerator allocation for known types

// GroupBy/ToLookup enumerator — hand-written vs compiler-generated for better perf
// Saves one field update per iteration in inner loop
```

## 15. Lock Class

New `System.Threading.Lock` type — lighter-weight than `lock(object)`:

```csharp
using System.Threading;

// Dedicated lock type — JIT recognizes and optimizes
private readonly Lock _lock = new();

public void SafeUpdate()
{
    lock (_lock)
    {
        // Critical section — uses Lock.EnterScope(), not Monitor.Enter
    }
}

// Benefits over lock(object):
// - No Monitor overhead (no sync block allocation)
// - Compiler generates Lock.EnterScope() / Dispose pattern
// - Smaller in memory than a plain object used as a lock
// - JIT can potentially optimize lock patterns better
```

## 16. Interlocked Improvements

```csharp
// Interlocked.And and Interlocked.Or — now intrinsified on x86/64
// .NET 8: CompareExchange loop (multiple instructions)
// .NET 9: single `lock and` / `lock or` instruction
int result = Interlocked.And(ref location, mask);   // Single instruction on x64
int result2 = Interlocked.Or(ref location, flags);  // Single instruction on x64

// Replaces many volatile fields with Interlocked operations
// Allows using bool fields packed into a single int via bitwise ops
```

## 17. Exception Handling Improvements

```csharp
// Native AOT exception handling ported to coreclr — now default in .NET 9
// Much faster exception dispatch (shared implementation with NativeAOT)
// dotnet/runtime#103076: removed global spinlock in exception handling

// Benchmarks show significant improvement in exception-heavy scenarios:
try { ThrowHelper(); }
catch (Exception) { /* .NET 9: faster catch dispatch */ }
```

## 18. Object Stack Allocation

The JIT can now stack-allocate reference types that don't escape:

```csharp
// .NET 9: JIT detects that 'obj' doesn't escape the method
// and allocates it on the stack instead of the heap
public void Test()
{
    byte[] data = new byte[128]; // May be stack-allocated if it doesn't escape
    fixed (byte* ptr = data) { Nop(ptr); }
    // No GC pressure — object is on the stack
}

// Conditions for object stack allocation:
// - Object doesn't escape the method (no return, no field store, no delegate capture)
// - Size is reasonable for stack
// - JIT can prove no aliasing issues
```

## 19. Base64Url Encoding

New dedicated Base64Url API — no intermediate allocations:

```csharp
using System.Buffers.Text;

// URL-safe Base64 encoding without allocating intermediate strings
byte[] data = GetData();
char[] destination = new char[Base64Url.GetEncodedLength(data.Length)];
Base64Url.EncodeToChars(data, destination);

// Also supports Span<byte> output for UTF-8:
Span<byte> utf8Destination = stackalloc byte[Base64Url.GetEncodedLength(data.Length)];
Base64Url.EncodeToUtf8(data, utf8Destination);

// Replaces: Convert.ToBase64String(data).Replace('+', '-').Replace('/', '_').TrimEnd('=')
// No intermediate string, no Replace allocations

// AVX512-optimized Base64 encoding/decoding (shared with Base64)
// Arm64-optimized encoding/decoding as well
```

## 20. Threading and Async Improvements

```csharp
// Task.WhenAll with ReadOnlySpan<Task<T>> — no array allocation
var t1 = Task.FromResult(1);
var t2 = Task.FromResult(2);
await Task.WhenAll([t1, t2]); // Uses params ReadOnlySpan overload in .NET 9

// Volatile removal: .NET 9 removed unnecessary `volatile` from many fields
// in internal types — reduces memory barriers, improves throughput on Arm especially

// Thread.ManagedThreadId — simplified implementation
// .NET 8: complicated native call via FCALL
// .NET 9: direct field access `_managedThreadId` — inlineable

// ThreadPool: NativeAOT gains coreclr's thread-local statics optimization
// and yield normalization (measures pause instruction cost for spin tuning)

// memset/memcpy moved from native to managed:
// - Span<T>.Fill and Array.Copy now interruptible by GC
// - Eliminates GC pause inflation from long native memset/memcpy calls
// - Example: Array.Fill with object[] no longer blocks GC for entire duration
```

## 21. String and OrdinalIgnoreCase Vectorization

```csharp
// OrdinalIgnoreCase operations now vectorized with 256-bit and 512-bit vectors
// .NET 8: only 128-bit (8 chars at a time)
// .NET 9: up to 512-bit (32 chars at a time)
bool eq = s1.Equals(s2, StringComparison.OrdinalIgnoreCase); // Up to 4x faster for long strings

// EndsWith is now a JIT intrinsic (like StartsWith already was):
bool endsWithTxt = path.EndsWith(".txt");
// JIT: loads last 4 chars as ulong, OR with 0x2000 for case folding, single comparison

// string.Contains(string) with constant single-char string:
bool has = input.Contains("$");
// .NET 9: JIT recognizes IsKnownConstant + Length==1, redirects to Contains(char)

// MemoryExtensions.Count further optimized:
// Handles non-vector-aligned tail with one overlapping vector read (instead of scalar)
int count = span.Count('a'); // Faster for non-aligned lengths
```

## 22. Frozen Collections Improvements

```csharp
// String-length bitmap optimization for FrozenDictionary<string, V>:
// .NET 9 adds a 64-bit bitmap of lengths present in the collection
// Lookup rejects strings of non-matching length in O(1) before any comparison
FrozenDictionary<string, int> lookup = data.ToFrozenDictionary(StringComparer.OrdinalIgnoreCase);

// OrdinalIgnoreCase creation overhead reduced:
// .NET 9 shares comparison logic with existing OrdinalIgnoreCase StringComparer
// instead of custom logic — faster construction
```

## 23. Networking Improvements

```csharp
// TLS handshake allocation reduction:
// - Buffers rented from ArrayPool instead of allocated
// - SafeHandle allocation avoided where possible
// - ConcurrentDictionary lazily allocated on Linux

// HTTP/1.1 header writing vectorized with Ascii.FromUtf16 (256-bit, 512-bit)
// Async state machine overhead removed from common HTTP/1.1 response stream path

// Uri.TryEscapeDataString / TryUnescapeDataString — span-based, no allocation
Uri.TryEscapeDataString("hello world", destination, out int written);

// WebUtility.HtmlEncode / UrlEncode vectorized with SearchValues<char>
// UrlEncode: all encoding done in-place via string.Create — no intermediate byte[]

// HttpUtility.UrlEncodeToBytes / UrlDecodeToBytes — stack/pool allocation for small inputs

// FormUrlEncodedContent uses Uri.TryEscapeDataString — reduced allocation
```

## 24. JSON Improvements

```csharp
// JsonSerializer integrated with System.IO.Pipelines — avoids Stream adapter overhead
// JsonStringEnumConverter uses AlternateLookup for ReadOnlySpan<char> cache lookups
// JsonNode.GetValueKind() — refactored for common-case-first optimization

// New streaming API:
await foreach (var item in JsonSerializer.DeserializeAsyncEnumerable<Person>(stream))
{
    // Process each item as it arrives — no buffering entire response
}
```

## 25. Peanut Butter (Micro-Optimizations Throughout)

Small improvements spread across the codebase that add up:

```csharp
// presizing collections: Dictionary/List/HashSet initialized with correct capacity
// closure avoidance: lambda captures eliminated where possible
// string concat in loops: replaced with StringBuilder
// collection expressions with spans: compiler uses stack space instead of array allocation
// Span<T>.Fill/Array.Copy: moved to managed code — interruptible by GC

// System.IO.Hashing improvements: even using .NET 8 version of XxHash128 on .NET 9 runtime
// is significantly faster due to Vector256<long> multiplication improvements
```
