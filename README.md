# UPI Failure Priority Dashboard

**Question:** which banks should a payments company prioritise to reduce failed UPI transactions, and what should it do for each?

**Tools:** Power BI, DAX, Power Query · **Data:** NPCI, top 50 remitter banks, January 2022 to November 2026

## Dashboard

### 1. Overview: how failures are trending
![Overview](images/upi_page-0001.jpg)

### 2. Bank diagnosis: who is failing, and why
![Bank diagnosis](images/upi_page-0002.jpg)

### 3. Action plan: what to do for each bank
![Action plan](images/upi_page-0003.jpg)

## Key findings

| Year | Volume (bn) | Technical decline | Business decline |
|---|---|---|---|
| 2022 | 79.0 | 1.45% | 6.71% |
| 2023 | 122.4 | 1.01% | 5.15% |
| 2024 | 178.8 | 0.59% | 6.23% |
| 2025 | 239.1 | 0.40% | 7.76% |
| 2026 (Jan–Nov) | 277.0 | 0.28% | 10.27% |

- **Systems got more reliable.** The technical decline (TD) rate fell from 1.45% to 0.28% while volume grew about 3x between 2022 and 2025.
- **Business declines are now the bigger problem.** The business decline (BD) rate rose from a low of 5.15% in 2023 to 10.27% in 2026, and made up about 97% of 2026 failures.
- **The technical opportunity is concentrated.** Five banks hold about 73% (24.0 of 32.7 Mn a month) of the recoverable technical failures.
- **State Bank of India comes first.** It accounts for 14.75 Mn a month, about 45% of the total, and its TD rate worsened by 0.23 points.

## Decisions

Based on June to November 2026. 35 of the 50 banks need action.

| Action | Banks | Start with |
|---|---|---|
| Fix systems and user flow | 15 | Central Bank of India, Punjab National Bank |
| Escalate system reliability | 10 | State Bank of India, Baroda U.P. Bank |
| Improve PIN, balance and limit messages | 10 | Airtel Payments Bank, Union Bank of India |
| Monitor | 15 | No action now |

## Method
- **TD %** = technical failures ÷ total volume. **BD %** = business failures ÷ total volume.
- **Recoverable** is a scenario: the failures avoided each month if an above-median bank reached the median TD rate (0.248%). It is not a forecast.

## Limitations
- The data is aggregated by bank and month, so it does not show the reason for each failure.
- Some entries report zero declines, which may reflect missing reporting and can affect the median.

## Repository structure
```
├── README.md
├── data/          upi_clean.csv, upi_bank_summary.csv
├── powerbi/       upi.pbip, upi.Report/, upi.SemanticModel/
├── images/        dashboard screenshots
└── docs/          upi_powerbi_build_guide.md
```
## Data source
Data comes from the National Payments Corporation of India (NPCI): [UPI Ecosystem Statistics](https://www.npci.org.in/what-we-do/upi/upi-ecosystem-statistics), top 50 remitter banks. Older months are in the [archives](https://www.npci.org.in/what-we-do/upi/upi-ecosystem-statistics/archives).
 
| File | One row per | Main columns |
|---|---|---|
| [`upi_clean.csv`](data/upi_clean.csv) | bank and month | `month_date`, `bank_name`, `bank_type`, `total_volume_mn`, `approved_mn`, `td_failed_mn`, `bd_failed_mn`, `debit_reversal_mn`, `period` |
| [`upi_bank_summary.csv`](data/upi_bank_summary.csv) | bank, June to November 2026 | `td_rate`, `bd_rate`, `td_change_pp`, `recoverable_mn_per_month`, `action` |
 
Columns ending in `_mn` are in millions. `td_rate` and `bd_rate` are percentages (0.5 means 0.5%).

## How to open
1. Open `powerbi/upi.pbip` in Power BI Desktop.
2. Point both queries to the CSV files in `data/` (Transform data → Data source settings → Change source).
3. Refresh.

---

**About me:** I'm Bhavin Prajapati, a B.Tech AI & Data Science student at K. J. Somaiya Institute of Technology who enjoys turning data into clear decisions. [LinkedIn](https://linkedin.com/in/bhavin-prajapati-8b3b5a351) · [GitHub](https://github.com/0-Bhavin)
