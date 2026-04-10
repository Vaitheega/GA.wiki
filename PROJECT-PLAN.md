## GENOME ANALYSIS - RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum

### 1. AIM

The aim of this project is to re-analyse sequencing data from Enterococcus faecium in order to identify genes involved in growth and survival in human serum. By reproducing key analyses from the original study, this project will evaluate genome structure, gene function, and differential gene expression under different conditions.

-----
### 2.RESEARCH QUESTIONS

1. Which genes are differentially expressed in human serum compared to rich medium?
2. Which genes are essential for survival in serum conditions?
3. What biological pathways contribute to virulence and adaptation?

-------

### 3.DATA DESCRIPTION

The dataset consists of publicly available sequencing data obtained from the NCBI Sequence Read Archive (SRA). 
The project includes:
* Long-read sequencing data (Nanopore/PacBio) for genome assembly
* Short-read sequencing data (Illumina) for polishing and RNA-seq analysis
Tn-seq data to identify essential genes

All datasets correspond to E. faecium grown under different conditions (e.g., rich medium vs human serum).

-------



<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/d2276102-32ee-4549-8069-9ae0769bd7aa" />

### 4.ANALYSIS PLAN


| Step | Analysis | Tools | Description | Time |
|------|---------|-------|------------|------|
| A1 | Quality Control & Trimming | FastQC, MultiQC, Trimmomatic | Assess raw read quality, remove adapters and low-quality bases, and validate cleaned reads | ~1h |
| A2 | Genome Assembly | Flye, BWA, Pilon, RepeatMasker | Assemble long reads into a draft genome, polish using Illumina reads, and mask repetitive regions | ~17h ⚠ |
| A3 | Assembly Evaluation | QUAST, BUSCO, MUMmerplot | Evaluate assembly quality, completeness, and structural accuracy | ~2h |
| A4 | Genome Annotation | Prokka, eggNOGmapper, MOB-suite, ABRicate | Predict genes, assign functions, identify plasmids, and detect antibiotic resistance genes | ~13h ⚠ |
| A5A | RNA-seq Analysis | BWA, SAMtools, HTSeq, DESeq2 | Map RNA reads, count reads per gene, and identify differentially expressed genes | ~19h ⚠ |
| A5B | Tn-seq Analysis | BWA, SAMtools, TRANSIT | Identify genes essential for survival in human serum | ~2h |
| A6 | Visualisation & Additional Analyses | IGV, BLAST, ACT, SAMtools, BCFtools | Visualise genome features, compare genomes, and analyse variants | — |

-------

### 5.TIME PLAN

The project will be carried out over approximately 6 weeks, following the scheduled lab sessions and checkpoints provided in the course.
Due to the computational intensity of some analyses, tasks will also be performed outside lab hours using batch jobs on UPPMAX.

Planned execution workflow:

| Week | Task | Input | Output |
|------|------|-------|--------|
| Week 1 | Perform quality control and trimming; initiate genome assembly  | Raw reads (.fastq.gz) | QC reports, trimmed reads, draft genome assembly (.fasta) |
| Week 2 | Evaluate genome assembly; start genome annotation | Assembly (.fasta) | Quality reports (QUAST, BUSCO), annotation files (.gff, .faa) |
| Week 3 | Perform RNA-seq and Tn-seq analyses in parallel | Trimmed reads + genome | BAM files, count table, essential genes |
| Week 4 | Complete downstream analyses, including visualisation and preliminary interpretation | Analysis outputs (counts, BAM, annotations) | Plots, visualisations, preliminary results |
| Week 5 | Perform detailed result interpretation and compare findings with the reference study | Analysis results | Biological insights, comparison summary |
| Week 6 | Finalise GitHub documentation, prepare figures, and complete presentation | All results and figures | Final report, GitHub wiki, presentation slides |




Longer analyses such as genome assembly, RNA-seq processing, and functional annotation will be prioritised early and executed using batch jobs to optimise time efficiency.

-------

### 6. POTENTIAL BOTTLENECKS

Several steps in the workflow are computationally intensive and may act as bottlenecks, particularly genome assembly, RNA-seq analysis, and functional annotation. These steps require long runtimes and large storage space due to the generation of intermediate files such as BAM files.

To address these challenges, computationally demanding analyses will be executed as batch jobs on UPPMAX. Independent steps will be run in parallel where possible, and large intermediate files will be removed after validation to optimise storage usage.

-------

### 7. DATA MANAGEMENT PLAN

The project data will be organised using a structured directory system separating raw data, processed data, analysis outputs, and code.

- data/ (raw, trimmed, metadata)
- analyses/ (step-wise results)
- code/ (scripts and commands)
- results/ (final outputs)

Large raw data files will be accessed using symbolic links to avoid unnecessary duplication. Intermediate files such as BAM files will be removed after validation to optimise storage usage.Metadata will be stored in structured .csv files. 
All analyses, scripts, and results will be documented and version-controlled using GitHub to ensure reproducibility and transparency.

