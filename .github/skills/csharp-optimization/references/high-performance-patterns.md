# High-Performance C# Patterns — Detailed Reference

Expanded examples and benchmarks for each optimization category.

## 1. Span-Based Processing

### Parsing Without Allocation

```csharp
// Parse a "key=value" line without allocating substrings
static bool TryParseKeyValue(ReadOnlySpan<char> line, out ReadOnlySpan<char> key, out ReadOnlySpan<char> value)
{
    int sep = line.IndexOf('=');
    if (sep < 0) { key = default; value = default; return false; }
    key = line[..sep].Trim();
    value = line[(sep + 1)..].Trim();
    return true;
}
```

### Stack-Based Temporary Buffers

```csharp
static string FormatHex(int value)
{
    Span<char> buffer = stackalloc char[8];
    ReadOnlySpan<byte> hexMap = "0123456789ABCDEF"u8;

    for (int i = 7; i >= 0; i--)
    {
        buffer[i] = (char)hexMap[value & 0xF];
        value >>= 4;
    }
    return new string(buffer);
}
```

### Conditional Stack vs Pool Allocation

```csharp
const int StackThreshold = 512;

static void Process(int size)
{
    byte[]? rented = null;
    Span<byte> buffer = size <= StackThreshold
        ? stackalloc byte[StackThreshold]
        : (rented = ArrayPool<byte>.Shared.Rent(size));

    try
    {
        var usable = buffer[..size];
        // Work with usable
    }
    finally
    {
        if (rented is not null)
            ArrayPool<byte>.Shared.Return(rented);
    }
}
```

## 2. Dictionary Hot-Path Patterns

### Single-Lookup Get-or-Add with CollectionsMarshal

```csharp
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;

static void IncrementCount(Dictionary<string, int> counts, string key)
{
    ref int value = ref CollectionsMarshal.GetValueRefOrAddDefault(counts, key, out bool exists);
    if (!exists) value = 0;
    value++;
    // Single hash + lookup instead of TryGetValue + indexer set
}
```

### In-Place Mutation of Struct Values

```csharp
struct Stats { public int Count; public double Total; }

static void AddMeasurement(Dictionary<string, Stats> dict, string sensor, double reading)
{
    ref var stats = ref CollectionsMarshal.GetValueRefOrAddDefault(dict, sensor, out bool exists);
    if (!exists) stats = default;
    stats.Count++;
    stats.Total += reading;
    // No copy, no re-insertion — mutated directly in the dictionary's backing array
}
```

## 3. Bounds Check Elimination Patterns

The JIT removes bounds checks in these patterns:

```csharp
// Pattern 1: Standard ascending loop
for (int i = 0; i < array.Length; i++)
    sum += array[i]; // ✅ No bounds check

// Pattern 2: Length-1 loop (recognized in .NET 5+)
for (int i = 0; i < span.Length - 1; i++)
    if (span[i] > span[i + 1]) return false; // ✅ No bounds check

// Pattern 3: Bitwise masking (value & mask) where mask+1 <= length
ReadOnlySpan<byte> table = stackalloc byte[16]; // length known at JIT time
byte b = table[hash & 0xF]; // ✅ 0xF < 16, no bounds check

// Pattern 4: Explicit range guard
if ((uint)index < (uint)buffer.Length)
    return buffer[index]; // ✅ Guard proves safety

// Pattern 5: Span from known-length source
Span<byte> s = stackalloc byte[4];
s[0] = 1; s[1] = 2; s[2] = 3; s[3] = 4; // ✅ All within known length
```

## 4. Value Type Design for Performance

### Small Structs (≤16 bytes) — Pass by Value

```csharp
// GOOD: 16 bytes, fits in two registers on x64
readonly struct Point3D(float X, float Y, float Z, float W);

// GOOD: Use 'in' for larger readonly structs to avoid copies
static float DistanceSq(in Point3D a, in Point3D b) { ... }
```

### Avoiding Defensive Copies

```csharp
// BAD: Non-readonly struct with 'in' parameter causes defensive copy
struct MutablePoint { public float X; public float Get() => X; }
static float Bad(in MutablePoint p) => p.Get(); // Defensive copy!

// GOOD: Use readonly struct to eliminate defensive copies
readonly struct ImmutablePoint(float X) { public float Get() => X; }
static float Good(in ImmutablePoint p) => p.Get(); // No copy
```

### ref struct for Stack-Only Types

```csharp
// Stack-only type — cannot escape to the heap
ref struct SpanReader
{
    private ReadOnlySpan<byte> _buffer;
    private int _position;

    public SpanReader(ReadOnlySpan<byte> buffer) { _buffer = buffer; _position = 0; }

    public byte ReadByte() => _buffer[_position++];
    public ReadOnlySpan<byte> ReadBytes(int count)
    {
        var slice = _buffer.Slice(_position, count);
        _position += count;
        return slice;
    }
}
```

## 5. Frozen Collections (.NET 8+)

For lookup tables that are built once and read many times:

```csharp
using System.Collections.Frozen;

// Build once
private static readonly FrozenDictionary<string, CommandHandler> s_commands =
    new Dictionary<string, CommandHandler>
    {
        ["help"] = new HelpHandler(),
        ["quit"] = new QuitHandler(),
        ["run"]  = new RunHandler(),
    }.ToFrozenDictionary(StringComparer.OrdinalIgnoreCase);

// Read many — optimized internal structure, faster than Dictionary for reads
if (s_commands.TryGetValue(input, out var handler))
    handler.Execute();
```

### FrozenDictionary Strategy Selection (.NET 8+)

FrozenDictionary/FrozenSet analyzes input data and picks an optimal internal strategy:

```csharp
using System.Collections.Frozen;

// String keys — strategy based on key characteristics
FrozenSet<string> babyNames = new[] { "Olivia", "Emma", "Charlotte", "Amelia", "Sophia" }
    .ToFrozenSet(StringComparer.OrdinalIgnoreCase);
// Type: LengthBucketsFrozenSet — buckets by string length
// "Alexandria" (10 chars) rejected instantly — all names are ≤9 chars

// Compiler-like type lookup — many strings of varying lengths
FrozenSet<string> specialTypes = new[]
{
    "System.Object", "System.String", "System.Int32", "System.Boolean",
    "System.Collections.Generic.IEnumerable`1"
}.ToFrozenSet();
// Type: OrdinalStringFrozenSet_RightJustifiedSubstring
// Hashes only a distinguishing substring, not the full key

// Int-keyed FrozenDictionary — exploits ints being their own hash codes
FrozenDictionary<int, string> errorCodes = new Dictionary<int, string>
{
    [200] = "OK", [404] = "Not Found", [500] = "Server Error"
}.ToFrozenDictionary();
// Skips hash-code deduplication step — int keys are unique hash codes

// Benchmark comparison (10,000 keys):
// Dictionary<int,int>:           14ns per lookup
// ImmutableDictionary<int,int>: 125ns per lookup (AVL tree)
// FrozenDictionary<int,int>:      7ns per lookup (50% faster than Dictionary!)
```

### FrozenSet for Set Membership

```csharp
// FrozenSet is ideal for "is this value allowed?" checks
private static readonly FrozenSet<string> s_reservedWords = new[]
{
    "abstract", "as", "base", "bool", "break", "byte", "case", "catch",
    "char", "class", "const", "continue", "decimal", "default", "delegate"
    // ... all C# reserved words
}.ToFrozenSet(StringComparer.Ordinal);

