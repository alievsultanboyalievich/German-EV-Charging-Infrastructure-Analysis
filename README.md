# German EV Charging Infrastructure & Market Share Analysis

Detailed Python, pandas, numpy, SQL, and Power BI analysis of Germany's public electric vehicle charging network across **119,019 operational charging stations**, sourced from the Bundesnetzagentur (*Ladesäulenregister*).

![Power BI Dashboard](ev_charging_dashboard_preview.png)

## Key Findings

* **Charging Speed Breakdown:** Standard AC chargers (< 50 kW) account for **86,370 stations (72.6%)**, while Ultra-Fast HPC chargers (≥ 150 kW) reach **24,521 stations (20.6%)** outnumbering 50–149 kW DC Fast chargers (**8,128 stations, 6.8%**) by more than 3-to-1.
* **Regional Capacity Leaders:** **EnBW** leads installed charging capacity in 7 of Germany's 16 federal states, while **Tesla** leads in 4 states and regional/municipal utilities lead in 5 states.

| Charging Speed Tier | Power Threshold | Active Stations | Share of Network |
| :--- | :---: | :---: | :---: |
| **AC Standard** | < 50 kW | 86,370 | 72.6% |
| **Ultra-Fast HPC** | ≥ 150 kW | 24,521 | 20.6% |
| **DC Fast** | 50 – 149 kW | 8,128 | 6.8% |

### Top Charging Operators by Federal State

| Federal State (*Bundesland*) | #1 Operator | Segment | Active Stations | Installed Capacity (MW) |
| :--- | :--- | :--- | :---: | :---: |
| **Nordrhein-Westfalen** | EnBW | Energy Utility | 1,096 | 243.61 MW |
| **Bayern** | Tesla | Automaker | 970 | 239.27 MW |
| **Baden-Württemberg** | EnBW | Energy Utility | 1,726 | 164.98 MW |
| **Niedersachsen** | EnBW | Energy Utility | 575 | 127.79 MW |
| **Hessen** | Tesla | Automaker | 413 | 103.25 MW |
| **Rheinland-Pfalz** | EnBW | Energy Utility | 384 | 82.02 MW |
| **Hamburg** | Hamburger Energiewerke | Energy Utility | 1,250 | 63.11 MW |
| **Berlin** | Berliner Stadtwerke | Municipal & Regional | 946 | 26.88 MW |

## Data Processing & Modeling

## Methodology

1. **Data Cleaning (`Python` / `Pandas` / `NumPy`):** Parsed the semicolon-delimited `Windows-1252` registry file, converted German comma decimals and 5-digit postal codes, grouped 11,892 raw operator entries under parent brands, and categorized stations into three charging speed tiers based on nominal power (kW).
2. **Relational Modeling & Queries (`SQLite`):** Split the cleaned dataset into `dim_operators` and `fact_stations` tables, then joined both tables in SQLite using CTEs and `RANK()` window functions to identify the largest operator by installed capacity in each federal state.
3. **Dashboard & KPIs (`Power BI Desktop`):** Linked both tables in Model view (`1:*`), created DAX measures (`Total Capacity (MW)`, `Ultra-Fast HPC Share %`, `Avg Power per Station (kW)`), and built a state-level filled map with operator segment filters.
