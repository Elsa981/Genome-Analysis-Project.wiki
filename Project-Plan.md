# Project Plan

## Overveiw of the Project

### Introduction
This project aims to partially replicate the bioinformatic analysis performed in the scientific article “_Chromosome-level genome assembly of Niphotrichum japonicum provides new insight into heat stress response in mosses_” by Zhou et.al (2023). The article investigates the heat-resistant trait in the moss _N. japonicum_ with the aim of finding genes which are differentially expressed during heat stress conditions. 

### Goals
* Assemble chromosome 3 of _N. japonicum_ using Nanopore long reads and Illumina short reads 
* Annotate the chromosome assembly 
* Perform a differential expression analysis to find differentially expressed protein during heat-stress conditions. 

### Sample and data
The sample used in the scientific article consist of plant material from the moss N. japonicum, collected as wild gametophyte tissue. After the samples underwent heat-stress treatments, genomic DNA and RNA was extracted from each sample and sequenced.

The data used in the project, originating from the previously mentioned scientific article, consist of Nanopore long reads and Illumina short reads for chromosome 3, as well as Illumina RNA-seq data. 

_Table 1: Summery of all data and sample types used in the project_
| Data type | Sample type | tool |
|----------|-----------|----------|
| DNA-seq    | _N. japonicum_   | Nanopore   |
| DNA-seq   | _N. japonicum_   | Illumina   |
|RNA-seq | _N. japonicum_ |Illumina|

## Analysis and Softwares
There are seven main analysis steps in the workflow for this project, each of which is described below. 

### Step 1: Preprocessing
The first step in the workflow is to preprocess the reads; this includes trimming and quality check. The FastQC software is used to check the quality of the Illumina short reads before and after trimming. Trimmomatic will be used to trim the Illumina short reads as well as remove adaptors. For the Nanopore long reads Porechop will be used to remove adaptors and then Nanofilt is used for filtering and trimming.

### Step 2: Genome assembly
The second step in the workflow is to assemble the genome using Nanopore long reads. The Nanopore reads will be assembled using either Flye, Canu or Hifiasm, which all are genome assembler compatible with Nanopore long reads.

### Step 3: Polish Genome Assembly
The long read genome assembly is polished using the Illumina short reads. Pilon will be used to polish the genome assembly. To be able to run Pilon the Illumina reads must first be mapped to the long read assembly using BWA. 

### Step 4: Genome Masking
Genome masking is performed using the software RepeatMasker. This tool detects repeats and low-complexity regions in the DNA and masks them, which helpsimprove the accuracy of downstream gene prediction.

### Step 5: Evaluate the Genome Assembly
The quality of the genome assembly will be evaluated using BUSCO, which tests the completeness of the assembly, and QUAST, which evaluates overall assembly quality. 

### Step 6: Genome Annotation
Annotation of the genome is performed in two steps. Firstly, BRAKER3 is used for structual annotation, which predicts protein coding genes. Secondly, EggNOGmapper is used to perform functional annotation, which predicts the function of the predicted protein coding genes.

### Step 7: Differential Expression Analysis

## Time Frame

## Data Managment Plan 