public static bool IsReserved(string word) => s_reservedWords.Contains(word);
```

## 5b. SearchValues Patterns (.NET 8+)

### Cached Multi-Value Search

```csharp
using System.Buffers;

// Create once — factory picks optimal strategy from 15+ implementations
private static readonly SearchValues<char> s_asciiLettersOrDigits =
    SearchValues.Create("ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789");
private static readonly SearchValues<char> s_lineEndings =
    SearchValues.Create("\n\r\f\u0085\u2028\u2029");
private static readonly SearchValues<byte> s_jsonSpecialBytes =
    SearchValues.Create("\"\\/"u8);

// Use with IndexOfAny, IndexOfAnyExcept, Contains
int FindNextIdentifierChar(ReadOnlySpan<char> text)
    => text.IndexOfAny(s_asciiLettersOrDigits);

int FindFirstNonHexDigit(ReadOnlySpan<char> text)
    => text.IndexOfAnyExcept(SearchValues.Create("0123456789ABCDEFabcdef"));
```

### SearchValues for Protocol Parsing

```csharp
// HTTP header scanning — find special characters in header values
private static readonly SearchValues<byte> s_needsQuoting =
    SearchValues.Create("\"\\\r\n\t "u8);

static bool NeedsQuoting(ReadOnlySpan<byte> headerValue)
    => headerValue.IndexOfAny(s_needsQuoting) >= 0;

// JSON escaped character detection (replaces 200+ lines of Vector<T> code in .NET 7)
private static readonly SearchValues<byte> s_jsonEscape =
    SearchValues.Create("\"\\/\b\f\n\r\t"u8);
```

## 5c. IUtf8SpanFormattable Patterns (.NET 8+)

### Direct UTF-8 Formatting

```csharp
using System.Text;
using System.Text.Unicode;

// Format directly to UTF-8 — no UTF-16 intermediate
Span<byte> buffer = stackalloc byte[128];
int written;

// Numeric types
42.TryFormat(buffer, out written, default, null);              // "42" as UTF-8
3.14159.TryFormat(buffer, out written, "F2", null);            // "3.14" as UTF-8

// DateTime/DateTimeOffset
DateTime.UtcNow.TryFormat(buffer, out written, "O", null);    // ISO 8601 as UTF-8

// Guid (vectorized formatting in .NET 8)
Guid.NewGuid().TryFormat(buffer, out written, "D");            // Guid as UTF-8

// Utf8.TryWrite — interpolated string handler for Span<byte>
if (Utf8.TryWrite(buffer, $"GET /api/items/{itemId} HTTP/1.1\r\n", out written))
{
    ReadOnlySpan<byte> request = buffer[..written]; // Zero-alloc UTF-8 request line
}
```

### CompositeFormat for Repeated Formatting

```csharp
// Pre-parse format strings for hot paths
private static readonly CompositeFormat s_logFmt =
    CompositeFormat.Parse("[{0:HH:mm:ss}] {1}: {2}");

static string FormatLog(DateTime time, string level, string message)
    => string.Format(null, s_logFmt, time, level, message);
    // ~30% faster than string.Format("[{0:HH:mm:ss}] {1}: {2}", ...)
```

## 5d. SearchValues\<string\> Patterns (.NET 9+)

### Multi-String Search

```csharp
using System.Buffers;

// Factory picks algorithm based on input characteristics:
// - 0 inputs: hardcoded "not found"
// - 1 input: SingleStringSearchValuesThreeChars (frequency-based char selection)
// - Short strings, few needles: Rabin-Karp rolling hash
// - Moderate needles (≤8 per bucket): Teddy (vectorized, 16-64 chars at a time)
// - Many/long needles: Aho-Corasick (trie-based finite automaton)

private static readonly SearchValues<string> s_daysOfWeek = SearchValues.Create(
    ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"],
    StringComparison.OrdinalIgnoreCase);

// 105x faster than naive per-position iteration
int idx = text.AsSpan().IndexOfAny(s_daysOfWeek);
bool found = text.AsSpan().ContainsAny(s_daysOfWeek);

// Even 2 strings benefit over two separate Contains calls:
private static readonly SearchValues<string> s_warningError =
    SearchValues.Create(["warning", "error"], StringComparison.OrdinalIgnoreCase);
bool hasIssue = message.AsSpan().ContainsAny(s_warningError);
// Faster because "error" may appear earlier than "warning" — single pass finds either

// Single string also benefits — picks 3 rare characters instead of first+last:
private static readonly SearchValues<string> s_earth =
    SearchValues.Create(["earth"], StringComparison.Ordinal);
int pos = text.AsSpan().IndexOfAny(s_earth);
```

### Regex Integration

```csharp
// .NET 9: All Regex engines (except interpreter) use SearchValues<string>
// for TryFindNextPossibleStartingPosition
[GeneratedRegex("(Monday|Tuesday|Wednesday|Thursday|Friday|Saturday|Sunday)",
    RegexOptions.IgnoreCase)]
private static partial Regex DaysRegex();
// Generated code: IndexOfAny(SearchValues<string>) instead of char-based + manual validation

// Even single-string patterns benefit:
[GeneratedRegex(@"\bearth\b")]
private static partial Regex FindEarth();
// Uses SearchValues.Create(["earth"]) for better search character selection
```

## 6. String Interning and Comparison

```csharp
// Use ordinal comparison for non-linguistic strings (URLs, identifiers, etc.)
bool eq = string.Equals(a, b, StringComparison.Ordinal);           // Fastest
bool eqI = string.Equals(a, b, StringComparison.OrdinalIgnoreCase); // Fast

// Avoid culture-sensitive comparison unless needed for UI text
bool bad = a == b; // Uses Ordinal (OK), but be explicit for clarity

// Use string.GetHashCode(StringComparison) for dictionary keys
var dict = new Dictionary<string, int>(StringComparer.Ordinal);

// Prefer SearchValues<T> (.NET 8+) for repeated IndexOfAny
private static readonly SearchValues<char> s_vowels = SearchValues.Create("aeiouAEIOU");
int idx = str.AsSpan().IndexOfAny(s_vowels); // Vectorized search
```

## 7. Async Best Practices for Performance

### Elide the State Machine When Possible

```csharp
// GOOD: No async state machine allocated when cache hits
public Task<Data> GetDataAsync(string key)
{
    if (_cache.TryGetValue(key, out var data))
        return Task.FromResult(data); // Synchronous, no state machine

    return GetDataSlowAsync(key); // State machine only on slow path
}

private async Task<Data> GetDataSlowAsync(string key)
{
    var data = await _db.QueryAsync(key);
    _cache[key] = data;
    return data;
}
```

### ValueTask Pooling

```csharp
// For methods that complete synchronously most of the time
public async ValueTask<int> ReadAsync(Memory<byte> buffer)
{
    if (_buffered > 0)
        return ReadFromBuffer(buffer.Span); // No allocation

    return await ReadFromStreamAsync(buffer); // Rare async path
}

// Enable experimental pooling via environment variable:
// DOTNET_SYSTEM_THREADING_POOLASYNCVALUETASKS=1
```

### CancellationToken Patterns

```csharp
// Check cancellation without throwing (cheaper than catching OperationCanceledException)
if (cancellationToken.IsCancellationRequested)
    return default;

