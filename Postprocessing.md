# Postprocessing

## Concatenating Files
If the association updates have been computed blockwise, we have to merge the partial results to one file:

    ./GNetLMM/bin/gNetLMM_postprocess --concatenate --infiles infiles --outfile outfile

* _infiles_ is a unique prefix describing the results files *infiles*.startTrait_*.csv from the previous step. 
* _outfile_.csv is the filename of the merged results.


## Merging Association Results
Finally, we merge the results from the initial association scan with the updated assocations:

    ./GNetLMM/bin/gNetLMM_postprocess --merge_assoc --assoc0file $ASSOC0FILE --assocfile $ASSOCFILE

* _assoc0file_ is the basename of the initial association scan.
* _assocfile_ is the basename of the updated association scan. The updates p-values are assumed to be saved in _assocfile_.csv for the method to be working. P-values are saved in _assocfile_.pv.matrix, SNP weights in _assocfile_.beta.matrix.

## Plotting Power
Finally, we plot the power of GNetLMM versus a vanilla LMM:

    ./GNetLMM/bin/gNetLMM_postprocess --plot_power --assocfile assocfile --assoc0file assoc0file  --plotfile plotfile --pfile pfile --bfile bfile --window window

* _assocfile_ is the basename of the GNet-LMM resultsfile.
* _assoc0file_ is the basename of the LMM resultsfile.
* _plotfile_ is the filename of the power plot.
* _bfile_ is the basename of the bed file.
* _pfile_ is the basename of the phenotype matrix. This method does only work for simulated phenotypes as it plots the false positive rate vs. the true positive rate. The true underlying gene-gene network must be deposited in _pfile_.Agene.
* _window_ determines the minimal distance between the SNP and the gene to call the association a _trans_ association.
