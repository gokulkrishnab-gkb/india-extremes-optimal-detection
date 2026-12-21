# Day 15: NDVI anomalies, and a trend I did not expect

Date done: Mon 21 Dec 2026

## In one paragraph

Starting from the NDVI that Day 14 placed on the rainfall grid, I chose the quality mask and the minimum number of pixels per cell, built a climatology (the 20-year average of each cell for each composite day), and computed anomalies (value minus climatology). A sanity check against known drought years partly worked: 2002 is the lowest year. It also showed something I did not expect: the all-India NDVI anomaly has a strong upward trend over 2001 to 2020 (0.0041 per year, p about 1e-6). This trend will confound any comparison with rainfall extremes unless it is removed, so it shapes Day 16.

## 1. What I did

```mermaid
flowchart TD
    A["Saved NDVI on the IMD grid<br/>240 composites, strict and loose masks<br/>with pixel counts"] --> B["Compare strict and loose means<br/>do marginal pixels bias NDVI?"]
    B --> C["Decision: loose mask as the main one,<br/>strict as a sensitivity check"]
    C --> D["Choose the minimum pixel count<br/>per cell: at least 100"]
    D --> E["Climatology<br/>mean of the 20 years for each cell<br/>and composite day, needs at least 10 years"]
    E --> F["Anomaly = NDVI minus climatology"]
    F --> G["Save anomalies and climatology"]
    F --> H["Sanity check<br/>all-India anomaly per year<br/>against known drought years"]
    H --> I["Finding: a steady upward trend<br/>in the anomaly, 0.0041 per year"]
    I --> J["Day 16: decide how to remove the trend"]
    style I fill:#fdecea,stroke:#c0392b,color:#000
```

## 2. Step by step

### Do marginal pixels bias NDVI?

- **What:** for each composite day, the mean of (loose mean minus strict mean) over Indian land cells where the strict mean rests on at least 100 pixels.
- **Result:**

| Composite days | Loose minus strict |
|---|---|
| 113 to 145, 241 to 289 | -0.002 to +0.002 (essentially zero) |
| 161 to 225 (monsoon) | -0.003 to -0.006 (largest at days 177 and 193) |

- **Reading:** marginal pixels pull NDVI down slightly, only in the cloudy season. The bias (about 0.006) is small against the typical anomaly (0.065 in mid-July), roughly a tenth of it.
- **Caveats:** the comparison leaves out the cells where the strict mask has little or no data, which is where the loose mask helps most. And an average over all cells can hide local differences.
- **Decision:** loose mask (codes 0 and 1) as the main one, strict kept as a sensitivity check.

### The minimum number of pixels per cell

Share of Indian land cell-composites (20 years, loose mask) that reach each pixel count:

| Composite day | Any data | At least 100 | At least 300 | At least 450 |
|---|---|---|---|---|
| 113 to 145 | 0.99 to 1.00 | 0.98 to 0.99 | 0.95 to 0.97 | 0.92 to 0.94 |
| 177 | 0.93 | 0.75 | 0.60 | 0.52 |
| 193 (worst) | 0.90 | 0.67 | 0.50 | 0.41 |
| 209 | 0.93 | 0.70 | 0.49 | 0.38 |
| 225 | 0.97 | 0.82 | 0.64 | 0.52 |
| 257 to 289 | 1.00 | 0.98 to 0.99 | 0.94 to 0.97 | 0.89 to 0.95 |

- **Decision:** at least 100 good pixels (about 11% of the 900). It keeps 67 to 75% of cells even in the worst composites, and a mean over 100 pixels is stable. This is a judgement, not a derived value. A repeat with 300 is the planned sensitivity check.

### Climatology and anomaly

- **Climatology:** for each cell and composite day, the mean NDVI over the years that pass the pixel rule. Anomaly: NDVI minus that climatology.
- **Years rule:** a climatology needs at least 10 contributing years (a judgement call; to be tested).
- **Years contributing (median cell):** 20 outside the monsoon, 19 on days 161 and 241, 17 on day 225, 16 on day 177, 14 on day 209, 13 on day 193.
- **Share of land cells with at least 10 years:** 0.99 outside the monsoon, 0.98 on day 161, 0.87 on day 177, **0.76 on day 193**, 0.80 on day 209, 0.97 on day 225.
- **Typical anomaly (standard deviation):** 0.036 to 0.037 before the monsoon, 0.050 on day 161, 0.058 on day 177, 0.065 on days 193 and 209, 0.059 on day 225, 0.051 to 0.043 in September and October.
- **Saved:** `data/ndvi_imd/ndvi_anomaly_loose.nc` (anomaly and pixel counts, 240 composites) and `data/ndvi_imd/ndvi_climatology_loose.nc` (climatology and the number of contributing years).

