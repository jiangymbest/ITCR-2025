# README
Acute Myeloid Leukemia Heatmap

This repository contains an R Notebook that generates a clustering heatmap of RNA-seq data from an acute myeloid leukemia (AML) mouse model dataset. The workflow leverages refine.bio processed data, clustering, and visualization tools to explore gene expression patterns under different genetic mutations and treatment conditions.

Dataset is here: 

Source: SRP070849 – Shih et al., 2017

Samples: 19 AML mouse samples

Processing: Data downloaded pre-processed and quantile normalized from refine.bio

Reference: Shih et al., 2017, Nature Medicine

Analysis Overview

Setup

Creates data, results, and plots directories.

Data Import

Reads RNA-seq expression matrix and sample metadata.

Aligns metadata with expression data.

Gene Selection

Computes variance per gene.

Filters to keep genes in the top quartile of variance.

Annotations

Samples annotated by mutation (TET2, IDH2, WT) and treatment (Vehicle, AG-221, 5-Azacytidine).

Heatmap

Uses pheatmap to cluster samples and genes.

Row-scaled expression values.

Annotated by mutation and treatment group.

Outputs

results/top_quartile_variance_genes.tsv – high-variance gene matrix

plots/aml_heatmap.png – annotated heatmap

Requirements

R (≥ 4.0)

CRAN packages:

pheatmap

magrittr

dplyr

readr

tibble

sessioninfo

You can install missing dependencies automatically within the notebook.

Usage

Clone this repository:

git clone https://github.com/yourusername/aml-heatmap.git
cd aml-heatmap


Download the dataset from refine.bio into the data/SRP070849/ directory.

Files required:

SRP070849.tsv (expression matrix)

metadata_SRP070849.tsv (sample metadata)

Open the R Notebook (.Rmd file) in RStudio or run it with:

rmarkdown::render("aml_heatmap.Rmd")


Results and plots will be saved to the results/ and plots/ folders.

Citation

If you use this workflow or dataset, please cite:

Shih AH, et al. Mutational cooperativity linked to combinatorial epigenetic gain of function in acute myeloid leukemia. Nat Med. 2017. PMID: 28193779

refine.bio – https://www.refine.bio
