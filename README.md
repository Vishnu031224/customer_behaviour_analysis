# Customer Shopping Behavior Analysis

End-to-end customer shopping behavior analysis using **Python (Pandas)** for data cleaning and exploratory data analysis (EDA), **MySQL** for business query analysis, and **Power BI** for interactive dashboard reporting.

---

## Project Overview
Understanding customer purchasing patterns, product preferences, and discount sensitivity helps businesses improve retention and optimize revenue. This project processes raw retail transaction data through a three-stage analytics pipeline—moving from Python data preparation to SQL business querying and executive Power BI visualization.

## Repository Structure
* `customer_shopping_behavior.csv` — Raw dataset containing customer demographics, purchase amounts, product categories, seasons, and subscription statuses.
* `cleaning.ipynb` — Jupyter Notebook for initial data profiling, handling missing values, data type standardization, and feature engineering.
* `Answerbusiness Questions.sql` — MySQL queries written to answer key business questions around revenue drivers, customer segmentation, and repeat purchasing behavior.
* `CUS_BEHAVIOUR_ANALYSIS.pbix` — Interactive Power BI dashboard summarizing KPIs, demographic breakdowns, and category trends.

---

## Workflow & Methodology

### 1. Data Profiling & Cleaning (`cleaning.ipynb`)
* **Data Profiling:** Audited dataset dimensions (row and column counts), data types, duplicate entries, and missing value percentages across numerical and categorical columns.
* **Data Cleaning:** Standardized column naming conventions, handled missing review ratings/values appropriately, and verified value distributions for outliers.
* **Feature Engineering:** Created customer age groups and purchase frequency segments to support downstream SQL and BI analysis.

### 2. Business Analysis (`Answerbusiness Questions.sql`)
* Evaluated total revenue and average order value across gender, age groups, and subscription status.
* Identified top-performing product categories and seasonal sales trends.
* Analyzed the impact of discounts and promo codes on purchase frequency and spending behavior.

### 3. Interactive Dashboard (`CUS_BEHAVIOUR_ANALYSIS.pbix`)
* Built dynamic KPI cards for **Total Revenue**, **Total Customers**, **Average Purchase Amount**, and **Average Review Rating**.
* Added interactive slicers for **Category**, **Gender**, **Season**, and **Subscription Status** to allow self-service filtering.

---

## Key Insights
* **[Insert Finding 1 — e.g., Top Revenue Category]:** *[Add your specific metric, e.g., Clothing generated the highest share of total revenue across all seasons.]*
* **[Insert Finding 2 — e.g., Subscriber vs. Non-Subscriber Behavior]:** *[Add your specific metric, e.g., Subscribed customers showed higher repeat purchase frequency compared to non-subscribers.]*
* **[Insert Finding 3 — e.g., Discount Impact]:** *[Add your specific metric, e.g., Specific product categories relied heavily on promo codes to drive volume.]*

---

## Dashboard Preview
*(Tip: Take a screenshot of your Power BI dashboard, upload it to your repo, and paste it here so recruiters can view your visuals immediately!)*

---

## Tools & Technologies
* **Python:** Pandas (Jupyter Notebook)
* **Database:** MySQL
* **Visualization:** Microsoft Power BI
