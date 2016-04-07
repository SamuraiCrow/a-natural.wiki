# Build Requirements

* [AROS ABI v1](http://aros.sourceforge.net/snapshots1.php) the base OS functions the framework is built on.  ABI v0 is not supported due to the libraries not truly being shared and reentrant.  Main requirement is OOP.library.

* [C Minimal Perfect Hash](http://cmph.sourceforge.net/) (Dual-licensed MPL 1.1 and LGPL) or [GPerf](https://www.gnu.org/software/gperf/) (GPL) will be needed for perfect map structure.

* A compiler that can produce AROS binaries for your intended hardware.  Currently AROS build system supports [GCC](https://gcc.gnu.org/) (GPL licensed) or [LLVM](http://llvm.org/) (BSD-like "UIUC" licensed) compilers.  Note:  When AROS is built from source, its build system will download and patch the correct compiler from those sites so you do not need to download them and build from scratch.

* AROS' dependency list is [at this location](http://aros.sourceforge.net/documentation/developers/compiling.php) but may be out of date.  The gimmearos.sh script for linux is quite helpful.