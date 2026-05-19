# Preprocessing of DNA short reads
The Illumina short reads were trimmed using Trimmomatic and the quality of the reads were checked before and after the trimming. The Illumina reads were paired-end reads which will improve mapping accuracy and downstream analysis.

Figure 1 and 2 shows the per base quality plots from FASTQC before Trimmomatic for the forward and backward reads. 
The reads were of high quality with a per base quality score between Q34 and Q36. The quality of the reads decreases slightly at the ends, although not by much, which is expected when working with Illumina reads. 
<img width="600" height="400" alt="per_base_quality" src="https://github.com/user-attachments/assets/4f012140-764c-46bc-ba11-888ae4b0d454" />

_Figure 1: Per base sequence quality of the forward Illumina reads._

<img width="600" height="400" alt="per_base_quality" src="https://github.com/user-attachments/assets/f577ce06-31f9-414a-b936-52f7c4bea9ab" />

_Figure 2: Per base sequence quality of the backwards reads_

Trimmomatic will remove adaptors from Illumina reads as well as remove reads of low quality. The per base sequence quality of the Illumina reads after Trimmomatic, seen in Figure 3 and 4, 
 
# Genome Assembly
The Genome was first assemled using Nanopore long reads. These reads were not preprocessed in any way as 

# DNA Mapping

# Poslihing the Assembly
