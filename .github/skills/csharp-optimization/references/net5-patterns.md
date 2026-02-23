# .NET 5 Performance Patterns — Detailed Reference

New optimization patterns, APIs, and JIT/GC/Runtime improvements introduced in .NET 5. Distilled from Stephen Toub's [Performance Improvements in .NET 5](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-5/).

## 1. GC Work Stealing and Pause-Time Reduction

.NET 5 introduced GC mark-phase work stealing across Server GC threads and dramatically reduced pause times by porting native runtime routines to managed C#.

### Work Stealing in Mark Phase

```csharp
// No user code changes — automatic in .NET 5+
// Server GC: one thread per core performs mark phase.
// When a thread finishes its portion, it steals undone work from others.
// Result: faster collection completion on unbalanced heaps.

// Enable Server GC in .csproj:
// <ServerGarbageCollection>true</ServerGarbageCollection>
```

### Native-to-Managed Port Benefits (Pause-Time)

```csharp
// .NET Core 3.1: Array.Sort runs in native C++ — GC can't suspend thread mid-sort
// Result: GC pause times of 5–8 SECONDS when a tight sort loop blocks suspension

// .NET 5: Array.Sort runs in managed C# — thread is suspendable at any point
// Result: GC pause times are ~150 ms (expected for 10 GC.Collect() + 15ms sleeps)

// Example demonstrating the massive improvement:
new Thread(() =>
{
    var a = new int[20];
    while (true) Array.Sort(a); // Tight loop — blocks GC in 3.1, not in 5
}) { IsBackground = true }.Start();

// .NET Core 3.1 output: 6.6s, 5.5s, 5.7s  (GC pauses measured)
// .NET 5 output:        0.16s, 0.16s, 0.16s
```

### Ported Operations (Native → Managed)

```csharp
// All of these were moved from C/C++ to C# in .NET 5:
// - Array.Sort (all primitive types) → also enables span-based sorting
// - Array.Clear / Array.Copy → cheaper for small arrays
// - Buffer operations
// - Enum.CompareTo
// - stdelemref / ldelemaref JIT helpers
// - unbox helper (partial, with GC polling for the rest)

// Benefit: faster for small inputs (no managed→native transition overhead)
//          dramatically better GC pause times
//          enabled System.Half sorting support for free
```

### Additional GC Improvements

```csharp
// dotnet/runtime#32795: Reduced lock contention scanning statics → better high-core scalability
// dotnet/runtime#37894: Avoids costly memory resets unless low-memory detected
// dotnet/runtime#37159: Vectorized GC internal sorting (via damageboy's work)
// dotnet/coreclr#27729: Faster GC thread suspension
// dotnet/runtime#35896: Optimized ephemeral segment decommit timing
```

## 2. JIT Prolog Zeroing Vectorization

.NET 5 vectorized the method prolog zero'ing of locals using `xmm` registers instead of `rep stosd`, significantly reducing overhead for methods with many `Span<T>` locals.

### Before vs After

```csharp
// Heavy span usage creates many ref-containing locals the GC must zero:
[Benchmark]
public int Zeroing()
{
    ReadOnlySpan<char> s1 = "hello world";
    ReadOnlySpan<char> s2 = Nop(s1);
    ReadOnlySpan<char> s3 = Nop(s2);
    ReadOnlySpan<char> s4 = Nop(s3);
    ReadOnlySpan<char> s5 = Nop(s4);
    ReadOnlySpan<char> s6 = Nop(s5);
    ReadOnlySpan<char> s7 = Nop(s6);
    ReadOnlySpan<char> s8 = Nop(s7);
    ReadOnlySpan<char> s9 = Nop(s8);
    ReadOnlySpan<char> s10 = Nop(s9);
    return s1.Length + s2.Length + s3.Length + s4.Length + s5.Length
         + s6.Length + s7.Length + s8.Length + s9.Length + s10.Length;
}

[MethodImpl(MethodImplOptions.NoInlining)]
private static ReadOnlySpan<char> Nop(ReadOnlySpan<char> span) => default;

// .NET Core 3.1: prolog uses rep stosd — slow for many locals
// .NET 5:        prolog uses xmm registers — vectorized zeroing
// Speedup: ~30% for methods with many Span<T> locals
```

### SkipLocalsInit Attribute

```csharp
// New in .NET 5: suppress .locals init entirely for unsafe code
[module: SkipLocalsInit]  // Applied to entire System.Private.CoreLib

// Usage (requires unsafe context):
[SkipLocalsInit]
unsafe static void FastMethod()
{
    Span<byte> buffer = stackalloc byte[256];
    // buffer contents are UNDEFINED — caller must initialize before read
    // Saves zeroing cost for hot methods that will overwrite anyway
}

// WARNING: Only use when you guarantee all paths write before read
// C# compiler requires unsafe context for this attribute
```

### Zero'ing Removal by JIT

```csharp
// .NET 5 JIT also removes duplicative zero'ing when it can prove
// the zero is redundant (variable is assigned before any possible read).
// PRs: dotnet/runtime#31960, #36918, #37786, #38314
```

## 3. Bounds Check Elimination Improvements

The JIT in .NET 5 recognizes more patterns where array/span bounds checks can be safely removed.

### Modulo Indexing Pattern

```csharp
// .NET 5 JIT recognizes: array[index % const] when const <= array.Length
// The modulo guarantees the index is in range → no bounds check needed

private static bool TryToHex(int value, Span<char> span)
{
    if ((uint)span.Length <= 7)
        return false;

    // C# compiler stores this inline as static data (no heap allocation)
    ReadOnlySpan<byte> map = new byte[] {
        (byte)'0', (byte)'1', (byte)'2', (byte)'3',
        (byte)'4', (byte)'5', (byte)'6', (byte)'7',
        (byte)'8', (byte)'9', (byte)'A', (byte)'B',
        (byte)'C', (byte)'D', (byte)'E', (byte)'F'
    };

    // map has length 16; index & 0xF always produces 0–15 → no bounds check
    span[0] = (char)map[(value >> 28) & 0xF];
    span[1] = (char)map[(value >> 24) & 0xF];
    span[2] = (char)map[(value >> 20) & 0xF];
    span[3] = (char)map[(value >> 16) & 0xF];
    span[4] = (char)map[(value >> 12) & 0xF];
    span[5] = (char)map[(value >> 8) & 0xF];
    span[6] = (char)map[(value >> 4) & 0xF];
    span[7] = (char)map[value & 0xF];
    return true;
}

// .NET Core 3.1: bounds checks on every map[] and span[] access
// .NET 5: ALL bounds checks eliminated — 15% faster, 22% smaller code
```

