# marketing-campaign-analysis
“EDA + Dashboard project analyzing customer behavior and campaign performance”
# 📊 Marketing Campaign Analysis

## 📌 Project Overview
This project analyzes a marketing campaign dataset to uncover insights about customer behavior, spending patterns, and campaign effectiveness.  
The workflow includes **data cleaning, feature engineering, exploratory data analysis (EDA), and dashboard creation in Power BI**.

---

## 🛠️ Tech Stack
- **Python** (Pandas, NumPy, Matplotlib, Seaborn)
- **SQL** (data import & integration)
- **Power BI / Excel** (dashboard visualization)

---

## 📂 Workflow
1. **Data Import**
   - Loaded dataset from SQL / CSV.
2. **Data Cleaning**
   - Handled missing values, corrected errors, dropped irrelevant columns.
3. **Feature Engineering**
   - Created new features:
     - `Age`
     - `Children`
     - `Total_Spend`
     - `Total_Purchases`
     - Segments: `Income_Segment`, `Age_Segment`, `Spend_Segment`, `Response_Segment`
4. **Exploratory Data Analysis (EDA)**
   - Univariate: distributions of Age, Income, Spend
   - Bivariate: Income Segment vs Response, Age Segment vs Response
   - Multivariate: Scatterplots (Income vs Spend, Age vs Recency)
5. **Campaign & Channel Analysis**
   - Campaign acceptance counts
   - Channel usage (Web, Store, Catalog, Deals)
6. **Export Cleaned Dataset**
   - Saved as `cleaned_marketing_campaign.csv`
7. **Dashboard**
   - Built interactive Power BI dashboard with KPIs, charts, slicers, and recommendations.

---

## 📊 Dashboard Highlights
- **KPIs**: Total Customers, Avg Income, Avg Spend, Response Rate
- **Segmentation**: Income, Age, Spend distributions
- **Campaign Performance**: Acceptance rates across campaigns
- **Channel Usage**: Web vs Store vs Catalog vs Deals
- **Scatterplots**: Income vs Spend, Age vs Recency
- **Recommendations**: Target premium spenders, re‑engage seniors, focus on successful campaigns (Cmp3, Cmp5), strengthen omnichannel strategy

---

## 🚀 How to Run
1. Clone the repository.
2. Run the Jupyter Notebook for data cleaning & EDA.
3. Export the cleaned dataset.
4. Load `cleaned_marketing_campaign.csv` into Power BI.
5. Explore the interactive dashboard.

---

## 📌 Conclusion
- Premium and luxury spenders respond best to campaigns.
- Seniors and low‑spend segments need re‑engagement strategies.
- Campaigns 3 & 5 were most successful.
- Web purchases dominate, but catalog/store channels remain relevant.

---
