# .NET 8 Performance Patterns and APIs

Patterns and techniques from [Performance Improvements in .NET 8](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-8/) by Stephen Toub.

## 1. Dynamic PGO On By Default

In .NET 8, dynamic PGO is enabled by default (combined with OSR and tiered compilation). This makes PGO-driven optimizations apply to all applications without opt-in:

```csharp
// No configuration needed — PGO, OSR, and tiered compilation are all on by default
// Disable if needed: DOTNET_TieredPGO=0

// PGO in .NET 8 uses scalable counters for profiling (lock-free, low overhead)
// Single-type GDV on by default; multi-type GDV (up to N hot types) available
// via DOTNET_JitGuardedDevirtualizationMaxTypeChecks env var (opt-in in .NET 8)

// Analyzer CA1859 flags places where concrete types should replace interfaces
// to avoid virtual dispatch that PGO would otherwise need to devirtualize:
// BAD: IList<int> list = new List<int>();
// GOOD: List<int> list = new List<int>();  // Avoids interface dispatch entirely
```

**Impact**: PGO by default is the single most valuable perf change in .NET 8 — all code benefits from guarded devirtualization, delegate inlining, and hot-path optimization without any code changes.

## 2. SearchValues\<T\>

The most exciting new type in .NET 8 for string/byte scanning. Performs analysis once, caches vectorized search strategy, and picks from 15+ specialized implementations:

```csharp
using System.Buffers;

// Create once, cache in static readonly
private static readonly SearchValues<char> s_asciiLettersOrDigits =
    SearchValues.Create("ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789");

private static readonly SearchValues<char> s_lineEndings =
    SearchValues.Create("\n\r\f\u0085\u2028\u2029");

private static readonly SearchValues<byte> s_jsonSpecialBytes =
    SearchValues.Create("\"\\/"u8);

// Use with IndexOfAny, IndexOfAnyExcept, etc.
int pos = text.AsSpan().IndexOfAny(s_asciiLettersOrDigits);
int lineEnd = text.AsSpan().IndexOfAny(s_lineEndings);

// Internal strategy selection based on data analysis:
// - EmptySearchValues (0 values)
// - SingleCharSearchValues (1 value)
// - Any2CharSearchValues, Any3CharSearchValues (2-3 values)
// - Any4SearchValues, Any5SearchValues (4-5 values)
// - RangeCharSearchValues (contiguous range like '0'-'9')
// - AsciiCharSearchValues (all ASCII — uses vectorized bitmap)
// - ProbabilisticCharSearchValues (non-ASCII — vectorized Bloom filter)
// - ProbabilisticWithAsciiCharSearchValues (mixed ASCII + non-ASCII)

// Analyzer CA1870 finds opportunities to use SearchValues
```

### SearchValues in Regex

The Regex source generator in .NET 8 automatically uses SearchValues for character class searches:

```csharp
// [GeneratedRegex] emits SearchValues for complex character classes
// e.g., for pattern \b[0-9A-Fa-f]+\b, it generates:
// internal static readonly SearchValues<char> s_hexDigits = SearchValues.Create("0123456789ABCDEFabcdef");
// Then uses: span.IndexOfAny(s_hexDigits) for vectorized searching

// This means Regex can now vectorize searches for ANY set of ASCII characters,
// not just up to 5 characters as in .NET 7
```

### SearchValues Usage Pattern

```csharp
// Replace repeated IndexOfAny with SearchValues for 2x+ speedup:

// BEFORE (.NET 7):
int CountLineEndings(ReadOnlySpan<char> text)
{
    int count = 0;
    int pos;
    while ((pos = text.IndexOfAny("\n\r\f\u0085\u2028\u2029")) >= 0)
    {
        count++;
        text = text[(pos + 1)..];
    }
    return count;
}

// AFTER (.NET 8):
private static readonly SearchValues<char> s_lineEndings =
    SearchValues.Create("\n\r\f\u0085\u2028\u2029");

int CountLineEndings(ReadOnlySpan<char> text)
{
    int count = 0;
    int pos;
    while ((pos = text.IndexOfAny(s_lineEndings)) >= 0)
    {
        count++;
        text = text[(pos + 1)..];
    }
    return count;
}
```

## 3. FrozenDictionary\<TKey, TValue\> and FrozenSet\<T\>

Read-optimized immutable collections — faster than Dictionary for lookups on build-once/read-many data:

