# thyroid-nodule-segmentation-hat-unet
Deep learning-based thyroid nodule segmentation in ultrasound images using HAT-UNet, evaluated on the TN3K and DDTI datasets.
#

This project investigates deep learning approaches for automated thyroid nodule segmentation in 2D ultrasound images. The proposed framework uses **HAT-UNet**, a hybrid architecture designed to improve segmentation performance by integrating attention mechanisms and advanced feature representation.

The project combines the **TN3K** and **DDTI** thyroid ultrasound datasets to develop, train, and evaluate segmentation models for thyroid nodule delineation.

## Project Objectives

- Develop an advanced deep learning framework for thyroid nodule segmentation.
- Investigate the effectiveness of HAT-UNet for ultrasound image segmentation.
- Combine the TN3K and DDTI datasets to improve model training and evaluation.
- Compare the proposed model with established segmentation architectures.
- Evaluate segmentation performance using quantitative metrics and qualitative visualizations.

## Datasets

### TN3K

A thyroid ultrasound dataset containing images and corresponding thyroid nodule segmentation annotations.

### DDTI

A dataset of thyroid ultrasound images with associated nodule annotations, used to support model development and evaluation.

### Combined Dataset

The datasets were combined to create a unified experimental dataset.

| Dataset          | Number of Images |
| ---------------- | ---------------: |
| Combined Dataset |            3,493 |
| Training         |            2,447 |
| Validation       |              432 |
| Testing          |              614 |

The dataset was partitioned into training, validation, and testing subsets using a 70% / 12.4% / 17.6% split.

## Proposed Model

### HAT-UNet

The proposed HAT-UNet framework is designed for thyroid nodule segmentation in ultrasound images.

The model aims to enhance segmentation through improved feature extraction, attention-based feature representation, and encoder-decoder architecture design.

**Input:** 224 × 224 × 3 ultrasound images

**Output:** 224 × 224 × 1 binary segmentation masks

## Models Evaluated

The project includes comparative evaluation of segmentation architectures, including:

- HAT-UNet (Full)
- U-Net
- UNet++
- ResNet-UNet
- MFSE-TransUNet
- Other experimental architectures

## Evaluation Metrics

Segmentation models are evaluated using metrics such as:

- Dice Similarity Coefficient (DSC)
- Intersection over Union (IoU)
- Precision
- Recall
- Accuracy
- Loss

Statistical comparisons may also be performed to investigate differences in segmentation performance across models.

## Technology Stack

- Python
- TensorFlow / Keras
- Deep Learning
- Computer Vision
- Medical Image Analysis
- Ultrasound Image Segmentation
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Google Colab

## Project Workflow

1. Dataset acquisition and preparation
2. Data integration and preprocessing
3. Image normalization and resizing
4. Segmentation mask preparation
5. Model architecture development
6. Model training and optimization
7. Comparative model evaluation
8. Statistical analysis
9. Qualitative segmentation visualization

## Repository Structure

```text
thyroid-nodule-segmentation-hat-unet/
│
├── README.md
├── requirements.txt
├── LICENSE
│
├── notebooks/
│   ├── 01_dataset_preparation.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_unet_baseline.ipynb
│   ├── 04_unet_plus_plus.ipynb
│   ├── 05_resnet_unet.ipynb
│   ├── 06_hat_unet.ipynb
│   ├── 07_model_comparison.ipynb
│   └── 08_statistical_analysis.ipynb
│
├── src/
│   ├── models/
│   ├── preprocessing/
│   ├── training/
│   └── evaluation/
│
├── results/
│   ├── figures/
│   ├── metrics/
│   └── visualizations/
│
├── docs/
│   └── research_documentation/
│
└── configs/
    └── training_config.yaml
```

## Research Significance

Accurate thyroid nodule segmentation in ultrasound images can support computer-aided diagnosis by facilitating consistent delineation of nodules and improving the analysis of ultrasound imaging data.

This project investigates the potential of advanced deep learning segmentation architectures to improve automated thyroid nodule segmentation.

## Research Areas

- Artificial Intelligence
- Deep Learning
- Medical Image Analysis
- Computer Vision
- Ultrasound Imaging
- Semantic Segmentation
- Attention Mechanisms
- U-Net Architectures
- Healthcare AI

## Author

**Tiwalade Modupe Usman**

PhD in Computer Science
Research Interests: Machine Learning, Deep Learning, Computer Vision, Medical Image Analysis, and Healthcare AI.

---

*This repository contains research code and experimental materials. Dataset access and redistribution are subject to the original dataset providers' terms and conditions.*
