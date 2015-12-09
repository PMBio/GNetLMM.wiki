# Preprocessing

Before getting started, we have to compute the sample-to-sample genetic covariance matrix:

     ./gNetLMM_preprocess --compute_covariance --plink_path plink_path  --bfile bfile  --cfile cfile

where
* _plink_path_ (default: plink) is a pointer to the [plink software](https://www.cog-genomics.org/plink2) (Version 1.9 or greater must be installed). If not set, a python covariance reader is employed. We strongly recommend using the plink reader for large datasets.
* _bfile_ is the base name of of the binary bed file (_bfile_.bed,_bfile_.bim,_bfile_.fam are required).
* _cfile_ is the base name of the output file. The relatedness matrix will be written to _cfile_.cov while the identifiers of the individuals are written to the file _cfile_.cov.id. 

We use the realized relationship matrix (RRM) as genetic covariance matrix.
