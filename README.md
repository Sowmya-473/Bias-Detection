# Bias Detection using DistilBERT

## Dataset
Source: HuggingFace  
Dataset: cmpatino/news-bias-detection-dataset  
Link: https://huggingface.co/datasets/cmpatino/news-bias-detection-dataset  

The dataset contains news statements labeled as biased (1) or not biased (0).
Train/Validation/Test splits were used as provided.

## Model Architecture
- Base Model: distilbert-base-uncased
- Task: Binary sequence classification
- Loss: CrossEntropyLoss
- Optimizer: AdamW
- Fine-tuned using HuggingFace Trainer API

## Preprocessing
- Lowercasing handled by tokenizer
- Tokenization with DistilBERT tokenizer
- Max sequence length truncation
- Attention masks generated automatically

## Training Strategy
- Learning rate tuned between 2e-5 and 5e-5
- Epochs: 3–6
- Best model selected based on validation F1-score
- Evaluation performed each epoch

## Results (Validation)
- Accuracy: ~0.82
- Precision: ~0.89
- Recall: ~0.82
- F1-score: ~0.85

## Reasoning
DistilBERT was chosen for its strong contextual understanding and efficiency.
Compared to TF-IDF and SVM baselines, it significantly improved recall and F1,
especially for subtle framing and contextual bias.

## Future Improvements
- Larger and more diverse bias datasets
- Multi-class bias categorization (gender, geopolitical, source)
- Data augmentation for minority class
- Explainability using attention visualization or SHAP
