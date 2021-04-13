# Language #

VT conforms to C++14.

VT can currently compile with many C++11 compilers as long as `detector` is disabled. The `detector` component provides extra static checks (e.g., type traits enforcement) but is not required for "correctness".

## Library Dependencies ##

- MPI 3+
- OpenMP 3+ (optional, if threading is enabled)

The remainder of libraries are all embedded with the proper version in VT's source code. For a list of the libraries (along with the associated license agreements for them) that VT embeds, refer to [Third-Party Libraries (TPLs)](https://github.com/DARMA-tasking/vt/wiki/Third-Party-Libraries-(TPLs))

## Supported Compilers ##

A supported compiler is one which a mainline VT build _SHOULD_ be able to target. Other compilers are expected to work if they sufficiently implement the C++11/14 standard.

These are chosen due to usage in research and HPC builds. It is recommended to use newer compiler versions whenever possible.

* GNU compilers (gcc) >= 4.9.3
* Clang/llvm (clang) >= 3.9
* Intel compilers (icc) >= 18.03
* NVidia cuda compiler (nvcc) (10.1, 11.0)
* Portland Group (pgi) (??)
* IBM compilers (xlc) (??)

The list of supported compilers (and minimum versions) can change with newer VT releases.
### Build time history
[![](https://github.com/DARMA-tasking/vt/wiki/build_times.png)](https://github.com/DARMA-tasking/vt/wiki/build_times.png)

### Current Build Status Configurations

| Branch | Architecture | Compiler Type | Compiler Version | Status |
| -- | :-: | :-: | :-: | -- |
| `develop` | ubuntu 18.04 | GNU | gcc-5 | [![gcc-5, ubuntu, mpich](https://dev.azure.com/DARMA-tasking/DARMA/_apis/build/status/PR%20tests%20(gcc-5%2C%20ubuntu%2C%20mpich)?branchName=develop&Label=(gcc-5%2C%20ubuntu%2C%20mpich))](https://dev.azure.com/DARMA-tasking/DARMA/_build/latest?definitionId=2&branchName=develop) |
| `develop` | ubuntu 18.04 | GNU | gcc-6 | [![gcc-6, ubuntu, mpich](https://dev.azure.com/DARMA-tasking/DARMA/_apis/build/status/PR%20tests%20(gcc-6%2C%20ubuntu%2C%20mpich)?branchName=develop&Label=(gcc-6%2C%20ubuntu%2C%20mpich))](https://dev.azure.com/DARMA-tasking/DARMA/_build/latest?definitionId=7&branchName=develop) |
| `develop` | ubuntu 18.04 | GNU | gcc-7 | [![gcc-7, ubuntu, mpich, trace runtime, LB](https://dev.azure.com/DARMA-tasking/DARMA/_apis/build/status/PR%20tests%20(gcc-7%2C%20ubuntu%2C%20mpich%2C%20trace%20runtime%2C%20LB)?branchName=develop&Label=(gcc-7%2C%20ubuntu%2C%20mpich%2C%20trace%20runtime%2C%20LB))](https://dev.azure.com/DARMA-tasking/DARMA/_build/latest?definitionId=8&branchName=develop) |
| `develop` | ubuntu 18.04 | GNU | gcc-8 | [![gcc-8, ubuntu, mpich, address sanitizer](https://dev.azure.com/DARMA-tasking/DARMA/_apis/build/status/PR%20tests%20(gcc-8%2C%20ubuntu%2C%20mpich%2C%20address%20sanitizer)?branchName=develop&Label=(gcc-8%2C%20ubuntu%2C%20mpich%2C%20address%20sanitizer))](https://dev.azure.com/DARMA-tasking/DARMA/_build/latest?definitionId=9&branchName=develop) |
| `develop` | ubuntu 18.04 | GNU | gcc-9 | [![gcc-9, ubuntu, mpich, zoltan](https://dev.azure.com/DARMA-tasking/DARMA/_apis/build/status/PR%20tests%20(gcc-9%2C%20ubuntu%2C%20mpich%2C%20zoltan)?branchName=develop&Label=(gcc-9%2C%20ubuntu%2C%20mpich%2C%20zoltan))](https://dev.azure.com/DARMA-tasking/DARMA/_build/latest?definitionId=10&branchName=develop) |
| `develop` | ubuntu 18.04 | GNU | gcc-10 | [![gcc-10, ubuntu, openmpi, no LB](https://dev.azure.com/DARMA-tasking/DARMA/_apis/build/status/PR%20tests%20(gcc-10%2C%20ubuntu%2C%20openmpi%2C%20no%20LB)?branchName=develop&Label=(gcc-10%2C%20ubuntu%2C%20openmpi%2C%20no%20LB))](https://dev.azure.com/DARMA-tasking/DARMA/_build/latest?definitionId=4&branchName=develop) |
| `develop` | ubuntu 18.04 | Clang | clang-3.9 | [![clang-3.9, ubuntu, mpich](https://dev.azure.com/DARMA-tasking/DARMA/_apis/build/status/PR%20tests%20(clang-3.9%2C%20ubuntu%2C%20mpich)?branchName=develop&Label=(clang-3.9%2C%20ubuntu%2C%20mpich))](https://dev.azure.com/DARMA-tasking/DARMA/_build/latest?definitionId=3&branchName=develop) |
| `develop` | ubuntu 18.04 | Clang | clang-5 | [![clang-5, ubuntu, mpich, trace](https://dev.azure.com/DARMA-tasking/DARMA/_apis/build/status/PR%20tests%20(clang-5.0%2C%20ubuntu%2C%20mpich)?branchName=develop&Label=(clang-5.0%2C%20ubuntu%2C%20mpich))](https://dev.azure.com/DARMA-tasking/DARMA/_build/latest?definitionId=5&branchName=develop) |
| `develop` | Mac OS X | Clang | clang-8 | ![apple clang 8](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(clang-8,%20macosx,%20mpich)/badge.svg?branch=develop) |
| `develop` | alpine | Clang | clang-8 | [![clang-8, alpine, mpich](https://dev.azure.com/DARMA-tasking/DARMA/_apis/build/status/PR%20tests%20(clang-8%2C%20alpine%2C%20mpich)?branchName=develop&Label=(clang-8.0%2C%20alpine%2C%20mpich))](https://dev.azure.com/DARMA-tasking/DARMA/_build/latest?definitionId=6&branchName=develop) |
| `develop` | ubuntu 18.04 | Intel | icc-18 |[![intel 18.03, ubuntu, mpich](https://dev.azure.com/DARMA-tasking/DARMA/_apis/build/status/PR%20tests%20(intel%2018.03%2C%20ubuntu%2C%20mpich)?branchName=develop&Label=(intel-18.03%2C%20ubuntu%2C%20mpich))](https://dev.azure.com/DARMA-tasking/DARMA/_build/latest?definitionId=13&branchName=develop) |
| `develop` | ubuntu 18.04 | Intel | icc-19 | ![icc-19](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(intel%2019.1,%20ubuntu,%20mpich)/badge.svg?branch=develop) |
| `develop` | ubuntu 18.04 | Nvidia | nvcc-10.1 | [![nvidia cuda 10.1, ubuntu, mpich](https://dev.azure.com/DARMA-tasking/DARMA/_apis/build/status/PR%20tests%20(nvidia%20cuda%2010.1%2C%20ubuntu%2C%20mpich)?branchName=develop&Label=(nvidia%20cuda%2010.1%2C%20ubuntu%2C%20mpich))](https://dev.azure.com/DARMA-tasking/DARMA/_build/latest?definitionId=11&branchName=develop) |
| `develop` | ubuntu 18.04 | Nvidia | nvcc-11.0 | [![nvidia cuda 11.0, ubuntu, mpich](https://dev.azure.com/DARMA-tasking/DARMA/_apis/build/status/PR%20tests%20(nvidia%20cuda%2011.0%2C%20ubuntu%2C%20mpich)?branchName=develop&Label=(nvidia%20cuda%2011.0%2C%20ubuntu%2C%20mpich))](https://dev.azure.com/DARMA-tasking/DARMA/_build/latest?definitionId=12&branchName=develop) |
| `1.0.0` | ubuntu 18.04 | GNU | gcc-5 | ![gcc-5](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(gcc-5,%20ubuntu,%20mpich)/badge.svg?branch=1.0.0) |
| `1.0.0` | ubuntu 18.04 | GNU | gcc-6 | ![gcc-6](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(gcc-6,%20ubuntu,%20mpich)/badge.svg?branch=1.0.0) |
| `1.0.0` | ubuntu 18.04 | GNU | gcc-7 | ![gcc-7](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(gcc-7,%20ubuntu,%20mpich,%20trace%20runtime,%20LB)/badge.svg?branch=1.0.0) |
| `1.0.0` | ubuntu 18.04 | GNU | gcc-8 | ![gcc-8](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(gcc-8,%20ubuntu,%20mpich,%20address%20sanitizer)/badge.svg?branch=1.0.0) |
| `1.0.0` | ubuntu 18.04 | GNU | gcc-9 | ![gcc-9](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(gcc-9,%20ubuntu,%20mpich,%20zoltan)/badge.svg?branch=1.0.0) |
| `1.0.0` | ubuntu 18.04 | GNU | gcc-10 | ![gcc-10](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(gcc-10,%20ubuntu,%20openmpi,%20no%20LB)/badge.svg?branch=1.0.0) |
| `1.0.0` | ubuntu 18.04 | Clang | clang-3.9 | ![clang-3.9](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(clang-3.9,%20ubuntu,%20mpich)/badge.svg?branch=1.0.0) |
| `1.0.0` | ubuntu 18.04 | Clang | clang-5 | ![clang-5, ubuntu, mpich, trace](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(clang-5.0,%20ubuntu,%20mpich,%20trace)/badge.svg?branch=1.0.0) |
| `1.0.0` | Mac OS X | Clang | clang-8 | ![apple clang 8](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(clang-8,%20macosx,%20mpich)/badge.svg?branch=1.0.0) |
| `1.0.0` | alpine | Clang | clang-8 | ![clang-8](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(clang-8,%20alpine,%20mpich)/badge.svg?branch=1.0.0) |
| `1.0.0` | ubuntu 18.04 | Intel | icc-18 | ![icc-18](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(intel%2018.03,%20ubuntu,%20mpich)/badge.svg?branch=1.0.0) |
| `1.0.0` | ubuntu 18.04 | Intel | icc-19 | ![icc-19](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(intel%2019.1,%20ubuntu,%20mpich)/badge.svg?branch=1.0.0) |
| `1.0.0` | ubuntu 18.04 | Nvidia | nvcc-10.1 | ![nvcc-10.1](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(nvidia%20cuda%2010.1,%20ubuntu,%20mpich)/badge.svg?branch=1.0.0) |
| `1.0.0` | ubuntu 18.04 | Nvidia | nvcc-11.0 | ![nvcc-11.0](https://github.com/DARMA-tasking/vt/workflows/PR%20tests%20(nvidia%20cuda%2011.0,%20ubuntu,%20mpich)/badge.svg?branch=1.0.0) |

## Compiler Features

### Tracing

Tracing requires `__PRETTY_FUNCTION__`, as first implemented as a GCC extension.