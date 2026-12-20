# Ideas parked for later

This file holds ideas that are not part of the current plan. Nothing here is a commitment. Review at Milestone 3 (Tue 2 Feb 2027), once the baseline and the NDVI link are solid.

## What "physics-guided" means here

In climate ML, "physics-informed" covers very different things. The realistic, beginner-friendly versions are:

1. a **physical constraint** (for example, rainfall cannot be negative, mass is conserved),
2. a **simple physical model plus a data-driven correction** (a hybrid model),
3. a **physically meaningful input variable** (for example, temperature as a covariate).

Large physics-informed neural networks for forecasting are a crowded, heavy area and not a first project.

## Ideas

| # | Idea | Physics hook | Data it needs | Effort | Link to current project |
|---|---|---|---|---|---|
| 1 | Do optimised extreme-event thresholds scale with temperature? | Clausius-Clapeyron: warmer air holds about 7% more moisture per degree, so extreme rain should intensify | IMD rainfall, ERA5 temperature | Medium | Direct extension of the optimisation |
| 2 | Extreme-value statistics with physical drivers | Parameters of the extreme-value distribution depend on ENSO, Indian Ocean Dipole, temperature | IMD rainfall, climate index series | Medium | Alternative to the percentile baseline |
| 3 | Hybrid model of rain to vegetation response | A simple soil-water "bucket" turns rain into soil moisture; ML learns what the bucket misses when predicting NDVI | IMD rainfall, MODIS NDVI (already planned), optionally soil moisture | Medium to high | Natural upgrade of the impact step (Milestone 2) |
| 4 | Rainfall bias correction with constraints | Non-negativity, mass balance | IMERG (satellite) vs IMD (gauges) | Medium | Uses a second rainfall source for cross-checking the suspicious IMD values |
| 5 | Physics-informed neural network for monsoon forecasting or flood routing | Governing equations as a loss term | Reanalysis, gauges | High | Not recommended now |

## Notes

- **Where the hook fits the current project.** Idea 3 can replace the plain "rainfall window vs NDVI anomaly" comparison with a physically motivated one. Idea 1 can become a late section of the paper ("does the optimal definition change with temperature?"). Both are optional.
- **Rule for adding any of these.** First finish the baseline plus the NDVI comparison (Milestone 2). Add an idea only if the first look at the data (Day 16 gate) shows a usable signal.
- **For outreach.** After M3, a line like "I plan to extend this with a physics-guided component (for example, a bucket model of the rain-to-vegetation response)" is concrete and honest, if the plan still stands.

## To check before relying on any idea

- Search the literature for each idea (the way we did for the main project) and record what exists.
- Confirm the data needed is available at the right resolution.