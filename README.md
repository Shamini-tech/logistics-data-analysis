# Logistics Data Analysis

Four projects from my Logistics Data Analyst internship at YuvaIntern (September to October 2026), going from delivery analysis to prediction.

| Project | What it covers | Data | Main result |
|---|---|---|---|
| [1. Delivery performance](task1-delivery-performance) | KPIs, late deliveries, delivery stages | Olist (real) | 91.89% of 96,470 delivered orders arrived by the estimated date |
| [2. Data cleaning](task2-data-cleaning) | Missing values, outliers, normalisation | DataCo (Kaggle) | 180,519 records prepared for analysis |
| [3. Visualisation](task3-visualization) | Exploratory analysis and charts | Made-up, 1,000 shipments | 55.1% of shipments on time |
| [4. Delivery time prediction](task4-delivery-prediction) | Regression models and scenario analysis | Simulated, 1,500 shipments | Linear Regression, test MAE 0.541 days |

## Highlights

- **Late orders are few but can be very late:** 8.11% of Olist orders were late, by 9.55 days on average.
- **Most time is spent in transit:** an average of 9.36 days from carrier to customer, against 2.85 days from approval to carrier.
- **Shipping modes differ sharply in DataCo:** 95.32% of First Class orders are marked late and the rest cancelled, compared with 38.07% late for Standard Class.

## Note on the data

Projects 3 and 4 use generated data for practice, so their results do not describe real logistics operations. The large source datasets for projects 1 and 2 are not included.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Google Colab

## 👤 Author

Shamini S
