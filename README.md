# atliq-grands-hospitality-analytics
An end-to-end data analysis project in Python (Pandas, Matplotlib) that explores booking, occupancy, revenue and rating data of AtliQ Grands, a hotel chain operating across India, to uncover why revenue is slipping and where the business can recover it.

**Problem Statement:**

**AtliQ Grands** has been in the hospitality industry for over 20 years and operates a chain of Luxury and Business hotels across major Indian cities (Delhi, Mumbai, Bangalore and Hyderabad).

In recent months the company has been facing **intense competition from new players and online travel platforms**, leading to **declining market share and lost revenue**. Management lacks clear visibility into:

- Which cities, hotel categories and room types are performing well or poorly
- How occupancy changes between weekdays and weekends
- Which booking channels contribute the most revenue
- How guest ratings differ across cities

The goal of this project is to **clean the raw booking data, build meaningful metrics (such as occupancy %), and generate actionable insights** that help management make data-driven decisions to regain revenue.

**Objectives:**

1. Clean and validate messy booking data (invalid guest counts, revenue outliers, missing values).
2. Engineer new metrics, mainly **Occupancy %**.
3. Combine fact and dimension tables into analysis-ready datasets.
4. Answer key business questions on occupancy, revenue, ratings and booking platforms.
5. Present findings through clear visuals and summary insights.

**Dataset Description:**

| File | Rows | Description |
|------|------|-------------|
| fact_bookings.csv | 134,590 | Individual bookings: dates, guests, room category, platform, rating, status, revenue |
| fact_aggregated_bookings.csv | 9,200 | Daily successful bookings vs capacity per property and room category |
| dim_hotels.csv | 25 | Property name, category (Luxury / Business) and city |
| dim_rooms.csv | 4 | Room classes: RT1 Standard, RT2 Elite, RT3 Premium, RT4 Presidential |
| dim_date.csv | 92 | Calendar dimension (May to July 2022): month, week number, weekday/weekend |
| new_data_august.csv | 7 | Additional August 2022 records, appended to existing data |

**Coverage:** 
May 2022 to July 2022 (plus a small August sample), 25 properties, 4 cities.

**Note:** 
The raw datasets are not included in this repository. This is a publicly available hospitality case-study dataset (originally shared by Codebasics for the AtliQ Grands resume project challenge).

**Tech Stack:**

- **Language:** Python 3
- **Libraries:** Pandas, Matplotlib
- **Environment:** Jupyter Notebook

**Project Workflow:**

**1. Data Exploration:**

- Inspected shape, unique values, summary statistics and distributions of all tables.
- Visualised booking platform counts and hotel distribution by city.

**2. Data Cleaning:**

| Issue | Action |
|-------|--------|
| Zero/negative guest counts (9 rows) | Removed |
| Extreme **revenue_generated** outliers (5 rows, e.g. ₹2.8 crore for a single booking) | Removed using the **3 Standard Deviation rule** |
| High **revenue_realized** values | Validated per room category; legitimate Presidential (RT4) bookings, so retained |
| Missing **ratings_given** (~58%) | Retained; guests often skip ratings, so imputing would distort results |
| Missing **capacity** (2 rows) | Filled with the median |
| Bookings greater than capacity (6 rows) | Identified and flagged as possible overbooking |
