# Estimation of Demand Function for Train Travel

## Overview
This project estimates the demand function for train travel using transaction-level ticket sales data from a major train station. The goal is to quantify how ticket prices, purchase timing, and ticket characteristics influence demand, with implications for pricing and revenue management.

The analysis applies econometric modeling techniques commonly used in transportation economics and pricing analytics.

---

## Business Context
Understanding demand sensitivity is critical for:
- Optimizing ticket pricing strategies
- Managing seat inventory
- Designing differentiated pricing for customer segments

This project provides a data-driven framework to estimate price elasticity and demand drivers in a real-world transportation setting.

---

## Dataset
**Source:** `Data-GP1.csv`

Each observation represents aggregated ticket sales for a given day and train.

Key variables:
- `num_seats_total`: Number of seats sold
- `mean_net_ticket_price`: Average ticket price
- `Dept_Date`: Train departure date
- `Purchase_Date`: Ticket purchase date
- `Cumulative_sales`: Total sales up to end of day
- `isNormCabin`: Cabin type indicator
- `isReturn`, `isOneway`: Trip type indicators
- `Customer_Cat`: Customer segment

---

## Methodology
- Data cleaning and feature engineering
- Time-to-departure and purchase timing analysis
- Demand estimation using regression-based models
- Interpretation of price sensitivity and key demand drivers

The analysis was conducted using Python (pandas, statsmodels).

---

## Repository Structure

.
├── notebooks/ # Analysis notebook
├── data/ # Input dataset
├── docs/ # Final report (PDF)
├── requirements.txt
└── README.md


---

## Key Insights
- Demand shows significant sensitivity to average ticket price
- Purchase timing relative to departure plays a critical role
- Customer and ticket-type heterogeneity affects demand patterns

---

## Notes
This project was completed as part of a group assignment. The analysis and results reflect collaborative work.
