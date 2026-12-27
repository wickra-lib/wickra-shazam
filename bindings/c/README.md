<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Shazam — match an asset's current microstructure fingerprint against its entire history" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/ci.svg)](https://github.com/wickra-lib/wickra-shazam/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-shazam)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/release.svg)](https://github.com/wickra-lib/wickra-shazam/releases/latest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/license.svg)](https://github.com/wickra-lib/wickra-shazam#license)

# Wickra Shazam — C / C++

---

**Point at live data → "that's the May-2021 crash setup". Match the current microstructure fingerprint of an asset against its entire history — for C / C++. `cargo build -p wickra-shazam-c --release` — a prebuilt shared/static library plus a generated `wickra_shazam.h`, no system dependencies.**

Give a trading engine a memory: at start it indexes the history of its market, and at every
bar it can ask when things last looked like this.

## Install

```bash
# wickra-shazam-c-<target>.tar.gz with the C and the C++ header, shared and static library:
#   https://github.com/wickra-lib/wickra-shazam/releases
# or from a checkout, into target/release/:
cargo build -p wickra-shazam-c --release
```

## Quick start

[`examples/c/match.c`](https://github.com/wickra-lib/wickra-shazam/blob/main/examples/c/match.c) finds a close of 102 again in a history of three bars:

```c
/* A minimal C example: index a history and match the current state through the
   wickra-shazam C ABI. */
#include <stdio.h>
#include <stdlib.h>

#include "wickra_shazam.h"

static const char *SPEC =
    "{\"features\":[{\"kind\":\"price\",\"field\":\"close\"}],"
    "\"window\":1,\"metric\":\"euclid\"}";

static const char *INDEX =
    "{\"cmd\":\"index\",\"history\":["
    "{\"time\":1,\"open\":100,\"high\":100,\"low\":100,\"close\":100,\"volume\":1},"
    "{\"time\":2,\"open\":101,\"high\":101,\"low\":101,\"close\":101,\"volume\":1},"
    "{\"time\":3,\"open\":102,\"high\":102,\"low\":102,\"close\":102,\"volume\":1}]}";

static const char *MATCH =
    "{\"cmd\":\"match\",\"current\":["
    "{\"time\":4,\"open\":102,\"high\":102,\"low\":102,\"close\":102,\"volume\":1}],"
    "\"k\":2}";

/* Run a command with the length-out protocol; returns a malloc'd response the
   caller must free, or NULL on error. */
static char *run(WickraShazam *shazam, const char *cmd) {
    int len = wickra_shazam_command(shazam, cmd, NULL, 0);
    if (len < 0) {
        return NULL;
    }
    char *buf = (char *)malloc((size_t)len + 1);
    if (!buf) {
        return NULL;
    }
    wickra_shazam_command(shazam, cmd, buf, (size_t)len + 1);
    return buf;
}

int main(void) {
    WickraShazam *shazam = wickra_shazam_new(SPEC);
    if (!shazam) {
        fprintf(stderr, "failed to build shazam\n");
        return 1;
    }

    char *indexed = run(shazam, INDEX);
    char *report = indexed ? run(shazam, MATCH) : NULL;
    if (!indexed || !report) {
        fprintf(stderr, "command failed\n");
        free(indexed);
        free(report);
        wickra_shazam_free(shazam);
        return 1;
    }

    printf("wickra-shazam %s\n", wickra_shazam_version());
    printf("indexed: %s\n", indexed);
    printf("match: %s\n", report);

    free(indexed);
    free(report);
    wickra_shazam_free(shazam);
    return 0;
}
```

### Surface

```c
#include "wickra_shazam.h"

WickraShazam *wickra_shazam_new(const char *spec_json);
void          wickra_shazam_free(WickraShazam *handle);
int32_t       wickra_shazam_command(WickraShazam *handle,
                                    const char *cmd_json,
                                    char *out, size_t cap);
const char   *wickra_shazam_version(void);
```

A report on `k` matches is short, so a buffer on the stack usually does; the return value
tells you when it did not:

```c
char report[4096];
int32_t len = wickra_shazam_command(s, cmd, report, sizeof report);
if (len >= (int32_t)sizeof report) {
    /* nothing was written: call again, same command, with len + 1 bytes */
}
/* len < 0: -1 a null pointer, -2 cmd is not UTF-8, -3 a panic was caught */
```

The second call is cheap even after an `index` over a long history: the handle keeps an
answer it could not deliver and does not index again. `NULL` from `wickra_shazam_new` is a
spec it could not read; a command that fails answers `{"ok":false,"error":...}`. What the
six commands do is on the
[front page](https://github.com/wickra-lib/wickra-shazam#use-in-any-language).

### C++

`wickra_shazam.hpp`, for C++17, has the class `wickra::Shazam`. It cleans up after itself,
returns reports as `std::string` and throws `wickra::ShazamError` where C returns a
negative number. A label set before and one set after indexing are compared with it in
[`match.cpp`](https://github.com/wickra-lib/wickra-shazam/blob/main/examples/c/match.cpp).

### Header generation

```sh
# after a change to the ABI; CI compares the result with the committed file
cbindgen --config cbindgen.toml --crate wickra-shazam-c --output include/wickra_shazam.h
```

## Benchmark

One match against 10 000 fingerprints takes the core about 0.56 ms, or 3.5 ms with time
warping: [BENCHMARKS.md](https://github.com/wickra-lib/wickra-shazam/blob/main/BENCHMARKS.md).

## Documentation

- **C and C++ API page:** <https://shazam.wickra.org/api/c>
- **Examples:** [`match.c` and `match.cpp`](https://github.com/wickra-lib/wickra-shazam/tree/main/examples/c)
- **What a fingerprint consists of:** [FINGERPRINTS.md](https://github.com/wickra-lib/wickra-shazam/blob/main/docs/FINGERPRINTS.md)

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

[cbindgen]: https://github.com/mozilla/cbindgen
