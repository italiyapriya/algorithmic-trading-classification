# Algorithmic Trading Signal Classification using Deep Learning

A deep learning classification project that analyzes historical financial market indicators to predict buy and sell trading signals using neural networks with Batch Normalization.

## Overview
Financial market data is noisy and non-linear, making stable neural network training essential. This project normalizes historical market indicators and integrates Batch Normalization layers inside a deep neural network to stabilize learning and classify buy/sell trade signals.

## Tech Stack
- **Language:** Python
- **Deep Learning:** TensorFlow, Keras (Dense Neural Networks, Batch Normalization)
- **Data Processing & Visualization:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
- **Environment:** Google Colab

## Workflow
1. **Feature Preparation:** Cleaned historical financial market indicators, defined binary buy/sell target labels, and normalized input features.
2. **Model Architecture:** Built a Deep Neural Network incorporating **Batch Normalization** layers to stabilize gradients, reduce internal covariate shift, and accelerate convergence.
3. **Training & Validation:** Monitored training and validation accuracy/loss curves across epochs to prevent overfitting.
4. **Evaluation:** Validated signal prediction reliability on unseen market test data using classification reports and confusion matrices.

## How to Run
1. Click the **Open in Colab** badge at the top of `Algorithmic_Trading_Classification.ipynb`.
2. Run all cells sequentially to preprocess the financial indicators, train the model, and inspect performance curves.

## Author
**Priya Italiya**  
- GitHub: [github.com/italiyapriya](https://github.com/italiyapriya)  
- LinkedIn: [linkedin.com/in/priya-italiya-969249406](https://www.linkedin.com/in/priya-italiya-969249406)
