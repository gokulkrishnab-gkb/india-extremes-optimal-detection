# Day 16: The NDVI trend, and the first look at rain against NDVI

Date: Mon 21 and Tue 22 Dec 2026

## In one paragraph

Day 15 found a strong upward trend in the NDVI anomaly. Today I mapped it per cell, tested whether it appears in every season, and removed it with a straight-line fit per cell and per season part. The trend is widespread (96% of land cells rise), strongest in the northwest and the Gangetic plain, and present even in the dry pre-monsoon weeks. After removal, the year ranking agrees better with the known monsoon years. The cause of the trend is still unresolved. I then compared monsoon rainfall with the detrended NDVI: all-India r = +0.78, so NDVI does respond to monsoon rain, but cell by cell the response is regional (median r 0.18) and disappears in the wettest third of the country. Finally, with a fixed top-5% rule for heavy 16-day rain in the drier two-thirds of India, NDVI is slightly greener one window later (+0.011 per year, 17 of 20 years positive), which is the baseline number the project has to beat. A dose-response check then showed that the response rises up to about the 75th percentile of rain and is flat above it, so extremes are not special for NDVI, and the fixed 95th percentile looks like a poor cut for this proxy.

## 1. What I did

```mermaid
flowchart TD
    A["Day 15 anomalies<br/>NDVI minus climatology"] --> B["Trend per cell<br/>straight line on yearly<br/>late-season means"]
    B --> C["Map of the trend<br/>96 percent of land cells positive<br/>strongest in the northwest"]
    C --> D["Trend per season part<br/>five parts, all positive"]
    D --> E["Two layers<br/>baseline drift in every season<br/>plus an extra growing-season rise"]
    E --> F["Detrend per cell and per season part<br/>subtract slope times year minus 2010.5"]
    F --> G["Check<br/>all-India slope is zero by construction<br/>year ranking looks more sensible"]
    G --> H["Saved<br/>ndvi_anomaly_loose_detrended.nc"]
    H --> I["All-India check<br/>JJAS rain against NDVI per year<br/>r = +0.78"]
    I --> J["Per-cell correlation map<br/>strong in dry rain-fed regions<br/>weak in central India and the wet regions"]
    J --> K["By rainfall regime<br/>driest third +0.42<br/>wettest third -0.01"]
    K --> L["Region rule fixed from climatology<br/>driest two-thirds, 3309 of 4964 cells"]
    L --> M["Rain in 16-day windows<br/>aligned to the composite day numbers"]
    M --> N["Heavy window = cell's own top 5%<br/>NDVI anomaly in the same and the next window"]
    N --> O["Within-year comparison<br/>next window +0.0109, 17 of 20 years positive"]
    O --> P["Dose-response by rain percentile<br/>rises up to the 75th percentile,<br/>flat above it"]
    P --> Q["Implication<br/>NDVI tracks rain adequacy and drought,<br/>extremes are not special"]
    style Q fill:#fff4d6,stroke:#b8860b,color:#000
    style E fill:#fff4d6,stroke:#b8860b,color:#000
```

## 2. Step by step

### The trend per cell

- **What:** a straight-line fit through the 20 yearly values (mean of composites 225, 241, 257), separately for every cell. The slope is in NDVI per year; the map shows it per decade.
- **Why:** to see where the rise sits. Real greening and a sensor effect would look different on a map.
- **Result:** 96.1% of land cells have a positive slope. The rise is strongest in the northwest and the Gangetic plain (about 25 to 31°N, 73 to 82°E), moderate over much of the peninsula, and weak in the northeast and the Himalaya. A small negative patch sits in central India (about 22 to 25°N, 75 to 78°E), where Day 15 showed a cloud gap.
- **Reading:** the strong northwest signal fits irrigated cropland greening, but the 96% share points to something broader too. The central-India patch is probably an artefact of few good pixels (a guess, not tested).

### The trend by season part

All-India yearly mean of the anomaly, straight-line fit for each part of the season:

| Season part (composite days) | Slope per decade | SE | Slope divided by SE |
|---|---|---|---|
| Pre-monsoon (113 to 145) | +0.021 | 0.005 | 4.2 |
| Onset (161 to 177) | +0.020 | 0.010 | 2.0 |
| Peak monsoon (193 to 209) | +0.030 | 0.009 | 3.3 |
| Late (225 to 257) | +0.041 | 0.005 | 8.2 |
| Post-monsoon (273 to 289) | +0.031 | 0.006 | 5.2 |

