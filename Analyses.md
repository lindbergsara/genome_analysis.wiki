## PacBio
### Genome Assembly
The genome assembly on the PacBio sequences was performed with Canu and submitted as batch job with the following command:
```
sbatch 1_genome_assembly.sh
```
### Assembly evaluation
Transferred reference genome from local computer to UPPMAX:
```
scp path_to_local_file path_to_folder_on_UPPMAX
```

Unzipped .tar file:
```
tar -xvf genome_assemblies_genome_fasta.tar
```

## Illumina
### Quality control
The quality control on the raw Illumina sequences was performed with FastQC and submitted as batch job with the following command:
```
sbatch 1_fastqc_raw.sh
```

## RNA-Seq
### Differential expression analysis
The batch job for HTSeq failed the first time, since I had not created any indices for my bam files. Therefore I created indices directly in the command line. The following command was used for the serum replicates, where XX is the number for each replicate respectively:
```
samtools index RNA_XX_serum_mapped.bam 
```

and the following command was used for the BH replicates:
```
samtools index RNA_BH_XX_mapped.bam
```
For the replicate "RNA_70_serum_mapped.bam" I had to rerun bwa and samtools sort, since the indexing resulted in an error regarding the file format. The rerun was done with the following command:
 
```
bwa mem -t 4 /home/sali9490/genome_analysis/data/databases/assembled_genome_db /home/sali9490/genome_analysis/data/raw_data/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797970* | samtools sort -@ 4 -o /home/sali9490/genome_analysis/analyses/RNA-Seq/01_RNA_alignment_serum/RNA_70_serum_mapped.bam
```
HTSeq gave two output files, one for BH and one for serum. These files contained three replicates each, which had to be separated before using DESeq2. The replicates were separated with the following command:
```
cut -d$'\t' -f 1,2 BH_counts > BH_1.txt
cut -d$'\t' -f 1,3 BH_counts > BH_2.txt
cut -d$'\t' -f 1,4 BH_counts > BH_3.txt
cut -d$'\t' -f 1,2 serum_counts > serum_1.txt
cut -d$'\t' -f 1,3 serum_counts > serum_2.txt
cut -d$'\t' -f 1,4 serum_counts > serum_3.txt
```
