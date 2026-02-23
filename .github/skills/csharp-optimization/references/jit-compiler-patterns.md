# C# Performance: JIT, PGO & Compiler Optimization Patterns

> Part of the [csharp-optimization](../SKILL.md) skill. Covers bounds check elimination, JIT hints, PGO, tiered compilation, constant folding, escape analysis, deabstraction, and Non-GC Heap patterns.

## Avoiding Bounds Checks

The JIT eliminates bounds checks when it can prove safety. Help it:

```csharp
// GOOD: JIT sees standard for-loop pattern and removes bounds checks
for (int i = 0; i < array.Length; i++)
    Use(array[i]); // No bounds check

// GOOD: JIT recognizes masking pattern — (value & 0xF) is always < 16
ReadOnlySpan<byte> table = /* length 16 */;
byte b = table[value & 0xF]; // No bounds check in .NET 5+

// GOOD: JIT sees guard check covers subsequent access
if ((uint)index < (uint)span.Length)
    return span[index]; // No bounds check

// BAD: JIT cannot prove safety across method boundaries without inlining
int Get(int[] arr, int i) => arr[i]; // Bounds check always emitted
```

**`[MethodImpl(MethodImplOptions.AggressiveInlining)]`** — Enables cross-method bounds check elimination:

```csharp
[MethodImpl(MethodImplOptions.AggressiveInlining)]
private static ref T GetRef(T[] array, int index) =>
    ref Unsafe.Add(ref MemoryMarshal.GetArrayDataReference(array), (nint)(uint)index);
```

**.NET 10 switch-case assertions** — The JIT creates assertions from `switch` targets, so each case body knows the switch value. This eliminates *all* bounds checks when switching on `span.Length` and indexing:

```csharp
// .NET 10: Zero bounds checks — JIT knows span.Length in each case
int Sum(ReadOnlySpan<int> span) => span.Length switch
{
    0 => 0,
    1 => span[0],                       // JIT: length≥1, safe
    2 => span[0] + span[1],             // JIT: length≥2, safe
    3 => span[0] + span[1] + span[2],   // JIT: length≥3, safe
    _ => -1
};
// .NET 9: 6 bounds checks emitted; .NET 10: 0
```

**.NET 10 block cloning for span loops** — The JIT clones loops over spans (not just arrays), emitting a fast path without bounds checks and a slow path with them:

```csharp
// .NET 10: Span loops get the same cloning optimization as array loops
void Fill(Span<int> span, int count)
{
    for (int i = 0; i < count; i++)
        span[i] = i;
    // JIT: if count ≤ span.Length → fast clone (no bounds checks per iteration)
    //      else → slow clone (bounds check each iteration)
}
```

## JIT Optimization Hints and Profile-Guided Optimization

**On-Stack Replacement (OSR) (.NET 7+)** — Methods with long-running loops now participate in tiered compilation. OSR re-compiles a method *while it's executing*, transferring stack state to the optimized version:

```csharp
// Before .NET 7: Methods with loops skipped tiered compilation by default
// because they'd stay at Tier-0 (unoptimized) for their entire lifetime.
// .NET 7: OSR detects hot loops (default: 1000 iterations), recompiles
// to Tier-1 (fully optimized), and jumps to the new code mid-execution.

// OSR enables:
// - Tier-0 for ALL methods (fast startup), then Tier-1 when hot (max throughput)
// - static readonly fields treated as const in Tier-1 (dead-code elimination)
// - PGO to apply to loop-heavy methods that only execute once

// Pattern: Use static readonly bool to gate code — JIT eliminates in Tier-1
static readonly bool s_hasFeature = AppContext.GetData("MyFeature") is true;
if (s_hasFeature) { /* eliminated entirely in Tier-1 if false */ }
```

**Profile-Guided Optimization (PGO)** — On by default in .NET 8+; guarded devirtualization, delegate devirtualization, and hot-path optimization:

```csharp
// .NET 8+: Dynamic PGO is on by default
// .NET 6–7: Opt-in via DOTNET_TieredPGO=1 (significantly improved in .NET 7 with OSR)

// PGO enables:
// - Guarded devirtualization: interface/virtual calls become direct calls for common types
// - Delegate devirtualization (.NET 7+): delegate targets are inlined when PGO shows one target dominates
// - Type-check hoisting: GDV type checks are lifted out of loops
// - Hot loop optimizations: switch cases reordered by frequency
// - Inlining decisions based on actual call-site profiling
// - .NET 9: PGO for casts — profiles types seen at `is`/`as` sites, speculates common type
// - .NET 9: PGO for integer values — profiles common lengths for Buffer.Memmove/SequenceEqual,
//   enabling length-specific unrolling/vectorization

// Example: PGO devirtualizes delegates — imul inlined instead of delegate Invoke:
static int Sum(int[] values, Func<int, int> func)
{
    int sum = 0;
    foreach (int value in values)
        sum += func(value); // With PGO: direct call + inlined body
    return sum;
}
// Profile shows func=i=>i*42 → JIT emits `imul r15d, edx, 42` directly

// .NET 9: PGO profiled cast — speculates most-common type at cast site
bool IsTests(object obj) => obj is Tests;
// JIT emits: cmp [obj+MethodTable], expectedType → fast path for common type
```