// Use Task.WhenAny(Task, Task) overload (.NET 5+) instead of params array
await Task.WhenAny(mainTask, timeoutTask); // No array allocation
```

## 8. Interpolated String Patterns (C# 10 / .NET 6+)

### Use DefaultInterpolatedStringHandler for Zero-Boxing Formatting

```csharp
// The compiler automatically uses handlers for $"..." in C# 10+
// But you can also use string.Create with stackalloc for tight paths:
static string FormatPath(int pid)
{
    // Stack buffer avoids even the internal rental from ArrayPool
    return string.Create(null, stackalloc char[256], $"/proc/{(uint)pid}/status");
    // Note: (uint) cast avoids negative-sign formatting code path
}
```

### StringBuilder Now Accepts Interpolated Strings Efficiently

```csharp
var sb = new StringBuilder();
for (int i = 0; i < items.Count; i++)
{
    // C# 10: No temporary string created — appends directly to builder
    sb.Append($"{items[i].Name}: {items[i].Value:F2}");
    sb.AppendLine();
}
```

### MemoryExtensions.TryWrite for Span Formatting

```csharp
Span<char> buffer = stackalloc char[128];
if (buffer.TryWrite($"{timestamp:O}: {level} {message}", out int written))
{
    ReadOnlySpan<char> formatted = buffer[..written];
    // Zero allocations — formatted directly into stack buffer
}
```

## 9. GC-Friendly Patterns

### Object Pooling with ObjectPool\<T\>

```csharp
using Microsoft.Extensions.ObjectPool;

var pool = new DefaultObjectPool<StringBuilder>(new StringBuilderPooledObjectPolicy());

var sb = pool.Get();
try
{
    sb.Append("data");
    return sb.ToString();
}
finally
{
    pool.Return(sb);
}
```

### Pinned Object Heap (POH)

```csharp
// Allocate buffers that need to be pinned for native interop
// POH objects never move — no need for GCHandle or 'fixed'
byte[] nativeBuffer = GC.AllocateArray<byte>(4096, pinned: true);
// Pass to native code freely — address is stable
```

### Reduce Gen2 Collections

- Keep long-lived objects to a minimum
- Avoid large object heap (LOH) fragmentation: reuse large arrays via `ArrayPool`
- Use `GC.TryStartNoGCRegion` for latency-critical sections
- Monitor with `GC.GetGCMemoryInfo()` and `dotnet-counters`

## 10. Portable Vectorization Patterns (.NET 7+)

### Three-Tier Contains with Vector128/Vector256

```csharp
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;
using System.Runtime.Intrinsics;

// Pattern: Vector256 → Vector128 → Scalar fallback
// Works on x64 (SSE2/AVX2), Arm64 (AdvSimd), WASM (PackedSimd)
static bool ContainsByte(ReadOnlySpan<byte> span, byte value)
{
    if (Vector256.IsHardwareAccelerated && span.Length >= Vector256<byte>.Count)
    {
        var target = Vector256.Create(value);
        ref byte pos = ref MemoryMarshal.GetReference(span);
        ref byte end = ref Unsafe.Add(ref pos, span.Length - Vector256<byte>.Count);

        do
        {
            if (Vector256.EqualsAny(target, Vector256.LoadUnsafe(ref pos)))
                return true;
            pos = ref Unsafe.Add(ref pos, Vector256<byte>.Count);
        } while (Unsafe.IsAddressLessThan(ref pos, ref end));

        return Vector256.EqualsAny(target, Vector256.LoadUnsafe(ref end));
    }

    if (Vector128.IsHardwareAccelerated && span.Length >= Vector128<byte>.Count)
    {
        var target = Vector128.Create(value);
        ref byte pos = ref MemoryMarshal.GetReference(span);
        ref byte end = ref Unsafe.Add(ref pos, span.Length - Vector128<byte>.Count);

        do
        {
            if (Vector128.EqualsAny(target, Vector128.LoadUnsafe(ref pos)))
                return true;
            pos = ref Unsafe.Add(ref pos, Vector128<byte>.Count);
        } while (Unsafe.IsAddressLessThan(ref pos, ref end));

        return Vector128.EqualsAny(target, Vector128.LoadUnsafe(ref end));
    }

    foreach (byte b in span)
        if (b == value) return true;
    return false;
}
```

### Why Vector128/256 over platform-specific intrinsics

| Old pattern (platform-specific) | New pattern (portable) |
|---------------------------------|------------------------|
| `if (Sse2.IsSupported) { ... }` | `if (Vector128.IsHardwareAccelerated) { ... }` |
| `if (AdvSimd.IsSupported) { ... }` | Same code — JIT picks optimal instructions |
| Separate SSE2 + AdvSimd implementations | Single `Vector128<T>` implementation |
| Doesn't cover WASM | Automatically covers WASM PackedSimd |

### Four-Tier Vectorization with Vector512 (.NET 8+)

```csharp
// .NET 8 adds Vector512<T> for AVX-512 hardware (64 bytes per iteration)
// Pattern: Vector512 → Vector256 → Vector128 → Scalar
static int CountByte(ReadOnlySpan<byte> data, byte value)
{
    int count = 0;
    ref byte current = ref MemoryMarshal.GetReference(data);

    // Tier 1: AVX-512 — 64 bytes per iteration
    if (Vector512.IsHardwareAccelerated && data.Length >= Vector512<byte>.Count)
    {
        var target = Vector512.Create(value);
        ref byte end = ref Unsafe.Add(ref current, data.Length - Vector512<byte>.Count);
        do
        {
            count += BitOperations.PopCount(
                Vector512.Equals(target, Vector512.LoadUnsafe(ref current))
                    .ExtractMostSignificantBits());
            current = ref Unsafe.Add(ref current, Vector512<byte>.Count);
        } while (Unsafe.IsAddressLessThan(ref current, ref end));
    }
    // Tier 2: AVX2 — 32 bytes per iteration
    else if (Vector256.IsHardwareAccelerated && data.Length >= Vector256<byte>.Count)
    {
        var target = Vector256.Create(value);
        ref byte end = ref Unsafe.Add(ref current, data.Length - Vector256<byte>.Count);
        do
        {
            count += BitOperations.PopCount(
                Vector256.Equals(target, Vector256.LoadUnsafe(ref current))
                    .ExtractMostSignificantBits());
            current = ref Unsafe.Add(ref current, Vector256<byte>.Count);
        } while (Unsafe.IsAddressLessThan(ref current, ref end));
    }
    // Tier 3+4: Vector128 + scalar fallback (same as before)
    // ...
    return count;
}

// JIT unrolling improvements with AVX-512:
// - SequenceEqual unrolled up to 128 bytes (vs 64 bytes without AVX-512)
// - memmove/CopyTo/ToArray unrolled with 512-bit stores
// - Fill operations use zmm registers for faster zeroing
// - ulong-to-double: single vcvtusi2sd instruction (vs multi-instruction in .NET 7)
```

## 11. UTF-8 String Litearls (C# 11 / .NET 7+)

### Zero-Allocation Protocol Constants

```csharp
// Compile-time UTF-8 encoding — stored in PE data section
static ReadOnlySpan<byte> HttpNewLine => "\r\n"u8;
static ReadOnlySpan<byte> ContentTypeJson => "application/json"u8;
static ReadOnlySpan<byte> AuthHeader => "Authorization"u8;

// Use for writing HTTP headers, protocol frames, etc.
outputBuffer.Write(ContentTypeJson);
outputBuffer.Write(HttpNewLine);
```

### Replacing `Encoding.UTF8.GetBytes`

```csharp
// OLD: Runtime encoding + allocation
byte[] bytes = Encoding.UTF8.GetBytes("hello");

