# Day 6: Is there a trend in the number of extreme days?

Date done: 

## What I did today
- Fitted a straight line to the all-India mean number of extreme days per season, 2001 to 2020.
- Looked at the slope together with its uncertainty before saying anything about a trend.

## What I got to know (domain knowledge, in simple words)

### 1. What a "trend" is here
I have 20 numbers: the all-India mean number of extreme days in each season (from Day 4). A **linear trend** is the straight line that best fits them. Its **slope** says how much the count changes per year, in days per season per year. Multiplying by 10 gives the change per decade.

### 2. The slope alone means nothing
A slope is only meaningful next to its uncertainty:
- **Standard error:** how much the slope would wobble if I had a different 20 years. A rough rule: if the slope is smaller than about 2 standard errors, the data cannot distinguish it from no trend.
- **p-value:** the probability of getting a slope at least this large by chance if there were no real trend. A small p-value (below 0.05 by convention) means a chance explanation is unlikely. A large p-value does **not** prove there is no trend; it says the data cannot tell.

### 3. Why I should be cautious here
- **Only 20 points.** The slope of a line through 20 noisy points is poorly determined.
- **Large year-to-year swings.** From Day 4, the all-India mean moves by about +-25% from one monsoon to the next. A real trend has to stand out above that.
- **Natural variability.** Monsoons vary with climate cycles such as El Nino and La Nina, and some of those cycles last longer than a year. The 20 points are therefore not fully independent, which makes the p-value look better than it should.
- **The threshold came from the same 20 years.** The fixed threshold is the 95th percentile over the whole period, so the count has an average of about 5% of wet days by construction.

### 4. What this step is
A first, exploratory look. It cannot establish a real change in the climate. That would need a longer record and more careful statistics.

## Code implemented

Cell 6.1: straight-line trend of the all-India mean. It needs `yearly` from Day 4.

```python
from scipy import stats

years = yearly["year"].values                        # 2001 ... 2020
res = stats.linregress(years, yearly.values)         # straight-line fit: slope, intercept, r, p-value, stderr

print("slope:", round(res.slope, 3), "extreme days per season, per year")
print("slope per decade:", round(res.slope * 10, 2), "days per season")
print("standard error of the slope:", round(res.stderr, 3))
print("p-value:", round(res.pvalue, 3))

fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(years, yearly.values, "o-", label="all-India mean")
ax.plot(years, res.intercept + res.slope * years, "--", label="straight-line fit")
ax.set_xlabel("year")
ax.set_ylabel("extreme days per season [days]")
ax.set_title("All-India mean extreme days per season, 2001-2020")
ax.legend()
plt.show()
```

My prediction before running: I do not know the sign. I expect the slope to be small compared with the year-to-year swings, so the standard error to be comparable to the slope, and the p-value to be well above 0.05. If so, the honest statement is "no detectable trend in 20 years".

Output I got:

```
slope: 0.016 extreme days per season, per year
slope per decade: 0.16 days per season
standard error of the slope: 0.014
p-value: 0.264
```

What I saw in the plot:

The all-India mean number of extreme days zigzags between about 2.1 (2002) and 3.4 (2006) with no clear direction. The fitted line rises slightly, but the points scatter widely around it.

### Workflow: from the 20 yearly values to a decision

| Step | What I do | By hand | Notebook (`linregress`) |
|---|---|---|---|
| 1. Collect the data | 20 yearly values: all-India mean extreme days per season, 2001 to 2020 | n = 20 | same |
| 2. Hypotheses | H0: slope b = 0 (no trend); H1: b is not 0 | alpha = 0.05 | same |
| 3. Fit a straight line | b = S_xy / S_xx = 11.000 / 665 | b = 0.01654 per year | 0.016 |
| 4. Residuals and scatter | SSE = sum of squared residuals; s = sqrt(SSE / 18) | SSE = 2.4074, s = 0.366 | not printed |
| 5. Standard error | SE(b) = s / sqrt(S_xx) | 0.01418 | 0.014 |
| 6. t-statistic | t = b / SE(b), df = 18 | t = 1.17 | about 1.1 |
| 7. p-value | two-sided area of the t distribution beyond the observed t | p = 0.259 | 0.264 |
| 8. Decision | compare p with 0.05 | p above 0.05: fail to reject H0 | same |

The by-hand numbers use the 20 values read off the plot (accurate to about 0.01), so the last digit differs from the notebook. The full calculation is in `docs/stats_notes.md`.

What I learned from the output:

The fitted slope is 0.016 extreme days per season per year (0.16 per decade, about 6% of the mean of 2.77), with a standard error of 0.014, so it is only about 1.1 standard errors from zero (p = 0.264). A rough 95% interval is about -0.13 to +0.45 per decade, which includes zero. Conclusion: no detectable trend in 20 seasons. The data are compatible with anything from a slight decrease to a moderate increase. This is exploratory: 20 points, large year-to-year swings, and neighbouring years are not independent.

## Confusions and questions to ask
-

## Tomorrow (Day 7)
The same trend for every cell, as a map, and why a map of trends can mislead.