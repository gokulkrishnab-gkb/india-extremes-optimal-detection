# Research timeline

**Last reset:** 19 December 2026  
**Progress confirmed:** Days 1–10 complete. Day 11 is the next task.

## Scheduling rules

- Plan for about one hour per working day and one main task per day.
- Sundays are rest days and are not numbered. 25 December and 1 January are also set aside as planned breaks. Days denote study sessions, not elapsed calendar days.
- Dates are targets, not deadlines. If a task slips, move all later dates by the same number of working days.
- Do not mark a task complete until its work and journal entry are actually complete.
- The day numbers below are the single source of truth. Other project documents should refer to this file rather than maintain separate schedules.

## Phase A — IMD rainfall baseline (Days 1–8): complete

Milestone 1 was committed on 14 December 2026. Individual completion dates are recorded in the journal and Git history, not inferred from a planned schedule.

| Day | Topic |
|---:|---|
| 1 | Wet days per land cell |
| 2 | 95th-percentile threshold maps: all days versus wet days |
| 3 | Closure test of the definition |
| 4 | Extreme days per season per cell |
| 5 | Map of extreme days and relationship to wet-day frequency |
| 6 | All-India trend and uncertainty |
| 7 | Per-cell trends and multiple-testing check |
| 8 | **Milestone 1: IMD baseline complete** |

## Phase B — Literature, MODIS/NDVI and impact-target design (Days 9–24)

| Day | Date | Main task | Expected output |
|---:|---|---|---|
| 9 | Complete; journal committed 16 Dec 2026 | Read Zhao, Horvat and Gao (2025), OPT paper | Journal notes and literature log |
| 10 | Complete; journal committed 19 Dec 2026 | Learn NDVI and compare MODIS vegetation products | Product choice and open questions recorded |
| 11 | Mon 21 Dec 2026 | Create NASA Earthdata account; inspect MOD13C1 V6.1 file size and India-subsetting options; test one file | Access and one test file, or documented blocker |
| 12 | Tue 22 Dec 2026 | Review urgent advertised opportunities and verify target-group pages | Deadline list and prioritised outreach shortlist |
| 13 | Wed 23 Dec 2026 | Obtain a manageable MOD13C1 India subset; inspect NDVI grid and coordinates | Repeatable subset/download procedure and grid sketch |
| 14 | Thu 24 Dec 2026 | Inspect quality flags, fill values and scaling; aggregate valid NDVI onto the IMD grid | Clean regridded test subset; document coverage and weighting |
| 15 | Sat 26 Dec 2026 | Match daily IMD rainfall to actual MODIS composite windows | Counts of extreme days and rainfall summaries per window; check boundaries |
| 16 | Mon 28 Dec 2026 | Construct NDVI anomalies from matching seasonal composite periods; define lagged comparison | Anomaly method, lag design and first aligned samples if ready |
| 17 | Tue 29 Dec 2026 | Make first exploratory rainfall–NDVI lagged comparison; continue subset processing if needed | Exploratory plot/table; no causal claim |
| 18 | Wed 30 Dec 2026 | Review broader literature on impact-based extreme-event thresholds | Literature notes and comparison with Zhao |
| 19 | Thu 31 Dec 2026 | Read Paper 2 (landslide rainfall thresholds) selectively | Complete literature-log entry |
| 20 | Sat 2 Jan 2027 | Write the gap statement and revisit Zhao equations and search-space criticism | Carefully qualified related-work and gap statement |
| 21 | Mon 4 Jan 2027 | Assess data quality, sign of vegetation response and proposed impact definition | Proposed target and limitations, informed by exploratory evidence |
| 22 | Tue 5 Jan 2027 | **Milestone 2: impact target and matching design decided** | Documented target, sample comparison and limitations; defer if not yet defensible |
| 23 | Wed 6 Jan 2027 | Update project README, profile README and CV only where supported by completed work | Consistent public-facing project summary |
| 24 | Thu 7 Jan 2027 | Final outreach check and send first carefully targeted emails | Record dates, recipients and next actions in outreach log |

### Important NDVI matching note

IMD rainfall is daily on a 0.25° grid. MODIS MOD13C1 NDVI is a 16-day composite on a 0.05° climate-modelling grid. The initial plan is to aggregate NDVI spatially onto the IMD grid and aggregate daily rainfall into the same 16-day windows. Then compare an extreme-rainfall summary in one window with NDVI anomalies in the following window or windows. Use the actual product composite start/end dates (including shortened end-of-year periods), not an arbitrary resample from 1 January. Check the rainfall-day convention before claiming precise alignment.

