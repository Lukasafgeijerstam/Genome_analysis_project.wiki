# Genome analysis project - Lukas af Geijerstam

This github contains the code and associated information for the course project in Genome Analysis. The project is based on the paper "Systems biology of industrial oxytetracycline production in Streptomyces rimosus: the secrets of a mutagenized hyperproducer" by Beganovic et al. (2023). The paper is referred to as "Paper II" in the course material.

## **Questions for higher grades**

## **Grade 4**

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

For both genomes, the ideal case is that two contigs are expected - one larger for the linear chromosome, and one smaller for the plasmid. In the R7 assembly, this is what is produced. For the HP126 assembly, however, we obtain four contigs, potentially indicating that the quality of the reads is lower, or that there are more unsolvable repeats. 

8. *What are “contigs”, “unitigs” and “scaffolds”?* 

_Contigs_ are continuous sets of overlapping reads produced by the assembler. They are maximal in the sense that there are no overlapping reads that can be added to the contig to make it longer. A _unitig_ is an assembly of reads for which there exists no competing combination of overlaps - it can be seen as the parts of an assembly graph without any branches. Thus, it is normally a correctly assembled part of a contig. 

The maximum set of all contigs that can be joined together in an assembly is called a _scaffold_. 

9. *Do you expect the same result between different assemblers, for the same data?* 

Since different assemblers use different algorithms, no two unique assemblers are expected to yield the same result for the same data. The differences can however be very small, especially for small genomes and high quality reads. 

10. *What does it mean that coverage of a genome is 98% at depth of 40X?* 

98% coverage at 40x depth means that 98% of the positions in the reference genome have been covered in the assembly, with each position being sequenced on average 40 times.  

11. *Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean?* 