// NEW: Compile-time, zero allocation, JIT sees length as constant
ReadOnlySpan<byte> bytes = "hello"u8;
// JIT produces: mov eax, 5 for bytes.Length (constant folded)
```

## 12. IndexOfAnyExcept Patterns (.NET 7+)

### Validate All Elements Match a Condition

```csharp
// Check if entire span is zeros (vectorized):
bool allZero = buffer.IndexOfAnyExcept((byte)0) < 0;

// Check if string is all ASCII whitespace:
bool allWhitespace = text.AsSpan().IndexOfAnyExcept(' ', '\t', '\n', '\r') < 0;

// Check if string is all ASCII digits:
bool allDigits = text.AsSpan().IndexOfAnyExcept("0123456789") < 0;

// Find first non-matching character (trim from start manually):
int firstNonSpace = text.AsSpan().IndexOfAnyExcept(' ');
```

### Used in Regex for Greedy Loops

```csharp
// Pattern: [^abc]* — consume everything except a, b, c
// .NET 7 regex engine generates:
int end = inputSpan.Slice(pos).IndexOfAnyExcept('a', 'b', 'c');
// Vectorized! Much faster than character-by-character loop
```

## 13. AlternateLookup Patterns (.NET 9+)

### Span-Based Dictionary Lookup Without Allocation

```csharp
using System.Runtime.InteropServices;

// Word counting without allocating strings from parsed spans:
var wordCounts = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase);
var lookup = wordCounts.GetAlternateLookup<ReadOnlySpan<char>>();

foreach (Range r in input.AsSpan().Split(' '))
{
    ReadOnlySpan<char> word = input.AsSpan()[r];
    ref int count = ref CollectionsMarshal.GetValueRefOrAddDefault(lookup, word, out bool exists);
    if (!exists) count = 0;
    count++;
}
// Zero string allocation per word — massive reduction for text processing

// Works with any IAlternateEqualityComparer<TAlternate, T> comparer
// Built-in support: StringComparer.Ordinal, OrdinalIgnoreCase
// Also: HashSet<T>.GetAlternateLookup, FrozenDictionary, ConcurrentDictionary
```

### JSON Enum Deserialization

```csharp
// System.Text.Json uses AlternateLookup internally for enum parsing:
// Before .NET 9: allocate string from UTF-8 bytes, then dictionary lookup
// .NET 9: ReadOnlySpan<char> lookup directly into enum cache — no allocation

// You can use the same pattern for your own parsers:
private static readonly FrozenDictionary<string, MyEnum> s_enumMap = ...;
var alt = s_enumMap.GetAlternateLookup<ReadOnlySpan<char>>();
if (alt.TryGetValue(span, out MyEnum value)) { ... }
```

## 14. TensorPrimitives Patterns (.NET 9+)

### Vectorized Bulk Math

```csharp
using System.Numerics.Tensors;

// Element-wise operations — auto-vectorized to Vector128→256→512
float[] source = new float[1024];
float[] destination = new float[1024];

TensorPrimitives.Cosh<float>(source, destination);   // ~10x faster than loop
TensorPrimitives.Exp<float>(source, destination);
TensorPrimitives.Sigmoid<float>(source, destination); // ML activation function

// Reduction operations
float sum = TensorPrimitives.Sum<float>(source);
float dot = TensorPrimitives.Dot<float>(source, destination);
int maxIdx = TensorPrimitives.IndexOfMax<float>(source);

// Distance/similarity for ML embeddings
float cosine = TensorPrimitives.CosineSimilarity<float>(embedding1, embedding2);
int hamming = TensorPrimitives.HammingDistance<byte>(bytes1, bytes2);
// hamming: ~100x faster than manual byte-by-byte comparison loop

// Works with any INumber<T>: int, double, Half, etc.
TensorPrimitives.Add<int>(intSource1, intSource2, intDestination);
```

### Span Splitting Patterns (.NET 9+)

```csharp
// Allocation-free splitting returning Range enumerators
foreach (Range r in path.AsSpan().Split('/'))
{
    ReadOnlySpan<char> segment = path.AsSpan()[r];
    // No string[] or substring allocation
}

// SplitAny with SearchValues
private static readonly SearchValues<char> s_separators = SearchValues.Create(",;|");
foreach (Range r in csvLine.AsSpan().SplitAny(s_separators)) { ... }

// Combine with AlternateLookup for zero-alloc parsing:
var dict = new Dictionary<string, string>(StringComparer.Ordinal);
var alt = dict.GetAlternateLookup<ReadOnlySpan<char>>();
foreach (Range r in headers.AsSpan().Split('\n'))
{
    ReadOnlySpan<char> line = headers.AsSpan()[r];
    int sep = line.IndexOf(':');
    if (sep > 0)
    {
        // No string allocation for key or value lookup
        ReadOnlySpan<char> key = line[..sep].Trim();
        ReadOnlySpan<char> val = line[(sep+1)..].Trim();
        alt[key] = val.ToString(); // Only allocate string for storage
    }
}
```

## 15. Block Cloning and Span Loop Patterns (.NET 10+)

### Span Loop Cloning

```csharp
// .NET 10: JIT applies loop cloning to spans (previously arrays only)
// JIT emits two copies of the loop:
//   Fast path: single length check, then no per-iteration bounds checks
//   Slow path: per-iteration bounds checks (fallback for out-of-range)

void Fill(Span<int> span, int count)
{
    for (int i = 0; i < count; i++)
        span[i] = i;
}
// .NET 9: bounds check on every span[i] — JIT couldn't clone spans
// .NET 10: if (count <= span.Length) → no bounds checks in hot path

// Also works for ReadOnlySpan<T>
int Sum(ReadOnlySpan<int> values)
{
    int sum = 0;
    for (int i = 0; i < values.Length; i++)
        sum += values[i];
    return sum;
}
// Always zero bounds checks: loop var < .Length is provably safe
// But .NET 10 cloning helps when loop bound is external variable
```

### Block Store Merging

```csharp
// JIT merges adjacent stores in cloned fast path
int[] arr = _arr;
arr[0] = 2;  arr[1] = 3;  arr[2] = 5;  arr[3] = 8;
arr[4] = 13; arr[5] = 21; arr[6] = 34; arr[7] = 55;
// .NET 9: 8 individual bounds checks + 8 individual 4-byte stores
// .NET 10: single length check →
//   vbroadcastss + vmovups (8-byte or 16-byte merged stores)
//   Fewer instructions AND no bounds checks in fast path
```

### Try/Finally Loops Can Now Be Cloned

```csharp
// Previously: try/finally in loop body prevented cloning entirely
// Common with: foreach (Dispose in finally), using statements
foreach (var item in span) // foreach wraps with try/finally for IDisposable
{
    Process(item);
}
// .NET 10: try/finally no longer blocks cloning → fast path available

// Also helps any pattern with using:
for (int i = 0; i < count; i++)
{
    using var scope = logger.BeginScope(i);
    DoWork(scope);
}
// .NET 10: loop clone works despite try/finally from using statement
```

## 16. Enumerator Stack Allocation Patterns (.NET 10+)

### Zero-Alloc IEnumerable Foreach

```csharp
// .NET 10: PGO + conditional escape analysis → enumerators stack-allocated
// Even when typed as IEnumerable<T> (interface, not concrete type)

