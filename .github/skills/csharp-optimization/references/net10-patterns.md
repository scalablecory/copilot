# .NET 10 Performance Patterns

Detailed patterns and code examples from [Performance Improvements in .NET 10](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-10/) by Stephen Toub.

## 1. Object Stack Allocation (Delegates, Arrays, Spans)

.NET 10 dramatically extends escape analysis to stack-allocate delegates, arrays, and spans that don't escape:

```csharp
// Delegate stack allocation — display class still heap, but delegate itself stack-allocated
static int DoubleResult(Func<int, int> func, int x) => func(x);
int Sum(int y) => DoubleResult(x => x + y, 10);
// .NET 9: 88B allocated (24B display class + 64B delegate)
// .NET 10: 24B allocated (delegate elided via stack allocation)

// Array stack allocation when array doesn't escape
void Process(string[] inputs)
{
    foreach (string input in inputs) Use(input);
}
Process(new string[] { "a", "b", "c" });
// .NET 9: array heap-allocated
// .NET 10: JIT inlines Process, sees array doesn't escape → stack-allocated

// Span from non-escaping array — BitConverter pattern
static void Copy3Bytes(int value, Span<byte> dest) =>
    BitConverter.GetBytes(value).AsSpan(0, 3).CopyTo(dest);
// .NET 9: 32B heap alloc (byte[] from GetBytes)
// .NET 10: GetBytes inlined, array doesn't escape → stack-allocated
// Also benefits from Span<T> struct field escape analysis (ref T + int length)

// Escape analysis for struct fields (Span<T>)
// dotnet/runtime#113977 and #116124 teach escape analysis to reason about
// struct fields, which includes Span<T> (ref T + int length)
```

## 2. Devirtualization (Array Interfaces, GDV in Shared Generics)

```csharp
// Array interface devirtualization
// Previously: T[] interface implementations were special-cased by runtime
// and couldn't be devirtualized. Now fixed in .NET 10.
ReadOnlyCollection<int> roc = new(Enumerable.Range(1, 1000).ToArray());

// .NET 9: IList<T>.this[int] on array backing not devirtualized
//   → for-loop over ReadOnlyCollection<int> was slower than foreach
// .NET 10: Array's IList<T> indexer devirtualized → for-loop now fastest

// LINQ benefits transitively — Skip/Take/Sum over ReadOnlyCollection improves
int sum = roc.Skip(100).Take(800).Sum();
// .NET 10: ~2x faster due to array interface devirtualization flowing into LINQ

// GDV (Guarded Devirtualization) in shared generic contexts
// Previously skipped for virtual calls in shared generic context. Now works.
static bool GenericEquals<T>(T a, T b) where T : IEquatable<T> =>
    a.Equals(b);
GenericEquals("abc", "abc");
// .NET 9: virtual dispatch through IEquatable<T>.Equals
// .NET 10: GDV kicks in → direct call to String.Equals
```

## 3. Conditional Escape Analysis (Enumerator Stack Allocation)

```csharp
// Conditional escape analysis: objects only escape on type-test failure path
// → can be stack-allocated when the common-type check succeeds
IEnumerable<int> values = GetIntArray(); // returns int[]
int sum = 0;
foreach (int v in values) sum += v;
// .NET 9: GetEnumerator() allocates boxed SZArrayEnumerator on heap
// .NET 10: JIT detects concrete type via PGO + conditional escape analysis
//   → GetEnumerator() devirtualized, enumerator stack-allocated
//   → even MoveNext/Current/Dispose all devirtualized + inlined

// Works for List<T> too — most common collections benefit
IEnumerable<int> list = GetList(); // returns List<int>
foreach (int v in list) sum += v;
// .NET 10: List<T>.Enumerator stack-allocated when typed as IEnumerable<T>

// static readonly detection — even without PGO
private static readonly IEnumerable<int> s_values = new int[] { 1, 2, 3, 4, 5 };
foreach (int value in s_values) sum += value;
// JIT sees s_values is always int[] → retyped → enumerator stack-allocated
// Zero allocation foreach over IEnumerable<T>!

// IEnumerator<T> marked as [Intrinsic] in .NET 10
// Gives JIT better reasoning power for devirtualization
```

## 4. Bounds Check Improvements