**SkipLocalsInit** — Skip zero-initialization of locals (requires `unsafe` context):

```csharp
[module: SkipLocalsInit] // Apply to entire assembly

// Or per-method
[SkipLocalsInit]
static unsafe void ProcessData() { ... }
```

**AggressiveInlining / NoInlining** — Control JIT inlining decisions:

```csharp
// Force inline for small, hot methods
[MethodImpl(MethodImplOptions.AggressiveInlining)]
private static int FastHelper(int x) => x * 2;

// Prevent inline for cold/error paths (keeps hot path code small)
[MethodImpl(MethodImplOptions.NoInlining)]
private static void ThrowHelper() => throw new InvalidOperationException();
```

**AggressiveOptimization** — Request Tier-1 JIT immediately (skip Tier-0):

```csharp
[MethodImpl(MethodImplOptions.AggressiveOptimization)]
public void HotLoop() { ... }
```

**Const patterns the JIT recognizes:**

```csharp
// JIT folds typeof(T).IsValueType to a constant
if (typeof(T).IsValueType) { /* dead-code-eliminated for ref types */ }

// JIT folds "str".Length to a constant
if ("hello".Length == 5) { /* always true, branch eliminated */ }

// JIT folds BitOperations calls with constant args
int x = BitOperations.PopCount(0xFF); // Constant 8 at JIT time
```

## Non-GC Heap and JIT Constant Folding (.NET 8+)

The JIT in .NET 8 places string literals, typeof results, and static readonly boxed values on the Non-GC Heap — an immovable, non-collectible region. This eliminates GC indirection and enables deeper constant folding:

```csharp
// String literals: one fewer indirection — JIT hardcodes Non-GC Heap address
string s = "https://"; // .NET 7: load pointer, deref → string
                        // .NET 8: load direct address (Non-GC Heap, never moves)

// typeof(T): directly embedded address, no GC tracking
Type t = typeof(int); // .NET 8: single mov instruction to Non-GC Heap RuntimeType

// Constant folding of static readonly array/string length:
static readonly string[] Names = { "Alice", "Bob" };
if (Names.Length > 3) { } // JIT folds to false — eliminates dead code

// DateTime constant folding:
DateTime dt = new DateTime(2023, 9, 1);
// .NET 8 JIT: mov rax, 0x8DBAA7E629B4000 — entire constructor folded to constant

// char.IsWhiteSpace with constant arg → folded to constant bool
bool isWs = char.IsWhiteSpace('\n'); // JIT: mov eax, 1 (folded via RVA static data lookup)

// InlineArray (.NET 8+) — fixed-size array in a struct, no heap allocation
[InlineArray(8)]
struct EightInts { private int _element; }

EightInts buf = default;
Span<int> span = buf; // Stack-allocated fixed-size buffer, span-compatible
```

## JIT Deabstraction Improvements (.NET 10+)

The JIT in .NET 10 dramatically reduces the "abstraction penalty" — idiomatic C# using interfaces, foreach, lambdas, and LINQ runs closer to hand-tuned code:

```csharp
// Object stack allocation now covers delegates, arrays, and spans
int DoubleResult(Func<int, int> func, int x) => func(x);
int Sum(int y) => DoubleResult(x => x + y, 10);
// .NET 9: 88 bytes allocated (display class + delegate)
// .NET 10: 24 bytes (delegate stack-allocated; display class still heap)

// Array stack allocation when array doesn't escape
void Process(string[] inputs) { foreach (var s in inputs) Use(s); }
Process(new[] { "a", "b", "c" });
// .NET 9: array heap-allocated; .NET 10: stack-allocated

// Span from non-escaping array — BitConverter.GetBytes becomes stack-local
private static void Copy3Bytes(int value, Span<byte> dest) =>
    BitConverter.GetBytes(value).AsSpan(0, 3).CopyTo(dest);
// .NET 9: 32B heap allocation; .NET 10: 0 (array + span stack-allocated)

// Array interface devirtualization — ReadOnlyCollection foreach
ReadOnlyCollection<int> roc = new(Enumerable.Range(1, 1000).ToArray());
foreach (int item in roc) sum += item;
// .NET 10: array's IList<T> indexer devirtualized → both foreach and for loops fast

// Conditional escape analysis — enumerator stack allocation in foreach
IEnumerable<int> values = new int[] { 1, 2, 3 };
foreach (int v in values) sum += v;
// .NET 10: JIT detects concrete type, devirtualizes, inlines, stack-allocates enumerator
// Works for List<T> and arrays through IEnumerable<T> — massive reduction in allocations
```

