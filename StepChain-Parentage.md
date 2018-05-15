## StepChain parentage problem:

Since files generated in different step in StepChain can be merged asynchronously it is hard to determine the parentage of between merged files. 
i.e. First step generates GENSIM files and second step takes that GENSIM and create DIGI, GENSIM files from step 1 will be the input file for merge job and files from DIGI will be a separate merge job. Those merge job happens asynchronously. So there is no direct parentage recorded between 2 merges jobs. To solve this parentage problem

1. Parentage between 2 dataset has to be defined (recorded in DBS)
2. We can look at the lumi information from files in these two datasets and determine the parentage relation between files.

### validation of parentage
