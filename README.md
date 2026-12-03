# PG-MSANet3D: Prior-Guided Multi-Scale Attention Network for 3D Brain Tumor Segmentation

Research codebase for **Prior-Guided Multi-Scale Attention Network for Accurate 3D Brain Tumor Segmentation from Multimodal MRI** (T1, T1ce, T2, FLAIR), covering Whole Tumor (WT), Tumor Core (TC), and Enhancing Tumor (ET).

## Overview
- **Proposed Model:** PG-MSANet3D (PGMS3D, ~1.079M parameters)
- **Baselines & Ablations:** U-Net3D, 3D ResUNet, nnU-Net3D, SwinUNETR, MedNeXt3D, AttOnly3D, MSOnly3D, MSAtt3D, PGOnly3D, PGAtt3D, and PGMS3D
- **Benchmark:** 300 BraTS cases (255 development / 5-fold CV, 45 locked test) across BraTS 2021 and BraTS 2024 subsets
- **Tech Stack:** Python 3.12 / 3.13, PyTorch (torch.amp with GradScaler and autocast), MONAI, NIfTI (.nii.gz)

## Setup

