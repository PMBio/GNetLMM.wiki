# Running GNetLMM

## Initial Association Scan
We start running GNet-LMM by running an initial association scan using a standard linear mixed model. This can be done my running the following script:

    ./GNetLMM/bin/gNetLMM_analyse --initial_scan --bfile bfile --pfile pfile --cfile cfile --assoc0file assoc0file --ffile ffile --startSnpIdx startSnpIdx --nSnps nSnps --memory_efficient

where
* _bfile_ is the base filename of the binary bed file. See [plink](http://pngu.mgh.harvard.edu/~purcell/plink/) for a detailed description of the file format.
* _pfile_ is the base filename of the phenotype matrix file. Expression values are saved in _pfile_.matrix. Each row corresponds to one gene, each column to one sample. Row informations are saved in _pfile_.rows and column informations in _pfile_.cols. Row and column files must have a header describing the information, while the expression matrix does not have a header. The row file must contain the information _gene_start_, _gene_end_, _gene_chrom_ and _gene_ids_.
Note that the first time the phenotype file is loaded, an index file _pfile_.cache.npy is created allowing faster access later on. The samples in _pfile_ and _bfile_ must have the same ordering in order for the software to work.
* _cfile_ is the filename of the covariance matrix file. The scripts assumes a textfile in which the fields are separated by any whitespace. The entry in row _i_, column _j_ represents the genetic similarity between sample _i_ and sample _j_. Samples must have the same ordering as in the phenotype file.
* _ffile_ is the filename of the covariates file. Each columns corresponds to one fixed effect. Note that no offset is automatically added.
* _assoc0file_ is the base filename to which the results are written out. The file _assoc0file_.pv.matrix contains the p-values, the file _assoc0file_.beta.matrix the SNP weights. Each row corresponds to one marker, each column to one gene.
* _startSnpIdx_ is the index of the first SNP to be analyzed (default: 0).
* _nSnps_ is the number of SNPs to be analyzed (default: all). If the number of SNPs is set, the suffix .startSnp_*startSnpIdx* is added to the base filename _assoc0file_.
* _memory_efficient_  If used, phenotypes are processed sequentially. While this reduces the memory burden if the number of analysed genes is large, it comes at an increased runtime (default: False).

If you feel unsure about the file formats, best is to run the [tutorial](https://github.com/PMBio/GNetLMM/wiki/Example-Usage) and have a look at the corresponding files.

Next, we merge the results obtained by the initial association scan

    ./GNetLMM/bin/gNetLMM_analyse --merge_assoc0_scan  --assoc0file assoc0file --nSnps nSnps --bfile bfile

* _assoc0file_ is the basename of the files to which the results are written out. The partial results from the previous step are stored in _assoc0file_.startSnp_\*.\*.matrix
* _nSnps_ is the number of SNPs analyzed in each partial file
* _bfile_ is the basename of the bed file. It is needed to get the total number of SNPs.

## Marginal gene-gene correlations
In the following step, we compute all gene-gene correlations

    ./GNetLMM/bin/gNetLMM_analyse --gene_corr  --pfile pfile --gfile gfile --startTraitIdx startTraitIdx --nTraits nTraits

* _pfile_ is the base filename of the phenotype matrix file. 
* _gfile_ is the base filename of the results file. Correlation coefficients are saved as *.corr.matrix, p-values as *.pv.matrix
* _startTraitIdx_ is the index of the first trait to be analyzed (default: 0).
* _nTraits_ is the number of traits to be analyzed (default: all). If the number of traits is set, the suffix .startTrait_*startTraitIdx* is added to the base filename of the resultsfile _gfile_.

Next, we merge the results obtained by the partial correlation scans

    ./GNetLMM/bin/gNetLMM_analyse --merge_corr  --pfile pfile --nTraits nTraits --gfile gfile

* _gfile_ is the basename of the files to which the results are written out. The partial results from the previous step are stored in _gfile_.startTrait_\*.\*.matrix
* _nTraits_ is the number of traits analyzed in each partial file.
* _pfile_ is the basename of the phenotype file. It is needed to get the total number of traits.

## Computing anchors
Subsequently, we compute which genes have a genetic anchor

    ./GNetLMM/bin/gNetLMM_analyse --compute_anchors  --bfile bfile --pfile pfile --assoc0file assoc0file --anchorfile anchorfile --anchor_thresh=anchor_thresh --cis  --window=window 

* _bfile_ is the basename of the bed file, needed for SNP annotations.
* _pfile_ is the basename of the phenotype matrix, needed for gene annotations.
* _assoc0file_ is the basename of the initial association results file
* _anchorfile_ is the results filename (tab-delimited format) having the following columns: gene_ids, snp_ids, gene index, snp index and p-value.
* _anchor_thresh_ is the p-value threshold used for calling an anchor association. We recommend using a stringent threshold, i. e. genome-wide significance.
* if _cis_ is chosen, only SNPs in close proximity to the gene can be anchors. If _trans_ is selected, the genetic anchor need not to be physically linked to the gene. We recommend taking _cis_ anchors only, since they are easier to interpret and reduce the burden of multiple hypothesis testing.
* if _cis_ anchors are chosen, SNPs that lie between _gene_start_-_window_  and _gene_end_+_window_ are potential anchors.

## Finding V-structures
Next, we are searching for genes that
a) have a causal effect on the gene we are interested in and 
b) are independent of the SNP variant we are testing


    ./GNetLMM/bin/gNetLMM_analyse --find_vstructures  --bfile bfile --pfile pfile --gfile gfile --anchorfile anchorfile --assoc0file assoc0file --vfile vfile --window=window --startTraitIdx startTraitIdx --nTraits nTraits --max_genes max_genes