```csharp
using System.Collections.Frozen;

// Build once from any IEnumerable
FrozenDictionary<string, int> lookup = data.ToFrozenDictionary();
FrozenSet<string> allowedOps = new[] { "read", "write", "admin" }
    .ToFrozenSet(StringComparer.OrdinalIgnoreCase);

// Lookups are 30-50%+ faster than Dictionary for string keys
// Internal strategy selection based on data:
// - LengthBucketsFrozenSet: buckets strings by length (quick length-based discard)
// - OrdinalStringFrozenSet_RightJustifiedSubstring: hashes only a distinguishing substring
// - Small-count strategies: linear scan for ≤10 items (avoids hashing entirely)
// - Primitive-keyed strategies: exploits int/byte keys being their own hash code

// String-keyed FrozenDictionary/FrozenSet performs these optimizations:
// 1. Analyzes all keys to find minimal distinguishing substring
// 2. Hashes only that substring — not the full key — during lookup
// 3. Quick-exit for keys longer than any stored key
// 4. Sorted fast-path for comparable value types

// Example: C# compiler special types lookup
FrozenSet<string> specialTypes = new[]
{
    "System.Object", "System.String", "System.Int32",
    "System.Boolean", "System.Void", "System.Nullable`1"
}.ToFrozenSet();
// Internally picks strategy based on prefix/suffix uniqueness of these strings
```

### Construction vs Read Performance

```csharp
// Construction is ~2-5x slower than Dictionary — by design
// The extra analysis time pays for itself with faster reads

// Benchmark comparison (10,000 int keys):
// Dictionary:                    ~1x baseline (lookups)
// ImmutableDictionary:          ~9-12x slower (AVL tree lookups)
// FrozenDictionary:              ~0.5-0.7x (30-50% faster than Dictionary!)

// Use FrozenDictionary when:
// - Data is built once (startup, config, metadata)
// - Reads vastly outnumber writes
// - You want truly immutable API surface (no Add method to confuse things)

// Don't use when:
// - Data changes frequently
// - Construction latency is critical (e.g., request-scoped data)
```

## 4. Vector512 and AVX-512 Support

.NET 8 adds `Vector512<T>` and AVX-512 intrinsics for processing 64 bytes per iteration:

```csharp
using System.Runtime.Intrinsics;

// Four-tier vectorization pattern: Vector512 → Vector256 → Vector128 → Scalar
static int CountValue(ReadOnlySpan<byte> data, byte value)
{
    int count = 0;
    ref byte current = ref MemoryMarshal.GetReference(data);
    int remaining = data.Length;

    if (Vector512.IsHardwareAccelerated && remaining >= Vector512<byte>.Count)
    {
        var target = Vector512.Create(value);
        ref byte end = ref Unsafe.Add(ref current, remaining - Vector512<byte>.Count);
        do
        {
            count += BitOperations.PopCount(
                Vector512.Equals(target, Vector512.LoadUnsafe(ref current))
                    .ExtractMostSignificantBits());
            current = ref Unsafe.Add(ref current, Vector512<byte>.Count);
        } while (Unsafe.IsAddressLessThan(ref current, ref end));
    }
    // ... Vector256, Vector128, scalar fallbacks
    return count;
}

// AVX-512 specific intrinsics available in System.Runtime.Intrinsics.X86:
// Avx512F, Avx512BW, Avx512CD, Avx512DQ, Avx512Vbmi
// Check: if (Avx512F.IsSupported) { ... }

// JIT improvements with AVX-512:
// - SequenceEqual unrolled up to 128 bytes (vs 64 in .NET 7)
// - memmove (CopyTo, ToArray) unrolled with 512-bit stores
// - Fill operations use zmm registers
// - Math APIs (Ceiling, Floor) use AVX-512 instructions
// - ulong-to-double conversion: single vcvtusi2sd instruction

// Most MemoryExtensions span helpers (IndexOf, Contains, Count, Replace)
// automatically use Vector512 when available — no code changes needed
```

## 5. Non-GC Heap

.NET 8 introduces a Non-GC Heap — an immovable, non-collectible memory region. The JIT places certain objects here to eliminate GC indirection:

```csharp
// String literals: Non-GC Heap eliminates one pointer dereference
string s = "hello";
// .NET 7: mov rax, [reloc] ; mov rax, [rax]  — two loads (handle → object)
// .NET 8: mov rax, addr                       — one load (direct address)

