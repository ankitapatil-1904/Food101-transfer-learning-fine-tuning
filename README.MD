# Food101 Image Classification using Transfer Learning and Fine-Tuning

## Overview

This project investigates the effectiveness of Transfer Learning and Fine-Tuning for food image classification using the Food101 dataset.

Three pre-trained Convolutional Neural Network (CNN) architectures were evaluated:

- GoogLeNet
- ResNet50
- MobileNet V3

The project was conducted in two stages:

1. **Transfer Learning** – replacing the original classification head and training only the newly added layers.
2. **Fine-Tuning** – selectively unfreezing layers of the best-performing model and retraining to improve task-specific feature learning.

The objective was to compare model performance, analyse generalisation behaviour, and understand how fine-tuning strategies affect classification accuracy.

## Dataset

The Food101 dataset contains:

- **101 food categories**
- **101,000 images**
- **1,000 images per class**
  - 750 Training Images
  - 250 Testing Images

Since the dataset does not provide a validation split, the original training data was further divided into:

- 80% Training
- 20% Validation

The balanced nature of the dataset eliminates class imbalance issues and enables fair comparison across models.

## Data Preprocessing

### Training Transformations

The following augmentations were applied only to the training dataset:

- Random Resized Crop (224×224)
- Horizontal Flip
- Color Jitter
- ImageNet Normalisation

These transformations increase image diversity and help reduce overfitting.

### Validation and Test Transformations

- Resize
- Center Crop
- ImageNet Normalisation

These transformations ensure consistent and unbiased model evaluation.

## Transfer Learning Approach

For all three architectures:

- Original classification heads were removed.
- A custom Fully Connected (FC) head was added.
- Pre-trained layers were frozen.
- Only the classification head was trained.

| Model        | Train Accuracy | Validation Accuracy | Test Accuracy |
| ------------ | -------------- | ------------------- | ------------- |
| GoogLeNet    | 35.35%         | 46.47%              | 50.52%        |
| ResNet50     | 39.50%         | 49.21%              | 54.34%        |
| MobileNet V3 | 49.04%         | 54.76%              | 60.44%        |

### Key Findings

- MobileNet V3 achieved the best performance.
- ResNet50 required significantly more computation while achieving lower accuracy.
- GoogLeNet showed the weakest performance among the three models.
- Lightweight architectures can outperform deeper networks for certain classification tasks.

## Fine-Tuning Strategy

After identifying MobileNet V3 as the best-performing architecture, fine-tuning experiments were conducted.

### Experimental Approach

To efficiently explore different configurations:

- Initial experiments were conducted on 30% of the dataset.
- Promising configurations were validated on 60% of the dataset.
- The best configuration was finally trained on 100% of the dataset.

This staged approach reduced computational cost while enabling rapid experimentation.

### Fine-Tuning Techniques

- Differential Learning Rates
- Layer Unfreezing
- Dropout Regularisation
- Early Stopping (Patience = 3)
- Adam Optimizer
- Cross Entropy Loss

## Fine-Tuning Results

### 30% Dataset Experiments

| Experiment | Test Accuracy |
| ---------- | ------------- |
| Exp 1      | 61%           |
| Exp 2      | 62%           |

### 60% Dataset Experiments

| Experiment | Test Accuracy |
| ---------- | ------------- |
| Exp 3      | 68%           |
| Exp 4      | 72%           |
| Exp 5      | 73%           |

### Full Dataset Experiment

| Experiment | Test Accuracy |
| ---------- | ------------- |
| Exp 6      | **76.38%**    |

## Key Insights

### Model Complexity Does Not Guarantee Better Performance

ResNet50, despite being deeper and more computationally expensive, did not outperform MobileNet V3.

### Lightweight Architectures Can Generalise Better

MobileNet V3 achieved the best balance between:

- Accuracy
- Generalisation
- Computational Efficiency

### Regularisation Matters

Introducing dropout reduced overfitting and improved validation performance.

### Layer Unfreezing Improves Adaptability

Increasing the number of unfrozen layers allowed the model to learn more task-specific features, leading to improved classification performance.

### Resource-Efficient Experimentation Works

Using a staged approach (30% → 60% → 100%) enabled efficient experimentation while producing reliable results on the full dataset.

## Error Analysis

Analysis of misclassified classes revealed that the model struggled with visually similar food categories such as:

- Steak
- Bread Pudding
- Pork Chop
- Ravioli
- Tuna Tartare

These classes share similar textures, colours, and presentation styles, making fine-grained classification challenging.

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
