# Day 14: NDVI onto the IMD rainfall grid, with a quality mask

Date done: Mon 21 Dec 2026

## In one paragraph

The rainfall data (IMD) and the vegetation data (MODIS NDVI) sit on different grids. Today I put the NDVI onto the rainfall grid. For every 0.25 degree rainfall cell and every 16-day composite, I averaged the NDVI pixels inside the cell, using only the pixels the satellite flagged as trustworthy, and I stored how many pixels were used. The two datasets are not combined yet: they now share cell coordinates, and the matching in time comes on Day 16. The main finding is that in the core monsoon (10 June to 28 August) a large part of India has little or no usable NDVI.

## 1. The pipeline

```mermaid
flowchart TD
    A["Four NDVI files<br/>MODIS 1 km, 16-day, May to Oct<br/>2001 to 2020"] --> B["1. Open lazily<br/>read the structure only"]
    B --> C["2. Fix the time axis<br/>ordinary dates, drop the leap-year extra,<br/>add a day-of-year label"]
    C --> D["3. Align the grids<br/>crop to 129 x 135 blocks of 30 x 30 pixels"]
    D --> E["4. Quality mask<br/>strict: code 0, loose: codes 0 and 1"]
    E --> F["5. Block average<br/>mean NDVI of kept pixels and count of kept pixels"]
    F --> G["6. Flip latitude and use the IMD cell coordinates"]
    G --> H["7. Check coverage over the<br/>4,964 Indian land cells"]
    I["IMD rainfall grid<br/>129 x 135 cells"] --> J["Land mask<br/>4,964 cells that have rainfall data"]
    J --> H
    G --> K["8. Run on all four files and save<br/>ndvi_imd_YYYY_YYYY.nc"]
    H --> L["Finding: little good NDVI<br/>in the core monsoon"]
    style L fill:#fdecea,stroke:#c0392b,color:#000
```

## 2. Each step: what, why, check

### Step 1: Open the file lazily

- **What:** `xr.open_dataset(path, chunks=...)` reads only the structure (dimensions, names, attributes). The numbers are read when a later line asks for them.
- **Why:** one file is 2 GB on disk and more in memory.

### Step 2: Fix the time axis

Three separate things happened here. Only the first is about the calendar.

| Problem | What I found | Fix |
|---|---|---|
| The file labels its calendar "julian" | The year, month and day numbers are the true Gregorian dates (12 July 2010 for day 193, same as the granule metadata). Only the label is misleading. | Rebuild ordinary dates from the year, month and day numbers. No date moves; only the container changes. |
| Leap years add a 13th composite | In a leap year, day 305 is 31 October, so the composite starting there overlaps our end date and is delivered (2004, 2008, 2012, 2016, 2020). In a normal year day 305 is 1 November, so it is never delivered. | Drop the composite starting on day 305. Every year keeps the same 12 composites (days 113 to 289), and a day-305 average would rest on only 5 of 20 years. |
| The same composite falls on different dates in leap years | Composites start on fixed day numbers. Composite 193 is 12 to 27 July in a normal year and 11 to 26 July in a leap year. | Add the day number (`doy`) as a label, so anomalies compare the same composite across years. |

Notes:
- "Julian" is used in two unrelated senses. The Julian calendar is the old calendar (13 days behind ours now). The MODIS "Julian day" is just the day of the year. The file's label is probably a mix-up of the two; I have not confirmed that.
- In a leap year the day-305 composite covers 31 October to mid-November. Only 31 October lies in our season, so what is lost is one day, and the other 15 days are November, which we never wanted.
- No removal of 29 February is needed: it lies outside both the NDVI window (May to October) and the rainfall window (June to September).
- Composite days of 2010: 113, 129, 145, 161, 177, 193, 209, 225, 241, 257, 273, 289 (23 Apr to 16 Oct).

A timeline for a normal year and a leap year is in `figures/timeline_normal_vs_leap.png`:

![Composites in a normal year and a leap year](../figures/timeline_normal_vs_leap.png)

### Step 3: Align the grids

