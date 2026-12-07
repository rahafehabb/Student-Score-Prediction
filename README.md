# Student Score Prediction

## Project Overview
This project uses Machine Learning to predict students' exam scores based on the number of hours they study.

It was developed as part of a guided Machine Learning learning track with Elevvo.

## Dataset
- Number of rows: 6,607
- Number of columns: 20
- Target variable: `Exam_Score`
- Feature used: `Hours_Studied`

**Note:** The dataset file (`StudentPerformanceFactors.csv`) is not included in this repository.

## Project Workflow
1. Load the dataset using Pandas.
2. Explore the data and identify missing values.
3. Handle missing values using the mode.
4. Visualize the relationship between study hours and exam scores.
5. Split the data into training and testing sets (80% / 20%).
6. Train a Linear Regression model using Scikit-learn.
7. Evaluate the model using MAE and R².

## Model Results

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 2.4476 |
| R² Score | 0.2320 |

The model uses only one feature (`Hours_Studied`), so its predictive performance is limited. Using additional relevant features could improve the results.

## Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## How to Run
1. Open the notebook in Google Colab.
2. Upload the dataset file named `StudentPerformanceFactors.csv`.
3. Run the notebook cells in order.

## What I Learned
- Data loading and exploration
- Handling missing values
- Data visualization
- Training a Linear Regression model
- Evaluating Machine Learning models# Student-Score-Prediction
