
***
The following wiki contains tutorials for several analysis steps in the corresponding manuscript. It could be run under the MacOS/Linux system and  requires simple bash commands.   

## snRNA-seq data processing

This block describes the processing of a tumor sample snRNA-seq data to demonstrate the detection of subclones and their properties. The R code could be run on the following test dataset, but it is suitable for each tumor case in the full cohort data available under EGA submission. Please take into account that all details for the R envirnoment listing required packages as well as their versions are provided here.    

 
In order to start the analysis path to result folder as well as main source code of this repo would be required.Below are the first steps to assign the environment:

```
export ONCO_AB_RESDIR=/Path/to/result/dir
export SRC=/Path/to/gitRepoCode
```

Futher, target sample details should be provided as well:

```
# sample id
SID=MB89
# path to input snRNA-seq data in 10x format
RNADIR=MB89_RNA
# path to target annotation
ANN=MB89.CNV_blocks_ann.txt
```
First step of the analysis is general processing of the snRNA-seq data to annotate the input gene expression matrix and prepare for the CNV calling. Additional existing annoitation could be also used for it, as we will follow in our example test run. This analysis is launched via corresponding R script: 

```
cd $ONCO_AB_RESDIR
Rscript $SRC/snRNAseq/processSnRNAseq.R $SID $RNADIR $ANN
```
Result of this script run is a set of files inlcuding visualization plot PDFs ( UMAPs ), text output (DEG, input for Infercnv) and combined RDS object.

Next step is to classify the cells in assoication to particular annoitation - medulloblastoma G34 specific single cell proprties : A (proliferation), B (progenitor-like activity) and C (differentation). It is launched via following command: 
```
Rscript $SRC/snRNAseq/runGsvaPerCell.R ${SID}_obj.RDS
```
Result output includes text output per cell as well as UMAP visualizing these results. 

Finally, per cell CNV calling with InferCNV is launched on the corresponding sample via specific wrapper R command. For this purpose custom configuration file is required. Main required InferCnv wrapper options could be provided in the configuration file.  Typical format of the file is the following:
```
default:
    resName : "MB183_sub_clusters_n3"
    countsFile : "MB183_sub_raw_counts.txt.gz"
    annFile : "MB183_sub_cnv_ann.txt"
    cutOff : 0.1
    refGroups : "Normal"
    numClusters : 3
```
All options could be checked from the source code. The main required input are the result name, input counts matrix, annotation to assign non-tumor cells (named via refGroups param). Additional option shown in this example are also number of clusters cut limit and cut-off.

The launched command looks like this:
```
Rscript $SRC/snRNAseq/runInferCNV_perSample.R ${SID}_RNA_config.txt
```
Take into account that this run could take up to 10 min. After the command is finished in the corresponding result folder with name assigned in configuration all InferCnv results will be located. 



 


