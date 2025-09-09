# 🧠 Suicidal Risk Detection

## 📌 Introduction
This project applies **Natural Language Processing (NLP)** and **Machine Learning** techniques to predict whether a person is at **suicidal risk** based on their text data.  
The goal is to provide early intervention opportunities in mental health scenarios.

---

## 🛠️ Tech Stack
- **Programming Language**: Python  
- **Tools**: Jupyter Notebook  
- **Libraries**: Pandas, NumPy, Scikit-learn, NLTK, Matplotlib, Seaborn  
- **Techniques**: NLP preprocessing (tokenization, stopword removal, TF-IDF), Machine Learning (Logistic Regression, SVM, Random Forest)

---

## 👩‍💻 My Contribution
- Designed and implemented the **data preprocessing pipeline** (text cleaning, tokenization, TF-IDF feature extraction).  
- Trained and evaluated multiple ML models, optimizing hyperparameters for better performance.  
- Documented the methodology and results for reproducibility.  

---

## 📊 Results
| Model                | Accuracy | Precision | Recall | F1-Score |
|-----------------------|----------|-----------|--------|----------|
| Logistic Regression   | 85%      | 83%       | 84%    | 83%      |
| SVM                   | 88%      | 86%       | 87%    | 86%      |
| Random Forest         | 83%      | 81%       | 82%    | 81%      |

✅ **Best model: SVM with 88% accuracy**

---

## 📂 Dataset
- CSV file with text + labels (suicidal / non-suicidal).  
- Used for training & testing ML models.  

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/mattagayi-collab/suicidal_risk_prediction.git
