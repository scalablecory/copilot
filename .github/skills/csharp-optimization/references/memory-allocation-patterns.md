# C# Performance: Memory & Allocation Patterns

> Part of the [csharp-optimization](../SKILL.md) skill. Covers zero-allocation patterns, buffer pooling, GC tuning, and heap reduction techniques.

## Zero-Allocation and Low-Allocation Patterns

**Span\<T\> and stackalloc** — Avoid heap allocations for temporary buffers:

```csharp
// BAD: Allocates a byte[] on the heap
byte[] buffer = new byte[256];

// GOOD: Stack-allocated, zero GC pressure
Span<byte> buffer = stackalloc byte[256];

// GOOD: Conditional stack/pool allocation
Span<byte> buffer = length <= 256
    ? stackalloc byte[256]
    : new byte[length]; // or rent from ArrayPool
```

**ArrayPool\<T\>** — Rent and return buffers instead of allocating:

```csharp
byte[] buffer = ArrayPool<byte>.Shared.Rent(minimumLength);
try
{
    // Use buffer[0..actualLength]
}
finally
{
    ArrayPool<byte>.Shared.Return(buffer);
}
```

**ReadOnlySpan\<byte\> static data** — The C# compiler stores `byte[]` assigned directly to `ReadOnlySpan<byte>` in the assembly data section (zero allocation, no array object):

```csharp
// GOOD: Stored in PE static data, not heap-allocated
ReadOnlySpan<byte> hexMap = new byte[]
{
    (byte)'0', (byte)'1', (byte)'2', (byte)'3',
    (byte)'4', (byte)'5', (byte)'6', (byte)'7',
    (byte)'8', (byte)'9', (byte)'A', (byte)'B',
    (byte)'C', (byte)'D', (byte)'E', (byte)'F'
};
```

**String.Create** — Build strings without intermediate allocations:

```csharp
// GOOD: Single allocation, write directly into string buffer
string result = string.Create(length, state, (span, s) =>
{
    // Write characters directly into the span
});
```

**Interpolated String Handlers (C# 10 / .NET 6+)** — Compiler rewrites `$"..."` to avoid boxing, format-string parsing, and `params` array allocation:

```csharp
// C# 9: Allocates object[], boxes ints, parses format at runtime
string old = string.Format("{0}.{1}.{2}", major, minor, build);

// C# 10: No boxing, no array, no runtime format parsing
string modern = $"{major}.{minor}.{build}";

// Use string.Create with stackalloc for even fewer allocations
string fast = string.Create(null, stackalloc char[64], $"{major}.{minor}.{build}");
```

**ValueTask and ValueTask\<T\>** — Avoid `Task` allocations for synchronous completions:

```csharp
// GOOD: Returns synchronously without Task allocation when cached
public ValueTask<int> GetValueAsync()
{
    if (_cache.TryGetValue(key, out var value))
        return new ValueTask<int>(value); // No allocation
    return new ValueTask<int>(GetValueSlowAsync());
}
```

## GC and Memory Tuning

**Reduce allocations — the single most impactful optimization:**

| Technique | Saves |
|-----------|-------|
| `stackalloc` / `Span<T>` | Heap allocation + GC tracking |
| `ArrayPool<T>.Shared` | Repeated array allocations |
| `string.Create` | Intermediate string + char[] |
| `ValueTask<T>` | Task object for sync completions |
| Struct (value type) | Heap allocation + GC tracking |
| `sealed` on classes | Enables devirtualization, skips covariance checks |
| `ReadOnlySpan<byte>` literal | Array allocation (stored in PE data section) |

**GC.AllocateUninitializedArray\<T\>** — Skip zeroing for large arrays:

```csharp
// Skip zero-initialization when you'll overwrite all elements
int[] data = GC.AllocateUninitializedArray<int>(1_000_000);

// Allocate on the Pinned Object Heap (never moves, no pinning needed)
byte[] pinnedBuf = GC.AllocateArray<byte>(4096, pinned: true);
```

**Seal your classes** — Enables JIT devirtualization, removes array covariance checks, and eliminates `Span<T>` type-check overhead:

```csharp
// JIT can devirtualize calls and remove covariance checks for sealed types
public sealed class MyService : IService
{
    // Virtual/interface calls become direct calls when JIT knows concrete type
}

// Sealed types also benefit:
// 1. Array stores skip covariance check (sealed T[] can't hold derived types)
// 2. Span<T> constructor skips array type validation for sealed T
// 3. JIT generates smaller, faster code for virtual method dispatch

// .NET 6+: 2300+ internal classes in dotnet/runtime were sealed for these benefits
// Apply to ALL non-public types that don't need inheritance
```

## See Also

- [High-performance patterns](./high-performance-patterns.md) — Extended patterns with benchmarks
- [.NET 5 patterns](./net5-patterns.md) — GC.AllocateUninitializedArray, CollectionsMarshal.AsSpan
- [.NET 6 patterns](./net6-patterns.md) — Interpolated string handlers, sealed type optimizations
