# Glossary: abbreviations and domain terms

A reference for the short forms and domain words used in this project. Add a new entry whenever a new term appears in a journal entry. The "First seen" column says where it first came up.

## 1. Abbreviations and short forms

| Short form | Full form | What it is here | First seen |
|---|---|---|---|
| AppEEARS | Application for Extracting and Exploring Analysis Ready Samples | NASA web tool that crops, reprojects and subsets satellite data before download | Day 11 |
| CF | Climate and Forecast (conventions) | Naming and metadata rules for climate files (the IMD data says CF-1.7) | Day 1 |
| CI | Confidence interval | Range of slopes the data are compatible with | Day 6 |
| CMG | Climate Modeling Grid | The global 0.05 degree grid of MOD13C1 | Day 10 |
| CRS | Coordinate Reference System | Says how coordinates map onto the Earth (IMD uses EPSG:4326) | Day 1 |
| DAAC | Distributed Active Archive Center | One of NASA's data archives | Day 11 |
| DOY | Day of year | 1 January = 1; MODIS composites are labelled by their start DOY | Day 13 |
| ECMWF | European Centre for Medium-Range Weather Forecasts | Produces ERA5 | Notes |
| EPSG | European Petroleum Survey Group (a code registry) | EPSG:4326 = plain latitude/longitude (WGS84) | Day 1 |
| ERA5 | ECMWF Reanalysis, fifth generation | Global weather dataset reconstructed from observations and a model (planned cross-check) | Notes |
| EVI | Enhanced Vegetation Index | A greenness index like NDVI that saturates less in dense vegetation | Day 10 |
| GEV | Generalized Extreme Value (distribution) | Standard distribution for yearly maxima (idea 2 in `ideas.md`) | Day 12 |
| GPM IMERG | Global Precipitation Measurement, Integrated Multi-satellitE Retrievals for GPM | Satellite rainfall product (planned cross-check) | Notes |
| HDF / HDF4 | Hierarchical Data Format (version 4) | Older file format of MOD13C1 downloads | Day 11 |
| IMD | India Meteorological Department | Source of the gridded rainfall data | Day 1 |
| JJAS | June, July, August, September | The monsoon season used for the baseline (122 days) | Day 1 |
| LP DAAC | Land Processes Distributed Active Archive Center | The NASA archive that holds MODIS land products | Day 11 |
| MIR / NIR | Mid-infrared / near-infrared | Wavelength bands measured by the satellite | Day 12 |
| MODIS | Moderate Resolution Imaging Spectroradiometer | The instrument on the Terra and Aqua satellites | Day 10 |
| MOD13A2 | MODIS (Terra), product 13 (vegetation indices), A2 = 1 km, 16-day | The NDVI product we downloaded | Day 12 |
| MOD13C1 | MODIS (Terra), product 13, C1 = 0.05 degree climate grid, 16-day | The coarse NDVI product (one test file; not used further) | Day 10 |
| NaN | Not a Number | Missing value in Python | Day 1 |
| NASA | National Aeronautics and Space Administration | Provides MODIS data | Day 10 |
| NDVI | Normalized Difference Vegetation Index | Greenness index: (NIR - red) / (NIR + red) | Day 10 |
| NDWI | Normalized Difference Water Index | A water index from NIR and MIR bands (a possible later add-on) | Day 12 |
| NetCDF | Network Common Data Form | Standard file format for gridded climate data (`.nc`) | Day 1 |
| NPTEL | National Programme on Technology Enhanced Learning | Indian online course platform | Day 9 |
| OPT | Optimal Path Threshold | The method in Zhao, Horvat and Gao (2025) | Day 9 |
| P95 | 95th percentile | The conventional extreme-rain threshold | Day 2 |
| QA | Quality assurance | Quality flags attached to satellite data | Day 11 |
| ROC | Receiver Operating Characteristic | Curve used to judge detection quality (possible later use) | Notes |
| SE | Standard error | How much a fitted slope would wobble across different samples | Day 6 |
| TSS | True Skill Statistic | Score for yes/no event detection, used in landslide-threshold papers | Day 9 |
| VIIRS | Visible Infrared Imaging Radiometer Suite | Successor sensor to MODIS (a later option) | Day 10 |
| WGS84 | World Geodetic System 1984 | The standard Earth model behind latitude/longitude | Day 12 |

