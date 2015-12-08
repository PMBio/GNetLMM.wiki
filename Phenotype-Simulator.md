# Phenotype Simulator

Our software package also includes the eQTL simulator we have used for the power simulations in our paper. 
In a nutshell, each gene is simulated as a linear function of all causal genes, the _cis_ SNP, noise and hidden
confounding factors. For more information, we refer to the supplement of our paper.


The simulator has a command line interface that is easily accessible:

    ./GNetLMM_simPheno --bfile bfile --pfile pfile

where
* _bfile_ is the basename of of the binary bed file (bfile.bed,bfile.bim,bfile.fam are required).
* _pfile_ is the basename of the phenotype file that is generated.The file _pfile_.matrix contains the gene expression values: each gene is saved in a row and each sample in a column. The file _pfile_.rows contains meta-information over the genes, _pfile_.cols meta-information over the samples. The file _pfile_.conf saves the hidden confounding factors, _pfile_.Aconf the mapping between the confounding factors and the genes, and _pfile_.Agene the gene-gene network, where _A[i,j]=1_ if gene _j_ causes gene _i_.

By changing the following parameters different genetic architectures can be simulated and, in particular, the power experiments of our paper can be reproduced.


| Option                  | Default       | Datatype | Explanation |
| ------------------------ |:-------------:|:--------:| --------|
| _--seed_       | 0 | int | seed for random number generator |
| _--networkDesign_ | sparse | string | can either be _star_ or _sparse_ |
| _--T_    | 100 | int | number of simulated genes |
| _--varSnp_ | 0.1 | float |   variance explained by the causal _cis_ marker |
| _--varNetwork_  | 0.8 | int |   variance jointly explained by the gene-gene and gene-confounder network |
| _--alpha_ | 1.0 | float | ratio between variance explained by the gene-gene network and the gene-confounder network |
| _--nConfounder_ | 3| int  | number of confounders |
| _--confPerGene_ | 1 | float | expected number of confounder per gene |
| _--expN_ | 5 | float | expected number of in- and out-going edges |
