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
![image](https://github.com/praissyzefi/genomeanalysis/assets/94395382/bcebefad-5671-406f-97ee-e0b8359196fc)


## Reads Quality Control and Preprocessing
The first step of analyzing the raw data is checking its quality. Both the DNA and RNA data were run through FastQC[[1]](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) to evaluate its quality. The metagenome sequences used in this project were sequenced using Illumina (Paired.fastqc files). Post QC the RNA was trimmed using the tool Trimmomatic[[2]](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) which removed out the following

- adapter sequences
- the leading and trailing bases with quality below 3
- sequences where the average quality per base is below 15 in a 4-base wide sliding window
- all reads shorter than 36 bases.

## Example:
### Trimmed DNA 

SRR4342129_1.paired.trimmed_fastqc - per base sequence quality 
![image](https://github.com/praissyzefi/genomeanalysis/assets/94395382/e58a9179-eed6-4b00-b596-3df2898ecf1a)

### Trimmed RNA 

RNAtrim_1_paired_4342137_fastqc - per base sequence quality
![image](https://github.com/praissyzefi/genomeanalysis/assets/94395382/24cd1ad9-0435-4873-89c6-b34e70803de4)



What is the structure of a FASTQ file?

> It is a text-based file that uses 4 lines per sequence. These 4 lines include the sequence identifier, the raw sequence letters, "+" with the same sequence identifier as the first, and the quality values for the sequence in the second line (in ASCII characters).

How is the quality of the data stored in the FASTQ files? How are paired reads identified?

>The quality is stored as ASCII characters, where each character depicts a different Q score. The paired reads have the same file name with an >indicator at the end of the name. The forward and reverse reads are indicated with a 1 and 2 with the sequence title respectively.

How is the quality of your data? 
>All the DNA and RNA sequences are of good quality. The Q scores indicate the same. The scores lie between 30 to 40

How many reads have been discarded after trimming?

> The RNA before trimming sums up to a total of 13,04,686 sequences, which is reduced to 7,98,024. On the whole 5,06,662 sequences have been discarded.

How can this affect your future analyses and results?

>As a result of the removal of adapters and poor base calls, the results would improve. It would produce more accurate and be less prone to incorrect >findings. With a smaller transcriptome or fewer expressions, however, the loss of so much data would also have an impact on the findings. The quantity >of reads and the quality of the reads are thus trade-offs. The output would still have most of the reads even if a significant amount of the data were >eliminated. Therefore, it shouldn't have a significant negative impact on the analyses.

How is the quality of your data after trimming?

>The quality depends on the Phred scores(Q). Any sequence with a score of 20 is considered a bad quality. In this case, the scores lie in the range of >29-40, which states that the quality of the sequences are good.

What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?

>The issues can be due to various set of sequence repeats. Primers, adapters sequences are attached to the reads during the amplification and >sequencing and they need to be removed before running any kind of analysis. Accumulation of these short reads could deplete the sequence quality and >even further in the analysis they may interfere with the results. These reads may affect the mapping and alignment of the sequences further down the >analysis. Hence these reads need to be trimmed before the start of analysis.

What do the LEADING, TRAILING and SLIDINGWINDOW options do?

>LEADING: delete all bases at the beginning of a sequence which is N or below a quality threshold that the user defines
>TRAILING: delete all bases at the end of a sequence which is N or below a quality threshold that the user defines
>SLIDINGWINDOW: scan the reads with a sliding window whose size is defined by the user, calculating the average score and cutting when the average >quality per base drops below the quality score defined by the user.

### Conclusion
The DNA that had been trimmed already had sufficient quality. The FastQC analysis revealed that the untrimmed RNA's quality was insufficient for further processing. The read quality have much improved after trimming. In comparison to unpaired reads, coupled reads have higher quality.

## Metagenome Assembly

ts_and_outputs/megahit_script.sh)

This analysis is to perform the DNA assembly. The forward and reverse trimmed sequence needs to be assembled to obtain a whole genome, which is used for the further analysis to predict the set of species present in the sample[[3]](https://github.com/voutcn/megahit). The parameters used for the assembly are as follows.

--kmin-1pass
--k-list 69,79,89

What intermediate steps generate informative output about the assembly?

>For files in the folder intermediate_contigs: kK.contigs.fa contains the contigs assembled from the de Bruijn graph of order-K, they can be converted >to a SPAdes-like FASTG file for visualization. kK.addi.fa contains the contigs assembled after iteratively removing local low coverage unitigs in the >de Bruijn graph of order-K. kK.local.fa contains the locally assembled contigs for k=K. kK.final.contigs.fa contains the stand-alone contigs for k=K; >if local assembly is turned on, the file will be empty.

How many contigs do you expect? How many do you obtain?

>The expected results are the one provided in the research article i.e, 28,080 contigs, totaling 217,715,956 bp. Of these, 303 contigs were over 50 >kbp, 72 were over 100 kbp, and the largest contig was just under 495 kbp. And the obtained results are
>326499 contigs, total 235744011 bp, min 200 bp, max 158764 bp, avg 722 bp, N50 810 bp.

What is the difference between a ‘contig’ and a ‘unitig’?

>Contigs are segments of DNA that represent a DNA region when they are overlapped, contigs consist of one or more unitigs . Unitigs are a type of >contig consistent with all the data: reads, overlaps and mate constraints.

What is the difference between a ‘contig’ and a ‘scaffold’?

>A scaffold is a collection of contigs that has been arranged and given distances between each contig. Each gap distance is calculated using mate pairs >that span the gap and are anchored in neighboring contigs.

What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small k-mer? And a big k-mer?

>A k-mer is a subsequence of length k contained inside a biological sequence. The structure of an assembly is highly based on the k-mer size. Small k->mers produce short contigs with lots of connections and large k-mers result in longer contigs with fewer connections. For this reason, the ideal k-mer >size depends on the sequence length (in this case 50-101 pb), a good k-mer size for a sequence with 100 pb can be k-mer ~ 60 . Megahit can conduct the >assembly multiple times with different k-mers, in this case k-list 69,79,89 were used.

Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

>Before executing the assembly, the read-correction step of the procedure involves finding and fixing faults in the sequencing reads. The goal of this >stage is to decrease errors like base substitutions, insertions, and deletions in order to increase read accuracy.In the read-correction process, the >reads are typically analyzed and compared to a reference genome or a set of high-quality reads. To discover and correct errors based on patterns, >statistical models, or other heuristics is the main principle behind read correction, which can be accomplished using a variety of algorithms and >techniques.

How different do different assemblers perform for the same data?

>Different assemblers can vary in their performance when applied to the same data. The performance differences can arise from various factors, >including algorithmic approaches, Software maturity, Parameters and evaluation metrics.

Can you see any other letter apart from AGTC in your assembly? If so, what are those? 
>No different characters than AGTC were observed, but if there were different characters does would represent an "ambiguous nucleotide", a gap or just >"N" for any base.

### Conclusion
Although successful, the metagenome assemblies generated more contigs of shorter length than the assembly in the article. As opposed to using all six DNA sequence files as was done in the paper, only one sample was used for each assembly, which was predicted. The values for k that are selected have a significant impact on the assembly's quality. To ensure good findings, our two DNA samples were given the same values as Thrash et al. utilized. Reduced k- or k-step values would have lengthened computation time but maybe increased average contigs length.

## Binning
[Metabat](httnd_outputs/metabat_script.sh)

After assembly, the organisms present in the sample needs to be distinguished and placed in separate bins based on their similarity. The software tool Metabat, which integrates empirical probabilistic distances of genome abundance and tetranucleotide frequency, was employed for this task. The input were fasta files and the output that were fasta files as well[[4]](https://bitbucket.org/berkeleylab/metabat/wiki/Home). The output was 26 bins.

Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?

>Contig coverage informs you of the typical number of reads that were made available for each base inside a contig. The nucleotide sequence in a contig >was validated by numerous reads, indicating excellent coverage. It can help you determine how much you can rely on your contigs and, hence, your >assembly. Tetranucleotide frequency displays how frequently a particular sequence of four bases (such as AATG or GCGC) can be found in a genome. These >short DNA pieces frequently deviate from the anticipated frequency in closely related species, making it possible to compare genomes without first >aligning them.

Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.

check

Do the numbers add up? Is this expected? What does it mean?

>There are far fewer contigs in the bins than there are overall in the assembly. This is a result of the filters employed when MetaBat was operating. >The minimum length requirement of 2500 bp caused a large number of contigs to be discarded. In addition, the minimum total effective mean coverage of >a contig for binning was set to 1, the minimum mean exposure of a contig in each library was set to 1, and the threshold for 'excellent' contigs to be >considered in account for binning was set at 69,79 and 89. More contigs are removed for the binning the higher the values for these parameters are.

### Conclusion
When it comes to the quantity of bins detected, MetaBat performs better than other tools as a tool for metagenome binning. The software's inability to generate extra bins could possibly be explained by the low length of several contigs in our assembly. Since the average contig lengths and contig coverage would have been larger, a better assembly that utilized all DNA sequence data most likely would have also yielded more bins.

Assembly Evaluation

check 
[Metaquast](https://github.com/PrasannaVenkat04/Genome-Analysis/blob/main/scripts_and_outputs/metaquast_script.sh)

Metaquast measures the quality of a newly produced genomic assembly. It takes numerous assemblies and can operate both with and without a reference genome to compare against. Reference sequences are compared to the contigs that the assembly generates. Input is the final assembled fasta files and the output is fasta files and html reports on the data.

| | final.contigs|
|--------|-------|
|# contigs(>= 0 bp) |1124397|
|# contigs (>= 1000 bp) |25199|
|# contigs (>= 5000 bp) |61|
|# contigs (>= 10000 bp) |0|
|# contigs (>= 25000 bp) |0|
|# contigs (>= 50000 bp) |0|
|Total length (>= 0 bp) |400342908|
|Total length (>= 1000 bp) |36607889|
|Total length (>= 5000 bp) |364298|
|Total length (>= 10000 bp) |0|
|Total length (>= 25000 bp) |0|
|Total length (>= 50000 bp) |0|
|# contigs |154533|
|Largest contig |9147|
|Total length |121709618|
|GC (%) |51.16|
|N50 |762|
|N75 |600|
|L50 |53302|
|L75 |98685|
|# N's per 100 kbp |0.00|


What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

>The N50 (N90) value is an important evaluation of the assembly. It gives the lowest contig length needed to cover 50% (90%) of the metagenome. For >this assembly it means, all contigs of length 1269 bp or higher cover half the genome. N50 is a very reliable indicator and should be preferred over >measures like the number of contigs or average contig size because the former often contain numerous little contigs while the latter gives greater >weight to long contigs. The number of ORFs, a surrogate for the number of genes, cannot provide very much about the quality of a de novo assembly >because the predicted number is unknown. The ability to assess the genome's completeness is additionally hindered by the absence of a reference >genome[[5]](https://quast.sourceforge.net/docs/manual.html).

How does your assembly compare with the reference assembly? What can have caused the differences?

>The sample thats been analysed in the project is one part compared to the huge dataset analysed in the article. Hence the number of contigs obtained >is very small and also the coverage is low.

Why do you think your assembly is better/worse than the public one?

>The analysis in the article is the better one, because of the size of the dataset. The large data makes the results more statistically sound and >stable compared to results obtained in the project with small data.

When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes. Is this expected? Does that mean your assembly is bad? Why?

>The reference genomes that Metaquast used may not have been a good match for our assembly because the tool employs a predetermined amount of >databases. This is predicted given that our samples contained uncultivated bacteria, which means that it's feasible that the genomes in our samples >aren't yet publicly accessible in databases. So, it's not necessarily a bad thing that our assembly is bad.

### Conclusion
The evaluation was performed using MetaQuast, and the results show that there are very few aligned bases or contigs, which is not surprising considering the origin of our reference genomes. Low alignment numbers to the reference genomes were anticipated given that the sample likely contained mostly uncultivated bacteria. The results of MetaQuast could be enhanced (i.e., have more alignments) by selecting the reference genomes independently. It is challenging to assess the quality of a de novo metagenome from a mostly unstudied ecosystem up until now.

Binning Evaluation
[Che
ckM](https://github.com/PrasannaVenkat04/Genome-Analysis/blob/main/scripts_and_outputs/checkm_script.sh)

When working with metagenomes, CheckM offers a set of tools for evaluating the quality of genomes. It provides you with a number of fundamental genome/bin statistics, estimates the completeness and contamination, and provides you with a rough taxonomic ID. This tool produces report files and accepts fasta files as input[[6]](https://github.com/Ecogenomics/CheckM/wiki/Quick-Start).

CheckM Result:


IMAGE 



How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?

>Using the amount of marker sets, CheckM calculates the genome's degree of completion while bearing in mind that not all of the marker sets may be >recognized. Estimates of genome contamination are based on the number of multicopy marker genes found in each marker collection. Since we are just >evaluating the bins using a small number of genomes and marker genes and taking into account the fact that some of the species haven't been sequenced >before, these results might not accurately reflect the situation.

What is the difference between the estimates of “contamination” and “heterogeneity”?

>With only the multicopy marker genes that are above an amino acid threshold, heterogeneity is estimated to demonstrate how phylogenetically distinct >the contamination samples are. These marker pairs with extremely similar sequences are thought to originate from very related organisms.

How precise are the taxonomic ID’s you initially got?

>All the bins contains Kingdom, but eom has even class.

Is it useful to have a rough ID of your assembled genome? Why?

>A preliminary ID might be quite useful to learn the species makeup because we are working with metagenomes. The information about the family is still >important even if we don't get to the species category. Additionally, when we contrast our results with the phylogenetic placement when we perform >Phylophlan, we will learn more information.

### Conclusion
Out of the obtained bins, almost all the bins are expressing low contamination values. Over all more than half of the bins are almost complete.Because of the generality of the phylogenetic placements and the fact that nothing unexpected has emerged, a judgment of the lineage prediction is not really attainable just yet. If there had been more time, it would have been helpful to compare the bin quality with the results of a different metagenome binning program.

Functional Annotation
[Pro
kka](https://github.com/PrasannaVenkat04/Genome-Analysis/blob/main/scripts_and_outputs/prokka_script.sh)

A tool pipeline called Prokka includes many techniques for annotating prokaryotic genomes. Through the prediction and identification of genetic components encoded in the genome, it integrates structural and functional annotation[[7]](https://github.com/tseemann/prokka#invoking-prokka). This program outputs gff files among other things from input fasta files.The parameters used were:

--kingdom: the default setting is bacteria, but in same cases it was specified to be archaea.
--prefix: file name output.

What types of features are detected by the software? Which ones are more reliable a prior?

>The software gives information on contigs, bases, CDS, rRNA, tmRNA, tRNA, and repeat regions. The most reliable ones might be the RNAs since those are >encoded by highly conserved regions, and would be less susceptible to change.

Why is it more difficult to do the functional annotation in eukaryotic genomes?

>Unlike bacterial genomes, eukaryotic genomes have introns, exons, and several repetitive regions. Because of these traits, it is difficult to >determine how many proteins will be produced from the number of exons in eukaryotes because we need to search for the ORF. Eukaryotes' upstream >genomes are variable as well. All of these add to the process of annotation's little complexity.

How can you evaluate the quality of the obtained functional annotation?

>To see if the outcomes are relatively similar and consequently if they can be believed, you may always try another annotation program. Additionally, >the e-value should be considered when determining how significant the results are; the lower the e-value, the more significant the results.

How comparable are the results obtained from two different structural annotation software?

>Comparing the two programs in our situation would be challenging because we are working with a metagenome that lacks a reference genome. But if the >reference genome is annotated, comparisons of other types of data are still feasible. To achieve this, we would compare the amount of tRNA or the >matching start and end of CDSs, for example.

### Conclusion
In addition to identifying numerous coding sequence sections, Prokka's research also identified other functional annotations, such as various RNAs and repetition regions. The number of bases and the amount of CDS in a bin are clearly correlated. A significant amount is speculative since many CDS couldn't be matched with a specific protein. If time permits, this should be addressed as it presents a challenge for future expression level analyses.

Phylogenetic Placement
[Phy
lophlan](https://github.com/PrasannaVenkat04/Genome-Analysis/blob/main/scripts_and_outputs/phylophlan_script.sh)

>It is a tool that reconstructs phylogenetic trees with a high degree of resolution and accuracy using data from the entire genome. For metagenomic >analyses, it is especially recommended. PhyloXML and a Newick Tree are the outputs of this software, which takes a genome file and fasta files as >input [[8]](https://github.com/biobakery/phylophlan/wiki).

How precise are the taxonomic ID’s you got? How could you improve them? What are the implications of erroneous IDs to the analyses?

>As this part of the analysis, the output wasn't precise about taxonomy and gave a general representation of the phylogeny. Compared to checkm, this >result is more accurate.By comparing the results of several databases for the same dataset, we may arrive at a consensus taxonomic ID and increase the >reliability of the results. This information could be improved using other databases that currently exist and are specifically used for the assignment >of taxonomic IDs.When phylogenetic placement assigns a species to the incorrect taxon, the anticipated abundance of that species may increase or >decrease, which may result in incorrect assumptions about the composition of microbes when the DNA samples are further analyzed. For instance, it >could imply in this study that bacteria are discovered in the dead zone despite not being able to thrive there.

Phylophlan Result:

![image](https://github.com/praissyzefi/genomeanalysis/assets/94395382/e867b551-6d92-4b1d-bc6a-70360abbcba1)


### Conclusion
The genomes of several of the bins are closely related to one another and are part of the same clade in the tree of life. The phylogenetic placement appears to be successful because all predicted lineages from Phylophlan agree with the prediction of CheckM.

Mapping and Analysis
[BWA
/SAMtools](https://github.com/PrasannaVenkat04/Genome-Analysis/blob/main/scripts_and_outputs/bwa_script.sh)

Low-divergent sequences can be mapped using BWA against a reference genome as long as they don't have an exon-intron structure. These labs will use it frequently to map reads against assembled genomes for a variety of purposes. The most recent method, BWA-MEM, which we utilized is typically advised for high-quality queries because it is quicker and more accurate. Algorithm BWA-MEM accomplishes local alignment. It might generate several principal alignments for various sections of the query sequence. This capability is essential for lengthy sequences. Some tools, like Picard's markDuplicates, do not, however, function with split alignments.

Samtools is a collection of tools for working with alignments in the BAM format. It does sorting, merging, and indexing, enables quick read retrieval in any location, and imports from and exports to the SAM (Sequence Alignment/Map) format . utilized parameter. By mapping against the RNA readings, this software will reveal how the genes are expressed in the various bins. Additionally, the fact that our RNA reads come from both oxic and hypoxic environments will educate us of how the genes are expressed under various circumstances [[9]](https://bio-bwa.sourceforge.net/bwa.shtml).

What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?

>More problems with RNA mapping are anticipated for eukaryotic genomes/transcriptomes due to the complexity of eukaryotic protein production processes. >Correct RNA mapping in eukaryotes can be hampered by the issue of missing introns in the genome of mature mRNA. Sequencing mistakes in the DNA or RNA >could be a problem for both projects.

What do you interpret from your reads coverage differences across the genome (bins)?

>Either a difference in transcription activity or the abundance of the bins can account for the discrepancy in bin percentages. It is impossible to >determine if the variation in read coverage is caused by different DNA or somewhat different RNA levels without using DNA Mapping as a comparison.

### Conclusion
The RNA Mapping showed generally low percentages of mapped reads but also a very high variation across the bins. Low values are again expected when working with metagenomic and metatranscriptomic data for reasons explained above. Not many conclusions can be drawn here, since DNA Mapping results are necessary to interpret the RNA mapped reads correctly.

Read Counting
[HTS
eq](https://github.com/PrasannaVenkat04/Genome-Analysis/blob/main/scripts_and_outputs/htseq_script.sh)

After mapping RNA reads to a reference, you might want to know how many reads map to different genomic features (i. e. genes) or to a specific contig, for example. That’s an essential step for looking at the expression of particular genes and doing a differential expression analysis. This analysis was only done on the bins that had a contamination level lower than 11% [[10]](https://htseq.readthedocs.io/en/release_0.9.1/count.html#count).

Parameters used:

-f bam: format of the input. In our case BAM. -r pos: the alignment has been sorted by alignment position. -t CDS: feature type, which is CDS in the GFF-file (coding sequence). -i ID: GFF-attribute which will be used as feature ID. -s no: whether the data is from a strand-specific assay. The default is yes, so we change it to no.

Few Bin result

image 

Additionally, the sorted BAM-file as well as the GFF-file from the annotation were given as inputs. As Htseq will complain about nucleotide sequences being present in the GFF-file, those were removed simultaneously when running Htseq.

What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?

>Unexpressed genes: 955 Expressed genes: 549 (57,49%)

In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?

>Some of the factors might be low sequencing depth characterized by low read counts per sample, High biological Variability where complex microbial >communities, whose species composition and abundance might differ greatly between samples, are frequently the focus of metagenomic studies. Due to the >difficulty in separating genuine changes from the inherent variety in the microbial population, the high biological variability can impair the >statistical power to find differentially expressed genes.

### Conclusion
Not many interpretations are possible as the bins can't be compared to each other and because many proteins that are highly expressed aren't identified by Prokka. The identified highly expressed genes are ubiquitous and don't offer conclusions about the difference in metabolism.

References
FastQC (https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
Trimmomatic (http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)
Megahit (https://github.com/voutcn/megahit)
Metabat (https://bitbucket.org/berkeleylab/metabat/wiki/Home)
MetaQuast (https://quast.sourceforge.net/docs/manual.html)
CheckM (https://github.com/Ecogenomics/CheckM/wiki/Quick-Start)
Prokka (https://github.com/tseemann/prokka#invoking-prokka)
Phylophlan (https://github.com/biobakery/phylophlan/wiki)
BWA (https://bio-bwa.sourceforge.net/bwa.shtml)
HTSeq (https://htseq.readthedocs.io/en/release_0.9.1/count.html#count)






