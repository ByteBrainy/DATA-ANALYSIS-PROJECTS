# California Traffic Collision Data Analysis 🚦

## Overview
This project uses **Apache Spark (PySpark)** to analyze California traffic collision data from the **SWITRS** system.
The goal is to uncover patterns in collision severity, victim demographics, environmental factors, and geographic hotspots to support **road safety planning and policy decisions**.

---

## Objectives
- Clean and transform ~935k collision records.
- Explore severity vs. victim age, weather, lighting, and geography.
- Identify high‑risk counties, times, and conditions.
- Store processed datasets in **AWS S3** for scalability.

---

## Dataset
- Source: **SWITRS (Statewide Integrated Traffic Records System)**
- Format: `.sqlite` database
- Tables:
- **Collisions** – crash details
- **Parties** – demographics of involved parties
- **Victims** – injury details
- **Locations** – derived geographic attributes

---

## Data Preparation
- Schema validation & type casting
- Handling missing values (median imputation, “Unknown” flags)
- Dropping irrelevant columns (>70% missing)
- Duplicate removal (~52k rows)
- Outlier detection (IQR method, retained for safety relevance)

---

## Exploratory Analysis
- **Collision Severity**: Majority are *Property Damage Only* (~61%), severe injuries ~2–3%, fatalities <1%.
- **Victim Age**: Most victims fall in the **20–40 years** range.
- **Weather**: Clear weather → more collisions but less severe; Rain/Fog/Wind → fewer collisions but higher severity.
- **Lighting**: Daylight → most collisions; unlit roads → highest severe/fatal risk.
- **Temporal Trends**: Fridays & weekends peak; October highest month; 2020 drop due to pandemic.
- **Geography**: Top counties – Los Angeles, Orange, San Bernardino, San Diego, Alameda.

---

## Tools & Technologies
- **Apache Spark (PySpark)** – distributed ETL & analytics
- **AWS S3** – scalable storage
- **Python** – Pandas, Matplotlib, Seaborn, Tabulate
- **SQL** – schema validation & joins

---

## Business Value
- **Policy & Planning**: Identify high‑risk zones and times.
- **Infrastructure**: Improve lighting, signage, drainage, and road surfaces.
- **Resource Allocation**: Prioritize patrols and emergency response.
- **Monitoring**: Track year‑over‑year trends for effectiveness.

---

## How to Run
1. Load `.sqlite` dataset into Spark.
2. Run ETL pipeline for cleaning & transformation.
3. Execute EDA scripts for visualizations.
4. Export processed data to AWS S3.
5. Review dashboards/reports for insights.

---

## Conclusion
Collisions are shaped by **exposure (more driving = more collisions)** and **risk factors (weather, lighting, geography)**.
While most are minor, severe and fatal collisions persist, underscoring the need for **data‑driven safety interventions**.
