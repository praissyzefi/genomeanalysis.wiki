# Reads preprocessing (Trimmomatic)
raw data:
-trimmed DNA 
-untrimmed RNA

reason: 
-trim RNA to get rid of adapters that are attached to the ends of the sequences
-get rid of the low-quality reads.

Here we are using Trimmomatic to trim our RNA (SRR4342137 and SRR4342139), here is a [tutorial](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf).

Parameters:

Paired-end mode (PE)
phred33 quality score
ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10
LEADING:3
TRAILING:3
SLIDINGWINDOW:4:15
MINLEN:36
Example for SRR4342137:
''''
output=/home/camil/private/trimmed_RNA
raw_RNA=/proj/g2020008/4_Thrash_2017/RNA_untrimmed

java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE -threads 2 -phred33 -trimlog \
${output}/trimlog_SRR4342137 \
${raw_RNA}/SRR4342137.1.fastq.gz ${raw_RNA}/SRR4342137.2.fastq.gz \
${output}/SRR4342137_1_paired.fastq.gz ${output}/SRR4342137_1_unpaired.fastq.gz \
${output}/SRR4342137_2_paired.fastq.gz ${output}/SRR4342137_2_unpaired.fastq.gz \
ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10 \
LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
''''
The output of Trimmomatic is a new set of reads (now trimmed) in .fastq format.

# Reads quality control (FastQC)
reason: quality assessment of the reads to check if data is of good quality ( pre and post trimmomatic)

This quality control is made with a software called FastQC, here is a [tutorial](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/). Here no particular parameters are needed. Now the output of this software is spread across different folders, therefore we are using MultiQC to summarise this output in one single HTML report.

Example for trimmed DNA:

output=/home/camil/private/Genome_Analysis_Paper_4/analyses/1_assembly/1_1_reads_quality_control
raw_DNA=/proj/g2020008/4_Thrash_2017/DNA_trimmed

