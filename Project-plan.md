# Genome analysis project - Lukas af Geijerstam

This github contains the code and associated information for the course project in Genome Analysis. The project is based on the paper "Systems biology of industrial oxytetracycline production in Streptomyces rimosus: the secrets of a mutagenized hyperproducer" by Beganovic et al. (2023). The paper is referred to as "Paper II" in the course material.

## **Project plan**
### 1. **Background and aims**

The study by Beganovic et al. aims to investigate the properties of a _Streptomyces rimosus_-mutant known for hyperproducing the antibiotic compound oxytetracyclin. This mutant is used in industry for oxytetracyclin production, but the underlying mechanisms describing the hyperproducing properties are not well-studied. Beganovic et al. conducted a multiomics study to investigate these mechanisms, including a genomic, transcriptomic, proteomic and metabolomic analysis. Their aim was to obtain a big-picture view of the mutant, thereby understanding what mechanisms are important for hyperproduction. They compared a wild type _S. rimosus_ (R7), the known hyperproducer _S. rimosus_ HP126, and the HP126 strain with a known oxytetracyclin genetic cluster removed. Additionally, they created modified versions of each of these strains engineered to produce the compound bhimamycin, to facilitate further development of strains producing other antibiotics. 

This project aims at recreating parts of the genomic and transcriptomic part of this study, using the same DNA and RNA datasets. The analyses will consist of comparing the genome and transcriptome of the wild-type _S. rimosus_ and the hyperproducing strain _S. rimosus_ HP126. The main questions to be answered in this project are: what difference is there in the genome and transcriptome between the wild-type (R7) and the hyperprodocing mutant (HP126)? What does this say about the genetic mechanisms controlling hyperproduction? 

The main steps carried out in the project are:
* De novo assembly of long reads obtained using Nanopore sequencing, followed by polishing with short Illumina reads.
* Transcriptomics and differential expression analyses of a hyperproducer S. rimosus (HP126) compared to the wild-type strain (R7).
* Synteny comparison between hyperproducer _S. rimosus_ and the wild-type strain.


### 2. **Data types**

The raw data used in the project are fastq-files from both long- and short-read DNA sequencing data, as well as short-read RNA sequencing data. All of these files are presented in the table below, with details for each file obtained from https://www-ncbi-nlm-nih-gov.ezproxy.its.uu.se/sra. "R7" refers to the wild-type strain of _S. rimosus_, and "HP126" to the hyperproducing mutant.

| File                         | Sequencing technology         | Size |
|-------------------------------|------------------------------|---------------|
| Long-read DNA seq. data (R7)                      | ONT GridION         | 1.9 GB   |
| Long-read DNA seq. data (HP126)                   | ONT GridION         | 1.4 GB   |
| Short-read DNA seq. data, forward strand (R7)     | Illumina MiSeq      | 470.2 MB |
| Short-read DNA seq. data, backward strand (R7)    | Illumina MiSeq      | 470.2 MB |
| Short-read DNA seq. data, forward strand (HP126)  | Illumina MiSeq      | 385.1 MB |
| Short-read DNA seq. data, backward strand (HP126) | Illumina MiSeq      | 385.1 MB |
| RNA seq. data, replicate 1 (R7)                   | Illumina MiSeq      | 632.6 MB |
| RNA seq. data, replicate 2 (R7)                   | Illumina MiSeq      | 623.1 MB |
| RNA seq. data, replicate 3 (R7)                   | Illumina MiSeq      | 568.2 MB |
| RNA seq. data, replicate 1 (HP126)                | Illumina MiSeq      | 580.3 MB |
| RNA seq. data, replicate 2 (HP126)                | Illumina MiSeq      | 583.3 MB |
| RNA seq. data, replicate 3 (HP126)                | Illumina MiSeq      | 623.9 MB |

Corresponding metadata files were also obtained from https://www-ncbi-nlm-nih-gov.ezproxy.its.uu.se/sra, and these will be stored and used in the project. In addition to that, numerous files from assembly, annotation etc. will be generated during the project. 

### 3. **Workflow**

**3.1 Genome analysis**

The main steps in the genome analysis are presented below, together with the software for each step. The genomic analysis will include both Nanopore long-reads and Illumina short-reads, with the short-reads being used to polish and refine the assembly from the long reads.  

| Step                          | Tool(s)                      | Estimated Running Time |
|-------------------------------|------------------------------|---------------|
| Reads quality control     | FastQC                       | ~1 min    |
| Preprocessing of reads    | Trimmomatic, Porechop        | ~10 min (Trimmomatic) + ~2 hours (Porechop)    |
| DNA assembly              | Flye, Pilon                  | ~2 hours (Flye) + 5 min (Pilon)    |
| Assembly evaluation       | QUAST, MUMmerplot            | ~2 min    |
| Annotation                | Prokka, eggNOGmapper         | ~2 min (Prokka) + ~13 hours (eggNOGmapper)    |
| Comparative genomics      | BWA, BLAST                   | ~10 min (BWA) + ~1 min (BLAST)   |


**3.2 Transcriptome analysis**

The transcriptomic part of the project will have the following basic steps: 

| Step                          | Tool(s)                      | Estimated Running Time |
|-------------------------------|------------------------------|---------------|
| Reads quality control     | FastQC                       | ~1 min    |
| Preprocessing of reads    | Trimmomatic                  | ~10 min  |
| RNA mapping               | BWA                          | ~15 min    |
| Read counting             | Htseq                        | ~30 min    |
| Differential expression analysis      | Deseq2           | ~10 min   |

4. **Time plan**

The time plan for this project is based on meeting the following deadlines formulated in the project instruction:

| Step                          | Day                    | 
|-------------------------------|------------------------------|
| Genome assembly     | 07/4                       |
| DNA mapping    | 10/4                 | 
| Polishing               | 22/4                          | 
| Annotation             | 25/4                        |
| Comparative genomics      | 28/4           | 
| RNA trimming     | 02/5                       |
| Read counting    | 14/5                 | 
| DE analysis              | 20/5                          | 
| Github wiki finished             | 23/5                        |
| Project presentation      | 28/5           | 

Since different softwares have different running times, and all of these steps are new for me running this project, it is difficult to correctly assess how much time each step will require. Hence, these deadlines are seen as preliminary and will most likely not be followed completely during the project. As detailed in the workflow section, the only step which is expected to take a significant amount of time is the annotation using eggNOGmapper (13 hours). This run will preferably be carried out over night, and thus requires a bit more planning. The running times for the other projects are significantly shorter, and will be carried out without extensive prior time planning. 

5. **Data handling plan**

A working directory in the HPC UPPMAX will be used during the project. Specific folders will be created for raw data and each part of the analysis (preprocessing, assembly, annotation etc.). Since raw data files are very large and the storage of the working directory in UPPMAX is limited to 32GB, soft links to these files located in another directory will be used. 

Git will be continuosly used for version control during the project. 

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

## **References**

"Systems biology of industrial oxytetracycline
production in Streptomyces rimosus: the secrets
of a mutagenized hyperproducer". Beganovic et al. Microbial Cell Factories (2023) 22:222
https://doi.org/10.1186/s12934-023-02215-x. 
