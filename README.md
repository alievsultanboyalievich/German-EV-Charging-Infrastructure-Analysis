# German EV Charging Infrastructure & Market Share Analysis

Detailed Python, pandas, numpy, SQL, and Power BI analysis of Germany's public electric vehicle charging network across **119,019 operational charging stations**, sourced from the Bundesnetzagentur (*Ladesäulenregister*).

![Power BI Dashboard](ev_charging_dashboard_preview.png)

## Key Findings

## Key Findings

Across **119,019 active public charging stations** in Germany (roughly **9,460 MW** of installed capacity and **79.5 kW** average power per station):

- **AC chargers still dominate by count, while ultra-fast stations outnumber older DC fast chargers 3-to-1:** Standard AC stations (< 50 kW) make up **72.6%** of the network (86,370 stations). Ultra-fast HPC chargers (≥ 150 kW) account for **20.6%** (24,521 stations), compared to **6.8%** (8,128 stations) for 50–149 kW DC fast chargers.
- **EnBW and Tesla lead installed capacity across 11 of 16 federal states:** EnBW holds the largest capacity share in **7 states**, led by North Rhine-Westphalia (**243.61 MW** across 1,096 stations) and Baden-Württemberg (**164.98 MW** across 1,726 stations). Tesla ranks first in **4 states**, led by Bavaria (**239.27 MW** across 970 stations) and Hesse (**103.25 MW** across 413 stations).
- **Regional and municipal utilities lead in city-states and parts of eastern Germany:** Local and regional providers hold the top capacity rank in the remaining **5 states**, including Hamburger Energiewerke in Hamburg (**63.11 MW**), TEAG Mobil in Thuringia (**49.14 MW**), and Berliner Stadtwerke in Berlin (**26.88 MW**).

| Charging Speed Tier | Power Threshold | Active Stations | Network Share |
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
| **Brandenburg** | Tesla | Automaker | 757 | 53.74 MW |
| **Sachsen** | EnBW | Energy Utility | 209 | 49.31 MW |
| **Thüringen** | TEAG Mobil GmbH | Municipal & Regional | 416 | 49.14 MW |
| **Schleswig-Holstein** | Tesla | Automaker | 167 | 40.35 MW |
| **Sachsen-Anhalt** | EnBW | Energy Utility | 127 | 28.08 MW |
| **Berlin** | Berliner Stadtwerke | Municipal & Regional | 946 | 26.88 MW |
| **Mecklenburg-Vorpommern** | Vattenfall Smarter Living | Municipal & Regional | 120 | 24.56 MW |
| **Saarland** | EnBW | Energy Utility | 66 | 13.63 MW |
| **Bremen** | EWE Go | Energy Utility | 64 | 6.42 MW |

## Data Processing & Modeling

## Methodology

1. **Data Cleaning (`Python` / `Pandas` / `NumPy`):** Parsed the semicolon-delimited `Windows-1252` registry file, converted German comma decimals and 5-digit postal codes, grouped 11,892 raw operator entries under parent brands, and categorized stations into three charging speed tiers based on nominal power (kW).
2. **Relational Modeling & Queries (`SQLite`):** Split the cleaned dataset into `dim_operators` and `fact_stations` tables, then joined both tables in SQLite using CTEs and `RANK()` window functions to identify the largest operator by installed capacity in each federal state.
3. **Dashboard & KPIs (`Power BI Desktop`):** Linked both tables in Model view (`1:*`), created DAX measures (`Total Capacity (MW)`, `Ultra-Fast HPC Share %`, `Avg Power per Station (kW)`), and built a state-level filled map with operator segment filters.
