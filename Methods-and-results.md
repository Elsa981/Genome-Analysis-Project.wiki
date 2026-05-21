This page provides an overview of the results obtained from each method used in this project, along with their corresponding interpretations.

# Preprocessing of DNA short reads
The Illumina short reads were trimmed using Trimmomatic and the quality of the reads were checked before and after the trimming. The Illumina reads were paired-end reads which will improve mapping accuracy and downstream analysis.

Figure 1 and 2 shows the per base quality plots from FASTQC before Trimmomatic for the forward and backward reads. 
The reads were of high quality with a per base quality score between Q34 and Q36. The quality of the reads decreases slightly at the ends, although not by much, which is expected when working with Illumina reads. 
<img width="600" height="400" alt="per_base_quality" src="https://github.com/user-attachments/assets/4f012140-764c-46bc-ba11-888ae4b0d454" />

_Figure 1: Per base sequence quality of the forward Illumina reads before Trimmomatic._

<img width="600" height="400" alt="per_base_quality" src="https://github.com/user-attachments/assets/f577ce06-31f9-414a-b936-52f7c4bea9ab" />

_Figure 2: Per base sequence quality of the backwards reads before Trimmomatic_

Trimmomatic will remove adaptors from Illumina reads as well as remove reads of low quality. The per base sequence quality of the Illumina reads after Trimmomatic, seen in Figure 3 and 4, were very similar to before trimming. 

<img width="600" height="400" alt="per_base_quality" src="https://github.com/user-attachments/assets/1b850ac1-13bd-4ae6-b806-7e8207629513" />
 
_Figure 3: Per base sequence quality of the forward Illumina reads after Trimmomatic._


<img width="600" height="400" alt="per_base_quality" src="https://github.com/user-attachments/assets/94799f53-8206-4426-8bc2-acaa1f10e763" />

_Figure 4: Per base sequence quality of the backward Illumina reads after Trimmomatic._

# Genome Assembly
The genome was first assembled using Nanopore long reads. These reads were not pre-processed in any way. Pre-processing might result in loss och much data as the long reads are usually noisy. Therefore the short Illumina reads will be used to polish the genome assembly in downstream analysis. 

The assembly was performed with the software Flye, which is a long read assembler. The assembly graph was visualized in Bandage, Figure 5. Flye managed to assembly one long sequence which correspond to chromosome three. The assembly contain one big loop and many small ones which is where Fly was unable to resolve the correct sequence. This could be because of repetitive regions. 

_Table 1: Statistics from long read genome assembly of chromosome 3_
|Nr. of Contigs|Total Length|N50|Largest Fragment|Mean Coverage|
|----|---|----|----|----|
|43|16 823 629|2 073 827|5054216|578|

<img width="650" height="456" alt="bandage_assembly_graph" src="https://github.com/user-attachments/assets/56309440-0968-40b7-8919-08428ad0d49c" />

_Figure 5: Assembly graph of chromosome 3 visualised using Bandage._

# DNA Mapping
DNA mapping was performed using BWA where the trimmed Illumina short reads were aligned against the long read assembly. The output file was converted to a file in .bam format and then indexed using SAMtools. 

# Poslihing the Assembly
The long read assembly of chromosome 3 was polished using the aligned Illumina reads. The polishing was executed using the software Pilon. Pilon will find inconsistencies between the assembled chromosome and the aligned reads and then attempt to resolve the inconsistencies. This is necessary due to the noise in the long reads.  

# Evaluation of the Polished Assembly
The polished assembly was evaluated using BUSCO and QUAST

## BUSCO
BUSCO evaluates the quality of an assembly by checking for presence of genes that are expected to exist as single copies in nearly all species of a given linage. The linage database used was embryophyta (land plants), which will contain all conserved single-copy genes expected to appear in land plants. This linage include mosses which is why it is an appropriate choice. 

