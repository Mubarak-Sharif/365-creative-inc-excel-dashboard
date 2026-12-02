# 📊 365 Creative Inc.  Sales Performance Dashboard (Excel)

An interactive **Excel dashboard** built for 365 Creative Inc., an Australian retail company with two chains, **Fashions Direct** and **Next Look**, to track sales and profit across chains, categories, states, and managers.

## 🎯 Purpose

The management of 365 Creative Inc. needed one interactive view to monitor chain performance over time, compare categories and states, and assess manager performance. This dashboard turns **72,295 sales records** into that view using Excel-native tools. The full project brief is in [`Project_Brief.pdf`](Project_Brief.pdf).

## 📁 Data

- **72,295 sales records** (Jan 2016 – Jul 2017) in an Excel Table, plus a separate Aug 2017 sheet (4,502 records)
- Fields: Month, Financial Year, Chain, Suburb, State, Postcode, Manager, Category, Buyer, Sales, Cost
- Coverage: **2 chains • 8 states • 97 suburbs • 21 managers • 10 categories**

## 🛠️ Tools & Techniques

- **Microsoft Excel**: data preparation and dashboard design
- **Pivot Tables & Pivot Charts**: sales and profit by chain, category, state, and manager
- **Calculated Field**: Total Profit = Sales − Cost
- **Slicers**: Financial Year, Category, and State filters
- **Sparklines**: state-wise sales trends for each chain
- **Map Chart**: profit by state
- **Chain Buttons**: switch the view between *Fashion* and *Next Look*

## ✅ Requirements Covered

| Business Requirement | Dashboard Section |
|---|---|
| Performance of chains over time | Sales Performance Over The Period (line chart) |
| Chain performance by category | Chain Performance by Category (clustered bar) |
| Chain contribution to profit, filterable by state | Profit Contribution (donut) + State slicer |
| Sales trend by state, combined and per chain | Sparklines + Fashion / Next Look buttons |
| Best-performing states by profit | States-wise Profitability (+ Map Chart) |
| Manager performance by state and chain | Manager's Performance (bar chart) |

## 🚀 Impact

- Total sales of **$54.5M** and profit of **$34.0M** (**62.5% margin**), Jan 2016 – Jul 2017.
- **Fashions Direct generates ~71%** of profit (**$24.1M**) and **Next Look ~29%** (**$10.0M**).
- **Peak months:** Fashions Direct in **Mar 2017** ($2.73M sales) and Next Look in **Sep 2016** ($1.12M sales), useful for production planning.
- **NSW, VIC, and QLD contribute ~81%** of total profit (NSW alone 36%); ACT, TAS, and NT are the smallest.
- **Mens, Shoes, and Juniors** are the top categories by sales (~20%, 16%, and 14%).
- Replaces manual reporting with one interactive dashboard to compare chains, states, and managers in seconds.

## 🖼️ Screenshot

![Dashboard](screenshots/dashboard.png)

## 📁 Repository Files

| File | Description |
|---|---|
| `365_Creative_Inc_Dashboard.xlsx` | Excel workbook: data, pivot tables, and the dashboard (Sheet5) |
| `365_Creative_Inc_Dashboard.pdf` | PDF version of the dashboard |
| `Project_Brief.pdf` | Business brief and requirements |
| `data/Raw_Sales_Data.xlsx` | Raw source data |
| `screenshots/dashboard.png` | Dashboard preview image |

## 🚀 How to Use

1. Download the Excel file and open it in **Microsoft Excel**
2. Go to the dashboard sheet (**Sheet5**)
3. Use the slicers and *Fashion / Next Look* buttons to explore the data

## 👤 Author

**Mubarak Sharif**  
Data Analyst | Power BI • SQL • Excel • Python  
🔗 [LinkedIn](https://www.linkedin.com/in/mubarak-sharif) • 💻 [GitHub](https://github.com/Mubarak-Sharif)
