# Data diary: IMD gridded rainfall

*Items marked **(verify)** come from memory or general knowledge, not from checks on the data. Confirm them against the IMD documentation and Pai et al. (2014) before using them in a paper.*

## Identity

**Dataset:** IMD gridded daily rainfall, 0.25 degree

**Producer:** India Meteorological Department (IMD), Pune. Source URL in the file attributes: https://imdpune.gov.in/

**Key reference:** Pai et al. (2014), *Mausam* **(verify exact citation)**

**Access:** Python package `imdlib`. Files downloaded for 2001-2020. The xarray conversion is stamped 2026-12-07 in the file history attribute.

## How it is made

Daily rainfall measured at rain-gauge stations across India is interpolated onto a regular 0.25 x 0.25 degree grid over land **(verify interpolation method and number of stations in Pai et al. 2014)**.

## What is in the data (checked)

| Property | Value |
|---|---|
| Variable | `rain`, dimensions (time, lat, lon) |
| Period used | 2001-01-01 to 2020-12-31 (7305 days) |
| Grid | 129 lat x 135 lon = 17,415 cells |
| Latitude / longitude range | 6.5 to 38.5 N, 66.5 to 100.0 E, step 0.25 |
| Units | mm/day |
| Dtype | float64 (about 1 GB in memory for 2001-2020) |
| CRS | EPSG:4326 (latitude/longitude, WGS84) |
| Min / max daily value | 0.0 / 822.06 mm/day |

## Missing values (checked)

- 12,451 of 17,415 cells are NaN (71.5%), leaving **4,964 valid land cells**.
- The NaN count is 12,451 on every day.
- Stricter test: cells NaN on every day = 12,451; cells NaN on at least one day = 12,451; cells NaN on some days but not all = 0.
- Conclusion: the NaN cells are a **fixed land mask** (ocean and areas outside India). Every valid cell has all 7305 days. No date-dependent missing data.
- No -999 fill values remain after conversion (min = 0.0).

## Known limitations and biases

- Gauge density varies, and is sparse in hills, the Himalaya and the Northeast, so interpolated values there are less reliable **(verify)**.
- Interpolation smooths extremes: the grid value for the Mumbai event of 2005-07-27 is 732.5 mm, while I recall a station peak of roughly 940 mm **(verify)**.
- Land only: ocean cells have no data.
- The number of stations has changed over time, which can affect long-term trends **(verify)**.
- Quality is not uniform: a valid cell can be estimated from distant stations, even though it has no missing days.
- Time convention: IMD's daily total probably ends at 08:30 IST, so it does not align with calendar days or with UTC-based products such as ERA5 and IMERG **(verify)**. The Mumbai event appears on 27 July in the grid, which is consistent with this.

## Data quality note: large values

The ten largest single-cell daily values (2001-2020):

| Date | mm | Location (lat, lon) | My assessment |
|---|---|---|---|
| 2001-10-06 | 822.1 | 22.25, 79.00 (central India) | Suspicious, and outside JJAS |
| 2005-07-27 | 732.5 | 19.25, 72.75 (Mumbai area) | Real event |
| 2014-07-08 | 711.1 | 25.25, 91.25 (Meghalaya) | Plausible |
| 2001-07-27 | 692.9 | 25.25, 91.25 (Meghalaya) | Plausible |
| 2015-08-19 | 679.2 | 25.25, 91.25 (Meghalaya) | Plausible |
| 2016-05-28 | 673.7 | 21.25, 81.25 (Chhattisgarh) | Suspicious (pre-monsoon, near-identical to the next) |
| 2016-05-27 | 673.0 | 21.25, 81.25 (Chhattisgarh) | Suspicious |
| 2005-07-05 | 663.1 | 29.25, 80.00 (Kumaon foothills) | Plausible |
| 2004-09-22 | 644.8 | 27.00, 80.50 (Uttar Pradesh) | Uncertain |
| 2001-08-09 | 639.3 | 21.25, 79.50 (Vidarbha) | Suspicious |

