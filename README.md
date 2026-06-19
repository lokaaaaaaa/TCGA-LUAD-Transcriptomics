# TCGA-LUAD Transcriptomics Analysis

## Overview
Differential expression and co-expression network analysis of lung adenocarcinoma (LUAD) using TCGA RNA-seq data.

## Dataset
- **Source:** TCGA-LUAD via GDC portal
- **Samples:** 540 Primary Tumor + 59 Normal tissue
- **Genes:** 60,660 → 35,909 after filtering

## Methods
1. **DESeq2** — Differential expression (Tumor vs Normal)
2. **WGCNA** — Weighted gene co-expression network analysis
3. **Survival analysis** — Kaplan-Meier on module eigengenes

## Key Results
- 7,770 upregulated, 1,572 downregulated genes (|LFC| > 1.5, padj < 0.05)
- 10 co-expression modules identified
- Module M1 significantly associated with overall survival (p = 0.022)

## Outputs
| File | Description |
|------|-------------|
| volcano_LUAD_symbols.png | Volcano plot with gene labels |
| module_trait_heatmap.png | Module-trait correlation heatmap |
| survival_M1.png | Kaplan-Meier survival curve (M1) |

## Tools
R, TCGAbiolinks, DESeq2, WGCNA, survminer, ggplot2

## Author
Lokaveenasri — Biotechnology B.Tech, Rajalakshmi Engineering College

