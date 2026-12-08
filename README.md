# denv-comparative-genomics
Comparative genomic analysis and visual evaluation pipeline in python of evolutionary conservation in Denge virus serotypes (DENV1-4).

## Objective
Characterize and compare the complete reference genomes for DENV-1, DENV-2, DENV-3 and DENV-4, for GC content identification, translate the main polyprotein and mapping hypervariable regions at amino acid level. 

## Data origin
The data used in this project was taken from the public database NCBI RefSeq.
- DENV1: [GCF_000862125.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000862125.1/)
- DENV2: [GCF_000871845.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000871845.1/) (strain 16681)
- DENV3: [GCF_000866625.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000866625.1/)
- DENV4: [GCF_000865065.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000865065.1/)

## Tools and libraries 
The main language used was Python 3, using Biopython libraries such as Bio.SeqIO,Bio.SeqUtils and Bio.Align. The main data analysis was executed using Pandas and NumPy with the help of Matplotlib and Seaborn for figure visualization.
