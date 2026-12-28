# Face Presentation Attack Detection Using Vision Transformers

An experimental study of Vision Transformer (ViT) and Swin Transformer for Face Presentation Attack Detection (FPAD) under different training scenarios.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![ViT](https://img.shields.io/badge/Vision_Transformer-7454C6?style=flat-square)
![Swin Transformer](https://img.shields.io/badge/Swin_Transformer-397DE0?style=flat-square)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-22314E?style=flat-square)
![Biometrics](https://img.shields.io/badge/Biometrics-00897B?style=flat-square)
![Developed](https://img.shields.io/badge/Developed-2025-7454C6?style=flat-square)

## Project Overview

Face Presentation Attack Detection (FPAD) aims to distinguish bona fide facial presentations from presentation attacks targeting face recognition systems.

This project explores transformer-based architectures for FPAD using Vision Transformer (ViT) and Swin Transformer, with experiments conducted on the NUAA and SiW-Mv2 datasets.

## Project Objectives

- Explore transformer-based architectures for face presentation attack detection.
- Apply transfer learning using pretrained vision models.
- Investigate full-data and episodic training strategies.
- Explore model performance under few-shot and one-shot configurations.
- Evaluate classification performance using biometric security metrics.
- Analyze the strengths and limitations of transformer-based approaches.
  
## Models

- Vision Transformer (ViT)
- Swin Transformer (Swin-T)

## Experimental Scenarios

- Full-Data Training
- Few-Shot Configuration
- One-Shot Configuration

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- APCER (Attack Presentation Classification Error Rate)
- BPCER (Bona Fide Presentation Classification Error Rate)
- ACER (Average Classification Error Rate)

## Technologies

- Python
- PyTorch
- Torchvision
- Hugging Face Transformers
- Scikit-learn
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

  
## Datasets

### NUAA Photograph Imposter Database

A face presentation attack dataset designed to distinguish genuine facial images from photographic attacks.

- Image-based dataset.
- Binary classification: Real and Spoof.
- Used for both ViT and Swin Transformer experiments.
- Evaluation set: 9,123 images.

Dataset: [NUAA on Kaggle](https://www.kaggle.com/datasets/aleksandrpikul222/nuaaaa)

### SiW-Mv2 (Spoof in the Wild)

A more diverse face presentation attack dataset containing multiple attack types and recording conditions.

- Video-based dataset.
- Frame-based image classification.
- Used for Vision Transformer experiments.
- Evaluation set: 154 videos.

## Model Architectures

| Specification | Vision Transformer | Swin Transformer |
|---|---|---|
| Model | ViT-Base | Swin-Tiny |
| Input Resolution | 224 × 224 | 224 × 224 |
| Patch Size | 16 × 16 | 4 × 4 |
| Attention | Global Self-Attention | Shifted Window Attention |
| Pretrained Weights | ImageNet | ImageNet |
| Classification | Binary | Binary |

Both architectures utilize pretrained weights and are fine-tuned for face presentation attack detection.

## Data Preprocessing

- Image resizing to 224 × 224.
- Image normalization using pretrained model processors.
- Random horizontal flipping.
- Color jittering.
- Tensor conversion.
- Video frame sampling for the SiW-Mv2 dataset.

## Experimental Methodology

Three training configurations were investigated:

### Full-Data Training

Fine-tuning the pretrained models using the available training dataset.

### Few-Shot Configuration

Investigating model performance using limited samples or episodic sampling configurations.

- ViT on NUAA: 10-shot configuration.
- Swin Transformer on NUAA: 5-shot configuration.
- ViT on SiW-Mv2: 10 training videos per class.

### One-Shot Configuration

Investigating model performance using one-shot configurations.

The NUAA implementations use episodic support and query sampling, while the SiW-Mv2 implementation uses limited training videos.

## Experimental Results

### NUAA Dataset

| Model | Configuration | Accuracy | ACER | ROC-AUC |
|---|---|---:|---:|---:|
| ViT | Full-Data | 98% | 1.76% | 0.9997 |
| ViT | Few-Shot | 84% | 18.69% | 0.8131 |
| ViT | One-Shot | 66% | 46.06% | 0.5394 |
| Swin-T | Full-Data | 99% | 0.44% | 1.0000 |
| Swin-T | Few-Shot | 91% | 7.09% | 0.9980 |
| Swin-T | One-Shot | 87% | 10.26% | 0.9841 |

### SiW-Mv2 Dataset

| Model | Configuration | Accuracy | ACER | ROC-AUC |
|---|---|---:|---:|---:|
| ViT | Full-Data | 99% | 1.30% | 0.9988 |
| ViT | Few-Shot | 80% | 20.13% | 0.8958 |
| ViT | One-Shot | 64% | 36.36% | 0.7801 |

The reported results are extracted from the saved notebook outputs.

## Key Findings

- Both transformer architectures achieved high performance under full-data training.
- Swin Transformer achieved lower reported ACER values than ViT on NUAA.
- Performance generally decreased under limited-sample configurations.
- The experiments highlight the challenges of face presentation attack detection under limited training data.

## Repository Structure

    FPAD-with-Vision-Transformers/
    ├── README.md
    ├── FPAD_ViT_NUAA.ipynb
    ├── FPAD_ViT_SiW.ipynb
    └── FPAD_Swin_T_NUAA.ipynb


### Running the Experiments

1. Clone the repository:

       git clone https://github.com/Saleha-Daraan/FPAD-with-Vision-Transformers.git

2. Download the required dataset.
3. Open the corresponding Jupyter Notebook.
4. Update the dataset paths according to your environment.
5. Run the notebook cells in sequential order.


## References

- [Vision Transformer (ViT) – An Image is Worth 16x16 Words](https://arxiv.org/abs/2010.11929)
- [Swin Transformer – Hierarchical Vision Transformer Using Shifted Windows](https://arxiv.org/abs/2103.14030)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/)
- [PyTorch](https://pytorch.org/)
