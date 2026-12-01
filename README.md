# MNIST Handwritten Digit Classification

**Deep Learning | Computer Vision | TensorFlow | Django | Docker | AWS**

Graduate Team Project – The University of Texas at Austin  
McCombs School of Business | MS in Business Analytics

## Project Overview

Developed an end-to-end machine learning web application that classifies handwritten digits using a Convolutional Neural Network (CNN).

The Django application allows authenticated users to upload a 28 × 28 CSV image, automatically validate and preprocess the input, and predict the handwritten digit using a trained TensorFlow model.

## Model Performance

| Metric | Result |
|---|---:|
| Test Accuracy | 99.58% |
| Total Test Images | 10,000 |
| Correct Predictions | 9,958 |
| Incorrect Predictions | 42 |

## My Contribution

- Developed, trained and evaluated CNN models for handwritten digit classification.
- Compared model performance across multiple training iterations.
- Analyzed training and validation accuracy and loss.
- Evaluated classification performance using confusion matrices.
- Conducted misclassification and error analysis.
- Collaborated with team members on integrating the trained model into a web application.

## Technology Stack

- Python
- TensorFlow
- Keras
- Django
- NumPy
- Docker
- Docker Compose
- AWS Lightsail
- Git and GitHub
- Jupyter Notebook

## Current Features

- Login and logout
- Protected classifier page
- CSV file upload
- 28 × 28 dimension validation
- Numeric and pixel-range validation
- Automatic 0–1 and 0–255 scale detection
- Image preview
- Handwritten digit prediction
- Start Over functionality
- Automated tests

## Model Evaluation

The model evaluation process includes:

- Classification report
- Confusion matrix
- Model performance comparison
- Training and validation curves
- Correctly classified examples
- Misclassified examples
- Confusion pair analysis

## Requirements

- Python 3.11
- TensorFlow 2.20.0
- Keras 3.13.2

Additional dependencies are listed in `requirements.txt`.

## Local Setup

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

Activate the environment on macOS or Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Apply database migrations:

```bash
python manage.py migrate
```

Start the Django application:

```bash
python manage.py runserver
```

## Model Specifications

The application uses `mnist_classifier_group5.keras`, trained with TensorFlow 2.20.0 and Keras 3.13.2.

- Input shape: `(None, 28, 28, 1)`
- Input type: `float32`
- Pixel scale: `0–1`
- Output: 10 probabilities for digits 0–9

The application automatically normalizes CSV values from 0–255 when needed.

## Cloud Deployment

The project includes a containerized deployment workflow using Docker, Docker Compose, AWS Lightsail and ngrok.

## Project Attribution

This project was completed collaboratively by Group 5 as part of the graduate Business Analytics program at UT Austin McCombs School of Business.

All team members are acknowledged for their respective contributions to model development, application development, testing and deployment.
