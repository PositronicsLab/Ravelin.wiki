Ravelin has been tested on Mac OS X and Linux (Ubuntu).

### Required libraries

The following libraries are required:
* Boost
* ATLAS (Linux only)

### Installation

Ravelin uses a CMake-based installation system and builds like any other CMake-based project.
The following useful installation options are provided:

* **ATLAS_BUGFIX** This should be set to _ON_ on Debian Linux-based systems (including Ubuntu), until a bug in BLAS dgemv(.) is corrected in the Debian binaries
* **DISABLE_EXCEPT** This option disables frame checking (and subsequent frame exceptions). We recommend you set this option to _OFF_ until your software is reliably bug-free.
* **REENTRANT** Set this option to _ON_ if you may be calling Ravelin in a re-entrant manner. The default option (_OFF_) provides superior performance.
