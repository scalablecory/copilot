---
name: csharp-optimization
description: Expert-level C# and .NET performance optimization patterns. Use when optimizing hot paths, reducing allocations, applying Span/Memory/stackalloc, using SIMD/intrinsics, profiling with BenchmarkDotNet, tuning GC/JIT/PGO, or reviewing code for performance. Covers zero-allocation patterns, string optimization, SearchValues, FrozenDictionary, vectorization (Vector128/256/512), TensorPrimitives, Native AOT, source generators (JSON, Regex, LibraryImport), async pooling, Lock, IThreadPoolWorkItem, low-level APIs (Unsafe, CollectionsMarshal, MemoryMarshal), interpolated string handlers, and InlineArray. Patterns span .NET Core 2.0 through .NET 10.
---

# C# Performance Optimization

Expert patterns, APIs, and techniques for writing high-performance C# and .NET code. Distilled from runtime team practices, Stephen Toub's performance blog series (.NET Core 2.0 through .NET 10), and production-proven optimization strategies.

## When to Use This Skill

- **Memory & Allocation**: Reducing GC pressure, Span\<T\>, stackalloc, ArrayPool, string.Create, ValueTask, sealed classes, GC tuning
- **String & Text**: String optimization, UTF-8 literals (`"..."u8`), SearchValues, Regex source gen, IUtf8SpanFormattable, CompositeFormat, AlternateLookup, Span.Split
- **Collections & Data**: FrozenDictionary/FrozenSet, Dictionary/HashSet capacity, generic math, params ReadOnlySpan\<T\>, CollectionsMarshal, InlineArray
- **JIT & Compiler**: Bounds checks, PGO/OSR, inlining, tiered compilation, constant folding, escape analysis, deabstraction, devirtualization
- **SIMD & Vectorization**: Vector128/256/512, BitOperations, TensorPrimitives, BinaryPrimitives, hardware intrinsics
- **Async, Threading & I/O**: async/await tuning, FileStream/RandomAccess, Channels, Lock, IThreadPoolWorkItem, SocketsHttpHandler, CancellationTokenSource
- **Interop, AOT & Source Gen**: P/Invoke, LibraryImport, JSON source gen, Native AOT, Unsafe/MemoryMarshal, GCHandle\<T\>
- **Profiling & Measurement**: BenchmarkDotNet, dotnet-counters, dotnet-trace, PerfView, allocation analysis

## Prerequisites

- .NET 10+ SDK recommended (foundational patterns work on .NET Core 2.0+; SearchValues/FrozenCollections require .NET 8+; SearchValues\<string\>/AlternateLookup/TensorPrimitives/Lock require .NET 9+; Tensor\<T\>/GCHandle\<T\>/InlineArray2-8 require .NET 10+)
- BenchmarkDotNet NuGet package for measurement
- `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` in .csproj for `Unsafe`/pointer APIs

## Measurement First

**Never optimize without measuring.** Use BenchmarkDotNet for micro-benchmarks and always validate with `[MemoryDiagnoser]` to track allocations.

```csharp
[MemoryDiagnoser]
[DisassemblyDiagnoser] // Inspect JIT-generated assembly
public class MyBenchmarks
{
    [Benchmark(Baseline = true)]
    public int Original() => OriginalMethod();

    [Benchmark]
    public int Optimized() => OptimizedMethod();
}
```

**Key tools:**

| Tool | Purpose |
|------|---------|
| BenchmarkDotNet | Micro-benchmark throughput and allocations |
| `[DisassemblyDiagnoser]` | Inspect JIT-generated assembly code |
| `dotnet-counters` | Real-time runtime metrics (GC, thread pool, etc.) |
| `dotnet-trace` | Collect ETW/EventPipe traces for profiling |
| `dotnet-dump` | Analyze heap snapshots for memory leaks |
| PerfView | Deep GC, CPU, and allocation analysis |
| `[EventPipeProfiler]` | BenchmarkDotNet diagnoser for trace collection |

## Optimization Areas