- **What:** the NDVI grid has 1/120 degree pixels, and 0.25 / (1/120) = 30, so one rainfall cell is exactly 30 x 30 = 900 pixels. I cropped the NDVI array to 3870 x 4050 pixels (129 x 135 blocks of 30 x 30), starting at row 16 and column 15.
- **Why those starts:** the IMD cell edges lie 0.125 degree (15 pixels) inside the box I requested. My first guess for the latitude start (row 15) was one pixel off; I measured it (offset 0.0083 degree, the same at south, middle and north) and moved the start to row 16. After that both offsets were about 1e-9 degree.
- **No partial pixels:** after the crop, every pixel lies wholly inside one cell. The only resampling was done by AppEEARS (from the sinusoidal MODIS grid to a regular latitude/longitude grid); our step only groups pixels. The resampling method has not been checked yet (see `appeears_README.md`).

### Step 4: Quality mask

| Pixel reliability code | Meaning |
|---|---|
| 0 | Good data, use with confidence |
| 1 | Marginal data, useful, but look at other QA information |
| 2 | Snow/ice |
| 3 | Cloudy, target not visible |

- **Strict mask:** keep code 0. **Loose mask:** keep codes 0 and 1. A pixel with no NDVI value is always dropped.
- **Why it matters:** cloud-contaminated pixels have low NDVI. Heavy rain comes with cloud, so averaging everything would make NDVI look low around heavy rain even if the vegetation had not changed. That would be a fake signal.
- **Marginal pixels** are probably mixed with something else (thin cloud, haze, shadow), so they can pull a mean down. I have not measured this yet; I can compare the strict and loose means on Day 15.

### Step 5: Block average

```mermaid
flowchart LR
    P["900 pixels in one rainfall cell<br/>NDVI and reliability code"] --> M["Mask: keep trusted pixels<br/>for example 520 of 900"]
    M --> N["Count = 520"]
    M --> S["Sum of the 520 NDVI values"]
    S --> V["Mean = sum divided by 520"]
    N --> V
    V --> O["Stored per cell and composite:<br/>mean NDVI and count"]
    N --> O
```

- **Divide by the count of kept pixels, not by 900.** Dividing by 900 would treat the ignored pixels as NDVI 0 (for example 312 / 900 = 0.35 instead of 312 / 520 = 0.60).
- **Keep the count:** a mean of 520 pixels is solid; a mean of 3 pixels is not. The count lets me ignore thin cells later.
- **Caveat (clear-sky bias):** the good pixels are the clear places and times. They may not represent the whole cell.

### Step 6: Flip latitude and use the IMD coordinates

- MODIS lists latitude north to south, IMD south to north. Without the flip, the first row of NDVI (Kashmir) would sit against the first row of rainfall (Kerala), with no warning.
- I attach the exact IMD cell centres as coordinates, so that matching by label (for example `sel(lat=22.25)`) is exact.
- **Check (to do):** plot one composite and confirm that the peninsula points down.

### Step 7: Coverage over Indian land

- The land mask is the 4,964 IMD cells that ever have a value (saved in `data/imd_land_mask.nc`). The NDVI box also covers sea and other countries, which do not matter here.
- Yardstick: share of cells with at least 450 (half of 900) good pixels. It is a convenient benchmark, not a rule.

### Step 8: Run on all four files

- One function repeats steps 2 to 6 for each file and saves `data/ndvi_imd/ndvi_imd_YYYY_YYYY.nc` (four files of about 24 MB, 60 composites each, 240 in total). Each file holds `ndvi_strict`, `ndvi_loose`, `n_strict` and `n_loose`, shape (60, 129, 135).

## 3. Where the two datasets stand

```
IMD rainfall:   daily,      on 129 x 135 cells
NDVI (today):   per 16 days, on the SAME 129 x 135 cells (mean of kept pixels + count)
Still to do:    match them in time (rainfall of the days inside each composite). Day 16.
```

## 4. Results

**One composite, 12 July 2001 (Indian land, strict mask):**

| Measure | Value |
|---|---|
| Land cells with zero good pixels | 2,437 of 4,964 (49%) |
| Cells with at least half the pixels good | 16% |
| Quartiles of good pixels per cell | 0, 2, 190 |

**All 12 composites of 2001** (share of land cells; loose = codes 0 and 1):

