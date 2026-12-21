# scRNAseq-system-immunology-demo-2026104891

## Project overview
R scripts for a basic scRNA-seq analysis workflow using Seurat.

## Analysis workflow
1. scripts/01_create_seurat_object.R - Load 10X data and create Seurat object.
2. scripts/02_qc_cluster_marker.R - QC, clustering, UMAP and marker genes.

## Directory structure
scripts/  data/  results/  figures/  docs/

## Running order
Rscript scripts/01_create_seurat_object.R
Rscript scripts/02_qc_cluster_marker.R

## Notes
Large sequencing data and Seurat objects are not uploaded to GitHub.
