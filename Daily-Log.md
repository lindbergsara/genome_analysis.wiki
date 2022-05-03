### 29/3 
Created project plan.

### 30/3 
Copied the Github repository to UPPMAX, created folder structure, .gitignore file and soft links to the raw data.

### 8/4
Created script to perform genome assembly on the PacBio sequences with Canu and submitted as batch job. Created script to perform quality control on the Illumina sequences with FastQC and submitted as batch job.

### 11/4 
Submitted batch job to perform trimming on the Illumina sequences with Trimmomatic. Performed FastQC on the trimmed Illumina sequences and compared with the quality of the raw sequences.   

### 14/4
Downloaded reference genome from NCBI with accession number GCF_001720945.1. Transferred to UPPMAX with scp. 

### 18/4
Created a script to perform assembly evaluation on the contigs from the genome assembly with Quast and submitted as batch job. Performed structural and functional annotation with Prokka. 

### 19/4
Downloaded _E. faecium_ genome from the NCBI Genome database (https://www.ncbi.nlm.nih.gov/bioproject/PRJEB19025) to local computer and transferred to UPPMAX with scp. Created a blast database of the FASTA sequence and used the database during the homology search. The search was performed with BLASTn, where the assembled genome was used as query. 

### 28/4
Started to write a script for aligning the RNA-Seq reads to the assembled genome.

### 3/5 
Continued with the RNA mapping and submitted as batch job. Started to create a script for the differential expression analysis, deleted the FASTA sequence from the annotated .gff file. 
