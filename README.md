## US Accidents — Risk Hotspots (Portfolio Project)

I built this project to answer three simple questions:
1) Where do accidents cluster into repeatable hotspots?
2) When do accidents spike across a typical week?
3) Does temperature explain any meaningful part of the monthly pattern?


### What I built
- **Hotspot cells** using grid-based aggregation (lat/lng rounded into stable cells).
- **Time-of-week heatmap** (hour × weekday) to reveal repeatable risk windows.
- **Monthly trend view** with temperature context to avoid “counts without context”.
- **Monthly accidents vs avg temperature** to test whether temperature is a useful proxy (spoiler: it’s not the full story).

---

## Dashboard Preview

### Geo Hotspot Cells (Top hotspots)
![Geo Hotspot](reports/figures/Geo%20Hotspot.png)

### Accident Frequency by Hour × Weekday
![Accident Frequency by Hour × Weekday](reports/figures/Accident%20Frequency%20by%20Hour%20%C3%97%20Weekday.png)

### Accidents over time (monthly) + temperature context
![Accidents over time (monthly) + temperature context](reports/figures/Accidents%20over%20time%20(monthly)%20+%20temperature.png)

### Monthly Accidents vs Avg Temperature
![Monthly Accidents vs Avg Temperature](reports/figures/Monthly%20Accidents%20vs%20Avg%20Temperature.png)

---

## Quick takeaways (based on these graphs)
- Hotspots cluster around a few metro regions and major corridors, not evenly across the US.
- Weekdays dominate. The strongest banding happens during daytime and late afternoon.
- Overnight hours are consistently quieter.
- Monthly accidents climb through 2016 and peak late in the year, then drop at the end of the window (likely a mix of seasonality + coverage effects).
- Temperature shows a weak upward relationship at best, with big variance. It’s context, not an explanation.

## License

Original work in this repository is available under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE). Underlying datasets and other third-party materials remain subject to their respective terms and rights.