The BUSCO evaluation, see table 2, indicates that the assembly is missing most genes expected to be present in land plants, as there are 1455 missing genes. This is an expected result, as only chromosome 3 has been assembled, and not all genes of the moss will be located on a single chromosome. Therefore, the BUSCO evaluation does not provide a reliable measure of the quality of the assembly of the third chromosome alone. 

_Table 2: Statistics from BUSCO_
|Category|Percentage|Value|
|---|---|---|
|Complete BUSCOs|9.4%|152|
|Complete and single-copy BUSCOs|9.0%|146|
|Complete and duplicated BUSCOs|0.4%|6|
|Fragmented BUSCOS|0.4%|7|
|Missing BUSCOs|90.1%|1455|


## QUAST
QUAST evaluates an assembly by computing general assembly statistics. From the statistics, Table 3, 90% of the assembled chromosome is represented by the 10 largest contigs, with the shortest of these being approximately 370 kbp. This indicates that the assembly is largely composed of a small number of long contigs, which is a sign of good continuity. However, the remaining 33 contigs account for the final 10% of the assembly and are therefore relatively short, suggesting the presence of several small, fragmented regions. The GC content of the assembly is 41.9% which does not indicate any obvious bias. The number of N's per 100 kbp is 0, suggesting contains no ambiguous bases or gaps. 

_Table 3: Statistics from QUAST._
|Matric|Value|
|---|---|
|# Contigs|43|
|Total Length|16 906 993|
|N50|2 078 041|
|N90|374 831|
|L50|3|
|L90|10|
|GC (%)|41.90|
|# N's per 100 kbp|0.00|

# Genome Masking
The repeats in the genome assembly were masked the software RepeatModeler and RepeatMasker. Repeats were masked as they have a tendency to complicate downstream analysis steps.  

Firstly, a database is created for repeat modeler based on the assembly. RepeatModeler scans the assembly to discover repeats using the database. This infromation is the used by RepeatMasker to mask the repeats. The assembly was masked using softmasking to not loss any data.  

In the end 20.79% of the assembly was identified to contain repeats and was therefore masked. RepeatMasker found two different classes of repeats in the assembly, see Table 2, LTR elements and DNA transposons. The largest portion of the repeats found (~12%) weren't able to be classified. 

_Table 4: Statistics from RepeatMasker._
|Repeat type|Percentage|
|---|---|
|LTR elements|7.61%|
|DNA transposons|0.83%|
|Unclassified|12.35%|

# Pre-process RNA Data
During the last analysis steps of this project, RNA sequencing data (Illumina reads) were used. The RNA samples were obtained from two different conditions. Firstly a control condition, representing normal growth condition, and a heat-treated condition, representing exposure to heat stress. For each condition, three biological replicates were included, resulting in a total of six samples. 

Each sample was sequenced using paired-end sequencing, generating two read files per replicate, one forward and one reverse. In total, this resulted in 12 read files across all samples. 

Before the RNA Illumina reads were used in any analysis they were trimmed, using Trimmomatic, and quality checked before and after the trimming, using FastQC. According to the per-base quality plot from FastQC, see Table 5, the reads in all samples are of high quality before trimming. The quality scores slightly decrease towards the of the reads, which is expected from Illumina reads. 

When comparing the quality of the reads before and after trimming, the quality score at the end of the reads increased for all samples. 


