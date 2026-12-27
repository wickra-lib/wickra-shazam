# Wickra Shazam examples — C#

`Match/Program.cs` indexes three candles with the [C# binding](../../bindings/csharp) and
finds the last one again. It is linked with the engine of this checkout, built by

```bash
cargo build -p wickra-shazam-c --release
```

## Run

```bash
dotnet run --project examples/csharp/Match
```

## The examples

| Example | What it does |
|---------|--------------|
| `Match/Program.cs` | One line per match: its timestamp and how similar it is. |
