# India extremes: optimal detection of extreme monsoon rainfall

**Status:** work in progress. The IMD rainfall data is loaded, checked and explored. Next: the conventional percentile baseline (journal Day 1 onward). No results yet.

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

## How this repository is organised (one job per place)

| Where | Its one job |
|---|---|
| `README.md` | Front page: the question, the status, the progress checklist |
| `notebooks/` | The code and its outputs |
| `journal/` | Day by day: what I did, what I learned, which code I ran |
| `data_diary_IMD.md` | Facts about the dataset, and nothing else |
| `docs/background_notes.md` | Concepts explained in simple words (reference) |
| `docs/timeline.md` | The plan, day by day, with milestones |
| `docs/targets_and_outreach.md` | Groups to contact and the outreach log |
| `docs/update_triggers.md` | When to update README, CV and emails |
| `docs/stats_notes.md` | Statistics ideas used (standard error, p-value, multiple testing) |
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
| IMD gridded daily rainfall, 0.25 degree, 2001-2020 | Baseline rainfall | Downloaded and checked |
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
- [x] Baseline: wet days per cell, 95th percentile maps (all days vs wet days)
- [ ] Extreme-day counts per season and a first trend map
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
- IMD gridded values are interpolated from gauges and smooth extremes, especially where stations are sparse.
- The baseline counts days, not multi-day or spatially connected events. That is what the optimisation will add.

## Author

Gokul Krishna B. PhD in particle physics phenomenology (IIT Gandhinagar), moving into climate and Earth-observation data science.