// typeof(T): RuntimeType allocated on Non-GC Heap
Type t = typeof(int);
// .NET 7: mov rcx, handle; mov rax, [rcx]     — two loads
// .NET 8: mov rax, addr                        — one load (never moves)

// Static readonly boxed value types: allocated once on Non-GC Heap
static readonly object BoxedTrue = true;
// Box is allocated on Non-GC Heap — GC never touches it, address is stable

// Benefits:
// 1. Fewer GC write barriers (objects never move)
// 2. Fewer memory dereferences (direct pointers instead of handles)
// 3. Enables deeper constant folding (JIT can read Non-GC Heap data at compile time)
```

## 6. JIT Constant Folding Improvements

The JIT in .NET 8 can fold many more operations to constants at compile time:

```csharp
// Static readonly string/array length → constant
static readonly string[] Names = { "Alice", "Bob", "Charlie" };
if (Names.Length > 10) { } // Folded to `false`, dead code eliminated

// ReadOnlySpan<byte> from RVA static data → indexed values are constants
ReadOnlySpan<byte> table = new byte[] { 10, 20, 30 };
byte val = table[1]; // Folded to 20 at JIT time — no array access

// char.IsWhiteSpace with constant arg → folded to constant bool
bool ws = char.IsWhiteSpace('\n'); // Folded to `true`

// Constant ReadOnlySpan<char> switching (format strings):
static string Format(int value, ReadOnlySpan<char> format)
{
    if (format.Length == 1)
    {
        switch (format[0] | 0x20)
        {
            case 'b': return BinaryFormat(value);
            case 'd': return DecimalFormat(value);
        }
    }
    return FallbackFormat(value, format);
}
// When called with Format(42, "B") → JIT folds the entire switch to: call BinaryFormat

// DateTime constructor with constants → single constant
DateTime dt = new DateTime(2023, 9, 1);
// JIT emits: mov rax, 0x8DBAA7E629B4000 — entire constructor folded
```

## 7. Bounds Check Improvements

```csharp
// Hash table modulo pattern: JIT now recognizes (uint)hash % (uint)array.Length
// When array.Length is a power of 2, the modulo becomes a mask — bounds check elided
int bucket = (int)((uint)hashCode % (uint)buckets.Length);
var item = buckets[bucket]; // .NET 8: no bounds check (JIT proves result < Length)

// Improved constant folding for ReadOnlySpan indexing:
ReadOnlySpan<char> span = "hello";
char c = span[2]; // JIT sees length=5, index=2 → no bounds check, folds to 'l'
```

## 8. IUtf8SpanFormattable

New interface in .NET 8 — all numeric types, DateTime, DateTimeOffset, Guid, etc. implement it:

```csharp
// Shared formatting logic for UTF-8 and UTF-16
// TryFormat writes directly to Span<byte> — no UTF-16 intermediate

Span<byte> buffer = stackalloc byte[64];

// Format int directly as UTF-8
int value = 42;
((IUtf8SpanFormattable)value).TryFormat(buffer, out int written, default, null);

// Format DateTime directly as UTF-8
DateTime.UtcNow.TryFormat(buffer, out written, "O"u8, CultureInfo.InvariantCulture);

// Format Guid directly as UTF-8 (vectorized in .NET 8)
Guid.NewGuid().TryFormat(buffer, out written, "D");

// Utf8.TryWrite — interpolated string handler for Span<byte>
if (Utf8.TryWrite(buffer, $"Status: {code} at {DateTime.UtcNow:O}", out int bytesWritten))
{
    // Zero allocation, formats each IUtf8SpanFormattable argument directly
}

// Key benefit: Eliminates UTF-16 → UTF-8 transcoding step
// Ideal for HTTP headers, logging pipelines, protocol implementations
```

## 9. CompositeFormat

Pre-parse format strings for repeated `string.Format` / `StringBuilder.AppendFormat` calls:

```csharp
using System.Text;

// Parse once, store in static readonly
private static readonly CompositeFormat s_logFormat =
    CompositeFormat.Parse("Request {0} completed in {1}ms with status {2}");

// Use with string.Format — ~30% faster, no re-parsing
string msg = string.Format(null, s_logFormat, requestId, elapsed, statusCode);

// Use with StringBuilder.AppendFormat
var sb = new StringBuilder();
sb.AppendFormat(null, s_logFormat, requestId, elapsed, statusCode);

// Benefits:
// 1. Format string parsed once (segment analysis, argument slot indexing)
// 2. Validates format at creation time — early failure for bad formats
// 3. Same semantics as string.Format, just pre-parsed for reuse
```

## 10. System.Text.Ascii

New static class providing optimized ASCII operations:

```csharp
using System.Text;

