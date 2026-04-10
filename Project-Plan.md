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
The last step in the workflow is differential expression analysis. To preform expression analysis the first step is to do RNA mapping using the STAR software. Then read counting is done using HTseq, which counts reads that map on genomic features. The software DESeq2 can then be used to preform differential expression analysis. 

## Time Frame
_Table 1: The preliminary time frame for the project_
|Date|Process|Software|Estimated Running Time|
|------|------|------|--------|
|6/4-10/4|Project Plan|-|-|
|10/4|Quality Control|FastQC|10min|
|10/4|Preprocessing Illumina|Trimmomatic|1h per file (1 core)|
|10/4|Quality Control (post trim)|FastQC|10min|
|10/4|Preprocess Nanopore??|||
|10/4|Preprocess Nanopore??|||
|15/4|Genome Assembly|Canu, Flye or Hifiasm|-|
|21/4|Genome Polishing|BWA|1h (2 cores)|
|21/4|Genome Polishing|Pilon|24h (2 cores)|
|24/4|Assembly Evaluation|QUAST|15min (1 core)|
|24/4|Assembly Evaluation|BUSCO|?|
|24/4|Genome Masking|RepeatMasker|8h (2 cores)|
|28/4|Annotation|BRAKER3|24h + 8h|
|5/5|Annotation|EggNOGmapper|18h (1 core)|
|8/5|Genome Masking|STAR or feature Counts|-|
|11/5|Read counting|Htseq|?|
|13/5|DE analysis|DEseq2 (in R)|A few minutes|
|19/5|Extra time|-|-|
|22/5|Complete wiki|-|-|
|26/5|Project Presentation|-|-|

## Data Managment Plan
To keep all data, code and documents organized, findable and understandable to other people the following procedures will be followed. 

Files are to be named descriptively, and file naming schemas are used to make is easy to find a file. There is a README file in every directory describing the content and purpose of the directory. The README files are written in markdown. There will be a separate folder only dedicated to the raw data.  

My working directory will be structured into three folders called analysis, code and data. The analysis folder will have one subfolder for each analysis step. All scripts written during the project will be stored in the code folder. The data folder will contain all raw data as well as data produced from the analysis steps. 

Github will be used as version control system for code. When working small and frequent commits to github will be made with meaningful commit messages 