## 2. Satellite and data terms

| Term | Meaning |
|---|---|
| Aqua, Terra | NASA satellites carrying MODIS. Terra passes in the morning and supplies our data (2000 to 2026). Aqua passes in the afternoon. |
| Pixel | One square of a satellite image. Here about 1 km (926.6 m), or 1/120 degree after reprojection. |
| Grid cell | One square of a regular grid. The IMD cell is 0.25 degree, so about 27 km. |
| Resolution | The size of one pixel or cell. Finer means smaller. |
| Layer | One map in a data file, on the same grid as the others (NDVI, EVI, quality flags, and so on). |
| Composite (16-day) | For each pixel, the best observation picked out of about 16 days (least cloud, best angle). If every day was cloudy, the least bad one is used, so a map can look complete when it is not. |
| Composite day of the year | Layer saying on which day the chosen observation for each pixel was taken. |
| Pixel reliability | Quality layer. Codes: 0 good, 1 marginal, 2 snow/ice, 3 cloudy. |
| VI_Quality | A more detailed quality layer (cloud, aerosol, shadow bits). Not yet decoded. |
| Fill value | Number that means "no data" (MODIS NDVI: -3000). |
| Scale factor | Multiplier that turns stored integers into physical values (MODIS NDVI: 0.0001). |
| Decoding | Applying scale factor and fill value so the data appear as real numbers and NaN. |
| Sinusoidal projection | MODIS's native equal-area grid. Looks bent on a map. |
| Geographic projection | Plain latitude/longitude grid, like IMD. |
| Reprojection | Converting data from one grid or map projection to another (changes values slightly). |
| Regridding | Moving data from one grid to another, here by averaging 30 x 30 pixels into one IMD cell. |
| Valid-pixel count | How many pixels of the 900 in a cell passed the quality mask. Tells me how far to trust the cell's mean. |
| Granule | One file of a product, for example one composite. |
| Saturation (of NDVI) | NDVI stops rising in very dense vegetation, so it cannot distinguish "very green" from "extremely green". |
| Reanalysis | Weather data reconstructed by combining observations with a model (ERA5). |

## 3. Climate and rainfall terms

| Term | Meaning |
|---|---|
| Monsoon (JJAS) | The summer rainy season in India, about June to September. |
| Wet day | A day with at least 1 mm of rain. |
| Percentile threshold | A value below which a given share of observations falls. P95 = the value exceeded on 5% of the days. |
| Extreme day | A day above the chosen threshold (here: above the wet-day P95 of the cell). |
| Climatology | The long-term average for a given time of year. |
| Anomaly | The difference between an observation and its climatology. |
| Trend | A steady change over time, estimated here by a straight-line fit. |
| Land mask | The cells that have data (4,964 Indian cells in IMD). |
| Quality mask | The rule that keeps only trustworthy pixels (strict: code 0; loose: codes 0 and 1). |
| Lag | A delay between cause and effect (for example, vegetation reacting to rain a few days to weeks later). |
| Impact proxy | A measurable stand-in for impact. Here: the NDVI response. |
| Extreme-event definition | The rule that decides what counts as an extreme event (threshold, duration, spatial extent, lag). |

## 4. Statistics terms

The full explanations with calculations are in `docs/stats_notes.md`. In short:

| Term | Meaning |
|---|---|
| Null hypothesis (H0) | The "nothing is going on" claim, for example slope = 0. |
| p-value | How often a result at least this strong would appear by chance if H0 were true. |
| t-statistic | The slope divided by its standard error. |
| Look-elsewhere effect | Testing many cells or windows means some pass by chance (we expected 248 of 4,964 at the 5% level). |
| Calibration and validation | Fitting a rule on some years and testing it on other, unseen years. |

## 5. Software terms

| Term | Meaning |
|---|---|
| conda environment | A private set of Python packages for this project (`extremes`). |
| xarray | Python library for labelled multi-dimensional data (time, lat, lon). |
| dask | Library for working with data larger than memory in pieces. |
| Lazy loading | Reading only the structure of a file; the numbers are read when needed. |
| Chunk | A piece of a large array that is read or computed at one time. |
| cftime | Date type used when a file uses a non-standard calendar. |
| imdlib | Python library for downloading and reading IMD data. |
| Kernel | The Python process that runs a notebook's cells. |