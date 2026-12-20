# Day 13: Opening the NDVI test file, fixing the request, and downloading all 20 years

Date done: Sun 20 Dec to Mon 21 Dec 2026

## What I did today

- Downloaded the first test file from AppEEARS and opened it in `notebooks/02_ndvi_first_look.ipynb`.
- Found that **NDVI was missing** from the file (EVI had been ticked instead). Submitted a corrected test request with five layers and downloaded the second file.
- Checked how the values are stored and decoded, plotted one composite, and measured the cloud-flag share in each of the 12 composites of 2010.
- Submitted four full requests (five years each, 1 May to 31 Oct, recurring dates) and downloaded all four files.
- Kept the request records in `docs/appeears/`. Deleted the first test file (no NDVI). Kept the second test file in `data/ndvi_test2/`.

## What I got to know (domain knowledge)

**Terms in this data.**

- **Layer**: one map on a common grid. Each pixel (about 1 km) has several values, one per layer.
- **NDVI, EVI**: two "greenness" numbers computed from the satellite's red and near-infrared brightness. EVI saturates less over dense vegetation.
- **Pixel reliability, VI_Quality**: flags for how far to trust each pixel's value.
- **Composite day of the year**: the day within the 16-day period on which the chosen observation was taken.
- **16-day composite**: for each pixel, MODIS picks the best observation out of about 16 days (least cloud, best viewing angle). If every day was cloudy, it still picks the least bad one, so the map looks complete even when it is not.

**Pixel reliability codes** (confirmed from the lookup file `...pixel-reliability-lookup.csv`):

| Code | Meaning |
|---|---|
| 0 | Good data, use with confidence |
| 1 | Marginal data, useful, but look at other QA information |
| 2 | Snow/ice, target covered with snow/ice |
| 3 | Cloudy data, target not visible, covered with cloud |

**The request that finally worked (test, 2010).**

| Setting | Value |
|---|---|
| Product | MOD13A2.061 (Terra, 1 km, 16-day) |
| Area | Box slightly larger than the IMD grid: lat 6.25 to 38.75, lon 66.25 to 100.25 |
| Dates | 1 May to 31 Oct 2010 (gives 12 composites, starting 23 Apr) |
| Layers | NDVI, EVI, VI_Quality, pixel_reliability, composite_day_of_the_year |
| Format, projection | NetCDF4, Geographic (lat/lon) |
| Result | One file, 434 MB, 12 composites |

**What the file looks like.**

| Item | Value |
|---|---|
| Dimensions | time 12, lat 3901, lon 4081 (about 15.9 million pixels per composite) |
| Pixel size | about 0.0083 degrees (30 arc-seconds), so about 30 x 30 = 900 pixels per 0.25 degree rainfall cell |
| Latitude order | 38.75 down to 6.25 (north to south, opposite to IMD) |
| Decoding | stored as integers; scale factor 0.0001, fill value -3000 turned into NaN, so values are physical (EVI about -0.2 to 1.0) |
| Stale attributes | `valid_min` and `valid_max` are in raw integer units and should be ignored after decoding |
| Dates | stored as `cftime` with a "julian" calendar label; the dates are the true MODIS start dates (12 July = day 193). Build normal dates from year, month, day on Day 14. |
| Memory | one variable for all 12 composites is about 1.5 GB in memory, so load one composite at a time |

**Composite start dates in 2010:** 23 Apr, 9 May, 25 May, 10 Jun, 26 Jun, 12 Jul, 28 Jul, 13 Aug, 29 Aug, 14 Sep, 30 Sep, 16 Oct (days 113, 129, ..., 289; every 16 days from 1 January).

**Cloud flags: the key finding.** Share of pixels flagged cloudy (code 3), whole box, 2010:

| Composite | Cloudy share |
|---|---|
| 23 Apr | 0.02 |
| 9 May | 0.05 |
| 25 May | 0.12 |
| 10 Jun | 0.23 |
| 26 Jun | 0.31 |
| 12 Jul | 0.42 |
| 28 Jul | 0.35 |
| 13 Aug | 0.39 |
| 29 Aug | 0.31 |
| 14 Sep | 0.10 |
| 30 Sep | 0.06 |
| 16 Oct | 0.04 |

