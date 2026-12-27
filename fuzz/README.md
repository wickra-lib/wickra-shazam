# Fuzzing Wickra Shazam

A price that never moves has no variance, a zero vector has no angle, and a spec can ask for
more dimensions than there is memory. For each of these the core has an answer, and these
[cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) targets keep asking.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01     # what the fuzz job of ci.yml uses
```

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_parse` | Arbitrary bytes as a `FingerprintSpec`; no features or too many dimensions is an `Err`. |
| `build_index` | A made-up spec over a made-up history. |
| `match_index` | The same with a current window and a `k`, empty, too short or zero. |
| `normalize_metric` | Every pairing of normalization and metric over a fixed history; no `NaN` may come out. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu build_index
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu match_index
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu normalize_metric
```

Each is an endless search. For one with an end, the way CI does it:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse -- -max_total_time=30
```
