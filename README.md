# 📊 Data Science & Machine Learning Projects

A collection of data science projects covering sports prediction and recommender systems.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

---

## 🏏 1. Predicting the ICC Men's T20 World Cup 2024 Winner

📁 [`Predicting the ICC Men's T20 World Cup 2024 Winner A Machine Learning Approach`](./Predicting%20the%20ICC%20Men's%20T20%20World%20Cup%202024%20Winner%20A%20Machine%20Learning%20Approach)

- **Data:** collected from ESPN Cricinfo: historical T20 match results, team rankings, team World Cup statistics and the 2024 fixture list
- **Work:** data extraction, cleaning, merging and feature engineering
- **Models:** Random Forest, Gradient Boosting, Support Vector Machine
- **Result:** SVM performed best (custom accuracy 72.34%) and was used to simulate the whole tournament from group stage to final
- **Files:** `Data extraction code.ipynb`, `Modelling (1).ipynb`, CSV data, `Report.pdf`

## 🎌 2. AnimeLens: Hybrid Anime Recommendation System

📁 [`anime recommendation system`](./anime%20recommendation%20system)

- **Data:** MyAnimeList Anime Dataset 2023 (Kaggle): anime details, user profiles and user ratings
- **Collaborative filtering:** neural network with user and anime embeddings, trained with early stopping
- **Content-based filtering:** TF-IDF vectors + cosine similarity between anime titles
- **Hybrid:** combining both gives more diverse recommendations than either method alone
- **Team project:** I was responsible for the exploratory data analysis, the original draft and referencing
- **Files:** `anime_recommendation.ipynb`, `anime-dataset-2023.csv`, `Report.pdf`

---

## 🛠️ Tools

Python · pandas · NumPy · scikit-learn · TensorFlow/Keras · Matplotlib · Jupyter

## ▶️ How to use

```bash
git clone https://github.com/Bashirulalam/Data-science-and-ML-projects.git
cd Data-science-and-ML-projects
jupyter notebook
```

Each folder contains its own notebook(s), data and a full PDF report.

---

**Author:** [Bashirul Alam](https://www.linkedin.com/in/bashirul-alam), M.Sc. Data Science, TU Dortmund
