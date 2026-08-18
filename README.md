# Sensor Fault Detection

A Machine Learning based **Sensor Fault Detection System** that predicts whether a vehicle's Air Pressure System (APS) has a component failure based on sensor data.

## Project Overview

The Air Pressure System (APS) is an important component in heavy-duty vehicles. It uses compressed air for functions such as braking and gear changes.

This project uses Machine Learning to analyze sensor measurements and identify whether the system is operating normally or has a fault.

The main objective is to detect potential failures early and improve the reliability of the system.

## Problem Statement

The goal of this project is to build a Machine Learning model that can classify sensor data and predict whether a component of the Air Pressure System is faulty.

This can help reduce:

* Unexpected component failures
* Vehicle downtime
* Maintenance costs
* Manual inspection requirements

## Machine Learning Workflow

```text
Sensor Dataset
      ↓
Data Ingestion
      ↓
Data Validation
      ↓
Data Transformation
      ↓
Feature Engineering
      ↓
Model Training
      ↓
Model Evaluation
      ↓
Fault Prediction
      ↓
Deployment
```

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Machine Learning
* MongoDB
* Flask
* Docker
* AWS
* GitHub Actions
* CI/CD

## Dataset

The project uses sensor data from the **Air Pressure System (APS)** of heavy-duty vehicles.

The dataset contains multiple sensor measurements. The target variable indicates whether the vehicle's APS has a component failure.

## Project Structure

```text
Sensor-Fault-Detection/
│
├── sensor/
│   ├── components/
│   ├── configuration/
│   ├── constants/
│   ├── entity/
│   ├── exception/
│   ├── logger/
│   ├── pipeline/
│   └── utils/
│
├── notebook/
├── config/
├── app.py
├── main.py
├── requirements.txt
├── Dockerfile
├── setup.py
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/krishnaik06/sensor-fault-detection.git
```

Move into the project directory:

```bash
cd sensor-fault-detection
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

For macOS/Linux:

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Running the Project

Run the application using:

```bash
python app.py
```

Depending on the project configuration, the application can then be accessed through the local server URL.

## Model Development

The project follows a complete Machine Learning pipeline:

1. Data ingestion
2. Data validation
3. Data transformation
4. Model training
5. Model evaluation
6. Model saving
7. Prediction

This structure makes the project suitable for learning how an end-to-end Machine Learning application is developed rather than only training a model inside a notebook.

## Deployment

The project also demonstrates deployment and MLOps concepts using technologies such as:

* Docker
* AWS
* GitHub Actions
* CI/CD

These tools can be used to automate the process of building, testing, and deploying the Machine Learning application.

## Key Learning Objectives

This project is useful for learning:

* Machine Learning
* Classification
* Feature Engineering
* Data Preprocessing
* Model Training
* Model Evaluation
* MongoDB integration
* Flask application development
* Docker
* AWS deployment
* CI/CD
* MLOps

## Future Improvements

Possible improvements include:

* Adding a user-friendly prediction interface
* Adding model performance dashboards
* Implementing model monitoring
* Adding automated model retraining
* Improving fault prediction accuracy
* Deploying the application to a cloud platform
* Adding real-time sensor monitoring

## Author

This project is based on the Sensor Fault Detection project by **Krish Naik**.

Original Repository:

https://github.com/krishnaik06/sensor-fault-detection

## License

This project is intended for educational and learning purposes.