| Area | Reference | Key Triggers |
|------|-----------|-------------|
| Memory & Allocation | [memory-allocation-patterns](./references/memory-allocation-patterns.md) | GC pressure, Span, stackalloc, ArrayPool, sealed |
| String & Text | [string-text-patterns](./references/string-text-patterns.md) | String ops, UTF-8, SearchValues, Regex, formatting |
| Collections & Data | [collection-data-patterns](./references/collection-data-patterns.md) | Dictionary, FrozenDictionary, generic math, params |
| JIT & Compiler | [jit-compiler-patterns](./references/jit-compiler-patterns.md) | Bounds checks, PGO, inlining, devirtualization |
| SIMD & Vectorization | [simd-vectorization-patterns](./references/simd-vectorization-patterns.md) | Vector128/256/512, TensorPrimitives, BitOperations |
| Async, Threading & I/O | [async-threading-io-patterns](./references/async-threading-io-patterns.md) | async/await, Channels, Lock, FileStream, HttpClient |
| Interop, AOT & Source Gen | [interop-aot-sourcegen-patterns](./references/interop-aot-sourcegen-patterns.md) | P/Invoke, Native AOT, JSON source gen, Unsafe |

### 1. Memory & Allocation

**Load [reference](./references/memory-allocation-patterns.md) when:** reducing heap allocations, GC pressure, pooling buffers, or choosing value vs reference types.

| Quick Tip | Min Version |
|-----------|-------------|
| `stackalloc` for temp buffers ≤256 bytes — zero GC | All |
| `ArrayPool<T>.Shared.Rent`/`Return` for reusable buffers | All |
| `sealed` on all non-inherited classes → enables devirtualization | .NET 6+ |
| `ValueTask<T>` for sync-completing async methods → zero Task allocation | .NET Core 2.1+ |
| `GC.AllocateUninitializedArray<T>` to skip zeroing large arrays | .NET 5+ |

### 2. String, Text & Encoding

**Load [reference](./references/string-text-patterns.md) when:** optimizing string operations, searching text, formatting, parsing, or working with UTF-8.

| Quick Tip | Min Version |
|-----------|-------------|
| `"..."u8` UTF-8 literals for zero-allocation byte data | C# 11 |
| `[GeneratedRegex]` replaces `RegexOptions.Compiled` — AOT-friendly | .NET 7+ |
| `SearchValues<char>` in `static readonly` for vectorized multi-char search | .NET 8+ |
| `SearchValues<string>` for vectorized multi-string search (Teddy/Aho-Corasick) | .NET 9+ |
| `span.Split('/')` returns `Range` enumerator — zero allocation | .NET 9+ |

### 3. Collections & Data Structures

**Load [reference](./references/collection-data-patterns.md) when:** optimizing lookups, using frozen collections, generic math, or collection APIs.

| Quick Tip | Min Version |
|-----------|-------------|
| Pre-size `Dictionary`/`HashSet` with capacity to avoid rehashing | All |
| `FrozenDictionary<K,V>` for read-heavy tables — up to 50% faster | .NET 8+ |
| `INumber<T>` generic math for type-safe numeric algorithms | .NET 7+ |
| `params ReadOnlySpan<T>` overloads eliminate `params T[]` allocation | C# 13 / .NET 9+ |
| `AlternateLookup<ReadOnlySpan<char>>` avoids string alloc for lookups | .NET 9+ |

### 4. JIT, PGO & Compiler Optimization

**Load [reference](./references/jit-compiler-patterns.md) when:** helping the JIT generate better code, understanding PGO/OSR, eliminating bounds checks, or improving startup.

| Quick Tip | Min Version |
|-----------|-------------|
| Loop with `< array.Length` or `< span.Length` → JIT eliminates bounds checks | All |
| `sealed` + `static readonly` fields → JIT devirtualizes and constant-folds | .NET 6+ |
| Dynamic PGO is on by default — guarded devirtualization, hot/cold splitting | .NET 8+ |
| .NET 10 JIT inlines try/finally, stack-allocates objects via escape analysis | .NET 10+ |
| Remove explicit `static ClassName() { }` → enables `beforefieldinit` optimization | All |

### 5. SIMD & Vectorization

**Load [reference](./references/simd-vectorization-patterns.md) when:** vectorizing loops, using hardware intrinsics, bulk math, or bit manipulation.

