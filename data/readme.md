# Amazon India: A Decade of Sales Analytics

A complete end-to-end data analytics project analysing 10 years 
(2015–2025) of Amazon India sales data covering 1.1 million transactions.

## Project Overview

| Phase | Description | Tools Used |
|-------|-------------|------------|
| Phase 1 | Dataset Understanding | Python, Pandas |
| Phase 2 | Data Cleaning | Python, Pandas |
| Phase 3 | Exploratory Data Analysis | Matplotlib, Seaborn |
| Phase 4 | SQL Database Integration | MariaDB, SQLAlchemy |
| Phase 5 | BI Dashboard | Power BI Desktop |

## Dataset

- Source: Amazon India Sales Dataset (2015–2025)
- Size: 1,127,609 transactions across 11 years
- Columns: 35 features per transaction
- Categories: Electronics, Fashion, Home, Groceries, and more

## Key Achievements

- Cleaned and standardised 1.1 million rows with 25% data quality issues
- Built 20 EDA visualisations uncovering revenue trends and customer behaviour
- Designed a 4-table star schema database in MariaDB
- Wrote 8 analytical SQL queries with multi-table JOINs
- Created a 6-page interactive Power BI dashboard with 30 visuals

## Key Business Insights

- Revenue grew consistently from 2015 to 2022 before a decline phase
- October and November are peak months (Diwali season)
- UPI replaced Cash on Delivery as the dominant payment method after 2017
- Electronics category contributes the highest revenue share
- Metro cities (Mumbai, Delhi, Bengaluru) drive 60%+ of total revenue

## Tech Stack

- Python 3.13 (Pandas, Matplotlib, Seaborn, SQLAlchemy)
- MariaDB (port 3307) — 4-table star schema
- Power BI Desktop — 6-page interactive dashboard
- VS Code + Jupyter Notebooks

## Project Structure


amazon_analytics/
├── notebooks/          ← Jupyter notebooks for all 4 phases
│   ├── 02_data_cleaning.ipynb
│   ├── EDA_solutions.ipynb
│   └── sql_setup.ipynb
├── plots/              ← 20 EDA chart images
├── pages/              ← Streamlit pages (Phase 5 alternative)
├── utils/
│   └── db_connection.py
├── Amazon_India_sales_analytics.pbix   ← Power BI dashboard
├── requirements.txt
└── README.md


## Power BI Dashboard


[View Dashboard on Google Drive](https://drive.google.com/file/d/1ajgrnrsaN-NrOSxGiOHXE5bWn9CHnq_H/view?usp=drive_link)
