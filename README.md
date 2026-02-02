# Protein Matching for Function Prediction using Siamese Neural Network

This project uses a **Siamese Neural Network** to predict whether two proteins are functionally similar.  
Protein features are generated using **Node2Vec embeddings**, and similarity is learned by comparing pairs of proteins.

---

## About the Project

Protein function prediction is an important problem in bioinformatics. Instead of relying on traditional alignment methods, this project uses a **deep learning approach**.

Each protein is represented as a Node2Vec embedding. Two proteins are passed through the same neural network, and their similarity is predicted based on the distance between their learned features.

---

## Model Overview

- Siamese neural network with shared weights  
- Three 1D convolution layers  
- Two fully connected layers with L2 regularization  
- Euclidean distance used to compare protein representations  
- Sigmoid output for binary classification  

---

## Training Details

- Optimizer: Adam  
- Learning rate: 0.001  
- Loss function: Binary Cross-Entropy  
- Batch size: 32  
- Epochs: 10  

---

## Results

The model achieved strong performance on the test dataset.

- **Accuracy:** 98.96%  
- **Precision:** 100%  
- **Recall:** 97.93%  
- **F1-score:** 98.96%  
- **MCC:** 0.9795  
- **ROC-AUC:** 0.9903  
- **AUPRC:** 0.9940  
- **F-max:** 0.9899  

The results show that the model is highly effective at identifying functionally similar protein pairs, with very high precision and strong overall balance between precision and recall.

ROC and Precision–Recall curves are also plotted for further evaluation.

---

## Requirements

```bash
pip install numpy tensorflow keras scikit-learn matplotlib networkx node2vec
