<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Shazam — match an asset's current microstructure fingerprint against its entire history" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/ci.svg)](https://github.com/wickra-lib/wickra-shazam/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-shazam)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-shazam)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-shazam/license.svg)](https://github.com/wickra-lib/wickra-shazam#license)

# Wickra Shazam — Java

---

**Point at live data → "that's the May-2021 crash setup". Match the current microstructure fingerprint of an asset against its entire history — for Java. `org.wickra:wickra-shazam` — prebuilt native library inside the jar, no JNI, no system dependencies.**

An analogue search for markets: which days of the last ten years had indicators, volume and
order flow like today's? The answer is a list of timestamps with a similarity between 0 and
1.

## Requirements

A JVM of version 22 or later that is allowed to call native code,
`--enable-native-access=ALL-UNNAMED`.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-shazam</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-shazam:0.2.3")
```

The search engine sits in the jar, one build for each platform. If you change the Rust code,
build it with `cargo build -p wickra-shazam-c` and start with
`-Dnative.lib.dir=target/debug`.

## Quick start

```java
import org.wickra.shazam.Shazam;

String spec = """
    {"features":[{"kind":"price","field":"close"}],"window":1,"metric":"euclid"}""";

try (Shazam shazam = new Shazam(spec)) {
    // Index the asset's history.
    shazam.command("""
        {"cmd":"index","history":[
        {"time":1,"open":101,"high":101,"low":101,"close":101,"volume":1},
        {"time":2,"open":102,"high":102,"low":102,"close":102,"volume":1}]}""");

    // Match the current state against the history.
    String report = shazam.command("""
        {"cmd":"match","current":[
        {"time":3,"open":102,"high":102,"low":102,"close":102,"volume":1}],"k":2}""");
    System.out.println(report); // {"indexed":2,"matches":[{"similarity":...,"ts":2},...]}
}
System.out.println(Shazam.version());
```

### API

One `Shazam` keeps one index; `index` again replaces it, labels stay. The constructor
refuses a bad spec with `IllegalArgumentException`. Refused commands are ordinary strings,
`{"ok":false,"error":...}`, and so is every answer; see the
[six commands](https://github.com/wickra-lib/wickra-shazam#use-in-any-language).

## Benchmark

About 723 ms to index 100 000 bars with twenty features, 158 with five. That is done once;
the matches after it are milliseconds
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-shazam/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://shazam.wickra.org/api/java>
- **Example:** [`examples/java/Match.java`](https://github.com/wickra-lib/wickra-shazam/blob/main/examples/java/Match.java)
- **Choosing features:** [FEATURES.md](https://github.com/wickra-lib/wickra-shazam/blob/main/docs/FEATURES.md#choosing-features)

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