- **Reading (a guess):** two layers. A baseline rise of about +0.02 per decade appears in every season, including the dry pre-monsoon weeks, which suggests a broad cause (sensor drift, processing, or general greening). On top of it, an extra rise of about +0.02 in the growing season fits crop greening.
- **Caveat:** the late-minus-pre difference is about 2.8 SE if the two are treated as independent, but they share the same 20 years, so this is only a rough hint. Each fit uses 20 points.
- **Not resolved:** which of the causes (greening, sensor drift, mask changes) matters, and by how much.

### Removing the trend

- **What:** for each cell and each of the five season parts, fit a straight line to the yearly means, then subtract slope × (year − 2010.5) from every composite in that part.
- **Why:** rainfall extremes have no trend (Day 6), while NDVI does. Without removing it, early years would look low and late years high whatever the rain did.
- **Why centre on 2010.5:** subtracting around the middle of the period leaves the average level unchanged.
- **Cost:** part of any real signal in the early and late years is removed too. For example, the low NDVI of 2002 is now less extreme, because part of it was the trend.

### Check after removal

All-India mean anomaly of the late-season composites, per year:

| Year | Value | Year | Value |
|---|---|---|---|
| 2001 | 0.002 | 2011 | 0.020 |
| 2002 | -0.022 | 2012 | 0.008 |
| 2003 | 0.020 | 2013 | 0.003 |
| 2004 | -0.013 | 2014 | -0.011 |
| 2005 | -0.002 | 2015 | -0.019 |
| 2006 | -0.002 | 2016 | -0.003 |
| 2007 | 0.016 | 2017 | 0.002 |
| 2008 | -0.005 | 2018 | -0.020 |
| 2009 | -0.007 | 2019 | 0.006 |
| 2010 | 0.025 | 2020 | 0.013 |

- **Slope per decade after removal:** -0.0 (zero). This is partly by construction, because the slope was removed, so it only confirms the code works.
- **More informative:** the values now scatter around zero between about -0.02 and +0.025, with no drift. The lowest years are 2002, 2018, 2015, 2004 and 2014; the highest are 2010, 2003 and 2011. From memory, 2002, 2014 and 2015 were weak-monsoon years and 2003, 2010 and 2011 normal or good. This is not verified, and 2018 is a surprise I cannot explain yet.
- **Saved:** `data/ndvi_imd/ndvi_anomaly_loose_detrended.nc` (240 composites, 129 by 135).

### Rainfall against NDVI, all-India

- **What:** JJAS rainfall total per year (mean over land cells) against the detrended late-season NDVI anomaly (same composites as before), 20 points.
- **Result:** Pearson r = +0.78 (p = 4.3e-05), Spearman rho = +0.80 (p = 2.4e-05).
- **Reading:** the driest years (2002, then 2009, 2014, 2004, 2015) have the lowest NDVI and the wettest (2010, 2011, 2003, 2007, 2020) the highest. 2018 and 2008 lie well below the line (unexplained). 2019 has the most rain but only modest NDVI (guess: saturation, untested).
- **Check without detrending:** r = +0.65 (p = 0.002). Detrending raised the correlation from 0.65 to 0.78, so it removed noise and did not create the link.
- **Caveats:** 20 points; a seasonal total, not an extreme; wet years are cloudier, so the NDVI record differs between wet and dry years.

### Rainfall against NDVI, cell by cell

- **What:** the same correlation across the 20 years separately in every land cell with at least 10 valid years.
- **Result:** median r = +0.18; 70% of cells have r > 0. With 20 years, a single cell needs r of about 0.44 to be significant at the 5% level, so only part of the map carries a convincing signal.
- **Map:** strong positive in Rajasthan and Gujarat and the Deccan interior, moderate in the Gangetic plain, weak or negative in central India (about 21 to 25°N, 75 to 80°E, near the Day 15 cloud gap, a guess), the northeast, parts of the Himalaya and eastern Bihar and Bengal.
- **By rainfall regime** (thirds of cells by mean JJAS rainfall, defined independently of r):

| Third | Mean JJAS rain | Median r |
|---|---|---|
| Driest | 338 mm | +0.42 |
| Middle | 767 mm | +0.19 |
| Wettest | 1445 mm | -0.01 |

