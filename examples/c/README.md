# Wickra Shazam — C / C++ examples

`match.c` finds today in a history of three days, with nothing but
[`wickra_shazam.h`](../../bindings/c/include/wickra_shazam.h). `match.cpp` also names one of
the days and uses the class of
[`wickra_shazam.hpp`](../../bindings/c/include/wickra_shazam.hpp).

## Build the library

From the workspace root:

```sh
cargo build -p wickra-shazam-c --release
```

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/match.c -I bindings/c/include -L target/release -lwickra_shazam -lm -o match
LD_LIBRARY_PATH=target/release ./match        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/match.c -I bindings/c/include target/release/wickra_shazam.dll -lm -o match.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `match.c` | Prints two matches; the first has a similarity of 1. |
| `match.cpp` | Fails if a label set before the index gives another report than one set after it. |
| `golden_test.c` | A test: the reports of [`golden/`](../../golden), byte for byte. |

## Usage shape

In a live program the `index` belongs to the start and the `match` to every closed bar. To
take the new bars into the index as well, index the longer history again from time to time.
