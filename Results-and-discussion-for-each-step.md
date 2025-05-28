# Genomic analysis

## **1. Reads quality control**

FastQC has been run for both the short Illumina reads and the long Nanopore reads, for the R7 and HP126 strains. For the short reads, both the forward and reverse strands were analyzed. The resulting FastQC html-files can be found in this repository under 01-quality_control. A few representative graphs are shown below:

<img width="500" alt="bild" src="https://github.com/user-attachments/assets/6b3e7b1d-7985-4128-9a78-12d2516d5865"> <img width="500" alt="bild" src="https://github.com/user-attachments/assets/25bd502a-9e07-48f4-8a6e-020543b93c42"> 

**_Figure 1._** _The first graph shows the average per base sequence quality for the forward strand short reads, for the HP126 strain. The second graph displays the same statistic for the reverse strand._

As can be seen in figure 1, the quality of the forward strand is significantly better than of the reverse strand. The results for the R7 strain are very similar. Another notable feature of these graphs is that the quality decreases towards the end of the reads. Both of these behaviors are to be expected for Illumina reads, and does not suggest poor quality reads (https://www.ecseq.com/support/ngs/why-has-reverse-read-a-worse-quality-than-forward-read-in-Illumina-sequencing). These poor quality bases can be trimmed during preprocessing. 

As for the Nanopore reads, the per base quality score is very low for the first 10 bases (Q score lower than 20), and then stabilizes at a higher level (a Q score around 20). The per base sequence quality for the HP126 long read is shown in figure 2. The same quality trend holds true for the R7 strain as well, although exact quality scores are different.

![image](https://github.com/user-attachments/assets/00b2bfd6-3ba9-4df3-9196-26e57a357f33)

**_Figure 2._** _The graph shows the per base sequence quality for the long reads, for the HP126 strain. The quality is significantly lower in the beginning of the read._

Even though the beginning of the reads show low quality, the results don't suggest that the reads themselves are bad or unusable. The low quality bases will be trimmed during preprocessing, just as for the Illumina reads. 

## **2. Reads preprocessing**

Both the short Illumina reads and the long Nanopore reads were trimmed to remove low quality bases and sequences. The total number of reads of each type for both bacterial strains are presented in table 1. 

|                                 | R7 Short Reads | R7 Long Reads | HP126 Short Reads | HP126 Long Reads |
|---------------------------------|----------------|---------------|-------------------|------------------|
| Nr of sequences before trimming | 1,433,028      | 318,490       | 1,183,170         | 235,425          |
| Nr of sequences after trimming  | 1,097,800      | 318,916       | 934,838           | 235,670          |
| Difference                      | 335,228        | **-426**      | 248,332           | **-245**         |

**_Table 1._** _Number of sequencing reads before and after trimming for R7 and HP126 strains. The increase in long read counts after trimming is due to Porechop splitting reads that contain middle adapters (see further discussion below)._

For trimming of the short reads, Trimmomatic was used with the following parameters: ILLUMINACLIP:TruSeq3-PE.fa:2:30:10, LEADING:3, TRAILING:20 SLIDINGWINDOW:4:20, MINLEN:150. After trimming, the quality of the trimmed reads were checked using FastQC. The complete output files are found in 02-trimmed_reads, and some graphs from the files are shown below. As can be seen in figures 3 and 4, the per base sequence quality is higher for the trimmed reads, especially towards the end of the reads where Illumina reads generally have lower quality. The lower quality of the reverse reads is still apparent after trimming, altough low quality reads and positions were trimmed to significantly improve the quality. This is especially true for the end of the sequences. Trimming of the R7 reads showed the same general trend in regards to post-trimming read quality. 

<img width="500" alt="bild" src="https://github.com/user-attachments/assets/6b3e7b1d-7985-4128-9a78-12d2516d5865"> <img width="500" alt="bild" src="https://github.com/user-attachments/assets/f0c2e092-8ccf-4e67-9ed7-ff7a0dc869c7"> 

**_Figure 3._** _The graphs shows the per base sequence quality for the HP126 forward strand, short reads, before and after trimming._

<img width="500" alt="bild" src="https://github.com/user-attachments/assets/9a203386-c9be-4f1f-9866-2d4dd8e10ca1"> <img width="500" alt="bild" src="https://github.com/user-attachments/assets/e97bc918-8852-400c-84d5-b3d5e7ec219d"> 

**_Figure 4._** _The graphs shows the per base sequence quality for the HP126 reverse strand, short reads, before and after trimming._

Long reads were trimmed using Porechop with standard parameters (see https://github.com/rrwick/Porechop/blob/master/README.md).  Unlike Trimmomatic where the adapters are specified as input by the user, Porechop uses automatic adapter identification. These adapters can be found in the middle of reads and not only at the ends. If such middle adapter sequences are found, they are removed and the reads are split at the adapter. This most likely explains why the total number of reads increases after Porechop trimming. Figure 5 shows the per base sequence quality of the HP126 long reads before and after trimming - with R7 following the same trend. The main notable difference is that the low quality bases at the start of the reads are removed in the trimming.

<img width="500" alt="bild" src="https://github.com/user-attachments/assets/dbab377e-c4cb-4b86-9437-817c944c56fe"> <img width="500" alt="bild" src="https://github.com/user-attachments/assets/aa075440-6574-4591-8bde-b130e7f40bb8"> 

**_Figure 5._** _The graphs shows the per base sequence quality for the HP126 long reads before and after trimming._

Furthermore, the quality report of the untrimmed long reads showed a high degree of overrepresented sequences, with some constituting 2-5% of the reads. These seem to have been removed during trimming. 

Another notable feature of the trimmed data is that the GC-content is kept at a very stable level (70-72%) for both short and long reads, before and after trimming. This is in line with previous studies suggesting a GC-content of 72-73% for _Streptomyces_ strains (https://www-nature-com.ezproxy.its.uu.se/articles/s41598-020-67153-9).

## **3. Genome assembly**

### **Long read assembly**
The long Nanopore reads were assembled using Flye, with standard parameter settings for Nanopore reads:

`flye --nano-raw "$input_file" --out-dir "$output_dir"`

Both the genome of the wild type R7 and the mutant HP126 were assembled, and the quality of the assemblies was evaluated using QUAST. This requires comparison to a reference genome, and for this the assembly created in the article by Beganovic et al. was used (available as BioProjects PRJNA756560 (R7) and PRJNA853543 (HP126) at https://www-ncbi-nlm-nih-gov.ezproxy.its.uu.se/). Some of the key quality measures from the evaluations are presented in table 2 below, and the complete QUAST reports can be found in this repository. 

_Table 2: Quality results from both assemblies, including nr of contigs, total length, L50/L75, genome coverage_

|               | Nr of contigs  | Total length (bp) | L50 | N50        | Genome coverage | Indels |
|---------------|----------------|-------------------|-----|------------|-----------------|--------|
| R7 assembly   | 2              | 9,647,671         | 1   | 9,355,275  |99.930%          |5990    |
| HP126 assembly| 4              | 8,766,603         | 1   | 6,991,805  |90.953%          |5287    |

Both these assemblies show good quality - especially R7, which covers more than 99% of the reference assembly. Both L50 being 1, and the length of the longest contig (which in this case is equal to N50) being a large part of the entire assembly, are signs of high quality assemblies. There are still quite a large number of indels, and almost all of them are <= 5bp. This is expected with the relatively low resolution and high error rate of Nanopore reads, and can hopefully be adjusted by polishing with Illumina reads. 

### **Mapping short reads**
To further improve the quality of the assemblies, the Illumina reads were used to polish the already created assemblies. Initially, the trimmed short reads (see previous section) were mapped against the assembled genome using BWA. The command bwa mem, recommended for Illumina reads longer than 70 bp, was used for mapping, with standard parameter settings:

`bwa mem "$assembly_file" "$reads_file_1" "$reads_file_2" > "${output_dir}/aligned_assembly.sam`

The aligned SAM-file was converted to a BAM-file, which in turn was indexed and sorted, to avoid very large files and to allow for downstream analysis. The alignment resulted in a very high quality mapping for the R7 wild type - 100% of reads were mapped, 99.95% were properly paired, and no duplicates occurred. The same mapping quality was observed for the HP126 genome. Quality was checked using the `samtools flagstat` command.

### **Polishing with short reads**
After confirming that the Illumina reads were mapped correctly to the long read assembly, they were used to polish the assembly with Pilon:

`pilon --genome $assembly_file --frags $bam_file --output polished_assembly --outdir $output_dir`

The main quality metrics presented in table 2 (nr of contigs, L50, N50, genome coverage etc) were the similar or slighlty improved from the unpolished assembly. No major change was expected for these metrics, since the polishing mainly improves the resolution of the assembly and corrects smaller errors.

The most notable change after polishing is a dramatic reduction of indels - from over 5000 in both genomes to 296 for HP126 and 64 for R7. This suggests that sequencing errors from the Nanopore reads have been successfully handled with the Illumina read polishing. The number of mismatches however increased, albeit much less significantlly. As previously mentioned, the coverage, N50, L50 and total length barely increased during polishing, meaning that the biggest effect likely is in correcting smaller indel error. Altogether, this indicates that the polishing improved the quality of both assemblies. 

### **Extra analysis - identifying SNPs**

To further analyze the differences between the mutant HP126 and the wildtype R7, SNPs between the two assemblies were identified using the MUMmer module show-snps. Before that could be done, the assemblies were aligned using nucmer (another MUMmer module):

`nucmer --prefix=R7_vs_HP126 $R7_assembly $HP126_assembly`

`show-snps -Clr R7_vs_HP126.delta > R7_vs_HP126.snps`

The assemblies were also compared using MUMmerplot. A total of 174 SNPs were found between the assemblies, ocurring over more or less the entire genome. The red dots in the graph represent misaligned regions, such as SNPs (see figure 6). 

The 174 SNPs can be compared to 184 SNPs found in the paper, meaning most of these have likely been identified in this project as well.

<img width="500" alt="bild" src="https://github.com/user-attachments/assets/7131e73c-71da-4175-862c-8b55172ef1b3">

_**Figure 6**: Shows the mutant HP126 assembled genome aligned to the R7 wildtype genome. R7 is presented on the x-axis and HP126 on the y-axis. The red lines indicate a similar sequence between the genomes running in the same direction, and the blue line an inversion. The red dots represent smaller differences, such as SNPs or small indels, and the blue dots high similarity regions._

## **4. Annotation**

### **Initial annotation using Prokka**

The first annotation step was to run Prokka on both assembled genomes, to obtain both structural and functional annotations. Prokka uses the program Prodigal, a machine learning prediction algorithm, to predtict proteins from the given genome assembly. The total number of found genes, both in the original paper and in this analysis are shown in table 4. See command below:

`prokka --outdir R7_prokka_output --prefix R7_annotation $R7_assembly`

_**Table 4:** The table shows the number of genes/protein sequences found during annotation in both this project and the original paper, as well as the percentage of the genes in the original paper found in this project._ 

|                                                          | R7     | HP126 | 
|----------------------------------------------------------|--------|-------|
| Nr of genes in this analysis                             | 8406   | 7640  | 
| Nr of protein sequences in original paper                | 8365   | 8247  | 
| N.o. genes in this analysis/n.o. genes in original paper | 100.49 | 92.6  | 

Considering the HP126 assembly had a completeness of 91%, the lower number of genes is quite expected. The same holds true for R7, for which the completeness of this project's assembly was close to 100%. The numbers in the last row in the above table suggest that the numbers of found genes correspond quite well to the coverage of the assemblies in this project. 

Regarding genes coding for functional RNA, 21 tRNA genes were found in both strands, while 94 and 90 rRNA genes were found in the R7 and HP126 genomes, respectively. Additionally, one tmRNA gene was found in both genomes. 

For the R7 wild-type, 55.3% of genes were classified as "hypothetical proteins" (4650 of 8406 genes), and for the HP126 mutant that ratio was 54.4% (4156 of 7640). This is in line with expectations for a de novo assembly of a non-model organism, and indicates no major problem with the initial annotation.

Prokka outputs annotation files in various different formats giving different information about the annotations. An example output from a ".faa" file is the gene_ID (FGFF...), the name of the annotation and the associated aa sequence

">FGFFFLIJ_00006 Protein-L-isoaspartate O-methyltransferase
MCKT..."

The same gene_ID in a ".gff" file instead gives the name of the gene, its position in the genome (both which contig and which position) whether it is located on the forward or reverse strand etc:

"contig_2_pilon	Prodigal:002006	CDS	4969	5460	.	-	0	ID=FGFFFLIJ_00006;eC_number=2.1.1.77;Name=pcm_1;gene=pcm_1;inference=ab initio prediction:Prodigal:002006,protein motif:HAMAP:MF_00090;locus_tag=FGFFFLIJ_00006;product=Protein-L-isoaspartate O-methyltransferase"  

### **Extra analysis - Prokka annotation using a reference genome**

To further improve the annotation, Prokka was run again, this time with reference annotations provided by the original paper (available in the aforementioned NCBI BioProjects) (example annotatation for HP126 shown below):

`prokka --outdir HP126_prokka_with_ref_output --prefix HP126_with_ref --proteins $HP126_ref_proteins $HP126_assembly`

The parameter --proteins specifies that we use a .fasta file of previously annotated proteins to base the annotation on. By doing this, genes in the assemblies may be annotated better, and the amount of genes marked as "hypothetical proteins" will hopefully be lower. As it were, the wild-type R7 showed a decrease of "hypothetical protiens" to 33.0% (a total of 2778), and the HP126 mutant to 32.4% (2473 genes in total). This means that using a reference-guided annotation significantly increased the quality compared to the initial annotation.

### **Extra analysis - annotating the genome using eggNOGmapper**

The final step in the annotation part of this project was to run eggNOGmapper on both genomes. The results from eggNOGmapper are fundamentally different than from Prokka, since the softwares use different annotation algorithms. eggNOGmapper aligns input sequences against the eggNOG database (https://eggnog5.embl.de/), finding orthologous groups. Using orthologous genes, functional annotation is made easier, since function is often preserved accross species - between orthologs. The output is then a functional annotation, provided in different formats such as Gene Ontology and the KEGG pathway associated with the protein.

Both nucleotide and protein sequences can be used as input to eggNOGmapper. In this case, the .faa protein files from the previous Prokka run with a reference genome were used directly. This meant that the gene prediction which eggNOGmapper does when provided with an unannotated genome is skipped, and the protein sequences are directly aligned to the eggNOG database. Orthologous groups are identified for the proteins, and a functional annotation is outputted. The command below was used (example for the HP126 annotation):

`emapper.py --itype proteins -i $HP126_proteins -o HP126_eggnog_annotation`

The input option --itype proteins specifies that the input file has protein sequences, in this case in a .faa format (shown as the variable "$HP126_proteins" above). The use of the .faa file was possible due to the high quality of these annotations, and aside from providing a reference of high quality, it reduces the running time significantly due to the skipped gene prediction.

An example output from eggNOGmapper includes the gene_ID, statistical scores (E-value etc), information about orthologs found in the database, Gene Ontology term, details about the KEGG pathway etc:

"FGFFFLIJ_00006	1463936.JOJI01000006_gene4313	2.13e-38	139.0	COG2518@1|root,COG2518@2|Bacteria,2IMWA@201174|Actinobacteria	201174|Actinobacteria	O	Protein-L-isoaspartate(D-aspartate) O-methyltransferase (PCMT)	-	-	-	-	-	-	-	-	-	-	-	-	PCMT"

## **5. Comparative genomics**

To compare the genomes between the R7 wildtype and the HP126 mutant, BLAST was run on the genomes. First, a manual database was created using the R7 genome:

`makeblastdb -in $R7_genome -dbtype nucl -out R7_db`

The HP126 genome was then compared to this database using the command blastn:

`blastn -query $HP126_genome -db R7_db -out HP126_vs_R7.blastn`

The output of this command is a blastn file listing all full alignments between the genomes. To facilitate visualization and analysis of the output, the flag -outfmt 6 was used to generate a condensed tabular version of the results. After filtering hits with %id >=99%, longer than 100bp, E-value <= 1e-10 and bitscore >=100, a total of 48 hits remained. Unfiltered, 2167 hits were found. 

A few very long hits could be of particular interest: three hits longer than 1 million base pairs, all with >99.99 %identity. These indicate extremely conserved regions, that have not changed at all between the wild type and the mutant.

To visualize the two genomes, the Artemis Comparison Tool (ACT) was run using the two genomes and the BLASTN output. The ACT main comparison figure is shown in figure 7. It shows one major translocation between the wildtype and the mutant, which is visible as an inversion of a region close to the 3' end of the wildtype chromosome to close to the 5' end of the mutant (the larger blue field in the figure). This major chromosomal rearrangement was also noted in the original paper by Beganovic et al., and strengthens the quality of the results of this smaller project. All of the larger matches, including both the blue (reverse matches) and red (forward matches) fields have 99% identity. 

<img width="1000" alt="bild" src="https://github.com/Lukasafgeijerstam/Genome_analysis_project/blob/main/06-comparative_genomics/act_R7_vs_HP126.png">

_**Figure 7:** The figure shows the two genomes, with red fields representing forward matches found in BLAST and blue fields representing reverse matches. The R7 genome is displayed above, and the HP126 below._

There are a few regions in the wildtype genome that don't have a match in the mutant, the longest one being 172kbp, from positions ~874k to ~1046k. These might be due to poor assembly quality, but could also indicate real differences that might contribute to the hyperproducing properties of the mutant. It is also worth noting that only the first (and largest) contig of each assembly map to each other. For R7, this is expected since the second contig likely represents the plasmid, while HP126 have larger unmapped regions in its three smaller contigs, likely explained by poor assembly quality. The completeness of the HP126 assembly was "only" 91%, and these smaller contigs not being able to map to a reference (either the HP126 ref. genome or the wildtype in this BLAST search) might constitute some of that differnce. 

# Transcriptomic analysis

## **1. Reads quality control**

Before starting the transcriptomic analysis, the quality of the RNA reads was checked using FastQC. There are three reads per genome (R7 and HP126), and every read has both a reverse and forward strand. Hence, a total of 2x3x2=12 reads were quality controlled. The reads were between 25 and 75 bp, and the per base sequence quality was quite good compared to the short DNA reads. No major general difference in quality was found between the reverese and forward strands, as they show similar phred quality scores across the entire reads. Below (figures 8 and 9) is a representation of the per base sequence quality from the forward strands from one of the HP126 reads, and a reverse strand from one of the R7 reads.

<img width="750" alt="bild" src="https://github.com/user-attachments/assets/d5cc6d93-58df-44ea-8904-b2b5e2c294c4">

_**Figure 8**. Per base sequence quality (Phred score) of one replicate from HP126 (forward strand)._

<img width="750" alt="bild" src="https://github.com/user-attachments/assets/4b51dff3-0bfe-49d1-b6e5-e31c97688535">

_**Figure 9**. Per base sequence quality (Phred score) of one replicate from R7 (backward strand)._

One notable feature of the RNA reads is overrepresented sequences, with some sequences occurring in over 2% of samples for many of the reads. Removing poor quality bases is probably not as crucial as for the DNA reads, since the general quality is higher, but it is still probably beneficial for further analyses. Overrepresented sequences are expected to some degree in RNA-seq. since some genes will be expressed more than others, but some overrepresentation might be due to PCR errors.

## **2. Reads preprocessing**

_OBS: Minor changes were made to this section the 28/5 -25, after the final hand-in date. These include adding plots from MultiQC and FastQC, as well as the number of reads before and after trimming. No new discussions were added._

Trimmomatic was run on the RNA reads with the following parameters:

`ILLUMINACLIP:"$adapters":2:30:10 LEADING:6 TRAILING:5 SLIDINGWINDOW:4:20 MINLEN:25`

For further explanation of these parameters, see "Questions for higher grades".

Before trimming, each replicate had between 9.9 and 11.1 million reads. Trimming removed between 940 000 and 1.4 million reads from each replicate, meaning the final amounts used for further analyses were between 8.7 and 10.2 million reads/replicate.

The mean quality score was slighlty improved after trimming, from a bit under 35 on average to a bit over 35. More notably, all reads have a more even high quality after trimming. See figure 10 for the average per base quality score before and after trimming, for all analyzed samples.

<img width="750" alt="bild" src="https://github.com/Lukasafgeijerstam/Genome_analysis_project/blob/main/01-quality_control/RNA_fastqc_output/fastqc_per_base_sequence_quality_plot.png?raw=true"> <img width="750" alt="bild" src="https://github.com/Lukasafgeijerstam/Genome_analysis_project/blob/main/01-quality_control/RNA_fastqc_output/fastqc_per_base_sequence_quality_plot%20(1).png?raw=true">

_**Figure 10**. Average per base quality scores for all analyzed RNA read samples before (left/upper plot) and after trimming (right/lower plot). The plots were generated with MultiQC._

The number of overrepresented sequences is more or less the same after trimming, which is to be expected. Trimmomatic doesn't target or remove overrepresented sequences, and the overrepresentation might be a sign of overexpression worth noting in the transcriptomic analysis. 

All reads "fail" FastQC with regards to per base sequence content both before and after trimming, which might suggest this not being such a big issue for these reads. The per base sequence content is much more variable in the RNA reads compared to the DNA reads. In the 5' ends of the reads, there is a bias towards certain nucleotides, visible for example in figure 11 (per base sequence content from the forward strand of HP126). This is likely due to a bias in the priming step of library preparation, and suggests no major issue for downstream analyses (mapping etc.) (https://sequencing.qcfail.com/articles/positional-sequence-bias-in-random-primed-libraries/).

<img width="1000" alt="bild" src="https://github.com/user-attachments/assets/510f7b07-bad0-494c-b529-ba0ae650b49f">

_**Figure 11.** Per base sequence quality from one replicate of the HP126 forward strand._ 

Altogheter, the quality of the trimmed RNA reads is deemed good enough to be used for further analyses.

## **3. RNA mapping**

The trimmed paired-end RNA reads for both subspecies were mapped to the R7 assembly, using the BWA aligner. Each read pair was mapped separetely, since the command "bwa mem" only allows paired-end mapping for a single pair of reads at a time (https://github.com/lh3/bwa/blob/master/README.md). Since each bacterial strain has three paired-end reads, a total of six mapping runs were carried out. See code below for mapping of one pair. 

`bwa index "${assembly_dir}72/assembly.fasta"`

`bwa mem -t 8 "${assembly_dir}72/assembly.fasta" \
"${reads_dir}62_1.fq.gz" "${reads_dir}62_2.fq.gz" \
| samtools view -b - | samtools sort -o "${output_dir}/62_sorted.bam"`

As can be seen above, the DNA assembly was indexed prior to mapping, and the resulting SAM file was piped to a sorted BAM file, to reduce the need of very large storage and to allow for downstream analyses. Similar to when mapping short DNA reads to the long read assembly, the command "bwa mem" was used.

By mapping all RNA reads to the R7 assembly, the expression data from both subspecies can be compared both for counting reads and DE analysis.

## **4. Read counting**

For read counting, both the BAM files from mapping and the previously created annotation files for R7 were needed. Read counting was performed using featureCounts, with the following command (example shown for one of the replicates for R7):

`featureCounts -T 8 -p -s 2 \
    -a "$R7_annotation_file" \
    -o "R7_counts_${i}.txt" \
    -g gene_id \
    -t transcript \
    "$bam_dir/${i}_sorted.bam"`

With parameters being:

`-T 8`: 8 threads was used for computation

`-p`: specifying paried-end reads

`-s 2`: used for strand-specific reverse stranded reads

`-a and -o`: input annotation and output file. One output file was created for each replicate - three for each subspecies.

`-g gene_id and -t transcript`: specifies what data to target in the annotation file

To know what -s-parameter to use, the script infer_experiment.py from rseqc was used:

`infer_experiment.py -r "$R7_annotation_file" -i "$R7_bam_file"`

With the annotation file used above being in .bed-format (reformatted from .gff annotation file using BEDOPS) and the BAM-file a merged version of the output from read mapping. Running this script indicated that the library both for R7 wass strand-specific, reverse stranded, hence -s 2 was used in featureCounts. To properly run featureCounts, the annotation file from Prokka in .gff format were reformatted to .gtf, using gffread. Notably, the R7 annotation file produced without a reference genome were used for both subspecies, since it has to be the same assembly used for RNA read mapping. 

All six mapped RNA read files (three replicates from each subspecies) had a rate of successfully assigned alignments between 89 and 93%. This means that around 90% of mapped RNA reads were associated with an annotated transcript. This indicates a high quality annotation and correct RNA mapping. The main output of featureCounts was one count table in .txt-format for each subspecies. These were then used for differential expression analysis, to evaluate and analyze differences in gene expression between R7 and HP126. 

For a histogram of the read counts per gene, see the "Read counting" section of "Questions for higher grades".

## **5. Differential expression analysis**

Using the featureCounts data, a differential expression analysis was run using the R module DeSeq2. Prior to carrying out the analysis, the data had to be modified in several ways, for example merging the reads from all replicates into one matrix. See the R script in the code section for details.

Below is an MA plot, showing the changes in expression between the subspecies and the mean of normalized counts for each transcript. A positive log-fold change means the gene is overexpressed in HP126, and negative means it is underexpressed. The most interesting datapoints are the the highly differently expressed genes with relatively high counts, such as the points towards the mid-bottom of the plot. Gray points are not to be taken into to large account, since they represent features with p-value > 0.1 - statistically insignificant results. The triangles are datapoints which fall outside of the plotted range. As can be seen in figure 12, quite a large number of genes with relatively high counts are clearly underexpressed in HP126 (negative log-fold change values). There are also many genes overexpressed in HP126, and while these are generally at higher counts (reads occur more frequently in the samples), the difference in expression compared with the wild-type is not as large.

<img width="750" alt="bild" src="https://github.com/user-attachments/assets/7e5bf2e2-6b48-427b-aedc-01fe684b543a">

**_Figure 12._** _MA Plot of the DE analysis between R7 and HP126, showing the (log2fold) changes in expression between R7 and HP126 and the mean of normalized counts for each transcript._  

To further analyze the expression differences between the subspecies, a heatmap with the top 20 differentially expressed genes was created, with genes sorted by adjusted p-value. These will thus be the genes with the most statistically significant differential expression. As can be seen in figure 13, the genes overexpressed in HP126 and R7 respectively clearly cluster together, with large between-group variation, and limited variation between samples. 

To assess the biological functions of these genes, the corresponding annotations of some of the top DEGs were checked, using the Prokka annotation of R7 created using a reference genome. Genes underexpressed in HP126 are annotated, for example, as "Phenolphthiocerol synthesis polyketide synthase type I Pks15/1", "Daunorubicin/doxorubicin resistance ABC transporter permease protein DrrA/B", "Lanthionine synthetase C-like protein" and "Erythronolide synthase%2C modules 1 and 2". Genes overexpressed in HP126 have annotations as "Lipoamide acyltransferase component of branched-chain alpha-keto acid dehydrogenase complex", "Extracellular small neutral protease precursor", "Glyoxalase-like domain protein", "3-methyl-2-oxobutanoate dehydrogenase subunit alfa/beta" and "Inner membrane ABC transporter permease protein YcjO", "glycerate dehydrogenase". It should also be noted that some of these genes were marked as "hypothetical proteins" in this annotation.

None of these annotations directly match the selected under- and overexpressed genes in the reference paper by Beganovic et al. However, many of the genes found here seem to be associated with similar functions as those discussed. For example, Beganovic et al. find that genes involved in branched-chain amino acid catabolism are upregulated in HP126, suggesting that this increases the supply of CoA-precursors to secondary metabolites, such as Acetyl-CoA. This would in turn be an explanation for the increased oxytetracyclin production in HP126. For example, subunits of the branched-chain α-ketoacid dehydrogenase complex are found to be upregulated - this is also the case in this project, with 3-methyl-2-oxobutanoate dehydrogenase subunit alfa/beta (both subunits upregulated here) being a part of this complex (https://en.wikipedia.org/wiki/3-methyl-2-oxobutanoate_dehydrogenase). The lipoamide acyltransferase part of this complex is also found among the top DEGs overexpressed in HP126 here, further strengthening the similarities of these results.

Beganovic et al. found downregulation of genes associated with fatty acid anabolism, and such genes were also downregulated here, for example the gene encoding Phenolphthiocerol synthesis polyketide synthase type I Pks15/1, which is involved in the biosynthesis of a phenolic glycolipid (https://www.uniprot.org/uniprotkb/Q7TXK8/entry). Furthermore, they found that genes involved in the synthesis of other compounds with similar biosynthetic routes were downregulated. One of the genes downregulated in HP126 here was convicingly Erythronolide synthase, which is involved in the synthesis of the antibiotic erythromycin (https://en.wikipedia.org/wiki/Erythronolide_synthase). This indicates that competing routes to oxytetracycline production are underexpressed, to streamline the formation of oxytetracycline. 

A searched in the previously mentioned annotation file for the keyword "oxytetracyclin" resulted in one hit, "Oxytetracycline polyketide synthase acyl carrier protein". The polyketide synthase that this protein is associated with synthesises oxytetracylcin (https://www-sciencedirect-com.ezproxy.its.uu.se/science/article/pii/S0021925819890804), and could thus be expected to be upregulated in HP126. Although not part of the top 20 DEGs, this gene is somewhat upregulated in HP126 according to this DE analysis, with a log2fold change of 1.83 and an adjusted p-value of 0.013 supporting the statistical significance of this finding. 

<img width="750" alt="bild" src="https://github.com/user-attachments/assets/bac7e67e-dbb3-4360-a465-f98f079d858f">

**_Figure 13._** _Heatmap of the top 20 features in the DE analysis, sorted by adjusted p-value. The color intensity in each entry represents relative expression rate of a specified transcript in a sample._

Finally, a PCA was performed on the DE data (figure 14). This plot shows a clear separation between the two subspecies, almost entirely explained by principal component 1 - 97% of the variance is explained by this component. This further strengthens the differences in gene expression between the wildtype and the overexpressing mutant. 

<img width="750" alt="bild" src="https://github.com/user-attachments/assets/ecdc6705-cea7-4d76-9de1-a715cca1d1f7">

**_Figure 14._** _PCA plot created using the DE analysis data, specifying the use of two principal components. 97% of the variance can be explained by principal component 1, and clearly separates replicates from the two subspecies._

# References
"Systems biology of industrial oxytetracycline
production in Streptomyces rimosus: the secrets
of a mutagenized hyperproducer". Beganovic et al. Microbial Cell Factories (2023) 22:222
https://doi.org/10.1186/s12934-023-02215-x. 

https://www.ecseq.com/support/ngs/why-has-reverse-read-a-worse-quality-than-forward-read-in-Illumina-sequencing

https://github.com/rrwick/Porechop/blob/master/README.md

https://www-nature-com.ezproxy.its.uu.se/articles/s41598-020-67153-9

https://www-ncbi-nlm-nih-gov.ezproxy.its.uu.se/

https://eggnog5.embl.de/

https://sequencing.qcfail.com/articles/positional-sequence-bias-in-random-primed-libraries/

https://github.com/lh3/bwa/blob/master/README.md

https://en.wikipedia.org/wiki/3-methyl-2-oxobutanoate_dehydrogenase

https://www.uniprot.org/uniprotkb/Q7TXK8/entry

https://en.wikipedia.org/wiki/Erythronolide_synthase

https://www-sciencedirect-com.ezproxy.its.uu.se/science/article/pii/S0021925819890804