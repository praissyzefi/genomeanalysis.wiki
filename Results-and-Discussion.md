# Reads Quality Control
1. What is the structure of a FASTQ file?
example: 
````
@SRR4342137.1/1 MADRID:252:C5PKHACXX:7:1101:1450:2229 length=101
GTGANTTGACATGTTGGTATTGTTTCTTCTATGTGAAGAAAGGTCTAGAAGGTGCTTACATGTATGAACCAGATCATACTCAAATCAGAGGAATGATGAAA
+SRR4342137.1/1 MADRID:252:C5PKHACXX:7:1101:1450:2229 length=101
@@@D#2=BFHFGHAFHI?FHHIIEIIIIIIIIFFHIIGEHHGGBDGHIGIII?FFHHIIIII>FHGIIIIIIIHIGHHHGHHHFFFFDEEC@ACCCCCECC
````
- Each file has 4 lines per sequence/4 "fields".
- The first line begins with an "@" and is followed by the name of the sequence. 
- The second line is the sequence itself.
- The third line starts with a "+" and will be followed by the same sequence.
- The fourth line gives the quality of the sequence specified in the previous line 2.

2. How is the data quality stored in the FASTQ files? How are paired reads
identified?

For each letter in the sequence in the second line, there is a symbol in the fourth line that checks the quality of the sequence.

3. How is the quality of your data?

FastQC mean quality scores 
-images have been added

trimmed DNA has quite good quality reads
untrimmed RNA has several reads with poor quality. 
This is why trimming the RNA had to be done (using Trimmomatic) in order to increase the quality of the reads. 
After trimming the RNA, the remaining reads are of much better quality.

FastQC status check: We can see here that there are several issues in the data, for example the trimmed DNA has poor per sequence GC content and the untrimmed RNA has also a lot of problems but they were seemingly solved when we trimmed the RNA.


4. What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?

Since this graph doesn't exactly follow a normal distribution, it may be an effect of the preparation of GC content. This may be attributed to several factors like contamination or the role of effect of differences in the environment. But since we use metadata it may be due to the fact that different organisms have different GC content.

# Reads Preprocessing
1. How many reads have been discarded after trimming?


|               |SRR4342137 | SRR4342139 |
|-------------- |------------- | ------------- |
| Input Read Pairs |1304686  | 1213040  |
| Both Surviving |834308 (63.95%)   | 700394 (57.74%)  |
| Forward Only Surviving  | 226067 (17.33%)|  192292 (15.85%)  |
| Reverse Only Surviving |  6193 (0.47%) | 4582 (0.38%)  |
| Dropped | 238118 (18.25%)| 315772 (26.03%) |


2. How can this affect your future analyses and results?

Trimming the reads essentially decreases the total number of reads present --> this reduces the coverage however increasing the quality of the data. Therefore, it improves the quality of mapping.

3. How is the quality of your data after trimming?

The quality of the data increases significantly after trimming since removes the reads that cannot be mapped to the reference genome.

4. What do the LEADING, TRAILING and SLIDINGWINDOW options do?

LEADING: This cuts bases off the start of a read ( if it is < threshold quality)

TRAILING: This cuts bases off the end of a read ( if it is < threshold quality)

SLIDINGWINDOW: takes a sliding window approach to trimming; starts by scanning at the 5' end and clips the read once the average quality within the window falls below a threshold

# Genome and Metagenome Assembly

1. What information can you get from the plots and reports given by the assembler (if you get any)?

Megahit gives the final contigs in a FASTA format, no plots or reports.

2. What intermediate steps generate informative output about the assembly?

The folder "done" gives some information about the statistics of the contigs obtained. 
````
2023-04-18 21:18:51 - 1124397 contigs, total 400342908 bp, min 200 bp, max 9147 bp, avg 356 bp, N50 353 bp
````

3. How many contigs do you expect? How many do you obtain?

````
2023-04-18 15:10:18 - Start assembly. Number of CPU threads 16
2023-04-18 15:10:18 - k list: 21
2023-04-18 15:10:18 - Memory used: 121485448396
2023-04-18 15:10:18 - Extracting solid (k+1)-mers and building sdbg for k = 21
2023-04-18 17:39:20 - Assemble contigs from SdBG for k = 21
2023-04-18 21:18:38 - Merging to output final contigs
2023-04-18 21:18:51 - 1124397 contigs, total 400342908 bp, min 200 bp, max 9147 bp, avg 356 bp, N50 353 bp
2023-04-18 21:18:52 - ALL DONE. Time elapsed: 22460.503884 seconds
````

4. What is the difference between a ‘contig’ and a ‘unitig’?

A contig is a maximum set of reads in a layout that in aggregate cover a contiguous interval.
An Unitig is a uniquely assembled subset of overlapping fragments that have no competing choices in terms of internal overlaps.

5. What is the difference between a ‘contig’ and a ‘scaffold’?

A scaffold is a maximum set of contigs in a layout that are connected together by mate-links.

6. What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?

k-mers are he sub-chains of k length contained in a character chain.
it increases the chances of all the k-mers to overlap ( visualized in the Bruijn graph)
it is a problem if they are too small --> complicated paths in graph
On the other end, having big k-mers has the benefit of having fewer paths in the graph, the construction of the genome will be easier, but the problem is that it increases the risk of k-mers not overlapping and therefore lead to a smaller number of contigs. 

7. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

Read correction improves the accuracy of the sequencing data before assembly. Through this the errors in the raw sequencing reads are identified and corrected to produce high-quality reads that can be used for subsequent assembly.

8. How different do different assemblers perform for the same data?

