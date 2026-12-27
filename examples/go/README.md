# Wickra Shazam examples — Go

`match.go` sends the [Go binding](../../bindings/go) a history and a bar to look for. The
module in this repository comes without libraries; copy yours in:

```bash
cargo build -p wickra-shazam-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_shazam.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `match.go` | Answers with `ts` 3 first, the bar that closed at the same price. |
