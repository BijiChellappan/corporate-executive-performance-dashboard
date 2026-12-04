# Corporate Executive Performance Dashboard (Power BI)

An executive pack for a fictional multi-unit group with four business units and four regions. It shows revenue against budget, where profit is made, how costs move and how productive each unit is, plus a full profit and loss statement.

![Executive Overview page](images/01_executive_overview.jpg)

## The business question
Revenue is growing, but the group is behind budget and below its margin target. Which units and regions are responsible, and where should leadership act first?

## Dataset
This is **synthetic data**. The group (company code G100), business units, regions and cost centres are fictional. No real company, brand or person is used.
- **ERP general-ledger extracts:** 24 monthly CSV files (Dec 2024 – Nov 2026), about 35,600 journal lines: posting date, cost centre, G/L account, amount
- **Budget:** monthly budget per cost centre and account
- **Headcount:** monthly FTE per cost centre
- **Master data:** 16 cost centres (4 business units × 4 regions), 7 P&L accounts
- **Documentation:** a data dictionary and KPI definitions are included in the Excel workbook

## How it was built
- **Power Query:** the monthly GL CSVs are combined with "From Folder" and joined to the master-data workbook.
- **Data model:** a star schema. GL, Budget and Headcount facts share Calendar, Cost Centre and Account dimensions through 8 one-to-many relationships.
- **Period buttons:** 3M, 6M, 12M and 24M buttons use bookmarks with a report-level date filter, so the date slider moves too.
- **DAX:** around 20 measures. The main ones are below.

```DAX
Revenue            = CALCULATE ( SUM ( Fact_GL[AMOUNT_EUR] ), Dim_Account[PL_LINE] = "Revenue" )
Operating Profit   = [Revenue] - [COGS] - [Operating Cost]
Operating Margin % = DIVIDE ( [Operating Profit], [Revenue] )
Cost Efficiency %  = DIVIDE ( [Operating Cost], [Revenue] )
Revenue vs Budget % = DIVIDE ( [Revenue], [Budget Revenue] ) - 1
Productivity       = DIVIDE ( [Revenue], [Avg FTE] ) * DIVIDE ( 12, [Months] )

P&L Amount =
SUMX (
    VALUES ( Dim_Account[PL_LINE] ),
    IF ( Dim_Account[PL_LINE] = "Revenue", 1, -1 ) * CALCULATE ( SUM ( Fact_GL[AMOUNT_EUR] ) )
)

BPI =
100 * ( 0.40 * DIVIDE ( [Revenue], [Budget Revenue] )
      + 0.35 * MIN ( 1.5, DIVIDE ( [Operating Margin %], 0.12 ) )
      + 0.25 * MIN ( 1.5, DIVIDE ( 0.30, [Cost Efficiency %] ) ) )
```

## Pages
| Page | What it shows |
|---|---|
| Executive Overview | 7 KPIs, revenue vs budget trend, operating cost mix, operating profit by unit, actual vs budget by region |
| Units & Regions | Business unit summary table, operating margin by unit, revenue vs budget by region, margin heatmap by unit and region |
| P&L & Costs | Profit and loss statement (actual vs budget), cost efficiency trend, revenue per FTE by unit |
| About the data | Sources, data model, KPI definitions |

## Key findings (Dec 2025 – Nov 2026)
- **Growth vs plan:** revenue is **€158.0M**, up **5.3%** on the previous year but **2.4% below budget**.
- **Profitability:** operating margin is **10.4%** against a 12% target, and operating profit **€16.4M** against **€19.0M** budgeted.
- **Units:** Services (**18.5%**) and Retail (**13.1%**) beat the margin target. Distribution (**4.4%**) and Online (**7.3%**) do not.
- **Regions:** the Middle East is the only region ahead of budget (**+2.1%**). The Nordics are furthest behind (**−7.1%**).
- **Costs:** cost efficiency is **28.0%**. Staff costs make up **54%** of operating cost.

## Recommendations
1. Set unit-level margin targets so revenue growth in Online and Distribution does not dilute profit.
2. Review the Nordics plan and cost base before the next budget cycle.
3. Track cost efficiency monthly, since staff costs are the main lever.

## Files
| File | Description |
|---|---|
| `Corporate_Executive_Performance_Dashboard.pbix` | Power BI report (open with Power BI Desktop, which is free) |
| `Corporate_Executive_Performance_Dashboard.pdf` | All four pages as a PDF |
| `Corporate_Finance_Data.zip` | GL CSVs plus the master workbook with its data dictionary |
| `Corporate_Portfolio_Theme.json` | Power BI theme file |
| `images/` | Screenshots of each page |

To refresh the report on your own computer, unzip the data and update the folder path in Power Query (**Transform data → Data source settings**).

## Author
**Biji Chellappan**, Business & Data Analytics Professional
[LinkedIn](https://www.linkedin.com/in/biji-chellappan-801b0a24/) · [Portfolio](https://biji-sales-coordinator.netlify.app/)
