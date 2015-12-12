# Postprocessing

## Concatenating Files

## Merging Association Results

## Plotting Power
Finally, we plot the power of GNetLMM vs a vanilla LMM:

    ./GNetLMM/bin/gNetLMM_postprocess --plot_power --assocfile assocfile --assoc0file assoc0file  --plotfile plotfile --pfile pfile --bfile bfile --window window

* _assocfile_ is the basename of the GNet-LMM resultsfile.
* _assoc0file_ is the basename of the LMM resultsfile.
* _plotfile_ is the filename of the power plot.
* _bfile_ is the basename of the bed file.
* _pfile_ is the basename of the phenotype matrix.
* _window_ determines the minimal distance between the SNP and the gene to call the association a _trans_ association.
