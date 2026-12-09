# Roman Urdu Sentiment Embedding Clustering

This repository contains the Google Colab notebook (`roman_urdu_sentiment.ipynb`) for unsupervised context-smoothed and ambiguity-aware balanced clustering on Roman Urdu sentiment embeddings without model retraining.

## Overview
- **Task:** Unsupervised clustering of precomputed 768-dimensional Roman Urdu sentiment embedding vectors.
- **Evaluation:** Extrinsic BCubed Precision, Recall, and F1-score evaluated across threshold sweeps, hyperparameter grid search, multi-seed runs, ablation experiments, and scalability checks.

## Dataset
- **Name:** Roman Urdu Sentiment Dataset (Kaggle)
- **URL:** https://www.kaggle.com/datasets/muhammadkhubaibahmad/roman-urdu-sentiment-dataset

*(Note: Large `.npz` embedding archive files and full dataset files are excluded from this repository.)*

## How to Run
1. Open `roman_urdu_sentiment.ipynb` in Google Colab or Jupyter Notebook.
2. Load or mount access to the precomputed embedding archives (`embeddings_part_0.npz` through `embeddings_part_9.npz`) and `labels.csv`.
3. Execute the cells in order to run the clustering pipeline and reproduce the evaluation results.