### Off-by-One Loop Pattern

```csharp
// .NET 5 recognizes span.Length - 1 loop bounds:
private static bool IsSorted(ReadOnlySpan<int> span)
{
    for (int i = 0; i < span.Length - 1; i++)
        if (span[i] > span[i + 1])  // Both span[i] and span[i+1] bounds-check-free
            return false;
    return true;
}
// .NET Core 3.1: bounds checks on both accesses (variation not recognized)
// .NET 5: no bounds checks — 20% faster
```

### ReadOnlySpan from byte[] Literal

```csharp
// Technique: assign new byte[] to ReadOnlySpan<byte> → compiler stores in .data section
// No heap allocation at all — span wraps a pointer to static data

ReadOnlySpan<byte> lookup = new byte[] { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
// IL: ldsflda + ldc.i4.s 10 + newobj Span(void*, int)
// JIT sees the constant length → enables further bounds check elimination

// Works for: byte, sbyte, bool only (endianness concerns for larger types)
```

## 4. Covariance Check Elimination for Sealed Types

The JIT can now skip array covariance checks when the element type is `sealed`.

```csharp
private string[] _array = new string[1000];

[Benchmark]
public void CovariantChecking()
{
    string[] array = _array;
    for (int i = 0; i < array.Length; i++)
        array[i] = "default";  // string is sealed → no covariance check needed
}

// .NET Core 3.1: runtime checks on each store (array could be object[] at runtime)
// .NET 5: no covariance check — string is sealed, so string[] IS a string[]
```

### Span Constructor Optimization for Sealed T

```csharp
sealed class B : A { }

private B[] _array = new B[42];

[Benchmark]
public int Ctor() => new Span<B>(_array).Length;

// Span<T> constructor checks: if (!typeof(T).IsValueType && array.GetType() != typeof(T[]))
// .NET 5 JIT:
//   typeof(T).IsValueType → replaced with constant false (for reference types)
//   array.GetType() != typeof(T[]) → eliminated when T is sealed
// Result: 66 bytes of assembly → 17 bytes; massive speedup
```

## 5. Null Check Folding

The JIT now removes redundant null checks when a subsequent instruction will inherently fault on null.

```csharp
private (int i, int j) _value;

[Benchmark]
public int NullCheck() => _value.j++;

// .NET Core 3.1 assembly (23 bytes):
//   cmp [rcx],ecx         ← explicit null check on 'this'
//   add rcx,8
//   add rcx,4
//   mov eax,[rcx]         ← this access would fault on null anyway
//   lea edx,[rax+1]
//   mov [rcx],edx
//   ret

// .NET 5 assembly (12 bytes):
//   add rcx,0C
//   mov eax,[rcx]         ← single dereference IS the null check
//   lea edx,[rax+1]
//   mov [rcx],edx
//   ret
// 48% smaller code, fewer instructions
```

## 6. Shared Generic Inlining

.NET 5 enables inlining of methods on generic types even when using shared (reference-type) generic implementations with dictionary lookups.

```csharp
class Comparer<T> where T : IComparable<T>
{
    public static int Smallest(T t1, T t2, T t3) =>
        Compare(t1, t2) <= 0
            ? (Compare(t1, t3) <= 0 ? 0 : 2)
            : (Compare(t2, t3) <= 0 ? 1 : 2);

    [MethodImpl(MethodImplOptions.AggressiveInlining)]
    private static int Compare(T t1, T t2) => t1.CompareTo(t2);
}

// .NET Core 3.1: Compare() NOT inlined (generic dictionary lookup blocked inlining)
//   → 3 method calls per Smallest invocation
// .NET 5: Compare() IS inlined (dictionary lookups no longer block inlining)
//   → direct interface calls, massive speedup

// This fix was critical for the managed Array.Sort port (floating-point NaN handling)
```

## 7. Throw Helper Deduplication

The JIT consolidates identical ThrowHelper call sites from inlined code into a single location.

```csharp
[Benchmark]
public int ThrowHelpers()
{
    var arr = new int[10];
    var s0 = new Span<int>(arr, _offset, 1);
    var s1 = new Span<int>(arr, _offset + 1, 1);
    var s2 = new Span<int>(arr, _offset + 2, 1);
    var s3 = new Span<int>(arr, _offset + 3, 1);
    var s4 = new Span<int>(arr, _offset + 4, 1);
    var s5 = new Span<int>(arr, _offset + 5, 1);
    return s0[0] + s1[0] + s2[0] + s3[0] + s4[0] + s5[0];
}

// .NET Core 3.1: 6 separate ThrowArgumentOutOfRangeException call sites
// .NET 5: 1 shared call site — all failed checks jump to same location
// Significantly smaller code
```

## 8. Type Check and typeof Optimizations

```csharp
// typeof(T).IsValueType → constant true/false at JIT time
// typeof(T1).IsAssignableFrom(typeof(T2)) → constant at JIT time
// array.GetType() != typeof(T[]) → eliminated when T is sealed

// "constantString".Length → constant value (no property access)
int len = "hello".Length; // JIT replaces with: 5

// typeof(T).IsValueType enables Span<T> hot path for value types
// to skip covariance checks entirely
```

## 9. ARM64 Intrinsics and Vectorization

.NET 5 added thousands of ARM64 hardware intrinsics alongside the existing x86/x64 set from .NET Core 3.0.

