Here we discuss the findings of the analyses and the significance of the results.


## Analyses Performed 
Reads preprocessing: trimming + quality check (before and after)
Metagenome assembly
Binning
Quality check of assembly and bins
Functional annotation
Basic phylogenetic placement of bins (Taxonomic ID)
Analyses of activity (expression level) of different bins

## Directory Tree


## Reads Quality Control and Preprocessing
The first step of analysing the raw data in checking its quality. Both the DNA and RNA data were run through FastQC[[1]](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) to evaluates its quality. The metagenome sequences used in this project were sequenced using Illumina (Paired.fastqc files). Post QC the RNA was trimmed using the tool Trimmomatic[[2]](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) which removed out the following

- adapter sequences
- the leading and trailing bases with quality below 3
- sequences where the average quality per base is below 15 in a 4-base wide sliding window
- all reads shorter than 36 bases.

