**PCA Analysis in R from CSV
**
This repository contains a reproducible workflow for performing Principal Component Analysis (PCA) in R using a CSV input file. The script is designed for omics-style datasets (e.g., RNA-seq, metabolomics, proteomics) where:

Rows = Features (genes, metabolites, etc.)
Columns = Samples
First row = Sample group labels
First column = Feature IDs

**Repository Structure**
.
├── Data.csv
├── PCA_analysis.R
├── PCA_scores.csv
├── PCA_loadings.csv
├── PCA_PC1_PC2.png
└── README.md

**Input Data Format**

The expected CSV format:

Feature	Sample1	Sample2	Sample3	...
Group	Control	Control	Treated	...
Gene1	120	130	500	...
Gene2	55	60	300	...

Row 1 (after header): Group labels
Column 1: Feature IDs
Remaining cells: Numeric values

**Requirements**

Install required packages in R:
install.packages("ggplot2")
Load package:
library(ggplot2)

**How to Run the PCA**

Open RStudio
Set working directory to project folder
Place Data.csv inside the folder

Run:

source("PCA_analysis.R")

**Analysis Steps**

The script performs:

Data import
Metadata extraction (sample groups)
Numeric matrix conversion
Log transformation (log1p)
Centering and scaling
PCA using prcomp
PC1 vs PC2 visualization

Export of:

PCA scores
PCA loadings
Publication-ready PNG figure

**Outputs**
PCA Scores

Coordinates of each sample in PCA space.
Saved as:

PCA_scores.csv
PCA Loadings

Contribution of each feature to each principal component.

Saved as:

PCA_loadings.csv
PCA Plot

PC1 vs PC2 colored by group.

Saved as:

PCA_PC1_PC2.png

**Variance Explained**

Variance explained by each PC is calculated as:

(pca$sdev^2) / sum(pca$sdev^2)

This allows interpretation of clustering patterns.

**Notes**

Log transformation reduces dominance of highly abundant features.
Scaling ensures equal contribution of all variables.
Suitable for exploratory analysis of high-dimensional omics data.
Can be extended to include:

Feature filtering
Batch correction
Scree plots
3D PCA visualization

**Recommended Extensions**

For RNA-seq count data, consider:

DESeq2 VST transformation
Variance filtering before PCA

For metabolomics:

Pareto scaling
Missing value imputation before PCA

**Author**

Fernando Lopes
Reproducible data analysis in R
