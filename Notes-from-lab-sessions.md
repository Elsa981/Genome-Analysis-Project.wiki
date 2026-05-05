# Notes

## 10/4:
Run FastQC on illumina short reads. The result showed that they are already trimmed since the ends have good quality.

Run Trimmomatic.

## 15/4:
Run FastQC on the trimmed illumina reads. The results show that the per base sequence quality looks the same as before doing trimmomatic

Run Flye on nanopore reads.

Started writing the slurm for BWA + samtools and Pilon

## 16/4
Flye is done. the txt file have 43 contigs. The assembly graph file (.gfa) was visualized in Bandage, you can see that it could somewhat assemble one whole chromosome. Hopefully, it will improve after Pilon.

The slurm for BWA is done. But, since we are out of uppmax hours i cannot send it in.

## 21/4
Sent in BWA and then pilon. BUSCO and QUAST were sent in after lab session when pilon was done.

## 24/4
QUAST says there are still 43 contigs after pilon. The N50 differs by a little bit between flye and pilon, pilon have a litte large N50. The largest contig is a little larger after pilon compared to after flye. FastQC and trimmomatic was run on the RNA-seq data. The pwe base sequence quality looked good for all control sample but trimmomatic was run anyways.

## 28/4
BRAKER3 slurm was written and the sent to uppmax, took a few tries but eventually worked. Got all expected outputs

## 5/5
Eggnogmapper was written and run before lab session and worked. The read count was done using featureCounts and finished in 2 minutes. The counts.txt file from featureCounts is to be used in DESeq2 for DE analysis. Started writing code for DESeq2 in Rstudios.