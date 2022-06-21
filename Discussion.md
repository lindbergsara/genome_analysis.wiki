### General discussion
The purpose with this project was to identify genes that contribute to growth of _E. faecium_ in human serum, with inspiration from the paper "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum" by Zhang et al. (2017). To investigate this, a genome assembly was performed on PacBio sequences, which were later annotated. RNA-Seq data was aligned to the assembled genome to enable differential expression analysis for two different conditions. The first condition was heat-inactivated human serum (serum) and the second condition was rich medium (BH). 

The analysis showed that the five gene IDs that is more expressed in serum are EFEADKAH_00585, EFEADKAH_00586, EFEADKAH_00589, EFEADKAH_00587 and EFEADKAH_00588. These genes correspond to the proteins Amidophosphoribosyltransferase, Phosphoribosylformylglycinamidine synthase subunit PurL, Phosphoribosylaminoimidazole-succinocarboxamide synthase, Phosphoribosylformylglycinamidine synthase subunit PurQ and Phosphoribosylformylglycinamidine synthase subunit PurS. 

The five gene IDs that is more expressed in rich medium are EFEADKAH_00193, EFEADKAH_00839, EFEADKAH_00838, EFEADKAH_00194 and EFEADKAH_00837. These genes correspond to the proteins Tagatose-6-phosphate kinase, Acyl carrier protein, Malonyl CoA-acyl carrier protein transacylase, PTS system fructose-specific EIIABC component and reductase FabG.

In the article written by Zhang et al. (2017), genes related to purine metabolism were found to be required for growth in human serum.
The conclusion from the article was that nucleotide biosynthesis and carbohydrate metabolism are critical for the survival of _E. faecium_ in the blood stream (Zhang et al. 2017). During this genome analysis project it was found that three types of Phosphoribosylformylglycinamidine were more upregulated by serum than rich medium. Phosphoribosylformylglycinamidine is an enzyme connected to purine metabolism, which is the same the function that the article by Zhang et al. (2017) stated as required for growth in human serum. However, further analysis of the samples would have to be done to confirm the conclusion in the article.     

### Assembly evaluation
In the article by Zhang et al. (2017), 5 contigs were found when the contigs with low-coverage had been discarded. In this analysis 9 contigs were found, which means that there were more contigs that needed to be aligned to get a complete assembly. Since a good assembly will have a low number of contigs, the aim in further analyses could be to get the same number of contigs as in the article.

When looking at the result from the synteny check (BLASTn), the assembled genome and the reference genome have two long sequences with ~99% identical matches. The first sequence is 137662 bp and has 99.98% identical matches and the second sequence is 102692 bp and has 99.82% identical matches. The high percentage with identical matches indicates a high quality of the assembly.

### Annotation
In the article written by Zhang et al. (2017), 3095 predicted coding sequences were found in the chromosome and plasmids taken together. In the analysis 3118 coding sequences were found.
    