```csharp
// Try/finally inlining — methods with try/finally now inline (.NET 10)
// Monitor.Enter/Exit, Dispose patterns, using statements all benefit
public int Test()
{
    M(_o);
    return 42;
}
static void M(object o) { Monitor.Enter(o); try { } finally { Monitor.Exit(o); } }
// .NET 9: M not inlined (21 bytes); .NET 10: M fully inlined (86 bytes, faster)

// Try/catch removed when try can't throw
int Test(int i) { try { return i + 1; } catch { return -1; } }
// .NET 9: 79 bytes with catch ceremony; .NET 10: `lea eax,[rsi+1]; ret` (4 bytes)

// GC write barriers elided for return buffers (.NET 10)
public record struct Person(string FirstName, string LastName, string Address, string City);
public Person GetPerson() => new(_firstName, _lastName, _address, _city);
// .NET 9: 4 CORINFO_HELP_CHECKED_ASSIGN_REF calls; .NET 10: direct mov instructions
// Return buffer guaranteed on stack → no write barriers needed
```

## Enumerator Stack Allocation via PGO (.NET 10+)

```csharp
// Enumerator stack allocation via PGO — foreach over IEnumerable<T> goes zero-alloc
// for arrays and List<T> in most cases (.NET 10)
IEnumerable<int> source = GetList(); // returns List<int>
foreach (int item in source) sum += item;
// JIT + PGO: devirtualize GetEnumerator → inline MoveNext/Current/Dispose
// → stack-allocate enumerator. Works even when typed as IEnumerable<T>
```

## Tiered Compilation and static readonly Devirtualization (.NET Core 3.0+)

**Tiered compilation** (default since .NET Core 3.0) gives fast startup via Tier-0 quick JIT, then recompiles hot methods to Tier-1 with full optimization:

```
Tier-0 (Quick JIT): Fast compilation, minimal optimization → fast startup
  ↓ (method called enough times, or Re-JIT triggered by PGO)
Tier-1 (Optimized): Full optimization — inlining, dead code removal, constant folding
```

```csharp
// Tiered compilation enables static readonly devirtualization in Tier-1:
static readonly Base s_instance = new Derived();
int value = s_instance.GetValue();
// Tier-0: virtual dispatch (vTable lookup)
// Tier-1: JIT sees concrete type → direct call → inlines to `mov eax, 42`
```

**ArrayPool\<T\>.Shared devirtualization** — `ArrayPool<T>.Shared` holds a `static readonly` reference to `TlsOverPerCoreLockedStacksArrayPool<T>`. The JIT devirtualizes `Rent`/`Return` through the known concrete type and inlines the TLS fast path:

```csharp
byte[] buf = ArrayPool<byte>.Shared.Rent(1024);
// Tier-1 JIT: devirtualize → direct call → inline TLS path
try { /* use buffer */ }
finally { ArrayPool<byte>.Shared.Return(buf); }
```

**beforefieldinit** — Remove explicit static constructors to enable the JIT optimization:

```csharp
// BAD: Explicit static cctor prevents beforefieldinit
class Bad
{
    static readonly int Value = Compute();
    static Bad() { } // Forces per-access type-init check
}

// GOOD: No explicit static cctor → beforefieldinit → JIT hoists check
class Good
{
    static readonly int Value = Compute();
    // JIT eliminates redundant type-init checks
}
```

**`[SkipLocalsInit]`** — Opt out of IL locals zeroing entirely (requires `unsafe` context). Pure value-type locals are already skipped automatically by the JIT.

## See Also

- [.NET 7 patterns](./net7-patterns.md) — OSR, PGO improvements (opt-in), guarded devirtualization
- [.NET 8 patterns](./net8-patterns.md) — Non-GC Heap, constant folding, InlineArray
- [.NET 9 patterns](./net9-patterns.md) — PGO for casts, loop strength reduction
- [.NET 10 patterns](./net10-patterns.md) — Deabstraction, try/finally inlining, escape analysis, write barrier elision
- [.NET Core 3.0 patterns](./netcore3-patterns.md) — Tiered compilation, static readonly devirt
