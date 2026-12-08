# Project Notes: Week 1 (IMD Rainfall Data)

*Plain-language record of what the dataset is, what we did, and what each result means. Update it as the project grows.*

---

## 1. The big picture of the project

```mermaid
flowchart TD
    A["Question: can the definition of an extreme rainfall event be optimised, instead of using a fixed rule like the 95th percentile?"]
    A --> B["Step 1: Understand and load the rainfall data (Week 1)"]
    B --> C["Step 2: Build the conventional baseline: 95th percentile extremes"]
    C --> D["Step 3: Add impact data (vegetation) and ERA5 context"]
    D --> E["Step 4: Optimise the definition and compare with ML"]
    E --> F["Step 5: Uncertainty, write-up, preprint"]
```

We are at **Step 1**.

---

## 2. The problem statement in plain words

**Question:** can the definition of an extreme rainfall event be *optimised*, instead of using a fixed rule like the 95th percentile?

### How extremes are defined today
For each grid cell, take all monsoon days over the years, find the 95th percentile of daily rainfall, and call any day above that value an "extreme event".

### What is wrong with the fixed rule
- **It is arbitrary.** Why 95 and not 90 or 99? Conclusions (how many extremes, whether they are increasing) change with the choice.
- **It ignores everything except one day's amount.** Three days of 30 mm in a row can cause more harm than one 45 mm day, but the rule does not see duration or spatial extent.
- **It ignores whether the event matters.** A threshold says "rare", not "harmful".

### The collider analogy

| Collider analysis | This project |
|---|---|
| Signal | Events that actually cause impact (for example vegetation or crop stress) |
| Background | Ordinary variability that does not |
| Selection cuts | Threshold, duration, spatial extent, time lag |
| Figure of merit | Significance, or detection skill |
| Optimise cuts on a training sample | Tune the definition on some years |
| Validate on independent data | Test on held-out years |

The 95th percentile rule is one fixed, unoptimised choice among many. It becomes the **baseline** that the optimised definition has to beat.

```mermaid
flowchart LR
    A["Candidate event definitions: threshold, duration, extent, lag"] --> B["Apply each definition to rainfall data"]
    B --> C["Compare detected events with impact: vegetation stress"]
    C --> D["Score each definition: significance or detection skill"]
    D --> E["Pick the best on training years"]
    E --> F["Test on held-out years vs the 95th percentile baseline"]
```

### The crux: what counts as "impactful"?
Optimisation needs a target. Candidates:
- **Vegetation stress**, such as a drop in MODIS NDVI in the following weeks (easiest start: global, free)
- **Crop yield** at district level
- **Flood or damage records** (harder to obtain, noisier)

This choice is the hardest scientific decision in the project and will be made in Week 2.

### What a result would look like
A claim such as: *an event definition combining threshold X, duration Y and extent Z detects vegetation-impact events with N% higher skill than the 95th percentile rule on held-out years, and the optimal definition differs by region.* Maps of how the optimal threshold varies across India would be the visible product.

### Caveats to keep in mind
- **Novelty is unchecked.** Impact-based event definitions are an active topic, so related work exists. A literature search is needed before committing.
- **Rain does not map cleanly to impact.** Vegetation response depends on soil moisture, irrigation and land use, so the signal labels are noisy.
- **Overfitting risk.** Many free cuts and only 20 years of data can fit noise. Held-out years and a look-elsewhere correction are essential.

---

## 3. The conventional (baseline) definition, step by step

In one sentence: *for each grid cell, take the monsoon-season days (optionally wet days only), and call a day extreme if its rainfall is above that cell's 95th percentile.*

```mermaid
flowchart TD
    A["IMD daily rainfall, 2001-2020"] --> B["Keep JJAS only: 122 days x 20 years = 2440 days per cell"]
    B --> C{"Wet days only?"}
    C -->|"Yes: keep days with rain of 1 mm or more"| D["Percentile computed from wet days"]
    C -->|"No"| E["Percentile computed from all JJAS days"]
    D --> F["95th percentile threshold for each grid cell"]
    E --> F
    F --> G["Flag days above the threshold as extreme"]
    G --> H["Count extreme days per season per cell"]
    H --> I["Maps and trends"]
```

