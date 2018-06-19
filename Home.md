# KeyGen
==========

A cross-platform password-generator.

>*vcpkg recommended*

### Dependencies

 - Boost Program Options
 - Microsoft Guidelines Support Library

### Dev Dependencies

 - Google Test

### Building on Linux with VCPKG:

```bash
vcpkg install ms-gsl boost gtest
vcpkg integrate install
cmake -G "Unix Makefiles" <Source Dir> -DCMAKE_TOOLCHAIN_FILE=<CMakeToolChainFile>
cmake --build . --config Release
```