```csharp
using System.Numerics;
using System.Runtime.Intrinsics;
using System.Runtime.Intrinsics.Arm;

// BitOperations now uses ARM equivalents:
int popcount = BitOperations.PopCount(value);
// x86: POPCNT instruction
// ARM64: VCNT/CNT instruction (new in .NET 5)

int lzc = BitOperations.LeadingZeroCount(value);
// x86: LZCNT
// ARM64: CLZ (new in .NET 5)

// BitArray uses ARM64 intrinsics for And/Or/Xor/Not operations
// Vector<T> operations optimized for ARM64
// Vector.Ceiling / Vector.Floor use FRINTP/FRINTM on ARM64
```

## 10. Covariant Interface Cast Caching

Runtime helper optimization that caches covariant interface type checks, making repeated casts/checks amortized O(1).

```csharp
private List<string> _list = new List<string>();

[Benchmark]
public bool IsIReadOnlyCollection() => IsIReadOnlyCollection(_list);

[MethodImpl(MethodImplOptions.NoInlining)]
private static bool IsIReadOnlyCollection(object o) => o is IReadOnlyCollection<int>;

// IReadOnlyCollection<out T> is covariant — checking IReadOnlyCollection<int>
// against List<string> requires expensive covariant cast in 3.1
// .NET 5 caches the result → subsequent checks are fast
// ~12x faster for the negative case
```

## 11. Generic Dictionary Expansion

Fast lookup slots for generic method dictionaries are no longer limited to a fixed count.

```csharp
[MethodImpl(MethodImplOptions.NoInlining)]
private static object GenericMethod<T>(int level)
{
    switch (level)
    {
        case 0: return typeof(T);
        case 1: return typeof(List<T>);
        case 2: return typeof(List<List<T>>);
        // ... up to case 13
        default: return typeof(List<List<List<List<List<List<List<List<List<List<List<List<List<T>>>>>>>>>>>>>);
    }
}

// .NET Core 3.1: only a few fast slots; higher cases fall back to slow hash table
// .NET 5: unlimited fast slots for all generic lookups
// ~40% faster when exceeding the old slot limit
```

## 12. Collections Improvements

### Dictionary<TKey, TValue>

```csharp
// Three key improvements:
// 1. Ref returns: shared lookup returns ref to slot instead of index
//    → avoids second bounds check in indexer/TryGetValue/ContainsKey
// 2. Faster bucket mapping: hashcode % numBuckets replaced with
//    multiply-and-shift (Lemire's fastmod) on 64-bit
// 3. Field reordering for better JIT codegen

private Dictionary<int, int> _dictionary = Enumerable.Range(0, 10_000).ToDictionary(i => i);

[Benchmark]
public int Sum()
{
    Dictionary<int, int> dictionary = _dictionary;
    int sum = 0;
    for (int i = 0; i < 10_000; i++)
        if (dictionary.TryGetValue(i, out int value))
            sum += value;
    return sum;
}
// ~15–20% faster in .NET 5
```

### HashSet<T> Rewrite

```csharp
// HashSet<T> re-synced with Dictionary<TKey,TValue>'s optimized implementation
// Gains include: ref returns, Lemire fastmod, better field layout

private HashSet<int> _set = Enumerable.Range(0, 10_000).ToHashSet();

[Benchmark]
public int Sum()
{
    HashSet<int> set = _set;
    int sum = 0;
    for (int i = 0; i < 10_000; i++)
        if (set.Contains(i))
            sum += i;
    return sum;
}
// Even larger gains than Dictionary (starting from worse baseline)
```

### ConcurrentDictionary<TKey, TValue>

```csharp
// Similar improvements ported from Dictionary<TKey,TValue>
private ConcurrentDictionary<int, int> _dictionary =
    new ConcurrentDictionary<int, int>(
        Enumerable.Range(0, 10_000).Select(i => new KeyValuePair<int, int>(i, i)));

// ~10–15% faster
```

### ImmutableArray<T> Foreach

```csharp
// AggressiveInlining added to ImmutableArray<T>.GetEnumerator()
// JIT recognizes the underlying array → generates tight array iteration code
// Assembly: 97 bytes → 59 bytes, significantly faster

private ImmutableArray<int> _array = ImmutableArray.Create(
    Enumerable.Range(0, 100_000).ToArray());

[Benchmark]
public int Sum()
{
    int sum = 0;
    foreach (int i in _array)
        sum += i;
    return sum;
}
// ~40% faster
```

### ImmutableList<T>.Contains

```csharp
// Contains now uses recursive tree search instead of Enumerator-based IndexOf
// ImmutableList<T> is an AVL tree — recursive search avoids enumerator overhead

private ImmutableList<int> _list = ImmutableList.Create(
    Enumerable.Range(0, 1_000).ToArray());

[Benchmark]
public int Sum()
{
    int sum = 0;
    for (int i = 0; i < 1_000; i++)
        if (_list.Contains(i))
            sum += i;
    return sum;
}
// ~70% faster
```

### BitArray Vectorization

```csharp
// BitArray operations vectorized with AVX2, SSE2, and ARM64 intrinsics
private bool[] _array;

[GlobalSetup]
public void Setup()
{
    var r = new Random(42);
    _array = Enumerable.Range(0, 1000).Select(_ => r.Next(0, 2) == 0).ToArray();
}

[Benchmark]
public BitArray Create() => new BitArray(_array);
// Massive speedup for construction, And, Or, Xor, Not operations
```

## 13. LINQ Improvements

### OrderBy via Span-Based Sort

```csharp
// LINQ OrderBy now uses span-based sorting with Comparison<T> delegates
// Avoids multiple levels of indirection on every comparison

var r = new Random(42);
int[] _array = Enumerable.Range(0, 1_000).Select(_ => r.Next()).ToArray();

[Benchmark]
public void Sort()
{
    foreach (int i in _array.OrderBy(i => i)) { }
}
// Measurably faster — one-line change in the framework
```

### SkipLast Optimization