### Four points to be exact about

**1. "Monsoon" means JJAS.** June to September: 30 + 31 + 31 + 30 = 122 days per year, so 122 × 20 = **2,440 days per grid cell**. JJAS is a convention (onset can start in late May and withdrawal runs into October), but it captures most of India's rain. We restrict to it because, over a whole year, the percentile would be dominated by the monsoon-versus-dry-season cycle and say nothing about extremes within the season.

**2. Per grid cell, not one number for India.** Each cell gets its own threshold from its own 2,440 days. A threshold might be 25 mm/day in a drier cell and 80 mm/day on the Western Ghats (illustrative numbers only). "Extreme" means extreme *for that location*.

**3. We count days, not events.** The 95th percentile flags individual days. A three-day spell of heavy rain counts as three separate extreme days. Defining an "event" (consecutive days, or a connected area) is something the optimisation adds later.

**4. Two versions of the percentile.**

| Version | What goes into the percentile | Effect |
|---|---|---|
| All JJAS days | every day, including dry spells | zero-rain days pull the threshold down |
| Wet days only | days with rain of 1 mm or more | threshold reflects how heavy the rain is when it rains; the more common choice in rainfall-extremes studies, and the one the notebook uses for extreme-day counts |

Section 5 of the notebook computes both so you can see how the map changes.

### A consequence that is easy to miss
By construction, **about 5% of days exceed the threshold in every cell**, roughly 6 days per season (122 × 0.05). With the wet-day version the share of all days is slightly under 5%, since only wet days entered the percentile.

So the *number* of extreme days is similar everywhere by definition. What differs between places is the **threshold value**, and what can change over time is whether extreme days become more frequent in later years. That is what the trend map tests.

---

## 4. Design choices: wet days vs all days, and why JJAS

### All JJAS days vs wet days only
Both compute the 95th percentile at each grid cell. They differ in **which days go into the sample**.

| Version | Sample used | Effect on threshold |
|---|---|---|
| All JJAS days | all 2,440 days per cell (122 x 20), including zero and trace rain | zeros pull the threshold down |
| Wet days only | only days with rain of 1 mm or more | threshold reflects intensity given that it rained |

**Illustrative example (made-up numbers).** Suppose a cell is dry on 40% of JJAS days.
- All-days: the threshold is exceeded on the top 5% of 2,440 days = 122 days (about 6 per season).
- Wet-days: 1,464 wet days remain, and the top 5% of those is 73 days, which is only 3% of all days (about 3.7 per season). The threshold is also higher, since the zeros were removed.

The drier the cell, the bigger the gap.

### Why use the wet-day version
The all-days percentile mixes two things: **how often it rains** (frequency) and **how hard it rains when it does** (intensity). In a cell with many dry days, the zeros drag the threshold down, so a modest rainfall can count as extreme. The wet-day percentile isolates the intensity distribution, which is what "extreme rainfall" is meant to describe. It is also standard practice: the ETCCDI index R95p uses wet days (at or above 1 mm).

**Costs of the wet-day version:**
- The 1 mm cutoff is itself a convention, so it is a candidate for sensitivity testing (0.1, 1, 2.5 mm).
- In dry regions such as Rajasthan, a cell may have only 15 to 30 wet JJAS days per year, so its percentile rests on a few hundred days and is noisy.

### Why only JJAS
1. **Statistical homogeneity.** A percentile assumes the days come from one distribution. Pooling the whole year mixes the monsoon with the dry season, and the all-days percentile would mostly measure how dry the winter is.
2. **Right physics for most of India.** The summer monsoon delivers most of the rain over most of the country, and it is the season that matters for the vegetation and crop impact we want to link to later.

### Limits of JJAS (state these in the paper)

| Region | Issue |
|---|---|
| Tamil Nadu and southeast coast | most rain falls in October to December (northeast monsoon), outside JJAS |
| Kerala and the Northeast | onset in late May to early June, withdrawal into October |
| Northwest India | winter rain from western disturbances |

JJAS is a sensible national baseline. A later refinement could use region-specific seasons.

