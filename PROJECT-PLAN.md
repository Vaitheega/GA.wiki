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

### 4.ANALYSIS PLAN

| Step | Analysis | Tools | Description | Time |
|------|---------|-------|------------|------|
| A1 | Quality Control & Trimming | FastQC, MultiQC, Trimmomatic | Assess raw read quality, remove adapters and low-quality bases, and validate cleaned reads | ~1h |
| A2 | Genome Assembly | Canu | Assemble long reads into a draft genome | ~17h ⚠ |
| A3 | Assembly Evaluation | QUAST, BUSCO, MUMmerplot | Evaluate assembly quality, completeness, and structural accuracy, including synteny comparison | ~2h |
| A4 | Genome Annotation | Prokka | Predict genes and generate annotation files for downstream analyses | <5 min |
| A5A | RNA-seq Analysis | BWA, SAMtools, HTSeq, DESeq2 | Map RNA reads, count reads per gene, and identify differentially expressed genes | ~19h ⚠ |
| A5B | Tn-seq Analysis | BWA, SAMtools, TRANSIT | Identify genes essential for survival in human serum | ~2h |
| A6 | Genome Comparison (Extra) | BLAST, ACT | Compare assembled genome with reference to assess synteny | ~30 min |
| A7 | Variant Analysis (Extra) | SAMtools, BCFtools | Identify SNPs and genomic variants | ~1–2h |

-------

### 5.TIME PLAN

The project will be carried out over approximately 6 weeks, following the scheduled lab sessions and checkpoints provided in the course.
Due to the computational intensity of some analyses, tasks will also be performed outside lab hours using batch jobs on UPPMAX.

Planned execution workflow:

| Week | Task | Input | Output |
|------|------|-------|--------|
| Week 1 | Perform quality control and trimming; initiate genome assembly (Canu) | Raw reads (.fastq.gz) | QC reports, trimmed reads, draft genome assembly (.fasta) |
| Week 2 | Evaluate genome assembly and perform genome annotation (Prokka) | Assembly (.fasta) | Quality reports (QUAST, BUSCO), annotation files (.gff, .faa) |
| Week 3 | Perform RNA-seq analysis (mapping, counting, differential expression) | Trimmed RNA reads + genome | BAM files, count table, DE results |
| Week 4 | Perform Tn-seq analysis and SNP/variant calling | Tn-seq reads + BAM files | Essential genes list, variants (.vcf) |
| Week 5 | Visualisation and detailed result interpretation; compare with reference study | Analysis outputs (DE results, variants, annotations) | Plots, biological insights, comparison summary |
| Week 6 | Finalise GitHub documentation, prepare figures, and complete presentation | All results and figures | Final report, GitHub wiki, presentation slides |




Longer analyses such as genome assembly, RNA-seq processing, and functional annotation will be prioritised early and executed using batch jobs to optimise time efficiency.

-------
### 6. EXTRA ANALYSES

🔸Genome Comparison

Tools: BLAST, ACT

Compares the assembled genome with a reference to assess similarity and identify structural differences.

🔸Variant Analysis

Tools: SAMtools, BCFtools

Detects SNPs and small variants, providing insights into genetic differences and potential functional impact.

-------

### 7. POTENTIAL BOTTLENECKS

Several steps in the workflow are computationally intensive and may act as bottlenecks, particularly genome assembly, RNA-seq analysis, and functional annotation. These steps require long runtimes and large storage space due to the generation of intermediate files such as BAM files.

To address these challenges, computationally demanding analyses will be executed as batch jobs on UPPMAX. Independent steps will be run in parallel where possible, and large intermediate files will be removed after validation to optimise storage usage.

-------

### 8. DATA MANAGEMENT PLAN

The project data will be organised using a structured directory system separating raw data, processed data, analysis outputs, and code.

- data/ (raw, trimmed, metadata)
- analyses/ (step-wise results)
- code/ (scripts and commands)
- results/ (final outputs)

Large raw data files will be accessed using symbolic links to avoid unnecessary duplication. Intermediate files such as BAM files will be removed after validation to optimise storage usage.Metadata will be stored in structured .csv files. 
All analyses, scripts, and results will be documented and version-controlled using GitHub to ensure reproducibility and transparency.

