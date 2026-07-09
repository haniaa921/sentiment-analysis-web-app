Sentiment Analysis Web Application

Project Overview

This project is an AI-powered Sentiment Analysis Web Application that classifies user text into three categories:

- Positive 😊
- Negative 😞
- Neutral 😐

The application uses a Machine Learning model trained on sentiment data and provides predictions through a FastAPI backend connected with a web frontend.

Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- NLTK
- FastAPI
- HTML
- CSS
- JavaScript

Project Structure

Sentiment-Analysis/
│
├── backend/
│   ├── main.py
│   ├── model.pkl
│   ├── vectorizer.pkl
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── dataset/
│
├── training/
│   └── train_model.ipynb
│
└── README.md

Machine Learning Workflow

1. Dataset Collection
2. Data Cleaning
3. Text Preprocessing
4. Feature Extraction using TF-IDF
5. Model Training
6. Model Evaluation
7. Model Saving
8. FastAPI Integration
9. Frontend Development

Machine Learning Model

- Feature Engineering: TF-IDF Vectorization
- Algorithm: Logistic Regression
- Libraries: Scikit-learn and NLTK

Backend

The backend is developed using FastAPI.

It:

- Loads the trained model
- Receives user text through API requests
- Processes the text
- Returns sentiment prediction

Frontend

The frontend provides:

- Text input field
- Predict button
- Sentiment result display

How to Run the Project

Backend Setup

Install dependencies:

pip install -r requirements.txt

Run FastAPI server:

python -m uvicorn main:app --reload

Frontend Setup

Open "index.html" using Live Server.

Features

- Text sentiment classification
- Machine Learning based prediction
- FastAPI REST API
- Interactive web interface
- Text preprocessing using NLTK

Author

Developed as part of the DEVFORGE AI Engineering Internship.