| Start day | Date | Strict, at least 450 good | Strict, none | Loose, at least 450 good | Loose, none |
|---|---|---|---|---|---|
| 113 | 23 Apr | 0.87 | 0.03 | 0.95 | 0.00 |
| 129 | 9 May | 0.88 | 0.01 | 0.97 | 0.00 |
| 145 | 25 May | 0.70 | 0.04 | 0.89 | 0.00 |
| 161 | 10 Jun | 0.21 | 0.37 | 0.44 | 0.28 |
| 177 | 26 Jun | 0.17 | 0.44 | 0.30 | 0.20 |
| 193 | 12 Jul | 0.16 | 0.49 | 0.29 | 0.17 |
| 209 | 28 Jul | 0.19 | 0.30 | 0.39 | 0.06 |
| 225 | 13 Aug | 0.28 | 0.24 | 0.53 | 0.01 |
| 241 | 29 Aug | 0.51 | 0.10 | 0.85 | 0.01 |
| 257 | 14 Sep | 0.75 | 0.02 | 0.93 | 0.00 |
| 273 | 30 Sep | 0.57 | 0.06 | 0.84 | 0.00 |
| 289 | 16 Oct | 0.88 | 0.01 | 0.97 | 0.00 |

```
good NDVI coverage over India (strict mask)

 Apr-May   ############################  high (70-88%)
 Jun-Aug   #####                         low  (16-28%)    <- core monsoon
 Sep-Oct   ######################        recovering (51-88%)
```

**Across all 20 years** (mid-July composite, day 193, share of land cells with at least 450 good pixels):
- strict: 0.08 to 0.27, average about 0.18
- loose: 0.21 to 0.72, average about 0.41

So the poor strict coverage in mid-July is robust (it never exceeds 0.27 in any year), and the loose coverage varies a lot from year to year. Whether clearer years are weaker monsoons is a guess I have not tested.

## 5. What I learned

- Two datasets on different grids can be combined by averaging the finer grid inside each coarse cell, but I must also keep the count of valid pixels.
- A 16-day composite picks the best observation per pixel, so a map can look complete while many pixels are filled-in cloud. The quality layer tells me what to trust.
- Satellite NDVI is least available when it rains most: in the core monsoon about half of India has no good pixel on a typical mid-July composite.
- A calendar label can be wrong while the numbers are right. I keep the numbers and rebuild the container.
- When I assumed where the grids line up, I was one pixel off in latitude. Measuring the offset was better than assuming it.
- (Add your own lines here.)

## 6. Decisions and open questions

| Question | Today's answer |
|---|---|
| Which mask for now? | Loose (codes 0 and 1) as the working choice. Strict results are saved alongside. |
| Minimum good pixels per cell? | Not decided. Decide with data on Day 15. |
| Why are pixels marginal? | Not checked. The VI_Quality bits will tell. |
| Do marginal pixels bias NDVI low? | Not measured. Compare strict and loose means on Day 15. |
| Resampling method used by AppEEARS? | Not checked. Look in `appeears_README.md`. |
| Is the vegetation response testable in June to August? | Probably only in parts of India. The Day 16 gate will show. |

## 7. Mistakes worth remembering

- I assumed the latitude offset was half a pixel; it was one full pixel. Measuring it fixed it.
- A placeholder path in a cell was read literally and gave a file-not-found error. The IMD files are in `data/data`.
- The first request had no NDVI (Day 13). Always check the variable list after a download.

## 8. Tomorrow (Day 15)

- Plot one saved composite to confirm the orientation (peninsula pointing down).
- Decide the minimum good-pixel count and the mask.
- Compute NDVI anomalies: for each cell and composite day, the difference from the 20-year average for that same composite day.
- Optional: compare the strict and loose means to test for a marginal-pixel bias.

## 9. Update and commit

```bash
git status
git add journal docs figures
git commit -m "Day 14: NDVI averaged onto the IMD grid with quality masks; coverage findings"
git push
```

- Copy `timeline_normal_vs_leap.png` into `figures/` before committing, so the image in section 2 shows.
- Add these rows to `docs/glossary.md`: Gregorian calendar, Julian calendar, Julian day (MODIS: day of the year), mask, clear-sky bias.
- Add a short NDVI section to the data diary: product, layers, composite days, reliability codes, the cloud and coverage findings, and the processing steps.
- The notebook `03_ndvi_on_imd_grid.ipynb` can be committed once it runs from top to bottom (Kernel, then Restart and Run All). Otherwise leave it out.

Nothing is due for the README, profile README or CV. The next trigger is Milestone 2 (Day 19).