# 📊 Marketing Campaign Analysis & Business Insights Report

## 📌 Project Overview

As part of my Data Analyst Internship at **SkillCraft Technology**, this project focuses on performing Exploratory Data Analysis (EDA) on a marketing campaign dataset to uncover actionable business insights.

The primary objective is to understand customer behavior, evaluate campaign effectiveness, and provide data-driven recommendations to improve marketing performance.

---

## 🛠️ Tools & Technologies Used

* **Python**
* **Pandas** – Data Cleaning & Transformation
* **Matplotlib** – Data Visualization
* **Jupyter Notebook** – Analysis & Reporting

---

## 📂 Dataset Description

The dataset contains customer-level information related to marketing campaigns, including:

* Demographics (Age, Income, Marital Status, Education)
* Purchase behavior (Web, Catalog, Store)
* Product spending categories
* Campaign responses (Accepted Campaigns, Final Response)
* Customer engagement metrics

---

## 🎯 Objectives

* Perform **data cleaning and preprocessing**
* Conduct **exploratory data analysis (EDA)**
* Build a **funnel analysis** to identify drop-offs
* Identify key factors influencing campaign success
* Provide **business recommendations** to improve ROI

---

## 🧹 Data Cleaning & Preparation

* Handled missing values in **Income** using median imputation
* Converted **Dt_Customer** to datetime format
* Removed unrealistic values in **Year_Birth**
* Created derived features:

  * Age
  * Age Group
  * Income Group
  * Total Spend
  * Total Purchases
  * Accepted Campaigns
* Standardized categorical variables

---

## 📊 Exploratory Data Analysis

### 🔹 Funnel Analysis

* Total Customers → Purchasers → Campaign Acceptance → Final Response
* Identified significant drop-offs in customer conversion

---

### 🔹 Key Visualizations

* Response Rate by Income Group
* Response Rate by Age Group
* Response Rate by Education
* Purchase Behavior by Channel
* Average Spending by Response
* Channel-wise Purchase Distribution

---

## 🔍 Key Insights

* High-income customers show stronger campaign response
* Customers with higher spending are more likely to respond
* Web and Catalog channels show stronger engagement than Store purchases
* Previous campaign responders are more likely to convert again
* Significant drop exists in the marketing funnel, indicating inefficiencies

---

## 💡 Business Recommendations

* Focus on **high-income and high-value customers**
* Prioritize **digital channels (Web & Catalog)**
* Improve **targeted marketing strategies** using segmentation
* Retarget customers who responded to previous campaigns
* Optimize conversion funnel with personalized campaigns

---

## 📁 Project Structure

```
task-04-marketing-analysis/
│
├── data/
│   ├── marketing_campaign.csv
│   └── marketing_campaign_cleaned.csv
│
├── notebook/
│   └── marketing_campaign_analysis.ipynb
│
├── report/
│   └── Marketing_Campaign_Business_Insights_Report.pdf
│
├── README.md
└── requirements.txt
```

---

## 📸 Output

* Cleaned dataset
* Jupyter Notebook with EDA
* Business Insights Report (PDF)

---

## 🚀 Outcome

This project demonstrates:

* Strong data cleaning and transformation skills
* Ability to extract meaningful insights from data
* Understanding of business-driven analytics
* Capability to translate data into actionable recommendations

---

## 👨‍💻 Author

**Mohammed Aatif.D**