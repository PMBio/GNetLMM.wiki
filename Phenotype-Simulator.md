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
