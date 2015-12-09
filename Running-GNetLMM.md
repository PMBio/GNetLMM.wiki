# Running GNetLMM

We start running GNet-LMM by running an initial association scan using a standard linear mixed model. This can be done my running the following script:

    ./../GNetLMM/bin/gNetLMM_analyse --initial_scan --bfile $BFILE --pfile $PFILE --cfile $CFILE.cov --assoc0file $ASSOC0FILE.startSnp_$i --startSnpIdx $i --nSnps 10000 