// Check if data is valid ASCII (vectorized)
bool isAscii = Ascii.IsValid(text);
bool isAscii = Ascii.IsValid(utf8Bytes);

// Case conversion (in-place, vectorized)
Ascii.ToLowerInPlace(buffer, out int written); // Modifies in-place
Ascii.ToUpperInPlace(buffer, out int written);

// Equality comparison (ordinal, case-insensitive)
bool eq = Ascii.Equals(span1, span2);
bool eqI = Ascii.EqualsIgnoreCase(span1, span2);

// Transcoding between UTF-8 and UTF-16
Ascii.FromUtf16(charSpan, byteSpan, out int bytesWritten);
Ascii.ToUtf16(byteSpan, charSpan, out int charsWritten);

// Trimming
Range trimmed = Ascii.Trim(text);
Range trimEnd = Ascii.TrimEnd(text);
```

## 11. InlineArray Attribute (.NET 8 / C# 12)

Fixed-size arrays embedded directly in structs — stack-allocated, span-compatible:

```csharp
using System.Runtime.CompilerServices;

// Define a fixed-size inline array type
[InlineArray(8)]
struct EightInts
{
    private int _element; // Single field defines element type
}

// Usage: stack-allocated, no heap
EightInts buffer = default;
Span<int> span = buffer; // Implicit conversion to Span<int>
span[0] = 42;
span[7] = 99;

// Practical use: fixed-size work buffers without stackalloc
[InlineArray(256)]
struct ByteBuffer256 { private byte _element; }

void Process()
{
    ByteBuffer256 buf = default;
    Span<byte> span = buf; // 256 bytes on stack, span-compatible
    // ... use span ...
}

// Collection expressions (C# 12) use InlineArray internally:
Span<int> s = [1, 2, 3, 4]; // Compiler creates InlineArray behind the scenes
```

## 12. Improved Enum Performance

Enums in .NET 8 use `EnumInfo<TUnderlyingValue>` with generic specialization, eliminating boxing and ulong[] storage:

```csharp
// .NET 7: Enum methods stored all values as ulong[] — boxing on every call
// .NET 8: Uses EnumInfo<int>, EnumInfo<byte>, etc. — no boxing, type-specific storage

// ToString is significantly faster when values are sequential from 0
enum Color { Red, Green, Blue } // Sequential — array index lookup
Color.Blue.ToString(); // .NET 8: ~40% faster, zero allocation for defined values

// IsDefined is faster for sequential enums
Enum.IsDefined(Color.Blue); // Simple bounds check + array access

// Interpolated string handlers avoid boxing enums (typeof(T).IsEnum check)
Color c = Color.Red;
string s = $"Color: {c}"; // .NET 8: no boxing — uses Enum.TryFormat directly
```

## 13. Improved LINQ

```csharp
// Vectorized Sum for int and long arrays/lists
int[] data = GetData();
int total = data.Sum(); // .NET 8: vectorized with checked overflow trick

// Vectorized Min/Max extended to more types (byte, short, float, etc.)
byte max = byteArray.Max(); // Vectorized in .NET 8

// New ToDictionary() overload for KeyValuePair sources
KeyValuePair<string, int>[] pairs = GetPairs();
Dictionary<string, int> dict = pairs.ToDictionary(); // No delegates needed

// Dictionary constructor optimized for List<KeyValuePair> and KVP[] sources
var list = new List<KeyValuePair<int, int>> { ... };
var dict = new Dictionary<int, int>(list); // Uses CollectionsMarshal.AsSpan — no enumerator
```

## 14. Improved ConcurrentDictionary

```csharp
// ConcurrentDictionary<string, TValue> now uses non-randomized hashing by default
// Switches to randomized hashing only if collision threshold exceeded (like Dictionary)
// Result: significantly faster lookups for string keys in typical usage

var cd = new ConcurrentDictionary<string, string>(StringComparer.OrdinalIgnoreCase);
// Non-randomized hashing → faster hashcode computation
// Falls back to randomized hashing if attack pattern detected

// TryRemove optimized: skips locking entirely when key doesn't exist
cd.TryRemove("nonexistent", out _); // Lock-free fast path
```

## 15. Threading Improvements

```csharp
// [ThreadStatic] access ~2x faster due to optimized TLS access in JIT

