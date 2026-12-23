# DSE Stock Dashboard (2023 vs 2026)

Industrial Attachment task (**22–23 December 2026**) at **Brain Machine AI** analyzing Dhaka Stock Exchange (DSE) adjusted stock data for 5 companies: **ABBANK**, **ACI**, **BATBC**, **GP**, and **SQURPHARMA**.

- **Student:** Minhajur Rahaman (ID: 230240087)
- **Tools:** Power BI Desktop (`.pbix`), DAX, CSV datasets
- **Note on Format:** Due to pre-2013 Excel limitations on my local setup, the final Star Schema model, DAX measures, and interactive dashboard were completed and verified in Power BI (`Minhajur_Rahaman_230240087_Stock.pbix`) rather than `.xlsx`.

## Data Model (Star Schema)

- **Fact Table:** `tblStocks` (merged 2023–2026 adjusted stock data)
- **Dimension Tables:** `tblCompanies` (`Symbol`, `Company_Type`) and `tblCalendar` (`Date`, `Month`, `Month No`, `Quarter`, `Year`)
- **Relationships:** Single-directional one-to-many (`1` → `*`) from `tblCompanies` and `tblCalendar` to `tblStocks`

## DAX Measures & Verified Values

| Measure | Verified Value |
| :--- | ---: |
| `Avg Close` | `228.63` |
| `Avg Close 2023` | `258.74` |
| `Avg Close 2026` | `175.54` |
| `Highest High` | `518.7` |
| `Lowest Low` | `4` |
| `Total Trades` | `341424` |
| `Total Volume` | `116393090` |

## Repository Contents

- `Minhajur_Rahaman_230240087_Stock.pbix` — Finalized Power BI report, model, and saved DAX query
- `Stock_Merged_2023_2026.csv` — Combined 2023 and 2026 adjusted stock dataset
- `Stocks_5_Clean.csv` — Filtered & cleaned dataset for the 5 selected companies
- `Companies_Lookup.csv` — Company lookup table (`Symbol`, `Company_Type`)
- `report_view-ss.png` — Dashboard Report View capture
- `model_view_ss.png` — Star Schema Model View capture
- `dax_measure_ss.png` — DAX query (`EVALUATE ROW(...)`) and results capture
