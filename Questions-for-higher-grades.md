# Genome analysis project - Lukas af Geijerstam

This github contains the code and associated information for the course project in Genome Analysis. The project is based on the paper "Systems biology of industrial oxytetracycline production in Streptomyces rimosus: the secrets of a mutagenized hyperproducer" by Beganovic et al. (2023). The paper is referred to as "Paper II" in the course material.

## **Questions for higher grades**

**Grade 4**

### **Reads quality control**

1. *What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?*

A FASTQ file is a file containing both a sequence read and quality scores associated to this read. It starts with information/metadata from the sequencing run, contains the sequence itself and base calling quality scores (Q/Phred scores) for each position. These are represented using ASII base 33 characters, which encode the numeric Q scores. Paired reads are identified by the FASTQ files having the same file names, with _1 and _2 extensions for the two reads. 

2. *What is read preprocessing?*

Read preprocessing involoves removing bases with low quality scores, as well as adapters and other potential sequencing artifacts. 

3. *What parameters are of interest when looking into read quality?*

A central parameter for read quality is the Q/phred score. This is a metric of the probability that a base calling is wrong - i.e. that the displayed nucleotide is incorrect. It is presented as a log-probability, meaning that a high Q score means a low error probability. Typically, a threshold of average Q score for a position over all reads such as Q=20 is set, and this is used for determining which reads to keep in trimming. Both the per-base and per-sequence Q scores are usable and informative metrics, as they say something about both the quality of reads and specific positions. 

Another parameter of interest is GC-content, which can be measured both per position across all sequences and per sequence. A high or low GC-content can often lead to sequencing-related problems, meaning this metric is interesting to analyze. 

Additionally, per sequence or per base N-content (unknown base) and sequence length distribution are parameters worth checking.

### **Genome and Metagenome Assembly**

4. *What does it mean to assemble genomic reads and what should the output be?* 

Assembling genomic reads means putting together reads from a genome, either short or long reads, to create an entire genome assembly. Ideally, if we work with whole genome sequencing, we want the output to be the entire genome. The 

5. *What information can you get from the plots and reports given by the assembler (if you get any)?* 

6. *What intermediate steps generate informative output about the assembly?* 

7. *How many contigs do you expect? How many do you obtain?* 

8. *What are “contigs”, “unitigs” and “scaffolds”?* 

9. *Do you expect the same result between different assemblers, for the same data?* 

10. *What does it mean that coverage of a genome is 98% at depth of 40X?* 

11. *Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean?* 

### **Assembly evaluation**

12. *What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three.* 

13. *How does your assembly compare with the reference assembly? What could have caused the differences?* 

14. *Do you think your assembly is better/worse than the public one?*

### **Annotation**

18. *What is the difference between structural and functional annotation?* 

19. *What types of features are detected by the software? Would you trust the prediction of some features over others and why?* 

20. *Why is it more difficult to do the functional annotation in eukaryotic genomes?* 

21. *How can you evaluate the quality of the obtained functional annotation?*

### **Homology search**

22. *What available variants of Blast+ are out there and what type of query/database do they use?* 

23. *How relevant is the output format that you choose?*

### **Phylogenetic placement**

24. *How precise are the taxonomic IDs you got? a. How could you improve them? b. What are the implications of erroneous IDs to the analyses?*

### **Mapping**

25. *What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM instead of SAM files?* 

26. *What percentage of your reads map back to your contigs? Why do you think that is?* 

27. *What do you interpret from your read coverage differences across the genome?* 

28. *Do you see big differences between replicates?*

### **Read counting**

30. *What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?*

### **Expression analyses**

31. *If your expression results differ from those in the published article, why could it be?* 

32. *How do the different samples and replicates cluster together?* 

33. *How did you sort your differential expression results? Why?* 

34. *Do you need a normalization step? What would you normalize against? Does DESeq do it?*

**Grade 5**

### **Reads quality control**

1. *How is the quality of your data?*

With regards to the short read DNA raw data from Illumina sequencing, quality is generally quite good. The forward strand shows higher Q scores than the backward strand, both for the R7 (WT) and HP126 (mutant) strain. This is especially visible 

2. *How important is read preprocessing for downstream analyses and why?* 

3. *What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?*

### **Reads preprocessing**

4. *How many reads have been discarded after trimming?* 

5. *How can this affect your future analyses and results?* 

6. *How is the quality of your data after trimming?* 

7. *What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?*

### **Genome and Metagenome Assembly**

8. *What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?* 

9. *Some assemblers can include a read-correction step before doing the assembly. What is this step doing?*

### **Annotation**

10. *How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?* 

11. *How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?*

### **Homology search**

14. *What is the e-value and the bitscore? How do they relate to your database’s size? Do we expect low or high values of e-values and bitscores for the best blast matches?*

### **Mapping**

15. *What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?* 

16. *Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping?*

### **Expression analyses**

17. *What effect and implications does the p-value selection have on the expression results?*

18. *What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?* 

19. *What would you do to increase the statistical power of your expression analysis?*