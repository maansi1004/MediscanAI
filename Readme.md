🧠 MediScan AI – Intelligent Disease Prediction System

MediScan AI is a machine learning powered web application that predicts possible diseases based on user-selected symptoms. The system uses a trained ML model to analyze symptoms and provide disease predictions along with descriptions and precautionary measures.

The application provides an interactive and responsive interface built using Streamlit, allowing users to easily input symptoms and view predictions instantly.

🚀 Features

Predict diseases based on selected symptoms using machine learning

Display confidence score for predictions

Provide disease descriptions

Suggest recommended precautions

Generate downloadable medical-style report

Clean and responsive UI

Modular and customizable project structure

🛠️ Tech Stack

Python

Machine Learning (Scikit-learn)

Pandas & NumPy

Streamlit

Pickle (Model Serialization)

📂 Project Structure
MediScan-AI-Disease-Prediction-System
│
├── app
│   ├── app.py                # Main Streamlit web application
│   └── style.css             # UI styling
│
├── data
│   ├── disease_description.csv
│   ├── disease_precautions.csv
│   ├── symptom_severity.csv
│   └── symptoms_by_disease.csv
│
├── models
│   └── trained_model.pkl     # Trained machine learning model
│
├── utils
│   ├── helpers.py
│   └── predict.py            # Prediction logic
│
├── train_model.py            # Script to train ML model
├── requirements.txt          # Required dependencies
└── README.md
⚙️ Installation
1. Clone the repository
git clone https://github.com/yourusername/MediScan-AI-Disease-Prediction-System.git
cd MediScan-AI-Disease-Prediction-System
2. Install dependencies
pip install -r requirements.txt
▶️ Run the Application
streamlit run app/app.py

The application will start at:

http://localhost:8501
🧠 Machine Learning Workflow

Dataset of symptoms and diseases is processed.

A classification model is trained using Scikit-learn.

The trained model is saved using Pickle (.pkl).

The Streamlit app loads the model to make real-time predictions.

📊 Input

Users select symptoms from a list provided in the interface.

Example:

Fever

Headache

Fatigue

Cough

📈 Output

The system predicts:

Most likely disease

Confidence score

Disease description

Recommended precautions

📌 Future Improvements

Add deep learning models

Improve dataset size

Integrate medical APIs

Deploy using Docker or Cloud platforms

Add multilingual support