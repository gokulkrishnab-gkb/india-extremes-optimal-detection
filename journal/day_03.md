# Day 3: Wed 16 Dec 2026: Does the definition behave as intended?

## What I did today
- Wrote down what the maps from Day 2 show (see below).
- Checked, cell by cell, what share of days actually exceed each 95th percentile threshold.

## What I got to know (domain knowledge, in simple words)

### 1. What the Day 2 maps showed
- **Highest thresholds** (saturated yellow, above the colour cap of about 110 mm/day): the west coast and Western Ghats (roughly 12 to 20 N), and the Northeast (roughly 25 to 28 N, 90 to 96 E).
- **Interior India:** about 25 to 50 mm/day for all days, and about 40 to 60 for wet days only.
- **Dry northwest (Rajasthan, Kutch) and the far north:** low in the all-days map (dark), but they jump up in the wet-days map. That jump is the effect of removing dry days.
- **Wet minus all** is largest (about 50 to 70 mm/day) in the far northwest, and smallest (about 5 to 10) along the Western Ghats, the southern tip and the Northeast, where it rains on most days so dropping dry days changes little.
- "Wet minus all" is not rainfall. It is the shift in the threshold caused by choosing one convention over the other.

### 2. A definition can be tested before it is used
If I define a threshold as "the 95th percentile", I know in advance what share of days must exceed it. If my code does not reproduce that share, something is wrong (a wrong subset, NaN handling, a misplaced mask). This is a closure test, like checking that a selection reproduces the efficiency it was defined to have on its own sample.

### 3. What to expect

| Share | Expected | Why |
|---|---|---|
| of all days above the all-days threshold | about 5% | that is the definition |
| of all days above the wet-day threshold | about 5% x share of wet days, so about 2.2% | only the wet days entered the percentile |
| of wet days above the wet-day threshold | about 5% | the definition again, on the wet-day sample |

### 4. What it means
Wet-day extremes are rarer: about 2.8 extreme days per season in the median cell (122 x 0.0224), against about 6.1 for the all-days version. So the choice of convention changes not only the threshold but also how many extreme days get counted. This is the arbitrariness the project is about.

### 5. Why not exactly 5%
Rainfall is recorded with finite precision, so some values tie, and the percentile interpolates between values. Small deviations (for example 4.99%) are normal.

## Code implemented

Cell 3.1: closure test. It needs `jjas`, `land`, `n_wet`, `p95_all` and `p95_wet` from Days 1 and 2.

```python
n_days = jjas.sizes["time"]                                 # 2440

frac_all = (jjas > p95_all).mean("time").where(land)        # share of ALL days above the all-days threshold
frac_wet = (jjas > p95_wet).mean("time").where(land)        # share of ALL days above the wet-day threshold
ratio = frac_wet / (n_wet / n_days)                         # share of WET days above the wet-day threshold

print("share of all days above the all-days threshold :", round(float(frac_all.mean()), 4))
print("share of all days above the wet-day threshold  :", round(float(frac_wet.mean()), 4))
print("share of wet days above the wet-day threshold  :", round(float(ratio.mean()), 4))
```

My prediction before running: about 0.05, about 0.022, and about 0.05.

Output I got:

```
share of all days above the all-days threshold : 0.0499
share of all days above the wet-day threshold  : 0.0227
share of wet days above the wet-day threshold  : 0.0505
```

What I learned from the output:

Each cell has 2,440 JJAS days, so the top 5% is 122 days (a fraction of 0.05), about 6 per season over 20 seasons. The all-days threshold is exceeded on 4.99% of days, as defined. The wet-day threshold is exceeded on only 2.27% of all days, because it was computed from wet days only (about 45% of days): removing the dry days raises the threshold, so fewer days exceed it. Measured against wet days alone it is exceeded on 5.05%, again as defined. The code reproduces the definition. The wet-day convention gives about 2.8 extreme days per season instead of 6.1.

## Confusions and questions to ask
-

## Tomorrow (Day 4)
Count extreme days per season in every cell, using the wet-day threshold.