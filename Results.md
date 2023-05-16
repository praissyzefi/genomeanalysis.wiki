# Reads Quality Control
1. What is the structure of a FASTQ file?
add example from script

Each file has 4 lines per sequence/4 "fields"
The first line begins with an "@" and is followed by the name of the sequence. 
The second line is the sequence itself.
The third line starts with a "+" and will be followed by the same sequence.
The fourth line gives the quality of the sequence specified in the previous line 2.

2. How is the data quality stored in the FASTQ files? How are paired reads
identified?
For each letter in the sequence in the second line, there is a symbol in the fourth line that checks the quality of the sequence.

3. How is the quality of your data?
FastQC mean quality scores 
CHECKKKKKK + IMAGES
We can note here that the trimmed DNA has quite good quality of reads, however untrimmed RNA has several reads with poor quality (represented in red in the plot). This is why trimming the RNA had to be done (using Trimmomatic) in order to increase the quality of the reads. And it was successful, when looking at the plot for trimmed RNA, the remaining reads are of much better quality.

FastQC status check: We can see here that there are several issues in the data, for example the trimmed DNA has poor per sequence GC content and the untrimmed RNA has also a lot of problems but they were seemingly solved when we trimmed the RNA.


4. What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?
Since this graph doesn't exactly follow a normal distribution, it may be an effect of the preparation of GC content. This may be attributed to several factors like contamination or the role of effect of differences in the environment. But since we use metadata it may be due to the fact that different organisms have different GC content.

# Reads Preprocessing
1. How many reads have been discarded after trimming?
CHECK + TABLE

2. How can this affect your future analyses and results?
Trimming the reads essentially decreases the total number of reads present --> this reduces the coverage however increasing the quality of the data. Therefore, it improves the quality of mapping.

3. How is the quality of your data after trimming?
The quality of the data increases significantly after trimming since removes the reads that cannot be mapped to the reference genome.

4. What do the LEADING, TRAILING and SLIDINGWINDOW options do?

LEADING: This cuts bases off the start of a read ( if it is < threshold quality)
TRAILING:This cuts bases off the end of a read ( if it is < threshold quality)
SLIDINGWINDOW: takes a sliding window approach to trimming; starts by scanning at the 5' end and clips the read once the average quality within the window falls below a threshold

# Genome and Metagenome Assembly


