# Day 4: Counting extreme days per season, per cell

Date done: 

## What I did today
- Flagged every extreme day (above the wet-day 95th percentile) in every land cell.
- Counted the flagged days in each of the 20 seasons, for every cell.

## What I got to know (domain knowledge, in simple words)

### 1. What a "season" is here
One season is the 122 JJAS days of one year. There are 20 seasons (2001 to 2020). So for each cell I get 20 numbers: the number of extreme days in each season.

### 2. How the counting works
- Step 1: for every cell and day, ask "is the rainfall above this cell's wet-day threshold?" The answer is True or False.
- Step 2: group the days by year and add up the Trues. A True counts as 1, so the sum is the number of extreme days in that season.

The result has the shape (year, lat, lon) = (20, 129, 135).

### 3. Why count per season
- It lets me see **how much the count varies from year to year**. Rainfall is not the same every monsoon, so some seasons have more extreme days than others.
- It is what a trend needs (Day 6): is the count rising over the years?

### 4. What to expect
- Averaged over the 20 seasons, the count is about 5% of a cell's wet days per season. The average over all land cells should be about **2.8 days per season** (from Day 3: 0.0227 x 122).
- It is not the same in every cell. A cell with many wet days has more: about 6.1 x (its share of days that are wet). The wettest cell is about 5.7, and the cell with no wet days has 0.
- In any single season the count can be far from the average, because of year-to-year variability of the monsoon. This is why 20 years is a short record for trends.

### 5. Days, not events
The count is of **days**. A three-day storm counts as three extreme days. Defining an "event" (consecutive days, spatial extent) is part of what the project will optimise later.

## Code implemented

Cell 4.1: extreme days per season. It needs `jjas`, `land` and `p95_wet` from Days 1 and 2.

```python
extreme = jjas > p95_wet                                          # True on extreme days, per cell
per_season = extreme.groupby("time.year").sum("time").where(land)   # extreme days in each season: (year, lat, lon)
mean_per_season = per_season.mean("year")                         # average over the 20 seasons, per cell

print("shape (year, lat, lon):", per_season.shape)
print("mean extreme days per season, over land cells:", round(float(mean_per_season.mean()), 2))
print("per cell, min / max of the 20-season mean:", round(float(mean_per_season.min()), 2), "/", round(float(mean_per_season.max()), 2))
yearly = per_season.mean(("lat", "lon"))                          # all-India mean for each season
print("all-India mean by season, min / max:", round(float(yearly.min()), 2), "/", round(float(yearly.max()), 2))
```

My prediction before running:
- shape (20, 129, 135)
- mean over land cells about 2.8
- per cell: min 0 and max about 5.7
- the all-India mean differs between seasons; my guess is that it lies between about 2 and 4 (a guess, not derived)

Output I got:

```
shape (year, lat, lon): (20, 129, 135)
mean extreme days per season, over land cells: 2.77
per cell, min / max of the 20-season mean: 0.0 / 5.7
all-India mean by season, min / max: 2.09 / 3.44
```

What I learned from the output:

The thresholds are fixed per cell (from all 20 seasons, wet-day convention). Counting the days above them gives, for each season and each cell, a number of extreme days: an array of 20 seasons × 129 × 135 positions (ocean is NaN, 4,964 land cells have values). The average over land cells and seasons is 2.77 extreme days per season, matching 0.0227 × 122. The 20-season average per cell ranges from 0.0 (the cell with no wet days) to 5.7 (the wettest cell). Averaging over all land cells for each season separately gives 20 all-India values, from 2.09 (the quietest season) to 3.44 (the most active), about ±25% around 2.77. The number of extreme days varies a lot from one monsoon to the next, so trends over 20 years will be hard to detect. These are counts of days, not events.

## Confusions and questions to ask
-

## Tomorrow (Day 5)
Map the average number of extreme days per season, and label the units correctly.