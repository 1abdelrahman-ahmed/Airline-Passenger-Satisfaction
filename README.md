# ✈️ Airline Passenger Satisfaction Predictor

A complete **Machine Learning pipeline** built on 120,000+ airline passenger records — from raw data exploration to an interactive prediction app powered by **XGBoost (96.36% accuracy)**.

---

## 🗂️ Project Overview

This project covers the full ML workflow:

- **Exploratory Data Analysis (EDA)** with automated profiling
- **Feature Engineering** to create meaningful new variables
- **Multi-model benchmarking** across 7 classifiers
- **Deployment** via an interactive Gradio web interface

---

## 📊 Dataset

**Source:** [Airline Passenger Satisfaction – Kaggle](https://www.kaggle.com/datasets/mysarahmadbhat/airline-passenger-satisfaction/data)

| | |
|---|---|
| **Records** | 120,000+ passengers |
| **Features** | 23 columns |
| **Target** | `Satisfaction` (Satisfied / Neutral or Dissatisfied) |

**Key features include:** Flight class, travel type, in-flight services ratings, delays, and more.

---

## 🔧 Workflow

### 1. Data Cleaning
- Handled missing values in `Arrival Delay` (filled with 0)
- Removed duplicate records

### 2. Feature Engineering
| New Feature | Description |
|---|---|
| `AgeGroup` | Binned age into 5 groups (Youth → Seniors) |
| `DistanceGroup` | Categorized flight distance (Short / Medium / Long-haul) |

### 3. Models Benchmarked

| Model | Accuracy |
|---|---|
| Logistic Regression | 86.53% |
| K-Nearest Neighbors | 89.56% |
| Decision Tree | 94.51% |
| Gradient Boosting | 94.31% |
| Support Vector Machine | 88.17% |
| Naive Bayes | 86.85% |
| Random Forest | 96.20% |
| **XGBoost** ⭐ | **96.36%** |

### 4. Best Model
> **XGBoost — 96.36% Accuracy**  
> Selected for final deployment based on benchmark results.

---

## 🚀 Interactive Demo

Built with **Gradio** — enter passenger details and get an instant satisfaction prediction with probabilities.

**Input fields include:**
- Passenger info (gender, age group, customer type)
- Flight details (class, travel type, distance, delays)
- 14 service ratings (WiFi, food, seat comfort, etc.)

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=for-the-badge&logo=xgboost&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?style=for-the-badge&logo=gradio&logoColor=white)

---

## 📁 Project Structure

```
├── airline_satisfaction.ipynb   # Full notebook (EDA + Modeling + Deployment)
└── README.md
```

---

## 💡 Key Insights

- **Business Class** passengers are significantly more satisfied than Economy
- **Business travelers** show higher satisfaction vs. personal travelers
- **Delays** have a strong negative correlation with satisfaction
- **Top-rated services:** In-flight Service, Baggage Handling, Seat Comfort
- **Lowest-rated services:** In-flight WiFi, Online Booking, Gate Location
- **Returning customers** are far more satisfied than first-time passengers

---

## 📄 License

This project is open-source and free to use.

<p align="center">Made with ❤️ for data science learning!</p>