```csharp
// SkipLast now special-cases IList<T> and IPartition<T>
// Re-expressed as a Take operation when length is cheaply known
IEnumerable<int> data = Enumerable.Range(0, 100).ToList();
int result = data.SkipLast(5).Sum();
// Significantly less overhead for list-backed sources
```

### Any() Optimization

```csharp
// Any() now special-cases ICollection<T>.Count (like Count() always did)
// Before .NET 5: Any() = GetEnumerator + MoveNext (1 allocation + 2 interface dispatches)
// After .NET 5:  Any() checks ICollection<T>.Count first (0 allocations, 1 dispatch)

List<string> list = new List<string> { "a", "b", "c" };
bool hasItems = list.Any(); // Now as fast as Count() != 0

// Previously Count() != 0 was actually faster than Any() for List<T>
```

## 14. Text Processing

### char Improvements

```csharp
// char.IsWhiteSpace: fewer instructions, less branching
// → benefits string.IsNullOrWhiteSpace, Trim, etc.

[Benchmark]
public int Trim() => " test ".AsSpan().Trim().Length;
// Measurably faster due to char.IsWhiteSpace improvement

// char.ToUpperInvariant / char.ToLowerInvariant: better inlining, streamlined call paths
[Benchmark]
public int ToUpperInvariant(string s)
{
    int sum = 0;
    for (int i = 0; i < s.Length; i++)
        sum += char.ToUpperInvariant(s[i]);
    return sum;
}
// ~25% faster
```

### Primitive ToString

```csharp
// Int32.ToString() gains inlineable fast paths
[Benchmark] public string IntToString() => 12345.ToString();
// ~15–20% faster

// byte.ToString() similarly improved
[Benchmark] public string ByteToString() => ((byte)123).ToString();
```

### DateTime Formatting

```csharp
// Optimized tick-count → day/month/year decomposition
// "o" format (round-trip) ~30% faster

private DateTime _dt = DateTime.Now;
private char[] _chars = new char[100];
private byte[] _bytes = new byte[100];

[Benchmark] public bool FormatChars() => _dt.TryFormat(_chars, out _, "o");
[Benchmark] public bool FormatBytes() => Utf8Formatter.TryFormat(_dt, _bytes, out _, 'O');
```

### UTF8 Encoding

```csharp
// Better stack allocation and JIT devirtualization for small inputs
[Benchmark]
public string Roundtrip()
{
    byte[] bytes = Encoding.UTF8.GetBytes("this is a test");
    return Encoding.UTF8.GetString(bytes);
}
// ~15% faster for small strings
```

### Latin1 Encoding Vectorization

```csharp
// ISO-8859-1 ("Latin1") encoding vectorized (based on ASCII vectorization)
// Important for HTTP protocol parsing (Kestrel, HttpClient)

private static readonly Encoding s_latin1 = Encoding.GetEncoding("iso-8859-1");

[Benchmark]
public string Roundtrip()
{
    byte[] bytes = s_latin1.GetBytes("this is a test. this is only a test. did it work?");
    return s_latin1.GetString(bytes);
}
// ~3-4x faster
```

### JavaScriptEncoder Vectorization

```csharp
// FindFirstCharacterToEncodeUtf8 and FindFirstCharToEncode vectorized with SSSE3
private char[] _dest = new char[1000];

[Benchmark]
public void Encode() => JavaScriptEncoder.Default.Encode(
    "This is a test to see how fast we can encode something that does not actually need encoding",
    _dest, out _, out _);
// ~3x faster for inputs that don't need encoding
```

## 15. Regular Expressions

### Multiline ^ Anchor Vectorization

```csharp
// FindFirstChar now uses vectorized IndexOf to skip to next newline
// when RegexOptions.Multiline is specified with ^ anchor

private readonly string _input = /* Romeo and Juliet text */;
private Regex _regex;

[GlobalSetup]
public void Setup() => _regex = new Regex(
    @"^.*\blove\b.*$",
    RegexOptions.Multiline | (Compiled ? RegexOptions.Compiled : RegexOptions.None));

[Benchmark]
public int Count() => _regex.Matches(_input).Count;
// ~3x faster (Compiled), ~4x faster (Interpreted)
```

### IgnoreCase Optimization

```csharp
// Avoids char.ToLower call when only one character can lowercase to the target
private readonly Regex _regex = new Regex("hello.*world",
    RegexOptions.Compiled | RegexOptions.IgnoreCase);
private readonly string _input = "abcdHELLO" + new string('a', 128) + "WORLD123";

[Benchmark]
public bool IsMatch() => _regex.IsMatch(_input);
// Reduced TextInfo virtual calls; cached TextInfo instead of CultureInfo
```

### Atomic Loop Scan Position Advancement

```csharp
// For regex beginning with an atomic loop, the scan loop advances
// to where the loop ended rather than where it started
// Massive reduction in overhead for many inputs

private Regex _email = new Regex(@"[\w\.+-]+@[\w\.-]+\.[\w\.-]+", RegexOptions.Compiled);
private Regex _uri = new Regex(@"[\w]+://[^/\s?#]+[^\s?#]+(?:\?[^\s#]*)?(?:#[^\s]*)?", RegexOptions.Compiled);
private Regex _ip = new Regex(@"(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9])\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9])", RegexOptions.Compiled);

// Email: ~6x faster, URI: ~4x faster, IP: ~3x faster
```

### Regex Compilation Speed

```csharp
// JIT improvements for regex-generated IL:
// 1. Fixed quadratic-time code paths in JIT triggered by regex IL
// 2. Changed regex IL emission to match C# compiler patterns (better JIT optimization)
// Result: 20%+ reduction in JIT time for complex regex sets
// (hundreds of complex regexes benefit most)
```

## 16. Threading and Async

### Async ValueTask Pooling

