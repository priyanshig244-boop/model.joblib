# Project 05: Interactive Machine Learning Web App

## Project Overview
This project focuses on building an interactive Machine Learning application using Python, Scikit-learn, and Streamlit.

The application uses a trained Machine Learning model to predict whether a Titanic passenger would have survived based on selected passenger details.

## Objectives
- Understand the complete Machine Learning workflow.
- Perform data preprocessing and analysis.
- Train a classification model.
- Save and load a trained model using Joblib.
- Build an interactive prediction interface using Streamlit.
- Display real-time prediction probabilities.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Streamlit

## Dataset
The project uses the Titanic dataset available through Seaborn.

### Input Features
1. Pclass – Passenger ticket class.
2. Sex – Passenger gender.
3. Age – Passenger age.
4. Fare – Ticket fare.

### Target Variable
- Survived – Indicates whether the passenger survived (0 = No, 1 = Yes).

## Machine Learning Algorithm
**Random Forest Classifier**

The model is trained using the selected passenger features and evaluated using accuracy score and classification report.

## Project Structure

```text
Project_05/
│
├── Project_05_Interactive_ML_Web_App.ipynb
├── app.py
├── model.joblib
├── requirements.txt
└── README.md
```

## Installation

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib streamlit
```

## How to Run

### Step 1: Train the Model
Open the Jupyter Notebook and execute all cells to preprocess the dataset, train the model, evaluate its performance, and save the model as `model.joblib`.

### Step 2: Run the Streamlit Application

Open the terminal in your project folder and execute:

```bash
streamlit run app.py
```

### Step 3: Make Predictions
- Select the passenger's ticket class.
- Select gender.
- Adjust age and fare.
- Click the Predict button.
- View the estimated survival probability.

## Expected Outcome
An interactive Machine Learning web application that accepts user inputs and displays real-time Titanic survival predictions.

## Disclaimer
This project is developed for educational purposes only. The predictions are based on historical Titanic passenger data and should not be considered real-world advice.

## Author
Data Science & AI Intern

**Project:** InternCircle – Project 05  
**Topic:** Streamlit / Gradio Interactive ML Web App