// Pattern: accept IEnumerable<T>, iterate with foreach
static int Sum(IEnumerable<int> values)
{
    int sum = 0;
    foreach (int v in values) sum += v;
    return sum;
}

// Calling with concrete type — JIT devirtualizes + stack-allocates
int[] array = { 1, 2, 3, 4, 5 };
int result = Sum(array);
// .NET 9: heap-allocates SZArrayEnumerator
// .NET 10: JIT inlines Sum, sees array type via PGO,
//   devirtualizes GetEnumerator/MoveNext/Current/Dispose,
//   stack-allocates enumerator → zero allocation

// Also works for List<T>, Stack<T>, Queue<T>, PriorityQueue
List<int> list = [1, 2, 3, 4, 5];
int result2 = Sum(list); // Zero alloc in .NET 10 with PGO
```

### Static Readonly Collection Detection

```csharp
// JIT detects static readonly fields that hold IEnumerable<T>
// and uses the known concrete type for devirtualization

private static readonly IEnumerable<int> s_values = new int[] { 1, 2, 3, 4, 5 };

int SumCached()
{
    int sum = 0;
    foreach (int value in s_values)
        sum += value;
    return sum;
}
// JIT sees s_values is always int[] → re-types → enumerator stack-allocated
// Works without PGO — static analysis sufficient for readonly fields
```

## 17. CollectionsMarshal.AsBytes and BitArray Patterns (.NET 10+)

### Vectorized BitArray Operations

```csharp
using System.Collections;
using System.Numerics.Tensors;
using System.Runtime.InteropServices;

// CollectionsMarshal.AsBytes(BitArray) — direct span over internal storage
BitArray bits1 = new(new byte[128]);
BitArray bits2 = new(new byte[128]);

// Hamming distance for binary embeddings (e.g., SimHash, MinHash)
long distance = TensorPrimitives.HammingBitDistance<byte>(
    CollectionsMarshal.AsBytes(bits1),
    CollectionsMarshal.AsBytes(bits2));

// Population count
long popcount = TensorPrimitives.PopCount<byte>(
    CollectionsMarshal.AsBytes(bits1));

// Bitwise operations at vector speed
Span<byte> b1 = CollectionsMarshal.AsBytes(bits1);
Span<byte> b2 = CollectionsMarshal.AsBytes(bits2);
TensorPrimitives.BitwiseAnd(b1, b2, b1); // In-place AND
TensorPrimitives.BitwiseOr(b1, b2, b1);  // In-place OR
TensorPrimitives.OnesComplement(b1, b1);  // In-place NOT
```

### Frozen Dictionary Integral Key Patterns

```csharp
// .NET 10: Dense integral keys → direct array index instead of hashing
// Works for byte, char, short, int, enum types

// HTTP status code lookup — O(1) array index
FrozenDictionary<HttpStatusCode, string> statusMap =
    Enum.GetValues<HttpStatusCode>().Distinct()
        .ToFrozenDictionary(s => s, s => s.ToString());

string desc = statusMap[HttpStatusCode.OK]; // Direct array index, no hash

// Permission flag lookup — enum key
[Flags] enum Permission { Read = 1, Write = 2, Execute = 4, Admin = 8 }
FrozenDictionary<Permission, string> permNames =
    new Dictionary<Permission, string>
    {
        [Permission.Read] = "Read",
        [Permission.Write] = "Write",
        [Permission.Execute] = "Execute",
        [Permission.Admin] = "Admin"
    }.ToFrozenDictionary();

// Char classification tables
FrozenDictionary<char, TokenType> tokenLookup =
    new Dictionary<char, TokenType>
    {
        ['+'] = TokenType.Plus,
        ['-'] = TokenType.Minus,
        ['*'] = TokenType.Star,
        ['/'] = TokenType.Slash,
    }.ToFrozenDictionary();
// .NET 10: char key → direct array index (no hashing overhead)
```

## 18. GCHandle&lt;T&gt; and Write Barrier Patterns (.NET 10+)

### Typed GC Handles

```csharp
// .NET 10 introduces type-safe GC handles — less error-prone, slightly faster
// Old pattern:
GCHandle handle = GCHandle.Alloc(myArray, GCHandleType.Pinned);
try
{
    IntPtr ptr = handle.AddrOfPinnedObject();
    NativeMethod(ptr, myArray.Length);
}
finally { handle.Free(); }

// New pattern — using statement, type-safe, IDisposable
using PinnedGCHandle<byte[]> pinned = new(myArray);
NativeMethod(pinned.Target, myArray.Length);
// No manual Free(), no GCHandleType enum, no casting

// WeakGCHandle<T> for weak references in interop scenarios
WeakGCHandle<MyService> weakRef = new(service);
if (weakRef.TryGetTarget(out MyService? svc))
    svc.DoWork();

// GCHandle<T> for normal tracking (non-pinned, non-weak)
GCHandle<object> tracked = new(myObject);
object target = tracked.Target; // Type-safe access, no cast
tracked.Dispose();
```

### Write Barrier Elision Patterns

```csharp
// Return buffer optimization — value types with reference fields
// .NET 10 JIT elides write barriers when returning value types
public record struct PersonInfo(string First, string Last, string City);

PersonInfo GetPerson()
    => new(_firstName, _lastName, _city);
// .NET 9: 3× CORINFO_HELP_CHECKED_ASSIGN_REF calls
// .NET 10: 3× direct mov instructions — JIT knows return buffer is on stack

// Stack-allocated objects — no GC write barriers needed
var pair = (name, value); // ValueTuple<string,string> — stack if non-escaping
// .NET 10: reference field writes skip GC write barriers
//   because stack memory is never in managed heap → GC doesn't track it

// Practical tip: prefer value types (struct, record struct, ValueTuple)
// for short-lived data to maximize write barrier elision opportunities
```

## 19. IThreadPoolWorkItem and Zero-Alloc Threading Patterns (.NET Core 3.0+)

### Reusable Zero-Allocation Work Items

```csharp
// Implement IThreadPoolWorkItem for zero-alloc reusable work items
public sealed class PooledWorkItem : IThreadPoolWorkItem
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
        _callback = null; // Clear before invoke to allow reuse
        _state = null;
        cb!(s);
    }
}

// Usage with object pool — zero allocation per work item
var item = objectPool.Get();
item.Initialize(ProcessRequest, requestContext);
ThreadPool.UnsafeQueueUserWorkItem(item, preferLocal: false);
// After Execute completes, return to pool for reuse

// BAD: Allocates a delegate + closure per work item
ThreadPool.QueueUserWorkItem(state => ProcessRequest(state), context);

// GOOD: Reusable work item — zero allocation steady-state
ThreadPool.UnsafeQueueUserWorkItem(pooledItem, preferLocal: false);
```

### Zero-Alloc Channel Pattern

```csharp
// Channels implement IValueTaskSource + IThreadPoolWorkItem internally
// Steady-state read/write allocates nothing
var channel = Channel.CreateUnbounded<WorkItem>(
    new UnboundedChannelOptions { SingleReader = true });

// Producer — zero allocation when channel has capacity
channel.Writer.TryWrite(new WorkItem(data));

// Consumer — zero allocation via reused IValueTaskSource
while (await channel.Reader.WaitToReadAsync())
{
    while (channel.Reader.TryRead(out var item))
        Process(item);
}
```

### Timer Contention Awareness

```csharp
// .NET Core 3.0+ partitions timers into near/far lists automatically
// High-timer-count scenarios (HTTP connection timeouts, retry policies)
// benefit with no code changes — 99% lock contention reduction

