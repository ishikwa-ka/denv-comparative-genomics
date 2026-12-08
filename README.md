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

## Main findings and visualization
### 1. GC content variation along the genome 
Guanine-Cytosine content was calculated using a 200 nt sliding window with a step size of 50 nucleotides, a bigger or smaller window would impose problems while analyzing such a big genome like this one (100.700 nt). If it's too small, the graphic could present a lot of "visual noise", with intertwined peaks making it impossible to read.  If it's too big, the smaller regions could be lost during the visualization. 

![GC content variation](dengue_gc_content.png) 

Note the GC content increasing over 50% around the position 10.000 at the end of the genome, this is because the region codes for stem-loops, which are important structures for the virus, as they are used for RNA replication.   


### 2. Global polyprotein identification 
After identifiying the main ORF (approximately 3.390 aa), the global pairwise alignment showed an identity between serotypes around 65% to 75%, with a major evolutionary coincidence between DENV1 and DENV3.

![Identity heatmap](dengue_identity_heatmap.png) 

### 3. Amino acid conservation level 
The analysis made with windows of 50 aa using DENV1 as a reference, resulted in hypervariable regions between the positions 1.100-1.500 aa. With the local identity plumeting towrads 30-45%, matching with transmembrane proteins such as NS2A and NS2B, which are the most tolerant of mutations. Another interesting finding, is that between the positions 1.700-2.000 aa and 2.900-3.300 sequence identity exceeds 90-98%, corresponding to viral enzymes like helicase (NS3) and RNA-dependent RNA polymerase (NS5).

![Comparative analysis](dengue_conservation_profile.png) 