```csharp
// Switch-case assertions — JIT creates facts from switch targets
int Sum(ReadOnlySpan<int> span) => span.Length switch
{
    0 => 0,
    1 => span[0],
    2 => span[0] + span[1],
    3 => span[0] + span[1] + span[2],
    _ => -1
};
// .NET 9: 6 bounds checks (one per span[n] access)
// .NET 10: 0 bounds checks — each case body knows exact length

// Assertion order independence
// Both orderings now fold away the bounds check equally:
static bool Test(ReadOnlySpan<char> span, int pos) =>
    pos > 0 && pos <= span.Length - 42 && span[pos - 1] != '\n';    // ✓ .NET 9+
static bool Test2(ReadOnlySpan<char> span, int pos) =>
    pos <= span.Length - 42 && pos > 0 && span[pos - 1] != '\n';    // ✓ .NET 10 only

// Range proofs from shift/mask — Log2DeBruijn, CountDigits
ReadOnlySpan<byte> Log2DeBruijn = [
    00, 09, 01, 10, 13, 21, 02, 29, 11, 14, 16, 18, 22, 25, 03, 30,
    08, 12, 20, 28, 15, 17, 24, 07, 19, 27, 23, 06, 26, 05, 04, 31
];
return Log2DeBruijn[(int)((value * 0x07C4ACDDu) >> 27)];
// .NET 9: bounds check (JIT can't prove >> 27 < 32)
// .NET 10: no bounds check (JIT proves result of >> 27 is 0-31)

// First access proves last access safe
int[] ids = GetIds();
if (ids[0] == ids[^1]) return true;
// .NET 9: 2 bounds checks; .NET 10: 1 (if ids[0] works, ids[^1] is safe)

// Bounds check after successful access proves Slice safety
static Span<int> SetAndSlice(Span<int> src)
{
    src[5] = 42;                    // bounds check here
    return src.Slice(4);            // .NET 10: no length check — if src[5] worked, length ≥ 6
}

// Facts from earlier checks into concrete numeric ranges
// dotnet/runtime#112824: JIT turns comparison outcomes into ranges
// then uses those ranges to fold away later bounds checks
```

## 5. Block Cloning for Spans

```csharp
// .NET 10: Loop cloning extended from arrays to spans
// JIT emits: if (count ≤ span.Length) → fast clone (no bounds checks)
//            else → slow clone (per-iteration bounds check)
void Fill(Span<int> span, int count)
{
    for (int i = 0; i < count; i++)
        span[i] = i;
}
// .NET 9: bounds check on every iteration for spans (only arrays were cloned)
// .NET 10: span loops get same cloning treatment as array loops

// Block cloning — JIT duplicates code with/without bounds checks
int[] arr = _arr;
arr[0] = 2; arr[1] = 3; arr[2] = 5; arr[3] = 8;
arr[4] = 13; arr[5] = 21; arr[6] = 34; arr[7] = 55;
// .NET 9: 8 individual bounds checks (one per store)
// .NET 10: single length check → fast path stores all with zero checks
//          plus slow path (fallback with per-store checks for correctness)
// JIT even merges adjacent 4-byte stores into 8-byte stores in fast path

// Try/finally regions can now be cloned too
// dotnet/runtime#110020, #108604, #110483
// Previously: any try/finally in loop body prevented cloning
// Common with foreach (Dispose in finally), using statements, etc.

// Loop size heuristics — dotnet/runtime#108771
// Larger loops are less likely to be cloned (diminishing returns)
// JIT balances code size increase vs. bounds check elimination benefit
```

## 6. Inlining Improvements

