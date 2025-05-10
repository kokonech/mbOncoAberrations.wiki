
***
The following wiki contains tutorials for several analysis steps in the corresponding [manuscript](https://www.biorxiv.org/content/10.1101/2024.02.09.579690v1.full). It could be run under the Linux/MacOS system and requires bash environment. If case of any questions/problems/comments, create a github issue or contact the repo owners directly. 

## Test input data

Main folder with all shared data and results per sample (seurat_clusters, CNV blocks) for our study is located [here](https://drive.google.com/drive/folders/1DO1bMfRq7W6nPWBR9axlh8csKtQH9JgZ?usp=drive_link).

To demonstrate how the subclone identificaton was performed from 10X single nuclei multi-omics data we prepared example test data set for a medulloblastoma Group 3/4 MYCN tumor case including both snRNA-seq and snATAC-seq data as well as cells annotation to extract. All the materials for test run are available [here](https://drive.google.com/drive/folders/1PIyJWCLYVd9D0dsB8EVTpbdiGiJrmjAJ?usp=drive_link)

In order to start the tutorial please download this full folder and use it as a main work directory. 

Also, we share the test results as well as details about R environment [here](https://drive.google.com/drive/folders/1o0ki46gV56BhKsaXLShu_6eAkwoBsYVa?usp=drive_link). This might be useful resource to check R packages versions and expected results.


## snRNA-seq data processing

This block describes the processing of a tumor sample snRNA-seq data to demonstrate the detection of subclones and their properties. The provided code could be run on the corresponding test dataset, but it is suitable for each tumor case in the full cohort data available under EGA submission ID GSE253557.  _Note: Publicly avialable shared data has old output format from CellRanger, thus the file input with **genes.tsv.gz** should be renamed into **features.tsv.gz** for support of latest version of Seurat._ Also the subclone annotation per sample is avaialble [here](https://drive.google.com/drive/folders/1CzBOPGT5_oeOX3dkhCX1iDp4dZuZYzUt?usp=drive_link). 


Please take into account that all details for the test R environment listing required packages as well as their versions provided [here](https://drive.google.com/file/d/1Fl447EAJB9jYlB6mj2w8fCcxUQJZMNP3/view?usp=drive_link).    

 
In order to start the analysis path to result folder as well as main source code of this repo would be required. Below are the first steps to assign the environment:

```
# main work directory
export ONCO_AB_RESDIR=/Path/to/result/dir
# path to the repo source code
export SRC=/Path/to/gitRepoCode
```

Futher, target sample details should be provided as well:

```
# sample id
SID=MB183_sub
# path to input snRNA-seq data in 10x format
RNADIR=MB183_RNA_data
# path to target annotation
ANN=MB183.CNV_blocks_ann.subsample.txt
```
First step of the analysis is general processing of the snRNA-seq data to annotate the input gene expression matrix and prepare for the CNV calling. Additional existing annoitation could be also used for it to pre-select the cells, as we will follow in our example test run. The annotation file contains a subset of cells and subclones that were identified from our initial analysis. The procedure is launched via corresponding R script: 

```
cd $ONCO_AB_RESDIR
Rscript $SRC/snRNAseq/processSnRNAseq.R $SID $RNADIR $ANN
```
Result of this script run is a set of files inlcuding visualization plot PDFs ( UMAPs ), text output (DEG, input for Infercnv) and combined RDS object. In general it repeats standard Seurat analysis steps (normalization, clustering, DEG calling), however some specfic unique options are also included, e.g. output annoitation and raw counts matrix in format for InferCNV. 

Next step is to classify the cells in assoication to particular annotation - medulloblastoma G34 specific single cell proprties : A (proliferation), B (progenitor-like activity) and C (differentation). It is launched via following command: 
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
    numClusters : 2
```
All options could be checked from the source code. The main required input are the result name, input counts matrix, annotation to assign non-tumor cells (named via refGroups param). Additional option shown in this example are also number of clusters cut limit and cut-off.

The launched command looks like this:
```
Rscript $SRC/snRNAseq/runInferCNV_perSample.R ${SID}_RNA.infercnv_config.txt
```
Take into account that this run could take up to 10 min. After the command is finished in the corresponding result folder with name assigned in configuration all InferCnv results will be located. 


## snATAC-seq data processing
 
Update 09.05.2025 : this analysis part is now also available as a bioinformatics tool, check [atacInferCnv github repo](https://github.com/kokonech/atacInferCnv)  for details  

This block describes the processing of a tumor sample snATAC-seq data.  Similar to snRNA-seq the R code could be run on the test dataset, but it is suitable for each tumor case in the full cohort data available under EGA submission ID GSE253573, while subclone annotation per sample can be downloaded from [here](https://drive.google.com/drive/folders/1ZoZpnpftHjJxuZeDDGuAPWwpLqPBk0zV?usp=drive_link). Test R environment could be checked [here](https://drive.google.com/file/d/1Fl447EAJB9jYlB6mj2w8fCcxUQJZMNP3/view?usp=drive_link). 

Similar to snRNA-seq, the analysis of snATAC-seq data requires a set of system variables. Below are the first steps to assign the environment:

```
# envirnoment
export ONCO_AB_RESDIR=/Path/to/result/dir
export SRC=/Path/to/gitRepoCode
# sample id
SID=MB183_ATAC
# path to input snATAC-seq data in 10x format
ATACDIR=MB183_ATAC_data
ATACANN=MB183_ATAC.CNV_blocks_ann.txt
```

Main processing is launched via the following command:
```
cd $ONCO_AB_RESDIR
Rscript $SRC/snATACseq/processAtacTumorSampleSV4.R $SID $ATACDIR $ATACANN 
```
It performs QC filtering, normalization and clustering of the corresponding data, as well as saving the results (UMAP figures and output matrices). The provided annotation is not required, but can be used already to provide the corresponding subclone assignments as we show in this example. Note that this code requires up to 10 min of run time and up to 4 GB RAM.

In our ATAC example we use large amount of cells (~8K). It might be useful to perform meta-cells formation to improve the visualization of CNV result as well as decrease the running time. For this custom script could be used that allows to perform:
```
Rscript $SRC/util/metacells_extract.R $SID ${SID}_obj.RDS $ATACANN
```
It goes through annotation using specific target column and merges the cells into blocks of n=5 cells as meta-cells, aftewards the output are meta-cells counts table and annotations in assignment. By default it expects "seurat_cluster" in loaded R object to merge cells into meta-cells within clusters, but custom annotation can be provided via corresponding option. 

Finally, we perform CNV calling on the meta-cells. For this purpose custom reference is prepared: 
```
default:
    resName : "MB183_ATAC_clusters_n3"
    countsFile : "MB183_ATAC_raw_matrix_metacells.txt.gz"
    annFile : "MB183_ATAC_annotation_metacells.tsv"
    customRef : "MB183_ATAC_ATAC_cnv_ref.txt"
    cutOff : 0.25
    refGroups : "Normal"
    numClusters : 3
```
Note that for snATAC-seq data custom reference is required to provide coordinates of the signals while standard gene reference won't be suitable. This required annotation was already generated via previous R script and included into configuration under the block customRef. Also, cutOff should be increased since merged meta-cells have stronger signal / expression. All other options reflect snRNA-seq analysis.

Finally the following command is launched:
```
Rscript $SRC/snRNAseq/runInferCNV_perSample.R ${SID}.infercnv_config.txt
```
It runs up to 20 min. The full result will include all infercnv.pdf showing the subclone formation and split MYCN signal. 

## Meta-cells usage verification 

Meta-cells approach that we applied in [our study](https://www.biorxiv.org/content/10.1101/2024.02.09.579690v1.full) is quite beneficial since it improves the visual inspection and also decreases memory/run time for the CNV calling. However it might have certain biases for selection of target merging since it's typically based on the usage of specific annotation e.g. cells clustering. In order to measure the correctness of this method there are two possible approaches. Note that both are strongly dependent on locations were computed results from previous steps (Seurat/Signac analysis, InferCnv calling) are already stored.  

First, the purity between subclones derived from CNV calling and clustering can be estimated. Here's the code how we performed this comparison in our study on a subset of cases (n=6):
```
Rscript $SRC/snRNAseq/compareCnvToSeuratClustering.R
```

Further, visual inspection could be also helpful to see how the subclones lie on cells. For this purpose we have used the following code to load the clusters derived with InferCnv to annoitation and perform visualization via Seurat:
```
Rscript $SRC/snRNAseq/plotInferCnvClusteringUmap.R $SID
```

These tests could be applied both on snRNA-seq and snATAC-seq accordingly. We share full results per sample for subclone annoitation for our study [here](https://drive.google.com/drive/folders/1f2Tb_yYUz-RY-G2FKMWUEf2KVeMEz0AT?usp=sharing).

















