# Advanced Data Analysis and Visualization in Logistics

## Yuva Interns – Week 3 Project

### Project Overview

This project focuses on **Advanced Data Analysis and Visualization in Logistics** using Python. The objective is to explore logistics shipment data, identify important operational patterns, analyze relationships between logistics variables, and generate actionable insights through statistical analysis and data visualization.

A hypothetical logistics dataset containing **1,000 shipment records and 13 variables** was created and analyzed using Google Colab. The analysis covers shipment volume, transportation distance, delivery time, delays, fuel cost, transportation cost, vehicle type, carrier performance, and delivery status.

The project demonstrates the application of exploratory data analysis (EDA), descriptive statistics, data quality checks, visualization techniques, correlation analysis, and operational interpretation for logistics decision-making.

---

## Objectives

* Perform exploratory data analysis on logistics data.
* Check the dataset for missing values, duplicates, and invalid numerical values.
* Calculate descriptive statistics for important logistics metrics.
* Analyze shipment volume and delivery-time patterns.
* Compare on-time and delayed shipments.
* Analyze transportation costs across different vehicle types.
* Examine relationships between distance, delivery time, and transportation cost.
* Analyze correlations among numerical logistics variables.
* Compare carrier performance using delivery time, delay, and transportation cost.
* Develop practical recommendations for improving logistics operations.

---

## Dataset

The project uses a **hypothetical logistics dataset** generated using Python and NumPy.

### Dataset Details

* **Records:** 1,000
* **Variables:** 13
* **Data Type:** Structured logistics shipment data

### Variables

| Variable            | Description                                |
| ------------------- | ------------------------------------------ |
| Shipment_ID         | Unique identifier for each shipment        |
| Shipment_Date       | Date of shipment                           |
| Origin              | Shipment origin location                   |
| Destination         | Shipment destination                       |
| Shipment_Volume_kg  | Shipment volume in kilograms               |
| Distance_km         | Transportation distance in kilometres      |
| Vehicle_Type        | Type of vehicle used                       |
| Carrier             | Logistics carrier responsible for shipment |
| Delivery_Time_days  | Delivery time in days                      |
| Delay_Days          | Number of delayed days                     |
| Fuel_Cost           | Estimated fuel cost                        |
| Transportation_Cost | Estimated transportation cost              |
| Delivery_Status     | On-Time or Delayed                         |

---

## Data Quality Analysis

A data quality check was performed before conducting the analysis.

The results showed:

* **0 missing values**
* **0 duplicate rows**
* **0 duplicate Shipment IDs**
* **0 negative distance values**
* **0 negative shipment volumes**
* **0 negative delivery times**
* **0 negative delay values**
* **0 negative fuel costs**
* **0 negative transportation costs**

This ensured that the dataset was suitable for further exploratory and statistical analysis.

---

## Key Statistical Findings

The major findings from the analysis are:

| Metric                      |       Result |
| --------------------------- | -----------: |
| Average Shipment Volume     |    534.32 kg |
| Average Distance            |   1078.29 km |
| Average Delivery Time       |    4.19 days |
| Average Delay               |    1.34 days |
| On-Time Shipments           | 551 (55.10%) |
| Delayed Shipments           | 449 (44.90%) |
| Average Fuel Cost           |      ₹118.13 |
| Average Transportation Cost |     ₹4466.41 |

---

## Analysis and Visualizations

The project includes multiple visualizations to understand logistics performance.

### 1. Monthly Shipment Volume

Analyzes shipment volume across calendar months and helps identify differences in shipment activity.

### 2. Delivery Time Distribution

Shows how delivery times are distributed across the shipment records and helps understand typical delivery performance.

### 3. On-Time vs Delayed Shipments

Compares successful on-time deliveries with delayed shipments.

**Result:** 551 shipments (55.10%) were on time, while 449 shipments (44.90%) were delayed.

### 4. Transportation Cost by Vehicle Type

Compares average transportation costs across different vehicle types.

**Result:** Van recorded the highest average transportation cost at approximately **₹4549.79**, while Container recorded the lowest at approximately **₹4335.39**.

### 5. Distance vs Transportation Cost

Examines the relationship between shipment distance and transportation cost.

### 6. Distance vs Delivery Time

Analyzes the relationship between transportation distance and delivery time.

### 7. Correlation Analysis

A correlation matrix was used to examine relationships among shipment volume, distance, delivery time, delays, fuel cost, and transportation cost.

### 8. Carrier Performance

Carrier performance was compared using average delivery time, average delay, and average transportation cost.

Key observations include:

* **Carrier A** had the lowest average delivery time at **4.12 days**.
* **Carrier B** had the highest average delay at **1.47 days**.
* **Carrier D** had the lowest average delay at **1.28 days**.
* Carrier A recorded an average transportation cost of **₹4321.78**.

---

## Tools and Technologies

* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical operations and dataset generation
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **Google Colab** – Development and analysis environment

---

## Methodology

The project followed the following analytical workflow:

1. Created a hypothetical logistics dataset.
2. Inspected the dataset structure and variables.
3. Performed data quality checks.
4. Calculated descriptive statistics.
5. Analyzed shipment volume and delivery performance.
6. Studied distributions of important logistics variables.
7. Compared transportation costs by vehicle type.
8. Examined relationships between distance
