# TB-CXR-Diffusion-Project

# Diffusion-Based Unsupervised Preprocessing for Chest X-Ray Enhancement in Tuberculosis Detection

## Project Overview

This research investigates diffusion-based unsupervised preprocessing for chest X-ray (CXR) enhancement and explores a separate deep-learning approach for tuberculosis (TB) classification.

The project has two experimental tracks:

1. **CXR Enhancement:** Evaluation of a conditional diffusion model and a residual CNN for image restoration using the IN-CXR dataset.
2. **TB Classification:** Evaluation of baseline and improved CNN classifiers using the Shenzhen Hospital Chest X-ray dataset.

These tracks are evaluated separately. Image enhancement results do not establish improved clinical TB detection.

## Datasets

### IN-CXR Dataset
- 307 Normal images.
- 962 Abnormal images.
- Total: 1,269 DICOM images.
- Preprocessed to 256 × 328 grayscale arrays.
- Normal and Abnormal categories are image categories, not confirmed TB diagnostic labels.

### Shenzhen Hospital Dataset
- 662 chest X-ray images.
- 326 Normal images.
- 336 TB-consistent abnormal images.
- Clinical readings used to construct classification labels.

## Methodology

### Image Enhancement
- DICOM preprocessing and normalization.
- CLAHE-based enhancement.
- Conditional diffusion model.
- Residual CNN restoration model.
- Image-quality evaluation using MAE, RMSE, SSIM and additional analyses.

### TB Classification
- Baseline CNN.
- Improved CNN using weighted loss and AdamW optimization.
- Evaluation using accuracy, sensitivity, specificity, F1-score, ROC-AUC and confusion matrices.

## Selected Experimental Results

### Residual CNN
- MAE: 0.022628 → 0.015159
- RMSE: 0.026879 → 0.018510
- SSIM: 0.846173 → 0.938959

These are synthetic-degradation, full-reference image-quality results and do not establish clinical effectiveness.

### Shenzhen Classification
- Recreated improved CNN accuracy: 80.00%
- Balanced accuracy: 80.03%
- Sensitivity: 78.43%
- Specificity: 81.63%
- ROC-AUC: 0.8832

These are experimental benchmark results. The test set had been examined in earlier project work, so the results should not be interpreted as an untouched independent evaluation.

## Repository Contents

- `TB_CXR_Diffusion_Project_Final_Clean.ipynb` — Main research notebook.
- `TB_CXR_Diffusion_Project_Backup_Clean.ipynb` — Backup notebook.
- `TB_CXR_Research_Results.zip` — Consolidated research results, metrics, plots and summaries.

## Limitations

- IN-CXR Normal/Abnormal categories are not verified TB diagnostic labels.
- Patient-level splitting was not possible for IN-CXR because patient identifiers were unavailable.
- The diffusion restoration experiment did not establish sufficiently faithful image restoration.
- Synthetic degradation and image-quality metrics do not establish clinical validity.
- Shenzhen labels represent radiographic readings of TB-consistent findings, not necessarily microbiologically confirmed active TB.
- The Shenzhen evaluation is exploratory and requires independent validation.

## Research Status

This repository documents experimental research and reproducible analysis. It is not a clinically validated diagnostic system.

## License

License to be determined.
