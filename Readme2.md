# 🎓 Student Mental Stress Detection using BERT

## 📌 Project Overview

Student mental health has become one of the major concerns in educational institutions due to increasing academic workload, social pressure, and emotional challenges. This project aims to automatically identify the type of stress expressed in a student's text using a fine-tuned BERT (Bidirectional Encoder Representations from Transformers) model.

The model classifies a student's statement into one of seven mental stress categories, enabling early identification of emotional distress and providing a foundation for intelligent student support systems.

---

# 🎯 Problem Statement

Develop a Natural Language Processing (NLP) model capable of classifying student-written text into predefined stress categories.

---

# 🎯 Objectives

- Detect different types of student stress from textual input.
- Build a balanced dataset for reliable model training.
- Fine-tune a transformer-based language model (BERT).
- Evaluate the model using standard classification metrics.
- Provide real-time prediction for custom user input.

---

# 🧠 Stress Categories

The model predicts one of the following seven categories:

1. Academic Pressure
2. Burnout
3. Fear of Failure
4. Frustration
5. Healthy / No Stress
6. Healthy / Positive
7. Loneliness / Social Stress

---

# 🛠 Technologies Used

| Category | Technology |
|-----------|------------|
| Language | Python |
| Framework | PyTorch |
| Transformer Library | Hugging Face Transformers |
| Dataset Library | Hugging Face Datasets |
| Machine Learning | Scikit-learn |
| Evaluation | Evaluate Library |
| Notebook | Google Colab |
| Version Control | Git & GitHub |

---

# 📂 Dataset Preparation

The dataset was created by combining multiple publicly available datasets with manually generated synthetic samples.

Initially, the collected datasets contained different labels and class distributions.

The preprocessing pipeline included:

- Combining multiple datasets
- Removing duplicate sentences
- Standardizing category names
- UTF-8 encoding conversion
- Handling corrupted text
- Balancing all categories

Final dataset distribution:

| Category | Samples |
|-----------|---------|
| Academic Pressure | 12000 |
| Burnout | 12000 |
| Fear of Failure | 12000 |
| Frustration | 12000 |
| Healthy / No Stress | 12000 |
| Healthy / Positive | 12000 |
| Loneliness / Social Stress | 12000 |

**Total Samples:** **84,000**

---

# ⚙ Data Preprocessing

The following preprocessing steps were performed before training:

- Label Encoding
- Train / Validation / Test Split
- Tokenization using BERT Tokenizer
- Padding
- Truncation
- Attention Mask Generation

Dataset Split

- Training : 80%
- Validation : 10%
- Testing : 10%

---

# 🤖 Model Architecture

The project uses

**BERT Base Uncased**

Specifications

- 12 Transformer Encoder Layers
- 12 Attention Heads
- Hidden Size: 768
- Approximately 110 Million Parameters

A classification layer was added on top of BERT for predicting the seven stress categories.

---

# 📖 Training Configuration

| Parameter | Value |
|------------|-------|
| Optimizer | AdamW |
| Learning Rate | 2e-5 |
| Epochs | 3 |
| Batch Size | 16 |
| Weight Decay | 0.01 |
| Maximum Sequence Length | 128 |
| Mixed Precision | FP16 (GPU) |

---

# 📉 Loss Function

The model uses

**Cross Entropy Loss**

Cross Entropy Loss is automatically selected by `BertForSequenceClassification` because the problem is a multi-class single-label classification task.

---

# 📊 Evaluation Metrics

The model was evaluated using

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

---

# 📈 Final Performance

| Metric | Score |
|----------|--------|
| Accuracy | **72.44%** |
| Weighted F1 Score | **72.12%** |

### Category-wise Performance

| Category | F1 Score |
|------------|-----------|
| Academic Pressure | 1.00 |
| Burnout | 0.52 |
| Fear of Failure | 0.91 |
| Frustration | 0.55 |
| Healthy / No Stress | 0.39 |
| Healthy / Positive | 0.67 |
| Loneliness / Social Stress | 1.00 |

---

# 📊 Confusion Matrix Analysis

The model performs exceptionally well on

- Academic Pressure
- Fear of Failure
- Loneliness / Social Stress

The model shows moderate confusion among

- Burnout
- Frustration
- Healthy / No Stress

This occurs because these categories contain semantically similar emotional expressions.

---

# 💬 Sample Prediction

### Input

```
I studied very hard, but I am scared that I will fail tomorrow's exam.
```

Output

```
Predicted Category:
Academic Pressure

Confidence:
99.87%
```

---

# 🚀 Project Workflow

```
Data Collection
        │
        ▼
Dataset Cleaning
        │
        ▼
Duplicate Removal
        │
        ▼
Label Standardization
        │
        ▼
Dataset Balancing
        │
        ▼
Label Encoding
        │
        ▼
Train / Validation / Test Split
        │
        ▼
BERT Tokenization
        │
        ▼
Fine-tuning BERT
        │
        ▼
Model Evaluation
        │
        ▼
Prediction on Custom Sentences
```

---

# 📁 Project Structure

```
Student-Stress-Detection/
│
├── dataset/
│   ├── student_stress_dataset_7categories.csv
│
├── models/
│   ├── student_stress_bert/
│
├── notebooks/
│   ├── Student_Stress_Training.ipynb
│   ├── Student_Stress_Testing.ipynb
│
├── label_encoder.pkl
│
├── requirements.txt
│
├── README.md
│
└── LICENSE
```

---

# ▶ How to Run

## Clone Repository

```bash
git clone https://github.com/yourusername/Student-Stress-Detection.git
```

---

Install Dependencies

```bash
pip install -r requirements.txt
```

---

Run Training Notebook

```
Student_Stress_Training.ipynb
```

---

Run Testing Notebook

```
Student_Stress_Testing.ipynb
```

---

# 🔮 Future Improvements

- Increase dataset size with real student responses.
- Improve performance on Burnout and Frustration classes.
- Experiment with RoBERTa and DeBERTa models.
- Build a web application using Flask or FastAPI.
- Deploy the model on Hugging Face Spaces or Streamlit Cloud.
- Integrate multilingual support for regional languages.

---

# 📚 References

- BERT: Bidirectional Encoder Representations from Transformers
- Hugging Face Transformers
- PyTorch
- Scikit-learn
- Google Colab