```csharp
// Try/finally now inlineable (.NET 10)
static void M(object o)
{
    Monitor.Enter(o);
    try { }
    finally { Monitor.Exit(o); }
}
public int Test() { M(_o); return 42; }
// .NET 9: M not inlined (call instruction)
// .NET 10: M fully inlined — Monitor.Enter/Exit visible to caller JIT

// Try/catch removed when try can't throw
int Test(int i)
{
    try { return i + 1; }
    catch { return -1; }
}
// .NET 9: 79 bytes of code (full catch ceremony)
// .NET 10: lea eax,[rsi+1]; ret — 4 bytes (catch eliminated)

// Empty finally removal after optimization passes
// dotnet/runtime#108003 catches more empty finally blocks after other
// optimizations have run and eliminated the finally body

// GVM (Generic Virtual Method) inlining
class Base { public virtual void M<T>() { } }
private void M() => _base.M<object>();
// .NET 9: M() not inlined (GVM calls blocked inlining)
// .NET 10: M() inlined — dotnet/runtime#116773

// Doubled inlining budget — dotnet/runtime#114191 and #118641
// More callsites get inlined before running out of budget
// Budget was hitting at inopportune times for deeply-nested calls

// Removed 512 local variable limit — dotnet/runtime#118515
// Was a hardcoded cap; now tied to a percentage of max tracked locals
// Almost doubles the effective limit, letting more methods inline

// Boost for methods returning small arrays — dotnet/runtime#114806
// If callee returns new T[smallConst], it gets an inlining boost
// Caller might then stack-allocate the array

// Boost for methods with boxing — dotnet/runtime#110596
// Boxing detected → boost to inline → caller might avoid box entirely
```

## 7. Constant Folding Improvements

```csharp
// Null-check folding after coalescing
string Test(string s)
{
    s ??= "";
    return s.AsSpan().ToString(); // AsSpan checks for null internally
}
// .NET 9: redundant null check after ??= (cmove + test)
// .NET 10: null check folded away — JIT knows s is non-null after ??=

// Null-check folding across conditional branches
bool Test(bool condition)
{
    string tmp = condition ? GetString1() : GetString2();
    return tmp is not null;
}
// GetString1/2 both return non-null string literals
// .NET 9: still emits null check (37 bytes)
// .NET 10: constant-folds to `mov eax,1; ret` (6 bytes)

// SIMD comparison folding — dotnet/runtime#117099 and #117572
// More vector comparison operations participate in constant folding
```

## 8. Code Layout Optimization

```csharp
// Loop-aware reverse post-order — dotnet/runtime#108903
// Blocks are initially laid out so that loops are kept together as units
// Reduces later reshuffling and prevents loop bodies from getting broken up

// 3-opt / 4-opt reordering
// Considers 3 (or 4 for backward jumps) blocks at a time
// Tries all orderings (up to 8 for 3-opt) for optimal placement
// dotnet/runtime#103450, #109741, #109835, #110277

// PGO-informed layout — dotnet/runtime#111915
// Profile data repair performed just before layout
// Hot blocks clustered together, cold blocks (catch, rare paths) pushed away
// Better instruction cache utilization and branch prediction

// BinarySearch example: .NET 10 reorders comparison blocks for better
// branch prediction — fewer mispredicted jumps in binary search loop
```

## 9. GC Write Barrier Elision

```csharp
// Return buffer write barriers eliminated
// .NET 10: calling convention requires return buffer on stack
// → JIT elides all GC write barriers for returning value types
public record struct Person(string FirstName, string LastName, string Address, string City);
public Person GetPerson() => new(_firstName, _lastName, _address, _city);
// .NET 9: 4× CORINFO_HELP_CHECKED_ASSIGN_REF (81 bytes)
// .NET 10: 4× direct mov instructions (25 bytes) — no write barriers

// Stack-allocated object write barriers eliminated
// When JIT proves object is stack-allocated, reference writes skip barriers
var tuple = (a, b, c); // stack-allocated if non-escaping
// .NET 9: each reference field write → CORINFO_HELP_CHECKED_ASSIGN_REF
// .NET 10: direct mov instructions — stack memory never needs GC tracking

// Arm64 write barrier improvements — dotnet/runtime#106191
// Tighter hot-path comparisons, fewer saves/restores
// Region-aware card marking for Server GC
```

## 10. New Instruction Sets (AVX10.2, GFNI, VPCLMULQDQ, APX)

