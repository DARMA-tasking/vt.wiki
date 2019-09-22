# Language #

VT conforms to C++14.

VT can currently compile with many C++11 compilers as long as `detector` is disabled. The `detector` component provides extra static checks (e.g., type traits enforcement) but is not required for "correctness".

## Supported Compilers ##

A “supported compiler” is one which a mainline VT build _SHOULD_ be able to target. (It is recommended to use newer compiler versions.)

These are chosen due to usage in research and HPC builds and changes over time. Some compilers need special considerations due to quirks or deviation from standards.

* GNU compilers (gcc) >= 4.9.3
* Clang/llvm (clang) >= 3.9
* Intel compilers (icc) >= 18.0.0
* NVidia cuda compiler (nvcc) (??)
* Portland Group (pgi) (??)
* IBM compilers (xlc) (??)