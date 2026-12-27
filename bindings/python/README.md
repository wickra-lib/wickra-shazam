<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Shazam — match an asset's current microstructure fingerprint against its entire history" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/ci.svg)](https://github.com/wickra-lib/wickra-shazam/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-shazam)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/pypi.svg)](https://pypi.org/project/wickra-shazam/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/license.svg)](https://github.com/wickra-lib/wickra-shazam#license)

# Wickra Shazam — Python

---

**Point at live data → "that's the May-2021 crash setup". Match the current microstructure fingerprint of an asset against its entire history — for Python. `pip install wickra-shazam` — prebuilt wheels for Linux, macOS and Windows, nothing to compile.**

Collect the days most like today and look at what came after them. It is the start of many
an event study, and here it is two calls: `index` for the past, `match` for now.

## Install

```bash
pip install wickra-shazam     # CPython 3.9 or newer, no dependencies
```

### Building from this repository (contributors)

```sh
maturin develop --release
pytest -q
```

## Quick start

```python
import json
from wickra_shazam import Shazam

spec = json.dumps({
    "features": [{"kind": "price", "field": "close"}],
    "window": 1,
    "metric": "euclid",
})

shazam = Shazam(spec)

def candle(time, close):
    return {"time": time, "open": close, "high": close,
            "low": close, "close": close, "volume": 1.0}

# Index the asset's history.
history = [candle(t, 100.0 + t) for t in range(1, 11)]
shazam.command(json.dumps({"cmd": "index", "history": history}))

# Match the current state against the history.
response = shazam.command(json.dumps({
    "cmd": "match",
    "current": [candle(11, 105.0)],
    "k": 3,
}))

report = json.loads(response)
print([m["ts"] for m in report["matches"]])
```

### API

Neighbouring bars look alike, so expect clusters of dates among the best matches and ask for
a larger `k` than you need. `Shazam(...)` raises `ValueError` for a spec it cannot read; a
command reports trouble in its dict, `"ok": False`. Labels, a new spec and the rest:
[commands](https://github.com/wickra-lib/wickra-shazam#use-in-any-language).

## Benchmark

1 000 bars with twenty features are indexed in about 4.4 ms, 100 000 in 723. Dynamic time
warping makes a match about six times as expensive as the other two metrics
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-shazam/blob/main/BENCHMARKS.md)).

## Documentation

- **Python API page:** <https://shazam.wickra.org/api/python>
- **Example:** [`examples/python/match.py`](https://github.com/wickra-lib/wickra-shazam/blob/main/examples/python/match.py)
- **Cosine, Euclid or time warping:** [SIMILARITY.md](https://github.com/wickra-lib/wickra-shazam/blob/main/docs/SIMILARITY.md#metrics)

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
