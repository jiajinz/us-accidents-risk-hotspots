# US Accidents Risk Hotspots (2016–2023)

Interactive, map-first exploration of US traffic accidents to identify **risk hotspots** and understand how **time + conditions** relate to accident severity.

## What this repo contains
- **Interactive visualizations** (Plotly) for hotspots, time patterns, and severity breakdowns
- A reproducible pipeline: raw → cleaned → processed features
- Notebook-first workflow, with reusable functions in `src/`

## Key questions
1. Where are the most consistent accident hotspots?
2. How do hotspots change by **time of day**, **day of week**, and **season**?
3. Which conditions (e.g., visibility / weather / light) align with higher severity?

## Dashboard Preview

### Geo Hotspot Map
![Geo Hotspot](reports/figures/Geo%20Hotspot.png)

### Accident Frequency by Hour × Weekday
![Hour x Weekday Heatmap](reports/figures/Accident%20Frequency%20by%20Hour%20×%20Weekday.png)

### Accidents over time (monthly) + temperature
![Monthly accidents and temperature](reports/figures/Accidents%20over%20time%20(monthly)%20+%20temperature.png)

### Monthly Accidents vs Avg Temperature
![Monthly accidents vs avg temp](reports/figures/Monthly%20Accidents%20vs%20Avg%20Temperature.png)
