# Day 11: NASA Earthdata account, and a test download of one NDVI file

Date done: 

## What I did today
- Created a NASA Earthdata account.
- Found the NDVI product and checked the size of one file and the download options.
- Downloaded one test file. No Python today.

## Steps

1. **Create the account.** On NASA's official Earthdata Login page, register (it is free). Keep the password private: do not put it in the repository, a notebook or a chat.
2. **Find the product.** Open Earthdata Search, search for `MOD13C1`, and choose "MODIS/Terra Vegetation Indices 16-Day L3 Global 0.05Deg CMG V061".
3. **Look at the dates.** Set the time range to 1 to 31 July 2010. Write down the composite dates in the file names (the three digits after the year are the day of the year).
4. **Check the size.** Note the size shown for one file.
5. **Check the options.** Does the page offer a way to download only India (spatial subsetting)? Also look at NASA's AppEEARS service: does it list this product, and does it let me choose an area and a date range? Write down yes or no for each.
6. **Download one file**, the composite that starts on day 193 of 2010 (about 12 July), into `data/ndvi/` (the `data/` folder is ignored by git). Then in the terminal: `ls -lh data/ndvi`.
7. **Fill in the notes below.**

<h3>What I found (test file, MOD13C1 v6.1)</h3>

<table>
  <thead>
    <tr><th>Item</th><th>Value</th><th>What it means</th></tr>
  </thead>
  <tbody>
    <tr><td>File name</td><td><code>MOD13C1.A2010193.061.2021169013901.hdf</code></td><td><code>A2010193</code> = year 2010, day 193. <code>061</code> = version 6.1. The last number is the production date.</td></tr>
    <tr><td>Composite window</td><td>12 July to 27 July 2010</td><td>16 days. Day 193 is 12 July in a non-leap year.</td></tr>
    <tr><td>Next composite</td><td>Starts 28 July (day 209)</td><td>Windows run back to back, 16 days apart, and reset each 1 January. Only one file seen so far, so the full sequence is not yet confirmed.</td></tr>
    <tr><td>File size</td><td>98.4 MB</td><td>Global file.</td></tr>
    <tr><td>Format</td><td>HDF4 (<code>.hdf</code>)</td><td>May not open with <code>netcdf4</code>. To be tested on Day 13.</td></tr>
    <tr><td>Coverage</td><td>Whole globe (-180 to 180, -90 to 90)</td><td>No India subset in this file.</td></tr>
    <tr><td>Subsetting to India</td><td>Earthdata Search: ____ &nbsp; AppEEARS: ____</td><td>To be filled in by me.</td></tr>
  </tbody>
</table>

### Subsetting options
- Earthdata Search, MOD13C1: no. "No customization options are available"; only whole global files.
  Full set of 614 granules = 58.3 GB.
- AppEEARS: does NOT list MOD13C1 (the 0.05 degree product). It lists MOD13A1 (500 m),
  MOD13A2 (1 km), MOD13A3 (1 km monthly) and MOD13Q1 (250 m).
- MOD13A2.061 (1 km, 16-day) is in AppEEARS and has 11 layers. Confirmed present:
  _1_km_16_days_NDVI, pixel_reliability, composite_day_of_the_year. Output formats: GeoTIFF (default) or NetCDF4. A projection must be chosen
(AppEEARS reprojects from the native sinusoidal grid). To decide on Day 13.

### Decision (to settle on Day 13)
Same NDVI source. Two ways to get it:
A. MOD13C1 whole files from Earthdata: about 19 GB for the monsoon-season files, HDF4 format.
B. MOD13A2 from AppEEARS, cropped to India: small download, quality layer usable per pixel
   before averaging; we average to the 0.25 degree rainfall grid ourselves.
Leaning towards B. Not tested yet.

### What I learned
- MOD13C1 is MOD13A2 averaged to a coarse grid. Same measurement, different resolution.
- A site that offers a product does not always offer cropping for it.
- Always check file size and options before downloading.


## Tomorrow (Day 12)
Search application deadlines and verify group pages, with Claude. Bring the five real job or PhD adverts if you can find any, and note what each one asks for.