## Genome Assembly

## Assembly evaluation
Transferred reference genome from local computer to UPPMAX:
```
scp path_to_local_file path_to_folder_on_UPPMAX
```

Unzipped .tar file:
```
tar -xvf genome_assemblies_genome_fasta.tar
```

## Differential expression analysis
The batch job for HTSeq failed the first time since I had not created any indices for my bam files. Therefore I created indices directly in the command line. The following command was used for the serum replicates, where XX is the number for each replicate respectively:
```
samtools index RNA_XX_serum_mapped.bam 
```
and following command was used for the BH replicates, where XX is the number for each replicate respectively:
```
samtools index RNA_BH_XX_mapped.bam
```