```csharp
// AVX10.2 — dotnet/runtime#111209
// New intrinsics for floating-point min/max and conversions
// dotnet/runtime#112535: optimized float min/max with AVX10.2
// dotnet/runtime#111775: float conversions utilize AVX10.2

// GFNI (Galois Field New Instructions) — dotnet/runtime#109537
// Accelerates operations over GF(2^8) — used in cryptography,
// error correction, and data encoding

// VPCLMULQDQ — dotnet/runtime#109137
// Vector carry-less multiplication over 64-bit integers
// Useful for CRC, GCM encryption, polynomial arithmetic

// APX (Advanced Performance Extensions) — next-gen x86
// 16 additional GPRs, 3-operand instructions, conditional loads/stores
// JIT learns to use new registers and instructions
// dotnet/runtime#106557, #108796, #113237, #111072, #112153, #116445

// AVX512 improvements in .NET 10:
// - Better EVEX embedded broadcasts (dotnet/runtime#109258, #109267)
// - Improved Vector.Dot/Min/Max with AVX512 (dotnet/runtime#111853, #116117)
// - Better mask handling (dotnet/runtime#110195, #110307, #117118)
// - Improved containment for widening intrinsics (dotnet/runtime#109474)
// - Redundant sign extension removal from broadcasts (dotnet/runtime#108824)
```

## 11. JIT Miscellaneous Improvements

```csharp
// Covariance check elimination for sealed types
List<string> _list = new() { "hello" };
_list[0] = "world";
// .NET 9: CastHelpers.StelemRef call (covariance check)
// .NET 10: JIT resolves List<string> backing array as string[] (sealed)
//   → direct write, no covariance check — dotnet/runtime#107116

// Strength reduction via GCD — dotnet/runtime#110222
// Multiple loop induction variables with different step sizes
// JIT finds GCD, creates single primary induction variable
int[] results = new int[numbers.Length];
for (int i = 0; i < numbers.Length; i++)
    results[i] = numbers[i] - '0';
// string (2-byte chars) → int[] (4-byte ints)
// .NET 9: i*2 for char offset, i*4 for int offset per iteration
// .NET 10: increment by 2, multiply by 2 — same result, fewer operations

// Bit test instruction — dotnet/runtime#111979
// JIT emits BT (bit test) instead of shift + test
bool Test(UnicodeCategory c) => c is UnicodeCategory.UppercaseLetter
    or UnicodeCategory.LowercaseLetter /* etc. */;
// .NET 9: shlx + test (22 bytes); .NET 10: bt (15 bytes)

// Better dead branch elimination — dotnet/runtime#111766
void Test(int x)
{
    if (x < 16) return;
    if (x < 8) Console.WriteLine();  // dead: x ≥ 16 implies x ≥ 8
}
// .NET 9: both branches emitted; .NET 10: `ret` (1 byte)

// Better floating-point conversion
float Compute(uint i) => i;
// .NET 9: mov + vxorps + vcvtsi2sd + vcvtsd2ss (16 bytes, through double)
// .NET 10: vxorps + vcvtusi2ss (11 bytes, direct with AVX512)

// Unrolling non-zero fills
char[] _chars = new char[100];
_chars.AsSpan(0, 16).Fill('x');
// .NET 9: call to SpanHelpers.Fill (49 bytes)
// .NET 10: vbroadcastss + vmovups (48 bytes, no call, fully unrolled)

// Redundant sign extension removal — dotnet/runtime#111305
// JIT removes movsxd when it knows value is non-negative from prior check
public ulong Test(int x) => (uint)x < 10 ? (ulong)x << 60 : 0;
// .NET 10: mov instead of movsxd

// mulx for unsigned division — dotnet/runtime#116741
public ulong Div10(ulong value) => value / 10;
// .NET 9: mov + mul + mov + shr (24 bytes)
// .NET 10: mov + mulx + shr (20 bytes)
```

## 12. Threading Improvements

```csharp
// ThreadPool local queue priority fix
// .NET 9: global queue inundation could starve local queue processing
// .NET 10: local queues get priority → sub-tasks unblock parent tasks
// Example: Task.Run() sub-items processed before global flood

// Volatile.ReadBarrier / WriteBarrier — dotnet/runtime#107843
// New low-level barrier methods for advanced lock-free programming
Volatile.ReadBarrier();   // load acquire — prevents loads from moving above
Volatile.WriteBarrier();  // store release — prevents stores from moving below

// Task.WhenAll improvements
// dotnet/runtime#110536: avoids temporary collection allocation from IEnumerable<Task>
// dotnet/runtime#117715: single-task input returns that task directly

// Channels linked-list optimization — dotnet/runtime#116021
// Array-backed → linked-list queues for channel waiters
// Timed-out readers no longer accumulate (waiter objects are nodes)
// .NET 9: working set grows unbounded with timed-out readers (>1.5GB)
// .NET 10: steady state ~46MB under same workload

// Arm64 spin-wait tuning — dotnet/runtime#115402
// Reduced spin-waiting on Arm to align with x64 behavior

// Thread pool CPU utilization check frequency — dotnet/runtime#112789
// Reduced overhead from too-frequent checks; now configurable

// Lock contention on thread start — dotnet/runtime#108135
// Removed bit of lock contention when starting new pool threads under load
```