The assemblers affect various factors of assembly like the complexity and size of the metagenome, sequencing technology, and assembly parameters. different assemblers produce different results, when using the same data.

9. Can you see any other letter apart from AGTC in your assembly? If so, what are those?
````
cat final.contigs.fa | grep -v ">" | grep -c "[^AGTC]"
````
checked using this 
No 

# Assembly Evaluation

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

1. What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

N50; means 50% of the assembly is contained in contigs or scaffolds equal to or larger than this value.
N75 and N90; 75% and 90% of the assembly contained in the contigs/scaffolds.  
If there is a smaller value of N50; we get a higher quality of the assembly since we want a small number of contigs

2. How does your assembly compare with the reference assembly? What can have caused the differences?


3. Why do you think your assembly is better/worse than the public one?


4. When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes.

a)Is this expected?

expected result; less number of contigs that map with the reference genome since we use loosely cultivated data. Highly likely that most of our genomes might not even be present in public databases

b)Does that mean your assembly is bad? Why?

This doesn't necessarily mean that assembly is bad. Maybe it could be less accurate/precise since the reads arent easily identifiable.

# Binning
````
METABAT OUT: MetaBAT 2 (v2.12.1) using minContig 2500, minCV 1.0, minCVSum 1.0, maxP 95%, minS 60, and maxEdges 200.
6 bins (2474518 bases in total) formed. 
````

1. Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?

contig coverage = number of overlapping reads for each base in a single contig. 
high coverage; gives high quality of the bin
tetranucleotide frequency = number of times a tetranucleotide appears in a single read 
high frequency ( number of times a tetranucleotide appears); gives information on whether or not 2 contigs come from the same or different organism

2. Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.

3. Do the numbers add up? Is this expected? What does it mean?

# Binning evaluation
1. How does CheckM estimate the completeness of your genomes? And the
contamination values? Do you think this reflects the actual completeness and contamination of your genomes?

By definition, completeness is "an estimate of the fraction of genes that are expected to be there which were actually found. The contamination is based on identifying the number of single-copy genes, that should only be there once."
CheckM uses marker genes specific to a genome to get the completeness and the contamination 

2. What is the difference between the estimates of “contamination” and
“heterogeneity”?

Genome contamination = number of multicopy marker genes identified in each marker set 
Contamination = resulting from multiple strains or closely related species being binned into a single putative genome. calculated by examining the amino acid identity between multicopy marker genes. 

3. How precise are the taxonomic ID’s you initially got?

Difficult to say since we got a low number of bins and that too of low quality 

4. Is it useful to have a rough ID of your assembled genome? Why?

Maybe, since this gives a rough idea of what to expect. It doesn't necessarily have to be the right one, but it helps to anticipate the results.

# Annotation 
1. What types of features are detected by the software? Which ones are more reliable prior ones?

contigs, bases, CDS, tmRNA, tRNA, rRNA and repeat region
CHECK

2. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?

3. Why is it more difficult to do the functional annotation in eukaryotic genomes?

Due to alternative splicing in eukaryotic genomes 
A single gene might code for different proteins making it difficult to detect genes 

4. How many genes are annotated as ‘hypothetical proteins’? Why is that so? How would you tackle that problem?

steps : 
can control e-value parameter
use another database 
analyze manually hypothetical protein 


5. How can you evaluate the quality of the obtained functional annotation?

- compare it to the one of another software in order to cross the results and estimate how reliable they are
- could also check the e-value of the proteins found. Generally have lower e-value, because they belong to a genome that is not yet referenced.


6. How comparable are the results obtained from two different structural annotation software?

This method is usually useful when there is a "reference genome" ( outgroup) present.
Since we don't have that in our case, we can't say that one was better than the other.

# Post Mapping analysis 

1. What is the structure of a SAM file, and how does it relate to a BAM file?

SAM file - text file containing information about an alignment.
BAM file - binary equivalent of a SAM file is a Binary Alignment Map (BAM) file -  stores the same data in a compressed binary representation

2. What is the structure of vcf and bcf files?

VCF format=text-based format and stores the variations in a tab-separated file.
each row represents a genomic locus and each column represents a sample or annotation. The first few columns of the VCF file contain the genomic coordinates, reference allele, alternate allele(s), quality score, and filters applied to the variant call. The remaining columns contain the genotypes of each sample at the variant locus, along with any annotations.

BCF format=binary representation of the VCF format
more efficient for storing and processing large datasets. 
It stores the same information as the VCF format but in a binary format that is compressed and indexed for fast retrieval.

both represent a variant call at a specific genomic location


3. What is the difference between the variant quality, the mapping quality, and the fastq quality?

Variant quality - scores to evaluate the confidence level of a variant call (eg: SNP or an insertion/deletion ). 
gives the probability that the variant call is accurate and not a false positive. 

Mapping quality-  scores to evaluate the confidence level of a read alignment to a reference genome. 
gives the probability that the read is mapped to the correct location in the genome. 

Fastq quality - scores to evaluate the quality of the raw sequencing reads. 
gives the probability that the base call is accurate and not a sequencing error. 


#Read Counting

1. In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?

The paper highlights that evaluation of the relative expression can be done but differential expression analysis is not possible due to statistical power. reason: lack of sequencing depth. Read counts give the relative expression of genes.



#Phylophlan
1. How precise are the taxonomic ID’s you got?

the taxonomic ID's are generally more precise

2. How could you improve them?

Do something similar to a homology search to see if the ID's we have match with those in other databases

3. What are the implications of erroneous IDs to the analyses?

Erroneous IDs cause us to end up with wrong conclusions about organisms that might not even belong to a particular environment.