```mermaid
flowchart TD
    A["Which days enter the percentile?"] --> B{"Whole year or one season?"}
    B -->|"Whole year"| C["Monsoon and dry season mixed: not one distribution"]
    B -->|"JJAS"| D{"Include dry days?"}
    D -->|"Yes: all JJAS days"| E["Mixes rain frequency and intensity"]
    D -->|"No: wet days only, 1 mm or more"| F["Intensity of rain given that it rained: our baseline"]
```

### Check it in your data
```python
# Fraction of JJAS days that are wet (>= 1 mm) in each cell.
# (jjas >= 1.0) is False for NaN cells, so restore NaN before averaging.
wet_frac = (jjas >= 1.0).where(jjas.notnull()).mean("time")
wet_frac.plot(cmap="Blues", figsize=(6, 5))
plt.title("Fraction of JJAS days with rain >= 1 mm")
```
Expect high values along the Western Ghats and Northeast and low values in Rajasthan and Gujarat. The difference between the all-days and wet-days threshold maps should be largest where this fraction is lowest.

---

## 5. What is this dataset?

**Name:** IMD gridded daily rainfall (0.25 degree)
**Made by:** India Meteorological Department (IMD), Pune
**What it contains:** how many millimetres of rain fell on each day, at each location in India.

### How it is made

```mermaid
flowchart LR
    A["Rain gauges: real instruments at several thousand stations across India"] --> B["IMD collects the daily readings"]
    B --> C["Interpolation: estimate rainfall in places between stations"]
    C --> D["Regular grid: one value per 0.25 x 0.25 degree square, about 25 km"]
    D --> E["One file per year"]
    E --> F["We download with imdlib and open as an xarray Dataset"]
```

**Why interpolation?** Gauges sit at scattered points, but analysis is much easier on a regular grid. IMD estimates the rainfall of each grid square from the nearest stations. So the numbers are a mix of real measurements and estimates, and the estimate is weakest where stations are few (hills, Himalaya, Northeast).

### The data cube

Think of **one map of India per day**, where every small square has a rainfall number. Now stack 7305 of those daily maps on top of each other (one per day, 2001 to 2020).

```mermaid
flowchart TB
    A["Day 1: map of 129 x 135 squares"] --- B["Day 2: map"]
    B --- C["Day 3: map"]
    C --- D["... 7305 maps in total ..."]
```

| Dimension | Size | Meaning |
|---|---|---|
| `time` | 7305 | days from 2001-01-01 to 2020-12-31 |
| `lat` | 129 | north-south positions, 6.5°N to 38.5°N |
| `lon` | 135 | east-west positions, 66.5°E to 100.0°E |
| variable `rain` | 129 × 135 per day | rainfall in mm/day |

Total values: 7305 × 129 × 135 = about 127 million numbers. Stored as float64, that is about 1 GB in memory.

---

## 6. Missing values explained simply

### The rectangle problem

The data is stored as a **rectangle** (6.5°N to 38.5°N, 66.5°E to 100°E), but India is not a rectangle. Squares that fall in the ocean, or in neighbouring countries, have no IMD rainfall value. These are stored as **NaN** ("not a number"), meaning *"no data here"*.

A small sketch (R = has a rainfall value, `.` = NaN):

```
. . . R R . . .
. . R R R R . .
. R R R R R R .
. . R R R R . .
. . . R R . . .
```

### NaN is not zero

| Value | Meaning |
|---|---|
| `0.0` | We measured, and it did not rain |
| `NaN` | There is no measurement or estimate here at all |

Mixing these up gives wrong results. If NaN were treated as 0, averages would be dragged down, and every ocean square would look like a perfectly dry place.

### What we found in our data

| Quantity | Value |
|---|---|
| Total grid cells | 129 × 135 = **17,415** |
| NaN cells | **12,451** (71.5%) |
| Valid cells (land, with data) | 17,415 − 12,451 = **4,964** |
| NaN cells on each day | **12,451 every single day (min = max)** |

**What "every day the same count" means:** the number of NaN squares did not change from day to day. The most natural explanation is that the NaN squares are always the *same* squares, i.e. a fixed map of "outside India", and no valid square has a missing day. We will confirm this with one stricter test (see Open items).

