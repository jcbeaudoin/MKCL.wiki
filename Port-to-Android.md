# Requirements

## GMP 4.3.2 or later

MKCL has one external dependency outside the set of usually standard Posix libraries. It is [GMP](https://gmplib.org/). Therefore the availability of GMP (4.3.2 or later) is a prerequisite to the port.

## GC

The GC included in MKCL is a derivative of the Boehm conservative garbage collector ([bdwgc 7.2](http://www.hboehm.info/gc/)). The [Ageneau](https://github.com/ageneau/ecl-mirror) port of ECL to Android will most probably be of best help to get started here.

## FFI (optional)

The FFI is the biggest problem. It involves writing code in assembler with a careful study of the Linux ARM ABI used by Android.

The FFI is needed in anything more than a stub form only if one intends to specifically use its very services. It used to be an optional part in ancient times under the name of "dynamic FFI" and MKCL can be still be a pretty useful piece without it. It just cannot then call foreign code from the bytecode interpreter, which is not much of a real drag in most situations.

## gcc 4+

MKCL is also expecting a fairly standard and recent GNU based development environment with GCC 4 or later, but that is probably well satisfied or exceeded by any Android development environment.

# Status

Planning phase.
