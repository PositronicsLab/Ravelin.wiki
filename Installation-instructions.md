### Architecture
* Linux and OS X are officially supported OS's.
* __Ravelin__ is not officially supported on Windows, but can be made to work without too much effort.

### Installing __Ravelin__ on Debian/Ubuntu from binaries

1 Add ppa gwu-positronics/ravelin to your software sources, update, and install __Ravelin__:
```
$ sudo add-apt-repository ppa:gwu-positronics/ravelin
```

or do this directly adding these lines to `/etc/apt/sources.list`:

```
#Ravelin on Launchpad
deb http://ppa.launchpad.net/gwu-positronics/ravelin/ubuntu trusty main
deb-src http://ppa.launchpad.net/gwu-positronics/ravelin/ubuntu trusty main
```

2 then run command:

```
$ sudo apt-get update
```

## 1 installing __Ravelin__

to install __Ravelin__ binaries, run command:
```
$ sudo apt-get install ravelin
```

or only install all __Ravelin__ dependencies with:

```
$ sudo apt-get build-dep ravelin
```
and then pull the github source files:
```
$ git clone https://github.com/PositronicsLab/Ravelin.git
```

## Debugging tips:

if there are any missing dependencies (from older versions of ubuntu), tell apt where to find packages from `trusty`:

add these lines to `/etc/apt/sources.list`:

```
#trusty sources
deb http://us.archive.ubuntu.com/ubuntu trusty main universe 
deb-src http://us.archive.ubuntu.com/ubuntu trusty main universe
```

and then run command:
```
$ sudo apt-get update
```
and retry the steps above.

### Installing __Ravelin__ on Debian/Ubuntu from source

```
$ sudo add-apt-repository ppa:gwu-positronics/ravelin
$ sudo apt-get update
$ sudo apt-get source --build ravelin
```

### Installing __Ravelin__ from *github* source

#### The following packages are required for building from source:
* cmake
* BLAS (standard on OS X)
* LAPACK (standard on OS X)
* libxml2
* Boost

The necessary packages can be installed on Linux using:

    $ sudo apt-get install cmake liblapack3-dev libatlas-dev libboost-dev libxml2-dev

#### Download the source code
You can then download the source from _Github_:
```
$ git clone https://github.com/PositronicsLab/Ravelin
$ cd Ravelin
```

#### Configure and build
Now install __Ravelin__ from source using a standard CMake process (i.e., create a build directory, run `cmake`, then `make`, then `make install`):

```
Ravelin $ mkdir build
Ravelin $ cd build/
Ravelin/build $ cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo 
Ravelin/build $ make
Ravelin/build $ sudo make install
```

#### Useful build options
* **DISABLE_EXCEPT** This option disables frame checking (and throwing subsequent frame exceptions). We recommend you set this option to _OFF_ unless you are very confident that your software is bug-free.

[[Wiki home|Home]]