// Pattern: Prefer Timer over Task.Delay for repeated timeouts
// Timer reuses its slot; Task.Delay creates new Timer each time
using var timer = new Timer(OnTimeout, state, timeout, Timeout.Infinite);

// For one-shot delays, Task.Delay is fine (24 bytes smaller in .NET Core 3.0)
await Task.Delay(TimeSpan.FromSeconds(5));
```

### CancellationToken.UnsafeRegister

```csharp
// Skip ExecutionContext flow for performance-sensitive internal callbacks
// .Register() captures ExecutionContext — extra allocation + flow cost
// .UnsafeRegister() skips it — faster for library/internal code

token.UnsafeRegister(static (state, ct) =>
{
    var connection = (Connection)state!;
    connection.Abort();
}, connection);
// Use when callback doesn't depend on ambient context (HttpContext, etc.)
```

## 20. Tiered Compilation and Devirtualization Patterns (.NET Core 3.0+)

### static readonly Devirtualization

```csharp
// JIT devirtualizes virtual/interface calls through static readonly fields
// when it can prove the concrete type at Tier-1

// Pattern 1: Base class reference to sealed derived
static readonly Base s_impl = new OptimizedDerived();
int result = s_impl.Process(data);
// Tier-1: virtual dispatch → direct call → inline (if small enough)

// Pattern 2: ArrayPool<T>.Shared — devirtualized in Tier-1
byte[] buf = ArrayPool<byte>.Shared.Rent(4096);
// JIT sees: static readonly ArrayPool<byte> Shared = new TlsOverPerCoreLockedStacks...
// → devirtualizes Rent → inlines TLS fast path
try { /* use buffer */ }
finally { ArrayPool<byte>.Shared.Return(buf); }

// Pattern 3: Interface through static readonly
static readonly IComparer<int> s_comparer = Comparer<int>.Default;
Array.Sort(data, s_comparer);
// Tier-1: IComparer.Compare devirtualized to direct int comparison
```

### beforefieldinit Optimization

```csharp
// BAD: Explicit static constructor prevents beforefieldinit
// JIT must emit a type-init check before every field/method access
class SlowInit
{
    public static readonly int Value = ComputeExpensive();
    static SlowInit() { } // This SINGLE LINE forces per-access checks
}

// GOOD: Field initializers only → beforefieldinit enabled
// JIT can hoist or eliminate type-init checks
class FastInit
{
    public static readonly int Value = ComputeExpensive();
    // No static cctor → JIT freely schedules initialization
}

// Verify with IL disassembly:
// .class ... beforefieldinit FastInit  ← correct
// .class ... SlowInit                  ← missing beforefieldinit = slower
```

### Struct Copy Elimination

```csharp
// JIT eliminates copies when wrapping one struct inside another
ValueTask<int> vt = GetValueAsync();
ValueTaskAwaiter<int> awaiter = vt.GetAwaiter();
// JIT reads fields directly from vt's memory — no struct copy emitted

// Pattern: Small wrapper structs are free at runtime
readonly struct Measurement
{
    private readonly double _value;
    private readonly string _unit;
    public Measurement(double value, string unit) => (_value, _unit) = (value, unit);
    public override string ToString() => $"{_value} {_unit}"; // No copy of Measurement
}
```

## 21. Foundational Span Vectorization Patterns (.NET Core 3.0+)

### BitOperations Hardware Intrinsics

```csharp
using System.Numerics;

// All methods map to single hardware instructions when available
// Use instead of manual bit manipulation loops

// Count set bits — POPCNT instruction
int setBits = BitOperations.PopCount((uint)flags);

// Find highest set bit — used for power-of-2 rounding
int log2 = BitOperations.Log2((uint)value);
uint nextPow2 = 1u << (BitOperations.Log2((uint)(value - 1)) + 1);

// Count trailing zeros — fast "find lowest set bit" 
int lowest = BitOperations.TrailingZeroCount(mask);

// Rotate — ROL/ROR single instruction
uint hash = BitOperations.RotateLeft(hash, 5) ^ newValue;

// Practical: Hash combining using BitOperations
static int CombineHash(int h1, int h2)
    => BitOperations.RotateLeft((uint)h1, 5) + h1 ^ h2; // Same as .NET's internal hash combine
```

### BinaryPrimitives for Endianness

```csharp
using System.Buffers.Binary;

// All compiled to single BSWAP instruction by JIT
int networkOrder = BinaryPrimitives.ReverseEndianness(hostInt);
long reversed = BinaryPrimitives.ReverseEndianness(hostLong);
short swapped = BinaryPrimitives.ReverseEndianness(shortValue);

// Read/write with specific endianness — replaces manual shift-and-mask
ReadOnlySpan<byte> buffer = packet.AsSpan();
int length = BinaryPrimitives.ReadInt32BigEndian(buffer);
long timestamp = BinaryPrimitives.ReadInt64LittleEndian(buffer.Slice(4));

// Write
Span<byte> output = stackalloc byte[8];
BinaryPrimitives.WriteInt32BigEndian(output, length);
BinaryPrimitives.WriteInt64LittleEndian(output.Slice(4), timestamp);
```

### ReadOnlySpan\<byte\> Static Data Pattern

```csharp
// C# 7.3 + .NET Core 3.0: Compiler stores in PE metadata section
// Zero allocation, zero copy — data is a direct pointer into the assembly image

private static ReadOnlySpan<byte> Base64Table => new byte[]
{
    (byte)'A', (byte)'B', (byte)'C', (byte)'D', (byte)'E', (byte)'F',
    (byte)'G', (byte)'H', (byte)'I', (byte)'J', (byte)'K', (byte)'L',
    (byte)'M', (byte)'N', (byte)'O', (byte)'P', (byte)'Q', (byte)'R',
    (byte)'S', (byte)'T', (byte)'U', (byte)'V', (byte)'W', (byte)'X',
    (byte)'Y', (byte)'Z', (byte)'a', (byte)'b', (byte)'c', (byte)'d',
    (byte)'e', (byte)'f', (byte)'g', (byte)'h', (byte)'i', (byte)'j',
    (byte)'k', (byte)'l', (byte)'m', (byte)'n', (byte)'o', (byte)'p',
    (byte)'q', (byte)'r', (byte)'s', (byte)'t', (byte)'u', (byte)'v',
    (byte)'w', (byte)'x', (byte)'y', (byte)'z', (byte)'0', (byte)'1',
    (byte)'2', (byte)'3', (byte)'4', (byte)'5', (byte)'6', (byte)'7',
    (byte)'8', (byte)'9', (byte)'+', (byte)'/'
};

// Use as lookup table — zero allocation per access
byte Encode(int index) => Base64Table[index & 0x3F];

// Also works for small char lookup tables:
private static ReadOnlySpan<byte> HexCharsUpper => "0123456789ABCDEF"u8; // .NET 7+ u8 syntax
```

### Nullable\<T\>.GetValueOrDefault Pattern

```csharp
// .Value emits HasValue check + throw — JIT can't eliminate
int bad = nullableInt.Value; // Always: if (!HasValue) throw

// .GetValueOrDefault() returns default(T) — no throw, smaller codegen
int good = nullableInt.GetValueOrDefault(); // Just returns the value field

