# Student Final Marks Prediction using Linear Regression

## 1. Project Overview

Student Final Marks Prediction is a Machine Learning project that
predicts a student's final examination marks based on their study hours,
attendance percentage, and assignment marks.

This project uses Linear Regression, a supervised machine learning
algorithm, to understand the relationship between student performance
factors and final marks.

## 2. Problem Statement

Predicting students' final examination marks manually may be difficult.
Students' academic performance depends on several factors, such as study
hours, attendance, and assignment marks.

This project uses machine learning to predict students' final marks
based on these factors.

## 3. Objectives

-   To analyze student academic performance.
-   To understand the relationship between study hours and final marks.
-   To predict final examination marks using Machine Learning.
-   To evaluate the prediction accuracy of the model.

## 4. Technologies Used

-   Python
-   NumPy
-   Pandas
-   Scikit-learn
-   Jupyter Notebook

## 5. Dataset Description

The dataset contains the following features:

  Feature            Description
  ------------------ --------------------------------
  Study_Hours        Number of hours spent studying
  Attendance         Student attendance percentage
  Assignment_Marks   Marks obtained in assignments
  Final_Marks        Final examination marks

**Dataset Size:** 10 student records.

## 6. Algorithm Used

**Linear Regression**

Linear Regression is a supervised machine learning algorithm used to
predict continuous numerical values.

In this project, it predicts students' final marks using three input
features:

1.  Study Hours
2.  Attendance
3.  Assignment Marks

## 7. Project Workflow

1.  Import required Python libraries.
2.  Create the student dataset.
3.  Convert the dataset into a Pandas DataFrame.
4.  Separate input features (X) and target variable (y).
5.  Split the dataset into training and testing data.
6.  Create the Linear Regression model.
7.  Train the model using training data.
8.  Predict final examination marks.
9.  Evaluate the model performance.
10. Predict marks for a new student.

## 8. Model Evaluation

The model performance is evaluated using the following metrics:

-   **MAE (Mean Absolute Error):** Measures the average absolute
    difference between actual and predicted marks.
-   **MSE (Mean Squared Error):** Measures the average squared
    prediction error.
-   **RMSE (Root Mean Squared Error):** Measures the square root of the
    mean squared error.
-   **R² Score:** Measures how well the model explains the variation in
    final marks.

## 9. Prediction

The model predicts the final marks of a new student using:

-   Study Hours: 8
-   Attendance: 90%
-   Assignment Marks: 30

The trained Linear Regression model generates the predicted final
examination marks.

## 10. Conclusion

This project demonstrates how Machine Learning can be used to predict
student academic performance.

By using Linear Regression, the model predicts final examination marks
based on study hours, attendance, and assignment marks.

This project helps understand the basic concepts of Machine Learning,
data training, prediction, and model evaluation.
