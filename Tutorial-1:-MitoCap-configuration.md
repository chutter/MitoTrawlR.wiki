
This tutorial will guide you through setting up the configuration file and running the MitoCap pipeline to assemble mitochondrial genomes from processed reads. MitoCap uses a configuration file for the user to set the parameters and the pipeline script that automatically runs the major functions of the pipeline, which can be run from the command line with the Rscript command. Alternatively, the functions can be run on their own in a normal R environment if you would like to construct your own pipeline or if only a few functions are needed. 

## Create configuration file

The configuration file is quite simple for MitoCap to function properly, where the following settings can be modified and customized to run the entire pipeline in a single command. An example file is included in the setup-configuration_files from the main branch ("configuration-file.R"), and can be edited to your projects specifications. 

INSERT PARAMETERS



## Setting up processed reads

Processed reads (adaptor contamination, merge paired end reads, etc) should be used instead of the raw reads. Raw reads can be processed yourself, through another pipeline, or the the PhyloCap R package https://github.com/chutter/PhyloCap

The processed reads need to be stored in a single directory, where the sub-directories are named for the sample name. 

The beginning directory structure should be: 

```
     /Project_Name
      ├──  /processed-reads
      │       ├── Spinomantis_elegans_CRH111_READ1.fastq.gz
      │       ├── Spinomantis_elegans_CRH111_READ2.fastq.gz
      │       ├── Spinomantis_elegans_CRH111_READ3.fastq.gz
      │       ├── Boophis_burgeri_CRH0481_READ1.fastq.gz
      │       ├── Boophis_burgeri_CRH0481_READ2.fastq.gz
      │       └── Boophis_burgeri_CRH0481_READ3.fastq.gz
      ├── MitoCap-pipeline-script.R
      └── configuration-file.R
```


Next, the reads can be named in several different ways, as long as the paired-end and merged reads are indicated in the most common ways:

1) paired-read 1: READ1, R1, _1_, READ-1, R-1
2) paired-read 2: READ2, R2, _2_, READ-2, R-2
3) merged/singleton reads: READ3, R3, _3_, READ-3, R-3, MERGE, MERGED, SINGLETONS, singletons, SINGLETON, singleton

*** NOTE: It is important that the read indicators above are not also used within a sample name, such as a museum voucher. 


## Directory structure






