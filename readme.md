# Healthcare Data Analysis Dashboard (Power BI Case Study)

A comprehensive Power BI project analyzing hospital efficiency metrics for HealthStat, a fictional healthcare consulting company. This case study demonstrates advanced DAX calculations, healthcare KPIs, and interactive dashboard design to identify cost-saving opportunities and improve patient care quality.

---

## Problem Statement

Healthcare organizations must balance efficiency with high-quality patient care. This project analyzes hospital data to:

- Measure and compare **Length of Stay (LOS)** across hospitals
- Identify **cost and work efficiency** factors contributing to hospital differences
- Analyze **total discharges** and patient volumes
- Benchmark hospital performance and highlight outliers
- Provide actionable insights to improve operational efficiency

---


## Dataset Overview

**Source:** Hospital efficiency data (fictional consulting dataset)  
**Grain:** Hospital-level and patient-level records  

**Key Metrics:**
- Length of Stay (LOS) – Days patients remain hospitalized
- Cost per Patient Discharge – Total costs divided by discharges
- Total Discharges – Number of patients discharged
- Surgical Program Size – Scale of surgical operations
- Hospital characteristics and attributes

---

**Measure calculation using DAX:**
- Basic aggregations (SUM, COUNT, AVERAGE)  
- Calculated columns for efficiency metrics  
- Initial KPI measures
- Cost per Discharge  
- Is Outlier?  
- Benchmarking tables for hospital comparisons  
- Summary statistics tables    

## Report Pages

### 1. Overview Dashboard
- Total discharges KPI
- Average LOS across all hospitals
- Cost per discharge metrics
- Hospital count and distribution   

<p  align="center"><img width="80%" src="https://github.com/SatyamSingh1299/Healthstat_DataAnalysis_PowerBI/blob/main/images/img1.png" /></a></p>    

### 2. Hospital Performance Comparison
- LOS by hospital (bar chart)
- Cost analysis by hospital
- Scatter plot: LOS vs. Cost per Discharge
- Outlier highlighting (hospitals >15% from average)  

<p  align="center"><img width="80%" src="https://github.com/SatyamSingh1299/Healthstat_DataAnalysis_PowerBI/blob/main/images/img2.png" /></a></p>  

### 3. Efficiency Factors Analysis and Hospital Profiles
- Surgical program size impact
- Root cause investigation visuals
- Factors influencing efficiency
- Metrics per hospital
- Comparative performance indicators   

<p  align="center"><img width="80%" src="https://github.com/SatyamSingh1299/Healthstat_DataAnalysis_PowerBI/blob/main/images/img3.png" /></a></p>

## Insights

### Overall Hospital Performance Metrics

- **Total Hospitals Analyzed:** 151 facilities
- **Total Discharges:** 26,000+ patient discharges
- **Average Length of Stay (LOS):** 2.65 days
- **Average Cost per Discharge:** $21,000
- **Total Surgeons:** 627 across all facilities

---

### Cost Efficiency Analysis (Home Page)

**Insight:** Geographic location is a significant factor in cost efficiency, with Capital/Adirondack region hospitals costing 44% more than average baseline.

---

### Length of Stay (LOS) Analysis  

**Finding:** The average LOS is 2.65 days, but top 15 hospitals show total discharges ranging from 500 to 4,500, with LOS varying between 1.5 to 3.5 days. This indicates significant operational efficiency differences.

Reducing LOS by just 0.5 days per patient can save hospitals millions annually while improving patient satisfaction and bed availability.

---
