AIM 
The project is based on the article “Metabolic roles of uncultivated Bacterioplankton Lineages in the Northern Guld of Mexico ‘ Dead Zone’” which was published on September 12th 2017. It focuses on the ‘dead zones’ which are basically …. In the continental shelf of the northern Guld of Mexico. 
The goal…
ANALYSES
The main analyses used in the paper are 
	Sequencing DNA and RNA from samples using Illumina sequencing 
	Trimming and Binning of reads
	Quality check of assembly and bins 
	Metagenome assembly
	Annotation 
	Determination of phylogeny of bins 
	Taxonomic assignments of reads 
	Analysis of expression levels of factors 

METHODS AND SOFTWARE USED ( and their respective working time )

| ANALYSIS STEP	| SOFTWARE USED | 	INPUT DATA FORMAT | APPROXIMATE RUNNING TIME |
|------------|----------|--------|---------|
|Sequencing DNA and RNA (separately)|Illumina sequencing|Purified DNA and RNA 	|   |
|Quality control of the reads |	FastQC	| FASTQ	| ~ 15 min|
|Trimming of reads (DNA)	| Trimmomatic | - | - |	
|Quality check |	CheckM| FASTA| 	~ 2 hours |
|Binning of reads |Metabat|FASTA	|~ < 30 min|  
|Metagenome assembly| Megahit	| FASTQ|~ 6 hours|
|Annotation |Prokka|FASTA|~ 1 hour|
|Phylogenetic analysis of bins|PhyloPhlan|Genome file + Fasta file|~ 6 hours|
|Mapping/ alignment |BWA |FASTA / FASTQ| ~ 4 – 6 hours|
|Read counting	|HTSeq|	Aligned reads| -|

TIME FRAME OF THE PROJECT ( will be updated as we work on the project )

|Day | Metagenomics | Steps|
|-- | -- | --|
|29/03| Project Plan | - |  
|| Quality control of reads |  |
|| Binning |  |
|| Metagenome assembbly| |
|| Quality control of reads + binning assessment |  |
|| Mapping/ Alignment |  |
|| Phylogenetic analysis | |
|| Read counting | |

