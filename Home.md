Welcome to the ModelTest-NG wiki!

## Getting started

First, download ModelTest as described in the download section. The quick way is to download the static binaries corresponding to your operating system.

## Download and install

The easy way is to download the modeltest binary from the releases section of github. For each release you will find the source package and *static compiled binaries* for different operating systems.

Alternatively, if you are brave enough to compile your own binaries, I suggest to download the sources tarball from the releases section. That distribution comes with a _configure_ script. Note that before compiling ModelTest you need to install the phylogenetic likelihood library modules, that are also included.


## Parallel execution

ModelTest can be run in parallel in 2 coarse-grain flavors: (i) PTHREADS intra-node taking advantage of shared memory, and (ii) MPI inter-node for distributed memory architectures.