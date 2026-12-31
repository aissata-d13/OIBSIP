# Customer Segmentation Analysis

## 1. Project Overview

This project focuses on customer segmentation using historical retail transaction data and Machine Learning techniques.

The objective is to identify different customer groups based on their purchasing behaviour and develop targeted marketing strategies.

The analysis uses RFM (Recency, Frequency, Monetary) analysis and the K-Means clustering algorithm.

This project was completed as part of the **Oasis Infobyte Data Analytics Internship – Level 2**.

## 2. Dataset

The dataset used is `online_retail_II.csv`.

It contains historical retail transaction information, including:

- Invoice numbers
- Product stock codes
- Product descriptions
- Quantities purchased
- Invoice dates
- Prices
- Customer IDs
- Countries

The initial dataset contained:

- 1,067,371 rows
- 9 columns

## 3. Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code

## 4. Data Cleaning and Preprocessing

The following operations were performed:

- Removed the unnecessary `Unnamed: 0` column.
- Removed transactions without a Customer ID.
- Converted `InvoiceDate` to datetime format.
- Identified and removed cancelled invoices (invoice numbers starting with `C`).
- Checked negative quantities and zero or negative prices.
- Calculated transaction amounts using Quantity × Price.

Unusually high quantities and transaction amounts were retained because they could represent legitimate bulk purchases. Zero-price transactions were also preserved.

## 5. Descriptive Statistics

Three important customer metrics were calculated:

- **Average Purchase Value:** Average value of customer invoices.
- **Purchase Frequency:** Number of distinct invoices per customer.
- **Historical Customer Value:** Total amount spent by each customer.

These metrics helped understand customer purchasing behaviour.

## 6. RFM Analysis

RFM analysis was used to measure customer behaviour through three variables:

- **Recency:** Number of days since the customer's last purchase.
- **Frequency:** Number of distinct purchases made by the customer.
- **Monetary:** Total amount spent by the customer.

The three variables were combined into an RFM table.

## 7. Data Standardization

StandardScaler from Scikit-learn was applied to the RFM variables.

This step ensured that the three features were on comparable scales before applying K-Means clustering.

## 8. K-Means Clustering

The Elbow Method was used to determine the appropriate number of clusters.

Based on the analysis, three clusters were selected.

The K-Means algorithm was then trained with:

- Number of clusters: 3
- Random state: 42
- Number of initializations: 10

Each customer was assigned to one of the three clusters.

## 9. Cluster Visualization

Two scatter plots were created to visualize customer segments:

- Recency vs Monetary
- Frequency vs Monetary

A bar chart was also created to compare the number of customers in each cluster.

## 10. Customer Segmentation Results

Three customer segments were identified.

### Cluster 0 — Inactive / Low-Value Customers

| Metric | Average |
|---|---:|
| Recency | 461.46 days |
| Frequency | 2.21 purchases |
| Monetary | £763.41 |

These customers have not purchased for a long time, make few purchases, and have relatively low historical spending.

**Marketing Recommendations:**
- Develop re-engagement campaigns.
- Analyze previously purchased products to understand their declining activity.
- Introduce attractive offers and new products to encourage repeat purchases.

### Cluster 1 — High-Value / VIP Customers

| Metric | Average |
|---|---:|
| Recency | 25.44 days |
| Frequency | 162.67 purchases |
| Monetary | £189,805.09 |

These customers purchase frequently, have purchased recently, and generate very high revenue.

**Marketing Recommendations:**
- Introduce exclusive VIP loyalty programs.
- Provide personalized product recommendations.
- Offer premium customer service and exclusive benefits.

### Cluster 2 — Regular / Medium-Value Customers

| Metric | Average |
|---|---:|
| Recency | 65.93 days |
| Frequency | 7.69 purchases |
| Monetary | £3,324.79 |

This is the largest customer segment, containing 3,846 customers.

These customers demonstrate regular purchasing activity and moderate spending compared with the other segments.

**Marketing Recommendations:**
- Develop customer retention campaigns.
- Use cross-selling strategies to recommend complementary products.
- Apply upselling strategies to increase average purchase value.
- Launch targeted promotions to encourage more frequent purchases.

## 11. Key Business Insights

The analysis identified three distinct customer groups with different purchasing behaviours.

- Cluster 0 represents inactive customers who could benefit from re-engagement campaigns.
- Cluster 1 represents highly valuable customers who should receive exclusive loyalty benefits.
- Cluster 2 represents a large group of regular customers with potential for increased spending and purchase frequency.

The company should adapt its marketing strategies to each segment rather than applying the same approach to all customers.

## 12. Conclusion

This project demonstrated how RFM analysis and K-Means clustering can be used to identify meaningful customer segments.

Three distinct groups were identified: inactive customers, high-value customers, and regular customers.

The results provide useful insights for improving customer retention, strengthening loyalty, and increasing revenue through targeted marketing strategies.