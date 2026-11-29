# 📈 Data Jobs Market, Salary & Trend Analysis (2023)

![Top Paying Jobs](assets/top_paying_jobs.png)

## 📌 Overview
An interactive Excel analysis of **24,110 data-related job postings** (April–December 2023) covering salary levels, demand by role group, and monthly hiring trends. Roles are grouped into **Core Data Roles**, **Senior Data Roles** and **Other Tech Roles** for easier comparison.

**Data:** [Data Jobs dataset by Luke Barousse](https://huggingface.co/datasets/lukebarousse/data_jobs) · **Tool:** Microsoft Excel (PivotTables, Slicers, Timeline)

## 🎯 Business Questions
1. Which data roles have the highest average annual salary?
2. How is hiring demand split across role groups?
3. How did job posting volume change by month and quarter in 2023?

## 🛠️ What I Did
* **Role grouping:** Core (Data Analyst, Data Engineer, Data Scientist), Senior (Senior versions of the three), Other (Business Analyst, ML Engineer, Software Engineer, Cloud Engineer).
* **Analysis:** PivotTables for average `salary_year_avg`, % of Grand Total and job count.
* **Interactivity:** Slicers (role group, job title, country) and a Timeline (month/quarter) that filter all tables and charts.
* **Visualization:** column charts for salary and role share, line chart with trendline for monthly volume.

## 📊 Dashboard

### Role Distribution & Slicers
![Role Distribution and Slicers](assets/job_share_by_group.png)

### 2023 Hiring Trend
![2023 Hiring Trend](assets/job_trends_2023.png)

## 🔍 Key Insights
* **Salary:** Senior Data Scientist (**$154.1k**) and Senior Data Engineer (**$146.0k**) earn the most, followed by Data Scientist ($135.8k) and Data Engineer ($130.1k). Data Analyst ($93.8k) and Business Analyst ($91.2k) are the lowest-paid among these roles.
* **Demand:** Core Data Roles make up **76.28%** of postings, led by Data Analyst (29.68%), Data Scientist (26.08%) and Data Engineer (20.51%). Senior roles are 16.39% and other roles 7.33%.
* **Trend:** Hiring peaked in **August (3,554)** and **June (3,234)**, then dropped toward **November (1,963)** and **December (2,049)**.

## 🚀 How to Use
1. Download the Excel workbook and open it in Microsoft Excel.
2. Go to the **Final** analysis sheets (`Salary_Final`, `%GT_Final`, `Count_Final`).
3. Use the slicers and timeline to filter the tables and charts.

