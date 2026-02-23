# C# Performance: Interop, Native AOT & Source Generators

> Part of the [csharp-optimization](../SKILL.md) skill. Covers Unsafe/CollectionsMarshal/MemoryMarshal APIs, P/Invoke with LibraryImport, System.Text.Json source generation, Native AOT, and .NET 10 typed handles.

## Unsafe and Marshal APIs

**System.Runtime.CompilerServices.Unsafe** — Low-level memory operations without bounds checks:

```csharp
using System.Runtime.CompilerServices;

// Skip bounds check on array access (DANGEROUS — caller must validate)
ref T item = ref Unsafe.Add(ref MemoryMarshal.GetArrayDataReference(array), index);

// Reinterpret cast without copy
ref float asFloat = ref Unsafe.As<int, float>(ref intValue);

// Skip definite assignment (avoids redundant zeroing)
Unsafe.SkipInit(out MyLargeStruct result);

// Check if types are the same (constant-folded by JIT for value types)
if (Unsafe.SizeOf<T>() == sizeof(int)) { ... }
```

**CollectionsMarshal** — Direct span access to `List<T>` and `Dictionary<TKey, TValue>` internals:

```csharp
using System.Runtime.InteropServices;

// Get a Span<T> over List<T>'s backing array (no copy, no allocation)
List<int> list = GetList();
Span<int> span = CollectionsMarshal.AsSpan(list);
for (int i = 0; i < span.Length; i++)
    span[i] *= 2; // Modify in-place, no bounds overhead per element

// Get a ref to a dictionary value — single lookup for read+write
ref var value = ref CollectionsMarshal.GetValueRefOrNullRef(dict, key);
if (!Unsafe.IsNullRef(ref value))
    value.Count++; // Mutate in-place without re-hashing

// GetValueRefOrAddDefault — single lookup for get-or-add pattern
ref var val = ref CollectionsMarshal.GetValueRefOrAddDefault(dict, key, out bool exists);
if (!exists) val = ComputeExpensiveValue(key);
```

**MemoryMarshal** — Low-level span reinterpretation:

```csharp
// Get reference to first array element (or where it would be)
ref int first = ref MemoryMarshal.GetArrayDataReference(array);

// Reinterpret span of one type as another (e.g., byte[] as int[])
Span<byte> bytes = ...;
Span<int> ints = MemoryMarshal.Cast<byte, int>(bytes);

// Create span from a reference + length (no array needed)
ref T data = ref ...;
Span<T> span = MemoryMarshal.CreateSpan(ref data, length);
```

## P/Invoke and Interop

**`[LibraryImport]` source generator (.NET 7+)** — Replaces `[DllImport]` with compile-time generated marshaling:

```csharp
using System.Runtime.InteropServices;

// BAD: DllImport uses runtime-generated IL stubs
[DllImport("mylib", CharSet = CharSet.Unicode)]
static extern int OldWay(string name);

// GOOD: LibraryImport generates marshaling code at compile time
// - AOT-friendly (no reflection emit)
// - Inspectable (see generated code in IDE)
// - Supports Span<T> marshaling directly
[LibraryImport("mylib", StringMarshalling = StringMarshalling.Utf16)]
private static partial int NewWay(string name);

// Span marshaling — pass spans directly to P/Invoke
[LibraryImport("mylib")]
private static partial int ProcessData(ReadOnlySpan<byte> data, int length);
```

```csharp
// Use sizeof(T) instead of Marshal.SizeOf<T>()
int size = sizeof(MyBlittableStruct); // Compile-time, no overhead

// Use [SuppressGCTransition] for trivial native calls
[LibraryImport("kernel32")]
[SuppressGCTransition]
private static partial long GetTickCount64();

// Use blittable types to avoid marshaling overhead
// blittable: byte, int, long, float, double, IntPtr, structs with only blittable fields
```

**NativeMemory (.NET 6+)** — Faster native allocation than `Marshal.AllocHGlobal`:

```csharp
using System.Runtime.InteropServices;

// Faster than Marshal.AllocHGlobal / FreeHGlobal
unsafe
{
    void* ptr = NativeMemory.Alloc(100);
    try { /* use memory */ }
    finally { NativeMemory.Free(ptr); }

    // Aligned allocation for SIMD
    void* aligned = NativeMemory.AlignedAlloc(1024, 64);
    NativeMemory.AlignedFree(aligned);
}
```