```csharp
// .NET 5 introduces implicit caching of async ValueTask/ValueTask<T> state machines
// Opt-in via: DOTNET_SYSTEM_THREADING_POOLASYNCVALUETASKS=1

[Benchmark]
public async Task ValueTaskCost()
{
    for (int i = 0; i < 1_000; i++)
        await YieldOnce();
}

private static async ValueTask YieldOnce() => await Task.Yield();

// Without pooling: 1000+ allocations
// With pooling:    amortized 0 allocations (state machines reused from pool)

// IMPORTANT: Only works when ValueTask is awaited directly
// Use CA2012 analyzer to detect misuse
```

### C# Compiler Async Improvements

```csharp
// Roslyn PR #41253: avoids struct copy in async builder code
//   → helps async ValueTask<T> methods where builder struct is large

// Roslyn PR #45262: tweaks generated code to play better with
//   the JIT's zeroing optimizations
//   → especially beneficial for async ValueTask<TLargeStruct> methods
```

### Task.ContinueWith Optimization

```csharp
// Optimized for the common case where antecedent Task doesn't fault
// Used in patterns: task.ContinueWith(OnlyOnFaulted) for error logging

tasks[i].Task.ContinueWith(
    _ => { },
    CancellationToken.None,
    TaskContinuationOptions.OnlyOnFaulted | TaskContinuationOptions.ExecuteSynchronously,
    TaskScheduler.Default);
tasks[i].SetResult();
// Significantly less overhead when task succeeds (common case)
```

### ARM Threading Optimizations

```csharp
// Volatile access reduction on ARM/ARM64 (which have weaker memory model):
// - ThreadPool: removed several volatile accesses per work item queued
// - ConcurrentDictionary: volatile hoisted out of loops → 30% faster on ARM
// - ConcurrentDictionary: volatile removed from a field entirely
// These have no effect on x86/x64 but major impact on ARM
```

## 17. Networking

### Socket Improvements (Linux)

```csharp
// Epoll thread model rearchitected:
// - Batch queueing: one work item per epoll batch instead of one per event
// - Reduced from N/2 epoll threads to typically 1
// - Configurable: DOTNET_SYSTEM_NET_SOCKETS_THREAD_COUNT=<count>

// Experimental inline completions (advanced, dangerous):
// DOTNET_SYSTEM_NET_SOCKETS_INLINE_COMPLETIONS=1
// Runs socket continuations on epoll threads — no thread pool queueing
// WARNING: Blocking on a continuation can deadlock the epoll thread

// Syscall optimization: uses send/recv instead of sendmsg/recvmsg for single buffers
// Lock-free request handling replaces lock-based approach
// Interface cast elimination in hot paths
```

### Socket Allocation Reduction

```csharp
// Removed allocations from Connect, Bind (leftover CAS clones)
// Windows SafeSocketHandle: 1 fewer allocation
// ConnectAsync shares internal SocketAsyncEventArgs with subsequent ReceiveAsync
// Pinned Object Heap used for pre-pinned buffers on Windows (no GCHandle needed)
// Unix: stack allocation for vectored I/O SendAsync/ReceiveAsync

Socket _client, _server;
byte[] _buffer = new byte[8];
List<ArraySegment<byte>> _buffers = new List<ArraySegment<byte>>();

[Benchmark]
public async Task SendReceive()
{
    await _client.SendAsync(_buffers, SocketFlags.None);
    int total = 0;
    while (total < _buffer.Length)
        total += await _server.ReceiveAsync(_buffers, SocketFlags.None);
}
// Less allocation per operation
```

### Uri Improvements

```csharp
// Constructor: reduced unnecessary overhead for all URIs
[Benchmark]
public Uri Ctor() => new Uri("https://github.com/dotnet/runtime/pull/36915");
// Faster construction

// PathAndQuery: now cached (important for HttpClient which calls it per request)
private Uri _uri = new Uri("http://github.com/dotnet/runtime");
[Benchmark]
public string PathAndQuery() => _uri.PathAndQuery;
// First call: creates + caches; subsequent: returns cached

// EscapeDataString: rewritten with spans and Runes (safe, no char[] intermediary)
// Unicode: massive gains; long ASCII: significant gains
Uri.EscapeDataString(longString);

// UnescapeDataString: uses vectorized IndexOf, stack allocation
Uri.UnescapeDataString(escapedString);

// Uri comparison and GetHashCode: faster, especially for relative URIs
```

### HTTP/2 Scalability

```csharp
// Significant HTTP/2 improvements:
// 1. Custom CopyToAsync for HTTP/2 response stream
// 2. Reduced header processing allocations (avoided forcing lazy state)
// 3. Fewer/shorter-held locks (HTTP/2 multiplexes on one connection)
// 4. Changed locking mechanisms in critical paths
// 5. More headers in known-headers optimization
// 6. Reduced cancellation and trailing-header allocations (gRPC benefit)

private HttpMessageInvoker _client = new HttpMessageInvoker(
    new SocketsHttpHandler { UseCookies = false, UseProxy = false, AllowAutoRedirect = false });

// 50K GET requests over HTTP/2:
// .NET Core 3.1: ~2.4s, 89MB allocated
// .NET 5:        ~1.8s, 27MB allocated (~70% less allocation)
```

### HttpClient Header Improvements

```csharp
// TryAddWithoutValidation now truly skips validation
// Better known-header lookup (avoids allocations for recognized headers)
// HttpHeaders internal collection type: less allocation
// Date/Server response headers: zero-allocation in common cases
// Lazy initialization: pay-for-play only when headers are accessed

// Result for typical HTTP GET:
// ~30–50% less memory allocation per request
```

### DNS Async Rewrite

```csharp
// Dns.XxAsync methods rewritten on top of async (instead of Begin/EndXx)
// Simpler, faster, less allocation

private string _hostname = Dns.GetHostName();
[Benchmark]
public Task<IPAddress[]> Lookup() => Dns.GetHostAddressesAsync(_hostname);
// Less allocation, slightly faster
```

## 18. System.Text.Json

### Collection Serialization

