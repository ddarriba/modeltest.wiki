Welcome to the ModelTest-NG wiki!

# Download and install

The easy way is to download the modeltest binary from the [releases page](https://github.com/ddarriba/modeltest/releases). 
For each release you will find the source package and **static compiled binaries** for different operating systems.

Alternatively, if there are no binaries for your system or you prefer compiling your own binaries, I suggest you download the sources tarball. That distribution comes with a _configure_ script. Note that before compiling ModelTest you need to install the phylogenetic likelihood library modules, that are also included.

## Compiling the sources

Download the latest sources tarball from the [releases page](https://github.com/ddarriba/modeltest/releases).
Open a command console, and type extract ModelTest files and move to the new directory::
```
$ tar zvxf modeltest-ng-x.y.z.tar.gz # where x.y.z is the current version
$ cd modeltest-ng-x.y.z
``` 
Now you can either use the included script, or compile the sources yourself.

### Compiling automatically (**Linux** and **OS X**)

There are 2 ways of building ModelTest-NG: 
* Using cmake 
* Using autotools

Both should work, so choose the one is more comfortable for you. If you experience any problem, please try the other one as well.

#### a) Build ModelTest-NG using cmake:

PTHREADS version:

```
cd modeltest-ng
mkdir build && cd build
cmake ..
make
```

MPI version:

```
cd modeltest-ng
mkdir build && cd build
cmake -DUSE_MPI=ON ..
make
```

ModelTest-NG binaries will be placed in `modeltest-ng/bin` directory.

**Important:** If `cmake` fails because of missing files, please try cloning the repository recursively:

```
git clone --recursive https://github.com/ddarriba/modeltest
```

#### b) Build ModelTest-NG using autotools

If you have downloaded a complete distribution, check the following files exist:
* pll-modules-x.y.z.tar.gz (or libs/pll-modules)
* libpll-x.y.z.tar.gz (or libs/pll-modules/libs/libpll)
* build.sh

Run the installer script:

```bash
$ build.sh
```

This should extract and compile the required libraries and link them statically
in the ModelTest-NG binaries for console (modeltest-ng, modeltest-mpi) and GUI (modeltest-gui) if
a valid `qmake` is available.

Note that, qmake might be available in some linux distributions,
but NOT a functional QT framework.
Try running `qmake`, and if you observe and error,
install `qt5-default` from apt repositories:

```bash
$ sudo apt-get install qt5-default
```

The resulting binaries and libraries will be placed in `build/bin` and `build/lib` directories

### Compiling manually (**Linux** and **OS X**)

Open a command console, and type the following commands. 
In case the configure script does not exist, it must be generated using autotools:

```
$ autoreconf -i
```

1- Compile and install **libpll** (located at libs/pll-modules/libs/libpll):
```
$ cd libs/pll-modules/libs/libpll
$ ./configure && make
$ sudo make install
$ cd -
```

2- Compile and install **pll modules** (located at libs/pll-modules):
```
$ cd libs/pll-modules
$ ./configure && make
$ sudo make install
$ cd -
```

3- Compile and install **ModelTest-NG**:
```
$ ./configure && make
$ sudo make install
```

At this point, ModelTest-NG binaries are system-wide installed, but you can also find them at `src/modeltest-ng` and `mpi/modeltest-mpi`.

4- Perform a **test run**
```
$ modeltest-ng -i example-data/dna/tiny.fas
```

To compile a Windows executable, install MinGW and run:

$ ac_cv_func_malloc_0_nonnull=yes ac_cv_func_realloc_0_nonnull=yes mingw64-configure
$ make

#### Graphical User Interface

To install ModelTest-NG GUI type the following commands:

```bash
$ ./build_qmake-sh
$ make -f Makefile.qmake
$ make install -f Makefile.qmake
```

Run 'modeltest-gui' without arguments for loading the GUI

## Parallel execution

ModelTest can be run in parallel in 2 coarse-grain flavors: (i) PTHREADS intra-node taking advantage of shared memory, and (ii) MPI inter-node for distributed memory architectures.

MPI version is automatically compiled as long as there is an MPI compiler available.