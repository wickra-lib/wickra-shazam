# Wickra Shazam WASM examples

`match.html` indexes a history and searches it, both in the page. Three bars are enough to
see how a report is read; the code for three thousand is the same.

## Build

```bash
wasm-pack build bindings/wasm --target web     # writes the pkg/ that match.html imports
```

## Serve

```bash
python -m http.server 8000     # in the repository root
```

Then open <http://localhost:8000/examples/wasm/match.html>. A local file cannot import a
module, so a server is needed even on your own machine.

## Demos

| Demo | What it shows |
|------|---------------|
| `match.html` | The matches as rows, and the report below them. |

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — installing it from npm for a
  bundler, which spares you `init()`.
- [`docs/SIMILARITY.md`](../../docs/SIMILARITY.md) — how the second column is computed.
