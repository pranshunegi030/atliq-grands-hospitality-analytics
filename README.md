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