In the 12 July composite: 41.5% good, 16% marginal, 0.5% snow or ice, 42% cloudy.

```
Pre-monsoon: clear  ->  June to August: cloudy  ->  September to October: clear again
                            ^
                the satellite sees least exactly when it rains most
```

The map of the 12 July composite looked complete (no gaps over land), because the composite fills a value for every pixel. A complete-looking map can hide poor pixels, so the quality layers matter more than the picture.

**The full download.**

| Request | File size |
|---|---|
| `india_ndvi_2001_2005` | 2.12 GB |
| `india_ndvi_2006_2010` | 2.13 GB |
| `india_ndvi_2011_2015` | 2.13 GB |
| `india_ndvi_2016_2020` | 2.18 GB |
| Total | about 8.6 GB |

Settings are the same as the test, with recurring dates 05-01 to 10-31 and a five-year range for each request. The files sit in `data/ndvi/2001_2005/` and so on (git-ignored). Each file has the same name (`MOD13A2.061_1km_aid0001.nc`), so the folders keep them apart. Splitting into four requests keeps each file near 2 GB, which is easier to open and safer if one request fails. Later they can be opened together with `xr.open_mfdataset`.

## Code (what I ran, in `02_ndvi_first_look.ipynb`)

```python
import xarray as xr
import numpy as np

nd2 = xr.open_dataset("../data/ndvi_test2/MOD13A2.061_1km_aid0001.nc")
print(list(nd2.data_vars))

# Share of cloud-flagged pixels (code 3) in each composite.
pr_all = nd2["_1_km_16_days_pixel_reliability"]
for i, t in enumerate(nd2.time.values):
    p = pr_all.isel(time=i).values
    p = p[~np.isnan(p)]
    print(f"{t.year}-{t.month:02d}-{t.day:02d}  cloudy share {(p == 3).mean():.2f}")
```

Earlier cells (on the first test file) checked the decoding (`evi0.encoding`, min and max, NaN share of 0.34, mostly sea) and plotted one composite with every tenth pixel.

## Output

- Variables in the corrected file: `crs`, EVI, NDVI, VI_Quality, composite_day_of_the_year, pixel_reliability.
- Cloud shares: see the table above.
- Four full files downloaded: about 8.6 GB in total.

## What I learned

- A composite is the best observation per pixel out of about 16 days, so a map can look complete even when many pixels are cloud-contaminated. The quality layers are what tell me which pixels to trust.
- In 2010 the cloud-flagged share of pixels rose from 2% in April to 42% in mid-July and fell to 4% in October. The satellite sees least exactly when it rains most. This is a real limit on the project and belongs in the paper's limitations.
- A one-year test caught a wrong layer choice (EVI instead of NDVI) before I downloaded 20 years. Always check the variable list straight after a download.
- The decoded data is already in physical units (scale 0.0001, fill value to NaN), so the old `valid_min` and `valid_max` attributes are not used.

## Confusions and questions

- How many good pixels will a 0.25 degree cell have in July over Indian land only? To be measured on Day 14.
- Which pixel-reliability codes to keep (0 only, or 0 and 1)? To be decided with data.
- What minimum share of valid pixels should a cell need to count? To be decided with data.

## Mistakes worth remembering

- The first request had EVI but no NDVI. Check the variable list right after the download.
- I deleted the MOD13C1 test file by mistake. It is only needed for a later validation and can be re-downloaded (about 98 MB, granule `A2010193`).

## Tomorrow (Day 14)

- Open the 2001 to 2005 file and confirm the layers.
- Build proper dates from year, month and day.
- Put the NDVI onto the IMD grid (about 900 pixels per cell), apply the quality mask, and measure the valid-pixel share over Indian land.

## Update and commit

```bash
git status
git add journal docs
git commit -m "Day 13: NDVI download complete (2001-2020); request records, ideas, journal"
git push
```

The notebook `02_ndvi_first_look.ipynb` is not committed yet, because its early cells open a file that was deleted. Day 14 will use a clean notebook. Nothing is due for the README, profile README or CV.