// Task caching for common return values:
async Task<bool> IsValid() => true;   // Cached Task<bool> for true/false
async Task<int> GetZero() => 0;       // Cached Task<int> for small ints (-1 to 8)
async Task<DateTime> GetMin() => DateTime.MinValue; // Cached for default values
async Task<Guid> GetEmpty() => Guid.Empty;          // Cached

// Parallel.ForAsync iteration
await Parallel.ForAsync(0, 1000, async (i, ct) =>
{
    await ProcessItemAsync(i, ct);
});
```

## 16. Random API Improvements

```csharp
// Random.Next(min, max) ~2x faster via Lemire's algorithm
// Fewer reject-and-retry loops → better average throughput
int roll = Random.Shared.Next(1, 7); // Faster unbiased range

// New GetItems API — select random items from a set
char[] vowels = { 'a', 'e', 'i', 'o', 'u' };
char[] random5 = Random.Shared.GetItems(vowels, 5);

// New Shuffle API — Fisher-Yates shuffle
int[] deck = Enumerable.Range(0, 52).ToArray();
Random.Shared.Shuffle(deck);
```

## 17. Improved Regex with SearchValues

```csharp
// Regex source generator in .NET 8 uses SearchValues<char> and IndexOfAnyInRange
// for vectorized character class matching:

[GeneratedRegex(@"\b[0-9A-Fa-f]+\b")]
private static partial Regex HexPattern();

// Generated code uses:
// static readonly SearchValues<char> s_hexDigits = SearchValues.Create("0123456789ABCDEFabcdef");
// span.IndexOfAny(s_hexDigits) — vectorized!

// Regex now vectorizes searches for ANY set of ASCII characters
// .NET 7: only up to 5 characters could be vectorized
// .NET 8: any ASCII set via SearchValues, any range via IndexOfAnyInRange

// Multi-string alternation also benefits:
[GeneratedRegex("Holmes|Watson|Lestrade|Hudson|Moriarty")]
private static partial Regex NamesPattern();
// Generated code picks statistically least-common starting chars for SearchValues
```

## 18. Collection Expressions (C# 12)

```csharp
// Collection expressions use InlineArray for stack allocation when possible
Span<int> s = [1, 2, 3, 4]; // InlineArray on stack

// ReadOnlySpan<T> with constants → RVA static data (no allocation)
ReadOnlySpan<int> primes = [2, 3, 5, 7, 11, 13]; // PE data section

// Works for ImmutableArray, List, arrays, etc.
ImmutableArray<string> names = ["Alice", "Bob", "Charlie"];
List<int> numbers = [1, 2, 3];

// Spread operator combines collections efficiently
int[] combined = [..first, ..second, 42];
```

## 19. New Analyzers (.NET 8)

| Analyzer | Purpose |
|----------|---------|
| CA1859 | Use concrete types instead of interfaces for better perf (avoids virtual dispatch) |
| CA1858 | Use `StartsWith` instead of `IndexOf` == 0 |
| CA1860 | Use `string.IndexOf(char)` instead of `string.IndexOf(string)` for single chars |
| CA1861 | Lift and cache arrays passed as arguments |
| CA1862 | Avoid case-insensitive `ToLower`/`ToUpper` comparisons — use `StringComparison` |
| CA1868 | Remove unnecessary `Contains` before `Add`/`Remove` on sets |
| CA1870 | Use `SearchValues<T>` for cached multi-value search |

## 20. Peanut Butter Optimizations

Small changes that cumulatively reduce overhead:

```csharp
// Use "..."u8 instead of Encoding.UTF8.GetBytes("...")
ReadOnlySpan<byte> header = "Content-Type"u8; // Zero runtime cost

// Use < instead of != in loop conditions (helps JIT eliminate bounds checks)
for (int i = 0; i < array.Length; i++) // ✅ JIT eliminates bounds checks
for (int i = 0; i != array.Length; i++) // ❌ JIT may not eliminate bounds checks

// Use HashSet<T> instead of Dictionary<T, T> when used as a set
// Saves storage for redundant values

// Use TryGetValue instead of ContainsKey + indexer
if (dict.TryGetValue(key, out var value)) { ... } // Single lookup

// Replace string.Substring with span slicing
ReadOnlySpan<char> slice = text.AsSpan(start, length); // No allocation

// Use switch on ReadOnlySpan<char> (C# 11) instead of string
switch (text.AsSpan())
{
    case "GET": break;   // No allocation — direct span comparison
    case "POST": break;
}
```
