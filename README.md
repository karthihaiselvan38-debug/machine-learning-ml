# Superstore Sales Prediction using Machine Learning

## 📌 Project Overview

This project uses Machine Learning to predict sales based on the Quantity and Discount features from the Superstore dataset.

A Linear Regression algorithm is used to understand the relationship between product quantity, discount, and sales.

## 🎯 Objectives

- To analyze the Superstore sales dataset.
- To understand the relationship between Quantity, Discount, and Sales.
- To build a Machine Learning model.
- To predict sales using Linear Regression.
- To evaluate the model performance.

## 📂 Dataset Information

**Dataset Name:** Superstore Dataset

- Total Rows: 9,994
- Total Columns: 21
- Target Variable: Sales

### Input Features (X)
1. Quantity
2. Discount

### Target Variable (y)
- Sales

### Important Dataset Columns

- Row ID
- Order ID
- Order Date
- Ship Date
- Ship Mode
- Customer Name
- Segment
- Country
- City
- State
- Category
- Sub-Category
- Product Name
- Sales
- Quantity
- Discount
- Profit

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Google Colab

## ⚙️ Machine Learning Algorithm

**Linear Regression**

Linear Regression is a supervised machine learning algorithm used to predict continuous numerical values.

In this project:
- Input: Quantity and Discount
- Output: Predicted Sales

## 📊 Dataset Splitting

The dataset is divided into training and testing data.

| Dataset | Shape |
|---|---|
| X_train | (7995, 2) |
| X_test | (1999, 2) |
| y_train | (7995,) |
| y_test | (1999,) |

- Training Data: 80%
- Testing Data: 20%

## 📈 Model Results

### Intercept
46.9480

### Coefficients

| Feature | Coefficient |
|---|---:|
| Quantity | 52.7402 |
| Discount | -128.7345 |

### Model Evaluation

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 274.98 |
| R² Score | 0.0363 |

## 🔍 Prediction Results

The model predicts sales values using Quantity and Discount.

| Actual Sales | Predicted Sales |
|---:|---:|
| 563.808 | 232.162 |
| 36.672 | 126.682 |
| 37.300 | 152.429 |
| 212.058 | 166.548 |
| 171.288 | 179.422 |

## 📌 Conclusion

This project demonstrates how Linear Regression can be used for Superstore Sales Prediction.

The model uses Quantity and Discount as input features to predict Sales.

The R² score is 0.0363, which indicates that the model explains only a small portion of the variation in sales. Adding more relevant features may improve prediction accuracy.

## 👨‍💻 Author

**Karthihai Selvan**

BCA - Computer Applications
