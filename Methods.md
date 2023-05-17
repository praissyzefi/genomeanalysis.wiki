# Reads preprocessing (Trimmomatic)
raw data:
-trimmed DNA 
-untrimmed RNA

reason: 
-trim RNA to get rid of adapters that are attached to the ends of the sequences
-get rid of the low-quality reads.

trim RNA: SRR4342137 and SRR4342139 ( forward and reverse strands) 

Parameters:

Paired-end mode (PE)
phred33 quality score
ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10
LEADING:3
TRAILING:3
SLIDINGWINDOW:4:15
MINLEN:36
Example for SRR4342137:
wrong
````
output=/home/camil/private/trimmed_RNA
raw_RNA=/proj/g2020008/4_Thrash_2017/RNA_untrimmed

java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE -threads 2 -phred33 -trimlog \
${output}/trimlog_SRR4342137 \
${raw_RNA}/SRR4342137.1.fastq.gz ${raw_RNA}/SRR4342137.2.fastq.gz \
${output}/SRR4342137_1_paired.fastq.gz ${output}/SRR4342137_1_unpaired.fastq.gz \
${output}/SRR4342137_2_paired.fastq.gz ${output}/SRR4342137_2_unpaired.fastq.gz \
ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10 \
````
output: a new set of reads (trimmed) in .fastq format.

# Reads quality control (FastQC)
reason: quality assessment of the reads to check if data is of good quality ( pre and post trimmomatic)

Example for trimmed DNA:
````
output=/home/camil/private/Genome_Analysis_Paper_4/analyses/1_assembly/1_1_reads_quality_control
raw_DNA=/proj/g2020008/4_Thrash_2017/DNA_trimmed

fastqc -o ${output}/DNA_trimmed ${raw_DNA}/*.fastq.gz
cd ${output}/DNA_trimmed
unzip '*.zip'
rm *.zip
multiqc .
````

output: HTML report that summarises FastQC output.

# Metagenome assembly (Megahit)
reason: assembling good quality reads into contigs
we are pooling the reads from both oxic and hypoxic environments because we are handling DNA, which means that the type of environment is not giving bias to our assembly and it will also help to assemble since there will be more reads.

Parameters (for advanced usage):

--kmin-1pass
--k-min 65
--k-max 105
--k-step 10
Example:


````
#command
megahit -1  SRR4342129_1.paired.trimmed.fastq.gz,SRR4342133_1.paired.trimmed.fastq.gz  -2 SRR4342129_2.paired.trimmed.fastq.gz,SRR4342133_2.paired.trimmed.fastq.gz -o megahit_2129_and_2133_output --kmin-1pass --k-list 21
````

output: contigs in fasta format (.fa)

# Binning (Metabat)
reason: since we use a metagenome, the assembled contigs, belong to different organisms, hence the need to classify those contigs (binning).

Example:
```
#command
contigs=/home/prze1839/genome_analysis/DNA/megahit_2129_and_2133_output
output=/home/prze1839/genome_analysis/DNA
metabat2 -t 2 -i ${contigs}/final.contigs.fa -o ${output}/metabat2_results
````
output: bins in fasta format .faa

# Assembly evaluation (MetaQuast)
reason: The assembly then needs to be evaluated in order to check the quality. We want to make statistics with the number of contigs, the length of the assembly, the length of the largest contig, and also statistics like N50 or N90.


Example:
````
#command

metaquast.py -t 2 /home/prze1839/genome_analysis/DNA/megahit/final.contigs.fa -o /home/prze1839/genome_analysis/DNA/MetaQuast_results/assembly_evaluation --max-ref-num 0
````

output: HTML reports (report.html + icarus.html).

# Binning evaluation (CheckM)
reason: check the quality of the bins (like the completeness and the contamination) 

Parameters:

-x fa
--reduced_tree
Example:
````
#command
bins=/home/prze1839/genome_analysis/DNA/metabat/metabat_fasta_files
output=/home/prze1839/genome_analysis/DNA/CheckM
checkm lineage_wf -t 8 -x fa --reduced_tree ${bins} ${output}
````
output: table with genome statistics along with other files.

# Functional annotation (Prokka)
reason:  annotate the bins to predict what genetic elements it encodes.
Example (for bin 4):
````
# commands
output=/home/prze1839/genome_analysis/DNA/Prokka_results
input=/home/prze1839/genome_analysis/DNA/metabat_fasta_results

prokka --outdir ${output}/bacteria/Prokka_results4 --prefix metabat2_results ${input}/metabat2_results.4.fa
````
output: series of files. we use mainly the .faa and .gff files.

# Mapping + Post mapping analyses (BWA + Samtools)
reason: to map the RNA to those genomes in order to know about the expression of the genes
To find differences between the expression of the genes in a hypoxic or oxic environment.

Example (here for bin 1):
````
# Your commands
bins=/home/prze1839/genome_analysis/DNA/Prokka/bacteria/fna_files
trimmed_RNA=/home/prze1839/genome_analysis/RNA
output=/home/prze1839/genome_analysis/DNA/Mapping_Analysis

bwa index $bins/metabat2_results1.fna
bwa mem -t 2 $bins/metabat2_results1.fna $trimmed_RNA/SRR4342137.1.fastq.gz $trimmed_RNA/SRR4342137.2.fastq.gz > $output/temp.sam
samtools view -u -b $output/temp.sam > $output/tmp.bam
samtools sort $output/tmp.bam > $output/s1_sorted_b1.bam
````
The output here is a .bam file.

# Read counting (Htseq)
reason: after mapping RNA to bins, to know how many reads are mapped to genetic features (genes) and which ones.

Parameters:

-f bam
-r pos
-t CDS
-i ID
Example:
````
# command
gff_file_dir=/home/prze1839/genome_analysis/DNA/Prokka/bacteria/gff_files
bam_file_dir=/home/prze1839/genome_analysis/DNA/Mapping_Analysis/sorted_bins/s1_sorted_bins
out_dir=/home/prze1839/genome_analysis/DNA/Read_Counting

for gff in $gff_file_dir/*.gff
do
        sed '/^##FASTA/Q' $gff > $gff.nofa
done

for bin in b1 b2 b3 b4 b5 b6;
do
        htseq-count -f bam -r pos -t CDS -i ID --stranded=no $bam_file_dir/s1_sorted_${bin}.bam $gff_file_dir/${bin}.gff.nofa > $out_dir/${bin}_count_s1.out
done
````

# Phylogenetic placement (PhyloPhlan)
reason: to know exactly what organisms we are working with and to place our bins in a phylogenetic tree.

Example:
````
#commands
output=/home/prze1839/genome_analysis/DNA/Phylophlan
configs=~/genome_analysis/DNA/envs/configs
cd $outdir

phylophlan -i /home/prze1839/genome_analysis/DNA/Phylophlan/prokka_files -d phylophlan --diversity high --min_num_entries 1 -f $configs/supermatrix_aa.cfg
````
output:Newick tree.
