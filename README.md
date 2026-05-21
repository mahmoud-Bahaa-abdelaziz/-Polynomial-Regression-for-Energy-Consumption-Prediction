# -Polynomial-Regression-for-Energy-Consumption-Prediction
This project implements Polynomial Regression to predict household energy consumption using machine learning techniques in Python.  The project analyzes how polynomial feature expansion affects model performance and evaluates different polynomial degrees using training and testing Mean Squared Error (MSE).
# Polynomial Regression for Energy Consumption Prediction

## Overview

This project applies Polynomial Regression to predict energy consumption based on household characteristics and appliance usage.

Different polynomial degrees are tested to evaluate model performance and determine the optimal degree based on Mean Squared Error (MSE).

---

## Dataset Features

Input Features:
- Square Footage
- Number of Occupants
- Appliances Used

Target:
- Energy Consumption

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## Project Features

- Correlation Matrix Visualization
- Feature Scaling using StandardScaler
- Polynomial Feature Engineering
- Train/Test Split Evaluation
- Mean Squared Error Analysis
- Degree Optimization
- Overfitting Analysis

---

## Machine Learning Workflow

1. Load and preprocess dataset
2. Visualize feature correlations
3. Split dataset into training and testing sets
4. Scale input features
5. Generate polynomial features
6. Train Linear Regression model
7. Evaluate using MSE
8. Compare polynomial degrees

---

## Results

The project visualizes:
- Correlation Heatmap
- Polynomial Degree vs MSE

This helps identify:
- Best polynomial degree
- Model generalization
- Underfitting and overfitting behavior

---

## How to Run

Install required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

Run the project:

```bash
python polynomial_regression.py
```

---

## Project Structure

```bash
├── assignment1dataset.csv
├── polynomial_regression.py
├── README.md
```

---

## Author

Mahmoud Bahaa
