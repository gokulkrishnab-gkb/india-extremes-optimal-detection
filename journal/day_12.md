# Day 12: First NDVI request (AppEEARS test, 2010)

Date done: Sun 20 Dec 2026

## What I did today

- Decided to defer the deadline search and group-page checks until after Milestone 3 (Tue 2 Feb). Outreach emails move from Day 21 to after M3.
- Added the new names (IISc professors, Dr. Sreeparvathy Vijay at IIT Madras) to `docs/targets_and_outreach.md` as unverified.
- Chose the route for getting NDVI: **MOD13A2 (1 km, 16-day) through AppEEARS, cropped to India** (route B).
- Submitted a one-year test request in AppEEARS. Status when I last looked: **Pending**.
- No Python today.

## What I got to know (domain knowledge)

**Why a test request first.** A request for all 20 years could be many GB. A one-year test tells me the file sizes, the waiting time and the file layout before I commit to the big request.

**The request I submitted.**

| Setting | Value |
|---|---|
| Name | `india_ndvi_test_2010` |
| Type | Area Sample |
| Area | A box slightly bigger than the IMD grid: lat 6.25 to 38.75, lon 66.25 to 100.25 |
| Dates | 1 May 2010 to 31 Oct 2010 (monsoon season plus margin) |
| Product | MOD13A2.061 (Terra, 1 km, 16-day) |
| Layers | NDVI, pixel reliability, composite day of the year |
| Format | NetCDF4 |
| Projection | Geographic (latitude/longitude, WGS84) |

**The three layers, in simple words.**

- **NDVI**: the vegetation greenness number I will actually analyse.
- **Pixel reliability**: a quality flag for each pixel (good, marginal, cloudy, snow/ice, no data). I will use it to throw away bad pixels before averaging.
- **Composite day of the year**: each 16-day composite picks the best observation for each pixel, and this layer says on which day that observation was taken. It may let me recover some timing inside the 16-day window. Not yet checked.

**Projection.** MODIS 1 km data is stored on a sinusoidal grid (pixels are equal-area, but the map looks bent). The IMD rainfall is on a plain latitude/longitude grid. Asking AppEEARS for "Geographic" means it reprojects the data to latitude/longitude for me, so the two grids can be lined up. Reprojection slightly changes the values (the site warns about this).

**Why 1 km instead of the 0.05 degree product.** MOD13C1 (0.05 degree) is built by averaging MOD13A2 onto a coarse grid. It can only be downloaded as whole global files (no cropping, about 58 GB for all 614 files). MOD13A2 can be cropped to India in AppEEARS and gives me the quality layer per 1 km pixel, so I can remove bad pixels before averaging to the 0.25 degree rainfall cell. Same measurement, different packaging.

**Request flow in AppEEARS.**

```
Submit request  ->  Pending  ->  Processing  ->  Complete (email arrives)
                                                      |
                                    Explore page: list of files + sizes
                                                      |
                                         Download (Day 13)
```

## Code

None today.

## Output

- Request submitted: 20 Dec 2026, 12:42 pm IST. Status: Pending.
- Result (fill in when complete): number of files ____, sizes ____, time taken ____.

## What I learned

- (Write 2 to 4 lines in your own words. Suggestions: why I tested one year first; why I chose to crop at the source; what the pixel reliability layer is for.)

## Confusions and questions

- Does a NetCDF4 output give one file per layer for the whole date range, or one file per composite? To be seen when the request completes.
- Is the full 20-year request too big for AppEEARS in one go? Decide after seeing the test.

## Tomorrow (Day 13)

- Check the request finished. Look at the file list and sizes.
- Download the test files into `data/ndvi_test/` (git-ignored) and open one.
- Decide the full request: all 20 years at once, or in chunks.

## Update and commit

```bash
git status
git add journal docs
git commit -m "Day 12: first NDVI request in AppEEARS; defer outreach to after M3"
git push
```

Also edit by hand before committing:
- `docs/timeline.md`: Day 21 changes to "outreach deferred until after M3".
- `docs/update_triggers.md`: same change.
- `docs/targets_and_outreach.md`: new names added as unverified.

Nothing is due for the README, profile README or CV.