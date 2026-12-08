# India extremes: optimal detection of extreme rainfall from gridded and satellite data

**Status:** work in progress. Currently at the baseline stage (Week 1).

## Research question

Extreme rainfall events are usually defined by a fixed convention, such as days above the 95th percentile of the monsoon-season rainfall at each grid cell. The choice of 95 (and of what counts as an "event") is arbitrary and ignores duration, spatial extent and impact.

This project asks: **can the definition of an extreme event be optimised for detecting impactful events, in the same spirit as cut-and-count optimisation in collider analyses, and does it outperform the fixed percentile rule on held-out years?**

| Collider analysis | This project |
|---|---|
| Signal | Events with real impact (e.g. vegetation stress) |
| Background | Ordinary rainfall variability |
| Selection cuts | Threshold, duration, spatial extent, lag |
| Figure of merit | Significance / detection skill |
| Validation sample | Held-out years |

## Data

| Dataset | Role | Status |
|---|---|---|
| IMD gridded daily rainfall, 0.25 degree, 2001-2020 | Baseline rainfall data | Downloaded and inspected |
| ERA5 reanalysis | Large-scale context | Planned |
| GPM IMERG satellite rainfall | Cross-check, including suspicious IMD values | Planned |
| MODIS NDVI | Impact proxy (vegetation stress) | Planned |

Data files are downloaded locally and are not committed (see `.gitignore`).

## Baseline definition (conventional approach)

For each grid cell: keep JJAS (June to September) days, compute the 95th percentile of daily rainfall on wet days only (rain of 1 mm or more), and flag days above that threshold as extreme. Details and rationale are in [`docs/week1_notes.md`](docs/week1_notes.md).

## Progress

- [x] Environment and repository set up
- [x] IMD rainfall 2001-2020 downloaded and opened as an xarray Dataset (7305 days x 129 lat x 135 lon)
- [x] Sanity checks: value range, missing values (fixed land mask, 4,964 valid cells), grid, large values
- [x] Data diary written: [`data_diary_IMD.md`](data_diary_IMD.md)
- [x] Season check: JJAS holds 75.8% of annual all-India rainfall (83.1% for 15 May to 15 Oct); per-cell JJAS fraction map
- [ ] Plots: one monsoon day, and the all-India seasonal cycle
- [ ] Baseline: JJAS 95th percentile maps, all days vs wet days
- [ ] Extreme-day counts per season and first trend maps
- [ ] Cross-check suspicious large values against IMERG and ERA5
- [ ] Choose and justify the impact target (Week 2 decision)
- [ ] Event-definition optimisation, ML comparison, held-out validation
- [ ] Uncertainty quantification, write-up, preprint

## Data quality note

The IMD grid contains a few very large daily values that look suspicious (e.g. an implied ~1,950 mm over six days at a central India cell in October 2001). They are flagged, not removed. Percentile thresholds are robust to isolated outliers, but magnitude-based analyses could be affected. See the data diary for the full list and treatment.

## Repository structure

```
india-extremes-optimal-detection/
├── README.md
├── environment.yml
├── .gitignore
├── data_diary_IMD.md
├── docs/
│   └── week1_notes.md
├── notebooks/
│   └── 01_baseline_extremes.ipynb
└── data/                 (local only, not tracked)
```

## Reproduce

```bash
conda env create -f environment.yml
conda activate extremes
```
Open `notebooks/01_baseline_extremes.ipynb` in VS Code or JupyterLab with the `extremes` kernel. The first cells download the IMD data (about 500 MB for 2001-2020) into `data/`.

## Known limitations

- JJAS is a national baseline season. It fits poorly for Tamil Nadu and the southeast coast (October to December rains) and for parts of northwest India (winter rain).
- IMD gridded values are interpolated from gauges and smooth extremes, especially where stations are sparse.
- The baseline counts days, not multi-day or spatially connected events. That is what the optimisation will add.

## References

- Pai, D. S., et al. (2014). IMD gridded rainfall dataset, *Mausam* (exact citation to be verified).
- Hersbach, H., et al. (2020). The ERA5 global reanalysis, *Q. J. R. Meteorol. Soc.* (planned use).

## Author

Gokul Krishna B. PhD in particle physics phenomenology, IIT Gandhinagar, moving into climate and Earth-observation data science.