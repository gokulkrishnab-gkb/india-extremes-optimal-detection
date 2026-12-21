# Day 16: The NDVI trend, and removing it

Date: Mon 21 Dec 2026 (part 1; the rainfall comparison is added when it is done)

## In one paragraph

Day 15 found a strong upward trend in the NDVI anomaly. Today I mapped it per cell, tested whether it appears in every season, and removed it with a straight-line fit per cell and per season part. The trend is widespread (96% of land cells rise), strongest in the northwest and the Gangetic plain, and present even in the dry pre-monsoon weeks. After removal, the year ranking agrees better with the known monsoon years. The cause of the trend is still unresolved.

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

## 3. What I learned

- A trend in the data can come from several causes at once, and a map and a by-season test can narrow them without settling them.
- Where a trend appears (which regions, which seasons) is evidence about what causes it.
- Removing a trend is a trade-off: it removes the confounder and some real signal with it.
- A check that is true by construction (a zero slope after removing the slope) proves the code, not the science. The ranking of known years is the more useful check.
- (Add your own lines here.)

## 4. Decisions and open questions

| Question | Answer today |
|---|---|
| Handle the NDVI trend? | Yes. Remove a straight line per cell and per season part. |
| Cause of the trend | Open. Likely a mix of crop greening and a broad drift. |
| Central India negative patch | Open. Probably few good pixels there (to test). |
| Does the detrended ranking match known monsoon years? | Looks better; to be checked against our own rainfall data |
| Does NDVI availability depend on rainfall? | Open (from Day 15) |

## 5. Next (rest of Day 16)

- Compare all-India JJAS rainfall of each year with the yearly detrended NDVI value (crude version of the gate: is there any signal?).
- Build rainfall in 16-day windows aligned to the real composite dates.
- First look at rainfall against NDVI anomaly per cell.

## 6. Update and commit

```bash
git status
git add journal docs
git commit -m "Day 16 (part 1): NDVI trend map, season test, detrending"
git push
```

- Add to `docs/glossary.md`: detrending, confounder.
- Add to the data diary: the per-cell, per-season detrending and the trend finding.
- Notebook `05_ndvi_trend_and_rain.ipynb`: commit it only if Kernel, then Restart and Run All, succeeds.
- Optional: save the trend map as `figures/ndvi_trend_map.png` and add `![NDVI trend per decade](../figures/ndvi_trend_map.png)` under "The trend per cell".