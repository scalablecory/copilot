# .NET 7 Performance Patterns Reference

Detailed patterns and code examples for .NET 7 performance improvements. Distilled from Stephen Toub's [Performance Improvements in .NET 7](https://devblogs.microsoft.com/dotnet/performance_improvements_in_net_7/).

## 1. On-Stack Replacement (OSR)

OSR allows the JIT to replace a method *while it's executing on the stack*. This solves the tiered compilation gap for long-running methods with loops:

```csharp
// Before .NET 7: Methods with loops either:
// a) Used Tier-0 (unoptimized) for their entire lifetime, OR
// b) Required DOTNET_TC_QuickJitForLoops=1 (also stayed unoptimized)

// .NET 7: OSR is enabled by default
// - Loops are instrumented with iteration counters (default threshold: 1000)
// - When threshold is hit, JIT compiles Tier-1 (optimized) version
// - Execution transfers seamlessly to the optimized method mid-loop
// - The optimized version benefits from inlining, SIMD, bounds-check elimination

class Program
{
    static readonly bool Is64Bit = Environment.Is64BitProcess;

    // In Tier-0: Loads Is64Bit from static field every call
    // In Tier-1 (after OSR tiering): Is64Bit treated as const true,
    //   method becomes `mov eax, 1; ret` (6 bytes total)
    [MethodImpl(MethodImplOptions.NoInlining)]
    static bool Test() => Is64Bit;
}
```

### Pattern: Gate code with `static readonly bool` for zero-cost feature checks

```csharp
static class FeatureFlags
{
    // Set once at startup; in Tier-1, JIT treats as const
    internal static readonly bool s_hasTimeout =
        AppContext.GetData("REGEX_DEFAULT_MATCH_TIMEOUT") is TimeSpan t
        && t != Timeout.InfiniteTimeSpan;
}

// This entire block is eliminated as dead code in Tier-1 if s_hasTimeout is false:
if (FeatureFlags.s_hasTimeout)
{
    CheckTimeout();
}
```

### Key environment variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `DOTNET_TC_QuickJitForLoops` | `1` (.NET 7+) | Enable Tier-0 for loop methods |
| `DOTNET_TC_OnStackReplacement_InitialCounter` | `1000` | Iterations before OSR triggers |
| `DOTNET_JitDisasm=Method:Name` | — | Dump generated assembly for a method |
| `DOTNET_JitDisasmSummary=1` | — | List all JIT-compiled methods with tier info |

## 2. Dynamic PGO — Major Improvements (Still Opt-In)

Dynamic PGO was significantly improved in .NET 7 but remains opt-in via `DOTNET_TieredPGO=1` or `<TieredPGO>true</TieredPGO>` in the .csproj (it was also opt-in in .NET 6). It becomes **on by default in .NET 8**. Combined with the new OSR support, PGO can now apply to all methods including those with loops.

### Guarded Devirtualization (GDV) for Delegates

New in .NET 7: PGO can devirtualize delegate invocations, not just interface/virtual calls:

```csharp
// Without PGO: delegate.Invoke() — indirect call through function pointer
// With PGO: JIT checks if delegate target matches the profiled target.
//   If match → inlines the body directly (fast path)
//   If mismatch → falls back to normal indirect call (slow path)

static int Sum(int[] values, Func<int, int> func)
{
    int sum = 0;
    foreach (int value in values)
        sum += func(value);
    return sum;
}

// Called as: Sum(array, i => i * 42)
// PGO Tier-1 assembly for the hot loop:
//   imul r15d, edx, 42    ← inlined! No delegate Invoke overhead
```

### GDV Type-Check Hoisting in Loops

```csharp
// PGO + loop hoisting: type check is moved BEFORE the loop
static void DoWork(IPrinter printer)
{
    for (int j = 0; j < 123; j++)
        printer.Print(j);  // Interface call
}

// With PGO, if printer is always BlankPrinter:
// 1. Type check done once before the loop
// 2. Loop body uses direct call to BlankPrinter.Print (inlined)
// 3. Fallback slow-path loop handles any other type
```

## 3. Bounds Check Elimination Improvements

### Constant strings and RVA statics

