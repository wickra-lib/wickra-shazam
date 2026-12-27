# Documentation

A package for your language, and a first match with it, are explained at
**[shazam.wickra.org](https://shazam.wickra.org)**. Once you write specs of your own, read
here:

- [`FINGERPRINTS.md`](FINGERPRINTS.md) — the spec, its `window`, and why the dimension of a
  fingerprint is fixed
- [`FEATURES.md`](FEATURES.md) — the three kinds of axis, and how to choose them
- [`SIMILARITY.md`](SIMILARITY.md) — normalization, three metrics, and the order of ties
- [`LABELS.md`](LABELS.md) — giving a day a name
- [`Cookbook.md`](Cookbook.md) — specs for a price shape, a regime, a crash
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — how the index is built and searched

## Editing the docs

`SIMILARITY.md` gives the formulas by which every report is ranked. If one of them
changes, the reports in [`golden/`](../golden) change too; both belong into the pull
request that touches the code. The website is kept in
[wickra-shazam-site](https://github.com/wickra-lib/wickra-shazam-site).
