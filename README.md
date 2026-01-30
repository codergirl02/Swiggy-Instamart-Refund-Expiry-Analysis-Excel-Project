# Swiggy-Instamart-Refund-Expiry-Analysis-Excel-Project

📌 Project Overview

This project analyzes synthetic Swiggy Instamart order data to identify refund drivers, expiry-related delivery risks, and store/category-level revenue leakage.
The analysis was performed entirely in Microsoft Excel using formulas, derived columns, pivot tables, and dashboards.

The objective is to simulate a real quick-commerce analytics use case and generate actionable business insights.

## 🎯 Business Objective

Quick-commerce platforms face refund losses due to:

Expired products

Damaged items

Melted frozen goods

Wrong deliveries

This project aims to:

Measure refund rate and refund loss

Detect expiry-related operational issues

Identify high-risk categories and stores

Quantify revenue impact

Provide data-driven recommendations

## 🗂 Dataset Description

File: swiggy_instamart_refund_analysis_100_rows.xlsx
Records: 100 orders (synthetic but realistic)

Columns Included

Order_ID

Customer_ID

City

Store_ID

Order_Date

Delivery_Date

Product_ID

Product_Name

Category

Quantity

Unit_Price

Total_Amount

Expiry_Date

Delivery_Status

Refund_Requested

Refund_Reason

Refund_Amount

Refund_Status

## 🧹 Data Preparation (Excel)
Step 1 — Data Formatting

Converted dataset into Excel Table

Verified data types:

Dates → Order / Delivery / Expiry

Numeric → Amount fields

## 🧮 Derived Columns Created
✅ Expired Flag

Identifies if delivery happened after expiry.

=IF([@Delivery_Date]>[@Expiry_Date],"Expired","Valid")

✅ Days To Expiry

Measures expiry buffer at time of delivery.

=[@Expiry_Date]-[@Delivery_Date]

✅ Expiry Risk Level

Buckets expiry risk.

=IF([@Days_To_Expiry]<0,"Expired",
IF([@Days_To_Expiry]<=1,"High Risk",
IF([@Days_To_Expiry]<=3,"Medium Risk","Low Risk")))

✅ Refund Loss

Captures financial impact.

=IF([@Refund_Requested]="Yes",[@Refund_Amount],0)

✅ Expiry Refund Flag
=IF([@Refund_Reason]="Expired Product","Yes","No")

## 📊 KPI Metrics Built

Total Orders
Refund Orders
Refund Rate %
Total Revenue
Total Refund Loss
Refund Loss %

Example formulas:

Total Orders = COUNTA(tbl_Instamart[Order_ID])
Refund Orders = COUNTIF(tbl_Instamart[Refund_Requested],"Yes")
Total Refund Loss = SUM(tbl_Instamart[Refund_Loss])

## 📈 Pivot Table Analysis
Refund by Reason

Identified top refund causes

Expired Product = highest contributor

Refund by Category

Dairy and Meat categories showed highest refund loss

Grocery & Snacks were low-risk

Expiry Risk Distribution

Orders grouped by expiry buffer

High refund concentration in expired/high-risk deliveries

Store-wise Refund Performance

Compared refund loss by Store_ID

Detected store-level expiry handling gaps

City-wise Refund Trends

Compared refund reasons across cities

Identified operational variation

## 📉 Key Findings

Majority of refund loss is driven by expiry-related deliveries

Dairy & Meat categories carry highest expiry risk

Orders delivered with ≤1 day expiry buffer show higher refund probability

Certain stores show higher refund concentration → possible inventory rotation issue

## 💡 Business Recommendations

Do not dispatch products with ≤1 day expiry

Add near-expiry alert system at store level

Apply auto-discount on near-expiry inventory

Strengthen QC checks for Dairy / Meat / Frozen

Track store-level expiry KPIs

## 🛠 Tools Used

Microsoft Excel

Excel Tables

Logical formulas

Pivot Tables

Pivot Charts

KPI metrics

Slicers & filters

## 📷 Suggested Repo Structure
swiggy-instamart-refund-analysis/
│
├── data/
│   └── swiggy_instamart_refund_analysis_100_rows.xlsx
│
├── dashboard/
│   └── excel_dashboard_screenshot.png
│
├── README.md

## 🧠 Skills Demonstrated

Data cleaning

Feature engineering

Business KPI design

Refund analytics

Expiry risk modeling

Excel pivot analytics

Operational insight generation

## 🚀 How to Use

Download Excel file

Open in Excel

Refresh Pivot Tables if needed

Use slicers to explore:

City

Category

Store

Refund reason

## 📌 Portfolio Value

This project simulates a real quick-commerce analytics scenario and demonstrates the ability to:

Translate business problems into KPIs

Engineer analytical features

Perform structured Excel analysis

Generate operational recommendations

## 🙋‍♂️ About Me

This dashboard was created by Mrunmayee Hasabnis, a data enthusiast with experience in retail IT and a strong interest in data analytics and visualization

Connect with me on (http://www.linkedin.com/in/mrunmayeeee)

