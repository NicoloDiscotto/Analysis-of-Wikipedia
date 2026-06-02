# 📖 Analysis of Wikipedia

> NLP and Big Data pipeline for automatic categorization and exploration of Wikipedia articles, powered by PySpark for large-scale text processing.

---

## 📌 Overview

Wikipedia contains millions of articles spanning thousands of thematic categories. This project builds an end-to-end pipeline to **automatically analyze and classify Wikipedia articles** based on their content, combining exploratory text analysis with a supervised classification model.

The standout technical choice is the use of **PySpark**, making the pipeline capable of scaling to the full Wikipedia corpus rather than being limited to small in-memory datasets.

---

## 🎯 Objectives

1. **Explore** the Wikipedia dataset: article distribution by category, length statistics, vocabulary analysis
2. **Classify** articles into thematic categories based on their summary and full text
3. **Predict** the category of new, unseen articles

---

## 🏗️ Pipeline

```
Wikipedia Dataset (CSV)
         │
         ▼
  PySpark Loading & Preprocessing
         │
         ▼
  Exploratory Data Analysis
  ├── Article count by category
  ├── Avg / min / max article length
  └── Word cloud per category
         │
         ▼
  Text Feature Extraction
  (TF-IDF / CountVectorizer via PySpark MLlib)
         │
         ▼
  Classification Model
  (trained on summary + full text)
         │
         ▼
  Evaluation & Category Prediction
```

---

## 📁 Dataset

🔗 [Wikipedia Dataset (ProfessionAI)](https://proai-datasets.s3.eu-west-3.amazonaws.com/wikipedia.csv)

CSV file containing Wikipedia articles with category labels, article summaries, and full text bodies.

---

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| Big Data Processing | `pyspark` (Spark MLlib, DataFrame API) |
| Data Manipulation | `pandas` |
| Visualization | `matplotlib`, `wordcloud` |

---

## 📊 Approach

### 1. EDA
- Article count per category (distribution analysis)
- Text length statistics: average, minimum, maximum words per article
- Word cloud visualization per thematic category to identify dominant vocabulary

### 2. Text Preprocessing (PySpark)
- Tokenization via `Tokenizer` / `RegexTokenizer`
- Stopword removal via `StopWordsRemover`
- Feature extraction via `HashingTF` + `IDF` (TF-IDF pipeline)

### 3. Classification
- Multi-class classifier trained on TF-IDF features
- Input: article summary and/or full text
- Output: predicted thematic category

### 4. Evaluation
- Accuracy, Precision, Recall, F1-score per class
- Confusion matrix across categories
- Prediction on new articles

---

## 💡 Why PySpark?

Wikipedia is one of the largest structured text corpora available. Using PySpark instead of in-memory pandas allows this pipeline to **scale horizontally** to handle the full ~20GB+ Wikipedia dump, making it production-relevant beyond the academic context.

---

## 📝 Notes

Developed as part of the **Master in Data Science @ ProfessionAI** (2025–2026).  
This project demonstrates Big Data NLP techniques using the Apache Spark ecosystem applied to a real-world large-scale text classification task.

---

## 📫 Author

**Nicolò Discotto** · [LinkedIn](https://www.linkedin.com/in/nicolo-discotto/) · [GitHub](https://github.com/NicoloDiscotto)
