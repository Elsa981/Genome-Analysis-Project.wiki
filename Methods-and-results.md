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
QUAST evaluates an assembly by computing general assembly statistics. From the QUAST statistics, table 3, 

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





