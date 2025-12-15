# E-commerce-Product-Text-Classification-using-RNN
[Dataset Link](https://www.kaggle.com/datasets/saurabhshahane/ecommerce-text-classification?select=ecommerceDataset.csv)

Overview :

This project focuses on classifying e-commerce products based on their textual descriptions using a Recurrent Neural Network (RNN). The goal is to automatically assign products to major categories commonly found on e-commerce platforms, improving product organization and search relevance.

Model Used :

Text Tokenization & Padding

Embedding Layer

Recurrent Neural Network (RNN)

Dense Output Layer with Softmax

Loss Function: Categorical Cross-Entropy
Optimizer: Adam

Training Summary

Epochs: 20

Training Accuracy: ~99%

Validation Accuracy: ~93–94%

The model learns contextual patterns from product descriptions and generalizes well to unseen data.

Evaluation Results :
Metric	         Value
Test Accuracy 	92.71%
Test Loss     	0.3533

The results indicate strong classification performance across all four product categories.

Key Takeaways :

RNN effectively captures sequential text patterns

High accuracy demonstrates strong feature learning

Minor overfitting observed but within acceptable limits

Suitable for real-world e-commerce NLP applications
