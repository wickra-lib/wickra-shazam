# Wickra Shazam examples

A runnable "index a history and match the current state" example in every
language. Each one builds a shazam from the same price spec, indexes a short
inline history (close 100, 101, 102) and matches a current bar (close 102) — so
the most recent bar (`ts 3`) is a perfect self-match.

The programs are started from the repository root.

## Rust — `examples/rust/`

```bash
cargo run -q --manifest-path examples/rust/Cargo.toml
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | Holds the index in a variable of its own: `build_index`, then a match against it. |

## C / C++ — `examples/c/`

```bash
cargo build -p wickra-shazam-c --release
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `match.c` | Index and match, one buffer each. |
| `match.cpp` | Adds a label, once before and once after the index, and expects the same report. |

## C# — `examples/csharp/`

```bash
cargo build -p wickra-shazam-c --release
dotnet run --project examples/csharp/Match
```

| Example | What it does |
| --- | --- |
| `Match/Program.cs` | Walks through the matches with `EnumerateArray`. |

## Go — `examples/go/`

```bash
cargo build -p wickra-shazam-c --release      # then stage it, see examples/go/README.md
cd examples/go && go run .
```

| Example | What it does |
| --- | --- |
| `match.go` | Prints the report as received. |

## R — `examples/r/`

```bash
R CMD INSTALL bindings/r
Rscript examples/r/match.R
```

| Example | What it does |
| --- | --- |
| `match.R` | Pastes four candles into two commands. |

## Java — `examples/java/`

```bash
cargo build -p wickra-shazam-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
javac -cp bindings/java/target/classes examples/java/Match.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Match
```

| Example | What it does |
| --- | --- |
| `Match.java` | Both commands inside one `try` that frees the index. |

## Python — `examples/python/`

```bash
pip install wickra-shazam
python examples/python/match.py
```

| Example | What it does |
| --- | --- |
| `match.py` | Prints timestamp and similarity of each match. |

## Node.js — `examples/node/`

`package.json` there uses the addon in `../../bindings/node`, which these lines build:

```bash
( cd bindings/node && npm install --no-audit --no-fund && npx napi build --platform --release )
( cd examples/node && npm install --no-audit --no-fund )
node examples/node/match.js
```

| Example | What it does |
| --- | --- |
| `match.js` | Loops over `report.matches`. |

## WASM — `examples/wasm/`

```bash
wasm-pack build bindings/wasm --target web
python -m http.server 8000     # then open http://localhost:8000/examples/wasm/match.html
```

| Example | What it does |
| --- | --- |
| `match.html` | A table with timestamp, similarity and label. |

## Example datasets

[`data/`](data/) is for the command line tool: a history (`BTCUSDT.csv`), the bars to look
for, and two specs.

```bash
cargo run -p wickra-shazam -- \
  --spec examples/data/specs/crash_setup.json \
  --history examples/data/history/BTCUSDT.csv \
  --current examples/data/current/BTCUSDT.csv \
  --k 5
```

Swap in `examples/data/specs/price_euclid.json` for a plain close-price match, or add
`--format json` for the report the bindings return.
