# Day 16: The NDVI trend, and the first look at rain against NDVI

Date: Mon 21 and Tue 22 Dec 2026

## In one paragraph

Day 15 found a strong upward trend in the NDVI anomaly. Today I mapped it per cell, tested whether it appears in every season, and removed it with a straight-line fit per cell and per season part. The trend is widespread (96% of land cells rise), strongest in the northwest and the Gangetic plain, and present even in the dry pre-monsoon weeks. After removal, the year ranking agrees better with the known monsoon years. The cause of the trend is still unresolved. I then compared monsoon rainfall with the detrended NDVI: all-India r = +0.78, so NDVI does respond to monsoon rain, but cell by cell the response is regional (median r 0.18) and disappears in the wettest third of the country.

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
    K --> L["Decision to make<br/>choose the analysis region from climatology,<br/>not from the correlation"]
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

## 3. What I learned

- A trend in the data can come from several causes at once, and a map and a by-season test can narrow them without settling them.
- Where a trend appears (which regions, which seasons) is evidence about what causes it.
- Removing a trend is a trade-off: it removes the confounder and some real signal with it.
- A check that is true by construction (a zero slope after removing the slope) proves the code, not the science. The ranking of known years is the more useful check.
- An average over all of India can show a strong link (r = 0.78) that is weak in most single cells (median 0.18). The scale of the analysis matters.
- Removing the trend raised the correlation (0.65 to 0.78): it took out variation unrelated to rain.
- Whether NDVI works as an impact proxy depends on the region: it responds in water-limited regions and not in the wettest.
- Do not choose regions or cells using the outcome. Use something independent, like climatology.
- (Add your own lines here.)

## 4. Decisions and open questions

| Question | Answer today |
|---|---|
| Handle the NDVI trend? | Yes. Remove a straight line per cell and per season part. |
| Cause of the trend | Open. Likely a mix of crop greening and a broad drift. |
| Central India negative patch | Open. Probably few good pixels there (to test). |
| Does the detrended ranking match known monsoon years? | Yes, driest years have the lowest NDVI (r = +0.78 against JJAS rain) |
| Where does NDVI respond to rain? | Dry and rain-fed regions (median r +0.42 in the driest third), not in the wettest third |
| Analysis region | Open. Fix a rule from climatology before looking at any event results (decide by Day 19). |
| Does NDVI availability depend on rainfall? | Open (from Day 15) |

## 5. Next (rest of Day 16)

- Decide the region rule (from mean rainfall or coverage, before any event results).
- Check the central India patch against the number of valid years.
- Build rainfall in 16-day windows aligned to the real composite dates.
- First look at heavy-rain windows against the NDVI change per cell (the real gate, since so far only seasonal totals were tested).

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