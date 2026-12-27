# Wickra Shazam examples — R

`match.R` looks for one bar among three with the [R package](../../bindings/r). For the
engine you build yourself:

```bash
cargo build -p wickra-shazam-c --release
export WKSHZM_INC="$PWD/bindings/c/include" WKSHZM_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKSHZM_LIB:$LD_LIBRARY_PATH"     # on Windows: PATH
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/match.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `match.R` | Ends with the report as JSON, the closest bar first. |