**Why it matters:** every valid square has all 7305 days of data. So when we later compute things like the 95th percentile for each square, each square is based on the same number of days, and no special treatment is needed.

### An important warning

"No NaN" does not mean "perfect data". A valid square may be estimated from stations that are far away. The data has no gaps, but its **quality is not uniform**. This belongs in the limitations part of the data diary.

---

## 7. What we have done so far

```mermaid
flowchart TD
    A["Wrote environment.yml: list of packages and Python version"] --> B["conda env create: built the extremes environment"]
    B --> C["conda activate extremes: switched to that environment"]
    C --> D["Created GitHub repo and project folder structure"]
    D --> E["Cell 1: imported libraries, set START=2001, END=2020 and DATA_DIR"]
    E --> F["Cell 2: imd.get_data downloaded 20 yearly rainfall files into data/"]
    F --> G["Cell 3: imd.open_data and get_xarray built the xarray Dataset"]
    G --> H["Sanity checks on min, max, NaN fraction, grid, NaN per day"]
    H --> I{"Do the results look physically sensible?"}
    I -->|"Yes so far"| J["Next: locate the maximum, plot a day and the seasonal cycle"]
    I -->|"No"| K["Investigate before analysing"]
```

### Result of each step

| Step | What it did | Result |
|---|---|---|
| Environment | Isolated toolbox for this project | Built and activated (`extremes`) |
| Download | 20 yearly files from IMD | Success, data in `data/` |
| Open data | Combined into one xarray Dataset | 7305 × 129 × 135, variable `rain` |
| Check: min | Is there any -999 fill value left? | Min = 0.0, so none left |
| Check: max | Is the largest value plausible? | 822.06 mm/day (extreme but possible) |
| Check: NaN fraction | How much is outside India? | 0.715 |
| Check: grid | Are coordinates as expected? | lat 6.5 to 38.5, lon 66.5 to 100.0, step 0.25 |
| Check: NaN per day | Is missingness stable in time? | 12,451 every day |

### Why we do sanity checks first

In collider analysis you check detector performance and distributions before trusting a result. Here it is the same: before computing anything scientific, confirm the data has the right size, units, range and missing values. Many errors in climate analysis come from skipping this.

---

## 8. Key numbers (for the data diary)

```
Dataset: IMD gridded daily rainfall, 0.25 degree
Producer: India Meteorological Department (IMD), Pune
Period used: 2001-2020 (7305 days)
Grid: 129 (lat) x 135 (lon) = 17,415 cells; 4,964 valid land cells
Missing values: 71.5% NaN, same count every day (fixed land mask, to be confirmed)
Units: mm/day
Min / max daily rainfall: 0.0 / 822.06 mm/day
Dtype: float64 (about 1 GB in memory)
CRS: EPSG:4326 (latitude/longitude)
Access: imdlib, downloaded 2026-12-07
```

---

## 9. Open items (do these next)

- [ ] Run the stricter mask check:
  ```python
  always_nan = rain.isnull().all("time")
  ever_nan = rain.isnull().any("time")
  print(int(always_nan.sum()), int(ever_nan.sum()))   # expect 12451 and 12451
  ```
- [ ] Find where and when the 822 mm/day maximum occurred and note whether it is plausible.
- [ ] Plot one monsoon day and the all-India seasonal cycle, and describe what you see.
- [ ] Finish `data_diary_IMD.md` from the key numbers above.
- [ ] Verify against the Pai et al. (2014) paper: interpolation method, start year, and the definition of the rainfall day (time of day the daily total ends).

---

## 10. Mini glossary

| Term | Meaning here |
|---|---|
| Grid cell | One 0.25° × 0.25° square (about 25 km) with one rainfall value per day |
| NaN | "Not a number": no data in that cell |
| Fill value (-999) | A placeholder some files use for "no data", which must be converted to NaN |
| Data cube | The 3D array: time × latitude × longitude |
| Land mask | The fixed pattern of which cells have data (land) and which do not (ocean and outside India) |
| Interpolation | Estimating values between measurement points from nearby ones |
| Sanity check | A quick test that the data is sensible before analysis |