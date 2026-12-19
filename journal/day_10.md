# Day 10: Vegetation data: what NDVI is and which product to use

Date done: 

## What I did today
- Read about NDVI and the MODIS vegetation products.
- Wrote down which product I lean towards, and the open questions about the impact target.
- No code today.

## What I got to know (domain knowledge, in simple words)

### 1. What NDVI measures
Healthy plants absorb red light and strongly reflect near-infrared light. The Normalized Difference Vegetation Index compares the two:

NDVI = (NIR - Red) / (NIR + Red)

It runs from -1 to 1. Typical readings (approximate): water is negative, bare soil and rock are near 0.1 to 0.2, sparse vegetation is 0.2 to 0.4, dense healthy vegetation is 0.6 to 0.9. It is a **proxy for greenness**, not a direct measure of plant health, water stress or crop yield.

### 2. EVI, the alternative
The Enhanced Vegetation Index uses an extra blue band to correct for the atmosphere and for soil background. It does not saturate as quickly in dense vegetation, where NDVI levels off. Both indices come in the same MODIS product.

### 3. The MODIS vegetation products

| Product (Terra, Aqua) | Time step | Spatial grid |
|---|---|---|
| MOD13Q1, MYD13Q1 | 16 days | 250 m |
| MOD13A2, MYD13A2 | 16 days | 1 km |
| **MOD13C1, MYD13C1** | 16 days | 0.05 degree climate modelling grid (CMG) |
| MOD13A3, MYD13A3 | monthly | 1 km |
| **MOD13C2, MYD13C2** | monthly | 0.05 degree CMG |

- **Terra** (MOD) starts in February 2000. **Aqua** (MYD) starts in mid-2002, and its composites fall 8 days after Terra's, so the two together give finer time resolution.
- Use **version 6.1**. Version 6 was retired in 2023.
- **Terra stopped acquiring data on 1 December 2026.** The archive for 2000 to 2020 is unaffected. For anything after 2026, NASA points to VIIRS products.
- The 0.05 degree grid is 3,600 rows by 7,200 columns of about 5.6 km pixels, global. For India (6.5 to 38.5 N, 66.5 to 100 E) that is about 640 by 670 pixels, and my IMD grid is 0.25 degree, so a block of about 5 by 5 pixels covers one IMD cell.

### 4. How to read the stored values
The data are stored as integers, so they must be converted:
- **scale factor 0.0001**: a stored 6500 means NDVI 0.65
- **fill value -3000**: means "no data" and must become NaN (the same NaN-versus-0 care as Day 1)
- **valid range -2000 to 10000**, so NDVI from -0.2 to 1.0
- a **quality or reliability layer** says how trustworthy each pixel is, for example cloud-affected. I will read its definition in the user guide before using it.

### 5. Why composites
Clouds block the view, and the monsoon is the cloudiest season in India. Each composite takes the best-quality observations within its 16 days (or the month) to remove cloudy ones. Even so, JJAS values are noisier and have more gaps than winter ones.

### 6. Anomalies, as for rainfall
Vegetation has a strong seasonal cycle. What I need is the **departure from the usual value for that time of year**: subtract the multi-year average of the same composite date (or month) from each value. That is the NDVI anomaly.

### 7. The design questions about "impact"
- **The sign problem.** Heavy rain does not simply reduce vegetation. After rain, vegetation often gets greener (positive anomaly). Damage (waterlogging, floods, landslides) gives a negative anomaly. So "extreme rain gives a vegetation response" has two directions, and an impact definition that ignores this will mix them. I need to decide what counts as the "signal".
- **The time lag.** A response shows up days to weeks after the rain, and a 16-day composite gives about 2 to 3 points per month. A monthly product (one point per month) would barely resolve a lag. This favours the 16-day product.
- **Irrigation and land cover.** Irrigated crops, forests and grassland respond differently. A first look can ignore this, but it must be stated as a limitation.
- **NDVI saturates** in dense vegetation, which is where the Western Ghats and Northeast sit.

### 8. Grid alignment (a heads-up for Day 14)
IMD grid points sit at multiples of 0.25 degree. If those are cell centres (to verify), each cell spans 0.125 degree either side. The 0.05 degree pixels have edges at multiples of 0.05, and 0.125 is not a multiple of 0.05, so 5 by 5 blocks do not line up exactly with IMD cells. I will need an area-weighted (conservative) regridding, or a simple nearest-pixel choice, and I will decide on Day 14.

## My leaning (to confirm on Day 11)
Use the **16-day 0.05 degree product (MOD13C1)** for 2001 to 2020, for the time resolution. It may also be worth adding Aqua (MYD13C1) from 2002 for finer timing, but that complicates the first pass, so start with Terra only.

Open: file sizes (global files may be large, so check whether a subset service can give only India), and how to download efficiently.

## Confusions and questions to ask
-

## Tomorrow (Day 11)
Create a NASA Earthdata account, check the product's file sizes and the subsetting options, and test one file.