After MitoCap and its dependencies are install and everything has been configured following Tutorial 1, the "Mitocap-pipeline-script.R" can be used, which comes set up with the functions pre-filled (and SnakeMake in the future to manage job submissions) or create your own pipeline by selecting different combinations of functions (see Tutorial 3 for the advanced usage). 

1) For the quick-start R script, you first need to follow Tutorial 1 in setting up your working directory and configuration files. Initially, you should have the following files before you begin: 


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


2) Once everything is ready, you can run the pipeline with the command line "Rscript" function after activating the MitoCap anaconda environment, which is especially necessary for cluster environments that lack a GUI. This command can be placed in a job script along with the MitoCap anaconda environment activation. 

```bash

conda activate MitoCap

Rscript MitoCap-mitoGenome-pipeline.R
```

Alternatively, you can open "Run_PhyloCap_Pipeline.R" and run the R script function-by-function in your favorite R IDE (e.g. stock R, RStudio). MitoCap will usually function well on a decently powered laptop (4 CPU cores with 4 GB memory; ~25 minutes a sample) and can be sped up using a workstation or cluster. 


3) Snake make pipeline with job management coming soon. 


4) The results you should expect are as follows: 

MitoCap will first create a "reference" directory that contains some modified versions of the provided reference and annotation files. Once the reference is set up, the "draftContigs" directory will be populated with the first iteration of the mitochondrial genomes assembled from the pipeline. If only a seed is provided, "draftContigs" will be the only folder created. The following will be generated from these first steps: 

```
     /Project_Name
      ├──  /reference ***
      │       ├── referenceTable.txt
      │       ├── refGenome.fa
      │       └── refMarkers.fa
      ├──  /draftContigs ***
      │       ├── Spinomantis_elegans_CRH111.fa
      │       └── Boophis_burgeri_CRH0481.fa
      ├──  /processed-reads
      ├── Mantella.fa
      ├── Mantella.gff
      ├── MitoCap-pipeline-script.R
      └── configuration-file.R

*** New files
```

If the annotation and alignment pipelines are selected in the configuration file, then the following files should be present when the whole pipeline is finished: 

```
     /Project_Name
      ├──  /MitoGenomes ***
      │       ├── /alignments[trimmed and untrimmed alignments of whole mitochondrial genomes]
      │       ├── /annotations[annotation tables for each sample's mitochondrial genomes]
      │       └── /sample-genomes [finished mitochondrial genomes for each sample]
      ├──  /Alignments ***
      │       ├── trimmed-alignments_trimming-summary.csv [summary for each alignment]
      │       ├── trimmed_alignments.log [log file]
      │       ├── /untrimmed-alignments
      │       ├── /trimmed-alignments
      │       └── /unaligned-markers
      ├──  /Annotations ***
      │       ├── /sample-contigs [refined contigs to include those only with mitochondrial data]
      │       ├── /sample-markers [parsed out individual mitochondrial markers for each sample]
      │       └── /sample-summary [annotation summary for each sample]
      ├──  /reference
      │       ├── referenceTable.txt
      │       ├── refGenome.fa
      │       └── refMarkers.fa
      ├──  /draftContigs
      │       ├── Spinomantis_elegans_CRH111.fa
      │       └── Boophis_burgeri_CRH0481.fa
      ├──  /processed-reads
      ├── Mantella.fa
      ├── Mantella.gff
      ├── MitoCap-pipeline-script.R
      └── configuration-file.R

*** New files
```

When the annotation and alignment pipeline is completed properly, the important final files to use for analyses are in the "MitoGenomes" folder. Here, you will find the mitochondrial genome alignments of samples, which are the individual marker alignments concatenated together (because rearrangements would make it not possible to have 1:1 alignments). There may be some information loss from unalignable regions or samples discarded for being too short. The "sample-genomes" folder contains the refined and best mitochondrial genome reference for each sample, after processing and ensuring any fragments are joined together (with Ns). These can be submitted to GenBank alongside the features tables in the "annotations" folder. 