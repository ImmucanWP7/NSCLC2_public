# Publication

This repo contains the code for the analysis of the data for the publication from Schulz, Morfouace et al. entitled "Comprehensive characterization of early-stage Non-Small Cell Lung cancers with multi-modal data integration ".
A preprint of the publication can be found on MedRxiv: [Preprint](https://www.medrxiv.org/content/10.1101/2025.11.10.25339890v1)

# Installation and requirements
The code uses R and was run under R 4.2.2. with BioConductor version 3.16. For R installation please follow instructions [here](https://cran.r-project.org/) and for Bioconductor [here](https://bioconductor.org/).
Numerous libraries need to be installed. They can be found at the beginning of each script.

The analysis of the public scRNA-seq data was performed using R 4.6.1 and Bioconductor 3.23.

Typically, installation will take 1-2 hours when starting from scratch. Computations were performed on ubuntu 22.04 with 16 cores and 128 gb of RAM. While some of the functions can be run on smaller systems, the computations can be heavy and are parallelized. Parallelization parameters should be adapted to available system resources. The processing of the mIF and IMC data will run for about 1 day each on the machine specified above. The processing of the tableReports for WES and RNAseq counts will typically run 1-2 hours.

# Data

## Clinical data

The clinical data is available upon request from EORTC. For more information please see here: [IMMUcan](https://immucan.eu/data-samples-request/) or contact the corresponding author.

## Raw data

The raw multiplexed immunofluorescence (mIF) and Hematoxylin & Eosin (H&E) images are in the process of deposition. Please contact the corresponding author for more information.
The Imaging Mass Cytometry (IMC) data is available as .tiff files and not as the original, proprietary .mcd format in one of the listed zenodo repos below.

- WES data: [EGA](https://ega-archive.org/datasets/EGAD50000002235)
- Transcriptomics data: [EGA](https://ega-archive.org/datasets/EGAD50000002236)
- The H&E data repo will be listed here once the data is deposited
- The multiplexed immunofluorescence data repo will be listed here once the data is deposited

# Usage

Each raw data folder contains subfolders with input that can be used for processing using scripts named according to each of the data types.