* _bfile_ is the basename of the bed file.
* _pfile_ is the basename of the phenotype matrix.
* _gfile_ is the basename of the correlation file.
* _anchorfile_ is the filename in which the anchors are saved.
* _assoc0file_ is the basename of the initial association results file.
* _vfile_ is the filename for saving the vstructures. The results are saved in tab-delimited format: the first columns saves the focal gene, the second column the SNP anchors and the the third column the genes in the conditioning set.
* if the SNP lies between _gene_start_-_window_ and _gene_end_+_window_, the gene cannot be in the conditioning set of the marker.
* _startTraitIdx_ is the index of the first trait to be analyzed (default: 0).
* _nTraits_ is the number of traits to be analyzed (default: all). If the number of traits is set, the suffix .startTrait_*startTraitIdx* is added to the base filename of the resultsfile _vfile_.
* _corrThresh_ is the q-value threshold to call a gene-gene correlation significant (default: 0.01)
* _indThresh_ is the q-value threshold to call a gene-gene correlation not significant (default: 0.1)
* _max_genes_  can be used to set the maximum number of genes in the conditioning set (default: inf)

## Updating Associations
Next, we update the associations for which we found vstructures:


    ./GNetLMM/bin/gNetLMM_analyse --update_assoc  --bfile bfile --pfile pfile --cfile cfile --ffile file  --vfile vfile --assocfile assocfile --startTraitIdx startTraitIdx --nTraits nTrats

* _bfile_ is the basename of the bed file.
* _pfile_ is the basename of the phenotype matrix.
* _cfile_ is the filename of the covariance matrix file. 
* _ffile_ is the filename of the covariates file. Each columns corresponds to one fixed effect. Note that no offset is automatically added.
* _vfile_ is the filename for containing the vstructures. 
* _assocfile_ is the output filename. Results are saved in a tab-delimited format, the first column contains the gene index, the second column the snp index, the third column the p-value and the fourth column the SNP weight.
* _startTraitIdx_ is the index of the first trait to be analyzed (default: 0).
* _nTraits_ is the number of traits to be analyzed (default: all). If the number of traits is set, the suffix .startTrait_*startTraitIdx* is added to the base filename of the resultsfile _assocfile_.

One can also block the association by running the command

    ./GNetLMM/bin/gNetLMM_analyse --block_assoc  --bfile bfile --pfile pfile --cfile cfile --ffile file  --vfile vfile --assocfile assocfile --startTraitIdx startTraitIdx --nTraits nTrats

The arguments have the same specification as for _--update_assoc_, 
but the anchor gene is added as covariate to the model. The association between the SNP and the focal gene is thereby blocked by the anchor gene. If the snp - focal gene association is mediated by the anchor gene, conditioning on it will decrease the association strength.


