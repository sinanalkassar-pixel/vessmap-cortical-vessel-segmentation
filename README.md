# Explainable Self-Calibrating Preprocessing for Cortical Vessel Segmentation

Code accompanying the paper:

**"Explainable Self-Calibrating Preprocessing for Cortical Vessel Segmentation:
An Ablation-Driven Pipeline for Confocal Fluorescence Microscopy"**
Sinan AlKassar, Research and Development Directorate, Ministry of Higher
Education and Scientific Research, Iraq.
Submitted to the *Journal of Medical Imaging* (SPIE).

## Overview

This repository contains the notebook used to produce all results in the paper:
a self-calibrating preprocessing pipeline for blood vessel segmentation on
confocal fluorescence microscopy of the mouse cortex, evaluated on the VessMAP
dataset. The pipeline uses an scSE U-Net++ with an EfficientNet-B4 encoder and a
density-adaptive Tversky + Focal loss, and the preprocessing chain is selected by
a five-fold ablation.

## Dataset

The VessMAP dataset is not redistributed here. It is publicly available under a
Creative Commons Attribution (CC BY) license from:

- Zenodo: https://zenodo.org/records/10045265
- Source publication: da Silva et al., *PLOS ONE* 20(5):e0322048, 2025.

Download the dataset from the link above and place it in the path expected by the
notebook (see the configuration cell near the top of the notebook).

## Contents

- `blood-vessel-segmentation-v5-final-complete.ipynb` — the complete pipeline:
  preprocessing, quality-feature estimation, model definition, five-fold
  cross-validation, ablation study, SHAP analysis, and leave-one-dataset-out
  experiments.

## Requirements

The notebook was developed and run on the Kaggle platform using a single
NVIDIA T4 GPU. Main dependencies:

- Python 3.10+
- PyTorch
- segmentation-models-pytorch
- scikit-image, scikit-learn
- SHAP
- numpy, pandas, matplotlib

## How to run

1. Download the VessMAP dataset from the Zenodo link above.
2. Open the notebook (locally with Jupyter, or on Kaggle).
3. Set the dataset path in the configuration cell.
4. Run the cells in order. The ablation cell has a parameter
   `N_ABLATION_FOLDS` (set to 1 for a fast single-fold run, or 5 to
   reproduce the published five-fold ablation).

## Notes on reproducibility

A fixed random seed (42) is used throughout. The five-fold cross-validation,
ablation, and leave-one-dataset-out experiments are deterministic given the
same data and environment, though minor numerical differences can occur across
GPU hardware and library versions.

## License

This code is released under the MIT License. See the `LICENSE` file for details.

## Citation

If you use this code, please cite the paper:
