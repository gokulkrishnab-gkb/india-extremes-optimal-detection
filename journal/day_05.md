# Day 5: Mapping the average extreme days per season

Date done: 

## What I did today
- Mapped the average number of extreme days per season for every land cell.
- Set the units on the plotted variables explicitly, so the colour bars are labelled correctly.
- Compared the map with the number of wet days per season.

## What I got to know (domain knowledge, in simple words)

### 1. What the map shows
For each land cell, the average over the 20 seasons of the number of days above its wet-day 95th percentile. The unit is **days per season**.

### 2. Units on derived variables
When I compute a new variable from `rain`, xarray can carry over the old label "Rainfall [mm/day]" even though the new quantity is a count of days. The plot then shows a wrong colour bar label. The fix is to set the label myself before plotting:
`da.attrs = {"long_name": "Extreme days per season", "units": "days"}`.
Checking that labels and units match the quantity is a basic standard in climate analysis.

### 3. The key lesson: this map is mostly a map of how often it rains
By definition, a cell's threshold is the 95th percentile of its **wet days**. So about 5% of that cell's wet days are extreme, in every cell. That gives

extreme days per season ≈ 0.05 × wet days per season.

The map of extreme days is therefore almost the same map as the number of wet days, scaled down by a factor of about 20. It does **not** show where the rainfall is most intense. Intensity lives in the threshold map from Day 2.

### 4. Why this matters for the project
A fixed percentile rule counts extremes in a way that mixes up frequency (how often it rains) with intensity (how hard). Changes in the count over time can come from either. A definition that looks at impact, duration and spatial extent is meant to do better than this, and this is the weakness the project tries to address.

## Code implemented

Cell 5.1: map of extreme days per season, next to wet days per season. It needs `per_season`, `mean_per_season` and `n_wet`.

```python
n_seasons = per_season.sizes["year"]                                   # 20

mean_per_season.attrs = {"long_name": "Extreme days per season", "units": "days"}
wet_per_season = n_wet / n_seasons                                     # wet days per season, per cell
wet_per_season.attrs = {"long_name": "Wet days per season", "units": "days"}

fig, ax = plt.subplots(1, 2, figsize=(12, 4.5))
mean_per_season.plot(ax=ax[0], cmap="magma_r", vmin=0)
ax[0].set_title("Extreme days per season (wet-day 95th percentile)")
wet_per_season.plot(ax=ax[1], cmap="Blues", vmin=0)
ax[1].set_title("Wet days per season (rain >= 1 mm)")
plt.tight_layout()
fig.savefig("../figures/extreme_days_vs_wet_days.png", dpi=150, bbox_inches="tight")
plt.show()

print("correlation across land cells:", round(float(xr.corr(mean_per_season, n_wet)), 3))
```

My prediction before running:
- the two maps have the same pattern: high on the west coast and in the Northeast, low in the northwest
- the colour bars are labelled "days"
- the correlation is very close to 1 (about 0.99)

Output I got:

```
correlation across land cells: 1.0
```

What I saw in the maps:

Both maps show the same pattern. Highest on the Western Ghats, in the Northeast and along the Himalayan foothills (about 4 to 5.7 extreme days and 80 to 113 wet days per season); lowest in the northwest (Rajasthan, Gujarat) and the far north (about 0.5 to 1.5 extreme days). The colour bars are labelled in days.

What I learned from the output:

The correlation across land cells is 1.0. This is built in, not discovered: each cell's threshold is the 95th percentile of its own wet days, so about 5% of its wet days are extreme, and extreme days per season ≈ 0.05 × wet days per season. The map of extreme days therefore shows how often it rains, not how intense the rain is (intensity is in the Day 2 threshold map). A fixed percentile rule mixes frequency with intensity.

## Confusions and questions to ask
-

## Tomorrow (Day 6)
A simple trend in the number of extreme days over the 20 seasons, and why to be cautious about it.