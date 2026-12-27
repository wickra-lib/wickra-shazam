# Wickra Shazam examples — Java

`Match.java` searches a history of three bars with the [Java binding](../../bindings/java).
Before it can be compiled there must be classes, and before it can run, an engine:

```bash
cargo build -p wickra-shazam-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
```

## Run

```bash
javac -cp bindings/java/target/classes examples/java/Match.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Match
```

Windows: `;` between the two class paths. With the dependency from Maven Central leave
`-Dnative.lib.dir` out.

## The examples

| Example | What it does |
|---------|--------------|
| `Match.java` | Writes candles with a helper, `candle(time, close)`, and prints the report. |
