<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Shazam — match an asset's current microstructure fingerprint against its entire history" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/ci.svg)](https://github.com/wickra-lib/wickra-shazam/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-shazam)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/npm.svg)](https://www.npmjs.com/package/wickra-shazam-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/license.svg)](https://github.com/wickra-lib/wickra-shazam#license)

# Wickra Shazam — WASM

---

**Point at live data → "that's the May-2021 crash setup". Match the current microstructure fingerprint of an asset against its entire history — for WASM. `npm install wickra-shazam-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

Mark a stretch of the chart, and the page jumps to the places that look like it. The history
is indexed in the tab, so a visitor can search their own data without uploading it. One
thread does the work here; which dates it finds does not depend on that.

## Install

```bash
npm install wickra-shazam-wasm     # wasm-pack's bundler build, for Vite or webpack
```

### Building from this repository (contributors)

```bash
wasm-pack build --target web      # into pkg/; there init() has to be awaited once
```

## Quick start

```js
import { Shazam, version } from "wickra-shazam-wasm";

const spec = JSON.stringify({
  features: [{ kind: "price", field: "close" }],
  window: 1,
  metric: "euclid",
});

const shazam = new Shazam(spec);

const candle = (time, close) => ({
  time, open: close, high: close, low: close, close, volume: 1.0,
});

const history = Array.from({ length: 10 }, (_, i) => candle(i + 1, 100 + i + 1));
shazam.command(JSON.stringify({ cmd: "index", history }));

const report = JSON.parse(shazam.command(JSON.stringify({
  cmd: "match",
  current: [candle(11, 110.0)],
  k: 3,
})));

console.log(report.matches.map((m) => m.ts));
console.log(version());
```

### API

To search for a marked stretch set `window` to its number of bars and send those bars as
`current`. The index stays in the module until `shazam.free()` or a `reset`. The
constructor throws, `command` answers `{ ok: false, error }`; the six of them are on the
[front page](https://github.com/wickra-lib/wickra-shazam#use-in-any-language).

## Benchmark

For the browser there is no measurement. The parallel, native build indexes 10 000 bars with
five features in about 9.4 ms; a longer history is better indexed in a Web Worker
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-shazam/blob/main/BENCHMARKS.md)).

## Documentation

- **WebAssembly API page:** <https://shazam.wickra.org/api/wasm>
- **Matches in a table:** [`examples/wasm/match.html`](https://github.com/wickra-lib/wickra-shazam/blob/main/examples/wasm/match.html)
- **Stacking bars to a shape:** [FINGERPRINTS.md](https://github.com/wickra-lib/wickra-shazam/blob/main/docs/FINGERPRINTS.md#window-and-warmup)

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
