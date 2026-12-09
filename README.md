# Spam & Phishing Email Detection

## 1. Project Overview

This project focuses on detecting spam and phishing emails using Natural Language Processing (NLP), Machine Learning, and Deep Learning techniques.

The main objective is to compare a traditional Machine Learning baseline model with six pretrained Transformer models to identify phishing emails accurately.

The project uses binary classification:

- **Safe Email (0):** Legitimate emails.
- **Phishing Email (1):** Phishing or malicious emails.

## 2. Dataset

The dataset used in this project is the [Phishing Email Dataset from Kaggle](https://www.kaggle.com/datasets/subhajournal/phishingemails).

The dataset was divided into three subsets using stratified sampling:

| Dataset Split | Percentage |
|---|---:|
| Training Set | 70% |
| Validation Set | 15% |
| Test Set | 15% |

**Data Splitting Configuration:**
- Random State: 42
- Stratified splitting based on the target label.
- Text column: `Email Text`
- Target column: `label`
- Label mapping: Safe Email (0), Phishing Email (1).

The same data splits were used across all models to ensure a fair comparison.

## 3. Models

Seven models were implemented and evaluated:

**Baseline Model**
- TF-IDF + Logistic Regression

**Transformer Models**
- DistilBERT
- BERT-base
- RoBERTa
- MiniLM
- ELECTRA
- DeBERTa

## 4. Methodology

The project followed these main steps:

1. Dataset exploration and understanding.
2. Data cleaning and preprocessing.
3. Splitting the dataset into training, validation, and test sets.
4. Training the TF-IDF + Logistic Regression baseline model.
5. Fine-tuning six pretrained Transformer models.
6. Evaluating all models using the same evaluation metrics and test set.
7. Comparing model performance and computational costs.
8. Applying explainability techniques and analyzing misclassified emails.

**Transformer Training Configuration:**

The following common settings were used for Transformer fine-tuning:

| Parameter | Value |
|---|---:|
| Number of Epochs | 3 |
| Learning Rate | 2e-5 |
| Weight Decay | 0.01 |
| Warmup Steps | 230 |
| Training Batch Size | 4 |
| Evaluation Batch Size | 8 |
| Gradient Accumulation Steps | 4 |
| Effective Batch Size | 16 |
| Maximum Sequence Length | 512 |
| Random Seed | 42 |

FP16 mixed precision was enabled when supported.

The best checkpoint for each Transformer model was selected based on its validation F1-score.

## 5. Evaluation Metrics

All models were evaluated using the following metrics:

- **Accuracy:** Measures the overall percentage of correct predictions.
- **Precision:** Measures how many emails predicted as phishing were actually phishing.
- **Recall:** Measures how many actual phishing emails were correctly detected.
- **F1-score:** The harmonic mean of Precision and Recall.
- **Confusion Matrix:** Shows the number of correct and incorrect predictions for each class.

Validation results were used during model development, while test results were used for the final reported comparison.

## 6. Model Comparison Results

The following table presents the final test-set performance of all seven models.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Baseline | 97.56% | 97.31% | 96.11% | 96.70% |
| DistilBERT | 98.40% | 97.95% | 97.75% | 97.85% |
| BERT-base | 98.51% | 98.25% | 97.75% | 98.00% |
| RoBERTa | 98.86% | 98.07% | 98.87% | 98.47% |
| MiniLM | 98.67% | 97.67% | 98.77% | 98.22% |
| ELECTRA | 98.78% | 98.07% | 98.67% | 98.37% |
| DeBERTa | 99.01% | 98.18% | 99.18% | 98.68% |

### Best Performing Model

DeBERTa achieved the highest test F1-score of **98.68%**, making it the best-performing model according to the test F1-score comparison.

It also achieved the highest accuracy (99.01%) and recall (99.18%) among the evaluated models.

**Evaluation Note:** The test F1-score was also used to select the overall winner. Therefore, the test set was not kept completely untouched for independent model selection, and the reported winning result may be optimistic.

## 7. Performance Graphs

Performance graphs and confusion matrices are provided to visually compare the performance of all evaluated models.

These visualizations include:

- Comparison of Accuracy, Precision, Recall, and F1-score across all models.
- Confusion matrices showing correct and incorrect classifications for each model.

The graphs and confusion matrices are available in the `comparison/images/` directory and in the shared Google Drive folder.

## 8. Explainability

Explainability techniques were used to better understand model predictions and identify important factors influencing classification decisions.

The following techniques were applied:

- **LIME:** Used to explain individual predictions made by Transformer models.
- **Error Analysis:** Used to inspect misclassified emails and understand model errors.
- **Feature Importance:** Logistic Regression coefficients were analyzed to identify important words and features influencing the baseline model.

Examples of explainability results are available in the corresponding model notebooks.

## 9. Installation

Clone the repository and install the required dependencies:

```bash
git clone https://github.com/ahmed-fathy6/Spam-Phishing-Email-Detection.git

cd Spam-Phishing-Email-Detection

pip install -r requirements.txt
```

## 10. How to Run

1. Clone or download the project repository.
2. Navigate to the `notebooks/` directory.
3. Open the notebook of the model you want to run.
4. Make sure the required dataset files are available at the expected paths.
5. Run the notebook cells in order.

**Note:** Some notebooks may require Google Colab and access to Google Drive for datasets and trained model files.

## 11. Project Files and Trained Models

The complete project files are available in the following shared Google Drive folder:

[Access Project Files and Trained Models](https://drive.google.com/drive/folders/1EqCs393Wn2LHIzIiREyQtgMTPnJJaMVX?usp=sharing)

The folder contains:

- Project notebooks.
- Dataset files and data splits.
- Trained models and model checkpoints.
- Evaluation results.
- Comparison tables and performance graphs.
- Explainability outputs.

**Note:** Some trained Transformer model files exceed GitHub's 100 MB file limit for regular Git uploads. Therefore, large model weights and artifacts are hosted on Google Drive, while the GitHub repository contains the project code, documentation, and smaller files.

## 12. Team Members and Contributions

| Team Member | Contributions |
|---|---|
| Ahmed Fathy Ibrahim | Dataset Exploration, Data Preprocessing, Baseline Model (TF-IDF + Logistic Regression), and DistilBERT |
| Aseel Omar Gaber | ELECTRA Model |
| Jana Hazem Abdelaty Ragab | BERT-base Model |
| Joseph Nady Hanna Abdelmalak | RoBERTa Model |
| Amira Morcos Abdelmasih | MiniLM Model |
| Farah Maged Mohamed | DeBERTa Model |

---

**Project:** Spam & Phishing Email Detection  
**Techniques:** NLP, Machine Learning, Deep Learning, and Explainable AI
