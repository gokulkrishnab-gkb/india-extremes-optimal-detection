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

<h3>Estimated download size</h3>

<table>
  <thead>
    <tr><th>Case</th><th>Files</th><th>Size</th></tr>
  </thead>
  <tbody>
    <tr><td>Whole year, 20 years, global</td><td>23 &times; 20 = 460</td><td>about 45 GB</td></tr>
    <tr><td>Monsoon season plus a few windows either side (about 10 per year), global</td><td>about 200</td><td>about 20 GB</td></tr>
    <tr><td>India subset, if the site allows it</td><td>same files</td><td>much smaller (to be checked)</td></tr>
  </tbody>
</table>

<h3>Things to watch</h3>

<ul>
  <li>The quality numbers in the metadata (28% missing, 70% interpolated) describe the whole globe, including ocean and ice. They say little about India. I will check the quality layer myself on Day 14.</li>
  <li>HDF4 may need an extra Python package, or the subset may need to come as GeoTIFF or NetCDF. Nothing installed yet.</li>
</ul>
## Confusions and questions to ask
- 

## Tomorrow (Day 12)
Search application deadlines and verify group pages, with Claude. Bring the five real job or PhD adverts if you can find any, and note what each one asks for.