# C# Performance: SIMD, Vectorization & Hardware Intrinsics

> Part of the [csharp-optimization](../SKILL.md) skill. Covers Vector128/256/512, BitOperations, BinaryPrimitives, TensorPrimitives, and hardware-intrinsic patterns.

## Hardware Intrinsics and Vectorization

**Vector128/Vector256/Vector512** — Portable SIMD. In .NET 7+, prefer `Vector128<T>`/`Vector256<T>` over platform-specific APIs (SSE2, AdvSimd) for cross-platform vectorization. **.NET 8 adds `Vector512<T>` / AVX-512; .NET 9 improves AVX512 codegen (broadcast, vpternlog, masked ops, better zeroing) and adds experimental ARM SVE support. .NET 10 adds AVX10.2, GFNI (Galois fields), VPCLMULQDQ (carry-less multiplication) instruction sets, APX (Advanced Performance Extensions), improved Vector.Dot/Min/Max, and better EVEX broadcast/containment/mask handling:**

```csharp
using System.Runtime.Intrinsics;

// .NET 8 pattern: Vector512 → Vector256 → Vector128 → Scalar
static bool Contains(ReadOnlySpan<byte> haystack, byte needle)
{
    ref byte current = ref MemoryMarshal.GetReference(haystack);
    int remaining = haystack.Length;

    // .NET 8: Vector512 fast path (AVX-512) — 64 bytes per iteration
    if (Vector512.IsHardwareAccelerated && remaining >= Vector512<byte>.Count)
    {
        Vector512<byte> target = Vector512.Create(needle);
        ref byte end = ref Unsafe.Add(ref current, remaining - Vector512<byte>.Count);
        do
        {
            if (Vector512.EqualsAny(target, Vector512.LoadUnsafe(ref current)))
                return true;
            current = ref Unsafe.Add(ref current, Vector512<byte>.Count);
        } while (Unsafe.IsAddressLessThan(ref current, ref end));

        if (Vector512.EqualsAny(target, Vector512.LoadUnsafe(ref end)))
            return true;
        return false;
    }

    // Vector256 fast path
    if (Vector256.IsHardwareAccelerated && remaining >= Vector256<byte>.Count)
    {
        Vector256<byte> target = Vector256.Create(needle);
        ref byte end = ref Unsafe.Add(ref current, remaining - Vector256<byte>.Count);
        do
        {
            if (Vector256.EqualsAny(target, Vector256.LoadUnsafe(ref current)))
                return true;
            current = ref Unsafe.Add(ref current, Vector256<byte>.Count);
        } while (Unsafe.IsAddressLessThan(ref current, ref end));

        if (Vector256.EqualsAny(target, Vector256.LoadUnsafe(ref end)))
            return true;
        return false;
    }

    // Vector128 fallback (covers Arm64 with AdvSimd, WASM with PackedSimd)
    if (Vector128.IsHardwareAccelerated && remaining >= Vector128<byte>.Count)
    {
        Vector128<byte> target = Vector128.Create(needle);
        // ... same pattern with Vector128 ...
    }

    // Scalar fallback
    for (int i = 0; i < haystack.Length; i++)
        if (haystack[i] == needle) return true;
    return false;
}

// Portable vectorization with Vector<T> (auto-selects best width)
static int SumVector(ReadOnlySpan<int> data)
{
    var vsum = Vector<int>.Zero;
    int i = 0;
    for (; i <= data.Length - Vector<int>.Count; i += Vector<int>.Count)
        vsum += new Vector<int>(data.Slice(i));

    int sum = Vector.Dot(vsum, Vector<int>.One);
    for (; i < data.Length; i++)
        sum += data[i];
    return sum;
}
```

**BitOperations** — JIT-intrinsic bit manipulation:

```csharp
using System.Numerics;

int popcount = BitOperations.PopCount(value);     // POPCNT
int lz = BitOperations.LeadingZeroCount(value);   // LZCNT / BSR
int tz = BitOperations.TrailingZeroCount(value);   // TZCNT / BSF
int log2 = BitOperations.Log2(value);
bool isPow2 = BitOperations.IsPow2(value);
uint rotated = BitOperations.RotateLeft(value, 3);
```

## BitOperations and BinaryPrimitives (.NET Core 3.0+)

**BitOperations class** — JIT-intrinsic bit manipulation (single hardware instruction per call):

```csharp
using System.Numerics;

int popcount = BitOperations.PopCount(value);       // POPCNT
int lz = BitOperations.LeadingZeroCount(value);     // LZCNT
int tz = BitOperations.TrailingZeroCount(value);     // TZCNT
int log2 = BitOperations.Log2(value);                // BSR
uint rot = BitOperations.RotateLeft(value, 8);       // ROL
// Used throughout runtime for hash computation, power-of-2 rounding, buffer sizing
```

**BinaryPrimitives.ReverseEndianness** — Direct BSWAP instruction for byte-order conversion:

```csharp
// IPAddress.HostToNetworkOrder now compiles to single BSWAP
int networkOrder = BinaryPrimitives.ReverseEndianness(hostValue); // bswap eax
```

> For automatic runtime improvements in .NET Core 3.0 (span vectorization, socket zero-alloc, Pipelines, vfork), see [.NET Core 3.0 patterns](./netcore3-patterns.md).

## TensorPrimitives (.NET 9+)

Vectorized bulk math operations on spans — orders of magnitude faster than scalar loops:

```csharp
using System.Numerics.Tensors;

float[] source = GetData();
float[] destination = new float[source.Length];

// Vectorized Cosh — 8-16x faster than a manual loop
TensorPrimitives.Cosh<float>(source, destination);

// Hamming distance — vectorized element-wise comparison
byte[] x = GetBytes1(), y = GetBytes2();
int distance = TensorPrimitives.HammingDistance<byte>(x, y);

// Cosine similarity for ML embeddings
float similarity = TensorPrimitives.CosineSimilarity<float>(embedding1, embedding2);

// 100+ operations available: Abs, Add, Multiply, Dot, Exp, Log, Sigmoid,
// SoftMax, Sqrt, Sum, Min, Max, and many more
// All auto-vectorized: Vector128 → Vector256 → Vector512
```

## TensorPrimitives Enhancements (.NET 10+)

```csharp
// TensorPrimitives .NET 10 enhancements:
// 70+ new overloads: StdDev, Average, Clamp, DivRem, IsNaN, IsPow2, Remainder
// SoftMax vectorization fix — now correctly vectorized (~2x faster)
// Nearly 60 operations extended for byte/sbyte/short/ushort
// Tensor<T>, ITensor<,>, TensorSpan<T>, ReadOnlyTensorSpan<T> — stable APIs
// C# 14 compound operators (+=, -=) for tensors without extra allocations

float[] src = new float[1000], dst = new float[1000];
TensorPrimitives.SoftMax(src, dst);  // Vectorized in .NET 10
TensorPrimitives.StdDev<float>(src);  // New in .NET 10
```

## See Also

- [.NET 7 patterns](./net7-patterns.md) — Vector128/256 cross-platform APIs
- [.NET 8 patterns](./net8-patterns.md) — Vector512, AVX-512
- [.NET 9 patterns](./net9-patterns.md) — TensorPrimitives, ARM SVE
- [.NET 10 patterns](./net10-patterns.md) — AVX10.2, GFNI, VPCLMULQDQ, Tensor\<T\>
- [.NET Core 3.0 patterns](./netcore3-patterns.md) — BitOperations, BinaryPrimitives, span vectorization
