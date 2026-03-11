# Challenge-Telecom-X-an-lisis-de-evasi-n-de-clientes
Challenge Telecom X: análisis de evasión de clientes
# Telecom X - Customer Churn Analysis

## Project Overview

This project analyzes customer churn for Telecom X. The company is experiencing a high rate of customer cancellations and needs to understand the factors that influence this behavior.

The objective of this project is to collect, process, and analyze customer data in order to identify patterns related to churn. The insights generated in this analysis will support the Data Science team in developing predictive models and strategies to reduce customer loss.

## Objectives

The main objectives of this project are:

- Extract customer data from an external source
- Apply ETL processes for data preparation
- Perform exploratory data analysis
- Identify patterns related to customer churn
- Generate visualizations that support decision making

## Technologies Used

Python  
Pandas  
NumPy  
Matplotlib  
Seaborn  
Google Colab  

## Dataset

The dataset contains information about Telecom X customers, including:

- Customer demographics
- Contract information
- Internet and phone services
- Payment methods
- Monthly and total charges
- Customer tenure
- Churn status

The data is provided in JSON format and processed using Pandas.

## ETL Process

The project follows the ETL methodology:

Extraction  
Data is loaded from a JSON dataset into a Pandas DataFrame.

Transformation  
Data cleaning and preprocessing are applied, including:

- Flattening nested JSON fields
- Converting numeric values
- Handling missing values
- Renaming columns for clarity

Load  
The processed dataset is prepared for exploratory data analysis.

## Exploratory Data Analysis

Several analyses were performed to understand customer churn patterns, including:

- Distribution of churned vs active customers
- Churn by contract type
- Monthly charges vs churn
- Customer tenure analysis
- Payment method distribution

Visualizations were created using Matplotlib and Seaborn to better understand customer behavior.

## Key Insights

The exploratory analysis suggests several important patterns:

Customers with month-to-month contracts show a higher churn rate.

Customers with higher monthly charges appear more likely to cancel their service.

Customers with longer tenure tend to remain with the company.

Certain payment methods may be associated with higher churn rates.

These insights provide a foundation for future predictive modeling.

## Project Structure
