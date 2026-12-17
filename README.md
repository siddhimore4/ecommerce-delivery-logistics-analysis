
# E-commerce Delivery & Logistics Analysis

## Project Overview

An end-to-end data analytics project exploring
e-commerce order trends, delivery performance,
geographic patterns and seller operations using
the Brazilian E-commerce Public Dataset by Olist.

## Business Problem

E-commerce businesses need visibility into order
processing, delivery delays, seller performance
and regional logistics operations.

This project analyses historical order data to
identify operational patterns and opportunities
for improvement.

## Project Objectives

- Analyse e-commerce order trends.
- Evaluate delivery performance.
- Investigate missing and inconsistent data.
- Compare delivery performance across states.
- Analyse seller order volumes and handover timelines.
- Generate actionable business recommendations.

## Dataset

Source: Brazilian E-Commerce Public Dataset by Olist

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The dataset includes:
- Orders
- Customers
- Order items
- Products
- Sellers
- Payments
- Reviews
- Geolocation

## Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Git and GitHub

## Project Workflow

1. Data collection and ingestion
2. Data profiling
3. Missing-value and duplicate analysis
4. Timestamp validation
5. Data dictionary creation
6. Data preparation
7. Exploratory Data Analysis
8. Business KPI analysis
9. Geographic delivery analysis
10. Seller performance analysis

## Key Business Metrics

- Total orders
- Delivered order share
- Average delivery duration
- Median delivery duration
- Late delivery rate
- Monthly order volume
- Geographic delivery performance
- Seller handover performance

## Project Structure

Ecommerce-Delivery-Logistics-Analysis/
│
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
│
├── notebooks/
│   └── 01_initial_eda.ipynb
│
├── src/
│
├── reports/
│   ├── figures/
│   ├── data_dictionary.csv
│   ├── business_kpi_report.csv
│   ├── final_business_kpis.csv
│   ├── business_insights_report.md
│   ├── monthly_order_summary.csv
│   ├── state_delivery_analysis.csv
│   └── seller_performance_analysis.csv
│
├── README.md
└── requirements.txt

## Data Quality Considerations

The analysis identified missing timestamps
and unusual timestamp sequences.

These records were investigated using data-quality
flags. Original source records were preserved.

Business metrics are calculated using records
with the required valid timestamps.

## Business Recommendations

- Monitor late-delivery trends by region.
- Investigate unusual order-processing timelines.
- Monitor seller handover compliance.
- Compare estimated and actual delivery dates.
- Establish regular logistics performance reporting.

## Future Scope

- Develop an interactive Power BI dashboard.
- Perform advanced SQL analysis.
- Build delivery delay segmentation.
- Investigate customer satisfaction and reviews.
- Develop predictive delivery-delay models.

## Author

Siddhi More

Computer Engineering Graduate | Aspiring Data Analyst

## Disclaimer

This project is intended for educational and
portfolio purposes. Findings are descriptive
and do not independently establish causation.