```csharp
// Converter model refactored for collections → measurable improvement

private MemoryStream _stream = new MemoryStream();
private DateTime[] _array = Enumerable.Range(0, 1000)
    .Select(_ => DateTime.UtcNow).ToArray();

[Benchmark]
public Task LargeArray()
{
    _stream.Position = 0;
    return JsonSerializer.SerializeAsync(_stream, _array);
}
// ~20% faster for large arrays

private Dictionary<string, int> _instance = new Dictionary<string, int>
{
    { "One", 1 }, { "Two", 2 }, { "Three", 3 }, { "Four", 4 }, { "Five", 5 },
    { "Six", 6 }, { "Seven", 7 }, { "Eight", 8 }, { "Nine", 9 }, { "Ten", 10 },
};

[Benchmark]
public async Task Dictionary()
{
    _stream.Position = 0;
    await JsonSerializer.SerializeAsync(_stream, _instance);
}
// ~15% faster
```

### Type Metadata Caching

```csharp
// New caching layer for type metadata in JsonSerializer
// Reduces lookup cost on every serialize/deserialize
public struct MyAwesomeType
{
    public string SomeString { get; set; }
    public int SomeInt { get; set; }
    public double SomeDouble { get; set; }
    public byte SomeByte { get; set; }
}

[Benchmark]
public Task SimpleType()
{
    _stream.Position = 0;
    return JsonSerializer.SerializeAsync(_stream, _instance);
}
// ~10% faster for small types
```

## 19. New Performance-Focused APIs

### GC.AllocateArray and GC.AllocateUninitializedArray

```csharp
// Uninitialized: skip zeroing (unless contains references)
byte[] buffer = GC.AllocateUninitializedArray<byte>(1024);
// Saves zeroing cost — must be fully written before read

// Pinned Object Heap: array will never be moved in memory
byte[] pinnedBuf = GC.AllocateArray<byte>(1024, pinned: true);
// No need for 'fixed' or GCHandle when passing to native code
// Used internally by SocketAsyncEventArgs on Windows
```

### CollectionsMarshal.AsSpan

```csharp
// Direct span-based access to List<T>'s backing array
List<int> list = new List<int> { 1, 2, 3, 4, 5 };
Span<int> span = CollectionsMarshal.AsSpan(list);
span[2] = 99; // Modify in-place without bounds checking overhead
// WARNING: Do not add/remove from list while span is in use
```

### MemoryExtensions.Sort (Span Sort)

```csharp
// Sort arbitrary spans — not just arrays
Span<int> data = stackalloc int[] { 5, 3, 1, 4, 2 };
data.Sort(); // No heap allocation, in-place span sort

// Sort with keys:
Span<int> keys = stackalloc int[] { 3, 1, 2 };
Span<string> values = new[] { "c", "a", "b" };
keys.Sort(values); // Sorts both by keys
```

### StringSplitOptions.TrimEntries

```csharp
// Trims each split result, avoiding extra string allocations
string csv = "  hello , world ,  test  ";

// Before .NET 5:
string[] parts = csv.Split(',');
for (int i = 0; i < parts.Length; i++)
    parts[i] = parts[i].Trim(); // Extra allocation per element

// .NET 5:
string[] parts5 = csv.Split(',', StringSplitOptions.TrimEntries);
// No intermediate untrimmed strings allocated

// Combine with RemoveEmptyEntries:
string[] filtered = csv.Split(',',
    StringSplitOptions.TrimEntries | StringSplitOptions.RemoveEmptyEntries);
```

### Task.WhenAny(Task, Task) Two-Argument Overload

```csharp
// Optimized for the most common case (2 tasks)
// Just recompile to pick up the faster overload — no code changes needed

private Task _incomplete = new TaskCompletionSource<bool>().Task;

[Benchmark]
public Task OneAlreadyCompleted() => Task.WhenAny(Task.CompletedTask, _incomplete);
// .NET Core 3.1: allocates params Task[] + internal list
// .NET 5: no array allocation, optimized for exactly 2 tasks
```

### Non-Generic TaskCompletionSource

```csharp
// No more ambiguity about which T to use for "void" tasks
var tcs = new TaskCompletionSource(); // non-generic — new in .NET 5
tcs.SetResult(); // No useless TResult storage

// Before .NET 5:
var tcs_old = new TaskCompletionSource<bool>(); // What is bool for? Nothing.
tcs_old.SetResult(false); // Wasted TResult space
```

### Unsafe.SkipInit<T>

```csharp
// Satisfies definite assignment without actually writing
// For performance-critical code where the value will be immediately overwritten

[MethodImpl(MethodImplOptions.AggressiveInlining)]
static bool TryParse(ReadOnlySpan<byte> source, out int value)
{
    Unsafe.SkipInit(out value); // No zero-write; saves one instruction
    if (source.IsEmpty)
        return false;
    // ... actual parsing that writes 'value' ...
    return true;
}
// Used in Decimal, IntPtr, Matrix4x4, Utf8Parser, UTF8Encoding
```

### SuppressGCTransitionAttribute

```csharp
// For P/Invokes: skip cooperative→preemptive GC mode transition
// Saves ~10-20ns per call — only for VERY short native calls

[DllImport("kernel32")]
[SuppressGCTransition] // DANGEROUS: native code MUST be very short
static extern long GetTickCount64();

// Rules:
// - Native function must return quickly (< ~1μs)
// - Native function must not throw, block, or allocate
// - Native function must not call back into managed code
// - The caller MUST NOT trigger a GC while in the transition
```

### MemoryMarshal.GetArrayDataReference

```csharp
// Returns ref to first element (or where it would be if empty)
// No bounds check, no length check — pure pointer arithmetic
ref int first = ref MemoryMarshal.GetArrayDataReference(array);
// Used internally in cast helpers, Buffer.Memmove, and other low-level code

// WARNING: No validation performed — dangerous for empty arrays
```

### BinaryPrimitives Float/Double Read/Write

```csharp
// New in .NET 5: floating-point endian-aware read/write
double value = BinaryPrimitives.ReadDoubleBigEndian(buffer);
BinaryPrimitives.WriteDoubleLittleEndian(buffer, 3.14);

float f = BinaryPrimitives.ReadSingleBigEndian(buffer);
BinaryPrimitives.WriteSingleLittleEndian(buffer, 2.71f);

// Also: TryRead/TryWrite variants
bool ok = BinaryPrimitives.TryReadDoubleBigEndian(buffer, out double val);
```

