# Swin-Transformer-Model-for-Brain-Tumor-Segmentation
Deep learning-based brain tumor segmentation using a Swin Transformer with Edge-Aware Fusion on multimodal MRI images from the BraTS 2021 dataset.


## Overview

This project presents a deep learning framework for brain tumor segmentation using a **Swin Transformer integrated with an Edge-Aware Fusion module**. The proposed approach combines global contextual information with local boundary features to improve the segmentation of tumor regions in multimodal brain MRI scans.

The model is evaluated using the **BraTS 2021 dataset**, which contains MRI scans with annotated brain tumor regions.

## Proposed Method

The framework consists of the following components:

- **Swin Transformer Encoder:** Extracts hierarchical features and captures long-range contextual information from MRI images.
- **Edge-Aware Module:** Focuses on local structural details and tumor boundary information.
- **Feature Fusion Module:** Integrates contextual features from the encoder with edge-related information.
- **Decoder:** Reconstructs spatial details and generates the final tumor segmentation maps.

The proposed architecture aims to improve the identification of complex tumor structures and boundary regions.

## Dataset

The model uses the **BraTS 2021 Brain Tumor Segmentation dataset**.

The dataset includes four MRI sequences:

- T1
- T1ce
- T2
- FLAIR

The segmentation task focuses on three tumor regions:

- **Whole Tumor (WT)**
- **Tumor Core (TC)**
- **Enhancing Tumor (ET)**

Dataset access and usage are subject to the official BraTS dataset terms.

## Performance

The proposed model achieved the following Dice scores:

| Tumor Region | Dice Score |
|---|---:|
| Enhancing Tumor (ET) | 75.09% |
| Tumor Core (TC) | 84.70% |
| Whole Tumor (WT) | 90.98% |

These results demonstrate the model's segmentation performance across different tumor regions.

## Technologies Used

- Python
- Deep Learning
- Swin Transformer
- Medical Image Segmentation
- Multimodal MRI
- BraTS 2021 Dataset

*Add the specific deep learning framework and libraries used in your implementation, such as PyTorch, if applicable.*

## Repository Structure

```text
Brain-Tumor-Segmentation/
│
├── dataset/                 # MRI dataset (not included)
├── models/                  # Model architecture
├── preprocessing/            # MRI preprocessing scripts
├── training/                 # Training pipeline
├── evaluation/               # Evaluation and metrics
├── results/                  # Results and visualizations
├── README.md
└── LICENSE
```

*Update this structure to match your actual repository files.*

## Future Scope

- Improve segmentation accuracy for smaller tumor regions.
- Explore advanced feature fusion strategies.
- Optimize model efficiency and computational requirements.
- Evaluate generalization across additional MRI datasets.

## Research Focus

This project explores the integration of transformer-based contextual learning and edge-aware feature extraction for improved brain tumor segmentation in medical imaging.



This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

