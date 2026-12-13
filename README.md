# Swiggy Sales & Order Performance Analysis – Interactive Excel Dashboard

![Microsoft Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-green)
![Pivot Tables](https://img.shields.io/badge/Analytics-Pivot%20Tables%20%26%20Charts-blue)
![Dashboard](https://img.shields.io/badge/BI-Interactive%20Dashboard-orange)

## 1. Project Overview & Business Problem
An interactive, multi-sheet **Microsoft Excel Business Intelligence solution** analyzing **197,430+ Swiggy food delivery orders** across Indian cities and states, representing **₹53.01M in total revenue** and **5.59M customer ratings**.

The goal of this project is to transform raw restaurant order logs into an executive-ready, self-service reporting tool that uncovers revenue trends across time (monthly, weekly, daily, quarterly), geographic hotspots, dietary preferences (Veg vs. Non-Veg), and customer rating patterns.

---

## 2. Excel Architecture & Techniques Used
- **Structured Workbook Architecture (3 Connected Views):**
  1. **`Dashboard`:** Executive KPI summary, interactive slicers, and 6 dynamic visualizations.
  2. **`Analysis Sheet`:** Backend Pivot Tables, KPI calculation engine, and supporting analytical charts.
  3. **`Swiggy Data`:** Cleaned, formatted Excel Table (`Ctrl + T`) containing 197.43K order records (`Category`, `Dish Name`, `Food Type`, `Price (INR)`, `Rating`, `Rating Count`, `Order Date`, `City`, `State`, `Restaurant Name`).
- **Pivot Tables & Custom Calculations:**
  - Built multi-dimensional Pivot Tables summarizing revenue (`Sum of Price`), order volume (`Count of Dish Name`), customer satisfaction (`Average of Rating`, `Sum of Rating Count`), and **Average Order Value (`AOV = Total Sales / Total Orders`)**.
- **Interactive UX & Navigation:**
  - Configured cross-connected **Slicers** (`Months`, `Category`, `Restaurant Name`) linked simultaneously across all dashboard charts and KPI cards.
  - Added hyperlink-driven **Navigation Buttons** (`Dashboard`, `Analysis`, `Data`) for seamless switching between executive visuals, pivot calculations, and raw data.
  - Applied **Conditional Formatting** (color scales) on quarterly performance tables to highlight peak sales and order periods.

---

## 3. Key Analytical Findings
- **Overall Business Scale:** Recorded **₹53.01M in Total Sales** across **197.43K Orders**, maintaining a strong **4.34 Average Rating** and **₹268.51 Average Order Value (AOV)**.
- **Dietary Preference Split:** **Veg orders** dominated revenue with **₹34.2M (~64.5%)**, compared to **₹18.8M (~35.5%)** from **Non-Veg orders**.
- **Top Revenue Cities & States:** **Bengaluru (₹5.46M)** led city-level sales by a wide margin, followed by **Lucknow (₹3.12M)**, **Hyderabad (₹3.02M)**, **Mumbai (₹3.02M)**, and **New Delhi (₹2.83M)**, with **Karnataka** and **Uttar Pradesh** leading state-level treemap share.
- **Temporal & Day-of-Week Patterns:** Weekend demand peaked on **Saturday (₹7.78M)** and **Thursday (₹7.66M)**, while **Q2 (₹19.9M, 74.2K orders)** outperformed Q1 and Q3.

---

## 4. Dashboard & Workbook Preview

### 1. Executive Excel Dashboard
![Swiggy Excel Dashboard](swiggy_dashboard.png)

### 2. Backend Pivot Analysis Engine
![Swiggy Analysis Sheet](swiggy_analysis_sheet.png)

### 3. Cleaned Order Dataset
![Swiggy Raw Data Table](swiggy_data_sheet.png)

---

## 5. Repository Structure
```text
Swiggy-Sales-Analysis-Excel-Dashboard/
├── Swiggy_Sales_Analysis_Dashboard.xlsx   # Complete multi-sheet Excel workbook
├── swiggy_dashboard.png                   # Main executive dashboard screenshot
├── swiggy_analysis_sheet.png              # Pivot tables & KPI backend screenshot
├── swiggy_data_sheet.png                  # Structured Excel data table screenshot
└── README.md                              # Project documentation