### A structural issue to remember

The years in which a cell has no good pixels are not random: they tend to be the cloudiest, wettest years, which are the years of most interest for extreme rain. So the climatology leans on clearer, drier years, and the anomalies for the wettest years may be missing exactly where the extremes happened. Day 16 will test whether NDVI availability itself depends on rainfall. This belongs in the paper's limitations.

## 3. The sanity check and the surprise

All-India mean anomaly (Indian land cells) for the composites starting on days 225, 241 and 257, one value per year:

| Year | Anomaly | Year | Anomaly |
|---|---|---|---|
| 2001 | -0.036 | 2011 | 0.023 |
| 2002 | **-0.057** | 2012 | 0.014 |
| 2003 | -0.011 | 2013 | 0.016 |
| 2004 | -0.039 | 2014 | 0.002 |
| 2005 | -0.025 | 2015 | -0.000 |
| 2006 | -0.021 | 2016 | 0.020 |
| 2007 | 0.002 | 2017 | 0.028 |
| 2008 | -0.015 | 2018 | 0.010 |
| 2009 | -0.015 | 2019 | 0.040 |
| 2010 | 0.027 | 2020 | **0.053** |

- **What matched:** 2002 (a severe drought year) is the most negative, and 2001, 2004 and 2005 are negative.
- **What did not:** 2009 is only mildly negative, and 2014 and 2015 (weak monsoons) are about zero.
- **The surprise:** the values drift upward over time, from mostly negative in 2001 to 2006 to positive from 2010 onwards.

**Trend of the yearly values (straight-line fit, same method as Day 6):**

| Quantity | Value |
|---|---|
| Slope | 0.0041 per year (0.041 per decade) |
| Standard error | 0.0006 |
| p-value | 1.1e-06 |
| Total change over 20 years | about 0.08, larger than the typical anomaly (0.06 to 0.065) |

For comparison, the rainfall extremes trend on Day 6 was 1.1 standard errors from zero (p = 0.26), so no detectable trend. NDVI has a strong one.

**Possible causes (not yet separated):**
- real greening (crop intensification, irrigation),
- residual calibration drift of the Terra sensor,
- a change in which pixels pass the mask over the years.

**Why it matters:** the anomaly is measured against the 20-year mean, so a steady drift makes early years look low and late years look high whatever the rainfall did. Comparing NDVI anomalies with rainfall extremes would then be confounded.

**Ideas to separate and handle it (for Day 16):**
- map the trend per cell: real greening should concentrate in irrigated farmland (Punjab, Haryana, the Indo-Gangetic plain), while sensor drift would look similar everywhere, including deserts and forests;
- remove a linear trend from each cell before comparing, or use the change in NDVI between neighbouring windows, which removes slow trends.

## 4. What I learned

- An anomaly is only as good as its reference: a trend in the data turns the 20-year mean into a misleading baseline.
- A sanity check against known events can show something unexpected. Here it showed a trend and a partial match with drought years.
- Missing satellite data is not random when the missing data is caused by the weather you want to study.
- A tiny bias (0.006) can be negligible next to the natural spread (0.065), so it is worth comparing sizes before worrying.
- (Add your own lines here.)

## 5. Decisions and open questions

| Question | Today's answer |
|---|---|
| Mask | Loose (codes 0 and 1) as the main one; strict as a check |
| Minimum pixels per cell | At least 100 (sensitivity check with 300 planned) |
| Minimum years for a climatology | At least 10 (to be tested) |
| What is the NDVI trend (greening, sensor, mask)? | Open. Map the per-cell trend on Day 16. |
| How to handle the trend? | Open. Detrend per cell, or use window-to-window changes. Decide on Day 16. |
| Does NDVI availability depend on rainfall? | Open. Test on Day 16. |

## 6. Tomorrow (Day 16)

- Map the trend per cell (like Day 7) to see where it is.
- Decide how to remove it.
- Build rainfall in 16-day windows aligned with the composites (using the real dates).
- First look at rainfall against the NDVI anomaly: the gate is whether any response is visible.

## 7. Update and commit

```bash
git status
git add journal
git commit -m "Day 15: NDVI climatology and anomalies; upward trend found"
git push
```

- Add these rows to `docs/glossary.md`: climatology (already there), anomaly (already there), detrending (removing a steady trend from a series), clear-sky bias, selection bias (missing data not at random).
- Add to the data diary: the masks, the 100-pixel and 10-year rules, and the trend finding.
- Notebook `04_ndvi_anomalies.ipynb`: commit it if it runs from top to bottom (Kernel, then Restart and Run All); otherwise leave it out.

Nothing is due for the README, profile README or CV. The next trigger is Milestone 2 (Day 19), when the impact target is decided.