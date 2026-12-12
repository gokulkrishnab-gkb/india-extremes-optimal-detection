# Day 1: Mon 14 Dec 2026: How many wet days does each grid cell have?

## Where I am (carried over from earlier work)
These results stand. Details are in `docs/background_notes.md` and `data_diary_IMD.md`.

| Item | Result |
|---|---|
| Data | IMD gridded daily rainfall, 2001-2020: 7305 days, 129 lat x 135 lon |
| Land mask | 4,964 land cells; the same 12,451 cells are NaN on every day |
| Season | JJAS = 122 days per year, so 2,440 days per cell |
| JJAS share of annual all-India rainfall | 75.8% |

The only thing that was wrong was my earlier count of wet days per cell (explained below).

## What I did today
- Found and understood a counting bug (ocean cells counted as "0 wet days").
- Recounted wet days per cell using the land mask (Cell 1.1).

## What I got to know (domain knowledge, in simple words)

### 1. What is a "wet day"?
A day with rainfall of at least 1 mm. Days below that are treated as dry, because gauges measure trace rain poorly. This is a convention that is commonly used in rainfall-extremes studies (verify when I read the literature), and it is one more arbitrary choice that I will test later (0.1, 1, 2.5 mm).

### 2. Why count wet days at all?
A percentile is only as reliable as the number of days behind it. The 95th percentile of the wet days rests on the top 5% of them:

| Wet days in the cell | Days above the 95th percentile |
|---|---|
| 200 | 10 |
| 1,000 | 50 |
| 1,500 | 75 |

If a cell has few wet days, its threshold is based on a handful of days and is noisy. So before trusting the threshold map, I check how many wet days each cell has.

### 3. A pitfall: NaN is not 0
In xarray, summing a cell where every value is NaN gives **0**, not NaN. My first count therefore treated the ocean cells as "cells with 0 wet days": median 0, and 12,461 cells with fewer than 200 wet days. Of those, 12,451 were ocean, which leaves only about 10 real land cells.

**Convention to follow from now on:** after counting or summing over time, mask the result with the land mask.

### 4. The land mask recipe
`jjas.notnull().any("time")` is True for cells that have data on at least one day, which is exactly the land cells (we proved earlier that land cells have all days).

## Code implemented

Cell 1.1: wet days per land cell. Run it in the notebook where `ds` already exists. If you restarted the kernel, run the cells that load the data first.

```python
rain = ds["rain"]
jjas = rain.sel(time=rain.time.dt.month.isin([6, 7, 8, 9]))   # June-September days only

land = jjas.notnull().any("time")                  # True on land cells
n_wet = (jjas >= 1.0).sum("time").where(land)      # wet days per cell; NaN (not 0) outside India

print("land cells:", int(land.sum()))
print("wet days per land cell: min", int(n_wet.min()), "median", int(n_wet.median()), "max", int(n_wet.max()))
print("land cells with fewer than 200 wet days:", int((n_wet < 200).sum()))
```

My prediction before running: land cells = 4964, and about 10 land cells with fewer than 200 wet days.

Output I got:
```
land cells: 4964
wet days per land cell: min 0 median 1094 max 2266
land cells with fewer than 200 wet days: 10
```

What I learned from the output:
Each land cell has 2,440 JJAS days. The median cell is wet on 1,094 of them (about 45%, roughly 55 days per season), and the count ranges from 0 to 2,266 across cells. Ten land cells have fewer than 200 wet days, so their wet-day 95th percentile will be noisy or undefined. Pitfall: summing an all-NaN cell gives 0, so mask counts with the land mask.

## Confusions and questions to ask
-

## Tomorrow (Day 2)
The 95th percentile threshold map: all days versus wet days only.
