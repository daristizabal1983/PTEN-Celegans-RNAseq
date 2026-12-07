# *In vivo* functional characterization of *PTEN* cancer variants reveals context-dependent phenotypic severity and interindividual variability

**Authors:** David Aristizábal-Corrales\*, Andrés Velázquez-Mudarra\*, Matthias Eder, Franziska Kiem, Saúl Tamayo, Francisco J. Romero-Expósito, Mariona Cots, Alex Lugli, Alba Olaso-Llorca, Marcos Francisco Pérez, Teresa Fernández-Acero, María Isabel Rodríguez-Escudero, Caroline E. Nunes-Xavier, María Olmedo, Víctor J. Cid, Rafael Pulido, Nicholas Stroustrup, and Julián Cerón†  
*\*Equal contribution | †Correspondence: jceron@idibell.cat, jceron@ibv.csic.es*

---

## Overview

This repository contains the reproducible R Markdown pipelines and knitted HTML reports for the pools (bulk) and low-input single-worm RNA-seq analyses in our study modeling human cancer-associated *PTEN* missense variants in *Caenorhabditis elegans* (*daf-18*):

1. **L1 Starved Pools RNA-seq (`01_L1_Pools_RNAseq_Analysis.Rmd`):**
   - Transcriptomic profiling of ~45-worm L1-arrested pools across eight CRISPR-edited *daf-18/PTEN* missense variants (*D68G*, *N92K*, *H105L*, *C150G*, *R175Q*, *C181F*, *R218C*, *Y222D*), the *daf-18(ok480)* null allele, wild-type N2 controls, and *cdc-25.1[S46F]; daf-18[R175Q]* double mutants.
   - Generates **Figure 3A–D**, **Figure S2**, **Figure S3**, **Supplementary Table 2**, and **Supplementary Table 3**.

2. **Single-Worm Adult RNA-seq (`02_SingleWorm_Adult_RNAseq_Analysis.Rmd`):**
   - Low-input single-worm transcriptomics of 90 isogenic day-1 adult *cdc-25.1[S46F]; daf-18[R175Q]* hermaphrodites stratified by phenotypic outcome (**Healthy**, **Pvl** [protruding vulva], and **Rup** [ruptured vulva]; *n* = 30 per class).
   - Filters germline-expressed transcripts using the adult *C. elegans* scRNA-seq atlas (Ghaddar et al., 2023) to isolate somatic transcriptional signatures associated to interindividual variability.
   - Generates **Figure 5B–E**, **Figure S5**, **Figure S6**, **Figure S7**, **Supplementary Table 4**, and **Supplementary Table 4**.

---

## Repository Structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── 01_L1_Pools_RNAseq_Analysis.Rmd          # Source code for L1 pools RNA-seq
├── 01_L1_Pools_RNAseq_Analysis.html         # Knitted report with outputs & sessionInfo()
├── 02_SingleWorm_Adult_RNAseq_Analysis.Rmd  # Source code for single-worm adult RNA-seq
├── 02_SingleWorm_Adult_RNAseq_Analysis.html # Knitted report with outputs & sessionInfo()
└── data/
    ├── sample_annotations.csv               # Sample metadata, genotypes, and replicate IDs (included)
    ├── Wormbase_Gene_Annotation.txt         # WormBase sequence-to-WBGeneID mapping (included)
    ├── CellTypeDatasets/                    # Published germline gene catalogs for benchmarking (included)
    │   ├── Ortiz_2014_tables1.xlsx
    │   ├── Wang2009_S1_germline_all.xls
    │   └── Tzur2018_S11_Table.xlsx
    ├── Enrichment_Wormbase/                 # WormBase TEA output tables for Fig. S4 (included)
    │   ├── TEA_AllGenes_common_Bst_Pvl_SingleW.txt
    │   └── TEA_somatic_DE_both_R_P.txt
    ├── counts.csv                           # [External download — see Data Availability below]
    └── Wormseq_Ghaddar2023/
        └── cds_baseline_post_sub.h5ad       # [External download — see Data Availability below]
```
---

## Data Availability & Setup

Because the processed gene count matrix (292 MB) and single-cell reference atlas (1.88 GB) exceed GitHub's file size limit, please download them into data/ before re-running the .Rmd scripts:

Raw Sequencing Reads (FASTQ):
Deposited at the NCBI Sequence Read Archive (SRA) under BioProject accession PRJNA1505187.

Processed Gene Count Matrix:  (data/counts.csv)

Paired-end reads were aligned to C. elegans WormBase release WS265 using STAR v2.6.0c and quantified with featureCounts v2.0.0.

Download counts.csv.zip from Zenodo (https://zenodo.org/records/24950887), unzip it, and place counts.csv at data/counts.csv.

Adult C. elegans scRNA-seq Reference Atlas (data/Wormseq_Ghaddar2023/cds_baseline_post_sub.h5ad):

Required only for Script 02 (02_SingleWorm_Adult_RNAseq_Analysis.Rmd).

Download cds_baseline_post_sub.h5ad from WormSeq (Ghaddar et al., Science Advances, 2023) and place it at data/Wormseq_Ghaddar2023/cds_baseline_post_sub.h5ad.

## Software Requirements & How to Run

Analyses were executed in R v4.4.1. Required CRAN and Bioconductor packages include:

Normalization & Differential Expression: scran (v1.32.0), DESeq2 (v1.44.0)

Annotation & Atlas Processing: org.Ce.eg.db (v3.19.1), AnnotationDbi, rhdf5, Matrix

Data Manipulation & Visualization: data.table, dplyr, tidyr, tibble, stringr, reshape2, readxl, readr, ggplot2, ggrepel, cowplot, pheatmap, corrplot, dendextend

Complete package versions and session details are recorded in the sessionInfo() section at the end of 01_L1_Pools_RNAseq_Analysis.html and 02_SingleWorm_Adult_RNAseq_Analysis.html.

## Running the Scripts

Clone this repository (https://github.com/[YOUR-GITHUB-USERNAME]/PTEN-Celegans-RNAseq) and place counts.csv and cds_baseline_post_sub.h5ad into data/ as outlined above.

Open either .Rmd file in RStudio and click Knit (or run rmarkdown::render("01_L1_Pools_RNAseq_Analysis.Rmd")).

Output figures and tables are automatically generated in results/L1_pools/ and results/SingleWorm/.

## Citation

If you use this code or data, please cite:

Aristizábal-Corrales, D., Velázquez-Mudarra, A., et al. In vivo functional characterization of PTEN cancer variants reveals context-dependent phenotypic severity and interindividual variability. (2026).

Code archive (Zenodo): https://zenodo.org/records/24950887

Processed count matrix (Zenodo): https://zenodo.org/records/24950887

Raw sequencing data (NCBI SRA): BioProject PRJNA1505187
