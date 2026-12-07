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

**3. Data Transformation:**

- Created **occ_pct = successful_bookings / capacity × 100**.
- Merged fact tables with hotel, room and date dimensions.
- Converted date columns to datetime for time-based aggregation.
- Appended new August data using pd.concat.

**4. Insight Generation:**

**Key Insights:**

**i) Occupancy:**

- **Weekends vs Weekdays:** Occupancy is **72.39% on weekends** vs **50.90% on weekdays**, a ~21 point gap and the biggest untapped opportunity.
- **By City:** Delhi leads with **61.61%**, followed by Hyderabad (58.14%), Mumbai (57.94%) and Bangalore (56.59%).
- **By Room Class:** Fairly even, with Presidential highest at **59.30%** and Standard, Elite and Premium around 58%.
- **June 2022:** Delhi (62.47%) remained the top city and Bangalore (56.58%) the lowest.

**ii) Revenue:**

- **By City:** Mumbai is the revenue leader at about **₹66.86 Cr**, followed by Bangalore (₹42.04 Cr), Hyderabad (₹32.52 Cr) and Delhi (₹29.44 Cr).
- **Delhi paradox:** Delhi has the *highest occupancy* but the *lowest revenue*, which suggests a pricing or room-mix opportunity.
- **By Hotel Category:** Luxury hotels generate **61.6%** of revenue (₹105.26 Cr) vs Business hotels at 38.4% (₹65.60 Cr).
- **Month-wise:** May was highest (₹58.18 Cr), dipped in June (₹55.39 Cr) and recovered in July (₹57.28 Cr).

**iii) Ratings:**

- Average rating by city: Delhi **3.78**, Hyderabad 3.66, Mumbai 3.65 and Bangalore **3.41**. Bangalore has the lowest guest satisfaction and also the lowest occupancy.

**iv) Booking Platforms:**

- "Others" (smaller platforms combined) contribute **40.9%** of revenue, followed by MakeYourTrip (**19.9%**) and Logtrip (**11%**), showing high dependence on third-party channels.

**Business Recommendations:**

1. **Boost weekday demand** with corporate tie-ups, weekday packages and dynamic pricing.
2. **Review Delhi pricing and room mix**, since high occupancy is not translating into proportional revenue.
3. **Investigate Bangalore** service quality, as it has the lowest ratings and occupancy.
4. **Grow direct channels** to reduce commission dependency on third-party platforms.
5. **Monitor overbooking** by tracking days where bookings exceed capacity.
6. **Double down on Luxury properties**, the primary revenue driver.

**Repository Structure:**

├── dataset screenshots/              # dataset previews 

├── hospitality_analysis.ipynb

└── README.md

**Limitations:**

- Data covers only about 3 months, so seasonality cannot be fully assessed.
- The August file uses a different column name (`occ%`) and date format than the main data, so it needs standardising before merging with the main dataset.

**Author:**
Pranshu Negi
🔗 linkedin.com/in/pranshu-negi-016b52270/
