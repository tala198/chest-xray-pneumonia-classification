# Chest X-Ray Pneumonia Classification Using CNN

## Overview

This project focuses on developing a Convolutional Neural Network (CNN) model to classify chest X-ray images into two categories: **NORMAL** and **PNEUMONIA**.

The model was built using TensorFlow and Keras. The project covers the complete deep learning workflow, including image preprocessing, data augmentation, model development, training, and evaluation.

## Objectives

- Develop a CNN model for binary image classification.
- Apply image preprocessing and data augmentation techniques.
- Address class imbalance using class weights.
- Evaluate model performance using multiple classification metrics.
- Visualize training performance and classification results.

## Technologies & Libraries

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Dataset

The dataset contains chest X-ray images divided into two classes:

- NORMAL
- PNEUMONIA

The dataset is organized into three subsets:

| Dataset | Normal | Pneumonia | Total |
|---|---:|---:|---:|
| Training | 1,341 | 3,875 | 5,216 |
| Validation | 8 | 8 | 16 |
| Testing | 234 | 390 | 624 |
| **Total** | **1,583** | **4,273** | **5,856** |

The dataset is not included in this repository.

## Methodology

### 1. Image Preprocessing

- Images resized to 150 × 150 pixels.
- Pixel values normalized to the range [0, 1].
- Batch size set to 32.

### 2. Data Augmentation

Applied to training images to introduce variation and support model generalization:

- Rotation
- Width and height shifting
- Shearing
- Zooming
- Horizontal flipping
- Brightness adjustment

### 3. Handling Class Imbalance

Class weights were calculated and applied during training to account for the imbalance between NORMAL and PNEUMONIA images.

### 4. CNN Architecture

The model uses a sequential CNN architecture consisting of:

- Four convolutional blocks with 32, 64, 128, and 128 filters.
- ReLU activation functions.
- Batch Normalization.
- Max Pooling layers.
- Flatten layer.
- Dropout for regularization.
- Dense layer with 512 neurons.
- Sigmoid output layer for binary classification.

The model contains approximately 3.46 million parameters.

### 5. Model Training

- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Maximum Epochs: 30
- Early Stopping
- ReduceLROnPlateau
- Model Checkpointing

## Model Evaluation

The model was evaluated on the test dataset containing 624 images.

| Metric | Score |
|---|---:|
| Accuracy | 91.83% |
| Precision | 93.13% |
| Recall | 93.85% |
| F1-Score | 93.49% |

### Classification Report

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| NORMAL | 0.90 | 0.88 | 0.89 |
| PNEUMONIA | 0.93 | 0.94 | 0.93 |

The evaluation also includes a confusion matrix and training/validation accuracy and loss curves.

## Project Structure

```text
chest-xray-pneumonia-classification/
│
├── 450_.ipynb
├── README.md
└── requirements.txt
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/chest-xray-pneumonia-classification.git
```

2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Download the dataset separately and organize it into training, validation, and testing folders.

4. Open the notebook using Google Colab or Jupyter Notebook.

5. Update the dataset paths according to your environment.

6. Run the notebook cells to train and evaluate the model.

## Limitations

- The validation subset contains only 16 images, which is too small to provide a reliable estimate of generalization performance.
- The dataset has an imbalanced class distribution.
- Further testing on larger and more diverse datasets is needed.

## Disclaimer

This project is intended for educational and research purposes only. It is not a clinically validated diagnostic system and should not be used for medical diagnosis or treatment decisions.

