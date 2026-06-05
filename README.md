# Patient Management System

A FastAPI-based Patient Management System implementing CRUD operations and an Insurance Premium Category Prediction application using Machine Learning.

---

## Project Overview

This repository contains two applications:

### 1. Patient Management System

A REST API built with FastAPI that performs CRUD operations on patient records.

Features:

* Create Patient Records
* Read Patient Records
* Update Patient Records
* Delete Patient Records
* Data Validation using Pydantic
* JSON-based data storage

Main file:

```bash
main.py
```

---

### 2. Insurance Premium Category Predictor

A Machine Learning application that predicts the insurance premium category based on user information.

The application consists of:

* A Machine Learning model trained using Scikit-Learn
* A FastAPI backend for serving predictions
* A Streamlit frontend for user interaction

---

## Features

* Predict insurance premium category
* Input validation using Pydantic
* REST API built with FastAPI
* Interactive frontend using Streamlit
* Feature engineering including:

  * BMI calculation
  * Age group classification
  * Lifestyle risk assessment
  * City tier categorization

---

## Technologies Used

* Python
* FastAPI
* Streamlit
* Scikit-Learn
* Pandas
* Pydantic
* Uvicorn

---

## Running the Patient Management API

```bash
uvicorn main:app --reload
```

API Documentation:

```text
http://127.0.0.1:8000/docs
```

---

## Running the Insurance Prediction API

```bash
uvicorn app:app --reload
```

API Documentation:

```text
http://127.0.0.1:8000/docs
```

---

## Running the Streamlit Frontend

Open a new terminal and run:

```bash
streamlit run frontend.py
```

Frontend URL:

```text
http://localhost:8501
```

---

## Example Prediction Input

```json
{
  "age": 35,
  "weight": 79,
  "height": 1.72,
  "income_lpa": 10,
  "smoker": false,
  "city": "Mumbai",
  "occupation": "government_job"
}
```

---

## Example Prediction Output

```json
{
  "predicted_category": "Low"
}
```

