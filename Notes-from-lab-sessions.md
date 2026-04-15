# Notes

## 10/4:
Run FastQC on illumina short reads. The result showed that they are already trimmed since the ends have good quality.

Run Trimmomatic.

## 15/4:
Run FastQC on the trimmed illumina reads. The results show that the per base sequence quality looks the same as before doing trimmomatic

Run Flye on nanopore reads.

Started writing the slurm for BWA + samtools and Pilon