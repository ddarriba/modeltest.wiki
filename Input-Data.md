# ModelTest-NG Input Data

* [Multiple Sequence Alignment](#multiple-sequence-alignment)
* [Topology type](#topology-type)
* [Partition files](#partition-files)

# Multiple Sequence Alignment

The main and only required argument is the multiple sequence alignment file (−i argument). ModelTest-NG
supports PHYLIP and FASTA format. All sequences must be alignned and have thus have the same sequence
length.

# Topology type

By default, ModelTest-NG optimizes each single model using a fixed Maximum-Parsimony topology with
Maximum-Likelihood optimized branch lengths. However, it allows other tree optimization techniques. The
topology type can be selected with −t argument and it accepts the following values:

* ml: Optimize topology and branch lengths for each model
* fixed-ml-jc: Build a ML topology with Jukes-Cantor model and fixes it for every other.
* fixed-ml-gtr: Build a ML topology with GTR model and fixes it for every other.
* random: Use a fixed randomly generated tree.
* user: Use fixed user-defined topology

In addition to that, you can set a custom tree topology using −u argument, followed by a file containing the tree
in NEWICK format. ModelTest-NG works only with unrooted topologies, so if the user-defined tree is rooted,
it will be automatically unrooted. This argument is mandatory if the tree type was set to user, and optional for
ML trees. In the latter case, the custom-defined tree is used as starting point for the ML optimization, while
otherwise ModelTest-NG uses a MP tree.

A random tree topology can be interesting if one wants to measure how sensitive is the model selection process
to the tree topology. If you want to test several different random trees, do not forget to use different RNG seeds
(−r argument).

# Partition files

ModelTest-NG is able to select individual models of evolution for each partition defined on the data set (_-q_ argument).
The partitioning scheme used may be defined in a file using RAxML-like format, where each partition is defined by one line in the file as follows:

```DATA_TYPE, PARTITION_NAME = PARTITION_SITES```

Where:

* DATA_TYPE can be DNA/NT or PROT/AA
* PARTITION_NAME is an arbitrary name for each partition
* PARTITION_SITES is the subset of sites that belong to the partition.
 
  Partition sites can be contiguous (e.g.,1-1000), or defined in several sections (e.g., 1-1000,2500-3000).

  Additionally, one can specify a stride. For example, a partition covering all first codon positions in the first 1,000 sites is defined as 1-1000\3, second codon position is 2-1000\3, and third 3-1000\3. Second and third codon positions together would be 2-1000\3,3-1000\3.

For example:
```
  DNA, GENE1 = 1-800
  DNA, GENE2_1 = 1701-2400\3
  DNA, GENE2_2 = 1702-2400\3
  DNA, GENE2_3 = 1703-2400\3
  DNA, GENE3 = 801-1700,2401-2500
```
or
```
  PROT, P1 = 1-400
  PROT, P2 = 401-800
  PROT, P3 = 801-1200
```