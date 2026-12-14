# India extremes: optimal detection of extreme monsoon rainfall

**Status:** Milestone 1 complete. A conventional (percentile-based) baseline is built and checked on IMD gridded rainfall, 2001-2020. Next: literature search, impact data (MODIS NDVI) and the optimised event definition. No results yet on the optimisation itself.

## Research question

Extreme rainfall events are usually defined by a fixed rule, for example days above the 95th percentile of monsoon-season rainfall at each grid cell. The choice of 95, and of what counts as an "event", is a convention that ignores duration, spatial extent and impact.

**Can the definition of an extreme event (threshold, duration, spatial extent, lag) be optimised to detect impactful events better, borrowing the cut-and-count idea from collider physics, and does it beat the fixed rule on held-out years?**

| Collider analysis | This project |
|---|---|
| Signal | Events with real impact (for example vegetation stress) |
| Background | Ordinary rainfall variability |
| Selection cuts | Threshold, duration, spatial extent, lag |
| Figure of merit | Significance or detection skill |
| Validation sample | Held-out years |

## Baseline results (Milestone 1)

For each of the 4,964 land cells, take the June to September (JJAS) days of 2001-2020 (2,440 days per cell), keep wet days (rain of 1 mm or more), and call a day extreme if it is above the cell's 95th percentile.

| Result | Value |
|---|---|
| Wet days per cell (median) | 1,094 of 2,440 (about 45%) |
| Median 95th percentile threshold | 31.0 mm/day (all days), 46.2 mm/day (wet days) |
| Extreme days per season (average over cells) | 2.77 (wet-day definition), against about 6.1 for the all-days definition |
| Link to wet-day frequency | correlation 1.0 with the number of wet days: the count reflects how often it rains, not how intense the rain is |
| All-India trend, 2001-2020 | 0.016 days per season per year (standard error 0.014, p = 0.264): no detectable trend |
| Per-cell trend test | 572 of 4,964 cells pass the 5% test, against about 248 expected by chance |

![95th percentile thresholds, all days vs wet days](figures/p95_all_vs_wet.png)

![Extreme days per season next to wet days per season](figures/extreme_days_vs_wet_days.png)

![Trend in extreme days per season, per cell](figures/extreme_days_trend_map.png)

Details: [`journal/day_08.md`](journal/day_08.md) and [`data_diary_IMD.md`](data_diary_IMD.md).

## How this repository is organised (one job per place)

| Where | Its one job |
|---|---|
| `README.md` | Front page: the question, the status, the results, the progress checklist |
| `notebooks/` | The code and its outputs |
| `journal/` | Day by day: what I did, what I learned, which code I ran |
| `data_diary_IMD.md` | Facts about the dataset, and nothing else |
| `docs/background_notes.md` | Concepts explained in simple words (reference) |
| `docs/stats_notes.md` | Statistics ideas used (standard error, p-value, multiple testing) |
| `docs/timeline.md` | The plan, day by day, with milestones |
| `docs/targets_and_outreach.md` | Groups to contact and the outreach log |
| `docs/update_triggers.md` | When to update README, CV and emails |
| `figures/` | Figures saved from the notebooks |
| `data/` | Local data files (not tracked by git) |

```
india-extremes-optimal-detection/
├── README.md
├── environment.yml
├── .gitignore
├── data_diary_IMD.md
├── journal/
├── docs/
├── notebooks/
│   └── 01_baseline_extremes.ipynb
├── figures/
└── data/            (local only)
```

## Data

| Dataset | Role | Status |
|---|---|---|
| IMD gridded daily rainfall, 0.25 degree, 2001-2020 | Baseline rainfall | Downloaded, checked, used |
| MODIS NDVI | Impact proxy (vegetation stress) | Planned |
| ERA5 reanalysis | Large-scale context | Planned |
| GPM IMERG | Cross-check, including suspicious IMD values | Planned |

## Progress

- [x] Environment and repository set up
- [x] IMD rainfall 2001-2020 downloaded and opened (7305 days x 129 lat x 135 lon)
- [x] Data checks: value range, missing-value land mask (4,964 land cells), grid
- [x] Suspicious large values investigated (flagged, not removed)
- [x] Seasonal cycle plotted: JJAS holds 75.8% of annual all-India rainfall (83.1% for 15 May to 15 Oct)
- [x] Data diary written
- [x] Baseline: wet days per cell, 95th percentile maps (all days vs wet days), closure test
- [x] Extreme-day counts per season, and trends (all-India and per cell) with a multiple-testing check
- [x] **Milestone 1: baseline complete**
- [ ] Literature search and target list
- [ ] Impact data (NDVI) and choice of impact target
- [ ] Event-definition optimisation, ML comparison, held-out validation
- [ ] Uncertainty, robustness checks, write-up, preprint

## Reproduce

```bash
conda env create -f environment.yml
conda activate extremes
```
Open `notebooks/01_baseline_extremes.ipynb` with the `extremes` kernel. The first cells download the IMD data (about 500 MB) into `data/`.

## Known limitations

- JJAS is a national baseline season. It fits poorly for Tamil Nadu and the southeast coast (October to December rains) and for parts of northwest India (winter rain).
- IMD gridded values are interpolated from gauges and smooth extremes, especially where stations are sparse. A few very large daily values look suspicious and are flagged, not removed.
- The baseline counts days, not multi-day or spatially connected events. That is what the optimisation will add.
- Twenty seasons are too few to establish trends. The per-cell trend map is exploratory, and its strongest blocks probably reflect data artefacts.

## Author

Gokul Krishna B. PhD in particle physics phenomenology (IIT Gandhinagar), moving into climate and Earth-observation data science.
