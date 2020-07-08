The DARMA/vt project embeds several external, third-party libraries (TPLs) which can be found in [vt/lib](https://github.com/DARMA-tasking/vt/tree/develop/lib) and [vt/tests/extern](https://github.com/DARMA-tasking/vt/tree/develop/tests/extern) in the source code. The TPLs are embedded/snapshotted to make it very easy for users to compile/link without requiring users to fetch external libraries with a specific version.

Part of the DARMA/vt regular maintenance includes updating the TPLs when new versions are released after testing them on the target platforms. We do not very aggressively update TPLs unless there are bug fixes/security updates or new features needed for new development to keep the code as stable as possible.

## Required Libraries (always enabled)

| Library Name | Link | License Type | Embedded Source in DARMA/vt | Description |
| ------------ | ---- | ------------ | --------------------------- | ----------- |
| CLI11 | [CLI11 (GitHub)](https://github.com/CLIUtils/CLI11) | [**BSD**](https://github.com/CLIUtils/CLI11/blob/master/LICENSE) | [vt/lib/CLI](https://github.com/DARMA-tasking/vt/tree/develop/lib/CLI) | Provides command-line argument parsing |
| fmt | [fmt (GitHub)](https://github.com/fmtlib/fmt) | [**MIT**](https://github.com/fmtlib/fmt/blob/master/LICENSE.rst) | [vt/lib/fmt](https://github.com/DARMA-tasking/vt/tree/develop/lib/fmt) | Formatting strings for debug/informational prints|

## Optional Libraries (always included, only built if enabled)

| Library Name | Link | License Type | Embedded Source in DARMA/vt | Description |
| ------------ | ---- | ------------ | --------------------------- | ----------- |
| mimalloc | [mimalloc (GitHub)](https://github.com/microsoft/mimalloc) | [**MIT**](https://github.com/DARMA-tasking/vt/blob/develop/lib/mimalloc/LICENSE) | [vt/lib/mimalloc](https://github.com/DARMA-tasking/vt/tree/develop/lib/mimalloc) | Can be optionally enabled to override the default memory allocator for debugging memory usage |
| fcontext (boost) | [fcontext (GitHub)](https://github.com/boostorg/context) | [**Boost**](https://github.com/DARMA-tasking/vt/blob/develop/lib/context/src/context/LICENSE_1_0.txt) | [vt/lib/context/src/context](https://github.com/DARMA-tasking/vt/tree/develop/lib/context/src/context) | Provides portable user-level threading over a wide variety of platforms |
| googletest | [googletest (GitHub)]() | [**BSD**](https://github.com/DARMA-tasking/vt/blob/develop/tests/extern/googletest/LICENSE) | [vt/tests/extern/googletest](https://github.com/DARMA-tasking/vt/tree/develop/tests/extern/googletest) | Provides test framework for unit and integration tests |