| Quick Tip | Min Version |
|-----------|-------------|
| `Vector128<T>`/`Vector256<T>` for portable SIMD across x64/ARM | .NET 7+ |
| `BitOperations.PopCount`/`Log2`/`LeadingZeroCount` → single instruction | .NET Core 3.0+ |
| `TensorPrimitives` for auto-vectorized bulk math (CosineSimilarity, Softmax) | .NET 9+ |
| `BinaryPrimitives.ReverseEndianness` → single BSWAP instruction | .NET Core 3.0+ |
| Check `Vector256.IsHardwareAccelerated` before using wider vectors | .NET 7+ |

### 6. Async, Threading & I/O

**Load [reference](./references/async-threading-io-patterns.md) when:** tuning async patterns, thread pool, channels, file I/O, HTTP, or networking.

| Quick Tip | Min Version |
|-----------|-------------|
| `PoolingAsyncValueTaskMethodBuilder` pools async state machines | .NET 6+ |
| `CancellationTokenSource.TryReset()` to reuse CTS instances | .NET 6+ |
| `RandomAccess` for concurrent file I/O without FileStream overhead | .NET 6+ |
| `new Lock()` for lighter-weight synchronization than `lock(object)` | .NET 9+ |
| `IThreadPoolWorkItem` for zero-allocation reusable work items | .NET Core 3.0+ |

### 7. Interop, Native AOT & Source Generators

**Load [reference](./references/interop-aot-sourcegen-patterns.md) when:** working with P/Invoke, native code, AOT compilation, JSON serialization, or low-level memory APIs.

| Quick Tip | Min Version |
|-----------|-------------|
| `[LibraryImport]` replaces `[DllImport]` — compile-time marshaling, AOT-friendly | .NET 7+ |
| JSON `[JsonSerializable]` source gen — ~40% throughput, no reflection | .NET 6+ |
| `<PublishAot>true</PublishAot>` for minimal startup, no JIT dependency | .NET 7+ |
| `PinnedGCHandle<T>` for type-safe pinning, less overhead than `GCHandle` | .NET 10+ |
| `CollectionsMarshal.GetValueRefOrNullRef` for single-lookup dictionary mutation | .NET 6+ |

> **Free performance:** Upgrading your .NET version unlocks automatic runtime improvements with zero code changes. See [Async & I/O Patterns](./references/async-threading-io-patterns.md) for .NET Core 2.0–3.0 automatic optimizations (ConcurrentQueue rewrite, async 4→1 allocation, Enum.HasFlag intrinsic, SocketsHttpHandler, LINQ rewrites, Timer partitioning, and more).

## Anti-Patterns to Avoid

