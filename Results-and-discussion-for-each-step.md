# Genomic analysis

## **1. Reads quality control**

FastQC has been run for both the short Illumina reads and the long Nanopore reads, for the R7 and HP126 strains. For the short reads, both the forward and reverse strands were analyzed. The resulting FastQC html-files can be found in this repository under 01-quality_control. A few representative graphs are shown below:

<img width="600" alt="bild" src="https://github.com/user-attachments/assets/6b3e7b1d-7985-4128-9a78-12d2516d5865"> <img width="600" alt="bild" src="https://github.com/user-attachments/assets/25bd502a-9e07-48f4-8a6e-020543b93c42"> 

**_Figure 1._** _The graph to the left shows the average per base sequence quality for the forward strand short reads, for the HP126 strain. The graph to the right displays the same statistic for the reverse strand._

As can be seen in figure 1, the quality of the forward strand is significantly better than of the reverse strand. The results for the R7 strain are very similar. Another notable feature of these graphs is that the quality decreases towards the end of the reads. Both of these behaviors are to be expected for Illumina reads, and does not suggest poor quality reads (https://www.ecseq.com/support/ngs/why-has-reverse-read-a-worse-quality-than-forward-read-in-Illumina-sequencing). These poor quality bases can be trimmed during preprocessing. 

As for the Nanopore reads, the per base quality score is very low for the first 10 bases (Q score lower than 20), and then stabilizes at a higher level (a Q score around 20). The per base sequence quality for the HP126 long read is shown in figure 2. The same quality trend holds true for the R7 strain as well, although exact quality scores are different.

![image](https://github.com/user-attachments/assets/00b2bfd6-3ba9-4df3-9196-26e57a357f33)

**_Figure 2._** _The graph shows the per base sequence quality for the long reads, for the HP126 strain. The quality is significantly lower in the beginning of the read._

Even though the beginning of the reads show low quality, the results don't suggest that the reads themselves are bad or unusable. The low quality bases will be trimmed during preprocessing, just as for the Illumina reads. 

## **2. Reads preprocessing**

For trimming of the short reads, Trimmomatic was used with the following parameters: ILLUMINACLIP:TruSeq3-PE.fa:2:30:10, LEADING:3, TRAILING:20 SLIDINGWINDOW:4:20, MINLEN:150. 

After trimming, the quality of the trimmed reads were checked using FastQC. These output files are found in 02-trimmed_reads. Some general trends from these are shown in the graphs below:



Long reads were trimmed using Porechop with standard parameter settings. 

## **3. Genome assembly**

The long Nanopore reads were assembled using Flye, with standard parameter settings for Nanopore reads. 

## **4. Annotation**

## **5. Comparative genomics**

# Transcriptomic analysis

## **1. Reads quality control**

## **2. Reads preprocessing**

## **3. RNA mapping**

## **4. Read counting**

## **5. Differential expression analysis**

# References
https://www.ecseq.com/support/ngs/why-has-reverse-read-a-worse-quality-than-forward-read-in-Illumina-sequencing
