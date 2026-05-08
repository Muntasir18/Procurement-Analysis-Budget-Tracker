# Corporate Procurement & Budget Tracker (Excel to Power BI) 💰

---
## 🖼 Dashboard Preview
<img width="3246" height="1819" alt="Capture d’écran 2026-05-08 à 18 26 35" src="https://github.com/user-attachments/assets/7792e412-1992-4905-a036-7514b0fcbff4" />


## 📌 Project Overview
This project is based on a real-world use case from my previous professional experience. Originally, procurement data was manually entered into a shared Excel file by multiple team members, leading to inconsistencies and tracking difficulties.

I developed an automated **Power BI Dashboard** to monitor purchasing trends, supplier distribution, and, most importantly, **remaining budget per funding source** (Financement).

> **Note on Data Privacy:** To comply with NDAs and data protection policies, all sensitive information—including specific vendor names, buyer identities, and financial amounts—has been completely anonymized or modified.

## ⚙️ The Data Pipeline
1. **Data Collection (Excel):** Raw data included order dates, vendors, buyers, and complex funding codes (e.g., `CFR.TOUTE.DEP.3`).
2. **Data Cleaning (Power Query/Python):** - Standardized date formats and currency consistency (EUR).
   - Cleaned funding categories to allow for accurate aggregation.
   - Handled negative values (returns/credits) and missing identifiers.
3. **Data Modeling:** Created a star schema to link purchase facts with time and funding dimensions.

## 📊 Dashboard Features & KPIs
- **Total Spend Overview:** Real-time visibility of total expenses vs. budget.
- **Funding Analysis:** Deep dive into spending per budget line (Financement) to prevent overspending.
- **Buyer & Vendor Performance:** Identifying key spenders and most-used suppliers to optimize procurement.
- **Time Intelligence:** Monthly and yearly trends to identify seasonal peaks in purchasing.

## 💻 Technical Highlights
- **DAX Measures:** Calculated Year-to-Date (YTD) spending and remaining budget percentages.
- **Data Governance:** Implementation of a cleaner data entry logic to improve future data quality.
- **Visualization:** Used interactive slicers for "Type" (Local/External), "Buyer", and "Funding Source".

## 📂 Project Resources
- **Power BI File:** [Scientific_team_Purchase](https://drive.google.com/drive/folders/1KC2RXNTrlfxmg7NW8Di9oEgyw3eKKZJq?usp=sharing)