// Pattern: Use GetValueOrDefault in perf-critical code, check HasValue separately
if (nullable.HasValue)
{
    int val = nullable.GetValueOrDefault(); // Simpler codegen than .Value
    Process(val);
}
```

## 22. JIT Devirtualization and Boxing Elimination (.NET Core 2.1+)

### EqualityComparer\<T\>.Default Devirtualization

```csharp
// .NET Core 2.1+: JIT treats EqualityComparer<T>.Default getter as intrinsic
// For known value types, the entire virtual dispatch chain is devirtualized + inlined
// Dictionary<int, string> lookups are ~2.5x faster due to this

// Before 2.1: Virtual call through EqualityComparer<int> → GenericEqualityComparer<int>.Equals()
// After 2.1:  Direct inlined comparison — no virtual dispatch, no interface overhead

// This is automatic — but you can verify by checking JIT disassembly:
// Dictionary<int, TValue> operations now emit direct CEE_CEQ for key comparison

// Pattern: Prefer Dictionary<TKey, TValue> for value-type keys without custom comparers
// The default comparer is now optimal for primitive types
var dict = new Dictionary<int, string>(capacity: 1000);
// All lookups benefit automatically from devirtualized Equals + GetHashCode

// Also benefits: HashSet<T>, ConcurrentDictionary<TKey, TValue>, etc.
```

### Enum.HasFlag JIT Intrinsic

```csharp
// .NET Core 2.1+: Enum.HasFlag is a JIT intrinsic — no boxing, ~50x faster
// Before: Boxing enum to object, calling Enum.HasFlag virtual → 48 bytes allocated
// After:  Single AND + CMP — zero allocation, single instruction

[Flags]
enum FilePermissions { Read = 1, Write = 2, Execute = 4 }

// NOW PREFERRED — clean and performant (.NET Core 2.1+)
if (permissions.HasFlag(FilePermissions.Write))
    ApplyWrite();

// OLD WORKAROUND — no longer needed on .NET Core 2.1+
// if ((permissions & FilePermissions.Write) != 0)
//     ApplyWrite();

// BenchmarkDotNet: HasFlag went from ~39ns + 48B alloc to ~0.5ns + 0B alloc
```

### Boxing Elimination for Generic Interface Dispatch

```csharp
// .NET Core 2.1+: JIT eliminates boxing when calling interface methods on
// constrained generic T that is a value type

// The JIT can now optimize this pattern — T is not boxed:
static bool ContainsValue<T>(T[] array, T value) where T : IEquatable<T>
{
    for (int i = 0; i < array.Length; i++)
    {
        // Before 2.1: T boxed to call IEquatable<T>.Equals if T is value type
        // After 2.1:  Direct constrained call — no boxing
        if (array[i].Equals(value))
            return true;
    }
    return false;
}

// Combined with devirtualization: JIT may inline the final Equals call
// for known types like int, resulting in a single CMP instruction
```

### Composite Optimization Pipeline

```csharp
// .NET Core 2.1: Multiple JIT optimizations compose together
// Devirtualization → boxing elimination → inlining → struct promotion → copy propagation

// Example: This method benefits from the full pipeline
static int SumKeys<TKey, TValue>(Dictionary<TKey, TValue> dict)
    where TKey : struct, IEquatable<TKey>
{
    int sum = 0;
    // 1. EqualityComparer<TKey>.Default devirtualized (intrinsic getter)
    // 2. Boxing eliminated (constrained generic)  
    // 3. Equals inlined (after devirt)
    // 4. Struct fields promoted to registers
    // 5. Copies propagated away
    foreach (var kvp in dict)
        sum += kvp.Key.GetHashCode();
    return sum;
}
```

## 23. Async Consolidation and Managed Networking (.NET Core 2.1+)

### Async State Machine 4→1 Allocation

```csharp
// .NET Core 2.1+: Async methods that actually suspend now allocate 1 object instead of 4
// Before: Task + AsyncStateMachineBox + Action delegate + MoveNextRunner = 4 allocations
// After:  Single combined box holds Task + state machine + delegate + runner

// This is completely automatic — no code changes needed
// ~50% allocation reduction for async methods that suspend

// Pattern: Don't avoid async/await for allocation reasons on .NET Core 2.1+
// The overhead is drastically reduced

async Task<int> ProcessAsync(Stream stream)
{
    var buffer = ArrayPool<byte>.Shared.Rent(4096);
    try
    {
        // If this truly suspends, only 1 allocation total (the combined box)
        int read = await stream.ReadAsync(buffer, 0, buffer.Length);
        return ProcessData(buffer.AsSpan(0, read));
    }
    finally
    {
        ArrayPool<byte>.Shared.Return(buffer);
    }
}

// Synchronous fast path: ~30% overhead reduction for async methods that complete synchronously
// ValueTask<T> still preferred for hot paths to avoid even the 1 allocation
```

### CancellationTokenSource Rewrite

```csharp
// .NET Core 2.1: CTS rewritten from lock-free to striped-locking approach
// Result: 2x+ throughput, 50%+ allocation reduction

// Pattern: Safe to create and link CTS freely — much cheaper now
using var cts = new CancellationTokenSource();
using var linkedCts = CancellationTokenSource.CreateLinkedTokenSource(
    externalToken, cts.Token);

// Timer-based cancellation is also improved:
using var timeoutCts = new CancellationTokenSource(TimeSpan.FromSeconds(30));
await ProcessAsync(timeoutCts.Token);

// The rewrite means high-frequency CTS creation (e.g., per-request timeout)
// is significantly cheaper — don't try to pool or reuse CancellationTokenSource
```

### SocketsHttpHandler Configuration

```csharp
// .NET Core 2.1+: SocketsHttpHandler replaces WinHTTP/libcurl with fully managed HTTP
// 12.7x improvement for concurrent HTTPS on Windows
// Consistent behavior across all platforms

// Best practice: Configure once, reuse the HttpClient
var handler = new SocketsHttpHandler
{
    PooledConnectionLifetime = TimeSpan.FromMinutes(5),
    PooledConnectionIdleTimeout = TimeSpan.FromMinutes(2),
    MaxConnectionsPerServer = 20,
    EnableMultipleHttp2Connections = true  // .NET 5+
};

// Use IHttpClientFactory in DI scenarios (recommended)
// Or singleton HttpClient with SocketsHttpHandler for non-DI
var client = new HttpClient(handler);

// Verify SocketsHttpHandler is active (default since .NET Core 2.1):
// Set DOTNET_SYSTEM_NET_HTTP_USESOCKETSHTTPHANDLER=0 to revert (diagnostic only)
```

### String Operations Vectorization (.NET Core 2.1+)

```csharp
// .NET Core 2.1: String comparison and search methods now use SIMD/vectorized paths

// String.Equals — vectorized via Span<T>.SequenceEqual internally
// Significant speedup for long string comparisons
bool isEqual = string.Equals(a, b, StringComparison.Ordinal);

// String.IndexOf / LastIndexOf — vectorized search
int pos = longString.IndexOf('x');       // Vectorized single-char search
int pos2 = longString.IndexOf("needle"); // Vectorized substring search

// String.IndexOfAny — fast paths for 1-3 characters
int first = input.IndexOfAny(new[] { '<', '>', '&' }); // 3-char fast path

// String.ToLower/ToUpper — ASCII fast path (managed, zero alloc when no change)
string lower = input.ToLowerInvariant(); // Returns same instance if already lowercase

