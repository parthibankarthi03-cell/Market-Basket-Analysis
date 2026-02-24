# 🛒 Market Basket Analysis-Based Recommender System for Sales Improvement

This project focuses on building a rule-based product recommendation system using Market Basket Analysis (MBA). The objective is to analyze transactional retail data and identify product associations that can improve cross-selling strategies and overall sales performance.

---

## 📌 Project Overview

Market Basket Analysis is a data mining technique used to discover relationships between items frequently purchased together.  

In this project, we:

- Compared **Apriori** and **FP-Growth** algorithms  
- Generated frequent itemsets and association rules  
- Evaluated rule performance using multiple metrics  
- Built a recommendation system for business sales improvement  

---

## 🚀 Key Features

- 🔎 Frequent Itemset Mining  
- 📊 Association Rule Generation  
- ⚖️ Comparative Study of Algorithms  
- 📈 Performance Evaluation (Accuracy, Precision, Recall, F1-score)  
- 🛍️ Rule-Based Product Recommendation Engine  

---

## 📊 Datasets Used

Two datasets were used for comparative analysis:

### Dataset 1 (Smaller Dataset)
- 4,539 transaction records  
- Department-based retail data  
- Used to evaluate algorithm performance on smaller data  

### Dataset 2 (Larger Dataset)
- 38,765 grocery transactions  
- Item-level retail data  
- Used to evaluate scalability and efficiency  

---

## 🧠 Algorithms Implemented

### 1️⃣ Apriori Algorithm
- Iterative candidate generation
- Uses minimum support & confidence thresholds
- Suitable for smaller datasets

### 2️⃣ FP-Growth Algorithm
- Uses FP-Tree structure
- No candidate generation
- More efficient for large datasets

---

## 📈 Evaluation Metrics

The performance of both algorithms was evaluated using:

- Support
- Confidence
- Lift
- Accuracy
- Precision
- Recall
- F1-Score

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Mlxtend
- Matplotlib
- Jupyter Notebook

---

## 🔄 Project Workflow

1. Data Collection (Kaggle datasets)
2. Data Preprocessing & Transaction Encoding
3. Train-Test Split (80%-20%)
4. Frequent Itemset Generation
5. Association Rule Mining
6. Rule Evaluation
7. Business Insight Interpretation

---

## 💡 Business Impact

- Identifies product combinations for cross-selling  
- Improves recommendation strategies  
- Supports inventory planning  
- Enhances sales optimization  

---

## 📁 Project Structure

Market-Basket-Analysis/
│
├── Market_Basket_Analysis.ipynb
├── dataset_1.csv
├── dataset_2.csv
├── Project_Report.pdf
└── README.md

---

## 📌 Conclusion

- Apriori performed slightly better for smaller datasets.
- FP-Growth showed better scalability for larger datasets.
- Both algorithms successfully generated actionable association rules for business recommendations.

---

## 👨‍💻 Author

**Parthiban K**  
MSc Data Science  
AI & Machine Learning Enthusiast
