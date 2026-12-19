# Day 10: Vegetation data, in simple words

Date done: Sat 19 Dec 2026

## What I did today
- Learned what NDVI is and what the vegetation data looks like.
- Worked out how to combine it with the rainfall data.
- No code today.

## The simple version (this is all I need today)

### 1. Why I need vegetation data
My project asks which definition of "extreme rain" picks out events that actually matter. To test that, I need something that shows whether the rain had an effect. I will use **how green the land is**, which satellites measure.

### 2. What NDVI is
NDVI is a number for how green the land looks from space:
- about 0.1: bare soil or rock
- about 0.3: sparse grass or dry crops
- about 0.8: thick green forest

Plants reflect a lot of near-infrared light and absorb red light, and NDVI compares the two. I do not need the formula today.

### 3. What the data looks like
It is a map of India repeated over time, the same shape as my rainfall data:
- one map every **16 days**
- each pixel about **5 km** across
- 2001 to 2020

### 4. The anomaly
Greenness changes with the seasons anyway, so what matters is the difference from the **usual value for that time of year**. Example: a place is usually 0.7 in August, and this August it is 0.5, so the anomaly is -0.2 (browner than usual). I will compute this on Day 15.

### 5. The tricky idea to remember
Heavy rain does two opposite things:
- it usually makes plants **greener** a few weeks later (a positive anomaly)
- but a flood or landslide can **damage** them (a negative anomaly)

So when I say "the rain had an impact", I have to decide which of these counts. That decision is Milestone 2 (Day 19).

### 6. How I combine the two datasets
The rainfall is daily on a 0.25 degree grid. NDVI is every 16 days on a finer 0.05 degree grid (about 5 by 5 NDVI pixels fit in one rainfall cell). The standard fix is to bring everything to the coarser resolution.

| | Rainfall | NDVI | What I do |
|---|---|---|---|
| Space | 0.25 degree cells | 0.05 degree pixels | Average the NDVI pixels inside each rainfall cell |
| Time | every day | every 16 days | Summarise the rainfall into the same 16-day windows, for example the number of extreme days in each window |

Then I compare windows with extreme days against the NDVI anomaly in the **following** window or two, because vegetation reacts days to weeks after rain.

Example for one cell (made-up numbers):

| 16-day window | Extreme days (by one definition) | NDVI anomaly in this window | NDVI anomaly in the next window |
|---|---|---|---|
| 1 to 16 July | 0 | +0.01 | +0.01 |
| 17 July to 1 Aug | 3 | +0.02 | -0.08 |
| 2 to 17 Aug | 0 | -0.08 | -0.03 |

### 7. What I lose
I cannot see timing inside a 16-day window. The smallest event I can judge is one 16-day window. This goes into the limitations of the paper.

## What I learned (my own lines)

NDVI measures how green the land looks from satellite (about 0.1 for bare soil, about 0.8 for dense forest). The data is a map of India every 16 days, 2001 to 2020, so it has the same shape as the rainfall data. An anomaly is the difference from the usual value for that time of year. Heavy rain can make plants greener or damage them, so I need to decide what counts as an impact (Day 19). To combine the datasets, I average NDVI pixels up to the rainfall cells and summarise the rainfall into 16-day windows; the loss is timing inside a window.

## Reference for later days (not for studying today)

I will meet these on the day I need them.

| Detail | When |
|---|---|
| Product: MOD13C1 (Terra, 16-day, 0.05 degree grid), version 6.1; the monthly MOD13C2 exists but is too coarse in time | Day 11 |
| Terra stopped acquiring data on 1 Dec 2026; the archive for 2000 to 2020 is unaffected | Day 11 |
| Stored values are integers: scale factor 0.0001, fill value -3000, valid range -2000 to 10000 | Day 13 |
| A quality (reliability) layer flags cloud-affected pixels; read its definition in the user guide first | Day 14 |
| IMD cell edges (0.125 degree either side of a grid point, if those are cell centres) do not line up with 0.05 degree pixel edges, so use area-weighted averaging | Day 14 |
| The composite dates start on fixed days of the year; confirm them from the file names | Day 13 |
| NDVI saturates in dense vegetation (Western Ghats, Northeast); irrigation and land cover change the response | limitations |

## Confusions and questions to ask
- 

## Tomorrow (Day 11)
Create a NASA Earthdata account, check the file sizes of the product, and test one file.
