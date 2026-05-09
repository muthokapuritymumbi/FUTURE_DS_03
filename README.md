# 🏦 Bank Marketing Campaign — Data Analysis Report

> **A data analysis project exploring a bank's telemarketing campaign dataset to uncover customer behaviour patterns, campaign performance drivers, and actionable business recommendations.**

---

## 📁 Repository File Guide

| File | Description | How to Open |
|------|-------------|-------------|
| [`bank-additional-full.xlsx`](./bank-additional-full.xlsx) | Core dataset used for all analysis, pivot tables, charts, and the dashboard. Contains 41,188 rows of customer and campaign data across 21 columns including demographic details, call logs, economic indicators, and subscription outcomes. | Open with **Microsoft Excel 2016+** or **Google Sheets** (File → Import). Do **not** open with a text editor. |
| [`image.png`](./image.png) | A snapshot of the final analysis dashboard generated from the Excel file. Displays key charts summarising campaign performance, customer demographics, and contact patterns. | Open directly in any image viewer, browser, or click the file on GitHub to preview inline. |

---

## 📌 Project Overview

This project analyses the **Bank Marketing Dataset** — real data from a  bank's direct telemarketing campaigns conducted via phone calls. The goal was to analyse what factors influence whether a client subscribes to a **term deposit**, and to surface actionable insights for improving campaign strategy.

The focus is on:
- Understanding **who responds** to term deposit campaigns
- Identifying **what campaign conditions** improve subscription rates
- Highlighting **economic and demographic** factors that matter most

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **Microsoft Excel** | Data cleaning, pivot tables, charts, slicers, and dashboard creation |
| **Excel Power Query** | Data transformation and column standardisation |
| **Excel Pivot Tables** | Aggregating subscription rates by job, age, education, month, and contact type |
| **Excel Charts** (Bar, Line, Pie, Clustered Column) | Visual representation of trends and distributions |


## 📊 Dataset Details — `bank-additional-full.xlsx`
 
**Rows:** 41,188 client records  
**Columns:** 21 features

### Column Categories

**Client Demographics**
- `age` — Age of the client
- `job` — Type of job (admin, blue-collar, entrepreneur, etc.)
- `marital` — Marital status (married, single, divorced)
- `education` — Highest education level
- `default` — Has credit in default?
- `housing` — Has a housing loan?
- `loan` — Has a personal loan?

**Campaign Contact Details**
- `contact` — Contact communication type (cellular or telephone)
- `month` — Last contact month
- `day_of_week` — Last contact day of week
- `duration` — Last contact call duration (seconds)
- `campaign` — Number of contacts during this campaign
- `pdays` — Days since last contact from a previous campaign
- `previous` — Number of contacts before this campaign
- `poutcome` — Outcome of the previous marketing campaign

**Economic Indicators**
- `emp.var.rate` — Employment variation rate
- `cons.price.idx` — Consumer price index
- `cons.conf.idx` — Consumer confidence index
- `euribor3m` — Euribor 3-month rate
- `nr.employed` — Number of employees (quarterly)

**Target Variable**
- `y` — Has the client subscribed to a term deposit? (`yes` / `no`)

---

## 🔍 How to Use This Project

### Step 1 — Open the Dataset
1. Download [`bank-additional-full.xlsx`](./bank-additional-full.xlsx)
2. Open in **Microsoft Excel** (recommended) or Google Sheets
3. Navigate to the **Dashboard sheet** for the visual summary

### Step 2 — Explore the Pivot Tables
- Filter by `job`, `education`, `month`, or `contact` type using the slicers
- Review subscription rates (`y = yes`) across different segments

### Step 3 — View the Dashboard Snapshot
- Open [`image.png`](./image.png) to see a high-level overview of all charts and KPIs without opening Excel

---

## 💡 Key Insights

### 1. 📞 Call Duration is the Strongest Predictor
Clients contacted for **longer call durations** were significantly more likely to subscribe. Calls exceeding 5 minutes showed a substantially higher conversion rate compared to calls under 2 minutes. This suggests that **engagement quality** matters more than contact volume.

### 2. 📅 Month of Contact Matters
Subscription rates were highest in **March, September, October, and December** — months that likely align with year-end financial planning and seasonal deposit behaviour. **May** saw the highest volume of contacts but one of the lowest conversion rates, suggesting inefficient campaign timing.

### 3. 👔 Job Type Influences Subscription Likelihood
Clients in **retired, student, and management** roles showed above-average subscription rates. **Blue-collar workers** had the lowest rates. This indicates that campaigns should be tailored or prioritised toward segments with higher financial flexibility.

### 4. 🎓 Education Level Correlates with Subscription
Clients with **university-level education** were more likely to subscribe compared to those with basic schooling. Higher education likely correlates with greater financial literacy and awareness of term deposit benefits.

### 5. 📱 Cellular Contact Outperforms Telephone
Clients contacted via **cellular phone** subscribed at a meaningfully higher rate than those contacted via traditional telephone lines. This suggests the bank should prioritise mobile outreach in future campaigns.

### 6. 📈 Previous Campaign Success Carries Over
Clients who had a **positive outcome** (`poutcome = success`) in a prior campaign were far more likely to subscribe again. Re-engaging past converters should be a high-priority strategy.

### 7. 🏦 Economic Conditions Play a Role
Lower **Euribor 3-month rates** and lower employment variation correlated with higher subscription rates — consistent with clients seeking stable, safe financial instruments like term deposits during uncertain economic periods.

---

## ✅ Recommendations

1. **Prioritise quality over volume** — Focus on fewer but longer, more meaningful calls rather than maximising contact attempts per client.

2. **Shift campaign timing** — Reduce May campaign spend and reallocate to Q3/Q4 (September–December) when conversion rates are higher.

3. **Segment by job and education** — Create targeted messaging for retirees, students, and university-educated clients who show stronger subscription intent.

4. **Re-engage previous subscribers** — Build a dedicated re-contact list for clients with a prior successful campaign outcome; they represent the highest-value re-conversion opportunity.

5. **Invest in cellular outreach** — Phase out telephone-only contact strategies and default to cellular communication as the primary channel.

6. **Monitor macroeconomic signals** — Campaign intensity should be increased during periods of low Euribor rates, when term deposits are more attractive to clients.

---
