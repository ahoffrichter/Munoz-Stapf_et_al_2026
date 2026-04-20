# Muñoz-Stapf et al. 2026 — Bulk RNA-seq Analysis

This repository contains the R analysis script used to generate the figures in Muñoz-Stapf et al. 2026.

## Original analysis environment

The figures were originally generated using:

- **R** 4.4.x  
- **Bioconductor** 3.19  
- Key package versions:
  - `clusterProfiler` 4.12.6
  - `AnnotationDbi` 1.66.0
  - `org.Hs.eg.db` 3.19.1
  - `GO.db` 3.19.1
  - `DESeq2` 1.44.x

## Reproducing the analysis

### Option 1: Docker (recommended)

This is the most reliable way to reproduce the exact original environment (R 4.4 + Bioconductor 3.19).

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. Clone this repository
3. Open in VS Code or Positron — you will be prompted to **"Reopen in Container"**
4. Once inside the container, the environment is restored automatically via `renv::restore()`

Alternatively, run manually:

```bash
docker pull bioconductor/bioconductor_docker:RELEASE_3_19
docker run -it --rm \
  -v /path/to/this/repo:/home/rstudio/project \
  bioconductor/bioconductor_docker:RELEASE_3_19
```

Then inside R:
```r
setwd("/home/rstudio/project")
renv::restore()
```

### Option 2: Run with current R/Bioconductor versions

If you do not have Docker, you can run the analysis with a more recent R and Bioconductor version. Minor differences in results are possible.

1. Install [R](https://cran.r-project.org/) (>= 4.4)
2. Open the project and restore the package environment:

```r
install.packages("renv")
renv::restore()
```

## Repository structure

```
.
├── .devcontainer/
│   └── devcontainer.json       # Docker dev container config (R 4.4 + Bioc 3.19)
├── r-scripts/
│   └── bulkRNAseq_Munoz_et_al_2023.Rmd   # Main analysis script
├── raw_data/                   # Input data files
├── renv.lock                   # Locked package versions
└── README.md
```

## Session info

```
R version 4.4.x
Bioconductor 3.19
Platform: x86_64-apple-darwin20
```