| Anti-Pattern | Better Alternative |
|---|---|
| `stackalloc` inside loops | Allocate before the loop or use `ArrayPool` |
| `LINQ` in hot paths | Manual `for`/`foreach` loops |
| Boxing value types (e.g., `object o = 42`) | Generic constraints or overloads |
| `string + string` in loops | `StringBuilder` or `string.Create` |
| `Task.Result` / `.Wait()` (sync-over-async) | `await` or synchronous API (`HttpClient.Send`) |
| `Enum.HasFlag` before .NET Core 2.1 | Bitwise `(flags & Flag) != 0` (or just use `HasFlag` on .NET Core 2.1+ — JIT intrinsic, zero alloc) |
| `string.Format` with known types | Interpolated strings `$"..."` (C# 10+: zero boxing) |
| `JsonSerializer.Serialize` with reflection | JSON source generator `JsonSerializerContext` |
| `new CancellationTokenSource()` per request | `CancellationTokenSource.TryReset()` (.NET 6+) |
| `params T[]` on hot paths | Overloads for 1-3 args |
| `Dictionary.ContainsKey` + indexer | `TryGetValue` (single lookup) |
| Throwing exceptions for control flow | Try-pattern APIs (`TryParse`, etc.) |
| `Process.GetCurrentProcess().Id` | `Environment.ProcessId` (.NET 5+) |
| `[DllImport]` for P/Invoke | `[LibraryImport]` source generator (.NET 7+) |
| `new Regex(..., Compiled)` | `[GeneratedRegex]` source generator (.NET 7+) |
| Platform-specific SSE2/AdvSimd code | `Vector128<T>`/`Vector256<T>` cross-platform (.NET 7+) |
| Cached `char[]` for `IndexOfAny` | Inline string literal: `span.IndexOfAny(@"abc")` |
| `Encoding.UTF8.GetBytes("...")` | `"..."u8` UTF-8 literal (C# 11) |
| Repeated `IndexOfAny` with many chars | `SearchValues<char>` cached in `static readonly` (.NET 8+) |
| `Dictionary<K,V>` for read-heavy tables | `FrozenDictionary<K,V>` (.NET 8+) — up to 50% faster reads |
| `ImmutableDictionary<K,V>` for reads | `FrozenDictionary<K,V>` (.NET 8+) — 12x faster lookups |
| `string.Format(fmt, ...)` in loops | `CompositeFormat.Parse(fmt)` + `string.Format(null, cf, ...)` (.NET 8+) |
| `ISpanFormattable.TryFormat` to UTF-8 via transcode | `IUtf8SpanFormattable.TryFormat` directly to `Span<byte>` (.NET 8+) |
| `new T[] { ... }` for `ReadOnlySpan<T>` | Property-style `ReadOnlySpan<T> X => new T[] { ... }` — C# 12 avoids alloc for more types |
| Two separate `Contains("warning")` + `Contains("error")` | `SearchValues<string>` with both needles — single vectorized pass (.NET 9+) |
| `string.Split(',')` returning `string[]` | `span.Split(',')` returning `Range` enumerator — zero allocation (.NET 9+) |
| Allocating strings for dictionary lookup from parsed spans | `Dictionary.GetAlternateLookup<ReadOnlySpan<char>>()` (.NET 9+) |
| `params T[]` on hot-path APIs | `params ReadOnlySpan<T>` overload — stack-allocated (C# 13 / .NET 9+) |
| Manual `for` loop for bulk math (Cosh, Exp, Dot) | `TensorPrimitives` — auto-vectorized SIMD operations (.NET 9+) |
| `lock (new object())` for synchronization | `new Lock()` — lighter weight, JIT-optimized (.NET 9+) |
| `foreach` over `IEnumerable<T>` causing enumerator alloc | .NET 10 PGO + escape analysis → automatic stack allocation |
| Manual try/finally preventing inlining | .NET 10 JIT inlines try/finally; write idiomatic code |
| Unsafe code to avoid bounds checks in switch-over-length | .NET 10 switch-case assertions eliminate all bounds checks |
| `GCHandle.Alloc` + cast for pinning | `PinnedGCHandle<T>` — type-safe, less overhead (.NET 10+) |
| Return value types with 4+ reference fields (write barrier cost) | .NET 10 elides all write barriers for return buffers |
| Manual `HammingDistance` loop on `BitArray` | `CollectionsMarshal.AsBytes(bits)` + `TensorPrimitives` (.NET 10+) |
| Using `StringBuilder` to buffer base64 in JSON | `Utf8JsonWriter.WriteBase64StringSegment` — streaming (.NET 10+) |
| `Encoding.UTF8.GetString` + `Guid.Parse` from UTF-8 | `Guid.Parse(ReadOnlySpan<byte>)` — direct UTF-8 parsing (.NET 10+) |
| Allocating delegate/Task per thread pool work item | `IThreadPoolWorkItem` — reusable, zero-alloc work items (.NET Core 3.0+) |
| `IPAddress.HostToNetworkOrder` with manual byte swapping | `BinaryPrimitives.ReverseEndianness` — single BSWAP instruction (.NET Core 3.0+) |
| Explicit `static ClassName() { }` constructor | Remove to enable `beforefieldinit` JIT optimization (.NET Core 3.0+) |
| `Nullable<T>.Value` in performance-critical code | `Nullable<T>.GetValueOrDefault()` — no throw check (.NET Core 3.0+) |
| `CancellationToken.Register` in internal/library code | `CancellationToken.UnsafeRegister` — skips ExecutionContext flow (.NET Core 3.0+) |
| Manual bit manipulation (shifts, masks for popcount/log2) | `BitOperations.PopCount`/`Log2`/`LeadingZeroCount` — hardware POPCNT/LZCNT (.NET Core 3.0+) |
| `new byte[0]` / `new T[0]` for empty arrays | `Array.Empty<T>()` — cached singleton, zero allocation (.NET Core 3.0+) |
| `fork()` overhead in Process.Start on Unix | Automatic: .NET Core 3.0+ uses `vfork()` — no page table copy |
| Manual bitwise `(flags & Flag) != 0` before .NET Core 2.1 | `Enum.HasFlag` — JIT intrinsic since .NET Core 2.1, zero allocation |
| HttpClient on WinHTTP/libcurl native backends | `SocketsHttpHandler` — managed, 12.7x HTTPS throughput (.NET Core 2.1+) |
| `Regex.Compiled` ignored in .NET Core 2.0 | Restored in .NET Core 2.1; prefer `[GeneratedRegex]` on .NET 7+ |
| Custom linked-list per-element `ConcurrentBag` workarounds | Use stock `ConcurrentBag<T>` — rewritten in .NET Core 2.0 with array-based zero-GC queues |
| Manual `SHA256Managed` for hashing | `SHA256.Create()` — .NET Core 2.0+ returns OS-native (CNG/OpenSSL), ~2x faster |
| Nested `Enumerable.Concat` chains in large pipelines | Still fine — .NET Core 2.0+ uses flat iterator, ~30x faster than .NET Framework |

## Quick Decision Checklist

1. **Did you measure first?** Use BenchmarkDotNet. No guessing.
2. **Is the allocation necessary?** Try `Span<T>`, `stackalloc`, `ArrayPool`, `ValueTask`.
3. **Can the JIT help?** `sealed`, `AggressiveInlining`, const patterns, bounds-check-friendly loops.
4. **Is it vectorizable?** `Vector<T>`, `Vector128<T>`, `Vector512<T>`, `BitOperations`.
5. **Is the struct small enough?** < 16 bytes ideal for passing by value; otherwise use `in`/`ref`.
6. **Can you avoid the virtual call?** `sealed`, concrete types, generic specialization, CA1859.
7. **Is the interop call cheap?** `SuppressGCTransition`, `LibraryImport`, blittable types.
8. **Can you use a source generator?** `[GeneratedRegex]`, JSON `JsonSerializerContext`, `[LibraryImport]`, configuration binding.
9. **Is it AOT-compatible?** Avoid reflection emit; use source generators for regex, JSON, interop.
10. **Is it a lookup table?** Use `FrozenDictionary`/`FrozenSet` for static read-heavy data (.NET 8+).
11. **Searching for multiple values?** Use `SearchValues<T>` for vectorized cached search (.NET 8+).
12. **Formatting to UTF-8?** Use `IUtf8SpanFormattable` / `Utf8.TryWrite` to skip UTF-16 transcoding (.NET 8+).
13. **Multi-string search?** Use `SearchValues<string>` for vectorized Teddy/Aho-Corasick search (.NET 9+).
14. **Dictionary lookup from parsed span?** Use `AlternateLookup<ReadOnlySpan<char>>` to avoid string allocation (.NET 9+).
15. **Bulk math on arrays/spans?** Use `TensorPrimitives` for auto-vectorized operations (.NET 9+).
16. **Splitting without allocation?** Use `Span.Split`/`SplitAny` returning `Range` enumerator (.NET 9+).
17. **Enumerator allocating from `IEnumerable<T>` foreach?** .NET 10 PGO + conditional escape analysis stack-allocates automatically.
18. **Return value type has reference fields?** .NET 10 elides all GC write barriers for return buffers.
19. **Switching on span length and indexing?** .NET 10 JIT eliminates all bounds checks via switch-case assertions.
20. **Pinning arrays frequently?** Use `PinnedGCHandle<T>` for type-safe, lower-overhead pinning (.NET 10+).
21. **Binary embedding distance on `BitArray`?** Use `CollectionsMarshal.AsBytes` + `TensorPrimitives.HammingBitDistance` (.NET 10+).
22. **Zero-alloc thread pool work?** Implement `IThreadPoolWorkItem` for reusable pooled work items (.NET Core 3.0+).
23. **Byte-order conversion?** Use `BinaryPrimitives.ReverseEndianness` — single BSWAP instruction (.NET Core 3.0+).
24. **Bit manipulation (popcount, log2, trailing zeros)?** Use `BitOperations` — hardware-intrinsic, single instruction (.NET Core 3.0+).
25. **Explicit static constructor in hot type?** Remove it to enable `beforefieldinit` — eliminates per-access type-init checks.
26. **High timer count causing contention?** .NET Core 3.0+ timer partitioning handles this automatically (99% reduction).
27. **Container not using correct CPU/memory limits?** Ensure .NET Core 3.0+ — runtime respects cgroup limits automatically.
28. **Heavy async allocation?** .NET Core 2.1+ consolidates 4 allocations to 1 per async completion — upgrade runtime.
29. **`Enum.HasFlag` allocating?** .NET Core 2.1+ makes it a JIT intrinsic — zero allocation, ~50x faster.
30. **`HttpClient` slow or inconsistent cross-platform?** Use `SocketsHttpHandler` (.NET Core 2.1+ default) for managed 12.7x improvement.
31. **`ConcurrentQueue<T>` / `ConcurrentBag<T>` causing GC pressure?** .NET Core 2.0+ rewrites eliminate virtually all GC — upgrade runtime.
32. **Socket async ops slow despite sync completion?** .NET Core 2.0+ enables sync completion for ALL outcomes (not just errors) — ~3.6x improvement.
33. **`Lazy<T>.Value` slow on hot paths?** .NET Core 2.0+ rewrite makes steady-state access ~5x faster.
34. **`SpinLock.TryEnter(0)` slow for contention detection?** .NET Core 2.0+ optimizes fail-fast path ~6x.

## References

### Thematic Pattern Files

- [Memory & Allocation Patterns](./references/memory-allocation-patterns.md) — Span, stackalloc, ArrayPool, GC tuning, sealed
- [String & Text Patterns](./references/string-text-patterns.md) — String optimization, SearchValues, Regex source gen, UTF-8, AlternateLookup
- [Collection & Data Patterns](./references/collection-data-patterns.md) — FrozenDictionary, generic math, params ReadOnlySpan, CollectionsMarshal
- [JIT & Compiler Patterns](./references/jit-compiler-patterns.md) — Bounds checks, PGO, inlining, escape analysis, tiered compilation
- [SIMD & Vectorization Patterns](./references/simd-vectorization-patterns.md) — Vector128/256/512, TensorPrimitives, BitOperations
- [Async, Threading & I/O Patterns](./references/async-threading-io-patterns.md) — Async pooling, Channels, Lock, FileStream, SocketsHttpHandler
- [Interop, AOT & Source Gen Patterns](./references/interop-aot-sourcegen-patterns.md) — P/Invoke, Native AOT, JSON source gen, Unsafe/Marshal

### Version-Specific Patterns

| Version | Patterns | Blog Post |
|---------|----------|-----------|
| .NET 10 | [net10-patterns](./references/net10-patterns.md) | [Performance Improvements in .NET 10](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-10/) |
| .NET 9 | [net9-patterns](./references/net9-patterns.md) | [Performance Improvements in .NET 9](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-9/) |
| .NET 8 | [net8-patterns](./references/net8-patterns.md) | [Performance Improvements in .NET 8](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-8/) |
| .NET 7 | [net7-patterns](./references/net7-patterns.md) | [Performance Improvements in .NET 7](https://devblogs.microsoft.com/dotnet/performance_improvements_in_net_7/) |
| .NET 6 | [net6-patterns](./references/net6-patterns.md) | [Performance Improvements in .NET 6](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-6/) |
| .NET 5 | [net5-patterns](./references/net5-patterns.md) | [Performance Improvements in .NET 5](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-5/) |
| .NET Core 3.0 | [netcore3-patterns](./references/netcore3-patterns.md) | [Performance Improvements in .NET Core 3.0](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-core-3-0/) |
| .NET Core 2.1 | [netcore21-patterns](./references/netcore21-patterns.md) | [Performance Improvements in .NET Core 2.1](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-core-2-1/) |
| .NET Core 2.0 | [netcore20-patterns](./references/netcore20-patterns.md) | [Performance Improvements in .NET Core](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-core/) |

### Additional References

- [High-Performance Patterns](./references/high-performance-patterns.md) — Comprehensive pattern catalog with benchmarks
- [Regular Expression Improvements in .NET 7](https://devblogs.microsoft.com/dotnet/regular-expression-improvements-in-dotnet-7/) — Deep-dive on [GeneratedRegex] engine
- [String Interpolation in C# 10](https://devblogs.microsoft.com/dotnet/string-interpolation-in-c-10-and-net-6/) — Interpolated string handler deep-dive
- [System.Text.Json Source Generator Guide](https://devblogs.microsoft.com/dotnet/try-the-new-system-text-json-source-generator/) — JSON source generation walkthrough
