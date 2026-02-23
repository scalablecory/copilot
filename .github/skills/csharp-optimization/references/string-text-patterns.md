# C# Performance: String, Text & Encoding Patterns

> Part of the [csharp-optimization](../SKILL.md) skill. Covers string optimization, UTF-8, SearchValues, Regex source generation, formatting, span-based text processing, and dictionary alternate lookup for parsed spans.

## String Optimization

```csharp
// Prefer char overload over string for single characters
builder.Append(':');           // GOOD
builder.Append(":");          // BAD — allocates or slower

// Prefer StringSplitOptions.TrimEntries (.NET 5+)
string[] parts = line.Split(',', StringSplitOptions.TrimEntries | StringSplitOptions.RemoveEmptyEntries);

// Use string.Create for complex formatting
string hex = string.Create(8, value, static (span, val) =>
{
    ReadOnlySpan<char> map = "0123456789ABCDEF";
    for (int i = 7; i >= 0; i--, val >>= 4)
        span[i] = map[val & 0xF];
});

// Prefer ReadOnlySpan<char> slicing over Substring
ReadOnlySpan<char> slice = str.AsSpan(start, length); // No allocation
```

**UTF-8 String Literals (C# 11 / .NET 7+)** — Compile-time UTF-8 encoding with zero allocation:

```csharp
// "..."u8 produces ReadOnlySpan<byte> with UTF-8 encoding done at compile time
ReadOnlySpan<byte> greeting = "hello"u8;
// Stored in PE data section — zero allocation, zero runtime encoding cost
// JIT can see the length is 5 → enables constant folding

// Ideal for HTTP headers, protocol constants, JSON property names:
static ReadOnlySpan<byte> ContentType => "application/json"u8;
static ReadOnlySpan<byte> CrLf => "\r\n"u8;
```

**`switch` on `ReadOnlySpan<char>` (C# 11)** — Pattern-match spans without allocation:

```csharp
// Replace string-trimming + string-switching with span-based switching
switch (attr.Value.AsSpan().Trim(" \t\n\r"))
{
    case "preserve": return Preserve;
    case "default": return Default;
}
// Avoids string allocation from Trim — direct span comparison
```

**Prefer span-based IndexOfAny over cached char[] (.NET 7+)**:

```csharp
// BAD: Allocates and caches char[] — extra field, extra indirection
private static readonly char[] s_delims = { ':', '\\', '/', '?', '#' };
int index = value.IndexOfAny(s_delims);

// GOOD: String literal → immutable, slightly faster, no array allocation
int index = value.AsSpan().IndexOfAny(@":\/?#");
```

## Regex Source Generator (.NET 7+)

Compile-time regex code generation — faster than `RegexOptions.Compiled`, AOT-compatible, and maintainable:

```csharp
using System.Text.RegularExpressions;

// Define with [GeneratedRegex] attribute on a partial method
[GeneratedRegex(@"^\d{3}-\d{3}-\d{4}$", RegexOptions.Compiled)]
private static partial Regex PhonePattern();

// Use like any Regex instance
bool isValid = PhonePattern().IsMatch(input);
int count = PhonePattern().Count(text);

// Benefits over RegexOptions.Compiled:
// 1. Code generated at compile time — no reflection emit at runtime
// 2. AOT-compatible (works with Native AOT where Compiled does nothing)
// 3. Generated C# is inspectable and debuggable
// 4. Uses latest optimizations: IndexOf-based searching, vectorized character classes
// 5. Equivalent or better throughput than RegexOptions.Compiled

// New span-based APIs — avoid string allocations:
bool match = PhonePattern().IsMatch(input.AsSpan());
foreach (ValueMatch m in PhonePattern().EnumerateMatches(input.AsSpan()))
{
    // Process m.Index and m.Length — no Match object allocation
}
```

## SearchValues\<T\> (.NET 8+)

Cached, vectorized multi-value searching — the most impactful new type for string/byte scanning in .NET 8:

```csharp
using System.Buffers;

// Create once, store in static readonly — factory analyzes data and picks optimal strategy
private static readonly SearchValues<char> s_lineEndings = SearchValues.Create("\n\r\f\u0085\u2028\u2029");
private static readonly SearchValues<char> s_hexDigits = SearchValues.Create("0123456789ABCDEFabcdef");
private static readonly SearchValues<byte> s_jsonSpecial = SearchValues.Create("\"\\/"u8);

// Use with IndexOfAny/IndexOfAnyExcept — vectorized SIMD search
int pos = text.AsSpan().IndexOfAny(s_lineEndings);
int hexPos = data.AsSpan().IndexOfAny(s_hexDigits);

// Why SearchValues is faster than repeated IndexOfAny:
// 1. Analysis done once: builds internal bitmaps/vectors at creation time
// 2. 15+ internal strategies: picks optimal per data (single-char, range, ASCII bitmap, etc.)
// 3. JIT devirtualizes when stored in static readonly — inlines the hot path
// 4. Regex source generator uses SearchValues internally for character classes

// Used extensively in System.Text.Json, Regex, XML, networking, etc.
// Analyzer CA1870 flags opportunities to switch to SearchValues
```

## SearchValues\<string\> and Multi-String Search (.NET 9+)

Vectorized multi-string search using Teddy (Intel Hyperscan-derived), Aho-Corasick, or Rabin-Karp algorithms:

```csharp
using System.Buffers;

// Create once — factory picks optimal algorithm based on inputs:
// - 0 inputs: hardcoded "not found"
// - 1 input: SingleStringSearchValuesThreeChars (frequency-based char selection)
// - Short strings, few needles: Rabin-Karp rolling hash
// - Moderate needles (≤8 per bucket): Teddy (vectorized, 16-64 chars at a time)
// - Many/long needles: Aho-Corasick (trie-based finite automaton)
private static readonly SearchValues<string> s_keywords = SearchValues.Create(
    ["async", "await", "class", "interface", "record", "struct"],
    StringComparison.Ordinal);

int idx = sourceCode.AsSpan().IndexOfAny(s_keywords);

// Regex source generator uses SearchValues<string> in .NET 9
// for TryFindNextPossibleStartingPosition — enormous speedups
[GeneratedRegex("(Monday|Tuesday|Wednesday|Thursday|Friday|Saturday|Sunday)", RegexOptions.IgnoreCase)]
private static partial Regex DaysRegex();
// Generated code uses SearchValues<string> internally

// 105x faster than naive iteration for multi-string search
private static readonly SearchValues<string> s_daysOfWeek = SearchValues.Create(
    ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"],
    StringComparison.OrdinalIgnoreCase);

int found = text.AsSpan().IndexOfAny(s_daysOfWeek);
bool contains = text.AsSpan().ContainsAny(s_daysOfWeek);

// Works for just 2 strings too — faster than two separate Contains calls
private static readonly SearchValues<string> s_warningError =
    SearchValues.Create(["warning", "error"], StringComparison.OrdinalIgnoreCase);
```

## IUtf8SpanFormattable and CompositeFormat (.NET 8+)

Format directly to UTF-8 without transcoding; pre-parse format strings for repeated use:

```csharp
// IUtf8SpanFormattable — format primitives directly to Span<byte>
// All numeric types, DateTime, Guid, etc. implement this in .NET 8
Span<byte> utf8Buffer = stackalloc byte[64];
if (dateTime.TryFormat(utf8Buffer, out int written, "O", CultureInfo.InvariantCulture))
{
    // Written directly as UTF-8 — no UTF-16 intermediate, no transcoding
}

// Utf8.TryWrite — interpolated string handler for UTF-8 output
Span<byte> buffer = stackalloc byte[256];
if (Utf8.TryWrite(buffer, $"Status: {code} at {DateTime.UtcNow:O}", out int bytesWritten))
{
    ReadOnlySpan<byte> result = buffer[..bytesWritten];
    // Zero allocation, zero transcoding — ideal for HTTP, logging, protocols
}

// CompositeFormat — pre-parse format strings for string.Format hot paths
private static readonly CompositeFormat s_logFormat =
    CompositeFormat.Parse("Request {0} completed in {1}ms with status {2}");

// ~30% faster than raw string.Format — parsing done once
string msg = string.Format(null, s_logFormat, requestId, elapsed, statusCode);
```

## Dictionary AlternateLookup (.NET 9+)

Lookup and mutate dictionaries with `ReadOnlySpan<char>` keys — no string allocation:

```csharp
// AlternateLookup<TAlternateKey> avoids allocating strings for dictionary lookups
var wordCounts = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase);
var lookup = wordCounts.GetAlternateLookup<ReadOnlySpan<char>>();

// Parse words from a span without allocating strings for lookup
foreach (Range r in input.AsSpan().Split(' '))
{
    ReadOnlySpan<char> word = input.AsSpan()[r];
    lookup[word] = lookup.TryGetValue(word, out int count) ? count + 1 : 1;
}

// Works with CollectionsMarshal.GetValueRefOrAddDefault too:
ref int val = ref CollectionsMarshal.GetValueRefOrAddDefault(
    lookup, word, out bool exists);
if (!exists) val = 0;
val++;
// Single lookup, zero string allocation

// Also available for HashSet<T>, ConcurrentDictionary, FrozenDictionary
// Requires comparer to implement IAlternateEqualityComparer<TAlternate, T>
// Built-in StringComparer.Ordinal/OrdinalIgnoreCase support ReadOnlySpan<char>
```

## Span.Split and SplitAny (.NET 9+)

Allocation-free span splitting:

```csharp
// Returns Range enumerator — no string[] allocation, no substring copies
foreach (Range r in "a,b,c,d".AsSpan().Split(','))
{
    ReadOnlySpan<char> segment = "a,b,c,d".AsSpan()[r];
    // Process each segment without any allocation
}

// SplitAny with SearchValues
private static readonly SearchValues<char> s_delims = SearchValues.Create(",; ");
foreach (Range r in input.AsSpan().SplitAny(s_delims)) { ... }
```

## See Also

- [.NET 7 patterns](./net7-patterns.md) — UTF-8 literals, Regex source gen
- [.NET 8 patterns](./net8-patterns.md) — SearchValues<T>, IUtf8SpanFormattable, CompositeFormat
- [.NET 9 patterns](./net9-patterns.md) — SearchValues<string>, AlternateLookup, Span.Split