### Environment.ProcessId

```csharp
// New efficient way to get current process ID
int pid = Environment.ProcessId;

// vs. old way (allocates finalizable Process object every call):
int pid_old = Process.GetCurrentProcess().Id; // ~100x slower, allocates
```

### SocketAsyncEventArgs Unsafe Constructor

```csharp
// Skip ExecutionContext capture for maximum socket performance
var saea = new SocketAsyncEventArgs(unsafeSuppressExecutionContextFlow: true);
// AsyncLocal<T> values will NOT propagate to callbacks
// Only use when you know ExecutionContext is not needed
```

### HttpClient.Send (Synchronous)

```csharp
// New synchronous Send method — avoids sync-over-async tax
using var response = httpClient.Send(request);
// Better than: httpClient.SendAsync(request).GetAwaiter().GetResult()
// Used internally for X509 certificate downloads on Linux
// and in HttpWebRequest.GetResponse()
```

## 20. Trimming Improvements

.NET 5 improved linker trimmability of core libraries to reduce application size (critical for Blazor/WASM).

### Key Techniques

```csharp
// 1. Lazy initialization instead of static constructor field init
//    → allows linker to trim fields not referenced by reachable code

// 2. Feature switches: linker replaces properties with constants
//    → entire code paths guarded by the switch are trimmed

// 3. API rerouting: Regex(string) no longer calls Regex(string, options)
//    → if RegexOptions.Compiled not used, RegexCompiler trimmed entirely

// 4. Dependency reduction:
//    - System.Net.Http no longer depends on System.Text.RegularExpressions
//    - XML library uses HttpClient instead of WebRequest (removes System.Net.Requests)
//    - Non-generic Queue/Stack replaced with generic versions in System.Xml

// 5. New trim safety attributes:
[DynamicallyAccessedMembers(DynamicallyAccessedMemberTypes.PublicMethods)]
// Tells linker which members must be preserved for reflection
```

## 21. Peanut Butter Improvements

Small widespread optimizations that collectively make a measurable difference.

```csharp
// Assembly loading: small implementation assemblies merged → fewer to load

// Math: double.IsNaN / float.IsNaN — smaller, faster code
//       Math.CopySign / MathF.CopySign — SSE/AMD64 intrinsics
//       Matrix3x2/Matrix4x4 — improved hash code generation

// Crypto: BinaryPrimitives used in System.Security.Cryptography
//         CryptoConfig.CreateFromName — up to 10x faster

// Interop: Reduced entrypoint probing on Linux (skip ExactSpelling checks)
//          sizeof(T) instead of Marshal.SizeOf<T>() in many places
//          More blittable types, spans, ref locals

// Reflection Emit: ILGenerator auto-selects shortest opcode variant
//   (Ldc_I4 → Ldc_I4_S → Ldc_I4_1, etc.)

// I/O: BinaryWriter.Write(string) fast path for common inputs
//       System.IO.Packaging: O(1) instead of O(N) relationship lookups

// String.Split('.') → now uses Split(char) overload instead of Split(params char[])
//   → no char[] allocation per call (new overload added in .NET)
```

## 22. New Roslyn Analyzers

.NET 5 SDK ships multiple performance-focused analyzers.

```csharp
// CA: Detect accidental allocations from range indexing
Span<char> span = "hello world"[1..3]; // WARN: allocates substring
Span<char> span = "hello world".AsSpan()[1..3]; // FIX: no allocation

// CA: Prefer Memory overloads for Stream.Read/WriteAsync
await stream.WriteAsync(buffer, 0, buffer.Length); // WARN: old overload, returns Task<int>
await stream.WriteAsync(buffer);                   // FIX: Memory overload, returns ValueTask

// CA: Prefer typed StringBuilder.Append overloads
builder.Append(intValue.ToString()); // WARN: unnecessary string allocation
builder.Append(intValue);            // FIX: direct int append

// CA: Prefer StringBuilder.Append(char) over Append(string) for single chars
builder.Append(":");  // WARN: string overload
builder.Append(':');   // FIX: char overload — more efficient

// CA: Prefer IsEmpty over Count for concurrent collections
if (_queue.Count == 0) // WARN: expensive exact count
if (_queue.IsEmpty)    // FIX: efficient emptiness check

// CA: Prefer Environment.ProcessId
Process.GetCurrentProcess().Id  // WARN: allocates finalizable object
Environment.ProcessId           // FIX: cached, no allocation

// CA: Avoid stackalloc in loops
for (int i = 0; i < n; i++)
    Span<byte> buf = stackalloc byte[256]; // WARN: stack grows unbounded
```

---

## Summary Table