```csharp
// .NET 7 JIT: Knows the length of constant strings at compile time
// → eliminates bounds checks when index is range-checked against known length
[Benchmark]
[Arguments(1)]
public char GetChar(int i)
{
    const string Text = "hello"; // JIT knows Length == 5
    return (uint)i < Text.Length ? Text[i] : '\0';
    // .NET 6: 56 bytes of asm with bounds check
    // .NET 7: 29 bytes of asm, no bounds check
}
```

### Bitmap lookup pattern (used heavily in Regex)

```csharp
// Pattern: value >> 4 indexes into a bitmap string, then bit-test the char
// The JIT now proves: value < 128 → value >> 4 < 8 → always in bounds
[Benchmark]
[Arguments('a')]
public bool IsInSet(char c) =>
    c < 128 && ("\0\0\x03\xff\xfe\x87\xfe\x07"[c >> 4] & (1 << (c & 0xF))) != 0;
    // .NET 7: No bounds check, no RNGCHKFAIL — 51 bytes vs 75 bytes
```

### Cheaper indexing: `mov` instead of `movsxd`

```csharp
// When JIT proves an index is non-negative (e.g., after a bounds check),
// it uses `mov eax, edx` (zero-extend) instead of `movsxd rax, edx` (sign-extend)
// Slightly cheaper instruction — matters in tight loops
static int Get(int[] values, int i) => values[i];
```

## 4. Loop Optimizations

### Invariant Hoisting in Nested Loops

```csharp
// .NET 7: JIT hoists loop-invariant computations to the correct nesting level
static int ComputeIndex(int i, int j, int k, int l)
    => i * 1000 + j * 100 + k * 10 + l;

// With 4 nested loops from 0..9:
// .NET 6: `imul` instructions for all 4 multiplications inside innermost loop
// .NET 7: i*1000 hoisted to loop 1, j*100 hoisted to loop 2, k*10 hoisted to loop 3
//         Inner loop only does addition
```

### Loop Cloning for Backwards Iteration

```csharp
// .NET 7: Loop cloning now applies to backward iteration patterns
// Two copies of the loop: fast path (no bounds checks) and slow path (with checks)
static int LastIndexOf(int[] array, int value, int startIndex)
{
    for (int i = startIndex; i >= 0; i--)
        if (array[i] == value) return i;
    return -1;
}
// .NET 6: Bounds check on every iteration
// .NET 7: Loop cloned — bounds-check-free fast path with fallback
```

## 5. Portable Vectorization with Vector128/Vector256

.NET 7 is the release where `Vector128<T>` and `Vector256<T>` became the preferred vectorization approach, replacing direct SSE2/AVX2/AdvSimd usage:

```csharp
// Pattern: Three-tier vectorization with fallback
static bool Contains(ReadOnlySpan<byte> haystack, byte needle)
{
    // Tier 1: Vector256 (x64 with AVX2, or future 256-bit platforms)
    if (Vector256.IsHardwareAccelerated && haystack.Length >= Vector256<byte>.Count)
    {
        Vector256<byte> target = Vector256.Create(needle);
        ref byte start = ref MemoryMarshal.GetReference(haystack);
        ref byte endMinusOne = ref Unsafe.Add(ref start,
            haystack.Length - Vector256<byte>.Count);

        ref byte current = ref start;
        do
        {
            if (Vector256.EqualsAny(target, Vector256.LoadUnsafe(ref current)))
                return true;
            current = ref Unsafe.Add(ref current, Vector256<byte>.Count);
        } while (Unsafe.IsAddressLessThan(ref current, ref endMinusOne));

        return Vector256.EqualsAny(target, Vector256.LoadUnsafe(ref endMinusOne));
    }

    // Tier 2: Vector128 (x64 SSE2, Arm64 AdvSimd, WASM PackedSimd)
    if (Vector128.IsHardwareAccelerated && haystack.Length >= Vector128<byte>.Count)
    {
        Vector128<byte> target = Vector128.Create(needle);
        ref byte start = ref MemoryMarshal.GetReference(haystack);
        ref byte endMinusOne = ref Unsafe.Add(ref start,
            haystack.Length - Vector128<byte>.Count);

        ref byte current = ref start;
        do
        {
            if (Vector128.EqualsAny(target, Vector128.LoadUnsafe(ref current)))
                return true;
            current = ref Unsafe.Add(ref current, Vector128<byte>.Count);
        } while (Unsafe.IsAddressLessThan(ref current, ref endMinusOne));

        return Vector128.EqualsAny(target, Vector128.LoadUnsafe(ref endMinusOne));
    }

    // Tier 3: Scalar fallback
    for (int i = 0; i < haystack.Length; i++)
        if (haystack[i] == needle) return true;
    return false;
}
```

