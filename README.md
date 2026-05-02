# Handwritten Digit Prediction (MNIST)

A comparison of three neural network models — Perceptron, ANN, and CNN — trained on the MNIST dataset to classify handwritten digits (0–9).

## Dataset

- **Source:** MNIST (CSV format)
- **Training samples:** 60,000
- **Test samples:** 10,000
- **Input:** 28×28 grayscale images (flattened to 784 pixel values)
- **Output:** Digit class (0–9)

## Models

| Model | Architecture |
|-------|-------------|
| Perceptron | Flatten → Dense(10, softmax) |
| ANN | Flatten → Dense(128, relu) → Dense(64, relu) → Dense(10, softmax) |
| CNN | Conv2D(32) → MaxPool → Conv2D(64) → MaxPool → Flatten → Dense(128) → Dropout(0.5) → Dense(10, softmax) |

All models are trained for **5 epochs** with a batch size of **32**.

## Requirements

```
numpy
pandas
matplotlib
scikit-learn
tensorflow / keras
```

Install with:

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow
```

## How to Run

1. Download Datasets from https://www.kaggle.com/datasets/oddrationale/mnist-in-csv/data
2. Open `digit_prediction.ipynb` in Jupyter or Google Colab.
3. Run all cells from top to bottom.

## Results

The notebook compares validation accuracy across all three models over 5 epochs and visualizes:
- Training & validation accuracy/loss curves per model
- Side-by-side predictions on sample test images
- Final test accuracy bar chart comparing all three models

> CNN is expected to achieve the highest accuracy due to its ability to capture spatial features in images.