A, T, G and C are the only letters that represent known nucleotides. If there is a conflict between reads at some position in the assembly, it could be resolved by majority vote, or by representing it as 'N' (=unknown nucleotide), or by a letter according to the [IUPAC nucleotide codes](https://resources.qiagenbioinformatics.com/manuals/clcgenomicsworkbench/650/index.php?manual=IUPAC_codes_nucleotides.html#sec:nucleotidecodes), representing what nucleotides there is a conflict between. Flye resolves conflicts by majority vote, and we would thus only expect the standard DNA nucleotide letters.

### **Assembly evaluation**

12. *What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three.* 

N50: the length of the contig used to reach the 50% mark of the total assembly length, when sorting contigs in descending length order.

L50: the number of contigs used to reach that same 50% mark.

Genome fraction: the fraction of the reference genome covered by the assembly.

A good assembly typically has a high N50 (ideally =length of the entire assembly, meaning we only have one contig), low L50 (ideally =1), and a genome fraction close to 100%.

13. *How does your assembly compare with the reference assembly? What could have caused the differences?* 

As explained in "Results and Discussion for each step" in this wiki, the assembly was carried out in two steps. An initial assembly was created using the long reads from Nanopore, and this assembly was later polished with Illumina short reads. 

For R7, the coverage of both the un-polished and polished genome was 99.9%, meaning essentially every part of the reference assembly was covered. Both the reference and this assembly has two contigs, and they have very similar GC-content. One big difference is the number of indels - over 5000 indels exist in the unpolished assembly. This is likely due to the relatively low accuracy of Nanopore reads, since the number of indels is dramatically reduced to 60 after polishing with short reads. The reference assembly was created using the same method, and so the main difference between the two assemblies was removed by the polishing.

The HP126 assembly differs more from the reference, mainly with respect to the number of contigs. This reference also has two contigs, while the assembly in this project has four. This indicates a lower quality assembly, which is further strengthened by the lower genome fraction (~91%). Similarly to the wild-type assembly, the indel count was significantlly lowered by the polishing step, meaning that the main difference between the reference and this assembly is the number of contigs, which subsequently affects metrics such as N50 and L50. One explanation for this difference might be more unresolved repeats in this assembly. Since this project uses the same read data as the original paper, there must have been some differences in the parameters used in the assemblers (Flye and Pilon), with the reference for example not requiring as long overlaps during the assembly or using more mapped reads for polishing.

14. *Do you think your assembly is better/worse than the public one?*

Given the above discussion, the HP126 assembly in this project is worse than the public one. The same is most likely true for the R7 assembly as well, although the difference is smaller.

### **Annotation**

18. *What is the difference between structural and functional annotation?* 

While structural annotation refers to finding different genetic elements, such as coding regions, promotors, regulatory regions etc., functional annotation is the process of assigning function to these elements. 

19. *What types of features are detected by the software? Would you trust the prediction of some features over others and why?* 

The software Prokka does both structural and functional annotation of prokaryotic genomes, and in the latter part detects both protein coding genes and genes encoding functional RNA. Since it compares the genome to other known annotations, the more conserved regions are likely more reliably annotated - for example the functional RNA encoding genes. 

20. *Why is it more difficult to do the functional annotation in eukaryotic genomes?* 

The main reason for the increased difficulty is alternative splicing - simply finding a CDS is not enough to predict which protein it encodes. The mRNA might be spliced in different ways, leading to different protein products. Eukaryotes also have other post-transcriptional modifications of mRNA not found in prokaryotes.

21. *How can you evaluate the quality of the obtained functional annotation?*

One metric that can be used to evaluate the quality is the number of annotated genes - if it is significantly lower than a reference annotation, or an annotation from a closely related species, this indicates lower quality. If many genes are annotated as "hypothetical protein", it might be an indication of poor annotation quality. The "hypothetical proteins" could however be newly found, or a consequence of working with an organism that has not been previously well studied, meaning there are not a lot of reference annotations of similar proteins. 

### **Homology search**

22. *What available variants of Blast+ are out there and what type of query/database do they use?* 

BLASTN is used for matching nucleotide sequences against a nucleotide database, BLASTP matches protein queries against a protein database, BLASTX uses a translated nucleotide query to search protein databases, TBLASTN matches a protein query against a translated nucleotide database and TBLASTX matches translated nucleotide queries to a translated nucleotide database.

23. *How relevant is the output format that you choose?*

The output format dictates how the BLAST matches will be shown - for example, the standard output --outfmt 0 outputs the entire sequences of all matches, together with quality measures such as E-value and bitscore, while the --outfmt 6 gives a more compressed tabular output with information about each match. Thus, depending on how the results should be used further, different output formats should be chosen.

### **Mapping**

25. *What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM instead of SAM files?* 

SAM files are text based representations of reads aligned to a reference, where each tab separated entry has information about the alignments. The information includes for example the positions of the reads, the mapping quality, and the alignment represented as a CIGAR string (a special string format for an aligned read, specifying number of matches, deletions etc.). A BAM file is a binary representation of a SAM file, and it is significantlly smaller than a SAM file. Hence, we want to convert SAM files to BAM files to work with them. 

26. *What percentage of your reads map back to your contigs? Why do you think that is?* 

For both the R7 and HP126 reads, around 99.5% of reads mapped back to the assembled contigs. This is essentially all reads, meaning that both the RNA read data and the produced assemblies are of very good quality. Most likely, no major problems exist with the sequencing quality or assembly. It is also interesting to note that despite mapping all reads to the R7 assembly, almost all HP126 reads were mapped. This indicates a close phylogenetic relationship between the subspecies.

27. *What do you interpret from your read coverage differences across the genome?* 

To quickly assess the coverage depth across the genomes, the coverage depth was retrieved using:

`samtools depth $alignment_file`

This generates a tab separated file with the positions and coverage of all mapped reads. This was plotted using matplotlib, to generate the following graph (showing only R7 for reference):

![image](https://github.com/user-attachments/assets/95288f36-3e8b-4c4f-894b-b4fe64cbe1a2)

A few positions in the genome are expressed at much higher rates than others - these are likely to be rRNA genes, since they are expressed to the highest degree. Around 80-90% of all bacterial RNA by amount is rRNA. Other positions have notable bigger depth, owing to the different expression of different parts of the genome. To properly assess the statistical significance of the expression profiles, and to see the differences between the expression of R7 and HP126, proper DE analysis is needed. 

28. *Do you see big differences between replicates?*

In terms of percentage of reads mapping back to the reference, the replicates show very similar numbers. `samtools stats` was run to further examine differences between the replicates. Results for the HP126 replicates show that the total number of sequences in each replicate differs between 17 and 20 million, which in turn affects absolute numbers such as nr of bases paired, nr of mismatches etc. Total size-independent and quality related variables such as error rate (n.o. mismatches/bases mapped) and average fragment length is very similar between the replicates. 

Similar results were found for the R7 replicates.

### **Read counting**

30. *What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?*

Below is a histogram of the number of genes with different number of counts for HP126:

![image](https://github.com/user-attachments/assets/deff3fad-2637-43f2-b1c2-5d763a179986)

And similar for R7:

![image](https://github.com/user-attachments/assets/c94528ef-1bb7-446f-bc7e-41ac6255f099)

As can be seen in both graphs, a majority of genes have very low counts - most genes are hence probably not expressed. There is however a cluster of highly expressed genes with counts around 1.4*10e6. Since both subspecies have this cluster, these are probably genes that are universally highly expressed, such as for example rRNA genes.

In general, a gene with a count above 10 can be considered to be expressed, although this is not a hard rule. 

### **Expression analyses**

31. *If your expression results differ from those in the published article, why could it be?* 

The exact genes found to be most differentially expressed are different from the article. This is not surprising, since there are many different factors contributing to giving these different results. The assemblies, although of great quality, are not equally similar, the HP126 assembly in this project for example only had a completeness of around 90%. This means that the reads may not have mapped in the completely same manner. The annotations can also be different, with many transcripts being "hypothetical proteins" here that might have been assigned function in the published article. Some of these might actually be the ones presented in the article. 

32. *How do the different samples and replicates cluster together?* 

When looking at the heatmap, the different replicates from each subspecies very clearly cluster together in terms of the most differentially expressed genes. The two subspecies also differ from each other in that regard. The same goes for the PCA plot, in which the between sample differnce is large and the within sample difference is small, the latter being especially true for R7. This further strengthens the differences in expression.  

33. *How did you sort your differential expression results? Why?* 

The results were sorted by adjusted p-value, since this gives a sound statistical measure of the observed differnces. A low p-adj.-value means that the result is statistically significant. Sorting by (log2fold) expression change can bias low count genes, which means that the results could be falsely interpretated as DEGs when they are not.

34. *Do you need a normalization step? What would you normalize against? Does DESeq do it?*

Normalization is required when running DeSeq2, to account for differences in sequencing depth and other possible differences between samples (R7 and HP126 in this case). This ensures that we analyze biological differences and not technical. It is carried out by DESeq, and does not require additional software. 

## **Grade 5**

### **Reads quality control**

1. *How is the quality of your data?*

With regards to the short read DNA raw data from Illumina sequencing, quality is generally quite good. The forward strand shows higher Q scores than the backward strand, both for the R7 (WT) and HP126 (mutant) strain. This is especially visible towards the end of the reads, where the Phred score drops to an average of slightly below 30 for forward strands, and around 12 for reverse strands (see figure 1 in "Results and discussion for each step). This is expected behavior for Illumina reads, and suggests no unusual bad quality.

Other quality metrics to look out for is the distribution of different nucleotides in the reads - this should be relatively stable. In this case, especially for the reverse strands, this is not the case towards the ends of the reads, and "per base sequence content" is naturally flagged as yellow in FastQC. This further highlights the importance of adapter trimming.

The long reads have a much lower average Phred score across the entire reads, which is to be expected considering the lower accuracy of Nanopore compared to Illumina. Especially the beginning of the reads show low quality (see "Results and Discussion"). The long reads also show many duplicated and overrepresented sequences, as well as a very varying nucleotide content in the beginning of reads. This means that trimming and preprocessing of long reads is very important as well.  

2. *How important is read preprocessing for downstream analyses and why?* 

It is very important, especially if the reads show poor quality before preprocessing. Inaccurately called bases may lead to incorrect assemblies and/or mapping, which significantly lowers the quality of further analyses. Even more important however is removing adapters from the reads, since they are not biologically relevant sequences. Were these to be interpreted and analyzed as such, results and conclusions would be wrong and unreliable.

3. *What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?*

One major reason for "fails" or metrics flagged red in FastQC is adapters being parts of reads. This affects per base sequence quality as well as sequence content. Without proper adapter trimming, this will lead to incorrect assemblies and significantly harm the possibilities of subsequent analyses. Another problem, especially for long reads, is overrepresented sequences. A high occurrence of some sequences might be a cause of technical artefacts rather than actual biological significance, and it can for example lead to the sequence being too present in the assembly. 

### **Reads preprocessing**

4. *How many reads have been discarded after trimming?* 

After trimming, 335,228 of the R7 short reads were discarded, and 248,332 of the HP126 reads.

5. *How can this affect your future analyses and results?* 

Since the removed reads were deemed to be of poor quality, it likely improves the quality of the polished assembly for which they are later to be used. There is however a risk that high-quality reads were removed, which would have given a higher quality assembly. In that sense, there is a trade-off between having high quality reads and keeping as much biological information as possible in our data.

6. *How is the quality of your data after trimming?* 

The quality of the short reads is improved after trimming - the per base sequence quality does not drop nearly as much towards the end of the reads, and the per base sequence content is kept slighlty more stable. The former is especially true for reverse strands, which normally have lower quality.

After trimming the long reads, the quality was significantly improved - low quality bases in the beginning of reads were removed, and essentially all overrepresented sequences were removed, also meaning the sequence duplication levels were lowered. This was a big issue with the untrimmed long reads, and it is an issue that is well-known. 

7. *What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?*

LEADING:3, TRAILING:20 SLIDINGWINDOW:4:20, MINLEN:150 were chosen as quality thresholds. The leading was set low since the quality of the bases in the beginning of reads was high, and trailing to 20 since the quality drops more towards the ends of the reads - these bases are more important to remove. Since the reads have length 150-300, and most are 300 bps long, any reads shorter than 150 are probably not reliable and were thus removed (using MINLEN:150). Finally, the slidingwindow 4:20 was used to remove bases with an average quality of below 20 over 4 positions, since this threshold is quite common for short reads, and most reads showed an average quality significantly higher than that.

### **Genome and Metagenome Assembly**

8. *What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?* 

A k-mer is a part of a sequence of length k. In terms of assembly algorithms, these are the important blocks for creating the assembly, as graph-based assemblies use these either as nodes or edges to create the assembled genome. A small k-mer means higher sensitivity since it will capture more overlaps, but makes the assembly graph more complex incresing the running time and making it harder to deal with repeats. A large k-mer handles repeats better and makes the algortihm less complex, at the potential cost of reduced sensitivity and missassembling certain regions of the genome.

9. *Some assemblers can include a read-correction step before doing the assembly. What is this step doing?*

Read correction fixes sequencing errors during the assembly process. If you have pre-processed reads of high quality, this step is usually not needed.

### **Annotation**

10. *How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?* 

The vast majority of features found in the Prokka annotation are "CDS" (protein coding sequences), as can be seen in for example the .gff files. For R7, 94 rRNA genes, 21 tRNA genes and one tmRNA gene were found in addition to the 8406 CDSs, and for HP126 the corresponding numbers were 90, 21, 1 and 7640. The original paper found 8365 CDSs in R7 and 8247 in HP126. Considering the HP126 assembly had a completeness of 91%, the lower number of genes is quite expected. The same holds true for R7, for which the completeness of this project's assembly was close to 100%. The numbers in the last row in the above table suggest that the numbers of found genes correspond quite well to the coverage of the assemblies in this project (from "Results and discussion for each part, section 4: Assembly).

11. *How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?*

For the R7 wild-type, 55.3% of genes were classified as "hypothetical proteins" (4650 of 8406 genes), and for the HP126 mutant that ratio was 54.4% (4156 of 7640). This is in line with expectations for a de novo assembly of a non-model organism, and indicates no major problem with the initial annotation. To tackle this problem, annotating the assemblies using a reference genome with an already existing annotation can be done. In this project, running Prokka with a reference annotation lead to a reduction in the number of "hypthetical proteins" to to 33.0% (a total of 2778) for R7, and 32.4% (2473 genes in total) for HP126. 

### **Homology search**

14. *What is the e-value and the bitscore? How do they relate to your database’s size? Do we expect low or high values of e-values and bitscores for the best blast matches?*

The E-value is the number of hits expected to see by chance in a database of the same size used in the alignment with an equal or higher score. The bit score is a normalized score calculated by BLAST, based on the alignment score, and gives a view of the general quality of the alignment. Thus, the best matches are expected to have low e-values and high bitscores.

### **Mapping**

15. *What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?* 

One of the major challenges with mapping mRNA reads to a genome is the post-translational processing of mRNA. mRNA reads are usually read by converting the mRNA to cDNA, and if it has been processed, it will not match the DNA too well. Splicing of introns is probably the main issue, since it dramatically reduces the length and alters the design of the transcript. Since prokaryotes don't have any introns, this problem is much bigger for eukaryotic projects, and they normally have lower matching percentages of RNA reads. 

16. *Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping?*

Intronic regions is one explanation for reads not aligning, as discussed above. Additionally, the annotation might be of low quality, and there might be errors in the reads such as remaining adapters, primers or contamination from other sequences (or even species, depending on how the data was generated). If we have eukaryotic sequencing data, intronic reads might be a big problem. If we deal with mRNA reads, unannotated genes/low quality annotaions might be an issue. If we instead are mapping metagenomic data, there might be many transcripts that don't have a known associated gene, and might not properly align for that reason. 

### **Expression analyses**

17. *What effect and implications does the p-value selection have on the expression results?*

The p-value is a sign of the statistical significance of the results. Thus, a high p-value threshold might include hits that seem to be differentially expressed between the groups, but in reality are statistically insignificant (high sensitivity, low specificity). A low p-value threshold might risk excluding potentially important results, and thus implicates lower sensitivity, but higher specificity. 

18. *What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?* 

The q-value, or adjusted p-value, is the p-value adjusted for what is known as the false discovery rate (FDR). While the p-value can be used to evaluate if one result is probable or not given the null hypothesis, the q-value accounts for many hypotheses simoultaneously, since it tells the minimum FDR at which a test is significant. Thus, for DE analysis purposes, q-value is preferred to assess statistical significance, since we deal with many hypotheses - many features/genes over the whole genome.

19. *What would you do to increase the statistical power of your expression analysis?*

One of the most efficient ways of increasing the statistical power of the analysis is including more replicates per sample. As this analysis only included three replicates per subgroup, an increase to (for example) 5 would reduce the variance and lead to more confident, more statistically sound results and conclusions.
