# American Sign Language (ASL) Classifier
**Course:** Machine Learning 
**Team:** Muhamad A. & Avshalom H.

### Project Overview
This project implements a Gaussian Naive Bayes classifier from scratch using NumPy to recognize 29 distinct American Sign Language classes. 

### Methodology
* **Feature Engineering:** Raw 200x200 RGB images were reduced to 32x32 grayscale arrays and flattened into 1,024 1D vectors to prevent overfitting and ensure computational efficiency.
* **Algorithm:** Custom-built Naive Bayes calculating pixel-by-pixel mean, variance, and Gaussian probability.
* **Evaluation:** Evaluated using the Macro-Average F1 score due to the multi-class nature of the dataset.

**Note:** The Kaggle ASL Alphabet dataset is required to run this notebook but is not included in this repository due to size constraints.
