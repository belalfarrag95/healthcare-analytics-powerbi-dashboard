# 🏥 Healthcare Analytics Dashboard | Power BI

A multi-page Power BI dashboard analyzing a synthetic healthcare dataset of **54,966 patient records**, built to give hospital management a single, interactive view of patient admissions, clinical outcomes, billing performance, and demographic trends.

![Home Page](screenshots/01-home.png)

## 📌 Project Overview

This project simulates a real-world healthcare BI use case: turning raw patient-level data into a decision-ready reporting tool for hospital operations and finance teams. The workflow covers the full analytics lifecycle — from data cleaning in Power Query, to data modeling, to DAX-based KPIs, to a polished 5-page interactive report.

**Goal:** Give stakeholders a fast, filterable view of patient volume, clinical patterns, revenue performance, and demographics — across multiple hospitals — to support evidence-based decisions.

## 🧰 Tools & Skills Used

- **Power BI Desktop** — report build & data modeling
- **Power Query (ETL)** — data cleaning, type fixing, date hierarchies
- **DAX** — custom measures for KPIs and percentages
- **Custom HTML/CSS Visuals** — branded KPI cards and navigation beyond Power BI defaults

## 📊 Dataset

- **Rows:** 54,966 patient records
- **Granularity:** One row per patient admission
- **Date range:** May 2019 – May 2024
- **Key fields:** Age, Gender, Blood Type, Medical Condition, Date of Admission, Hospital, Insurance Provider, Billing Amount, Length of Stay, Admission Type, Medication, Test Results

## 🗂️ Report Pages

### 1. Home
Branded landing page with navigation to all report pages.

![Home](screenshots/01-home.png)

### 2. Executive Overview
High-level snapshot of patient volume, billing, and admission trends.
- **Total Patients:** 54.966K · **Total Billing:** 1.40bn · **Avg Billing Amount:** 25.54K · **Avg Length of Stay:** 15.50
- Admission Type breakdown (Elective / Urgent / Emergency), patient distribution by Medical Condition, patient volume trend by year (2019–2024)

![Executive Overview](screenshots/02-executive-overview.png)

### 3. Clinical Analysis
Diagnoses, test results, and treatment patterns across the patient population.
- **Most Common Condition:** Arthritis · **% Abnormal Results:** 33.54% · **Avg Age:** 51.54
- Medical Condition × Test Results breakdown, medication distribution table, length of stay by condition, patients by age group

![Clinical Analysis](screenshots/03-clinical-analysis.png)

### 4. Financial Analysis
Revenue performance by insurance provider, admission type, and hospital.
- **Top Hospital by Revenue:** Johnson PLC · **Total Billing:** 1.40bn · **Avg Billing Amount:** 25.54K
- Billing by Insurance Provider, Age vs. Billing Amount by Medical Condition, billing by hospital (treemap), billing by Admission Type

![Financial Analysis](screenshots/04-financial-analysis.png)

### 5. Demographics & Hospital Performance
Patient mix and hospital-level comparison on volume and length of stay.
- **% Male:** 50.02% · **% Female:** 49.98% · **Most Common Blood Type:** A- · **Avg Age:** 51.54
- Gender distribution, blood type breakdown, length of stay by hospital, patient volume by hospital

![Demographics & Hospital Performance](screenshots/05-demographics-hospital-performance.png)

## 🧮 Key DAX Measures

| Measure | Description |
|---|---|
| `Total Patients` | Total count of patient admissions |
| `Avg Age` | Average patient age |
| `% Female` / `% Male` | Gender share of total patients |
| `% Abnormal Results` | Share of test results flagged as abnormal |
| `Most Common Condition` | Top medical condition by patient count |
| `Most Common Blood Type` | Most frequent blood type in the population |
| `Top Hospital by Revenue` | Hospital with the highest total billing |

## 📁 Repo Contents

| File | Description |
|---|---|
| `healthcare_dataset.pbix` | Full Power BI report file |
| `Healthcare_Dashboard_Presentation.pptx` | Project walkthrough presentation |
| `screenshots/` | Dashboard page exports |

## 🚀 How to Use

1. Download `healthcare_dataset.pbix`
2. Open in Power BI Desktop
3. Explore each page using the slicers (Gender, Age Group, Admission Type, Hospital, Date)

## 👤 Author

**Belal Farrag** — Data Analyst
📍 Makkah, Saudi Arabia
🔗 [LinkedIn](https://www.linkedin.com/in/belal-farrag-b976b01a4/) · [GitHub](https://github.com/belalfarrag95)
