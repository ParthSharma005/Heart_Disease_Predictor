# ❤️ Heart Disease Predictor

A simple web app that predicts whether a patient is at risk of heart disease, based on their health details. It uses a K-Nearest Neighbours (KNN) model and a [Streamlit](https://streamlit.io) frontend.

> This is my **first machine learning project**, built as a way to learn how to train a model and turn it into a working app. Feedback and suggestions are very welcome!

## Features

- Enter patient details through a simple form
- Get a high or low risk prediction instantly
- See the estimated probability of heart disease

## Inputs

| Feature | Description |
|---|---|
| Age | Age in years |
| Sex | M / F |
| Chest pain type | ASY, ATA, NAP, TA |
| Resting BP | Resting blood pressure (mm Hg) |
| Cholesterol | Serum cholesterol (mg/dl) |
| Fasting blood sugar | Whether it is above 120 mg/dl (0 or 1) |
| Resting ECG | Normal, ST, LVH |
| Max heart rate | Maximum heart rate achieved |
| Exercise angina | Y / N |
| Oldpeak | ST depression induced by exercise |
| ST slope | Up, Flat, Down |

## Project structure

```
├── app.py            # Streamlit app
├── knn_model.pkl     # Trained KNN model
├── scaler.pkl        # Scaler for the numeric features
├── columns.pkl       # Column order the model expects
└── requirements.txt  # Python dependencies
```

## How to run

Simply go to https://heart-disease-predictor-by-parthsharma005.streamlit.app/

## How it works

1. The form values are converted into the same one-hot encoded columns the model was trained on.
2. The numeric columns (Age, RestingBP, Cholesterol, MaxHR, Oldpeak) are scaled with the saved scaler.
3. The KNN model predicts the result and the probability from its nearest neighbours.

## Disclaimer

This project is for learning and educational purposes only. It is **not** a medical tool and should not be used for diagnosis. Please consult a qualified doctor for any health concerns.
Dataset courtesy of https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset
