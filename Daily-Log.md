### 29/3 
Created project plan.

### 30/3 
Cloned the Github repository to UPPMAX, created folder structure, .gitignore file and soft links to the raw data.

### 8/4
Created script to perform genome assembly on the PacBio sequences with Canu and submitted as batch job. Created script to perform quality control on the Illumina sequences with FastQC and submitted as batch job.

### 11/4 
Submitted batch job to perform trimming on the Illumina sequences with Trimmomatic. Performed FastQC (submitted as batch job) on the trimmed Illumina sequences and compared with the quality of the raw sequences.   

### 14/4
Downloaded reference genome from NCBI with accession number GCF_001720945.1. Transferred to UPPMAX with scp. 

### 18/4
Created a script to perform assembly evaluation on the contigs from the genome assembly with Quast and submitted as batch job. Performed structural and functional annotation with Prokka. 

### 19/4
Downloaded _E. faecium_ genome from the NCBI Genome database (https://www.ncbi.nlm.nih.gov/bioproject/PRJEB19025) to local computer and transferred to UPPMAX with scp. Created a blast database of the FASTA sequence and used the database during the homology search. The search was performed with BLASTn, where the assembled genome was used as query. 

### 28/4
Started to write a script for aligning the RNA-Seq reads to the assembled genome with BWA.

### 3/5 
Continued with the RNA mapping and submitted as batch job. Started to create a script for the differential expression analysis with HTSeq and deleted the FASTA sequence from the annotated .gff file. 

### 10/5 
Continued with the differential expression analysis. The job failed the first time since I had not created any index for my bam files, so I created index with samtools index directly in the command line. Also, I had to rerun bwa and samtools sort for the replicate "RNA_70_serum_mapped.bam", since the indexing resulted in an error regarding the file format for that file only. After that the indexing worked for that file too. When everything was working I submitted the differential expression analysis as a batch job.   

### 11/5 
Had to rerun HTSeq for serum since I had forgot a backslash in the script, which resulted in an empty output file. The output files from HTSeq are two files with counts for the different conditions, one for rich medium (BH) and one for heat-inactivated serum from human (serum). The files contains three replicates each. These had to be separated before using DESeq2, which resulted in 6 count files in total. After this I wrote a R script for DESeq2 analysis and plotted the result.

### 13/5 
Continued with the analysis of the DESeq2 plot and the result table. Updated the R script so it created a .tsv file, containing the protein codes and the log2FoldChange values from the result table. Picked out the 5 highest and 5 lowest values in the log2FoldChange column.    

### 16/5
Realized that the output from BLASTn had the wrong format. The script for the homology search was updated, but BLASTn was run directly in the command line. The Github Wiki was updated with results and comments. 

### 17/5
Visualized the results from BLASTn with Artemis Comparison Tool (ACT). Updated the Github Wiki.
 