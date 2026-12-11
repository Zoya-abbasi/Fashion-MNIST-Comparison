# Fashion-MNIST Image Classification

A comparative study of classical Machine Learning and Deep Learning models for image classification using the Fashion-MNIST dataset.

## Project Overview

This project implements and evaluates four classification models to identify clothing items from grayscale images.

The objective is to compare model performance using accuracy, weighted F1-score, training time, and misclassification analysis.

## Dataset

Fashion-MNIST contains:
- 60,000 training images
- 10,000 testing images
- 10 clothing categories
- Image dimensions: 28 × 28 pixels

## Models Implemented

### Machine Learning
1. Logistic Regression
2. Random Forest

### Deep Learning
3. Multilayer Perceptron (MLP)
4. Convolutional Neural Network (CNN)

## Model Comparison

| Model | Accuracy | Weighted F1 |
|---|---:|---:|
| Logistic Regression | 84.06% | 84.02% |
| Random Forest | 86.21% | 86.10% |
| MLP | 88.02% | 87.97% |
| CNN | 90.42% | 90.27% |

**Best Performing Model:** CNN (90.42% test accuracy).

## Misclassification Analysis

The CNN correctly classified 9,042 test images and misclassified 958.

The most frequent confusion was between:
- Shirt and Coat
- Shirt and T-shirt/top
- Pullover and Coat

These errors demonstrate the difficulty of distinguishing visually similar clothing categories in low-resolution grayscale images.

## Technologies Used

- Python
- TensorFlow / Keras
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Files

- `Fashion_MNIST_Comparison.ipynb` — Complete implementation and evaluation.
- `Fashion_MNIST_Technical_Report.docx` — Technical report.
- `model_comparison_results.csv` — Model performance comparison.
- `cnn_top_misclassifications.csv` — Most frequent CNN classification errors.

## Methodology Note

Logistic Regression and Random Forest were trained on 20,000 training samples, while MLP and CNN were trained on all 60,000 training samples. All models were evaluated on the same 10,000 test images.

## Conclusion

The CNN achieved the highest classification performance among the four implemented models. However, it also required the longest training time. The experiment highlights the trade-off between model performance and computational cost.
