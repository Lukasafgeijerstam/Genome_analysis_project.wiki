# Genomic analysis

## **1. Reads quality control**

FastQC has been run for both the short Illumina reads and the long Nanopore reads, for the R7 and HP126 strains. For the short reads, both the forward and reverse strands were analyzed. The resulting FastQC html-files can be found in this repository under 01-quality_control. A few representative graphs are shown below:

## **2. Reads preprocessing**

For trimming of the short reads, Trimmomatic was used with the following parameters: ILLUMINACLIP:TruSeq3-PE.fa:2:30:10, LEADING:3, TRAILING:20 SLIDINGWINDOW:4:20, MINLEN:150. The adapters were assumed to come from the standard 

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