fastqc -o ${output}/DNA_trimmed ${raw_DNA}/*.fastq.gz
cd ${output}/DNA_trimmed
unzip '*.zip'
rm *.zip
multiqc .
The output here is one HTML report that summarise the FastQC output.

# Metagenome assembly (Megahit)
reason: assembling good quality reads into contigs

Here we are using Megahit to assemble our DNA reads into contigs, here is a [tutorial](https://github.com/voutcn/megahit). Here we are pooling the reads from both oxic and hypoxic environments because we are handling DNA, which means that the type of environment is not giving bias to our assembly and it will also help assembling since there will be more reads.

Parameters (for advanced usage):

--kmin-1pass
--k-min 65
--k-max 105
--k-step 10
Example:

raw_DNA=/proj/g2020008/4_Thrash_2017/DNA_trimmed
output=/home/camil/private/Genome_Analysis_Paper_4/analyses/1_assembly

megahit --kmin-1pass --k-min 65 --k-max 105 --k-step 10 -1 \
${raw_RNA}/SRR4342129_1.paired.trimmed.fastq.gz,${raw_RNA}/SRR4342133_1.paired.trimmed.fastq.gz -2 \
${raw_RNA}/SRR4342129_2.paired.trimmed.fastq.gz,${raw_RNA}/SRR4342133_2.paired.trimmed.fastq.gz -o \
${output}/1_2_metagenome_assembly/
The output here are contigs in fast format (.fa)

# Binning (Metabat)
reason: since we use a metagenome, the assembled contigs 
***
belong to different organisms, hence the need to classify those contigs (binning).

We are using Metabat for the binning of our contigs, here is a [tutorial](https://bitbucket.org/berkeleylab/metabat/wiki/Home). The data we are using here are the pooled contigs from the assembly. Here no parameter other than the mandatory ones are needed.

Example:

contigs=/home/camil/private/Genome_Analysis_Paper_4/analyses/1_assembly/1_2_metagenome_assembly
output=/home/camil/private/Genome_Analysis_Paper_4/analyses/2_binning
metabat2 -t 2 -i ${contigs}/final.contigs.fa -o ${output}/metabat_results
The output here is bins in fasta format.

# Assembly evaluation (MetaQuast)
reason: The assembly then needs to be evaluated in order to check the quality. We want to make statistics with the number of contigs, the length of the assembly, the length of the largest contig, and also statistics like N50 or N90.

Here we are using MetaQuast from Quast, here is a [tutorial](http://quast.sourceforge.net/docs/manual.html). No particular parameters were set besides the necessary ones (-o for the output directory, -1 for the forward strand and -2 for the reverse strand). The data used here is not the contigs but the bins (composed of contigs), this will not be a problem for the assessment of the assembly quality since we are still handling fasta files of contigs.

Example (NB: here 'input' is used to qualify both the input and the output because the bins are in this folder and the assembly evaluation will be in a folder next to the bins):

input=/home/camil/private/Genome_Analysis_Paper_4/analyses/2_binning/
raw_DNA=/proj/g2020008/4_Thrash_2017/DNA_trimmed/

metaquast.py -t 2 ${input} -o ${input}2_2_assembly_evaluation \
-1 ${raw_DNA}*_1.paired.trimmed.fastq.gz -2 ${raw_DNA}*_1.paired.trimmed.fastq.gz
The output here is a series of files but the important ones are HTML reports (report.html + icarus.html).

# Binning evaluation (CheckM)
reason: check the quality of the bins (like the completeness and the contamination) 

Here we are using CheckM to assess the quality of our bins, here is a [tutorial](https://github.com/Ecogenomics/CheckM/wiki/Quick-Start)

Parameters:

-x fa
--reduced_tree
Example:

bins=/home/camil/private/Genome_Analysis_Paper_4/analyses/2_binning
output=/home/camil/private/Genome_Analysis_Paper_4/analyses/3_binning_assessment_annotation/3_1_binning_evaluation
checkm lineage_wf -t 4 -x fa --reduced_tree ${bins} ${output}
Here the output is notably a table with genome statistics along with other files.

# Functional annotation (Prokka)
reason:  annotate the bins to predict what genetic elements it encodes.

Here we are using Prokka, here is a [tutorial](https://github.com/tseemann/prokka#invoking-prokka). Here we are placing the annotated genomes in a file corresponding to it's domain (bacteria or archaea) estimated by the previous step with CheckM. Here we don't have to run any particular parameter apart from the mandatory ones.

Example (here for bin 2):

output=/home/camil/private/Genome_Analysis_Paper_4/analyses/3_binning_assessment_annotation
input=/home/camil/private/Genome_Analysis_Paper_4/analyses/2_binning

prokka --outdir ${output}/bacteria/bin_2 --prefix bin_2 ${input}/bin_2.fa
The output of this analysis is a series of files for each bin but the most notable ones are the .faa and .gff files.

# Mapping + Post mapping analyses (BWA + Samtools)
reason: to map the RNA to those genomes in order to know about the expression of the genes
To find differences between the expression of the genes in a hypoxic or oxic environment.

Here we are using the software BWA (here is a [tutorial](http://bio-bwa.sourceforge.net/bwa.shtml)) to map the RNA to the bins and then we use Samtools to change the .sam files to .bam files which are less voluminous.

Example (here for bin 1 in an oxic environment):

bin=/home/camil/private/Genome_Analysis_Paper_4/analyses/2_binning
trimmed_RNA=/home/camil/private/trimmed_RNA
output=/home/camil/private/Genome_Analysis_Paper_4/analyses/4_rna_mapping

bwa mem -t 2 ${bin}/bin_1.fa ${trimmed_RNA}/SRR4342137_1_paired.fastq.gz ${trimmed_RNA}/SRR4342137_2_paired.fastq.gz > ${output}/bin_1_mapped_2137.sam
samtools view -S -b ${output}/bin_1_mapped_2137.sam > ${output}/bin_1_mapped_2137.bam
samtools sort ${output}/bin_1_mapped_2137.bam > ${output}/bin_1_mapped_2137_sorted.bam
rm ${output}/bin_1_mapped_2137.sam
rm ${output}/bin_1_mapped_2137.bam
The output here is a .bam file.

# Read counting (Htseq)
reason: after mapping RNA to bins, to know how many reads are mapped to genetic features (genes) and which ones.

Here we are using Htseq to count the reads, here is a [tutorial](https://htseq.readthedocs.io/en/release_0.9.1/count.html#count).

Parameters:

-f bam
-r pos
-t CDS
-i ID
Example:

bam_file_dir=/home/camil/private/Genome_Analysis_Paper_4/analyses/4_rna_mapping
gff_file_dir=/home/camil/private/Genome_Analysis_Paper_4/analyses/3_binning_assessment_annotation/3_2_functional_annotation
output=/home/camil/private/Genome_Analysis_Paper_4/analyses/5_read_counting

htseq-count -f bam -r pos -t CDS -i ID --stranded=no \
${bam_file_dir}/${bin}_mapped_2137_sorted.bam \
<(sed '/##FASTA/,$d' ${gff_file_dir}/archaea/${bin}/${bin}.gff) \
> ${output}/${bin}_count_2137.out
Here the output is containing genetic elements with the number of time it appears, however the name is not given and we have the ID (for example: FAMFBBNH_00001 6). In order to get the names of those elements, I wrote a script that changes the ID for the name of the element and writes out the list of the top 20 most expressed elements with the number of expressed and not expressed elements, for each bin and oxic/hypoxic environment.

# Phylogenetic placement (PhyloPhlan)
reason: to know exactly what organisms we are working with and to place our bins in a phylogenetic tree.

Here we are using PhyloPhlan to place the bins, here is a [tutorial](https://bitbucket.org/biobakery/biobakery/wiki/phylophlan#rst-header-phylogenetic-tree-building-with-any-sets-of-genomes).

Example (NB: here not all steps to the script are put, only the execution command):

phylophlan.py -t -i metagenome --nproc 2
The output here is a Newick tree. It is quite a big tree, therefore we have to use a visualisation tool that allows a circular representation, which was found on the Interactive Tree of Life website ([link](https://itol.embl.de/))
***
