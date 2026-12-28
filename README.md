# AeroGuard_AI
AI Based Predictive Maintenance System for Aircraft Turbofan Engines
# ✈️ AeroGuard AI
### AI-Based Predictive Maintenance System for Aircraft Turbofan Engines

## 📌 Project Overview

AeroGuard AI is a Machine Learning-based predictive maintenance prototype designed to estimate the Remaining Useful Life (RUL) of aircraft turbofan engines using sensor data.

The project uses the NASA C-MAPSS FD001 dataset and a Random Forest Regression model to analyse engine sensor measurements and predict remaining operating cycles.

## 🎯 Objectives

- Predict the Remaining Useful Life (RUL) of turbofan engines.
- Analyse engine sensor data using Machine Learning.
- Evaluate model performance using regression metrics.
- Develop an interactive dashboard for visualising predictions.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Random Forest Regression
- Gradio
- Joblib

## 📊 Dataset

**NASA C-MAPSS – FD001**

The dataset contains simulated turbofan engine degradation data with multiple sensor measurements and operating cycles.

Dataset source: [NASA Prognostics Data Repository](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/)

## ⚙️ Project Workflow

1. Dataset loading and exploration
2. Data preprocessing
3. Remaining Useful Life (RUL) calculation
4. Sensor feature analysis
5. Random Forest model training
6. Model evaluation
7. Prediction visualisation
8. Interactive Gradio dashboard development

## 🤖 Machine Learning Model

**Algorithm:** Random Forest Regression

**Input:** 21 sensor features

**Output:** Predicted Remaining Useful Life (RUL), measured in cycles.

## 📈 Model Performance

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 29.56 cycles |
| Root Mean Squared Error (RMSE) | 41.39 cycles |

These are the previously recorded evaluation results from the project experiment.

## 🖥️ Interactive Dashboard

The Gradio dashboard is designed to display:

- Predicted RUL
- Actual RUL for test samples
- Prediction error
- Illustrative engine health status
- Sensor visualisation

## 📁 Project Structure

```text
AeroGuard-AI/
│
├── AeroGuard_AI.ipynb
├── README.md
├── requirements.txt
├── models/
│   ├── aeroguard_model.pkl
│   └── sensor_features.pkl
└── images/
    └── aeroguard_engine.jpg
```

## 🚀 Future Enhancements

- Experiment with additional machine learning algorithms.
- Improve prediction accuracy.
- Explore deep learning approaches such as LSTM.
- Enhance dashboard visualisation.
- Investigate real-time sensor data integration.

## ⚠️ Disclaimer

This project is an educational and research prototype based on the NASA C-MAPSS simulated dataset. It is not certified for real aircraft engine monitoring, maintenance decisions, or operational safety.

## 👩‍💻 Author

**AMRINA RAYAN S**

Electronics and Communication Engineering Student

GitHub: https://github.com/Alrayaan

---

*Built as a learning project exploring Machine Learning applications in aerospace predictive maintenance.*
