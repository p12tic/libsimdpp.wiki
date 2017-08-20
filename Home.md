## Latest release

The library is developed in C++11. Separate branch that uses C++03 and releases based on it are provided for compatibility with older compilers.

For older releases please check out [this page](https://github.com/p12tic/libsimdpp/tags)

### 2.0

[C++11 version](https://github.com/p12tic/libsimdpp/releases/tag/v2.0) 

[C++03-compatible version](https://github.com/p12tic/libsimdpp/releases/tag/cxx98-v2.0)

The library supports the following architectures and instruction sets:
- x86, x86-64: SSE2, SSE3, SSSE3, SSE4.1, AVX, AVX2, FMA3, FMA4, AVX-512F,
  XOP
- ARM, ARM64: NEON
- PowerPC: Altivec

Supported compilers:
 - C++11 version:
   - GCC: 4.8-6.x
   - Clang: 3.3-4.0
   - MSVC: 2013, 2015, 2017
   - ICC (on both Linux and Windows): 2013, 2015, 2016, 2017

 - C++98 version
   - GCC: 4.4-6.x
   - Clang: 3.3-4.0
   - MSVC: 2013, 2015, 2017
   - ICC (on both Linux and Windows): 2013, 2015, 2016, 2017

Clang 3.3 is not supported on ARM. MSVC and ICC are only supported on x86 and
x86-64.

Newer versions of the aforementioned compilers will generally work with either
C++11 or C++98 version of the library. Older versions of these compilers will
generally work with the C++98 version of the library.

## Roadmap

Planned future changes:
* Support for small vectors, such as `int32<1>`. Rationale: Currently there's no way to specify that we indeed want to perform operation on small number of vector elements. A possible solution is to extract appropriate C++ scalars such as `int` from the vector types and use regular C++. The problem with that is that often the most efficient way to do this is to keep the data in the SIMD execution domain and simply perform some wider vector operation. This is quite difficult for the compiler to spot. Implementing small vectors would allow to select the most efficient implementation for the target architecture.
* Add support for PowerPC VMX SIMD instruction sets defined in PowerPC specifications 2.06 and 2.07.
* Add support for MIPS MSA SIMD instruction set.