- **Reading:** NDVI follows rainfall where water limits growth and shows no response in the wettest regions. Caveat: dry regions also have clearer skies and so cleaner NDVI, so the gradient may partly reflect data quality. The two cannot be separated yet.
- **Why the all-India r (0.78) is much higher than the median per-cell r (0.18):** averaging many cells cancels local noise and leaves the large-scale rainfall pattern.
- **A pitfall to avoid:** choosing the cells with high r and then testing the event definition there would select on the outcome and inflate the result. The analysis region should be fixed from climatology (for example mean rainfall) or from data coverage, not from the correlation.

### Rainfall in 16-day windows

- **What:** the sum of daily rainfall over the same day numbers as each composite (composite 193 covers days 193 to 208). Matching by day number handles leap years automatically.
- **Check:** the all-India mean per window rises from 25 mm (day 113) to a peak of 142 mm (day 193) and falls to 27 mm (day 289). The seven windows from day 161 to day 257 add to about 815 mm, consistent with the JJAS totals.

### First look: heavy-rain windows (the baseline rule)

- **Region rule, fixed before looking at any event result:** cells whose mean JJAS rainfall is in the driest two-thirds (up to 958 mm): 3309 of 4964 cells. The rule is informed by the seasonal-total check (NDVI showed no response in the wettest third), not by any event result.
- **Heavy window:** 16-day rainfall in the cell's own top 5% of its monsoon windows (days 161 to 257, 140 windows per cell). This gives 24,493 heavy and 438,767 other windows (5.3% heavy).
- **NDVI availability and mean anomaly (pooled over cells, windows and years):**

| | NDVI available, heavy | NDVI available, other | Mean anomaly, heavy | Mean anomaly, other |
|---|---|---|---|---|
| Same window | 0.72 | 0.86 | +0.0093 | -0.0003 |
| Next window | 0.85 | 0.86 | +0.0120 | -0.0004 |

- **Reading:** during heavy rain about 14 percentage points more cells have no usable NDVI (cloud); one window later the gap is gone. The next window is therefore the cleaner comparison. After heavy rain NDVI is slightly greener than normal, about a fifth to a third of the typical anomaly spread (0.04 to 0.065).
- **Why the pooled numbers are not enough:** the 24,000 windows are not independent (one monsoon surge covers hundreds of neighbouring cells), and heavy windows are more common in wet years, which are greener anyway (r = 0.78 for the seasonal total).
- **Within-year comparison** (difference between heavy and other windows within each year, then 20 yearly differences, so wet years cannot favour either group):

| | Mean difference | SE | t | p | Years positive |
|---|---|---|---|---|---|
| Same window | +0.0081 | 0.0013 | 6.0 | 8.1e-06 | 18 of 20 |
| Next window | +0.0109 | 0.0024 | 4.6 | 0.00019 | 17 of 20 |

- **Reading:** the signal survives the wet-year check, so it is not just wet years being greener. In water-limited regions, NDVI is slightly higher after heavy 16-day rain (a plausible reason is relief of water stress; this is a guess).
- **Remaining caveats:** heavy windows are often neighbours of other rainy windows, so the effect may reflect the whole wet spell and not the single extreme burst; this is not yet tested. Two windows were tested, so the p-values are slightly optimistic. Nothing was tuned yet, so there is no selection effect from the fixed rule.
- **The baseline number:** the fixed top-5% rule gives +0.0109 (SE 0.0024) one window later. A better event definition has to beat this on held-out years.

### Dose-response: does the response grow with the rain?

- **What:** every monsoon window in the region is put in a bin by its rainfall percentile within the cell. For each bin, the mean NDVI anomaly in the next window, minus that year's average anomaly (so wet years cannot favour any bin), averaged over the 20 years.
- **Result:**

