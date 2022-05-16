## What is the aim with this project?
The purpose with this project is to identify genes that contribute to growth of _E. faecium_ in human serum. To investigate this a genome assembly will be performed on _E. faecium_, then RNA-Seq data will be used to compare the differential gene expression of the bacteria on human serum against rich medium. Lastly, Tn-Seq data will be used to identify the genes that contribute to the survival and growth of _E. faecium_ in human serum.    

## What type of analyses will be performed?
The basic analyses that will be performed is genome assembly with PacBio reads, assembly evaluation, structural and functional annotation, synteny comparison with a closely related genome, reads preprocessing (trimming + quality check), RNA-Seq reads alignment against the assembled genome and differential expression analysis between rich medium and heat-inactivated serum conditions. See the flow chart of analyses in Figure 1.

![analyse_flow](https://user-images.githubusercontent.com/82642085/160620515-d27f7b90-6b4f-4654-9839-d5e040968fc3.png)

Figure 1. Flow chart of the different analyses.

Some changes were made to the analysis pipeline. See the updated version of the flow chart in Figure 2. 

![updated_analyse_flow](https://user-images.githubusercontent.com/82642085/168585226-fee6e73e-b3aa-4a98-93f3-f90e1a8b56d9.png)

Figure 2. Updated flow chart of the different analyses.

## What is the time frame for the project?
* 29/3 Project planning
* 8/4 Compulsory computer Lab
* 19/4 Genome Assembly + Genome annotation
* 27/4 Comparative genomics
* 11/5 RNA mapping
* 13/5 Compulsory computer Lab
* 18/5 Deadline for handing in Git Wiki + slides
* 24/5 Mandatory Seminar 

## What types of data will be handled?
The data that will be handled for grade 3 is PacBio, Genome Assembly, RNA-Seq and Differential expressions. For the higher grades will Illumina, Nanopore and Tn-Seq data be handled also. 

## How will the data be organized?
### Metadata
The metadata will be stored in a spreadsheet table with one sample per row and one variable per column. Informative names will be used for the attributes and the data will be saved in plain text files (.tsv or .csv). 

### Working directory
When creating the working directory the data and code will be separated. The code and small data files will be kept in a repository with version control, while the big data files will not be included in the repository. The different files will be saved with unique and informative names. However, the raw data will be kept with the original names and fetched with symbolic links.

Some of the folders/files will be generated with numbers in their names. This might be helpful to remember in which order the analyses was performed and when the files was created.   

Big data files will be compressed to save storage resources, especially files in FASTQ and SAM format.     