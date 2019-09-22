# Language #

VT conforms to C++14.

VT can currently compile with many C++11 compilers as long as `detector` is disabled. The `detector` component provides extra static checks (e.g., type traits enforcement) but is not required for "correctness".

## Supported Compilers ##

A supported compiler is one which a mainline VT build _SHOULD_ be able to target. (It is recommended to use newer compiler versions whenever possible.)

These are chosen due to usage in research and HPC builds.

* GNU compilers (gcc) >= 4.9.3
* Clang/llvm (clang) >= 3.9
* Intel compilers (icc) >= 18.0.0
* NVidia cuda compiler (nvcc) (??)
* Portland Group (pgi) (??)
* IBM compilers (xlc) (??)

The list of supported compilers (and minimum supported compiler versions) can change with newer VT major release.