## 13. Primitives and Numerics

```csharp
// Guid IUtf8SpanParsable — dotnet/runtime#105654
byte[] utf8Guid = Encoding.UTF8.GetBytes(Guid.NewGuid().ToString("N"));
Guid g = Guid.Parse(utf8Guid);
// No transcode to UTF-16 needed; faster than Utf8Parser.TryParse

// Version IUtf8SpanParsable — dotnet/runtime#109252
byte[] utf8Ver = Encoding.UTF8.GetBytes("1.2.3.4");
Version v = Version.Parse(utf8Ver);
// Direct UTF-8 parsing without transcoding

// Char and Rune IUtf8SpanParsable — dotnet/runtime#105773
// Consistency with generic IUtf8SpanParsable<T> constraints

// Guid.TryFormat("X") improvement — dotnet/runtime#110923
// Removed pointer use → slight throughput improvement

// Random rejection sampling for non-power-of-2 — dotnet/runtime#107988
char[] items = Random.Shared.GetItems<char>("123456789ABCDEF...", 30);
// .NET 9: efficient only for power-of-2 choice counts (masking)
// .NET 10: rejection sampling for non-power-of-2 → much faster

// decimal multiply/divide — dotnet/runtime#99212
decimal result = 123.456m * 789.012m; // Faster multiply and divide

// UInt128 division — faster for some common divisor patterns
UInt128 n = new(123, 456);
UInt128 result = n / new UInt128(0, 789);

// BigInteger.TryWriteBytes — dotnet/runtime#115445
// Direct memory copy for non-negative values (no twos-complement tweaks)
BigInteger big = BigInteger.Parse("1234567890".PadRight(200, '0'));
big.TryWriteBytes(buffer, out _); // Faster for non-negative

// DateTimeOffset arithmetic improvement
DateTimeOffset dto = ...;
var future = dto + TimeSpan.FromDays(1);
// Improved throughput for TimeSpan arithmetic operations
```

## 14. TensorPrimitives Enhancements

```csharp
using System.Numerics.Tensors;

// 70+ new overloads — dotnet/runtime#112933
// New operations: StdDev, Average, Clamp, DivRem, IsNaN, IsPow2, Remainder, etc.
float[] src = new float[1000];
float stddev = TensorPrimitives.StdDev<float>(src);        // New
float avg = TensorPrimitives.Average<float>(src);           // New
TensorPrimitives.Clamp(src, min, max, dst);                 // New

// SoftMax vectorization fix — dotnet/runtime#117543
// Had undefined behavior in .NET 9; now correctly vectorized
float[] dst = new float[src.Length];
TensorPrimitives.SoftMax(src, dst); // ~2x faster in .NET 10

// Integer DivRem vectorized — dotnet/runtime#117043
int[] numerators = ..., denominators = ..., quotients = ..., remainders = ...;
TensorPrimitives.DivRem(numerators, denominators, quotients, remainders);
// Vectorized integer division with remainder

// LeadingZeroCount with AVX512 — dotnet/runtime#110333
// Uses PermuteVar16x8x2 for all Vector512<T> types
byte[] lzcSrc = ..., lzcDst = ...;
TensorPrimitives.LeadingZeroCount(lzcSrc, lzcDst);

// ~60 operations extended for byte/sbyte/short/ushort — #116898, #116934
// Previously only float/double/int/long; now works for smaller integer types

// Tensor<T>, ITensor<,>, TensorSpan<T>, ReadOnlyTensorSpan<T> — stable APIs
// C# 14 compound operators (+=, -=) for tensors → no extra allocations
Tensor<float> tensor = Tensor.Create<float>(new[] { 1f, 2f, 3f });
// tensor += otherTensor; // C# 14: in-place, no temporary allocation
```