| Rain in the window (cell's own percentile) | Windows | Next-window NDVI anomaly | SE |
|---|---|---|---|
| below 50% | 232,371 | -0.0100 | 0.0009 |
| 50 to 75% | 115,424 | +0.0073 | 0.0010 |
| 75 to 90% | 69,279 | +0.0142 | 0.0012 |
| 90 to 95% | 23,093 | +0.0142 | 0.0019 |
| 95 to 99% | 16,495 | +0.0123 | 0.0021 |
| top 1% | 6,598 | +0.0084 | 0.0032 |

- **Reading:** NDVI climbs steeply from below-median rain to the 75th percentile (about 0.024), then stays flat. The top 1% is slightly lower, but it differs from the 90 to 95% bin by only about 1.6 SE, so it is a hint, not a finding.
- **What it means:**
  - The vegetation response is mostly about whether rain is adequate or not. Beyond about the 75th percentile, more rain adds no more greening.
  - The +0.011 baseline from the top-5% rule was largely a wet-enough-against-too-dry contrast, because the "other" group includes the below-median windows near -0.010.
  - A fixed 95th-percentile cut looks like a poor choice for NDVI. A threshold near the 75th percentile would capture many more events with the same response. The optimisation is meant to find exactly this kind of thing, but it has not been run yet.
  - NDVI may be a good proxy for rain adequacy and drought but a weak one for damage from extreme rain. Flood or waterlogging damage may need another proxy. This matters for the Milestone 2 impact target.
- **Caveats:** the top 1% has only 1 to 2 windows per cell, so it is noisy; NDVI saturates in dense vegetation, which could flatten the curve (guess); the lowest bin mixes zero-rain and low-rain windows; the same fixed region and mask are used throughout (strict mask and all-cells checks still to do).

## 3. What I learned

- A trend in the data can come from several causes at once, and a map and a by-season test can narrow them without settling them.
- Where a trend appears (which regions, which seasons) is evidence about what causes it.
- Removing a trend is a trade-off: it removes the confounder and some real signal with it.
- A check that is true by construction (a zero slope after removing the slope) proves the code, not the science. The ranking of known years is the more useful check.
- An average over all of India can show a strong link (r = 0.78) that is weak in most single cells (median 0.18). The scale of the analysis matters.
- Removing the trend raised the correlation (0.65 to 0.78): it took out variation unrelated to rain.
- Whether NDVI works as an impact proxy depends on the region: it responds in water-limited regions and not in the wettest.
- Do not choose regions or cells using the outcome. Use something independent, like climatology.
- A pooled comparison can look strong and still be misleading when the samples are not independent and a confounder (wet years) is present. Comparing within each year fixed both.
- Cloud hides the same-window NDVI exactly when it rains hardest; the next window is cleaner.
- The result of a fixed, untuned rule is the baseline against which any optimised definition is judged.
- A binned look at the response (dose-response) can show that the thing you set out to measure (extremes) is not what the data responds to.
- A proxy has to match the question: NDVI follows rain adequacy and drought, and may not follow damage from extremes.
- (Add your own lines here.)

## 4. Decisions and open questions

| Question | Answer today |
|---|---|
| Handle the NDVI trend? | Yes. Remove a straight line per cell and per season part. |
| Cause of the trend | Open. Likely a mix of crop greening and a broad drift. |
| Central India negative patch | Open. Probably few good pixels there (to test). |
| Does the detrended ranking match known monsoon years? | Yes, driest years have the lowest NDVI (r = +0.78 against JJAS rain) |
| Where does NDVI respond to rain? | Dry and rain-fed regions (median r +0.42 in the driest third), not in the wettest third |
| Analysis region | Decided: driest two-thirds by mean JJAS rain (up to 958 mm), 3309 cells. A check with all cells is still to do. |
| Does NDVI respond to heavy-rain windows? | Yes, a little: +0.0109 (SE 0.0024) one window later, 17 of 20 years positive |
| Are extremes special for NDVI? | No. The response rises to about the 75th percentile and is flat above (top 1% slightly lower, within noise). |
| Does NDVI availability depend on rainfall? | Yes in the same window (0.72 heavy against 0.86 other); no in the next window (0.85 against 0.86) |

## 5. Next (rest of Day 16)

- Decide how to reframe: NDVI as a proxy for rain adequacy and drought, or add a proxy for damage from extremes. This feeds the Milestone 2 impact target.
- Check the central India patch against the number of valid years.
- Repeat the heavy-window comparison for all cells and for the strict mask (sensitivity).
- Then Day 17 to 19: literature gap and the Milestone 2 impact target.

## 6. Update and commit

```bash
git status
git add journal docs
git commit -m "Day 16: NDVI trend, detrending, first look at rain vs NDVI"
git push
```

- Add to `docs/glossary.md`: detrending, confounder, Pearson and Spearman correlation, selection on the outcome.
- Add to the data diary: the per-cell, per-season detrending and the trend finding.
- Notebook `05_ndvi_trend_and_rain.ipynb`: commit it only if Kernel, then Restart and Run All, succeeds.
- Optional: save the trend map as `figures/ndvi_trend_map.png` and add `![NDVI trend per decade](../figures/ndvi_trend_map.png)` under "The trend per cell".