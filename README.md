# Crime Data Analysis

Where and when does crime concentrate? This exploratory analysis of crime incident data looks for the patterns that matter for urban safety: frequency over time, location distribution, and the areas at highest risk.

## What the analysis covers

- Crime frequency trends over time — when incidents peak
- Location distribution — which areas carry the highest incident density
- Time-related patterns (hour/day) that point to prevention windows
- Correlation structure between incident attributes (heatmap) and category breakdowns

## Data & tools

- **Tools:** Python, pandas, NumPy, matplotlib, seaborn
- **Data:** Los Angeles crime incidents, 2020–present (City of Los Angeles open data). Download `Crime_Data_from_2020_to_Present.csv` and place it at `data/Crime_Data_from_2020_to_Present.csv` before running.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook "Crime-Data Project.ipynb"
```

## Why it matters

Hotspot and time-pattern analysis is the evidence base for patrol planning and prevention: it separates persistent risk areas from random noise, so resources go where incidents actually cluster.