### Key APIs on Vector128/Vector256

| Method | Purpose |
|--------|---------|
| `Vector128.Create(value)` | Broadcast scalar to all lanes |
| `Vector128.LoadUnsafe(ref T)` | Load from managed ref |
| `Vector128.EqualsAny(a, b)` | True if any lane matches |
| `Vector128.Equals(a, b)` | Per-lane equality mask |
| `Vector128.ExtractMostSignificantBits()` | Convert mask to uint bitmask |
| `Vector128.Shuffle(v, indices)` | Cross-platform lane permute |

### Benefits over platform-specific intrinsics

- Single implementation works on x64, Arm64, WASM, and future platforms
- No `#if` or platform checks needed — JIT emits optimal instructions per architecture
- Many `IndexOf`/`SequenceEqual` internal methods were rewritten using these in .NET 7

## 6. Regex Source Generator — `[GeneratedRegex]`

The biggest new feature in .NET 7's regex engine:

```csharp
using System.Text.RegularExpressions;

// Attribute-based: generates a Scan method with C# code at compile time
[GeneratedRegex(@"[\w]+://[^/\s?#]+[^\s?#]+(?:\?[^\s#]*)?(?:#[^\s]*)?")]
private static partial Regex UrlPattern();

// Comparable to RegexOptions.Compiled but:
// - Works with Native AOT (Compiled is a no-op under AOT)
// - Generated code is inspectable and debuggable
// - Leverages latest JIT optimizations, IndexOf-based searching

// New span-based matching — zero allocation:
foreach (ValueMatch m in UrlPattern().EnumerateMatches(input.AsSpan()))
{
    ReadOnlySpan<char> matched = input.AsSpan(m.Index, m.Length);
    // No Match object allocation per match
}
```

### Internal optimizations in .NET 7 regex

| Optimization | Description |
|-------------|-------------|
| IndexOf-based forward search | Uses vectorized `IndexOf`/`IndexOfAny` to skip ahead |
| Substring algo (two-character trick) | Searches for first+last char at known offsets simultaneously |
| Auto-atomicity | Analyzer detects when alternations/loops can't backtrack |
| `IndexOfAnyExcept` in loops | `[^a-c]*` uses `IndexOfAnyExcept('a','b','c')` |
| `LastIndexOf` in backtracking | `.*abc` backtracks with `LastIndexOf("abc")` |
| Atomic switch lowering | Atomic alternations with unique first chars → `switch` |
| ASCII helpers (`char.IsAsciiLetterOrDigit`) | Cleaner generated code using new helpers |

## 7. Native AOT

Ahead-of-time compilation produces native binaries with no JIT dependency:

```xml
<!-- Minimal Native AOT publishing -->
<PropertyGroup>
    <PublishAot>true</PublishAot>
</PropertyGroup>

<!-- Aggressive size reduction -->
<PropertyGroup>
    <InvariantGlobalization>true</InvariantGlobalization>
    <UseSystemResourceKeys>true</UseSystemResourceKeys>
    <IlcOptimizationPreference>Size</IlcOptimizationPreference>
    <IlcGenerateStackTraceData>false</IlcGenerateStackTraceData>
    <DebuggerSupport>false</DebuggerSupport>
</PropertyGroup>
```

### AOT vs JIT implications for performance

| Feature | JIT | Native AOT |
|---------|-----|------------|
| Dynamic PGO | Yes — profile at runtime | No — use static analysis instead |
| `RegexOptions.Compiled` | Uses reflection emit | No-op — use `[GeneratedRegex]` |
| Whole-program devirtualization | Limited (GDV with PGO) | Full — linker sees all call sites |
| JSON serialization | Reflection emit for fast path | Use `JsonSerializerContext` source gen |
| Startup time | Tiered: fast Tier-0, then optimize | Native speed immediately |
| Steady-state throughput | Best (PGO + OSR) | Good (static optimization only) |

### Pattern: Feature detection for JIT vs AOT

```csharp
if (RuntimeFeature.IsDynamicCodeCompiled)
{
    // JIT: Can use reflection emit, DynamicMethod, etc.
}
else
{
    // Native AOT: Must use ahead-of-time code paths
}
```

