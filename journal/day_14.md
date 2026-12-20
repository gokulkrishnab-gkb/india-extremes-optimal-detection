# Day 14: NDVI onto the IMD rainfall grid, with a quality mask

Date done: Mon 21 Dec 2026

## What I did today, in one paragraph

The rainfall data (IMD) and the vegetation data (MODIS NDVI) sit on different grids. To compare them I put the NDVI onto the rainfall grid: for every 0.25 degree rainfall cell and every 16-day composite I averaged the 30 x 30 = 900 NDVI pixels inside the cell, using only pixels the satellite marked as trustworthy. I also counted how many trustworthy pixels each cell had, because a mean of 3 pixels is not as reliable as a mean of 700. The main finding: during the core monsoon (10 June to 28 August) a large part of India has few or no usable NDVI pixels.

## The whole pipeline as a flowchart

```
 MODIS NDVI files (4 files, 2001-2020)                IMD rainfall (0.25 degree grid)
 1 km pixels, 16-day composites, May-Oct              129 x 135 cells, 4,964 land cells
            |                                                    |
            v                                                    |
 [1] OPEN each file lazily (nothing loaded yet)                  |
            |                                                    |
            v                                                    |
 [2] FIX THE TIME AXIS                                           |
     - dates rebuilt from year/month/day                         |
       (the file's "julian" label is misleading)                 |
     - leap years add a composite starting 31 Oct                |
       (day 305): drop it -> 60 composites per file              |
     - label each composite by day-of-year                       |
            |                                                    |
            v                                                    |
 [3] ALIGN THE GRIDS                                             |
     0.25 / (1/120) = 30 pixels per cell side                    |
     crop to 129 x 30 rows and 135 x 30 columns                  |
     (lat starts at row 16, lon at column 15,                    |
      found by measuring the offsets)                            |
            |                                                    |
            v                                                    v
 [4] QUALITY MASK (pixel_reliability layer)             [8] LAND MASK from IMD
     strict: keep code 0 (good)                              4,964 cells that ever have a value
     loose : keep codes 0 and 1 (good + marginal)            saved to data/imd_land_mask.nc
            |                                                    |
            v                                                    |
 [5] BLOCK-AVERAGE every 30 x 30 block                           |
     for each mask:                                              |
       - mean NDVI of the kept pixels                            |
       - number of kept pixels (0 to 900)                        |
            |                                                    |
            v                                                    |
 [6] FLIP latitude (MODIS goes north to south,                   |
     IMD south to north) and use IMD cell centres                |
            |                                                    |
            +----------------------------+-----------------------+
                                         |
                                         v
                    [7] CHECK COVERAGE over Indian land cells
                        one composite first (12 July 2001),
                        then all 12 composites of 2001
                                         |
                                         v
                    [9] RUN ON ALL FOUR FILES and SAVE
                        data/ndvi_imd/ndvi_imd_YYYY_YYYY.nc
                        4 variables per file: ndvi_strict, ndvi_loose,
                                              n_strict, n_loose
                        shape (60 composites, 129, 135) each
```

## Each step, with the reason

| Step | What the code did | Why it was needed |
|---|---|---|
| 1. Open lazily | `xr.open_dataset(path, chunks=...)` | One file is 2 GB on disk and more in memory. Lazy opening reads only the structure. |
| 2. Fix the time axis | Rebuilt dates from year, month, day. Dropped composites starting after day 289. Added a day-of-year label. | The file stores dates with a "julian" calendar label, which could shift them by two weeks if used literally. In leap years day 305 falls on 31 October, so AppEEARS added an extra composite (61 instead of 60). Labelling by day-of-year makes "the composite starting on day 193" the same thing in every year. |
| 3. Align the grids | Cropped to 3870 x 4050 pixels = 129 x 135 blocks of 30 x 30 | The NDVI pixel is 1/120 degree, so one 0.25 degree cell holds exactly 30 x 30 pixels. I first guessed a latitude start of row 15; the measured offset was exactly one pixel, so the start moved to row 16. Longitude was already exact. After the fix both offsets were about 1e-9 degrees. |
| 4. Quality mask | Strict: reliability code 0. Loose: codes 0 and 1. | A 16-day composite fills a value in every pixel, even where every day was cloudy, so the map looks complete. Only the reliability layer says which pixels are real. |
| 5. Block average | Mean NDVI over the kept pixels, plus a count of kept pixels | The count tells me how much to trust each cell's mean. |
| 6. Flip latitude | Reversed the latitude order and assigned IMD cell centres | So the NDVI cells and rainfall cells have identical coordinates and can be compared directly. |
| 7. Land mask | Saved the 4,964 IMD land cells to a small file | Neighbouring countries and the sea are not in IMD, so coverage must be measured over Indian land only. |
| 8. Coverage check | Counted good pixels per land cell | To find out how usable the NDVI actually is. |
| 9. Run on all files | A function that does steps 2 to 6 for each file, saving the result | The result is small (about 35 MB per file) and is the input to Day 15. |

