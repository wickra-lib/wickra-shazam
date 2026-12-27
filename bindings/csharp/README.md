<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Shazam — match an asset's current microstructure fingerprint against its entire history" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/ci.svg)](https://github.com/wickra-lib/wickra-shazam/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-shazam)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/nuget.svg)](https://www.nuget.org/packages/Wickra.Shazam)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/license.svg)](https://github.com/wickra-lib/wickra-shazam#license)

# Wickra Shazam — C#

---

**Point at live data → "that's the May-2021 crash setup". Match the current microstructure fingerprint of an asset against its entire history — for C#. `dotnet add package Wickra.Shazam` — prebuilt native library, no system dependencies.**

Name the moments you remember, a crash, a squeeze, a quiet summer, and let your .NET
application say when the market looks like one of them again.

## Install

```bash
dotnet add package Wickra.Shazam     # .NET 8 or later
```

The indexing itself is native code, which the package carries for each platform.

## Quick start

```csharp
using Wickra.Shazam;

const string spec = """{"features":[{"kind":"price","field":"close"}],"window":1,"metric":"euclid"}""";
static string Candle(long time, int close) =>
    $$"""{"time":{{time}},"open":{{close}},"high":{{close}},"low":{{close}},"close":{{close}},"volume":1}""";

using var shazam = new Shazam(spec);
shazam.Command($$"""{"cmd":"index","history":[{{Candle(1, 100)}},{{Candle(2, 70)}},{{Candle(3, 90)}}]}""");
shazam.Command("""{"cmd":"label","ts":2,"label":"the_crash"}""");

Console.WriteLine(shazam.Command($$"""{"cmd":"match","current":[{{Candle(4, 71)}}],"k":1}"""));
// ts 2, similarity 0.5, label the_crash
```

For real data take a few indicators, a `window` of several bars and `"normalize":"z_score"`;
the [cookbook](https://github.com/wickra-lib/wickra-shazam/blob/main/docs/Cookbook.md) has
specs that work.

A `label` sent before `index` is kept on the handle and applied when the index
is built; sent after `index` it goes onto the live index. Both yield the same
`match` report, and re-indexing the same history keeps it. A spec that cannot be read
throws `ArgumentException`; a command that cannot be done returns `"ok":false`.

## Benchmark

10 000 bars with five features are indexed in about 9.4 ms, then matched in about 0.56, so
the index can be built while the window opens
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-shazam/blob/main/BENCHMARKS.md)).

## Documentation

- **C# API page:** <https://shazam.wickra.org/api/csharp>
- **History and current bar as objects:** [`Program.cs`](https://github.com/wickra-lib/wickra-shazam/blob/main/examples/csharp/Match/Program.cs)
- **Naming moments:** [LABELS.md](https://github.com/wickra-lib/wickra-shazam/blob/main/docs/LABELS.md)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-shazam/blob/main/SECURITY.md>.

## Disclaimer

Wickra Shazam is analysis software: it computes similarity between market states.
A historical match is a statistical resemblance, **not a prediction** and **not
financial advice** — the past setup did not have to repeat, and neither does this
one. It places no orders. Trading carries risk of loss; review the code and use
at your own discretion.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-shazam/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-shazam/blob/main/LICENSE-MIT) at your option.