| Area | Pattern / API | Improvement | Notes |
|------|--------------|-------------|-------|
| GC | Mark-phase work stealing | Faster Server GC collections | Automatic, .NET 5+ |
| GC | Native→managed port (Array.Sort, etc.) | Pause: 6s → 0.16s | Thread suspendable in managed code |
| GC | Ephemeral decommit optimization | Less memory overhead | Automatic |
| GC | Statics scanning lock reduction | Better high-core scalability | Automatic |
| JIT | Prolog zeroing vectorization | ~30% faster for many Span locals | Uses xmm registers |
| JIT | `[SkipLocalsInit]` | Eliminates .locals init zeroing | Requires unsafe context |
| JIT | Bounds check: `index % const` | Eliminated when const ≤ length | Hex lookup tables |
| JIT | Bounds check: `Length - 1` loops | Eliminated for off-by-one patterns | IsSorted-style loops |
| JIT | Covariance check elimination | Skipped for sealed types | string[], sealed class arrays |
| JIT | Null check folding | Removes redundant null checks | 48% smaller code in some cases |
| JIT | Shared generic inlining | Inlines across generic dictionary lookups | Critical for Array.Sort port |
| JIT | Throw helper deduplication | 6 call sites → 1 | Smaller inlined code |
| JIT | `typeof(T).IsValueType` → constant | Eliminates runtime type checks | Span<T> constructor benefit |
| JIT | `"str".Length` → constant | No property call | ~250 PRs total in JIT |
| JIT | ARM64 hardware intrinsics | Thousands of new intrinsics | BitOperations, Vector, BitArray |
| Runtime | Covariant cast caching | ~12x faster for negative case | IReadOnlyCollection etc. |
| Runtime | Generic dictionary fast slots | No more slot limit | Unlimited fast lookups |
| Collections | Dictionary ref returns + fastmod | ~15–20% faster lookup | Lemire's fast remainder |
| Collections | HashSet<T> rewrite | Similar gains to Dictionary | Re-synced with Dictionary impl |
| Collections | ConcurrentDictionary improvements | ~10–15% faster | Ported from Dictionary |
| Collections | ImmutableArray foreach | ~40% faster | AggressiveInlining on GetEnumerator |
| Collections | ImmutableList.Contains | ~70% faster | Recursive tree search |
| Collections | BitArray vectorization | Massive speedup | AVX2 + SSE2 + ARM64 |
| LINQ | OrderBy span-based sort | Measurably faster | One-line framework change |
| LINQ | SkipLast IList<T> special-case | Reduced overhead | Re-expressed as Take |
| LINQ | Any() ICollection check | Consistent with Count() | Fixes prevailing wisdom |
| Text | char.IsWhiteSpace | Fewer instructions | Benefits Trim, IsNullOrWhiteSpace |
| Text | Int32.ToString() | ~15–20% faster | Inlineable fast paths |
| Text | DateTime "o" format | ~30% faster | Tick decomposition optimized |
| Text | UTF8 Encoding | ~15% faster (small inputs) | Stack alloc + devirtualization |
| Text | Latin1 Encoding | ~3–4x faster | Vectorized |
| Text | JavaScriptEncoder | ~3x faster | SSSE3 vectorization |
| Regex | Multiline ^ anchor | ~3–4x faster | Vectorized IndexOf for newlines |
| Regex | IgnoreCase bypass | Reduced virtual calls | Single-char lowercase check |
| Regex | Atomic loop start advance | ~3–6x faster | Scan position optimization |
| Regex | IL compilation speed | ~20% faster JIT time | Fixed quadratic paths |
| Async | ValueTask pooling (opt-in) | Amortized 0 allocations | `DOTNET_SYSTEM_THREADING_POOLASYNCVALUETASKS=1` |
| Async | C# compiler async improvements | Less overhead for ValueTask<T> | Struct copy elimination |
| Async | Task.ContinueWith(OnlyOnFaulted) | Faster common (non-faulted) case | Error-logging pattern |
| Threading | ARM volatile reduction | ~30% on ARM for ConcurrentDictionary | No effect on x86/x64 |
| Network | Epoll batch queueing | Better scalability (Linux) | Fewer epoll threads |
| Network | Socket syscall optimization | Less overhead per I/O (Linux) | send/recv vs sendmsg/recvmsg |
| Network | Socket allocation reduction | Fewer allocations per operation | POH, stack alloc, shared SAEA |
| Network | Uri construction/caching | Faster construction, cached PathAndQuery | Important for HttpClient |
| Network | Uri.EscapeDataString | Massive gains for Unicode | Span+Rune based rewrite |
| Network | HTTP/2 scalability | ~70% less allocation | Fewer locks, better header handling |
| Network | HttpClient headers | ~30–50% less allocation | Known-header optimization |
| Network | DNS async rewrite | Less allocation | Inverted Begin/End → Async |
| JSON | Collection serialization | ~20% faster large collections | Converter model refactored |
| JSON | Type metadata caching | ~10% faster small types | Reduces per-call lookup cost |
| API | `GC.AllocateUninitializedArray<T>` | Skip zeroing for perf | Must write before read |
| API | `GC.AllocateArray<T>(pinned: true)` | Pinned Object Heap | No GCHandle needed |
| API | `CollectionsMarshal.AsSpan` | Direct List<T> backing access | Avoid copy/bounds overhead |
| API | `MemoryExtensions.Sort` | Sort spans in-place | No heap allocation |
| API | `StringSplitOptions.TrimEntries` | Fewer string allocations | Combine with RemoveEmptyEntries |
| API | `Task.WhenAny(Task, Task)` | No params array for 2 tasks | Auto-selected on recompile |
| API | `TaskCompletionSource` (non-generic) | No wasted TResult | Cleaner + smaller |
| API | `Unsafe.SkipInit<T>` | Skip definite assignment | Performance-critical paths |
| API | `SuppressGCTransitionAttribute` | ~10–20ns saved per P/Invoke | Very short native calls only |
| API | `MemoryMarshal.GetArrayDataReference` | No bounds check ref access | Low-level optimization |
| API | `Environment.ProcessId` | Cached, no allocation | Replaces Process.GetCurrentProcess().Id |
| API | `HttpClient.Send` (synchronous) | Avoids sync-over-async | Interface constraints |
| API | `BinaryPrimitives.Read/WriteDouble/Single` | Endian-aware float I/O | CBOR, protocol support |
| Trimming | Linker improvements | Smaller WASM/Blazor apps | Feature switches, lazy init, rerouting |
| Analyzers | Range indexing allocation | Flags hidden allocations | `.AsSpan()[1..3]` fix |
| Analyzers | Stream Memory overloads | Flags old Read/WriteAsync | ValueTask return type |
| Analyzers | StringBuilder typed Append | Flags `.ToString()` in Append | Direct typed overload |
| Analyzers | IsEmpty over Count | Flags concurrent collection Count | ConcurrentQueue etc. |
| Analyzers | Environment.ProcessId | Flags Process.GetCurrentProcess().Id | Cached replacement |
| Analyzers | stackalloc in loops | Flags unbounded stack growth | Correctness + perf |