## 8. `LibraryImport` Source Generator

Replaces `[DllImport]` with compile-time marshaling code generation:

```csharp
// OLD: DllImport — runtime-generated IL stub, not AOT-friendly
[DllImport("advapi32", CharSet = CharSet.Unicode, SetLastError = true)]
static extern bool LookupAccountSid(
    string systemName, byte[] sid, StringBuilder name, ...);

// NEW: LibraryImport — compile-time generated, AOT-friendly
[LibraryImport("advapi32", StringMarshalling = StringMarshalling.Utf16,
    SetLastError = true)]
private static partial bool LookupAccountSid(
    string systemName, ReadOnlySpan<byte> sid, Span<char> name, ...);
```

### Key benefits

- **AOT-compatible**: No reflection emit needed for marshaling stubs
- **Span support**: `{ReadOnly}Span<T>` parameters are directly supported
- **Inspectable**: Generated code visible in IDE (navigate to generated source)
- **Analyzers included**: IDE suggests converting `[DllImport]` → `[LibraryImport]`

## 9. Generic Math / INumber\<T\>

Static abstract interface members enable type-safe numeric algorithms:

```csharp
using System.Numerics;

// Single implementation for all number types — no boxing, no dispatch overhead
static T Average<T>(ReadOnlySpan<T> values) where T : INumber<T>
{
    T sum = T.Zero;
    foreach (T value in values)
        sum += value;
    return sum / T.CreateChecked(values.Length);
}

// Operators + Zero/One/MinValue/MaxValue resolved by JIT at monomorphization time
// No virtual dispatch — JIT generates specialized code for each T
```

### Key interfaces

| Interface | Purpose |
|-----------|---------|
| `INumber<T>` | All numeric operations |
| `IAdditionOperators<T,T,T>` | `+` operator |
| `IComparisonOperators<T,T,bool>` | `<`, `>`, `<=`, `>=` |
| `IBinaryInteger<T>` | Integer operations (shift, popcount) |
| `IFloatingPointIeee754<T>` | IEEE 754 float operations |
| `IMinMaxValue<T>` | `MinValue` / `MaxValue` |

### Impact on LINQ

```csharp
// .NET 7 LINQ internally uses generic math to deduplicate
// Sum/Average/Min/Max for int/long/float/double/decimal
// Result: fewer methods to maintain, same (or better) performance

// Additionally, Min<T> and Max<T> for int[]/long[] are now vectorized:
int min = array.Min();  // Uses Vector<int> for arrays/lists
int max = array.Max();  // ~7x faster for large arrays
```

## 10. ref Fields and `scoped` Keyword (C# 11)

`Span<T>` and `ReadOnlySpan<T>` now use `ref` fields instead of the internal `ByReference<T>` wrapper:

```csharp
// Before .NET 7: Span<T> internally used ByReference<T> — a special runtime type
// .NET 7: Span<T> uses a real ref field
public readonly ref struct Span<T>
{
    internal readonly ref T _reference; // ref field!
    private readonly int _length;
}

// This enables new custom ref struct patterns:
ref struct SpanWriter
{
    private readonly Span<char> _chars;
    private int _length;

    public SpanWriter(Span<char> destination) => _chars = destination;

    // scoped: guarantees the span won't escape this method
    public void Write(scoped ReadOnlySpan<char> value)
    {
        value.CopyTo(_chars.Slice(_length));
        _length += value.Length;
    }

    public ReadOnlySpan<char> AsSpan() => _chars[.._length];
}

// Usage with stackalloc — safe because scoped prevents escape:
var writer = new SpanWriter(stackalloc char[128]);
writer.Write("hello ");
writer.Write("world");
Console.WriteLine(writer.AsSpan().ToString());
```

## 11. New Span APIs: `IndexOfAnyExcept` and Friends

.NET 7 added `IndexOfAnyExcept` / `LastIndexOfAnyExcept` — vectorized search for elements NOT in a set:

```csharp
// Check if all bytes are zero (fast, vectorized):
bool allZero = data.AsSpan().IndexOfAnyExcept((byte)0) < 0;
// .NET 6: manual foreach loop
// .NET 7: Vectorized — 35x faster for 1024 bytes

// Check if string is all ASCII digits:
bool allDigits = text.AsSpan().IndexOfAnyExcept("0123456789") < 0;

// Used extensively in Regex engine for loop optimization:
// Pattern [^a-c]* → IndexOfAnyExcept('a', 'b', 'c')
```

