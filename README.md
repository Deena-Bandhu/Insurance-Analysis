
Insurance Data Analysis Project Link: https://app.powerbi.com/links/DXBn6dG6M2?ctid=e408812f-66d9-44bc-8c97-c834ca4e5fca&pbi_source=linkShare


📊 Insurance Data Analysis Dashboard – Power BI Project

A complete Insurance Data Analysis Dashboard designed to help insurance companies understand policy performance, claim behavior, customer demographics, and feedback trends.
This dashboard uses no DAX formulas — insights are derived entirely from raw columns, visual-level aggregations, and built-in Power BI features.

🏢 Project Overview

This project analyzes an insurance dataset with the goal of:

Tracking premium, claim, and coverage amounts

Understanding customer gender distribution

Monitoring claim status progress

Identifying top policy types

Evaluating claim amounts across age groups

Viewing complete insurance records

Analyzing customer feedback using Word Cloud

The project highlights skills in:
Power BI Visualization, Data Cleaning, UI/UX Dashboard Design, Relationship Modeling, and Analytical Storytelling.

📁 Dataset Overview

Your model contains two tables:

1️⃣ InsuranceData Table

Main dataset containing all policy and claim information.

Key Columns:

PolicyNumber

CustomerID

ClaimNumber

Age

Age Group

Gender

ClaimAmount

ClaimDate

ClaimStatus

CoverageAmount

PremiumAmount

PolicyType

PolicyStartDate

PolicyEndDate

Active/Inactive

✔ Used for KPI cards, charts, and summary visuals.
✔ Contains numeric values that are aggregated using Power BI default aggregations (SUM, COUNT, etc.).

2️⃣ Sheet1 (Customer Feedback)

Contains customer reviews.

Columns:

Customer Name

Feedback

✔ Used for Word Cloud and count of feedback visuals.

🔗 Data Model
Table	Column	Table	Column	Relationship
InsuranceData	CustomerID	Sheet1	Customer Name	❌ No relationship (feedback page independent)

✔ The model is intentionally simple.
✔ Each page uses separate tables to avoid unwanted filtering.
✔ All aggregations are done using Power BI's built-in measures (Count, Sum, Average).

🧩 Report Pages & Visuals
📍 PAGE 1 – Insurance KPI Summary Dashboard

This page provides an interactive, high-level business summary.

🧮 Key KPI Cards

These values are calculated with built-in aggregation (no DAX):

Total Premium Amount → 5.97M

Total Coverage Amount → 600.33M

Total Claim Amount → 16.90M

👥 Gender Distribution

Two KPI cards:

Female – 5000

Male – 5000

📊 Number of Claims by Claim Status

Bar chart using COUNT of ClaimStatus:

Rejected

Settled

Pending

📊 Premium Amount by Policy Type

SUM(PremiumAmount) for:

Travel

Health

Auto

Life

Home

🥧 Active vs Inactive Policies

Donut chart using:

COUNT of Active

COUNT of Inactive

📈 Claim Amount by Age Group

Line / area chart showing:

Adult

Elder

Young Adult

📋 Claims Summary Table

Matrix showing:

Pending

Rejected

Settled

Total
Grouped by Policy Type.

🔍 Interactive Slicers

Policy Number

Claim Number

Customer ID

These filter the entire page.

📍 PAGE 2 – Insurance Data Table

A full dataset explorer page.

Contains one large table visual with:

PolicyNumber

CustomerID

ClaimNumber

Age

Gender

Coverage Amount

Premium Amount

Claim Status

Claim Date

Policy Type

Policy Start/End Date

Age Group

Claim Amount

✔ No measures used.
✔ Fully depends on raw columns from the dataset.

📍 PAGE 3 – Customer Feedback Analysis
☁ Customer Feedback Word Cloud

Based on the Feedback column.

Frequently appearing words include:

“Service”

“Very”

“Policy”

“Satisfied”

“Process”

“Experience”

📊 Feedback Count by Customer Name

Horizontal bar chart visual showing:

COUNT of Feedback per customer

Helps identify feedback frequency patterns.

🛠️ Tools & Technologies Used

Power BI Desktop

Word Cloud Custom Visual

Page Navigation & Slicers

Power Query (basic cleaning)

Default Aggregations (SUM, COUNT, etc.)

Dark-Themed Dashboard UI

📚 Key Insights

Gender distribution is perfectly balanced (50% male, 50% female).

Travel insurance generates highest premium value.

Claim status analysis shows many rejected claims.

Elder age group has significantly higher claim amounts.

A large portion of policies remain inactive.

Feedback analysis shows strong emphasis on service quality, policy process, and customer experience.
