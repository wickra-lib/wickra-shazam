<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Shazam — match an asset's current microstructure fingerprint against its entire history" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/ci.svg)](https://github.com/wickra-lib/wickra-shazam/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-shazam)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-shazam-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/license.svg)](https://github.com/wickra-lib/wickra-shazam#license)

# Wickra Shazam — Go

---

**Point at live data → "that's the May-2021 crash setup". Match the current microstructure fingerprint of an asset against its entire history — for Go. `go get github.com/wickra-lib/wickra-shazam-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

A watcher per market: one index in memory for each, one `match` for every candle that
closes, and a message when the similarity to a day you marked passes your threshold.

## Install

```bash
go get github.com/wickra-lib/wickra-shazam-go     # through cgo; have a C compiler
```

Linux and macOS find the engine inside the module. Windows looks beside the program, so put
`wickra_shazam.dll` there; it is in the module's `lib/windows_amd64`.

### Building from this repository (contributors)

```bash
cargo build -p wickra-shazam-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_shazam.so bindings/go/lib/linux_amd64/
cd bindings/go && go test ./...           # with the library on the loader path
```

## Quick start

```go
package main

import (
	"fmt"

	wickra "github.com/wickra-lib/wickra-shazam-go"
)

func main() {
	spec := `{"features":[{"kind":"price","field":"close"}],"window":1,"metric":"euclid"}`

	s, err := wickra.New(spec)
	if err != nil {
		panic(err)
	}
	defer s.Close()

	// Index the asset's history.
	s.Command(`{"cmd":"index","history":[` +
		`{"time":1,"open":101,"high":101,"low":101,"close":101,"volume":1},` +
		`{"time":2,"open":102,"high":102,"low":102,"close":102,"volume":1}]}`)

	// Match the current state against the history.
	report, err := s.Command(`{"cmd":"match","current":[` +
		`{"time":3,"open":102,"high":102,"low":102,"close":102,"volume":1}],"k":2}`)
	if err != nil {
		panic(err)
	}
	fmt.Println(report) // {"indexed":2,"matches":[{"similarity":...,"ts":2},...]}
	fmt.Println(wickra.Version())
}
```

A match before anything was indexed is no Go error; the string says
`{"ok":false,"error":...}`. `err` is kept for a spec `New` cannot read and for a call that
broke. The commands are listed on the
[front page](https://github.com/wickra-lib/wickra-shazam#use-in-any-language).

## Benchmark

With an index of 100 000 fingerprints a match takes about 6.5 ms, ten times as long as with
10 000: every fingerprint is looked at
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-shazam/blob/main/BENCHMARKS.md)).

## Documentation

- **Go API page:** <https://shazam.wickra.org/api/go>
- **Example:** [`examples/go/match.go`](https://github.com/wickra-lib/wickra-shazam/blob/main/examples/go/match.go)
- **What a similarity of 0.98 means:** [SIMILARITY.md](https://github.com/wickra-lib/wickra-shazam/blob/main/docs/SIMILARITY.md)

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
