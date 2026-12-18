<img width="3075" height="1763" alt="Dashboard_page-0001" src="https://github.com/user-attachments/assets/38a06e02-1e1c-4586-a4dd-96b0b797c652" />
# Logistics Operations: Root Cause Analysis & Delivery Performance

## Project Overview

This project analyzes logistics operations to investigate factors associated with delivery delays and identify opportunities for improving operational efficiency.

Using a dataset of **1,000 deliveries**, the analysis examines delivery performance across regions, delivery modes, weather conditions, and shipment characteristics.

The project integrates **Microsoft Excel, SQL, Python, and Power BI** to demonstrate an end-to-end data analytics workflow, from data preparation and exploration to statistical analysis and business intelligence reporting.

## Business Objectives

- Evaluate overall delivery performance and operational efficiency.
- Identify delivery modes associated with higher delay rates.
- Investigate regional and weather-related delivery patterns.
- Examine relationships between delivery distance, package weight, and delivery status.
- Develop data-driven recommendations to improve logistics operations.

## Tools & Technologies

### 1. Microsoft Excel | Data Preparation

Microsoft Excel is used for initial data preparation and quality assessment.

- Inspecting dataset structure and attributes.
- Identifying missing values and duplicate records.
- Reviewing data consistency and formatting.
- Preparing structured data for further analysis.

### 2. SQL | Data Exploration & Aggregation

SQL is used to explore operational data and calculate business performance metrics.

- Querying and filtering logistics data.
- Calculating delivery delay rates.
- Aggregating delivery performance by region and delivery mode.
- Comparing delivery outcomes across operational categories.
- Generating summary metrics for business reporting.

### 3. Python | Exploratory & Statistical Analysis

**Libraries:** Pandas, NumPy, Matplotlib, Seaborn, SciPy, and Statsmodels.

Python is used to investigate delivery delay patterns through exploratory data analysis and statistical methods.

- Performing Exploratory Data Analysis (EDA).
- Visualizing delivery performance distributions.
- Conducting statistical hypothesis testing.
- Applying exploratory logistic regression.
- Examining relationships between operational variables and delivery delays.
- Interpreting statistical findings to support business recommendations.

### 4. Power BI | Dashboard & Business Intelligence

Power BI is used to present operational performance through interactive visualizations.

- Developing an interactive logistics performance dashboard.
- Monitoring delivery performance indicators.
- Comparing delivery delays across regions.
- Visualizing weather-related delivery patterns.
- Analyzing delivery performance by delivery mode.
- Supporting operational decision-making through data visualization.

## Key Findings

### 1. Overall Delivery Performance

- **Total Deliveries:** 1,000
- **Delayed Deliveries:** 245 (24.5%)
- **On-Time Deliveries:** 755 (75.5%)

### 2. Regional Delivery Performance

- South recorded the highest observed delay rate at approximately **27%**.
- East followed with approximately **26%**.
- Regional delay rates ranged from approximately **23% to 27%** across five regions.
- South and East were identified as priorities for further operational investigation.

### 3. Weather Conditions

- Stormy weather recorded the highest observed delay rate at approximately **43%**.
- Rainy conditions followed at approximately **33%**.
- Adverse weather conditions were associated with higher odds of delivery delays.

### 4. Delivery Mode

- Express delivery recorded the highest observed delay rate.
- Delivery mode showed a statistically significant association with delivery status (**p < 0.001**).

### 5. Delivery Distance

- **Delayed Deliveries:** 172.09 km average distance.
- **On-Time Deliveries:** 135.98 km average distance.
- The difference was statistically significant (**p < 0.001**).

### 6. Package Weight

- No statistically significant difference was detected between delayed and on-time deliveries (**p = 0.4608**).

## Business Recommendations

### 1. Optimize Express Delivery Operations

**Priority: High**

- Review Express delivery time commitments.
- Evaluate operational capacity and scheduling.
- Improve delivery planning to reduce potential delays.

### 2. Implement Weather-Based Risk Monitoring

**Priority: High**

- Monitor adverse weather conditions.
- Develop contingency plans for high-risk deliveries.
- Improve operational preparedness during unfavorable weather.

### 3. Improve Long-Distance Delivery Planning

**Priority: Medium**

- Review route planning for long-distance shipments.
- Improve delivery time estimates.
- Evaluate opportunities for 
