<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Shazam — match an asset's current microstructure fingerprint against its entire history" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/ci.svg)](https://github.com/wickra-lib/wickra-shazam/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-shazam)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/license.svg)](https://github.com/wickra-lib/wickra-shazam#license)

# Wickra Shazam — R

---

**Point at live data → "that's the May-2021 crash setup". Match the current microstructure fingerprint of an asset against its entire history — for R. `install.packages("wickrashazam", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

Nearest neighbours in time: each bar of a series is a vector of indicators, prices and order
flow, and you ask which earlier bars lie closest to the last one, by angle, by distance or
with time warping.

## Install

```r
install.packages("wickrashazam", repos = "https://wickra-lib.r-universe.dev")
```

Needed are R 4.1 or later and a C compiler (Rtools on Windows). The search engine itself is
fetched while the package installs.

### Building from this repository (contributors)

```bash
cargo build -p wickra-shazam-c --release
export WKSHZM_INC="$PWD/bindings/c/include" WKSHZM_LIB="$PWD/target/release"   # instead of fetching
export LD_LIBRARY_PATH="$WKSHZM_LIB:$LD_LIBRARY_PATH"                          # PATH on Windows
R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R
```

## Quick start

```r
library(wickrashazam)

spec <- paste0(
  '{"features":[{"kind":"price","field":"close"}],',
  '"window":1,"metric":"euclid"}'
)

shazam <- wkshzm_new(spec)

candle <- function(time, close) {
  paste0(
    '{"time":', time, ',"open":', close, ',"high":', close,
    ',"low":', close, ',"close":', close, ',"volume":1}'
  )
}

# Index the asset's history.
history <- paste0("[", paste(
  vapply(1:10, function(i) candle(i, 100 + i), character(1)), collapse = ","
), "]")
wkshzm_command(shazam, paste0('{"cmd":"index","history":', history, '}'))

# Match the current state against the history.
raw <- wkshzm_command(
  shazam, paste0('{"cmd":"match","current":[', candle(11, 110), '],"k":3}')
)
cat(raw, "\n")
cat(wkshzm_version(), "\n")
```

### API

With Unix times build the candle with `format(time, scientific = FALSE)`. The report as a
data frame is `jsonlite::fromJSON(raw)$matches`. A spec it cannot read stops `wkshzm_new`;
a refused command returns `{"ok":false,"error":...}`. For the commands besides `index` and
`match` see the [front page](https://github.com/wickra-lib/wickra-shazam#use-in-any-language).

## Benchmark

100 000 fingerprints, compared by cosine: about 6.5 ms in the core; by time warping: 44
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-shazam/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://shazam.wickra.org/api/r>
- **Example:** [`examples/r/match.R`](https://github.com/wickra-lib/wickra-shazam/blob/main/examples/r/match.R)
- **How the axes are scaled:** [SIMILARITY.md](https://github.com/wickra-lib/wickra-shazam/blob/main/docs/SIMILARITY.md#normalization)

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
