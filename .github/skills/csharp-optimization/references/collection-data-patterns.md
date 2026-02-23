# C# Performance: Collection & Data Structure Patterns

> Part of the [csharp-optimization](../SKILL.md) skill. Covers collection performance, FrozenDictionary/FrozenSet, generic math, params ReadOnlySpan\<T\>, and .NET 10 collection improvements.

## Collection Performance

```csharp
// Set initial capacity when size is known
var dict = new Dictionary<string, int>(expectedCount);
var list = new List<Item>(expectedCount);

// Use CollectionsMarshal for hot-path mutations (see interop-aot-sourcegen-patterns.md §Unsafe/Marshal)

// Prefer HashSet<T>.Contains over List<T>.Contains for lookups
// Prefer Array.Sort over LINQ OrderBy for in-place sorting

// Use FrozenDictionary / FrozenSet (.NET 8+) for read-heavy lookup tables
// Up to 50% faster than Dictionary for reads; construction is slower but one-time
FrozenDictionary<string, int> lookup = data.ToFrozenDictionary();
FrozenSet<string> allowed = new[] { "read", "write", "admin" }.ToFrozenSet(StringComparer.OrdinalIgnoreCase);
// Internal strategies: LengthBuckets, OrdinalSubstring, etc. — selected per data

// Use ImmutableArray<T> over ImmutableList<T> when random access is needed
```

## Generic Math and INumber\<T\> (.NET 7+)

Type-safe numeric algorithms via static abstract interface members:

```csharp
using System.Numerics;

// Write one method for all numeric types — no boxing, no dynamic dispatch
static T Sum<T>(ReadOnlySpan<T> values) where T : INumber<T>
{
    T sum = T.Zero;
    foreach (T value in values)
        sum += value;   // Operator resolved at JIT time, no virtual dispatch
    return sum;
}

// Works for int, long, float, double, decimal, Half, Int128, etc.
int intSum = Sum<int>(intSpan);
double dblSum = Sum<double>(doubleSpan);

// LINQ uses generic math internally (.NET 7+) to deduplicate
// Sum/Average/Min/Max overloads — fewer methods, same performance
```

## params ReadOnlySpan\<T\> (C# 13 / .NET 9+)

Eliminates `params T[]` heap allocations:

```csharp
// C# 13: If a params ReadOnlySpan<T> overload exists, compiler uses InlineArray on stack
public static string Join(params ReadOnlySpan<string> paths) { ... }
string path = Path.Join("a", "b", "c", "d", "e");
// .NET 8: allocated string[] for 5+ args
// .NET 9: stack-allocated InlineArray, zero heap allocation
```

## Collection Improvements (.NET 10+)

```csharp
// CollectionsMarshal.AsBytes(BitArray) — vectorized binary operations
using System.Collections;
using System.Numerics.Tensors;
using System.Runtime.InteropServices;

BitArray bits1 = ..., bits2 = ...;
long distance = TensorPrimitives.HammingBitDistance<byte>(
    CollectionsMarshal.AsBytes(bits1),
    CollectionsMarshal.AsBytes(bits2));
// Direct span over internal storage, no copy — enables TensorPrimitives integration

// FrozenDictionary integral key specialization (.NET 10)
// Dense integral keys (byte, char, ushort, int, enum) use direct-index array lookup
var statusCodes = Enum.GetValues<HttpStatusCode>()
    .Distinct()
    .ToFrozenDictionary(s => s, s => s.ToString());
string desc = statusCodes[HttpStatusCode.OK]; // Array index, not hash lookup

// InlineArray2<T> through InlineArray8<T> — public reusable fixed-size stack buffers
// Compiler can reference these instead of emitting internal types per assembly
Span<int> fourInts = new InlineArray4<int>();  // Stack-allocated, no heap

// Channels linked-list optimization — steady working set under unbalanced load
// Timed-out readers no longer accumulate in array-backed queues
var channel = Channel.CreateBounded<int>(100);
// .NET 9: working set grows unbounded with timed-out readers
// .NET 10: ~46MB steady state vs >1.5GB in .NET 9
```

## See Also

- [.NET 7 patterns](./net7-patterns.md) — Generic math, INumber\<T\>
- [.NET 8 patterns](./net8-patterns.md) — FrozenDictionary/FrozenSet, InlineArray
- [.NET 9 patterns](./net9-patterns.md) — params ReadOnlySpan\<T\>
- [.NET 10 patterns](./net10-patterns.md) — CollectionsMarshal.AsBytes(BitArray), FrozenDictionary integral key, InlineArray2-8