A nominal 0.25° cell covers roughly 5 × 5 MODIS pixels, but the grids do not align exactly. Do not assume that taking literal 5 × 5 blocks is correct. Investigate area-overlap-weighted aggregation of valid pixels, recording coverage and masking, or another documented regridding method. A MODIS composite is not necessarily the mean of all daily observations in that window.

A 16-day NDVI composite cannot resolve the exact timing of rainfall within that 16-day period. Record this as a temporal-resolution limitation. NDVI is a greenness proxy, not a direct measurement of vegetation damage, water stress or crop yield.

## Phase C — Event definition and first comparison (Days 25–49)

Before developing the genuinely novel optimisation, decide what to keep in a private repository until the preprint. Keep public learning and baseline work available; do not publish unpublished novel methods prematurely. Freeze a year-based training/validation/test protocol before tuning; compute climatologies, thresholds and other fitted transformations on training years for the held-out evaluation.

| Days | Dates | Work | Milestone |
|---|---|---|---|
| 25–36 | Fri 8 Jan 2027 – Thu 21 Jan 2027 | Define candidate rainfall events; specify threshold, duration, spatial extent and lag; build a transparent event-definition function | Reproducible candidate definitions |
| 37–43 | Fri 22 Jan 2027 – Fri 29 Jan 2027 | Define training/held-out years and a detection-skill or figure-of-merit strategy; avoid tuning on the test years | Validation and scoring plan |
| 44–49 | Sat 30 Jan 2027 – Fri 5 Feb 2027 | Run a first controlled scan of candidate definitions and compare against the percentile baseline; assess search-space sensitivity and the look-elsewhere effect without tuning on held-out years; identify plausible target journal and check its policy | **Milestone 3: first optimised-versus-baseline result (5 Feb)** |

## Phase D — Robustness, ML comparison and uncertainty (Days 50–74)

| Days | Dates | Work | Milestone |
|---|---|---|---|
| 50–60 | Sat 6 Feb 2027 – Thu 18 Feb 2027 | Robustness to season window, wet-day cutoff, spatial/temporal choices, and alternative rainfall data; verify IMD documentation and cross-check suspicious dates with GPM IMERG and ERA5 (account for rainfall-day conventions) | Robustness results |
| 61–67 | Fri 19 Feb 2027 – Fri 26 Feb 2027 | Build a modest, carefully validated ML baseline; compare fairly with the statistical method | ML comparison |
| 68–74 | Sat 27 Feb 2027 – Sat 6 Mar 2027 | Uncertainty with dependence-aware resampling or other justified method, sensitivity, held-out evaluation and final figure checks | **Milestone 4: figures frozen (6 Mar)** |

## Phase E — Writing and preprint preparation (Days 75–92)

| Days | Dates | Work | Milestone |
|---|---|---|---|
| 75–82 | Mon 8 Mar 2027 – Tue 16 Mar 2027 | Draft methods, data, results and limitations | Complete first manuscript draft |
| 83–88 | Wed 17 Mar 2027 – Tue 23 Mar 2027 | Internal revision, references, reproducibility and figure checks | Submission-ready draft |
| 89–92 | Wed 24 Mar 2027 – Sat 27 Mar 2027 | Final revision, licence and CITATION.cff, versioned release and archived DOI (e.g. Zenodo) where appropriate; preprint preparation | **Milestone 5: preprint target (27 Mar)** |

## After the preprint

- Submit to a suitable journal after checking scope and standards.
- Send the preprint to relevant groups and apply for suitable PhD/postdoctoral opportunities.
- Keep application deadlines in `docs/targets_and_outreach.md`; deadlines may be earlier than the preprint.
- Do not delay an application solely because the paper is not yet a preprint if the opportunity is suitable and the existing research work is relevant.

## Honest project-management notes

- These are planning targets, not guaranteed completion dates. A new research domain often takes longer than expected.
- If a day slips, preserve the task order and shift later dates; do not silently renumber completed work.
- A null or negative result is still scientifically useful if the comparison is rigorous and honestly reported.
- Do not describe planned NDVI, ERA5, GPM, optimisation or ML work as completed.
- If data access or QA blocks Days 13–17, finish the prerequisite before claiming later analyses; postpone Milestone 2 rather than forcing a result.
- Keep the remaining IMD diary verification checklist open (Pai et al. citation, interpolation, station count, day convention, Mumbai station peak, suspicious values).
- Application deadlines are independent of research milestones. Handle urgent opportunities as soon as they are verified.
