# Day 7: A trend for every cell, and why a map of trends can mislead

Date done: 

## What I did today
- Repeated the Day 6 straight-line fit for every land cell, with its own slope and t-statistic.
- Mapped the slopes, and mapped only the cells that pass the 5% test.
- Compared the number of cells that pass with the number expected by chance alone.

## What I got to know (domain knowledge, in simple words)

### 1. Same recipe, 4,964 times
Each land cell has its own 20 numbers (extreme days in each season, from Day 4). For each cell I do the workflow of Day 6: slope, scatter around the line, standard error, t-statistic. The code does it for all cells at once, but the arithmetic is exactly the one in `docs/stats_notes.md`.

The slope is shown per decade (the per-year slope times 10), in days per season per decade.

### 2. The 5% test for a cell
A cell "passes" if its absolute t-statistic is above 2.10. That is the critical value for 18 degrees of freedom, and it is the same as p below 0.05.

### 3. The multiple-testing problem
Even if **no cell had any real trend**, a 5% test lets about 5% of cells pass by chance: 0.05 x 4,964 = about **248 cells**. So a count of passing cells means nothing until it is compared with 248. This is the look-elsewhere effect (see `docs/stats_notes.md`, Extra C).

### 4. Why the count can exceed 248 even with no real trend
Neighbouring cells experience the same weather, and a strong or weak monsoon affects whole regions in the same year. So cells are not independent: false positives arrive in **patches**, not as scattered dots. A coherent-looking patch of "significant" cells therefore does not prove a real trend.

### 5. What this map is for
It is an exploratory first look, not a result. A fixed-percentile baseline cannot establish trends from 20 seasons. The aim of the project is the definition of an extreme event, not the trend.

### 6. The NaN pitfall again
Summing an all-NaN cell gives 0, so the ocean would get a slope of 0 instead of NaN. I mask the slope with the land mask afterwards, as on Day 1.

## Code implemented

Cell 7.1: slope and t-statistic for every cell, mapped. It needs `per_season`, `land` and `stats` (imported on Day 6).

```python
n = per_season.sizes["year"]                                  # 20 seasons
x = per_season["year"] - per_season["year"].mean()            # centred years: -9.5 ... +9.5

ybar = per_season.mean("year")
b = (x * (per_season - ybar)).sum("year") / (x**2).sum()      # slope per cell, days per season per year
resid = per_season - (ybar + b * x)                           # residuals, one per cell and season
s = np.sqrt((resid**2).sum("year") / (n - 2))                 # scatter around each cell's line
t = b / (s / np.sqrt((x**2).sum()))                           # t-statistic per cell
b = b.where(land)                                             # all-NaN sums give 0, so mask the ocean again

t_crit = stats.t.ppf(0.975, n - 2)                            # 2.101 for 18 degrees of freedom
sig = abs(t) > t_crit                                         # True where the cell passes the 5% test

slope_decade = b * 10
slope_decade.attrs = {"long_name": "Trend in extreme days per season", "units": "days per decade"}

vm = float(abs(slope_decade).quantile(0.99))                  # symmetric colour limit, capped
fig, ax = plt.subplots(1, 2, figsize=(12, 4.5))
slope_decade.plot(ax=ax[0], cmap="RdBu_r", vmin=-vm, vmax=vm)
ax[0].set_title("Trend in extreme days per season")
slope_decade.where(sig).plot(ax=ax[1], cmap="RdBu_r", vmin=-vm, vmax=vm)
ax[1].set_title("Only cells passing the 5% test")
plt.tight_layout()
fig.savefig("../figures/extreme_days_trend_map.png", dpi=150, bbox_inches="tight")
plt.show()

n_land = int(land.sum())
print("land cells:", n_land)
print("share of cells with a positive slope:", round(float((b > 0).where(land).mean()), 3))
print("cells passing the 5% test:", int(sig.sum()), "=", round(100 * int(sig.sum()) / n_land, 1), "% of land cells")
print("expected by chance alone if no cell had a trend (5%):", round(0.05 * n_land))
```

My prediction before running:
- land cells: 4964
- the share with a positive slope is a bit above 50% (the all-India slope was positive, about 0.017 per year)
- the number passing the test is not zero, and it is compared with about 248
- my guess is that it is above 248, because of the patches, but I do not know by how much

Output I got:

```
land cells: 4964
share of cells with a positive slope: 0.559
cells passing the 5% test: 572 = 11.5 % of land cells
expected by chance alone if no cell had a trend (5%): 248
```

What I saw in the maps (is the pattern scattered or in patches? where?):
The slopes are a mix of reds and blues with no uniform pattern. The cells passing the 5% test are scattered across India, with the strongest blocks (about ±4 days per decade) in the Northeast and along the Himalayan foothills, where red and blue blocks sit side by side. Along the Western Ghats coast the sign alternates.

What I learned from the output:
Day 6 fitted one line to the all-India mean series (one slope); Day 7 fits a line to each of the 4,964 cell series (4,964 slopes), each from its own 20 seasonal counts. "Per decade" is just the per-year slope times 10. The 5% test is the Day 6 t-test repeated per cell (absolute t above 2.10). 55.9% of cells have a positive slope. 572 cells (11.5%) pass the test, against about 248 expected by chance alone with no trend at all, so up to about 43% of them could be false alarms. Neighbouring cells are correlated, so chance results come in patches, and the strongest blocks (about ±4 days per decade) are in regions with sparse gauges, which suggests data artefacts. The map is exploratory and shows no established trend.

## Confusions and questions to ask
-

## Tomorrow (Day 8)
Milestone 1: write-up of the baseline. Update the README, the profile README and the CV.