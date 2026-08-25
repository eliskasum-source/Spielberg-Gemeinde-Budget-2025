# Spielberg-Gemeinde-Budget-2025

Project Overview: Spielberg Gemeinde Budget Analysis 2025

<img width="1351" height="746" alt="image" src="https://github.com/user-attachments/assets/1abc15cc-7b58-423e-bca2-3dd761ffa273" />



Description:


Developed an interactive Power BI financial dashboard to analyze and visualize municipal budget data based on the Austrian VRV (Voranschlag und Rechnungsabschluss) accounting standard. The project focuses on structuring complex municipal financial records, categorizing transactions using MVAG codes and account texts, and presenting clear insights into revenues, expenses, and overall budget execution for the municipality of Spielberg.

Key Technical Steps & Implementation:

Data Source: Public municipal budget data sourced from OffenerHaushalt.at

Data Ingestion & Preparation: Processed raw municipal financial records containing multiple relational dimensions (such as Ansatz, Konto-Grp, and Mvag hierarchies).

Data Modeling & Structuring: Built star-schema relationships within Power BI to handle text-based financial codes and numeric transaction amounts.

Handling Financial Formatting: Resolved regional data formatting constraints and currency representations to map municipal accounts correctly.

Dashboard Design & Visualization: Designed a clean, executive-level layout featuring summary KPI cards (total expenditure and transaction count) alongside detailed breakdown tables categorized by account descriptions (Konto-Text) and functional spending areas.

Technologies Used:

Power BI (Power Query, DAX, Data Modeling, Report Design)

Excel / Structured Data Sources (VRV Accounting Standard)
