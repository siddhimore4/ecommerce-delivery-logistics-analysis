
# Olist E-commerce Delivery & Logistics Analysis

## 1. Executive Summary

This project analyses the Brazilian Olist e-commerce dataset
to understand order trends, delivery performance, geographic
patterns and seller operations.

## 2. Business KPIs

| Metric | Value |
|---|---:|
| Total Orders | 99441.0 |
| Delivered Orders | 96478.0 |
| Delivered Order Share (%) | 97.02 |
| Eligible Delivery Records | 96470.0 |
| Average Delivery Duration (Days) | 12.56 |
| Median Delivery Duration (Days) | 10.22 |
| Late Orders | 7826.0 |
| On-time or Early Orders | 88644.0 |
| Late Delivery Rate (%) | 8.11 |

## 3. Monthly Order Trends

Top five months by order volume:

- 2017-11: 7544 orders
- 2018-01: 7269 orders
- 2018-03: 7211 orders
- 2018-04: 6939 orders
- 2018-05: 6873 orders

## 4. Geographic Delivery Performance

Top five states by late-delivery rate,
considering states with at least 100 eligible orders:

- AL: 23.93% late deliveries (397.0 eligible orders)
- MA: 19.67% late deliveries (717.0 eligible orders)
- PI: 15.97% late deliveries (476.0 eligible orders)
- CE: 15.32% late deliveries (1279.0 eligible orders)
- SE: 15.22% late deliveries (335.0 eligible orders)

## 5. Seller Performance

Top five sellers by order volume:

- 6560211a19b47992c3666cc44a7e94c0: 1854 orders (sao paulo, SP)
- 4a3ca9315b744ce9f8e9374361493884: 1806 orders (ibitinga, SP)
- cc419e0650a3c5ba77189a1882b7556a: 1706 orders (santo andre, SP)
- 1f50f920176fa81dab994f9023523100: 1404 orders (sao jose do rio preto, SP)
- da8622b14eb17ae2831f4ac5b9dab84a: 1314 orders (piracicaba, SP)

## 6. Business Recommendations

1. Monitor delivery performance across customer states.
2. Investigate recurring late-delivery patterns.
3. Monitor seller handover compliance against shipping deadlines.
4. Track actual delivery dates against estimated delivery dates.
5. Build monthly operational performance dashboards.

## 7. Data Quality Limitations

- Some order timestamps contain missing values.
- Some carrier timestamps precede purchase or approval timestamps.
- These anomalies require investigation before exclusion.
- Geographic and seller comparisons are descriptive,
  not proof of operational causation.
- Delivery metrics use records with valid required timestamps.

## 8. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 9. Conclusion

The analysis establishes a foundation for monitoring
e-commerce order processing, delivery performance,
geographic variations and seller operations.

Further investigation can support operational
improvements and better delivery visibility.
