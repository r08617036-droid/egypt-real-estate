# 🏠 Egypt Real Estate Price Prediction

[![Market overview](market_overview.png)](market_overview.png)

### Machine Learning Based Property Price Estimation for the Egyptian Market

An end-to-end data science project: cleaning Egyptian property listings, exploring the market, comparing several regression models, and an interactive dashboard with a live price estimator.

[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)](https://www.python.org/)
[![Machine Learning](https://img.shields.io/badge/Machine-Learning-orange)](#-machine-learning-models)
[![Dashboard](https://img.shields.io/badge/Dashboard-Live-brightgreen)](https://r08617036-droid.github.io/egypt-real-estate/)
[![Status](https://img.shields.io/badge/Status-Completed-success)](#)

### 🔗 [Open the live dashboard](https://r08617036-droid.github.io/egypt-real-estate/)

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Project Preview](#-project-preview)
- [Features](#-features)
- [Machine Learning Models](#-machine-learning-models)
- [Model Evaluation](#-model-evaluation)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Technologies Used](#-technologies-used)
- [Running the Dashboard](#-running-the-dashboard)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 📌 Project Overview

This project estimates the asking price of properties in Egypt (apartments, villas, chalets and more) from their size, type, rooms, location, compound, payment method and amenities.

It follows the full workflow: data cleaning, exploratory analysis, preprocessing, training and tuning several models, honest evaluation on unseen data, and a dashboard to explore results and estimate a price.

### 🎯 Project Objectives

- Clean and prepare the raw listings data.
- Understand how location, size and amenities drive prices.
- Train and tune multiple regression models, plus simple baselines to beat.
- Compare models with cross-validation and a held-out test set.
- Give each estimate an 80% price range, not just a single number.
- Share the results through an interactive web dashboard.

---

## 📸 Project Preview

### 📊 1. Exploratory Data Analysis (EDA)

Market structure, price distributions, price per sqm by region and city, compounds, amenities and payment methods.

[![Exploratory Data Analysis](eda.png)](eda.png)

---

### 🤖 2. Model Training & Comparison

Cross-validation of every model on the training data. Gray bars are baselines the models must beat.

[![Model comparison](model_comparison.png)](model_comparison.png)

---

### 🧪 3. Final Test Results

The final exam on listings the models never saw. The red bar is the best model chosen by cross-validation.

[![Test results](test_results.png)](test_results.png)

---

### 🎯 4. Predicted vs Real Price

[![Predicted vs real](predicted_vs_real.png)](predicted_vs_real.png)

---

### 🔑 5. Feature Importance

The factors that matter most for the price.

[![Feature importance](feature_importance.png)](feature_importance.png)

---

## 🚀 Features

- Interactive dashboard (works in any browser, no install).
- Full exploratory analysis with insights.
- Preprocessing pipeline (scaling, one-hot encoding of locations and types).
- Seven models compared, with hyperparameter tuning.
- Cross-validation and test-set evaluation.
- Accuracy curve (how often a model is within X% of the real price).
- Error analysis by price group, region and property type.
- Feature importance.
- Price estimator with an 80% price range.

---

## 🤖 Machine Learning Models

| Model | Type |
| ----- | ---- |
| Global median | Baseline |
| Segment median x size | Baseline |
| Linear Regression | Linear |
| Ridge Regression | Linear (regularized) |
| Decision Tree | Tree |
| Random Forest | Ensemble |
| Gradient Boosting | Ensemble (boosting) |

**Result:** Random Forest was the best model by cross-validation, practically tied with Gradient Boosting (the gap is smaller than the fold-to-fold variation). The dashboard estimator uses Gradient Boosting, because Random Forest is too large to run inside a web page.

---

## 📊 Model Evaluation

Prices are modeled on a log scale because they vary so widely. Models are evaluated with:

| Metric | Description |
| ------ | ----------- |
| RMSE (log price) | Main metric used to rank models in cross-validation |
| MAE | Mean absolute error in EGP |
| R² | How much of the price variation is explained |
| Within ±10% / ±20% | Share of predictions close to the real price |

Additional checks:

- 5-fold cross-validation, default vs tuned settings.
- Test set results compared with cross-validation.
- Identical homes are kept together when splitting, so the test is not inflated by near-duplicates.
- Overfitting check (train vs test).
- Errors by price group, region and property type.

---

## 📁 Dataset

Cleaned Egyptian property listings (`Egypt_Real_Estate_Cleaned.csv`), about 18,700 listings.

| Feature | Description |
| ------- | ----------- |
| type | Property type (apartment, villa, chalet, ...) |
| size_sqm | Area in square meters |
| bedrooms_n / bathrooms_n | Number of bedrooms and bathrooms |
| region / city / sub_area / compound | Location details |
| payment_method | Cash or installments |
| amenities | Sea view, garden, pool, furnished, finishing level, resale, ready to move, ... |
| price_egp | Asking price in EGP (**target**) |

---

## 📂 Project Structure

```
egypt-real-estate/
│
├── market_overview.png      # images used in this README
├── eda.png
├── model_comparison.png
├── test_results.png
├── predicted_vs_real.png
├── feature_importance.png
│
├── notebooks/               # cleaning + EDA notebook, modeling notebook
├── data/                    # Egypt_Real_Estate_Cleaned.csv
│
├── index.html               # the dashboard (GitHub Pages)
├── .nojekyll
└── README.md
```

---

## 🛠️ Technologies Used

- **Language:** Python
- **Data analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine learning:** Scikit-Learn
- **Dashboard:** HTML, CSS, JavaScript (single static page, hosted on GitHub Pages)
- **Tools:** Jupyter Notebook, Visual Studio Code, Git & GitHub

---

## ▶️ Running the Dashboard

Open the live version: **https://r08617036-droid.github.io/egypt-real-estate/**

Or run it locally:

1. Download `index.html` from this repository.
2. Open it in your browser (double click).

Or serve it on localhost:

```
python -m http.server 5000
```

Then open `http://localhost:5000`.

---

## 🔮 Future Improvements

- Run the full Random Forest model behind a small API.
- Explain single predictions (SHAP).
- Add more listings and update prices over time.
- Add map-based visualizations.
- Export prediction reports.

---

## 👨‍💻 Author

**YOUR NAME HERE**

Computer Science Student

GitHub: [r08617036-droid](https://github.com/r08617036-droid)

---

## ⭐ Support

If you find this project useful, please give it a ⭐ on GitHub!
