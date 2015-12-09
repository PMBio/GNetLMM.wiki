# Running GNetLMM

We start running GNet-LMM by running an initial association scan using a standard linear mixed model. This can be done my running the following script:

    ./GNetLMM/bin/gNetLMM_analyse --initial_scan --bfile bfile --pfile pfile --cfile cfile --assoc0file assoc0file --ffile ffile --startSnpIdx startSnpIdx --nSnps nSnps --memory_efficient

where
* _bfile_
* _cfile_
* _pfile_
* _assoc0file_
* _ffile_
* _startSnpIdx_
* _nSnps_
* _memory_efficient_: If used, phenotypes are processed sequentially. While this reduces the memory burden if the number of analysed genes is large, it comes at an increased runtime.