// String.Split — uses stackalloc for small index arrays, ArrayPool for larger
string[] parts = line.Split(','); // Internal allocation optimization automatic
```

### Managed Numeric Formatting (.NET Core 2.1+)

```csharp
// .NET Core 2.1: Number parsing and formatting moved from native C++ PAL to managed C#
// Int32.ToString() ~2x throughput, Int32.Parse() >20% improvement
// BigInteger.ToString() ~10x throughput, ~10x allocation reduction

// Span-based TryFormat — format directly into buffers, zero allocation
Span<char> buffer = stackalloc char[20];
if (value.TryFormat(buffer, out int charsWritten))
{
    // Use buffer.Slice(0, charsWritten) — no string allocation
    writer.Write(buffer.Slice(0, charsWritten));
}

// StringBuilder.Append with TryFormat — avoids intermediate string
var sb = new StringBuilder();
sb.Append(intValue);   // Now uses TryFormat internally → direct buffer write
sb.Append(dateValue);  // DateTime also benefits

// String.Format / interpolated strings — uses TryFormat when available
string result = string.Format("{0:N2} items at {1:C}", count, price);
// Each numeric/date argument formatted directly into StringBuilder buffer
```

## 24. Concurrent Collection Rewrites (.NET Core 2.0+)

### ConcurrentQueue\<T\> Circular Buffer Rewrite

```csharp
// .NET Core 2.0: ConcurrentQueue<T> completely rewritten (PR dotnet/corefx#14254)
// Old: Linked list of fixed-size arrays, thrown away after use → heavy GC
// New: Growing circular buffer segments → amortized zero allocation

// Impact: 162 Gen0 → 0 Gen0 for 100M enqueue/dequeue ops
// Serial throughput: ~30% improvement
// Producer-consumer throughput: ~3.5x improvement

// This also benefits ThreadPool (global queue is ConcurrentQueue internally)
var cq = new ConcurrentQueue<int>();
for (int i = 0; i < 100_000_000; i++)
{
    cq.Enqueue(i);
    cq.TryDequeue(out _);
}
// Zero GC pressure — circular buffers grow as needed but aren't discarded

// Key design: Segments increase in size as they're added, reducing
// the number of segments needed. Segments only freeze when enumerated
// or when the circular buffer is completely full.
```

### ConcurrentBag\<T\> Array-Based Work-Stealing

```csharp
// .NET Core 2.0: ConcurrentBag<T> completely rewritten (PR dotnet/corefx#14126)
// Old: Per-element linked list node → every Add allocates
// New: Array-based work-stealing queues → amortized allocation-free

// Impact: 953 Gen0 → 0 Gen0, ~30% throughput improvement
var bag = new ConcurrentBag<int>();
for (int i = 0; i < 100_000_000; i++)
{
    bag.Add(i);       // No node allocation — appends to array
    bag.TryTake(out _);
}

// Each thread has its own array-based deque; stealing reads from other threads' deques
// Arrays grow geometrically — amortized O(1) with no per-element allocation
```

### Lazy\<T\> Steady-State Optimization

```csharp
// .NET Core 2.0: Lazy<T> rewritten (PR dotnet/coreclr#8963)
// Optimized for the common case: .Value accessed many times after initialization
// ~5x improvement for steady-state access

var lazy = new Lazy<int>(() => ExpensiveComputation());
_ = lazy.Value;  // First access: initialization (same cost)

for (int i = 0; i < 1_000_000_000; i++)
    _ = lazy.Value;  // Subsequent: ~5x faster than .NET 4.7

// .NET 4.7: Complex state machine with multiple volatile reads per access
// .NET Core 2.0: Streamlined to minimal checks after initialization
```

## 25. Socket and Primitive Optimizations (.NET Core 2.0+)

### SocketAsyncEventArgs Synchronous Completion

```csharp
// .NET Core 2.0: PR dotnet/corefx#15141
// Old: Only FAILED async ops completed synchronously (returned false)
// New: ALL async ops that complete immediately return synchronously

// This is a critical path for high-throughput socket servers
// 1M async send/receive operations on connected sockets:
// .NET 4.7:      ~20.5s, 42 Gen0 → task is allocated for every completion
// .NET Core 2.0: ~5.6s,  0 Gen0 → synchronous path avoids Task allocation

// NetworkStream benefits compound:
// WriteAsync + CopyToAsync: ~5x throughput, 220 Gen0 → 0 Gen0
// SslStream layered on top: ~3.7x throughput, 85% GC reduction

// Pattern: Use SocketAsyncEventArgs for high-throughput socket I/O
var saea = new SocketAsyncEventArgs();
saea.SetBuffer(buffer, 0, buffer.Length);
saea.Completed += OnCompleted;

// If SendAsync returns false → completed synchronously, no callback
if (!socket.SendAsync(saea))
    ProcessSend(saea); // Handle inline — no Task, no GC
```

### SpinLock Fast-Fail Path

```csharp
// .NET Core 2.0: PR dotnet/coreclr#6952
// TryEnter(0) = "take the lock if free, otherwise fail immediately"
// Common in lock-free algorithms for optimistic locking

var spinLock = new SpinLock(enableThreadOwnerTracking: false);
bool lockTaken = false;

// Try to acquire — fail immediately if contended
spinLock.TryEnter(0, ref lockTaken);
if (lockTaken)
{
    try { /* critical section */ }
    finally { spinLock.Exit(); }
}
else
{
    // Fall back to other strategy
}
// .NET 4.7: ~2.3s for 100M contended TryEnter(0) calls
// .NET Core 2.0: ~0.39s → ~6x faster fail path
```

### LINQ Optimization Patterns

```csharp
// .NET Core 2.0: Many LINQ operators rewritten for better algorithmic complexity

// Concat chains: Use freely — now O(N) instead of O(N²)
IEnumerable<int> result = sources.Aggregate(
    Enumerable.Empty<int>(), Enumerable.Concat);
// .NET 4.7: ~4.12s for 10K enumerables → .NET Core 2.0: ~0.14s (~30x)

// OrderBy + Skip/Take + First: Partial sort optimization
int nthElement = data.OrderBy(x => x.Key).Skip(4).First();
// .NET 4.7: ~1.39s → .NET Core 2.0: ~0.18s (~8x, avoids full sort)

// ToList with known-length sources: Pre-allocates exact capacity
var list = Enumerable.Range(0, 10_000_000).Select(i => i).ToList();
// .NET 4.7: ~0.13s → .NET Core 2.0: ~0.035s (~4x)

// ToArray: Better buffer growth strategy with fewer intermediate copies
int[] arr = Enumerable.Range(0, 100_000_000).ToArray();
// .NET 4.7: ~1.05s, 2 Gen2 → .NET Core 2.0: ~0.17s, 1 Gen2 (~6x)
```

### DateTime "o"/"r" Format Optimization

```csharp
// .NET Core 2.0: PR dotnet/coreclr#7836 ("o") and #7891 ("r")
// Specialized formatters for round-trip and RFC1123 date patterns

var dt = DateTime.UtcNow;
string roundTrip = dt.ToString("o"); // 2017-06-07T12:34:56.7890123Z
string rfc1123 = dt.ToString("r");   // Wed, 07 Jun 2017 12:34:56 GMT

// .NET 4.7:      ~3.6s, 950 Gen0 for 10M iterations
// .NET Core 2.0: ~1.4s, 88 Gen0 → ~3x faster, ~90% allocation reduction

// Pattern: These formats are heavily used in HTTP headers and logging
// The optimization makes them essentially free in hot paths
```