### Improved IndexOf for substrings (SIMD-friendly algorithm)

```csharp
// .NET 7 uses a two-character search algorithm for IndexOf("substring"):
// Instead of searching for just the first char, it searches for
// first char AND last char at the expected distance simultaneously.
// This dramatically reduces false positives.

// Example: str.IndexOf("hello")
// Searches for 'h' AND 'o' (4 chars apart) at the same time
// Much faster than finding every 'h' and then doing SequenceEqual

string text = GetLargeText();
int pos = text.IndexOf("elementary"); // ~4x faster in .NET 7
```

### IndexOf for `Span<T>` with value types

```csharp
// .NET 7: IndexOf<T> is now vectorized for value types with IEquatable<T>
// Applies to: int, long, short, byte, char, etc.
int[] data = new int[1000];
int pos = data.AsSpan().IndexOf(42);
// .NET 6: Scalar loop
// .NET 7: Vectorized with Vector<int> — significantly faster
```

## 12. StringBuilder Improvements

`StringBuilder` internals were rewritten to use `ref`-based helpers instead of pinning pointers:

```csharp
// Before .NET 7: Append(string) worked via pinning pointer
// fixed (char* ptr = value) { Append(ptr, value.Length); }
// This pinned the string — prevented GC from moving it

// .NET 7: Uses ref-based helper
// Append(ref Unsafe.Add(ref value.GetRawStringData(), startIndex), count)
// Benefits:
// 1. No more pinning — GC can freely compact the heap
// 2. Fast path optimization now applies to Span<char> and char[] too (not just string)
// 3. Less overhead, better throughput

// StringBuilder.Insert for ISpanFormattable (no ToString allocation)
var sb = new StringBuilder();
sb.Insert(0, 12345);
// .NET 7: Formats into stackalloc buffer, then copies — no string allocation
```

## 13. `Stopwatch.GetElapsedTime` — Allocation-Free Timing

```csharp
// OLD: Allocates a Stopwatch object
Stopwatch sw = Stopwatch.StartNew();
// ... work ...
TimeSpan elapsed = sw.Elapsed;

// NEW (.NET 7+): Zero allocation, static API
long timestamp = Stopwatch.GetTimestamp();
// ... work ...
TimeSpan elapsed = Stopwatch.GetElapsedTime(timestamp);
```

## 14. JSON Improvements

### Global type-info cache

```csharp
// .NET 6: Creating new JsonSerializerOptions every call → 621x slower than cached
// .NET 7: Global cache for type info → only 3.6x slower (still recommend caching)
JsonSerializer.Serialize(obj, new JsonSerializerOptions()); // Now much less painful

// Best practice: Still use a cached options instance
private static readonly JsonSerializerOptions s_options = new();
```

### Source generator instance method optimization

```csharp
// .NET 7: Source generator emits instance methods instead of static methods
// Delegate invocations for instance methods are slightly faster than for statics
// (Instance delegates can be invoked with fewer instructions)

// Also: JsonSerializer now pools Utf8JsonWriter and IBufferWriter allocations
// → fewer allocations per Serialize call
```

## 15. Diagnostic Environment Variables for Performance Tuning

| Variable | Purpose |
|----------|---------|
| `DOTNET_JitDisasm=ClassName:MethodName` | Dump JIT-generated assembly for a specific method |
| `DOTNET_JitDisasmSummary=1` | List all JIT-compiled methods with tier and code size |
| `DOTNET_TieredPGO=1` | Enable dynamic PGO (opt-in in .NET 7; default in .NET 8+) |
| `DOTNET_TC_QuickJitForLoops=1` | Enable Tier-0 for methods with loops (default in .NET 7+) |
| `DOTNET_TC_OnStackReplacement_InitialCounter=N` | Set OSR iteration threshold (default: 1000) |
| `DOTNET_ReadyToRun=0` | Disable R2R to force all methods through tiered compilation |
| `DOTNET_JitDisasmWithGC=1` | Include GC info in disassembly output |

```bash
# Example: See assembly for a hot method
DOTNET_JitDisasm="MyClass:HotMethod" dotnet run -c Release

# See all compiled methods and their tiers
DOTNET_JitDisasmSummary=1 dotnet run -c Release 2>&1 | grep "Tier1"
```
