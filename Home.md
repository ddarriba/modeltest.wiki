Welcome to the ModelTest-NG wiki!

## Getting started

First, download ModelTest as described in the download section. The quick way is to download the static binaries corresponding to your operating system.

## Download and install

The easy way is to download the modeltest binary from the [releases page](https://github.com/ddarriba/modeltest/releases). 
For each release you will find the source package and **static compiled binaries** for different operating systems.

Alternatively, if you are brave enough to compile your own binaries, I suggest to download the sources tarball from the releases section. That distribution comes with a _configure_ script. Note that before compiling ModelTest you need to install the phylogenetic likelihood library modules, that are also included.

### Compiling manually (**Linux** and **OS X**)

Open a command console, and type the following commands

1- Download the repository
```
$ git clone --recursive https://github.com/ddarriba/modeltest
```
Do not forget `--recursive` argument, as it is the easiest way to initialize the submodules (libpll).

2- Compile and install **libpll** (located at libs/pll-modules/libs/libpll):
```
$ cd libs/pll-modules/libs/libpll
$ autoreconf -i
$ ./configure && make
$ sudo make install
$ cd -
```

3- Compile and install **pll modules** (located at libs/pll-modules):
```
$ cd libs/pll-modules
$ autoreconf -i
$ ./configure && make
$ sudo make install
$ cd -
```

4- Compile and install **ModelTest-NG**:
```
$ autoreconf -i
$ ./configure && make
$ sudo make install
```

5- Perform a **test run**
```
$ modeltest -i example-data/dna/tiny.fas
```
## Parallel execution

ModelTest can be run in parallel in 2 coarse-grain flavors: (i) PTHREADS intra-node taking advantage of shared memory, and (ii) MPI inter-node for distributed memory architectures.