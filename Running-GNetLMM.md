# Running GNetLMM

We start running GNet-LMM by running an initial association scan using a standard linear mixed model. This can be done my running the following script:

    ./GNetLMM/bin/gNetLMM_analyse --initial_scan --bfile bfile --pfile pfile --cfile cfile --assoc0file assoc0file --ffile ffile --startSnpIdx startSnpIdx --nSnps nSnps --memory_efficient

where
* _bfile_ is the base filename of the binary bed file (required).
* _cfile_ is the base filename of the covariance matrix file (required).
* _pfile_ is the base filename of the phenotype matrix file (required).
* _ffile_ is the filename of the covariates file (not required).
* _assoc0file_ is the filename to which the results are written out (required).
* _startSnpIdx_ (default: 0) is the index of the first SNP to be analyzed
* _nSnps_ (default: np.inf/ all) is the number of SNPs to be analyzed.
* _memory_efficient_  If used, phenotypes are processed sequentially. While this reduces the memory burden if the number of analysed genes is large, it comes at an increased runtime (default: False).
