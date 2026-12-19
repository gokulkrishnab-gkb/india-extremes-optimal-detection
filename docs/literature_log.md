# Literature log

*One entry per paper, filled in after reading. The aim is to answer one question: what is already known about defining extreme events by their impacts, and where is the gap for this project? Detailed notes for each paper are in `docs/papers/`.*

## Overview

| # | Paper | Topic | Relevance (high / medium / low) | Read on | Detailed notes |
|---|---|---|---|---|---|
| 1 | Zhao, Horvat and Gao (2025), *Environ. Res. Lett.* 20, 024048 | Optimal thresholds for extreme events, defined by occurrence rate | High (closest in climate extremes; states the "do not mix definitions with impacts" principle) | Day 9 | `docs/papers/zhao2025_opt.md` |
| 2 | Landslide rainfall thresholds paper, *Landslides* (DOI 10.1007/s10346-021-01704-7) | Thresholds optimised against impacts | | Pending (planned Day 19) | |

---

## Paper 1: Zhao, Horvat and Gao (2025), "An optimal path threshold method for rigorously identifying extreme climate events"

*Environmental Research Letters* 20, 024048. DOI: 10.1088/1748-9326/adae24 (open access). Code: https://github.com/EMPIRIC2/OPT_method

| Field | Notes |
|---|---|
| One-sentence summary | A dynamic-programming method that picks the threshold combination whose occurrence rate matches a chosen severity, so different kinds of extremes can be compared at equal rarity. |
| Goal | Consistent, comparable definitions of single-variable and compound extreme events. |
| Optimised quantity | The sum of occurrence rates p along a monotone path through threshold space (largest sum), which makes every threshold effective. It is not optimal for any outcome. |
| Data and impact | gridMET temperature, VPD and wind; lake surface temperature. Case studies: Lake Mead heatwaves, hot-dry-windy events in California. No impact data in the optimisation, by principle. |
| Figure of merit | None. Severity is defined by occurrence rate (a return-period analogue). |
| Validation | None shown. The wildfire link is a coincidence of dates. |
| Robustness | Sensitivity to the step size only (0.5%, 1%, 2%), in one case, in the supplement, described as similar with minor differences. |
| Stated limitations | High computational cost (suggests aggregating to regions); depends on the baseline period; daily data recommended. |
| Relation to my project | Different notion of "optimal" (equal rarity versus best detection of an impact). I calibrate to an impact and validate on held-out years. I will have to argue explicitly against the "do not conflate with impacts" principle. Reusable: occurrence rate as a common scale, regional aggregation, sensitivity tests (extended). |
| **Key criticism (mine)** | The authors propose a systematic optimisation algorithm. They have not demonstrated that the resulting threshold combinations are independent of the researcher's initial definition of the search space. (Checked: only the step size is tested, qualitatively; the range and the objective are not. See the paper notes, section 7A.) |

---

## Paper 2: Landslide rainfall-thresholds paper

*Landslides.* DOI: 10.1007/s10346-021-01704-7. (Add the authors and year from the journal page.)

| Field | Notes |
|---|---|
| One-sentence summary | |
| Goal | |
| Optimised quantity (what does "optimal" mean?) | |
| Data and impact | |
| Figure of merit | |
| Validation | |
| Robustness and uncertainty | |
| Stated limitations | |
| Relation to my project (difference, and what I could reuse) | |
| Key criticism | |

**Status:** not completed. Read selectively on Day 19; fill the table only after checking the paper.

---

## Gap statement (to write on Day 20)

*One paragraph: what is known, what is not, and what this project adds.*

## Papers to read next

- Paper 2 (above).
- Broader impact-based extreme-event literature (Day 18).
- Check the reconstructed Zhao equations directly against the published paper before citing them.

See [timeline](timeline.md) for current target dates.