**Function pointers (C# 9+)** — Avoid delegate overhead for native callbacks:

```csharp
// Use function pointers for high-frequency native interop
unsafe
{
    delegate* unmanaged[Cdecl]<int, int, int> add = &NativeAdd;
    int result = add(1, 2); // No delegate allocation, direct call
}
```

## System.Text.Json Source Generation (.NET 6+)

Eliminate reflection overhead with compile-time serialization:

```csharp
using System.Text.Json.Serialization;

// Define a partial context with [JsonSerializable] for each type
[JsonSerializable(typeof(BlogPost))]
[JsonSerializable(typeof(List<BlogPost>))]
internal partial class AppJsonContext : JsonSerializerContext { }

// Use the generated context for zero-reflection serialization
string json = JsonSerializer.Serialize(post, AppJsonContext.Default.BlogPost);
BlogPost? obj = JsonSerializer.Deserialize(json, AppJsonContext.Default.BlogPost);

// Benefits:
// 1. No reflection at runtime — faster startup
// 2. Source-generated fast-path writes directly to Utf8JsonWriter
// 3. Smaller app size (trimmer-friendly, no reflection emit)
// 4. ~40% throughput improvement for serialization in benchmarks

// For ASP.NET: register in Program.cs
builder.Services.ConfigureHttpJsonOptions(options =>
    options.SerializerOptions.TypeInfoResolverChain.Insert(0, AppJsonContext.Default));
```

## Native AOT (.NET 7+)

Ahead-of-time compilation for minimal startup, small binary size, and no JIT dependency:

```xml
<!-- Enable Native AOT publishing -->
<PropertyGroup>
    <PublishAot>true</PublishAot>
</PropertyGroup>

<!-- Aggressive size reduction (trade features for size) -->
<PropertyGroup>
    <InvariantGlobalization>true</InvariantGlobalization>
    <IlcOptimizationPreference>Size</IlcOptimizationPreference>
    <IlcGenerateStackTraceData>false</IlcGenerateStackTraceData>
</PropertyGroup>
```

```csharp
// Native AOT constraints and patterns:
// - No runtime code generation (reflection emit, DynamicMethod)
// - RegexOptions.Compiled is a no-op → use [GeneratedRegex] instead
// - System.Text.Json reflection mode is limited → use source generator
// - Use [LibraryImport] instead of [DllImport] for interop

// Check at compile time:
if (RuntimeFeature.IsDynamicCodeCompiled)
{
    // JIT path — can use Compiled regex, reflection emit
}
else
{
    // Native AOT path — use source generators and static approaches
}

// Native AOT enables whole-program devirtualization:
// Linker sees all call sites → can resolve virtual/interface calls statically
// Similar benefit to PGO's GDV but determined at compile time
```

## Guid/Version IUtf8SpanParsable and Typed GCHandle (.NET 10+)

```csharp
// Guid and Version IUtf8SpanParsable — parse directly from UTF-8 bytes
byte[] utf8 = Encoding.UTF8.GetBytes(Guid.NewGuid().ToString("N"));
Guid g = Guid.Parse(utf8); // No transcode to UTF-16 first

byte[] verBytes = Encoding.UTF8.GetBytes("1.2.3.4");
Version v = Version.Parse(verBytes); // Direct UTF-8 parsing

// GCHandle<T> / PinnedGCHandle<T> / WeakGCHandle<T> — type-safe handles
using PinnedGCHandle<byte[]> pinned = new(myArray);
// Type-safe, no cast needed, slightly less overhead than old GCHandle

// IPAddress / IPNetwork IUtf8SpanParsable
byte[] ipBytes = "Fe08::1%13542"u8.ToArray();
IPAddress ip = IPAddress.Parse(ipBytes); // UTF-8 native, faster even for UTF-16
// IPAddress.IsValid() — validation-only, no allocation
```

> TensorPrimitives .NET 10 enhancements (70+ new overloads, SoftMax vectorization, byte/short support) are covered in [SIMD & Vectorization Patterns](./simd-vectorization-patterns.md).

## See Also

- [.NET 7 patterns](./net7-patterns.md) — LibraryImport, Native AOT, Generic Math
- [.NET 6 patterns](./net6-patterns.md) — JSON source generation, NativeMemory
- [.NET 10 patterns](./net10-patterns.md) — GCHandle\<T\>, IUtf8SpanParsable additions
- [High-Performance Patterns](./high-performance-patterns.md) — Comprehensive pattern catalog