_Table 5: Per-base Quality of RNA Illumina reads before and after trimming._
|Sample|Per-base Quality Plot Pre Trimming|Per-base Quality Plot Post Trimming
|---|---|---|
|Control 1 forward|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/dc6c0ee8-e90c-427e-9f4b-327e1fe2d312" />|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/44b90379-a085-4434-8563-92064b91a363" />|
|Control 1 reverse|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/de538293-5a85-4fb2-8ab2-8bb24dae1267" />|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/efabd614-09ee-48c6-9e99-82b683c46ef9" />|
|Control 2 forward|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/46bc4bcd-a0bf-4276-bef5-5019708164f4" />|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/1359f92a-0439-4ad6-b317-7ffd1acf9f11" />|
|Control 2 reverse|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/1d9cb34a-2f6e-4dca-a8dc-5103ef5a08a7" />|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/8eb89158-8d43-4c2f-9f6a-cf5d56a20e6a" />|
|Control 3 forward|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/fec88486-1756-4bde-b2c7-f24dfd9fef7e" />|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/ae906968-d5d6-447b-84ba-b86b83b61730" />|
|Control 3 reverse|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/27d780bd-f5c3-454f-96ae-04352b6ce07e" />|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/0aa44090-99c7-4d97-8386-76a9f2500dcc" />|
|Heat treated 1 forward|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/e2e7413c-70ad-40ac-b5d2-84f887f81959" />|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/5f9f6367-f7dc-4fa8-b9dd-873054e9c842" />|
|Heat treated 1 reverse|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/bf5c27f8-c4f5-4a9b-a5da-47e28fe67003" />|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/671b3734-1031-47bf-b399-b5c555ecba21" />|
|Heat treated 2 forward|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/e9b857dc-45c7-4712-b680-28d486f00601" />|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/17a13907-6fe8-4c17-8951-8aa3e513e892" />|
|Heat treated 2 reverse|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/401271b7-1ce0-47a7-b634-88bbd8443728" />|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/159a50d2-c087-4429-86f9-b60608255b9d" />|
|Heat treated 3 forward|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/9cac2bd7-271c-4862-847a-d1715db3ecc7" />|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/02c17203-06da-465c-b1fc-de726ad272cc" />|
|Heat treated 3 reverse|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/b00f4ba1-aa09-4fe3-999f-74d10d81e356" />|<img width="400" height="250" alt="per_base_quality" src="https://github.com/user-attachments/assets/4caaff88-19f1-42e0-9fde-0c936d557d78" />|


# RNA Mapping
The trimmed RNA reads aligned against the polished assembly of chromosome 3, using the software HISAT2. The output file was converted to a file in .bam format and then indexed using SAMtools. 

# Structual Annotation
Structural Annotation was performed to predict gene locations and their corresponding amino acid sequence. The software used was BRAKER3.  
BRAKER3 used the masked genome together with the mapped RNA-seq reads. Before running BRAKER3, all contigs shorter than 5000bp were filtered out of the masked assembly. 
 
BRAKER3 predicted that chromosome 3 to contains 1995 genes, out of which 158 have two transcripts, 9 have three transcripts and one has four transcripts.  

The length of the predicted proteins are between 45 and 3714 amino acids long, and according to figure 6 most proteins are between 0 and 500 amino acids long. 

<img width="641" height="441" alt="BRAKER_protein_length_dist_good" src="https://github.com/user-attachments/assets/1e480f73-2ff9-4a63-91c8-80dbad6ab978" />

_Figure 6: Length distribution of the proteins predicted using BRAKER3_

# Functional Annotation
Using the predicted protein sequences from BRAKER3, functional annotation was performed with eggNOG-mapper. EggNOG-mapper managed to assign function to 1422 genes out of the 1995 predicted protein sequences. The software uses multiple annotation strategies, including COG functional categories, GO terms, KEGG pathways and functional description, to assign functions to the predicted protein sequences. In Figure 7, the ten most common COG categories and the number of proteins assigned to each category are shown. These categories represent a standard method for categorizing proteins based on their function. The category with the highest number of assigned proteins is unknown function, indicating that the function of these protein have not yet been characterized. 

<img width="490" height="283" alt="COG_categories_plot_top10" src="https://github.com/user-attachments/assets/455339cc-c545-4bdc-95d4-282c7d98bd46" />

_Figure 7: The 10 most common COG categories and the number of proteins assigned to each category._


# Read Counting
The mapped RNA-seg reads were counted using the software featureCounts. The majority of the reads were unmapped, see Table 6, which is expected since the reads only were only aligned to chromosome 3 and not a whole genome. The remaining unassigned categories arise from reads mapped to multiple locations or fall outside of the predicted gene regions. 

