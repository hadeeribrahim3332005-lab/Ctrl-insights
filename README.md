# E-Commerce Sales & Operations — Data Analysis Project

## Project Overview
This project presents a comprehensive data analysis and interactive dashboard solution 
built on a Brazilian e-commerce dataset containing over 89,000 real orders placed 
between September 2016 and August 2018.

## Objectives
- Clean and prepare raw multi-table data for reliable analysis
- Uncover key business insights across sales, customers, and operations
- Build three interactive Power BI dashboards to support data-driven decisions

## Dataset
The dataset consists of five interconnected tables:
- **Customers** — customer location and identification
- **Orders** — order lifecycle and delivery timestamps
- **Order Items** — product-level pricing and shipping
- **Payments** — payment type, value, and installment details
- **Products** — product categories and physical dimensions

## Data Cleaning Highlights
- Removed 61,865 duplicate product records
- Fixed category name typos and filled 308 missing category values
- Corrected invalid payment installments and removed zero-value transactions
- Removed 9 unconfirmed orders and their orphan records across tables
- Engineered new features: `delivery_days`, `is_delivered`, and `is_late`

## Dashboards Built in Power BI

### Dashboard 1 — Sales & Revenue
Tracks total revenue (BRL 24M), order volume (89K), average order value,
revenue growth, top product categories, and payment method distribution.

### Dashboard 2 — Customers & Geography
Analyzes customer distribution across Brazilian states and cities, revealing
that São Paulo alone accounts for 42% of all orders.

### Dashboard 3 — Delivery & Operations
Monitors delivery performance with key metrics: 97.9% delivery rate,
average delivery time of 12 days, late delivery rate, and cancellation rate.
Includes monthly trend analysis and state-level delivery breakdowns.

## Key Insights
- Credit card is the dominant payment method at 73.7%
- 7.5% of delivered orders arrived after the estimated delivery date
- São Paulo, Rio de Janeiro, and Minas Gerais drive 67% of total orders
- Single-installment payments are most common, but 10-installment plans
  are heavily used for high-value purchases

## Tools Used
- **Python (pandas)** — data cleaning and feature engineering
- **Power BI Desktop** — data modeling, DAX measures, and dashboard design
