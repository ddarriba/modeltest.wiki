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

### Compiling automagically (**Linux** and **OS X**)

1- Run the included build script:
```
$ ./build.sh
```
By default, ModelTest and dependencies are installed in `build` directory. If the build script reports any error, take a look at the log file `build.log`

2- Perform a test run
```
$ build/bin/modeltest-ng -i example-data/dna/tiny.fas
```

### Compiling manually (**Linux** and **OS X**)

Open a command console, and type the following commands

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

## Parallel execution

ModelTest can be run in parallel in 2 coarse-grain flavors: (i) PTHREADS intra-node taking advantage of shared memory, and (ii) MPI inter-node for distributed memory architectures.

MPI version is automatically compiled as long as there is an MPI compiler available.