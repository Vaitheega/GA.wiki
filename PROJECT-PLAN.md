## GENOME ANALYSIS OF ENTEROCOCCUS FAECIUM

### 1. AIM

The aim of this project is to re-analyse sequencing data from Enterococcus faecium in order to identify genes involved in growth and survival in human serum. By reproducing key analyses from the original study, this project will evaluate genome structure, gene function, and differential gene expression under different conditions.

-----
### 2.RESEARCH QUESTIONS

Which genes are differentially expressed in human serum compared to rich medium?
Which genes are essential for survival in serum conditions?
What biological pathways contribute to virulence and adaptation?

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

A1 · Quality Control & Trimming (~1h)
Tools: FastQC, MultiQC, Trimmomatic
Assess raw read quality, remove adapters and low-quality bases, and validate cleaned reads

A2 · Genome Assembly (~17h, bottleneck)
Tools: Flye, BWA, Pilon, RepeatMasker
Assemble long reads into a draft genome, polish using Illumina reads, and mask repetitive regions

A3 · Assembly Evaluation (~2h)
Tools: QUAST, BUSCO, MUMmerplot
Evaluate assembly quality, completeness, and structural accuracy

A4 · Genome Annotation (~13h, bottleneck)
Tools: Prokka, eggNOGmapper, MOB-suite, ABRicate
Predict genes, assign functions, identify plasmids, and detect antibiotic resistance genes

A5A · RNA-seq Analysis (~19h, bottleneck)
Tools: BWA, SAMtools, HTSeq, DESeq2
Map RNA reads, count reads per gene, and identify differentially expressed genes

A5B · Tn-seq Analysis (~2h)
Tools: BWA, SAMtools, TRANSIT
Identify genes essential for survival in human serum

A6 · Visualisation & Additional Analyses
Tools: IGV, BLAST, ACT, SAMtools, BCFtools
Visualise genome features, compare genomes, and analyse variants

-------

### 5.TIME PLAN

The project will be carried out over approximately 7–8 weeks, following the scheduled lab sessions and checkpoints provided in the course.
Due to the computational intensity of some analyses, tasks will also be performed outside lab hours using batch jobs on UPPMAX.

Planned execution workflow:
- Day 1: Perform quality control and trimming; initiate genome assembly (runs overnight)
- Day 2: Evaluate genome assembly; start genome annotation (overnight)
- Day 3: Perform RNA-seq and Tn-seq analyses in parallel
- Day 4: Complete downstream analyses, visualisation, and begin interpretation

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

Large raw data files will be accessed using symbolic links to avoid unnecessary duplication. Metadata will be stored in structured .csv files. All analyses, scripts, and results will be documented and version-controlled using GitHub to ensure reproducibility and transparency.


## 6-Week Project Plan 

| Week | Task | Input | Output |
|------|------|------|--------|
| Week 1 | Project planning & setup | Paper, raw data (.fastq.gz) | Project plan, metadata, folder structure |
| Week 2 | QC & trimming | Raw reads .fastq.gz | QC reports, trimmed reads .fastq.gz |
| Week 3 | Genome assembly | Trimmed reads + long reads | Genome assembly .fasta |
| Week 4 | Evaluation & annotation | Genome .fasta | Quality reports, annotation files (.gff, .faa) |
| Week 5 | RNA-seq & Tn-seq analysis | Trimmed reads + genome | BAM files, count table, essential genes |
| Week 6 | DE analysis & finalisation | Count table, analysis outputs | DE results, plots, final report |