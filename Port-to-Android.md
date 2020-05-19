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

## Go Native or cross-compile for ever, that is the question

The usual development environment for Android seems to be resolutely a cross-compilation business.  That may be perfectly fine in the C world but it is far from natural in Common Lisp with its eval/compile time expansion of macros each of which may access anything part of the compilation Lisp world, including all the XXX-XXX-limit, least-XXX-XXX and most-XXX-XXX constants just as a starter, and who knows what else.  Any CL software system that expects to be able to compile a file and load it right away to setup the compilation context of its next file cannot be processed seamlessly in such a cross-compilation context.

And for MKCL proper, a cross-compilation situation means a MKCL instance limited to its bytecode interpreter, which may be useful for some uses but is definitely not optimal in performance. What is needed here for MKCL on Android to be really viable is to have GCC running natively on Android under its (MKCL's) command. And that mean a full native port of GCC. See, compilation to C finally came around to byte us. Ironic isn't it?

Of course it does not mean that this will be required of every program produced by MKCL on Android, no more than it is the case on any of the current MKCL platforms.

As a mean of getting native compilation without a full GCC port we could consider [tcc](http://bellard.org/tcc/) but then we would most probably face an issue with C library header files (maybe we could hack a set from public documentation and thus avoid license/copyright problems).



# Status


The Android app "Termux" came up to save the day!

Thanks to its good services the Port to Android of MKCL could finally go the native and most natural way,
and is now nearly complete! On ARM and AARCH64, the only part missing is the "FFI support of bytecode interpreter" already mentioned here above as an optional nice-to-have. It is currently stubbed out but will be
worked on very soon.
As of 2020/05/19, MKCL (fetched from its github.com master head) does a complete successful build on both i686 and x86_64 versions of Android (ARM and AARCH64 coming soon as both work under debian) when done under Termux.

From a fresh Termux, all that needs to be done is:
<pre><code>
  pkg update
  pkg install build-essential
  pkg install git
  git clone https://github.com/jcbeaudoin/MKCL.git
  cd MKCL
  ./configure
  cd src
  make all
</code></pre>

You could also install emacs if you like to eventually try it with slime.

BTW, Termux features clang as the C compiler it provides and clang is good enough a GCC substitute for MKCL.

