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