## 15. Collection Enumeration Improvements

```csharp
// List<T>.Enumerator.Dispose fix for PGO stack allocation
// Problem: Dispose was last interface method called, PGO had no profile
//   → couldn't devirtualize → enumerator escaped → heap allocation
// Fix: dotnet/runtime#118461 infers Dispose profile from earlier methods
// Result: IEnumerable<T> foreach over List<T> is zero-alloc in .NET 10

// Stack<T> enumerator streamlined — dotnet/runtime#117328
// Removed ~half the code, reduced from 5 branches to 2 per MoveNext
// Lazy initialization removed, version check simplified

// Queue<T> enumerator — modular arithmetic for wrap-around
// Uses comparison instead of subtraction for wrap detection
// .NET 9: 2 branches (comparison + bounds check)
// .NET 10: 1 branch in common case (comparison subsumes bounds check)

// PriorityQueue<T,P> enumerator — dotnet/runtime#118467
// Similar fixes as List<T> for PGO stack allocation

// IEnumerator<T> marked [Intrinsic] — dotnet/runtime#116978
// Gives JIT better reasoning for devirtualization of enumeration
```

## 16. LINQ Improvements

```csharp
// LeftJoin — dotnet/runtime#113838
// New method: performs left outer join (previously manual pattern)
var result = outer.LeftJoin(inner, o => o.Key, i => i.Key,
    (o, i) => new { o, i },
    i => i.inners.DefaultIfEmpty(),
    (x, i) => resultSelector(x.o, i));

// Skip/Take/ToArray and ToList optimization — dotnet/runtime#112401
// If source is T[] or List<T>, uses ReadOnlySpan<T>.CopyTo
// instead of element-by-element copy
IEnumerable<string> source = largeArray;
List<string> result = source.Skip(200).Take(200).ToList();
// .NET 10: uses span slice + CopyTo → potentially vectorized copy
```

## 17. Frozen Collections Improvements

```csharp
// Integral key specialization — dotnet/runtime#111886, #112298
// Dense byte, char, ushort, int, and enum keys → direct array index
FrozenDictionary<HttpStatusCode, string> statusDescriptions =
    Enum.GetValues<HttpStatusCode>().Distinct()
        .ToFrozenDictionary(s => s, s => s.ToString());
string desc = statusDescriptions[HttpStatusCode.OK];
// .NET 9: hash lookup; .NET 10: array index (packed dense values)

// Alternate lookup improvements — dotnet/runtime#116693 etc.
// Eliminated virtual dispatch overhead in alternate lookup paths
// Specializations override methods directly, JIT can devirtualize
FrozenDictionary<string, int> fd = data.ToFrozenDictionary();
var lookup = fd.GetAlternateLookup<ReadOnlySpan<char>>();
// .NET 10: measurably faster alternate lookups
```

## 18. BitArray and CollectionsMarshal

```csharp
using System.Collections;
using System.Numerics.Tensors;
using System.Runtime.InteropServices;

// CollectionsMarshal.AsBytes(BitArray) — dotnet/runtime#116308
// Returns Span<byte> directly over internal storage — no copy
BitArray bits1 = new(new byte[128]);
BitArray bits2 = new(new byte[128]);

// Hamming distance for binary embeddings
long distance = TensorPrimitives.HammingBitDistance<byte>(
    CollectionsMarshal.AsBytes(bits1),
    CollectionsMarshal.AsBytes(bits2));
// Vectorized, no manual per-bit comparison needed

// BitArray byte constructor improved — dotnet/runtime#118362
// Vectorized initialization from byte arrays
byte[] data = new byte[512];
BitArray bits = new BitArray(data); // Faster construction in .NET 10
```

## 19. InlineArray2-8 and Other Collection Types

