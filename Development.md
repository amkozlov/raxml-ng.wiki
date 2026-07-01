# Development

## Running unit tests

Supply the CMake flags `-DBUILD_TESTS=ON -DCORAX_BUILD_TESTS=ON` to build tests. Then use `ctest --test-dir <BUILD_DIR>` or `cmake --build <BUILD_DIR> --target test`.

## CMake build types

Set via `-DCMAKE_BUILD_TYPE=RELEASE|RELWITHDEBINFO|DEBUG`. Default value is release.

`RELEASE`
: `-O3`, no debug info

`RELWITHDEBINFO`:
: `-O3 -ggdb -g3 -grecord-gcc-switches`, i.e. full optimizations and detailed debug information, including macros. Executable size currently around 50MB.

`DEBUG`:
: `-Og -ggdb -g3 -grecord-gcc-switches`, i.e. trackable optimizations that do not affect debugging too much and detailed debug information. Can have as little as 5% slowdown compared to release build[^1]


[^1]: Measured on AMD Ryzen 9 3950X with 16 cores, model selection + fast tree search took 223s (debug) vs 210s (release).
