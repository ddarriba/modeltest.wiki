Welcome to the ModelTest wiki!

## Arguments

| Short | Long        | Opt |    Description |
| --- | ----------------------- | ---- | -------------------- |
|  -d,| --datatype   | _data_type_t_       |    sets the data type|
|     |              | nt  |    nucleotide        |
|     |              | aa  |    amino acid|                          
|  -i,| --input      | _input_msa_            |    sets the input alignment file (FASTA format, required)|
|  -o,| --output     | _output_file_         |    pipes the output into a file|        
|  -p,| --processes  | _n_procs_          |    sets the number of processors to use (shared memory)|
|  -q,| --partitions | _partitions_file_ |    sets a partitioning scheme|          
|  -r,| --rngseed    | _seed_               |    sets the seed for the random number generator|
|  -t,| --topology   | _type_              |    sets the starting topology|          
|     |              | ml                 |    maximum likelihood|                  
|     |              | mp                 |    maximum parsimony|                   
|     |              | fixed-ml-jc        |    fixed maximum likelihood (JC)|       
|     |              | fixed-ml-gtr       |    fixed maximum likelihood (GTR)|      
|     |              | fixed-mp           |    fixed maximum parsimony|             
|     |              | random             |    random generated tree|               
|     |              | user               |    fixed user defined (requires -u argument)|
|  -u,| --utree      | _tree_file_             |    sets a user tree|                    
|     | --force      |                     |    force output overriding|             



| Cand|idate models:|                                                           
|  -a,| --asc-bias algorithm[:values] |    includes ascertainment bias correction|
|     |                               |      check modeltest manual for more information|
|     |            lewis              |    Lewis (2001)|                        
|     |            felsenstein        |    Felsenstein|                         
|     |                               |      requires number of invariant sites|
|     |            stamatakis         |    Leaché et al. (2015)|                
|     |                               |      requires invariant sites composition|
|  -f,| --frequencies [ef]            |    sets the candidate models frequencies|
|     |                               |    e: estimated - maximum likelihood (DNA) / empirical (AA)|
|     |                               |    f: fixed - equal (DNA) / model defined (AA)|
|  -h,| --model-het [uigf]            |    sets the candidate models rate heterogeneity|
|     |                               |    u: uniform|                          
|     |                               |    i: proportion of invariant sites (+I)|
|     |                               |    g: discrite Gamma rate categories (+G)|
|     |                               |    f: both +I and +G (+I+G)|            
|  -m,| --models list                 |    sets the candidate model matrices separated by commas|
|     |                               |    dna: JC HKY TrN TPM1 TPM2 TPM3|      
|     |                               |         TIM1 TIM2 TIM3 TVM GTR|         
|     |                               |    protein: DAYHOFF LG DCMUT JTT MTREV WAG RTREV CPREV|
|     |                               |             VT BLOSUM62 MTMAM MTART MTZOA PMB HIBV HIVW|
|     |                               |             JTTDCMUT FLU SMTREV|        
|  -s,| --schemes [3|5|7|11|203]      |    sets the number of predefined DNA substitution schemes evaluated|
|     |                               |    3:   JC/F81, K80/HKY, SYM/GTR|       
|     |                               |    5:   + TrNef/TrN, TPM1/TPM1uf|       
|     |                               |    7:   + TIM1ef/TIM1, TVMef/TVM|       
|     |                               |    11:  + TPM2/TPM2uf, TPM3/TPM3uf, TIM2ef/TIM2, TIM3ef/TIM3|
|     |                               |    203: All possible GTR submatrices|   
|  -T,| --template [tool]             |    sets candidate models according to a specified tool|
|     |            raxml              |    RAxML (DNA 3 schemes / AA full search)|
|     |            phyml              |    PhyML (DNA full search / 14 AA matrices)|
|     |            mrbayes            |    MrBayes (DNA 3 schemes / 8 AA matrices)|
|     |            paup               |    PAUP* (DNA full search / AA full search)|