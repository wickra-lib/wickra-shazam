<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Shazam — match an asset's current microstructure fingerprint against its entire history" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/ci.svg)](https://github.com/wickra-lib/wickra-shazam/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-shazam)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/npm.svg)](https://www.npmjs.com/package/wickra-shazam)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/license.svg)](https://github.com/wickra-lib/wickra-shazam#license)

# Wickra Shazam — Node.js

---

**Point at live data → "that's the May-2021 crash setup". Match the current microstructure fingerprint of an asset against its entire history — for Node.js. `npm install wickra-shazam` — prebuilt native binary, no system dependencies.**

*This looks like May 2021.* A Discord or Telegram bot can say that and mean it, with the
date, the similarity and the label you gave that week.

## Install

```bash
npm install wickra-shazam     # Node.js 22 or newer; x64 and arm64 on Linux, macOS and Windows
```

### Building from this repository (contributors)

```sh
npm install
npm run build   # napi build --platform --release
npm test        # node --test
```

## Quick start

```js
const { Shazam, version } = require("wickra-shazam");

const spec = JSON.stringify({
  features: [{ kind: "price", field: "close" }],
  window: 1,
  metric: "euclid",
});

const shazam = new Shazam(spec);

const candle = (time, close) => ({
  time, open: close, high: close, low: close, close, volume: 1.0,
});

// Index the asset's history.
const history = Array.from({ length: 10 }, (_, i) => candle(i + 1, 100 + i + 1));
shazam.command(JSON.stringify({ cmd: "index", history }));

// Match the current state against the history.
const response = shazam.command(JSON.stringify({
  cmd: "match",
  current: [candle(11, 110.0)],
  k: 3,
}));

const report = JSON.parse(response);
console.log(report.matches.map((m) => m.ts));
```

### API

```js
// Give a bar a name; every later match on it carries the name along
shazam.command(JSON.stringify({ cmd: "label", ts: 10, label: "the_top" }));
```

`set_spec`, `reset` and `version` are the other
[commands](https://github.com/wickra-lib/wickra-shazam#use-in-any-language). A bad spec
throws in the constructor; a command never throws for its content, look for `ok: false`.

## Benchmark

`index` is the call that blocks: about 9.4 ms for 10 000 bars, 158 for 100 000. Do it before
the server starts to listen. A `match` with cosine distance is under 7 ms in either case
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-shazam/blob/main/BENCHMARKS.md)).

## Documentation

- **Node.js API page:** <https://shazam.wickra.org/api/node>
- **Example:** [`examples/node/match.js`](https://github.com/wickra-lib/wickra-shazam/blob/main/examples/node/match.js)
- **Specs to copy:** [Cookbook.md](https://github.com/wickra-lib/wickra-shazam/blob/main/docs/Cookbook.md)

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
