# Spotify-Music-Popularity-Prediction
A machine learning project that analyzes Spotify audio features and predicts song popularity using exploratory data analysis, feature engineering, statistical visualization, and classification algorithms.
# 🎵 MusicPulse AI — Spotify Music Popularity Prediction

**Predicting music popularity through Artificial Intelligence, Machine Learning, and Data Analytics.**

## 📌 Project Overview

MusicPulse AI is a machine learning project designed to analyze Spotify audio features and predict song popularity. It explores how danceability, energy, loudness, tempo, acousticness, and other musical characteristics are associated with popularity.

## 🚨 Problem Statement

Predicting song popularity is challenging because audience preferences and musical trends constantly evolve. This project uses historical Spotify data and machine learning algorithms to identify popularity patterns and classify songs into different categories.

## 🎯 Project Objectives

- Analyze Spotify music characteristics and popularity trends.
- Perform data preprocessing and exploratory data analysis.
- Identify important predictive features.
- Classify songs into three popularity categories.
- Train and compare multiple machine learning models.
- Evaluate prediction accuracy and model performance.

## 📊 Dataset Description

**Dataset:** `songs_normalize.csv`

| Property | Value |
|---|---|
| Total records | 2,000 |
| Total attributes | 18 |
| Missing values | 0 |
| Duplicate records | 59 |
| Average popularity | 59.87 |
| Target variable | Popularity |

### Key Dataset Features

- **Audio features:** Danceability, energy, loudness, tempo, acousticness, speechiness, instrumentalness, liveness and valence.
- **Track metadata:** Artist, song, duration, release year, genre and explicit content.
- **Musical attributes:** Key and mode.

## ⚙️ System Architecture

```mermaid
flowchart TD
    A[Spotify Dataset] --> B[Data Preprocessing]
    B --> C[Exploratory Data Analysis]
    C --> D[Feature Engineering]
    D --> E[Train-Test Split]
    E --> F[Machine Learning Models]
    F --> G[Model Evaluation]
    G --> H[Best Model Selection]
    H --> I[Popularity Prediction]
```

## 🧠 How the System Works

### 1. Data Collection

Load the Spotify CSV dataset using Pandas and examine its attributes, data types and statistical properties.

### 2. Data Preprocessing

- Remove duplicate records.
- Check missing values and outliers.
- Encode categorical variables.
- Validate and normalize features where required.

### 3. Exploratory Data Analysis (EDA)

- Analyze popularity distribution.
- Explore genre-wise and year-wise trends.
- Examine relationships between audio features and popularity.
- Generate correlation heatmaps and statistical visualizations.

### 4. Feature Engineering

- Convert categorical attributes into numerical representations.
- Select relevant musical characteristics.
- Scale numerical features where necessary.
- Transform popularity scores into classification categories.
- Remove the original popularity score from model inputs to prevent data leakage.

### 5. Popularity Classification

The proposed classification thresholds are:

| Popularity Score | Category |
|---|---|
| 0–39 | Not Popular |
| 40–69 | Moderately Popular |
| 70–100 | Popular |

### 6. Model Training

The dataset is divided into training and testing subsets. Three supervised machine learning algorithms are used to learn patterns and predict popularity categories.

### 7. Model Evaluation

Models are compared using accuracy, precision, recall, F1-score and confusion matrices. The best-performing model is selected based on its generalization performance.

## 🤖 Machine Learning Algorithms

| Algorithm | Purpose |
|---|---|
| Logistic Regression | Baseline multiclass classification |
| Decision Tree | Rule-based nonlinear classification |
| Random Forest | Ensemble-based classification |

## 🚀 Key Features

- Music popularity prediction
- Automated data preprocessing
- Audio feature analysis
- Statistical visualization
- Multiclass classification
- Feature importance analysis
- Machine learning model comparison
- Performance evaluation

## 🛠️ Technology Stack

- **Programming:** Python
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Visualization:** Matplotlib, Seaborn
- **Development:** Google Colab, Jupyter Notebook
- **Version Control:** GitHub

## 📈 Evaluation Metrics

- Accuracy Score
- Precision
- Recall
- Macro F1-Score
- Confusion Matrix

## 🌍 Real-World Applications

- Music industry analytics
- Record label decision support
- Music trend analysis
- Artist and producer insights
- Music recommendation research

## 🔮 Future Enhancements

- XGBoost and LightGBM integration
- SHAP-based explainable AI
- Spotify API integration
- Interactive Streamlit dashboard
- Real-time prediction interface
- Cloud deployment

## ⚠️ Limitations

Song popularity also depends on marketing, artist reputation, audience engagement and cultural trends. Audio characteristics alone cannot guarantee commercial success.

## 👩‍💻 Author

**Anamika Bhattacharjee**

AI & Machine Learning | Data Science | Predictive Analytics

GitHub: [Anamika-67](https://github.com/Anamika-67)

---

**Understanding Music Through Data. Predicting Popularity Through Intelligence.**
