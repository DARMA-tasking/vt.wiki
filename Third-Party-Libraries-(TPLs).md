The DARMA/vt project embeds several external, third-party libraries (TPLs) which can be found in [vt/lib](https://github.com/DARMA-tasking/vt/tree/develop/lib) and [vt/tests/extern](https://github.com/DARMA-tasking/vt/tree/develop/tests/extern) in the source code. The TPLs are embedded/snapshotted to make it very easy for users to compile/link without requiring users to fetch external libraries with a specific version.

Part of the DARMA/vt regular maintenance includes updating the TPLs when new versions are released after testing them on the target platforms. We do not very aggressively update TPLs unless there are bug fixes/security updates or new features needed for new development to keep the code as stable as possible.

## Developers

If you want to add new TPL, ensure that the library has a permissive license (non-GPL/LGPL) and we follow all license requirements. Make clear note (and receive approval) for any such changes in the PR. We are very careful not to depend on libraries that are not included in `vt/lib`. Due to the application use cases, our code must ship with all required libraries without having to fetch third-party dependencies (beyond standard libraries and MPI).

After such a change is approved and merged, add the TPL to the following list in either the required or optional category. Make note of the license and put a link to it in the table so it is clear.

## Required Libraries (always included, always built)

| Library Name | Link | License Type | Embedded Source in DARMA/vt | Description |
| :-: | :-: | :-: | --------------------------- | ----------- |
| _CLI11_ | [CLI11 (GitHub)](https://github.com/CLIUtils/CLI11) | [**BSD**](https://github.com/CLIUtils/CLI11/blob/master/LICENSE) | [vt/lib/CLI](https://github.com/DARMA-tasking/vt/tree/develop/lib/CLI) | Provides command-line argument parsing |
| _fmt_ | [fmt (GitHub)](https://github.com/fmtlib/fmt) | [**MIT**](https://github.com/fmtlib/fmt/blob/master/LICENSE.rst) | [vt/lib/fmt](https://github.com/DARMA-tasking/vt/tree/develop/lib/fmt) | Formatting strings for debug/informational prints|
| _json_ | [json (GitHub)](https://github.com/nlohmann/json) | [**MIT**](https://github.com/nlohmann/json/blob/develop/LICENSE.MIT) | [vt/lib/json](https://github.com/DARMA-tasking/vt/tree/develop/lib/json) | Encoder/decoder for json |
| _EngFormat-Cpp_ | [EngFormat-Cpp (GitHub)](https://github.com/martinmoene/EngFormat-Cpp) | [**MIT**](https://github.com/martinmoene/EngFormat-Cpp/blob/master/LICENSE.txt) | [vt/lib/EngFormat-Cpp](https://github.com/DARMA-tasking/vt/tree/develop/lib/EngFormat-Cpp) | Engineering notation formatter |
| _yaml-cpp_ | [YAML-cpp (GitHub)](https://github.com/jbeder/yaml-cpp) | [**MIT**](https://github.com/jbeder/yaml-cpp/blob/master/LICENSE) | | [vt/lib/EngFormat-Cpp](https://github.com/DARMA-tasking/vt/tree/develop/lib/yaml-cpp) YAML cpp parser/outputter |

## Optional Libraries (always included, only built if enabled)

| Library Name | Link | License Type | Embedded Source in DARMA/vt | Description |
| :-: | :-: | :-: | --------------------------- | ----------- |
| _mimalloc_ | [mimalloc (GitHub)](https://github.com/microsoft/mimalloc) | [**MIT**](https://github.com/DARMA-tasking/vt/blob/develop/lib/mimalloc/LICENSE) | [vt/lib/mimalloc](https://github.com/DARMA-tasking/vt/tree/develop/lib/mimalloc) | Can be optionally enabled to override the default memory allocator for debugging memory usage |
| _fcontext (boost)_ | [fcontext (GitHub)](https://github.com/boostorg/context) | [**Boost**](https://github.com/DARMA-tasking/vt/blob/develop/lib/context/src/context/LICENSE_1_0.txt) | [vt/lib/context/src/context](https://github.com/DARMA-tasking/vt/tree/develop/lib/context/src/context) | Provides portable user-level threading over a wide variety of platforms |
| _googletest_ | [googletest (GitHub)]() | [**BSD**](https://github.com/DARMA-tasking/vt/blob/develop/tests/extern/googletest/LICENSE) | [vt/tests/extern/googletest](https://github.com/DARMA-tasking/vt/tree/develop/tests/extern/googletest) | Provides test framework for unit and integration tests |
| _libfort_ | [libfort (GitHub)](https://github.com/seleznevae/libfort) | [**MIT**](https://github.com/seleznevae/libfort/blob/develop/LICENSE) | [vt/lib/libfort](https://github.com/DARMA-tasking/vt/tree/develop/lib/libfort) | C/C++ library to create formatted ASCII tables for console applications |

