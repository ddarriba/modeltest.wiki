Run modeltest-ng with --help argument for an on-line description of usage and arguments.

## Example run

1. Execute the following command line for testing all 88 models (gamma models with 4 rate categories) finding the Maximum Likelihood (ml) tree for each model, and then perform the model selection using Akaike (AIC) and Bayesian (BIC) criteria.

```
$./modeltest−ng −i example−data/dna/tiny.fas -t ml
```

2. This will generate the following output:

(a) Header:

```
                             _      _ _            _      _   _  _____ 
                            | |    | | |          | |    | \ | |/ ____|
         _ __ ___   ___   __| | ___| | |_ ___  ___| |_   |  \| | |  __ 
        | '_ ` _ \ / _ \ / _` |/ _ \ | __/ _ \/ __| __|  | . ` | | |_ |
        | | | | | | (_) | (_| |  __/ | ||  __/\__ \ |_   | |\  | |__| |
        |_| |_| |_|\___/ \__,_|\___|_|\__\___||___/\__|  |_| \_|\_____|
--------------------------------------------------------------------------------
modeltest-ng M.m.r
Copyright (C) 2017 Diego Darriba, David Posada, Alexandros Stamatakis
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Diego Darriba.
--------------------------------------------------------------------------------
```
(b) System and configuration details:

```
Physical cores: 2
Logical cores:  4
Memory:         4GB
Extensions:     AVX
```

(c) Execution options:

```
--------------------------------------------------------------------------------
Input data:
  MSA:        example-data/dna/tiny.fas
  Tree:       Maximum likelihood
    file:     -
  #taxa:      246
  #sites:     4465
  #patterns:  2225

Output:
  Log:           example-data/dna/tiny.fas.log
  Starting tree: example-data/dna/tiny.fas.tree
  Results:       example-data/dna/tiny.fas.out

Selection options:
  # dna schemes:      5
  # dna models:       40
  include model parameters:
    Uniform:         true
    p-inv (+I):      true
    gamma (+G):      true
    both (+I+G):     true
    fixed freqs:     true
    estimated freqs: true
    #categories:     4
  asc bias:           none
  epsilon (opt):      0.01
  epsilon (par):      0.01

Additional options:
  verbosity:        very low
  threads:          1/2
  RNG seed:         12345
  subtree repeats:  disabled
--------------------------------------------------------------------------------
```

(d) Real time optimization results (progress):

```
Partition 1/1

    1/88   JC             0h:00:00   0h:00:00           -1115.1193       -       -
    2/88   JC+I           0h:00:00   0h:00:01           -1103.1785       -  0.9089
    3/88   JC+G           0h:00:00   0h:00:01           -1106.5112  0.0200       -
    4/88   JC+I+G         0h:00:00   0h:00:01           -1103.4459  1.2753  0.8592
    5/88   F81            0h:00:00   0h:00:01           -1065.0339       -       -
    6/88   F81+I          0h:00:00   0h:00:01           -1053.6319       -  0.9032
    7/88   F81+G          0h:00:00   0h:00:01           -1056.6153  0.0200       -
    ...
   83/88   SYM+G          0h:00:00   0h:00:03           -1105.8907  0.0200       -
   84/88   SYM+I+G        0h:00:00   0h:00:03           -1102.8862  0.5541  0.8135
   85/88   GTR            0h:00:00   0h:00:03           -1063.2360       -       -
   86/88   GTR+I          0h:00:00   0h:00:03           -1051.9054       -  0.9000
   87/88   GTR+G          0h:00:00   0h:00:03           -1054.7873  0.0200       -
   88/88   GTR+I+G        0h:00:00   0h:00:03           -1051.9129 99.9878  0.8994
 ----ID---  ----MODEL---- ---Time--- -Elapsed--- -------LnL------- -Alpha- -P-inv-
   83/88   SYM+G          0h:00:00   0h:00:03           -1105.8907  0.0200       -
   84/88   SYM+I+G        0h:00:00   0h:00:03           -1102.8862  0.5541  0.8135
   85/88   GTR            0h:00:00   0h:00:03           -1063.2360       -       -
   86/88   GTR+I          0h:00:00   0h:00:03           -1051.9054       -  0.9000
   87/88   GTR+G          0h:00:00   0h:00:03           -1054.7873  0.0200       -
   88/88   GTR+I+G        0h:00:00   0h:00:03           -1051.9129 99.9878  0.8994
 ----ID---  ----MODEL---- ---Time--- -Elapsed--- -------LnL------- -Alpha- -P-inv-

Computation of likelihood scores completed. It took 0h:00:01
```

(e) Selected Information Criteria (best model and all models sorted according to each criterion):

```
BIC       model              K            lnL          score          delta    weight
--------------------------------------------------------------------------------
       1  F81+I              4     -1053.6319      2191.0788         0.0000    0.8478
       2  HKY+I              5     -1053.1557      2196.5738         5.4950    0.0543
       3  F81+G              4     -1056.6153      2197.0456         5.9668    0.0429
       4  F81+I+G            5     -1053.6155      2197.4934         6.4145    0.0343
       5  TrN+I              6     -1052.6019      2201.9134        10.8346    0.0038
       6  TPM3uf+I           6     -1052.6326      2201.9748        10.8960    0.0036
       7  TPM2uf+I           6     -1052.6600      2202.0296        10.9508    0.0036
       8  HKY+G              5     -1056.1003      2202.4629        11.3841    0.0029
       9  TPM1uf+I           6     -1053.0742      2202.8579        11.7791    0.0023
      10  HKY+I+G            6     -1053.1432      2202.9959        11.9171    0.0022
--------------------------------------------------------------------------------
Best model according to BIC
---------------------------
Model:              F81+I
lnL:                -1053.6319
Frequencies:        0.4199 0.1550 0.2022 0.2230 
Subst. Rates:       1.0000 1.0000 1.0000 1.0000 1.0000 1.0000 
Inv. sites prop:    0.9032
Gamma shape:        -
Score:              2191.0788
Weight:             0.8478
---------------------------
Parameter importances
---------------------------
P.Inv:              0.9162
Gamma:              0.0465
Gamma-Inv:          0.0371
Frequencies:        1.0000
---------------------------
Model averaged estimates
---------------------------
P.Inv:              0.9031
Alpha:              0.0200
Alpha-P.Inv:        99.9894
P.Inv-Alpha:        0.9036
Frequencies:        0.4199 0.1549 0.2022 0.2229 

Commands:
  > phyml  -i example-data/dna/tiny.fas -m 000000 -f m -v e -a 0 -c 1 -o tlr
  > raxmlHPC-SSE3 -s example-data/dna/tiny.fas -c 1 -m GTRCATIX --JC69 -n EXEC_NAME -p PARSIMONY_SEED
  > paup -s example-data/dna/tiny.fas
  > iqtree -s example-data/dna/tiny.fas -m F81+I
```

(f) Consensus tree of the optimized phylogenies using the criterion weights (only for ML topologies):

```
There are 2 different topologies
Topologies written to example-data/dna/tiny.fas.topos

topo_id   models_count   bic_support   aic_support   aicc_support
-----------------------------------------------------------------
      1             37       0.95897       0.66064       0.66964
      2             51       0.04103       0.33936       0.33036

extended majority-rule consensus: ((P4,(P6,P1)[1.00000])[0.95897],P5,(P2,P3)[1.00000]);
strict consensus: ((P6,P1)[1.00000],P4,P5,(P2,P3)[1.00000]);
```

## Arguments

| Short | Long        | Opt |    Description |
| --- | ----------------------- | ---- | -------------------- |
|  -d,| --datatype   | _data_type_t_       |    sets the data type|
|     |              | nt  |    nucleotide        |
|     |              | aa  |    amino acid|                          
|  -i,| --input      | _input_msa_        |    sets the input alignment file (FASTA or PHYLIP format, required)|
|  -o,| --output     | _output_file_      |    pipes the output into a file|        
|  -p,| --processes  | _n_procs_          |    sets the number of processors to use (shared memory)|
|  -q,| --partitions | _partitions_file_  |    sets a partitioning scheme|          
|  -r,| --rngseed    | _seed_             |    sets the seed for the random number generator|
|  -t,| --topology   | _type_             |    sets the starting topology|          
|     |              | ml                 |    maximum likelihood|                  
|     |              | mp                 |    maximum parsimony|                   
|     |              | fixed-ml-jc        |    fixed maximum likelihood (JC)|       
|     |              | fixed-ml-gtr       |    fixed maximum likelihood (GTR)|      
|     |              | fixed-mp           |    fixed maximum parsimony|             
|     |              | random             |    random generated tree|               
|     |              | user               |    fixed user defined (requires -u argument)|
|  -u,| --utree      | _tree_file_        |    sets a user tree|                    
|     | --force      |                    |    force output overriding|             



| Short | Long        | Opt |    Description |
| --- | ----------------------- | ---- | -------------------- |                                                      
|  -a,| --asc-bias |_algorithm[:values]_ |    includes ascertainment bias correction (check modeltest manual for more information) |
|     |            |lewis              |    Lewis (2001)|                        
|     |            |felsenstein        |    Felsenstein (requires number of invariant sites)|
|     |            |stamatakis         |    Leaché et al. (2015) (requires invariant sites composition)|
|  -f,| --frequencies |[ef]            |    sets the candidate models frequencies|
|     |               | e              |    estimated - maximum likelihood (DNA) / empirical (AA)|
|     |               | f              |    fixed - equal (DNA) / model defined (AA)|
|  -h,| --model-het | _uigf_           |    sets the candidate models rate heterogeneity|
|     |              | u               |    uniform|
|     |              | i               |    proportion of invariant sites (+I)|
|     |              | g               |    discrite Gamma rate categories (+G)|
|     |              | f               |    both +I and +G (+I+G)|
|  -m,| --models | _list_              |    sets the candidate model matrices separated by commas|
|     |                  |             |    dna: JC HKY TrN TPM1 TPM2 TPM3 TIM1 TIM2 TIM3 TVM GTR|         
|     |                  |             |    protein: DAYHOFF LG DCMUT JTT MTREV WAG RTREV CPREV VT BLOSUM62 MTMAM MTART MTZOA PMB HIBV HIVW JTTDCMUT FLU SMTREV|
|  -s,| --schemes | _3,5,7,11,203_     |    sets the number of predefined DNA substitution schemes evaluated|
|     |            | 3                 |   JC/F81, K80/HKY, SYM/GTR|
|     |            | 5                 |   + TrNef/TrN, TPM1/TPM1uf|
|     |            | 7                 |   + TIM1ef/TIM1, TVMef/TVM|
|     |            | 11                |   + TPM2/TPM2uf, TPM3/TPM3uf, TIM2ef/TIM2, TIM3ef/TIM3|
|     |            | 203               |   all possible GTR submatrices|
|  -T,| --template | _tool_            |    sets candidate models according to a specified tool|
|     |            |raxml              |    RAxML (DNA 3 schemes / AA full search)|
|     |            |phyml              |    PhyML (DNA full search / 14 AA matrices)|
|     |            |mrbayes            |    MrBayes (DNA 3 schemes / 8 AA matrices)|
|     |            |paup               |    PAUP* (DNA full search / AA full search)|