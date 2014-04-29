
MKCL has one external dependency outside the set of usually standard Posix libraries. It is [GMP](https://gmplib.org/). Therefore the availability of GMP (4.3.2 or later) is a prerequisite to the port.

MKCL is also expecting a fairly standard and recent GNU based development environment with GCC 4 or later, but that is probably well satisfied or exceed by any Android development environment.

There remains two main area of concern in order to complete the port: GC and FFI.

The GC included in MKCL is a derivative of the Boehm conservative garbage collector ([bdwgc 7.2](http://www.hboehm.info/gc/)). The [Ageneau](https://github.com/ageneau/ecl-mirror) port of ECL to Android will most probably be of best help to get started here.

Last, the FFI is the biggest problem. It involves writing code in assembler with a careful study of the Linux ARM ABI used by Android.



