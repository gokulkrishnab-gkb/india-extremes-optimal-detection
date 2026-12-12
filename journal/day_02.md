# Day 2: Tue 15 Dec 2026: The 95th percentile threshold, all days vs wet days

## What I did today
- Computed the 95th percentile of JJAS rainfall for every land cell, in two versions: all days, and wet days only.
- Plotted both as maps, plus a map of their difference, and saved the figure.

## What I got to know (domain knowledge, in simple words)

### 1. What the code does to one cell
For one cell, take its daily rainfall values over the 20 monsoons, sort them from smallest to largest, and read off the value 95% of the way up. That value is the **threshold** for that cell, in mm/day. Any day above it is "extreme" for that cell.

| Version | Values sorted | Days above the threshold |
|---|---|---|
| All days | all 2,440 JJAS days | about 122 (5% of 2,440) |
| Wet days only | only the wet days (rain of 1 mm or more), about 1,094 in the median cell | about 55 (5% of the wet days), which is about 2.2% of all days |

### 2. The threshold is per cell
Each cell gets its own number. A threshold of 80 mm/day in a very wet place and 25 mm/day in a dry one both mean "unusually heavy rain *for that place*". So the map shows where it takes a lot of rain to count as extreme.

### 3. Why the wet-day threshold is always higher
Removing the dry days removes the smallest values from the sorted list. Everything that remains moves up in rank, so the 95% point lands on a larger value. The difference (wet minus all) therefore can never be negative. It is largest where there are many dry days (my prediction: Rajasthan and Gujarat), because there the zeros pull the all-days threshold down the most.

### 4. Why I am comparing the two
They give different answers to "what is extreme?", and nothing in the data says which is right. This is the motive of the whole project: a definition that is a convention should be tested, not assumed.

### 5. Warnings
- The 10 land cells with fewer than 200 wet days have noisy wet-day thresholds, and the cell with 0 wet days has none (it shows blank).
- Ocean cells are NaN. Numpy may print a warning about "All-NaN slice". It is harmless here.
- The colour scale is capped at the 99th percentile across cells, so a few extreme cells do not wash out the map.

## Code implemented

Cell 2.1: percentile maps. It needs `jjas` from Day 1.

```python
p95_all = jjas.quantile(0.95, dim="time")        # all 2,440 days per cell

wet = jjas.where(jjas >= 1.0)                    # dry days become NaN, so quantile ignores them
p95_wet = wet.quantile(0.95, dim="time")         # wet days only

diff = p95_wet - p95_all                         # never negative, by construction
vmax = float(p95_wet.quantile(0.99))             # shared colour scale, capped so a few cells don't dominate

fig, ax = plt.subplots(1, 3, figsize=(17, 4.5))
p95_all.plot(ax=ax[0], cmap="viridis", vmin=0, vmax=vmax, cbar_kwargs={"label": "mm/day"})
ax[0].set_title("95th percentile, all JJAS days")
p95_wet.plot(ax=ax[1], cmap="viridis", vmin=0, vmax=vmax, cbar_kwargs={"label": "mm/day"})
ax[1].set_title("95th percentile, wet days only (>= 1 mm)")
diff.plot(ax=ax[2], cmap="magma_r", cbar_kwargs={"label": "mm/day"})
ax[2].set_title("Wet minus all")
plt.tight_layout()
fig.savefig("../figures/p95_all_vs_wet.png", dpi=150, bbox_inches="tight")
plt.show()

print("median P95, all days :", round(float(p95_all.median()), 1))
print("median P95, wet days :", round(float(p95_wet.median()), 1))
print("smallest value of (wet - all):", round(float(diff.min()), 2))
```

My prediction before running:
- the wet-day map is higher everywhere, and the difference map is never negative
- median all-days threshold: about 31 mm/day; median wet-day threshold: about 46 mm/day
- highest thresholds on the west coast and in the Northeast
- the difference is largest in the dry northwest

Output I got:

```
median P95, all days : 31.0
median P95, wet days : 46.2
smallest value of (wet - all): 0.72
```

What I saw in the maps (where are the highest thresholds? where is the difference largest?):

What I learned from the output:

The median 95th percentile threshold is 31.0 mm/day using all JJAS days and 46.2 mm/day using wet days only; the wet-day threshold is higher in every cell (smallest difference +0.72 mm/day). "Wet minus all" is not rainfall: it is the shift in the threshold caused by the choice of convention, so it shows where the definition matters most (mostly where there are many dry days).

## Confusions and questions to ask
-

## Tomorrow (Day 3)
Check that the definition behaves as intended: what fraction of days actually exceed each threshold?