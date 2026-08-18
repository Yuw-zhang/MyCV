# Multi-scale Pathomics Datasets for TCGA COAD and READ Cohorts

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21985178.svg)](https://doi.org/10.5281/zenodo.21985178)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

This repository contains the multi-scale Pathomics datasets generated from Whole Slide Images (WSIs) of The Cancer Genome Atlas (TCGA) colonic adenocarcinoma (COAD) and rectal adenocarcinoma (READ) cohorts.

--------

## 📌 Dataset Overview
- **Cohorts**: TCGA-COAD (347 slides) & TCGA-READ (99 slides)
- **Total WSIs**: 446 Whole Slide Images
- **Directory Structure**: Folders are organized into two parallel directory structures prefixed by cohort name:
  - `TCGA_COAD_*`
  - `TCGA_READ_*`
- **File Naming Convention**:
  - **Standard Files** (TXTs, Maps, Segmentations): Named using the full TCGA Slide Identifier, e.g., `TCGA-4T-AA8H-01Z-00-DX1.A46C759C-74A2-4724-B6B5-DECA0D16E029`
  - **8-Panel Heatmaps**: Named using the truncated TCGA Case Identifier, e.g., `TCGA-4T-AA8H.png` (since only primary `DX1` diagnostic slides were processed).
- **Slide Linking**: Files sharing the same base slide identifier across different directories correspond to the exact same WSI and can be directly linked for multi-modal analysis.

--------

## 📁 Directory Structure & File Specifications

```text
.
├── <COHORT>tumor_patch_prediction_txt/
├── <COHORT>lym_patch_prediction_txt/
├── <COHORT>tissue_level_tumor_til_map/
├── <COHORT>tia_vs_sbu_tumor_segmentation/
├── <COHORT>hovernet_segmentation/
├── <COHORT>cellular_level_tumor_til_map/
├── <COHORT>8panel_heatmaps/
├── tcga_metadata.xlsx
└── usage_notes.xlsx
```
* Note: `<COHORT>` can be either `TCGA_COAD_` or `TCGA_READ_`.

--------

## 🔍 Folder Details & Data Interpretation

### 1. Patch-Level Prediction Text Files (`txt`)

* **`<COHORT>_tumor_patch_prediction_txt/`**
  * **File Count**: 446 files (TCGA-COAD [347] & TCGA-READ [99])
  * **Format**: Tab-delimited text files
  * **Columns**: `x`, `y`, `p_epithelium`, `p_stroma`, `p_tumor`, `p_necrosis`, `p_dysplasia`
  * **Interpretation**: Each line represents a single patch extracted from the WSI. `(x, y)` denotes the top-left spatial pixel coordinates on the WSI at full magnification, followed by model-predicted classification probabilities for 5 tissue types.

* **`<COHORT>_lym_patch_prediction_txt/`**
  * **File Count**: 446 files (TCGA-COAD [347] & TCGA-READ [99])
  * **Format**: Tab-delimited text files
  * **Columns**: `x`, `y`, `p_lymphocyte`
  * **Interpretation**: Contains spatial coordinates `(x, y)` and the predicted probability of lymphocyte for each patch.

### 2. Spatial Tumor-TIL Maps (`png`)

* **`<COHORT>_tissue_level_tumor_til_map/`** & **`<COHORT>_cellular_level_tumor_til_map/`**
  * **File Count**: 446 files (TCGA-COAD [347] & TCGA-READ [99])
  * **Format**: Standardized PNG images
  * **Resolution Mapping**: **$1\text{ pixel} = \text{one } 50 \times 50\,\mu\text{m patch at } 40\times\text{ magnification}$**.
  * **Color Encoding**:
    * **Yellow**: Tumor regions
    * **Red**: Lymphocytes / Tumor-Infiltrating Lymphocytes (TILs)
    * **Gray**: Non-tumor / non-lymph tissue regions
  * **Interpretation**: Generates low-resolution spatial maps reflecting tissue-level and cellular-level Tumor-TIL spatial interaction architectures.

### 3. External Validation Segmentation Masks (`png`)

* **`<COHORT>_tia_vs_sbu_tumor_segmentation/`**
  * **File Count**: 446 files (TCGA-COAD [347] & TCGA-READ [99])
  * **Format**: PNG images
  * **Interpretation**: Used for external validation by comparing patch-level tumor detection performance between our model and the open-source TIAToolbox baseline.

### 4. Cellular-Level Segmentation & Classification (`txt`)

* **`<COHORT>_hovernet_segmentation/`**
  * **File Count**: 446 files (TCGA-COAD [347] & TCGA-READ [99])
  * **Format**: Tab-delimited text files
  * **Columns**: Bounding box (`bbox`), centroid, contour coordinates, cell type classification, probability, and nuclear diameter.
  * **Cell Type Label Mapping (HoVer-Net Standard)**:
    * `1`: **Neoplastic**
    * `2`: **Inflammatory**
    * `3`: **Connective** 
    * `4`: **Dead**
    * `5`: **Non-neoplastic Epithelial**
  * **Interpretation**: Detailed level nuclear segmentation and cell-type classification results generated via HoverNet.

### 5. Summary Composite Visualization Heatmaps (`.png`)

* **`<COHORT>_8panel_heatmaps/`**
  * **File Count**: 446 files (TCGA-COAD [347] & TCGA-READ [99])
  * **Format**: PNG images
  * **Interpretation**: Comprehensive summary panels combining 8 multi-scale tissue- and cellular-level maps per WSI into a single composite figure for rapid visual quality evaluation and cohort-wide assessment.

### 6. Aggregated Metadata & Guidance (`.xlsx`)

* **`tcga_metadata.xlsx`** (1 file)
  * **Key Fields**: Patient age, sex, AJCC stage, MSI status, immune subtype, physical tumor size, tumor grade, TILs percentage, cell counts, and sTILs density.
  * **Interpretation**: Comprehensive patient- and slide-level clinical, molecular, and computational pathomics metadata linked by TCGA barcodes.

* **`usage_notes.xlsx`** (1 file)
  * **Interpretation**: Operational documentation detailing data generation workflows, model provenance, and recommended translational applications.
