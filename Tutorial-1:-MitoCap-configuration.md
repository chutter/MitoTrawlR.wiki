
This tutorial will guide you through setting up the configuration file and running the MitoCap pipeline to assemble mitochondrial genomes from processed reads. MitoCap uses a configuration file for the user to set the parameters and the pipeline script that automatically runs the major functions of the pipeline, which can be run from the command line with the Rscript command. Alternatively, the functions can be run on their own in a normal R environment if you would like to construct your own pipeline or if only a few functions are needed. 

## Create configuration file

The configuration file is needed for MitoCap to function properly, where the following settings can be modified and customized to run the entire pipeline in a single command. An example file is included in the setup-configuration_files from the main branch ("configuration-file.R") with the default settings already applied and should work well as-is in most cases. Otherwise, other preferences can be modified to your projects specifications. 


The most important parameters to set in the configuration file are the files paths and directories as well as the program paths. 

```r

#Directories and input files
#########################
# *** Full paths should be used whenever possible
#The main working directory
working.directory = "/project/directory"
#The name for the processed reads folder
read.directory = "processed-reads"
#The name for the dataset
dataset.name = "dataset-name"

#Reference configuration
#########################
#Provide a fasta file to a single sequence for the mitochondrial genome
reference.fasta = "Mus_mus.fa"
#provide a table or GFF file annotating the features (genes, tRNAs, etc) for reference.fasta
#GFF file can be downloaded directly from GenBank
annotation.file = "Mus_mus.gff"
#Only GFF available for now
annotation.type = "gff"

#Global settings
#########################
#number of threads
threads = 8
#Amount of memory to allocate in GB
memory = 16
#Whether to overwrite previous runs
overwrite = FALSE
#Print verbose output for each function set to FALSE
quiet = TRUE


```


## Setting up processed reads

Processed reads (reads with adaptor contamination removed, merge paired end reads, etc) should be used instead of the raw reads. Raw reads can be processed yourself, through another pipeline, or the the PhyloCap R package https://github.com/chutter/PhyloCap using workflow-1_preprocess-assembly, setting de novo assembly to FALSE for this workflow. 

The processed reads need to be stored in a single directory, where the sub-directories are named for the sample name. 

The beginning directory structure should be: 

```
     /Project_Name
      ├──  /processed-reads
      │       ├── /Spinomantis_elegans_CRH111
      │            ├── Spinomantis_elegans_CRH111_READ1.fastq.gz
      │            ├── Spinomantis_elegans_CRH111_READ2.fastq.gz
      │            └── Spinomantis_elegans_CRH111_READ3.fastq.gz
      │       └── /Boophis_burgeri_CRH0481
      │            ├── Boophis_burgeri_CRH0481_READ1.fastq.gz
      │            ├── Boophis_burgeri_CRH0481_READ2.fastq.gz
      │            └── Boophis_burgeri_CRH0481_READ3.fastq.gz
      ├── MitoCap-pipeline-script.R
      └── configuration-file.R
```


Next, the reads can be named in several different ways, as long as the paired-end and merged reads are indicated in the most common ways:

1) paired-read 1: READ1, R1, READ-1, R-1
2) paired-read 2: READ2, R2, READ-2, R-2
3) merged/singleton reads: READ3, R3, READ-3, R-3, MERGE, MERGED, SINGLETONS, singletons, SINGLETON, singleton

*** NOTE: It is important that the read indicators above are not also used within a sample name, such as a museum voucher. READ1, READ2, READ3 are the default and easiest to work with. 


## Mitochondrial reference and annotation

MitoCap requires a reference to extract mitochondrial genome reads from the processed reads. Generally, MitoCap will work well with divergent references, so for example one single frog mitochondrial genome would work for all of frogs. More specific references can be used for smaller clade studies, as this can help in cases where there are not many mitochondrial reads sequenced as by-catch. MitoCap can utilize two different reference types: 

1) Annotated mitochondrial genome: A complete mitochondrial contig with an associated annotation file in the GFF format, which can be downloaded directly from GenBank (format: gff3). 

2) Mitochondrial fragment: any mitochondrial fragment from barcode markers (16S, CO1) can be used as a starting seed where full mitochondrial genomes can be built from this starting fragment. This is useful for when no annotation or mitochondrial genomes are available. However, the disadvantage here is that no annotation information is available and thus the genomes will not be annotated. Even a divergent reference may be better than no reference. 


The annotation file included with 1) above should be a GFF file and a fasta file downloaded from GenBank. Alternatively, a table can be created that contains the relevant annotation information. In addition, the GenBank file format is supported and can be downloaded from GenBank by finding a mitochondrial genome and downloading the full GenBank file, which includes the sequence data. This method is the least reliable as GenBank has no standard format for mitochondrial genomes, where some may contain the correct annotations and others may not label the features at all. This method is not recommended. 


 To download the GFF and fasta files, find your mitochondrial genome on GenBank and click "Send to" in the top right, click "Complete Record" radio button and under the "Format" dropdown menu download the GFF3 format and then the fasta format files (with the "Create File" button). When downloaded, rename to "sample-name.fa" for the fasta file and "sample-name.gff" for the GFF3 file. 


The directory structure prior to running the pipeline should be: 

```
     /Project_Name
      ├──  /processed-reads
      │       ├── /Spinomantis_elegans_CRH111
      │            ├── Spinomantis_elegans_CRH111_READ1.fastq.gz
      │            ├── Spinomantis_elegans_CRH111_READ2.fastq.gz
      │            └── Spinomantis_elegans_CRH111_READ3.fastq.gz
      │       └── /Boophis_burgeri_CRH0481
      │            ├── Boophis_burgeri_CRH0481_READ1.fastq.gz
      │            ├── Boophis_burgeri_CRH0481_READ2.fastq.gz
      │            └── Boophis_burgeri_CRH0481_READ3.fastq.gz
      ├── Mantella.fa
      ├── Mantella.gff
      ├── MitoCap-pipeline-script.R
      └── configuration-file.R
```


Finally, configuration should be complete and you can continue on to the next tutorial for running the pipeline and the outputs you expect. 


