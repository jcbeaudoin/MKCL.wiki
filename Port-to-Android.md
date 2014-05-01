# Requirements

## GMP 4.3.2 or later

MKCL has one external dependency outside the set of usually standard Posix libraries. It is [GMP](https://gmplib.org/). Therefore the availability of GMP (4.3.2 or later) is a prerequisite to the port. The Ageneau port of ECL to Android used MPIR as a substitute to GMP, not sure for what motivation.
This [port of GMP to Android](https://github.com/Rupan/gmp) seems interesting.

## GC

The GC included in MKCL is a derivative of the Boehm conservative garbage collector ([bdwgc 7.2](http://www.hboehm.info/gc/)). The [Ageneau](https://github.com/ageneau/ecl-mirror) port of ECL to Android will most probably be of best help to get started here. Judging from its commit history our best move here would probably be to simply jump to bdwgc 7.4.

## FFI support of bytecode interpreter (optional)

The FFI is the biggest problem. It involves writing code in assembler with a careful study of the Linux ARM ABI used by Android.

The assembler related part of the FFI is needed in anything more than a stub form only if one intends to specifically use its very services. It used to be an optional part in ancient times under the name of "dynamic FFI" and MKCL can still be a pretty useful piece without it. It just cannot then call foreign code from the bytecode interpreter, which is not much of a real drag in most situations.

The parts of the FFI that rely on the native (C based) compiler should be entirely usable without much (or any?) ARM customization.

## gcc 4+

MKCL is also expecting a fairly standard and recent GNU based development environment with GCC 4 or later, but that is probably well satisfied or exceeded by any Android development environment. After a quick check it seems that GCC as included in the Android NDK has never been below 4.3.X and the currently (NDK 9d) included GCC is 4.6.X.

# Status

Planning phase.
