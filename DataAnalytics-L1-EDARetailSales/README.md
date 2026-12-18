# EDA on Retail Sales Data

## 1. Project Overview

This project was completed as part of the Oasis Infobyte Remote Data Analytics Internship (OIBSIP), Level 1.

The objective is to perform Exploratory Data Analysis (EDA) on a retail sales dataset to identify sales trends, understand customer purchasing behaviour, and discover useful business insights.

## 2. Objectives

The main objectives of this project are to:

- Inspect and understand the retail sales dataset.
- Perform descriptive statistical analysis.
- Analyse monthly and quarterly sales trends.
- Explore customer demographics.
- Analyse product category performance.
- Identify correlations between numerical variables.
- Create meaningful data visualizations.
- Provide actionable business recommendations.

## 3. Dataset Description

The dataset contains retail transaction records with information about customers, products, and sales.

### Dataset Features

| Column | Description |
|---|---|
| Transaction ID | Unique transaction identifier |
| Date | Transaction date |
| Customer ID | Customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Product Category | Category of the purchased product |
| Quantity | Number of items purchased |
| Price per Unit | Price of one item |
| Total Amount | Total transaction amount |

**Dataset limitation:** The dataset does not contain individual product names or product IDs. Therefore, the analysis focuses on product categories rather than individual best-selling products.

## 4. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code
- Git and GitHub

## 5. Project Structure

```text
DataAnalytics-L1-EDARetailSales/
│
├── data/
│   └── retail_sales_dataset.csv
│
├── notebooks/
│   └── retail_sales_eda.ipynb
│
├── outputs/
│   └── figures/
│
└── README.md
```

## 6. Methodology

The project follows these main steps:

1. **Data Loading and Inspection:** Loading the dataset, checking its dimensions, data types, and missing values.
2. **Descriptive Statistics:** Calculating statistical measures such as mean, median, mode, and standard deviation.
3. **Time Series Analysis:** Analysing monthly and quarterly sales trends.
4. **Customer Demographics Analysis:** Exploring customer age groups and gender distribution.
5. **Product Analysis:** Analysing revenue by product category.
6. **Correlation Analysis:** Studying relationships between numerical variables using a correlation matrix and heatmap.
7. **Additional Visualizations:** Exploring revenue distribution by gender, customer distribution by age group, and quantity purchased by age group.
8. **Business Insights:** Interpreting the results and proposing actionable recommendations.

## 7. Key Findings

The analysis revealed several insights:

- The 46–55 age group represents the largest customer segment.
- Customers aged 46–55 purchased the highest quantity of products.
- Electronics generated the highest revenue among the three product categories.
- Female customers contributed a slightly higher share of total revenue than male customers.
- Total Amount has a strong positive correlation with Price per Unit.

## 8. Business Recommendations

Based on the findings, the following recommendations are proposed:

1. Customer Retention

The company could develop targeted marketing campaigns and loyalty programs for customers aged 46–55 to strengthen customer retention, as this age group represents the largest customer segment.

2. Product Category Management

Electronics generates the highest revenue (156,905), closely followed by Clothing (155,580).

The company should maintain sufficient stock of Electronics and Clothing products to meet customer demand while investigating ways to improve sales in the Beauty category.

3. Marketing Strategy

Female customers contribute 51.1% of total revenue, compared with 48.9% for male customers.

The company could analyse purchasing preferences across both genders to develop more relevant marketing campaigns without neglecting either customer group.