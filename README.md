# Titanic Survival Prediction & Data Analysis

## Project Overview
This project analyzes the Titanic passenger dataset and builds machine learning models to predict whether a passenger survived.

## Objectives
- Explore passenger data and identify patterns related to survival.
- Clean and prepare data for machine learning.
- Perform Exploratory Data Analysis (EDA) with visualizations.
- Train Logistic Regression and Decision Tree classification models.
- Compare model performance using accuracy, classification reports, and confusion matrices.

## Technologies Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook.

## Project Structure
```text
Titanic_Survival_Prediction/
├── notebooks/
│   └── Titanic_Survival_Analysis.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Dataset
The notebook loads Seaborn's sample Titanic dataset using `sns.load_dataset("titanic")`. An internet connection is required the first time the dataset is loaded.

## How to Run
1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Start Jupyter:
   ```bash
   jupyter notebook
   ```
5. Open `notebooks/Titanic_Survival_Analysis.ipynb` and run all cells from top to bottom.

## Workflow
1. Import libraries and load the dataset.
2. Inspect data structure, summary statistics, and missing values.
3. Select relevant passenger features and target column.
4. Perform EDA using count plots, histograms, and a correlation heatmap.
5. Split data into training and testing sets.
6. Impute missing values, scale numerical features, and encode categorical features.
7. Train Logistic Regression and Decision Tree models.
8. Compare accuracy, classification reports, and confusion matrices.
9. Generate a sample passenger prediction.

## Models
- Logistic Regression
- Decision Tree Classifier

## Results
The notebook prints evaluation metrics when run. Results depend on the dataset and train-test split. No fixed accuracy is claimed in this repository.

## Resume-Aligned Project Summary
Analyzed Titanic passenger data using Python, Pandas, and NumPy; performed data cleaning, exploratory data analysis, and visualization using Matplotlib and Seaborn; applied Logistic Regression and Decision Tree algorithms for survival prediction.
