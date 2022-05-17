## PacBio
### Genome Assembly
The genome assembly on the PacBio sequences was performed with Canu and submitted as batch job with the following command:
```
sbatch 1_genome_assembly.sh
```
The input to Canu is DNA reads in fastq format and the output is contigs in fasta format. A summary of the report from Canu is shown in Figure 1. 

![report_canu](https://user-images.githubusercontent.com/82642085/168596361-b57019ed-6917-47d4-8b3e-ca6b1b3bf708.png)

Figure 1. Summary of the results from Canu.

The first row (Figure 1) shows the fraction of reads which had at least one overlap, but also which reads that did not have any overlaps. In this case the fraction of reads that had an overlap is largest, which is good, since the goal is that the majority of the reads are overlapping.         

### Assembly evaluation
A reference genome was downloaded from NCBI (_E. faecium_ with accession number GCF_001720945.1) to use as a reference when performing assembly evaluation with Quast.

The reference genome was transferred from the local computer to UPPMAX with the following command:
```
scp path_to_local_file path_to_folder_on_UPPMAX
```

The reference genome was an unzipped .tar file, which was unzipped with the following command:
```
tar -xvf genome_assemblies_genome_fasta.tar
```
The assembly evaluation was performed on the contigs from the genome assembly and submitted as batch job with the following command:
```
sbatch 2_assembly_evaluation.sh
```
The input to Quast is the contigs obtained from the genome assembly, but also the reference genome in fasta format. The output is a report in HTML format. The plot from the output can be seen in Figure 2.

![quast_plot](https://user-images.githubusercontent.com/82642085/168598670-f4c4f2e8-7315-4f2f-b338-e96f51659c59.png)
 
Figure 2. A comparison between the reference genome and the assembled genome.

The plot (Figure 2) shows that the first contig of the assembled genome is the longest, since it contains around 2.75 Mbp. The second contig is around 0.25 MBp long and the rest of the seven contigs are much shorter.  

### Structural and functional annotation 
Prokka was used to perform structural and functional annotation on the assembled genome. The annotation was submitted as batch job with the following command:
```
sbatch 3_annotation.sh
```   
The input to Prokka is contigs in fasta format from the assembly and the output is the annotated genome in gff format and several other files. In Figure 3 there is a summary of the results from the annotation with Prokka.

![prokka_summary](https://user-images.githubusercontent.com/82642085/168667990-a1b11a78-ec19-4286-8951-4750795627af.png)

Figure 3. A summary of the results from the structural annotation with Prokka.

The table (Figure 3) shows that the annotation resulted in 9 contigs and that 3118 CDS were found. The functional annotation can be found by looking at the names of the CDS and look at the genes functions. An example can be seen in Figure 4.

![functional_annotation](https://user-images.githubusercontent.com/82642085/168813631-ac12a454-fd13-4225-97eb-4a5f9f5c6b0d.png)
   
Figure 4. The name of one of the CDS shows that the gene is Putative phosphatase. 

### Synteny comparison with a closely related genome
Downloaded a _E. faecium_ genome from the NCBI Genome database (https://www.ncbi.nlm.nih.gov/bioproject/PRJEB19025) to local computer and transferred to UPPMAX with scp. Created a blast database of the uploaded sequence and used the database during the homology search. The search was performed with BLASTn, where the assembled genome was used as query. The job was submitted as batch job with the following command:
```
sbatch 4_homology_search.sh
```   

The first run with BLASTn was incorrect. The command was updated with the correct path to the output file, also, a flag for the output format was added. The rerun was made directly in the command line with the following command:

```
blastn -db /home/sali9490/genome_analysis/data/raw_data/reference_genome/e_faecium_db -num_threads 4 -query /home/sali9490/genome_analysis/analyses/PacBio/01_genome_assembly/pacbio_assembly.contigs.fasta -out /home/sali9490/genome_analysis/analyses/PacBio/04_homology_search/new_blast_e_faecium -outfmt 6
```   

The input to BLASTn is the blast database and the contigs from the genome assembly, and the output is the search result as a tabular text file. The result can be viewed with Artemis Comparison Tool (ACT). ACT takes the reference genome used for BLASTn, the assembled genome and the result from BLASTn as input. The result can be viewed in Figure 5.

![act_plot](https://user-images.githubusercontent.com/82642085/168811222-7bb82af9-635e-4680-85c8-2084340615c1.png)
   
Figure 5. The output from ACT.

The plot (Figure 5) shows that the reference genome and the assembled genome have some larger regions that are matching. The blue regions mean that the genes are matching but that the order of the genes are inverted. The red regions mean that the genes are matching and also are found in the same order. 

## Illumina
### Quality control
#### FastQC raw-reads
The quality control on the raw Illumina sequences was performed with FastQC and submitted as batch job with the following command:
```
sbatch 1_fastqc_raw.sh
```

The input to FastQC is raw-reads in fastq format and the output is a report in HTML format for each of the input reads. The report for one of the input reads is shown in Figure 6.

![raw_reads](https://user-images.githubusercontent.com/82642085/168664547-1be487a3-9271-4efa-bf58-7b2f8c37d9fe.png)

Figure 6. The results from FastQC for one input read.

The plot (Figure 6) shows that most of the bases has high quality, but that the quality decreases at the end of the read.

#### Trimmomatic
Trimming of the Illumina sequences was done with Trimmomatic and submitted as batch job with the following command:
```
sbatch 2_trimming.sh
```
The input to Trimmomatic is the same raw-reads that were used for FastQC and the output is trimmed reads in fastq format. 

#### FastQC trimmed reads
FastQC was used on the trimmed Illumina sequences and the quality was compared with the quality of the raw sequences. The quality control was submitted as batch job with the following command:
```
sbatch 3_fastqc_trim.sh
```
The input to FastQC is the trimmed reads obtained from Trimmomatic and the output is a report file in HTML format for each of the input reads. The report after trimming (for the same read that was seen in Figure 6) is shown in Figure 7.  

![trimmed_reads](https://user-images.githubusercontent.com/82642085/168666196-684b5cf8-44ed-4faf-89ae-a33645ab7dac.png)

Figure 7. The results from FastQC after trimming.

The plot (Figure 7) shows that all bases has high quality. Compared to the plot in Figure 6, the trimming resulted in a higher quality for the bases at the end of the read. 

## RNA-Seq
### Alignment against the assembled genome
The RNA-Sequences from the two conditions; rich medium (referred to as BH) and heat-inactivated serum from human (referred to as serum), were aligned to the assembled genome with bwa. The alignment was submitted as batch job with the following command:
```
sbatch 1_RNA_alignment.sh
```
The input to bwa is the contigs from the assembly, but also trimmed RNA reads in fastq format. The output from bwa is mapped reads in bam format.    

### Differential expression analysis
#### HTSeq
Before using HTSeq for differential expression analysis, the FASTA sequence in the .gff file (from the annotation) had to be deleted.   

The batch job for HTSeq failed the first time, since no indices for the bam files had been created. Therefore indices were created directly in the command line. The following command was used for the serum replicates, where XX is the number for each replicate respectively:
```
samtools index RNA_XX_serum_mapped.bam 
```

and the following command was used for the BH replicates:
```
samtools index RNA_BH_XX_mapped.bam
```
For the replicate "RNA_70_serum_mapped.bam" bwa and samtools sort had to be run again, since the indexing resulted in an error regarding the file format. The rerun was done with the following command:
 
```
bwa mem -t 4 /home/sali9490/genome_analysis/data/databases/assembled_genome_db /home/sali9490/genome_analysis/data/raw_data/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797970* | samtools sort -@ 4 -o /home/sali9490/genome_analysis/analyses/RNA-Seq/01_RNA_alignment_serum/RNA_70_serum_mapped.bam
```

After the rerun, the indexing worked for all replicates and the differential expression analysis with HTSeq was submitted as batch job with the following command:
```
sbatch 2_differential_expression.sh
```
The input to HTSeq is the mapped reads from the alignment with bwa in bam format, but also the annotated genome obtained from Prokka in gff format. The output from HTSeq is a file with read counts in txt format. One output file is created for each condition. In Figure 8 the head of the output file from the BH condition is shown.

![htseq_BH_counts](https://user-images.githubusercontent.com/82642085/168671010-2f4a62c4-6dbe-4cc6-9eb1-88e2434368bf.png)

Figure 8. The results from HTSeq for the BH condition.

The first row of the file (Figure 8) shows that for gene ID EFEADKAH_00001 134 counts were found for replicate 1, 139 counts for replicate 2 and 136 counts for replicate 3.
 
#### DESeq2
HTSeq gave two output files, one for BH and one for serum. These files contained three replicates each (see Figure 8), which had to be separated before using DESeq2. The replicates were separated with the following command:
```
cut -d$'\t' -f 1,2 BH_counts > BH_1.txt
cut -d$'\t' -f 1,3 BH_counts > BH_2.txt
cut -d$'\t' -f 1,4 BH_counts > BH_3.txt
cut -d$'\t' -f 1,2 serum_counts > serum_1.txt
cut -d$'\t' -f 1,3 serum_counts > serum_2.txt
cut -d$'\t' -f 1,4 serum_counts > serum_3.txt
```
DESeq2 is available as an R package and R is available at UPPMAX with the following command:
```
module load R_packages/4.1.1
R
```
The above command gives the user a prompt where R can be run directly in the command line. The analysis with DESeq2 was performed with the script deseq2.R. 

The input to DESeq2 is the count files obtained with HTSeq and the output from the R scipt is a plot and a .tsv file (containing the log2FoldChange values for each protein in ascending order). The plot is shown in Figure 9.

![log2FoldChange](https://user-images.githubusercontent.com/82642085/168672847-10fe6507-018b-4f4b-97c5-97043cfbc6de.png)

Figure 9. The plot obtained with DESeq2.

The plot (Figure 9) shows that the genes with higher values on the y-axis is more expressed by serum, while the genes with low values on the y-axis is more expressed by BH. 

The 5 gene IDs with the lowest value in the .tsv file was picked with the following command (the flag is set to 6, since head also fetches the column name):
```
head -6 resultlog2.tsv
```

The gene IDs and the log2FoldChange values can be seen in Figure 10. The low log2FoldChange means in this case that the genes are more expressed by BH.  

![log2_lowest](https://user-images.githubusercontent.com/82642085/168675783-36a67279-46ef-4fb1-9ecb-684338451042.png)

Figure 10. The five lowest log2FoldChange and the corresponding gene IDs.

The 5 gene IDs with the highest value was picked with the following command:
```
tail -5 resultlog2.tsv
```

The fetched gene IDs and the log2FoldChange values can be seen in Figure 11. The high log2FoldChange means in this case that the genes are more expressed by serum.  

![log2_highest](https://user-images.githubusercontent.com/82642085/168676047-3e6380c1-1708-4659-af25-767b9baf0c9b.png)

Figure 11. The five highest log2FoldChange and the corresponding gene IDs.

The protein names corresponding to the gene IDs could then be fetched from the annotated genome in fasta format with the following command, where XXX is the number for each gene ID respectively:

```
grep EFEADKAH_00XXX E_faecium.faa
```

The proteins with the lowest log2FoldChange values can be seen in Figure 12. 

![proteins_lowest](https://user-images.githubusercontent.com/82642085/168809914-026d331f-be5e-4ee3-b396-3e77193b3317.png)

Figure 12. The proteins corresponding to the gene IDs with the lowest log2FoldChange values.

The proteins with the highest log2FoldChange values can be seen in Figure 13.

![proteins_highest](https://user-images.githubusercontent.com/82642085/168677902-bb016527-029d-4317-be4c-511c9d95f9e8.png)

Figure 13. The proteins corresponding to the gene IDs with the highest log2FoldChange values.
 
