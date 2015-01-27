Ravelin has been tested on Mac OS X and Linux (Ubuntu).

### Required libraries

The following libraries are required:
* Boost
* ATLAS (Linux only)

### Installation

Ravelin uses a CMake-based installation system and builds like any other CMake-based project.
The following installation option is provided:

* **DISABLE_EXCEPT** This option disables frame checking (and subsequent frame exceptions). We recommend you set this option to _OFF_ until your software is reliably bug-free.
