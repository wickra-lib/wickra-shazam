<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Shazam — match an asset's current microstructure fingerprint against its entire history" width="100%"></a>
</p>

[![Built on Wickra](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/built-on.svg)](https://github.com/wickra-lib/wickra)
[![Status](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/status.svg)](https://github.com/wickra-lib/wickra-shazam)
[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/ci.svg)](https://github.com/wickra-lib/wickra-shazam/actions/workflows/ci.yml)
[![CodeQL](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/codeql.svg)](https://github.com/wickra-lib/wickra-shazam/actions/workflows/codeql.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-shazam)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/release.svg)](https://github.com/wickra-lib/wickra-shazam/releases/latest)
[![crates.io](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/crates.svg)](https://crates.io/crates/wickra-shazam)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/pypi.svg)](https://pypi.org/project/wickra-shazam/)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/npm.svg)](https://www.npmjs.com/package/wickra-shazam)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/nuget.svg)](https://www.nuget.org/packages/Wickra.Shazam)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-shazam)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-shazam-go)
[![R-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/license.svg)](#license)
[![OpenSSF Scorecard](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/scorecard.svg)](https://scorecard.dev/viewer/?uri=github.com/wickra-lib/wickra-shazam)
[![OpenSSF Best Practices](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/best-practices.svg)](https://www.bestpractices.dev/projects/18851)
[![Build provenance](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/provenance.svg)](https://github.com/wickra-lib/wickra-shazam/attestations)
[![Docs](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/docs.svg)](https://shazam.wickra.org)
[![Verified across 10 languages](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/verified.svg)](golden/)
[![Live demo](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/live-demo.svg)](https://live.wickra.org)

---

**Point at live data → "that's the May-2021 crash setup". Match the current microstructure fingerprint of an asset against its entire history.**

Your language and its first match: **[shazam.wickra.org](https://shazam.wickra.org)**. An
axis of a fingerprint can be any indicator with a page in the
[catalogue](https://docs.wickra.org/Indicators-Overview).

Wickra Shazam turns an asset's **whole history** into a rolling index of
fixed-dimension **microstructure fingerprints** — a vector built from the full
[Wickra](https://github.com/wickra-lib/wickra) feature space (indicators, price,
and microstructure: order-book imbalance, funding, open interest, liquidations,
footprint) — and matches the **current** fingerprint against that entire index to
name the regime. It is pattern/regime recognition over the **full feature space,
not price alone**.

- **The fingerprint is data** — a serde `FingerprintSpec` (an ordered feature
  list + `window` + `normalize` + `metric`), not Rust closures, so it crosses the
  C ABI and WASM unchanged. A fixed dimension `N` is what makes it deterministic.
- **Deterministic core** — indexing and matching are byte-identical across all
  ten languages and between the parallel (rayon) and sequential (WASM) builds.
- **Three operations, one core** — `index(history, spec)` builds the rolling
  index, `match_current(index, current, k)` finds the `k` most similar historical
  fingerprints, and a label attaches a human name (`"may_2021_crash"`) to a match.

The core is one library ([`wickra-shazam-core`](crates/shazam-core)), usable from
**Rust, Python, Node.js, WASM, C, C++, C#, Go, Java and R** over a
JSON-over-C-ABI boundary, plus a reference CLI. An answer looks like this, the best match
first:

```text
rank  ts          similarity  label
1     1700226800  0.99881269  -
2     1700223200  0.99150639  -
3     1700126000  0.98052139  -
4     1700122400  0.97761568  -
5     1700129600  0.97605208  -

5 match(es), 41 indexed
```

## Status

**0.2.3 — the current release.** Three metrics, labels and all three kinds of feature work;
the command line tool installs with `cargo install wickra-shazam`. What comes next is in
[ROADMAP.md](ROADMAP.md).

## Documentation

- [Architecture](ARCHITECTURE.md) — from candles to an index, from an index to a match.
- Guides under [`docs/`](docs): [Fingerprints & FingerprintSpec](docs/FINGERPRINTS.md) · [Features](docs/FEATURES.md) · [Similarity & metrics](docs/SIMILARITY.md) · [Labels](docs/LABELS.md) · [Cookbook](docs/Cookbook.md) · [Internals](docs/ARCHITECTURE.md).

## Quickstart

```bash
# Index a history and match the current state, human-readable table:
cargo run -p wickra-shazam -- --spec golden/specs/crash_setup.json \
  --history golden/data/history/sym-01.csv --current golden/data/current/sym-01.csv

# Raw MatchReport JSON (the same bytes every binding returns), top 5 matches:
cargo run -p wickra-shazam -- --spec golden/specs/price_euclid.json \
  --history golden/data/history/sym-01.csv --k 5 --format json
```

`--current` defaults to the last `window` bars of `--history`. Attach a label to
a historical bar with `--label <ts>=<name>` (repeatable) and it comes back on any
match at that timestamp.

## FingerprintSpec / features

A spec is a JSON (or TOML) document: an ordered `features` list, a `window`, a
`normalize` mode and a `metric`. The feature order **is** the vector's axis order
and never changes within an index, so the dimension `N = features.len() * window`
is fixed and the fingerprint is fully deterministic.

```json
{
  "features": [
    { "kind": "indicator", "name": "Rsi", "params": [14] },
    { "kind": "indicator", "name": "Sma", "params": [20] },
    { "kind": "indicator", "name": "Atr", "params": [14] },
    { "kind": "price", "field": "close" },
    { "kind": "price", "field": "volume" }
  ],
  "window": 1,
  "normalize": "z_score",
  "metric": "cosine"
}
```

- **`indicator`** — any PascalCase Wickra indicator resolved from the registry by
  `name` + `params` (`Rsi`, `Sma`, `Atr`, `Macd`, …), with an optional `field` to
  pick a sub-output of a multi-output indicator.
- **`price`** — a raw OHLCV field (`open`/`high`/`low`/`close`/`volume`).
- **`microstructure`** — an order-book / flow feature (imbalance, funding, open
  interest, liquidations, footprint), resolved from the same registry.
- **`window`** — how many consecutive bars are stacked into one fingerprint
  (`1` = the current bar only; `> 1` = a short shape).

## Similarity & metrics

The `metric` decides how two fingerprints are compared. Similarity is always
mapped to `[0, 1]` (1 = identical) and rounded deterministically:

- **`cosine`** — cosine of the angle between the flat vectors, mapped from
  `[-1, 1]` to `[0, 1]` via `(cos + 1) / 2`. Scale-insensitive; good with
  `z_score` normalization.
- **`euclid`** — `1 / (1 + d)` where `d` is the L2 distance. Scale-sensitive;
  pair with `min_max` or `z_score` to weight features evenly.
- **`dtw`** — dynamic time warping over the per-bar feature vectors of a
  `window > 1` spec, tolerant of small time shifts between two shapes. With
  `window == 1` it is identical to `euclid`.

`normalize` (`none` · `z_score` · `min_max`) is fitted once over the whole index
and reused for the current fingerprint, so history and query live on the same
axes.

## Labels

A label attaches a human-readable name to a historical timestamp; when a match
lands on that bar the name rides along in the report:

```jsonc
{ "cmd": "label", "ts": 1700216000, "label": "may_2021_crash" }
// → a later match at ts 1700216000 comes back as
//   { "ts": 1700216000, "similarity": 0.98, "label": "may_2021_crash" }
```

## Use in any language

Index a history once, then match as often as a new bar arrives. The commands are
`set_spec`, `index`, `match`, `label`, `reset` and `version`; `index` returns
`{"indexed":N}` and `match` returns a `MatchReport` that is byte-identical to the CLI's
`--format json`.

```python
from wickra_shazam import Shazam
s = Shazam('{"features":[{"kind":"price","field":"close"}],'
           '"window":1,"metric":"euclid"}')
s.command('{"cmd":"index","history":[...]}')            # candles, oldest first
report = s.command('{"cmd":"match","current":[...],"k":5}')  # JSON MatchReport
```

The pages of the packages start with a small history you can run as it is:
[Python](bindings/python/README.md), [R](bindings/r/README.md),
[Node.js](bindings/node/README.md), [WebAssembly](bindings/wasm/README.md),
[Go](bindings/go/README.md), [Java](bindings/java/README.md),
[C#](bindings/csharp/README.md), [C and C++](bindings/c/README.md). For Rust it is
`cargo add wickra-shazam-core`.

## Project layout

```
crates/shazam-core     the deterministic core (FingerprintSpec, index, match_current, labels)
crates/shazam-cli      the CLI (bin: wickra-shazam)
crates/shazam-bench    criterion benchmarks
bindings/{python,node,wasm,c,go,csharp,java,r}   the ten-language surface
golden/                CSV histories, current windows, specs, and byte-exact expected reports
fuzz/                  cargo-fuzz targets (spec_parse, build_index, match_index, normalize_metric)
examples/              one runnable "index a history and match the current state" example per language
```

## Building everything from source

```bash
cargo build --workspace
cargo test  --workspace --all-features
cargo test  --workspace --no-default-features   # sequential (WASM) index/match path
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo run -p wickra-shazam -- --spec golden/specs/crash_setup.json \
  --history golden/data/history/sym-01.csv
```

`cargo build -p wickra-shazam-c --release` makes the library that C, C++, C#, Go, Java and
R are linked with. The commands for each are at the top of its README.

## Testing

Run the suites with the commands in
[Building everything from source](#building-everything-from-source).

- **`wickra-shazam-core`** — unit tests per feature axis, normalisation and
  metric, the index and search path, the parallel-versus-sequential parity,
  property tests over histories and the command envelope, and the
  operating-mode check (a label sent before `index` and one sent after yield
  the same `match` report; re-indexing keeps it). The golden fixtures in
  `golden/` are the anchor: the same `(spec, history, current)` triple must
  match to the same report bytes here as in every binding.
- **Every binding** reproduces the match reports of [`golden/`](golden) to the byte, and
  the same report whether a label came before or after the index: Python with
  pytest (and a plain runner on 3.9), Node with `node --test`, WASM through
  the nodejs build, C and C++ through `ctest`, C# with `dotnet test`, Go with
  `go test`, Java with JUnit, and R with the shipped `tests/smoke.R` plus the
  repository's `run_tests.R`.
- **Examples** — CI starts each program and expects its version and its matches; of the
  web page it only parses the script.
- **Fuzz** — `fuzz/` holds libFuzzer targets over spec parsing, metric
  normalisation, the index build and the match; CI runs each for a short
  smoke.

## Requirements

| To | you need |
| --- | --- |
| use a package | Python 3.9, Node.js 22, Go 1.23, Java 22, R 4.1 or .NET 8, or later |
| compile the C and C++ examples | a C11 / C++17 compiler and CMake 3.15 |
| build the workspace | Rust 1.87, with the Node.js binding 1.88 |

## Benchmarks

Indexing 100 000 bars with five features takes about 158 ms, once. A match against that
index then takes about 6.5 ms with cosine or Euclidean distance and 44 ms with time
warping. The table for other sizes: [BENCHMARKS.md](BENCHMARKS.md).

## Ecosystem

A match is a date, and the obvious next questions are what happened after it and whether
other assets look the same:

- [**wickra-backtest**](https://github.com/wickra-lib/wickra-backtest) — trade a strategy
  from that date on. Its indicator registry is the one the features here are named after.
- [**wickra-timemachine**](https://github.com/wickra-lib/wickra-timemachine) — go back to
  the moment and look at the market as it stood.
- [**wickra-genome**](https://github.com/wickra-lib/wickra-genome) — the same kind of
  vector, compared across assets instead of across time.

See [github.com/wickra-lib](https://github.com/wickra-lib) for the others.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
Commits are signed and in English; open a PR against `main`.

## Security

See [SECURITY.md](SECURITY.md) and [THREAT_MODEL.md](THREAT_MODEL.md). Report
vulnerabilities privately — never in a public issue.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option. Use it, fork it, modify it, redistribute it — commercially or
not — file issues, send pull requests; all welcome.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

## Disclaimer

Wickra Shazam is analysis software: it computes similarity between market states.
A historical match is a statistical resemblance, **not a prediction** and **not
financial advice** — the past setup did not have to repeat, and neither does this
one. It places no orders. Trading carries risk of loss; review the code and use
at your own discretion.

---

<p align="center">
  <a href="https://github.com/wickra-lib/wickra-shazam">
    <img alt="GitHub stars" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/stars.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-shazam/network/members">
    <img alt="GitHub forks" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/forks.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-shazam/issues">
    <img alt="GitHub issues" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/issues.svg">
  </a>
</p>

<p align="center">
  Built on <a href="https://github.com/wickra-lib/wickra">Wickra</a>. If it saved you time, the cheapest way to say thanks is to ⭐ the repo.
</p>

<p align="center">
  <img alt="wickra-shazam star history" width="640"
       src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/star-history.svg">
</p>
