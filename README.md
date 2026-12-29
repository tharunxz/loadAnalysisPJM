# Home batteries and data center capacity near O'Hare

Datacenter projects want to connect in the ComEd (PJM) territory faster than the grid can support it. We explore if discharging home batteries in the region during peak can create opportunities for adding large load(s). We use public data to estimate how much new datacenter load ComEd's Elmhurst substation can take during peak, and whether there is an opportunity for home batteries to help free up capacity. 

Report: Can home batteries free grid capacity for data centers near O’hare_.pdf

## Files
1. `comed.ipynb`: ComEd 2025 hourly load. Peak hour, worst days, load factor.
2. `map.ipynb`: OpenStreetMap substations and lines around the
   Franklin Park / Northlake data centers. Builds `map.html`. PJM load forecast.
3. `chokepointAnalysis.ipynb`: Elmhurst headroom (low/high case) and a
   battery test on June 23, 2025 (ComEd's peak day).

## Data
- `comed_2025.csv`: PJM Data Miner, hourly metered load, ComEd zone, 2025
- `comed_forecast.csv`: PJM 2026 Load Forecast Report, ComEd summer peak
- `data_centers.csv`: public data center trackers
- Substations and lines: OpenStreetMap, pulled with osmnx
- Homes: 2020 Census housing units within 2 km of Elmhurst

## Run it
`pip install pandas matplotlib osmnx geopandas folium jupyter`
Run the notebooks in order. Python 3.14.

## Limits
Transformer ratings, real substation load and pass-through aren't public, so the numbers are estimates. See the report for assumptions.
