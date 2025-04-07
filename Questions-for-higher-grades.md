# Genome analysis project - Lukas af Geijerstam

This github contains the code and associated information for the course project in Genome Analysis. The project is based on the paper "Systems biology of industrial oxytetracycline production in Streptomyces rimosus: the secrets of a mutagenized hyperproducer" by Beganovic et al. (2023). The paper is referred to as "Paper II" in the course material.

## **Questions for higher grades**

### **1. Reads quality control**

**Grade 4**

1. *What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?*

A FASTQ file is a file containing both a sequence read and quality scores associated to this read. It starts with information/metadata from the sequencing run, contains the sequence itself and base calling quality scores (Q/Phred scores) for each position. These are represented using ASII base 33 characters, which encode the numeric Q scores. Paired reads are identified by the FASTQ files having the same file names, with _1 and _2 extensions for the two reads. 

2. *What is read preprocessing?*

Read preprocessing involoves removing bases with low quality scores, as well as adapters and other potential sequencing artifacts. 

3. *What parameters are of interest when looking into read quality?*

A central parameter for read quality is the Q/phred score. This is a metric of the probability that a base calling is wrong - i.e. that the displayed nucleotide is incorrect. It is presented as a log-probability, meaning that a high Q score means a low error probability. Typically, a threshold of average Q score for a position over all reads such as Q=20 is set, and this is used for determining which reads to keep in trimming. Both the per-base and per-sequence Q scores are usable and informative metrics, as they say something about both the quality of reads and specific positions. 

Another parameter of interest is GC-content, which can be measured both per position across all sequences and per sequence. A high or low GC-content can often lead to sequencing-related problems, meaning this metric is interesting to analyze. 

Additionally, per sequence or per base N-content (unknown base) and sequence length distribution are parameters worth checking. 

**Grade 5**

1. *How is the quality of your data?*

With regards to the short read DNA raw data from Illumina sequencing, quality is generally quite good. The forward strand shows higher Q scores than the backward strand, both for the R7 (WT) and HP126 (mutant) strain. This is especially visible 

2. *How important is read preprocessing for downstream analyses and why?* 

3. *What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?*

### **2. Reads preprocessing**

**Grade 5**

4. *How many reads have been discarded after trimming?* 

5. *How can this affect your future analyses and results?* 

6. *How is the quality of your data after trimming?* 

7. *What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?*
