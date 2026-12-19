# 🛒 MavenMarket Retail Performance Dashboard (Power BI)

An end-to-end Power BI project: cleaning and shaping raw CSVs, building a star/snowflake data model, writing DAX measures, and designing an interactive executive dashboard for a multi-country grocery chain.

![Dashboard preview](dashboard_screenshots/Mavans_Market.png)

## 📌 Business Problem
MavenMarket is a grocery chain with 24 stores across the USA, Canada and Mexico. Leadership wants one place to monitor **sales, profit, margin and product returns**, compare stores and regions, and see how the current month is tracking against the previous one.

## 🧰 Tools & Skills
- **Power BI Desktop**: Power Query (M), data modeling, DAX, report design
- **DAX**: iterators (`SUMX`), time intelligence (`DATESYTD`, `DATEADD`), `CALCULATE`, `ALL`, `SEARCH`, `LEFT`, `TODAY`
- **Data modeling**: star + snowflake schema, one-to-many relationships, single-direction filters, inactive relationship (`USERELATIONSHIP`) for `stock_date`

## 🗂️ Data
Source: Maven Analytics' MavenMarket sample dataset (7 tables).

| Table | Type | Rows |
|---|---|---|
| Transactions (1997 + 1998) | Fact | 269,720 |
| Returns | Fact | 7,087 |
| Customers | Dimension | 10,281 |
| Products | Dimension | 1,560 |
| Stores | Dimension | 24 |
| Regions | Dimension (snowflake) | 109 |
| Calendar | Dimension | 730 |

## 🔧 What I Built

**1. Data prep (Power Query)**
- Imported 7 sources; combined the two yearly transaction files from a folder
- Fixed data types (IDs as whole numbers, account numbers / postal codes as text)
- Added `full_name`, `birth_year`, and calendar columns (start of week/month, day & month name, year)

**2. Data model**
- Fact tables connected only through shared lookup tables (no fact-to-fact links)
- `Stores → Regions` as a snowflake; `Transactions → Calendar` active on `transaction_date`, inactive on `stock_date`
- Hid foreign keys, set formats and geographic data categories (for map visuals)

**3. DAX**
- Calculated columns: `Weekend`, `End of Month`, `Current Age`, `Priority`, `Short_Country`, `House Number`, `Price_Tier`, `Years_Since_Remodel`
- Measures: Quantity Sold/Returned, Total Transactions/Returns, Return Rate, Revenue, Cost, Profit, Profit Margin, Unique Products, YTD Revenue, Last Month metrics, Revenue Target (+5% vs. prior month)

**4. Dashboard** – *Topline Performance* page
- Brand matrix with data bars and color scales (top 30 brands)
- 3 KPI cards (transactions, profit, returns) vs. last month
- Map + country slicer + drill-down treemap (country → state → city)
- Weekly revenue trend (1998) and revenue-vs-target gauge

## 📊 Key Numbers (validated against my own recalculation in Python)
| Metric | Value |
|---|---|
| Total revenue | **$1,764,546** |
| Total cost | $711,728 |
| Total profit | **$1,052,819** |
| Profit margin | **59.67%** |
| Units sold / returned | 833,489 / 8,289 |
| Return rate | **0.99%** |

## 💡 Insights
- **The USA drives the business**: ~67% of revenue, Mexico ~27%, Canada ~6%.
- **Pacific Northwest stores dominate**: Salem (Store 13), Tacoma (17), Seattle (15) and Portland (11) are the top revenue stores.
- **Margins are consistently high and tight**: brand-level margins sit between ~53% and ~69% (median ~59.5%), so growth is more about volume than pricing.
- **Q4 seasonality**: November and December are the strongest months in both years (Dec 1998 ≈ $120K vs. ~$95K typical month).
- **Returns are low (<1%)** but vary by brand; a few brands (e.g. King, Genteel, Dollar) run at 1.4–1.8%, worth a quality review.
- **Golden members spend the most per customer** (~$220 vs. ~$178 for Silver).
- ⚠️ **Data caveat**: 1998 revenue is ~2.1× 1997, but only **13 of 24 stores** have transactions in 1997 vs. all 24 in 1998. The jump reflects store coverage in the data, not true like-for-like growth, so year-over-year comparisons should be made on the same store set.

## 📁 Repository Contents
- `Mavens_Dashboard.pbix`: the Power BI report (data model, DAX and dashboard)
- `MavenMarket_*.csv`: the 7 source data files (Transactions 1997 & 1998, Returns, Customers, Products, Stores, Regions, Calendar)
- `dashboard.png`: screenshot of the final report
- `README.md`: project documentation

## ▶️ How to Open
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Open the `.pbix` file. If prompted, update the data source paths (*Transform data → Data source settings*) to point to the folder where you saved the CSV files.

## 🙌 Acknowledgements
Built as a guided learning project following the Maven Analytics Power BI curriculum, using their MavenMarket sample data. Report design and DAX were completed by me while studying.

## 📬 Contact
**Salmaan Nazar**, Aspiring Data Analyst

LinkedIn: [linkedin.com/in/salmaannazar](https://www.linkedin.com/in/salmaannazar/)
