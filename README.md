# 🎌 AnimeLens: Hybrid Anime Recommendation System

A recommender that suggests anime by combining what similar users liked (collaborative filtering) with what the titles are about (content-based filtering).

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)

---

## 📌 Overview

- **Data:** MyAnimeList Anime Dataset 2023 (Kaggle): anime details, user profiles and user ratings
- **Collaborative filtering:** neural network with user and anime embeddings, trained with early stopping
- **Content-based filtering:** TF-IDF vectors + cosine similarity between anime titles
- **Hybrid:** combining both gives more diverse recommendations than either method alone
- **Team project:** I was responsible for the exploratory data analysis, the original draft and referencing

## 📂 Files

📁 [`anime recommendation system`](./anime%20recommendation%20system)

| File | Content |
|---|---|
| `anime_recommendation.ipynb` | Full notebook: EDA, both models and recommendations |
| `anime-dataset-2023.csv` | Data |
| `Report.pdf` | Project report |

## 🛠️ Tools

Python · pandas · NumPy · scikit-learn · TensorFlow/Keras · Matplotlib · Jupyter

## ▶️ How to use

```bash
git clone https://github.com/Bashirulalam/Data-science-and-ML-projects.git
cd "Data-science-and-ML-projects/anime recommendation system"
jupyter notebook anime_recommendation.ipynb
```

---

**Author:** [Bashirul Alam](https://www.linkedin.com/in/bashirul-alam), M.Sc. Data Science, TU Dortmund