_Table 6: Statistics from featureCount_

| Category                | Sample1 | Sample2 | Sample3 | Sample4 | Sample5 | Sample6 |
|------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
| Assigned               | 1585470 | 1382336 | 1448763 | 1447890 | 1452462 | 1594390 |
| Unassigned_Unmapped    |18996145 |19488185 |20280721 |19691479 |19130958 |19552217 |
| Unassigned_MultiMapping|  457604 |  379585 |  406263 |  478244 |  405147 |  384499 |
| Unassigned_NoFeatures  |  362367 |  417884 |  394717 |  377074 |  314770 |  406099 |
| Unassigned_Ambiguity   |   13256 |   15583 |   16412 |   11446 |    9145 |   12391 |

# Differential Expression Analysis
The read count data was used to perform differential expression analysis. The R package DESeq2 was used to perform the analysis. The output of DESeq2 was used to make a volcano plot over differently expressed proteins between the control and heat treated samples, see Figure 8. The 13 of the 15 most differentially expressed proteins were given a label based on their annotated function from eggNOG, see table 7. The last two proteins were not annotated in eggNOG and were therefore assigned their gene id. Among the upregulated proteins in the volcano plot there are two annotated as heat shock protein (HSP70-fam and HSP60-fam). 

The PCA plot, Figure 9, show that all three heat-treated samples have similar gene expression profiles. Two out of three control samples also show similar expression patterns, while the third control sample appear to differ from the others.  


<img width="341" height="242" alt="Vulcanoplot_names_DESeq2" src="https://github.com/user-attachments/assets/8a0de0cf-bbd1-4561-ad9f-1b2074e7af99" />

_ Figure 8: Vulcano plot showing differentially expressed genes between control and heat-treated samples. Upregulated genes (red) have an adjusted p-value < 0.05 and log2 fold change > 1. Downregulated genes (blue) have an adjusted p-value < 0.05 and log2 fold change < -1. The 15 most differentially expressed genes are labeled based on their functional annotation. _

_ Table 7:  Summary of the labelled differentially expressed proteins.
 _
| Label        | Query     | Description                                                                 | Regulation    |
|--------------|----------|-----------------------------------------------------------------------------|--------------|
| A1-fam       | g1156.t1 | Belongs to the peptidase A1 family                                         | Downregulated |
| NAT-prot     | g661.t1  | nucleobase-ascorbate transporter                                            | Downregulated |
| NAM-prot     | g1090.t1 | No apical meristem (NAM) protein                                            | Downregulated |
| CaM-binding-prot | g50.t1   | Calmodulin-binding protein                                                 | Downregulated |
| ABCG-fam     | g1229.t1 | Belongs to the ABC transporter superfamily. ABCG family. PDR subfamily     | Downregulated |
| HRGP-fam     | g1384.t1 | Hydroxyproline-rich glycoprotein family protein                            | Upregulated   |
| YGGT-fam     | g1306.t1 | YGGT family                                                                | Upregulated   |
| YGGT-fam     | g1305.t1 | YGGT family                                                                | Upregulated   |
| CDC48        | g160.t1  | Cell division cycle protein 48 homolog                                     | Upregulated   |
| Vasohibin    | g67.t1   | Vasohibin                                                                  | Upregulated   |
| HSP70-fam    | g752.t1  | Belongs to the heat shock protein 70 family                                | Upregulated   |
| PK-fam       | g1070.t1 | Belongs to the pyruvate kinase family                                      | Upregulated   |
| HSP60-fam    | g401.t1  | Belongs to the chaperonin (HSP60) family                                   | Upregulated   |

<img width="490" height="318" alt="PCA_plot" src="https://github.com/user-attachments/assets/942ec073-862f-45ff-b9bf-e9c61f118dc0" />

_ Figure 9: PCA plot over the control and heat-treated samples. _
