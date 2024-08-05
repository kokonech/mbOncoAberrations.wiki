
***
The following wiki contains tutorials for several analysis steps in the corresponding manuscript. It could be run under the MacOS/Linux system and  requires simple bash commands.   

## snRNA-seq data processing

This block describes the processing of a tumor sample snRNA-seq data to demonstrate the detection of subclones and their properties. The R code is could be run on the following test dataset, but it is suitable for the full cohort data is available under EGA submission. Please take into account that all details for the R envirnoment listing required packages as well as their versions.   

In order to create and enter the folder for the analysis of the data it would be required. 
Below are first steps to assign the environment:

```
export ONCO_AB_RESDIR=/Path/to/result/dir
export SRC=/Path/to/gitRepoCode
```

Futher, target sample details are provided:

```
# sample id
SID=MB89
# path to input snRNA-seq data in 10x format
RNADIR=MB89_RNA
# path to target annotation
ANN=MB89.CNV_blocks_ann.txt
```
First step of the analysis is general processing of the snRNA-seq data to annotate the input gene expression matrix and prepare for the CNV calling. Additional existing annoitation could be also used for it, as we will follow these steps. It is run via this corresponding R script: 

```
Rscript $SRC/snRNAseq/processSnRNAseq.R $SID $RNADIR $ANN
```