## Pixel reliability codes (confirmed from the lookup file)

| Code | Meaning |
|---|---|
| 0 | Good data, use with confidence |
| 1 | Marginal data, useful, but look at other QA information |
| 2 | Snow/ice, target covered with snow/ice |
| 3 | Cloudy data, target not visible, covered with cloud |

## Results

**One composite (12 July 2001, Indian land, strict mask):**

| Measure | Value |
|---|---|
| Land cells | 4,964 |
| Cells with zero good pixels | 2,437 (49%) |
| Cells with at least half the pixels good (>= 450 of 900) | 16% |
| Quartiles of good pixels per cell | 0, 2, 190 |

**All 12 composites of 2001** (share of land cells; "loose" = codes 0 and 1):

| Composite start (day) | Date | Strict, >= 450 good | Strict, none | Loose, >= 450 good | Loose, none |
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
good NDVI coverage over India (strict mask, share of cells with >= half the pixels good)

 Apr-May   ############################  high (70-88%)
 Jun-Aug   #####                         low  (16-28%)    <- core monsoon
 Sep-Oct   ######################        recovering (51-88%)
```

**Output files** (cell 11 and cell 12): one file per five-year block, 60 composites each, with the four variables `ndvi_strict`, `ndvi_loose`, `n_strict`, `n_loose` on the IMD grid. Result of the run: ____ (paste the four printed lines).

## What I learned

- Two datasets on different grids can be combined by averaging the finer grid inside each coarse cell, but I must also keep the count of valid pixels, because the mean alone hides how little data it rests on.
- A composite map can look complete while most of it is filled-in cloud. The quality layer is what tells me what to trust.
- The core monsoon is exactly when NDVI is least available. Strict masking leaves about half of India with no good pixel at all on 12 July 2001. Including marginal pixels helps a lot (17% with none instead of 49%), but marginal data needs a closer look through the VI_Quality layer.
- When I assumed where the grids line up and measured the offset, I was wrong by one pixel in latitude. Measuring and then correcting is better than assuming.
- (Add your own lines here.)

## Decisions made, and what is still open

| Question | Today's answer |
|---|---|
| Which mask for now? | Loose (codes 0 and 1) as the working choice. Strict results are saved alongside. |
| Minimum good pixels per cell to trust a mean? | Not decided. Decide with data on Day 15. |
| Why are pixels marginal? | Not checked. The VI_Quality bits will tell (cloud, aerosol, shadow, and so on). |
| Is the pattern the same in other years? | Only 2001 checked. The full files let me check on Day 15. |
| Is the vegetation response testable in June to August? | Probably only in parts of India. This is what the Day 16 gate is for. |

## Mistakes and corrections worth remembering

- I assumed a latitude offset of about half a pixel, but the measured offset was one pixel. I measured it, then shifted the crop by one row.
- A placeholder path in a cell was read literally and gave a file-not-found error. The real folder is `data/data`.
- The first request had no NDVI (Day 13). A short check of the variable list catches that.

## Tomorrow (Day 15)

- Check the four saved files and the pattern of coverage across all years.
- Decide the minimum good-pixel count and the mask.
- Compute NDVI anomalies: for each cell and composite day, the difference from the average of the same composite across the 20 years.
- Optional: compare the result with NASA's own 0.05 degree product for 12 July 2010 (needs the MOD13C1 file re-downloaded).

## Update and commit

```bash
git status
git add journal
git commit -m "Day 14: NDVI averaged onto the IMD grid with quality masks; coverage findings"
git push
```

Also:
- Add a short section to the data diary (or create `data_diary_NDVI.md`): product, layers, composite dates, reliability codes, cloud and coverage findings, and the processing steps above.
- The notebook `03_ndvi_on_imd_grid.ipynb` can be committed once it runs from top to bottom without errors (Kernel, then Restart and Run All, if the run time is acceptable). Otherwise leave it out and tell me.

Nothing is due for the README, profile README or CV. The next trigger is Milestone 2 (Day 19).