The region names and assessments are from general knowledge, not from records I checked, so **(verify)**.

**Detail on 2001-10-06 (22.25 N, 79.0 E):** the cell received 19.0, 490.2, 315.4, 277.5, 28.5 and 822.1 mm on 1 to 6 October (about 1,950 mm in six days), then 0.2, 0.5, 0.0 and 0.6 mm. The 3x3 neighbourhood on 6 October ranged from 3.6 to 822.1 mm with a sharp single peak (about 16 mm one cell to the south). This pattern is consistent with a single station reading spread by interpolation, but that is a hypothesis.

**Treatment:** values are **not removed**. Percentile thresholds and counts of days above them are robust to isolated outliers, so the baseline is unaffected. Magnitude-based analyses (means, totals, intensity trends, ML regression) could be pulled by them. Plan: cross-check these dates against GPM IMERG and ERA5 in a later week.

## Season check (JJAS)

- All-India area-weighted mean rainfall by day of year, 2001-2020 (from the notebook): low in winter, a steep rise around days 150-170, a peak of roughly 9-10 mm/day around days 190-220, and back near 1 mm/day by about day 300 (read by eye from the plot).
- JJAS (122 days) holds **75.8%** of annual all-India rainfall; 15 May to 15 Oct (154 days) holds **83.1%**.
- Implication: JJAS is a reasonable national baseline. Which regions it fits poorly (the far north, the southeast) is still to be checked cell by cell.

## Planned baseline definition (not yet computed in the notebook)

- Season: JJAS (June to September), 122 days per year, 2,440 days per cell over 2001-2020.
- Percentile: 95th, computed per grid cell, on wet days only (rain of 1 mm or more). The all-days version is computed for comparison.
- Counts days above the threshold, not multi-day events.
- Wet days (rain of 1 mm or more) per JJAS land cell (2,440 days each): min 0, median 1094, max 2266; 10 land cells have fewer than 200 wet days (their wet-day 95th percentile will be noisy or undefined).
- Median 95th percentile of JJAS rainfall across land cells: 31.0 mm/day (all days), 46.2 mm/day (wet days only). The wet-day threshold is higher in every cell.
- Closure test: the all-days threshold is exceeded on 4.99% of JJAS days; the wet-day threshold on 2.27% of all days (5.05% of wet days), as the definitions require.
- Extreme days per JJAS season (wet-day 95th percentile): mean over land cells 2.77; the 20-season mean per cell ranges from 0.0 (the cell with no wet days) to 5.7; the all-India mean by season ranges from 2.09 to 3.44 (about ±25% around 2.77).
- The mean number of extreme days per season is almost exactly proportional to the number of wet days (correlation 1.0), because about 5% of each cell's wet days are extreme by construction. The count reflects how often it rains, not how intense the rain is.
- All-India mean extreme days per season, 2001-2020: slope 0.16 per decade (standard error 0.014 per year, p = 0.264). No detectable trend; exploratory only (20 points, year-to-year swings of about ±25%).
- Trend per cell (5% test): 572 of 4,964 land cells (11.5%) pass, against about 248 expected by chance with no trend; 55.9% of cells have a positive slope. The strongest trends (about ±4 days per decade) are blocks of adjacent cells in the Northeast and Himalayan foothills, probably gauge-network or interpolation artefacts (to be checked). Exploratory only.

## Why I use it here

It is the standard gauge-based reference for Indian rainfall, so it is the natural baseline for conventional percentile-based extreme-event definitions.

## Still to verify

- [ ] Interpolation method, station count, and start year of the dataset (Pai et al. 2014)
- [ ] Definition of the rainfall day (end time of the 24-hour total)
- [ ] Exact citation
- [ ] Region names and plausibility of the large values
- [ ] Station peak for the Mumbai event
- [ ] Cross-check suspicious dates with IMERG and ERA5