```csharp
// Public InlineArray types — dotnet/runtime#113403
// InlineArray2<T> through InlineArray8<T> cover most compiler needs
// Previously: C# compiler emitted ~140 internal InlineArray types in shared framework
// Future: compiler will use these public types → non-trivial size savings

// Span via collection expression uses InlineArray:
Span<int> s = [1, 2, 3, 4]; // Compiler uses InlineArray4<int>

// List<T>.InsertRange improvement — dotnet/runtime#107683
// When growth required: copies elements to correct positions directly
// instead of copy-all then shift — avoids double-copy for some elements

// ConcurrentDictionary.Clear capacity — dotnet/runtime#108065
// Remembers initial capacity on Clear instead of resetting to default
var cd = new ConcurrentDictionary<string, int>(concurrencyLevel: 4, capacity: 1000);
cd.Clear(); // .NET 10: new internal array is capacity 1000, not default

// Dictionary<string, V> constant-key TryGetValue — dotnet/runtime#118016
// When JIT inlines TryGetValue with constant key, uses helper methods
// it can constant-fold (like string.Equals with known value)
dict.TryGetValue("known_key", out var value);
// .NET 10: string comparison specialized for the constant key length
```

## 20. I/O Improvements

```csharp
// zlib-ng 2.2.5 — dotnet/runtime#118457
// Improved AVX2 and AVX512 use in compression
// Fixed regression for highly compressible data

// GZipStream reset instead of recreate — dotnet/runtime#107577
// When multiple gzip members in a stream, resets zlib state
// instead of freeing + reallocating structures
// Most impactful for streams with many small gzip payloads

// ZipArchive entry extraction — dotnet/runtime#107555
// Can now extract entries without buffering the entire entry
// Reduced working set for large zip files

// FileSystemWatcher — native buffer instead of pinned managed array
// Avoids GC heap fragmentation from pinned byte[] buffers
```

## 21. Networking Improvements

```csharp
// IPAddress/IPNetwork IUtf8SpanParsable — dotnet/runtime#102144
// Parse directly from UTF-8 bytes without transcoding
byte[] ipUtf8 = "Fe08::1%13542"u8.ToArray();
IPAddress ip = IPAddress.Parse(ipUtf8);
// Existing UTF-16 parsing also slightly faster due to shared generic impl

// IPAddress.IsValid — validation-only, cheaper than TryParse
bool valid = IPAddress.IsValid("192.168.1.1");
// Avoids allocating IPAddress object when only checking validity

// Uri length limit removed — dotnet/runtime#117756
// Previously limited by ushort offsets; now supports arbitrary-length URIs
// Path compression made O(N) — dotnet/runtime#117820

// Uri IPv6 host optimization — dotnet/runtime#117292
// Scope IDs relatively rare → common case (no scope) made cheaper

// Uri normalization — dotnet/runtime#117289
// Uses span-based normalization instead of allocating strings

// HttpClient download improvements — dotnet/runtime#109642
// Better temporary buffer management for GetStringAsync/GetByteArrayAsync
// Especially when server doesn't send Content-Length

// HTTP header validation — dotnet/runtime#117071
// Custom headers: only check for forbidden newlines, skip parser objects

// HTTP/2 HPackDecoder — dotnet/runtime#112719
// Lazily grows buffers from expected-case rather than worst-case sizing
// Reduces per-connection memory → better connection density

// Socket async on Linux/macOS — dotnet/runtime#109052
// Eliminates ConcurrentDictionary<> lookup per async operation completion

// HTTP/3 trimming — dotnet/runtime#117012
// Feature switch to trim HTTP/3 from HttpClient for Native AOT size savings
```

## 22. Searching Improvements

```csharp
// SearchValues<string> packed variant — dotnet/runtime#118108
// For ASCII strings: ignores upper zero byte → fits twice as much in vector
// Single-string search now has packed (ASCII-optimized) implementation

// Regex lookaround optimization — dotnet/runtime#118084
// Lookaheads/lookbehinds that can't match eliminated earlier
// Zero-width assertions handled more efficiently

// MemoryExtensions improvements
// dotnet/runtime#115023: string.Normalize uses IndexOfAnyInRange vectorization
// dotnet/runtime#110478: HttpUtility.UrlDecode uses vectorized IndexOfAnyInRange
//   Also avoids string allocation if nothing needs decoding
```

## 23. JSON Improvements

