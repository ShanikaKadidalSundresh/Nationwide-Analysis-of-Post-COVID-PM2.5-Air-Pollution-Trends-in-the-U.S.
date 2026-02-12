# Nationwide Analysis of PM2.5 Air Pollution Trends in the United States (2022–2025)

## Project Overview

This project performs a nationwide analysis of PM2.5 air pollution trends across the United States from 2022 to 2025 using EPA monitoring data.

The objective is to:
- Analyze post-COVID air quality trends
- Detect regional and city-level pollution hotspots
- Evaluate compliance with EPA PM2.5 standards
- Identify year-over-year pollution changes

The analysis was conducted using Databricks, Apache Spark, Delta Lake, and Tableau.

---

## Technology Stack

- Databricks
- Apache Spark (PySpark)
- Delta Lake
- Databricks SQL
- Tableau (Visualization & Dashboarding)
- Python

---

## Data Source

- U.S. Environmental Protection Agency (EPA)
- Multi-year PM2.5 monitoring datasets (2022–2025)
- Data stored and processed in Databricks (DBFS)

---

## Data Engineering Pipeline

### Data Ingestion
- Loaded multi-year CSV files into Spark DataFrames
- Standardized schemas across years
- Cleaned column names for Unity Catalog compatibility
- Filtered PM2.5 pollutant records
- Cast numeric columns to appropriate data types
- Saved cleaned dataset as Delta table: `epa_pm25_clean`

### Data Profiling
- Year distribution validation
- Pollutant standard breakdown
- Observation completeness checks
- Unit consistency validation

### Analytical Transformations
- City-level annual PM2.5 aggregation
- State and regional trend analysis
- National year-over-year change computation
- EPA compliance analysis (12 µg/m³ annual limit)
- Exceedance ranking of cities and states

### Visualization & Dashboard
The final curated datasets were connected to Tableau for interactive visualization.

**Tableau Dashboard:**
[(https://public.tableau.com/app/profile/shanika.kadidal.sundresh/viz/USAirQuality-PM2_5_17709102350540/Dashboard1?publish=yes)]

The dashboard includes:
- National PM2.5 trend analysis
- Regional year-over-year comparisons
- State-level hotspot mapping
- City-level EPA exceedance analysis
- Top and bottom ranked cities by PM2.5 concentration

---

## Key Findings

- Significant national PM2.5 spike in 2023
- Sharp correction in 2024
- Stabilization in 2025
- Western and Southwestern states showed consistent exceedances
- Wildfire-driven regional variability observed
- Certain cities repeatedly breached EPA annual limits

---

## How to Run

This project is designed to run in Databricks.

Steps:
1. Upload the notebook to Databricks
2. Attach to an active Spark cluster
3. Run cells sequentially

Note:
This notebook uses:
- Spark session (`spark`)
- DBFS paths (`dbfs:/`)
- Delta Lake tables

It will not run directly in a local Jupyter environment without modification.

---
