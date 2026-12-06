# UK House Price Paid Dashboard (Excel)

An interactive **Excel** dashboard analysing HM Land Registry Price Paid data: 79,949 residential property transactions worth £33.7B. It uses PivotTables, pivot charts and slicers, with median prices calculated by array formulas.
<img width="1000" height="492" alt="proj_4" src="https://github.com/user-attachments/assets/cf7ceb74-2e9f-4f3e-9c0d-fec647502499" />


## Business questions

1. What does a typical UK property transaction cost, and how does the median differ from the mean?
2. How much higher are prices in London than in the rest of the country?
3. Which price bands and property types make up most of the market?
4. How do freehold/leasehold and new build/existing properties compare?
5. Can the long-run price trend be trusted?

## Key findings

- **Median is £280K, mean is £421.6K.** A few very large sales pull the mean up (116 transactions are £10M or more), so the median is the better "typical price".
- **London is a different market:** median £490K against £260K elsewhere. London is 11.3% of transactions but 24.3% of total value.
- **Mid-market dominates:** £100K–£499K sales are 75.2% of transactions.
- **Terraced and semi-detached homes are 53.2% of sales**, the largest share of the market.
- **Freehold is 76.1% of transactions.**
- **New builds are a small niche:** 7.4% of sales, with a median of £328K against £275K for existing homes.
- **Surrey has the highest county median (£495K)**, followed by Greater London (£490K), Hertfordshire (£445K) and Buckinghamshire (£435K).
- **The trend chart needs caution:** 94.9% of records are from 2025–26. Earlier years hold only 19–468 sales each, and a few large portfolio sales distort the yearly averages (mean in 2014 £1.51M vs median £230K; 2017 £1.39M vs £314K; 2023 £1.33M vs £307K). The trend is indicative only.

## Dashboard contents

| Item | What it shows |
|---|---|
| KPI cards | Total value, number of transactions, average price, median price |
| Top 10 counties by median price | Highest typical prices by county (median, not average, so outliers do not distort it) |
| Transactions by property type | Detached, semi-detached, terraced, flat, other |
| Freehold vs leasehold over time | Tenure split across years |
| New build vs existing | Share of transactions |
| Average price trend over time | Kept with a data-coverage insight (see above) |
| Price band view | Share of transactions by price band |
| Slicers | Filter the pivot charts by dimensions such as property type and tenure |

Median values for the top 10 counties are calculated with `MEDIAN(IF(County = ..., Price))` array formulas in a helper table, because PivotTables cannot calculate a median directly. That chart is therefore not filtered by the slicers.

## Data cleaning

| Step | Detail |
|---|---|
| Removed deleted records | 1,248 rows with status "D" (deleted by the Land Registry, £1.64B) were removed, leaving 79,949 |
| Fixed spelling | "Leashold" corrected to "Leasehold" |
| Checked dashboard text | Card values and insight text updated to match the cleaned data |
| Outlier check | 116 transactions of £10M or more kept and flagged; this is why the median is used |
| Additional price paid | 20.5% of rows are category B (additional price paid, which includes portfolio and non-standard sales), so they were kept and noted |

## Dataset

- **HM Land Registry Price Paid Data**: https://www.gov.uk/government/statistical-data-sets/price-paid-data-downloads
- Contains HM Land Registry data © Crown copyright and database right. Licensed under the Open Government Licence v3.0.
- Analysed: 79,949 transactions after cleaning. Prices are in GBP.

**Data notes**

- The file covers mostly 2025–26, so this is a snapshot of recent sales, not a full historical series.
- Price Paid data records the sale price only. It does not include property size, bedrooms or condition, so price differences are not like-for-like.
- Averages are affected by large portfolio sales; medians are shown wherever "typical" prices matter.

## Repository contents

| File | Description |
|---|---|
| `UK_House_Price_Paid_Dashboard_final.xlsx` | Excel workbook: cleaned data, pivot sheet and dashboard |
| `dashboard_screenshot.png` | Dashboard preview |
| `README.md` | Project overview |

## How to use

1. Download the workbook and open it in Excel (desktop version, for slicers and pivot charts).
2. Go to the Dashboard sheet and use the slicers to filter.
3. The `pivot` sheet holds the PivotTables and the median helper table.

## Author

**Nikita Naik** · [LinkedIn](https://www.linkedin.com/in/nikita-naik-bab62a1b9/) · [GitHub](https://github.com/Nikita-p-naik)