```csharp
// Serialize cache consistency — dotnet/runtime#112745
// Synchronous streaming serialization now uses the same writer/buffer cache
// as async streaming — avoids intermediate allocations
MemoryStream stream = new();
JsonSerializer.Serialize(stream, data);
// .NET 10: fewer allocations due to consistent cache usage

// JsonArray.RemoveAll — dotnet/runtime#108837
// O(N) removal instead of O(N²) per-element RemoveAt
JsonArray arr = new(Enumerable.Range(0, 100_000).Select(i => (JsonNode)i).ToArray());
arr.RemoveAll(n => n!.GetValue<int>() % 2 == 0);
// Much faster than manual while-loop with RemoveAt

// Utf8JsonWriter.WriteBase64StringSegment — dotnet/runtime#112143
// Stream base64-encoded data without buffering entire payload
writer.WritePropertyName("data");
while ((read = await source.ReadAsync(buffer)) > 0)
    writer.WriteBase64StringSegment(buffer.AsSpan(0, read), isFinalSegment: false);
writer.WriteBase64StringSegment(default, isFinalSegment: true);
// Reduced latency and working set — no need to buffer all data first

// JsonMarshal.GetRawUtf8Value improvements from .NET 9 continue
```

## 24. Native AOT Improvements

```csharp
// Preinitialization improvements
// dotnet/runtime#107575: supports spans sourced from arrays in static ctors
// dotnet/runtime#114374: supports accessing static fields of other types,
//   calling methods with their own static constructors, dereferencing pointers

// Boxed enum size reductions — dotnet/runtime#118718, #118832
// Tweaks Thread, GC, CultureInfo to avoid boxing enums
// RuntimeHelpers.CreateSpan no longer forces enum metadata preservation

// Funclet frame size reduction
// Callee-saved registers preserved by runtime instead of JIT-emitted code
// Smaller prologs/epilogs for exception handler funclets
```

## 25. Diagnostics and Cryptography

```csharp
// Stopwatch.StartNew stack allocation — JIT tries to stack-allocate in .NET 10
// Prefer Stopwatch.GetTimestamp() + GetElapsedTime() for zero-alloc
long start = Stopwatch.GetTimestamp();
DoWork();
TimeSpan elapsed = Stopwatch.GetElapsedTime(start);
// Zero allocation — preferred over new Stopwatch() pattern

// Cryptography improvements:
// ProtectedData span overloads — dotnet/runtime#109529
//   Protect/unprotect without requiring array allocation
// PemEncoding UTF-8 — dotnet/runtime#109438
//   Parse/format PEM directly from/to UTF-8
// SymmetricAlgorithm.SetKey — dotnet/runtime#113146
//   Span-based key setting, avoids array allocation
```

## 26. Peanut Butter (Micro-Optimizations)

```csharp
// GC DATAS tuning — dotnet/runtime#105545
// Fewer unnecessary collections, steadier throughput
// Corrected fragmentation accounting, smoothed pauses

// GCHandle<T> / PinnedGCHandle<T> / WeakGCHandle<T> — dotnet/runtime#111307
// Type-safe, slightly less overhead than untyped GCHandle
using PinnedGCHandle<byte[]> pinned = new(myArray);
// No more: GCHandle.Alloc(array, GCHandleType.Pinned)

// Mono/Wasm interpreter vectorization
// dotnet/runtime#114669: vectorized shift operations
// dotnet/runtime#113743: vectorized Abs, Divide, Truncate, etc.
// dotnet/runtime#115062: PackedSimd for hex/Base64 conversion

// String interpolation null-check removal — dotnet/runtime#114497
string v = " ";
string result = $"{v} {v} {v} {v}"; // Fewer null checks → slightly faster

// VM improvements:
// Shared stub template — dotnet/runtime#114462
//   Single read-only code page mapped everywhere, writable data per-stub
//   Cuts memory use, reduces startup, improves icache locality
// Stack trace generation — dotnet/runtime#117218, #116031
//   Optimized for large multi-threaded apps during profiling

// FileProvider change tokens — dotnet/runtime#116175, #115684
// Allocation-free hash computation in PollingWildCardChangeToken
// NullChangeToken avoidance in CompositeFileProvider

// ThrowIfNull polyfill — dotnet/runtime#114644
// ~2500 call sites in runtime library replaced with ArgumentNullException.ThrowIfNull
//   using C# 14 compiler features for cleaner code

// Enumeration-related allocation removal — dotnet/runtime#118288
// EnumConverter: MemoryExtensions.Split replaces string.Split
```
