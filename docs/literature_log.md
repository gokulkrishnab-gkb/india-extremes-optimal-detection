# Literature log

*One entry per paper, filled in after reading. The aim is to answer one question: what is already known about defining extreme events by their impacts, and where is the gap for this project? Detailed notes for each paper are in `docs/papers/`.*

## Overview

| # | Paper | Topic | Relevance (high / medium / low) | Status | Detailed notes |
|---|---|---|---|---|---|
| 1 | Zhao, Horvat and Gao (2025), *Environ. Res. Lett.* 20, 024048 | Optimal thresholds for extreme events, defined by occurrence rate | High (closest in climate extremes; states the "do not mix definitions with impacts" principle) | Read on Day 9 | `docs/papers/zhao2025_opt.md` |
| 2 | Landslide rainfall thresholds paper, *Landslides* (DOI 10.1007/s10346-021-01704-7) | Thresholds optimised against impacts | High (closest method) | **Deferred to Day 18 (Wed 30 Dec)**; read selectively | |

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

*Landslides.* DOI: 10.1007/s10346-021-01704-7. (Add the authors and year from the journal page.) **Deferred to Day 18 (Wed 30 Dec).** Read selectively: the introduction, the threshold-estimation methods (the skill score), the robustness and sampling-variation part, and the conclusions. Skip the synthetic-data simulation.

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

---

## Papers to read next (Day 17 (Tue 29 Dec), other strands)

| Priority | Paper or topic | Why | Link |
|---|---|---|---|
| High | Extreme weather should be defined according to impacts on climate-vulnerable communities | Impact-based thresholds built with logistic regression (Nairobi informal settlements) | https://pmc.ncbi.nlm.nih.gov/articles/PMC12360233/ |
| High | Pathways and pitfalls in extreme event attribution (Climatic Change) | How event definitions are chosen in attribution studies | https://link.springer.com/article/10.1007/s10584-021-03071-7 |
| High | Threshold effects of extreme weather events on cereal yields in India (Climatic Change) | Objective thresholds against an impact, in India | https://link.springer.com/content/pdf/10.1007/s10584-021-03051-x.pdf |
| High | Vegetation responses to hydrological extremes (Biogeosciences) | How NDVI responds to dry and wet extremes | https://bg.copernicus.org/articles/23/5117/2026/ |
| Medium | IPCC SREX, Chapter 3 | Background: duration and area matter for impacts | https://www.ipcc.ch/site/assets/uploads/2018/03/SREX-Chap3_FINAL-1.pdf |
| Medium | Pitfalls in diagnosing temperature extremes | Problems of percentile-based definitions | https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10948863/ |
| Medium | Modified heavy-rainfall index and MODIS NDVI for vegetation stress (Remote Sensing) | Closest data setup: rainfall extreme index with NDVI | https://www.mdpi.com/2072-4292/18/5/768 |
| Medium | Ecosystem productivity and extreme climate conditions across Indian basins (Scientific Reports, 2019) | Impact of extremes on Indian vegetation | https://www.nature.com/articles/s41598-019-55067-0 |
| To find | Naga Rajesh et al.: long-term relationships of MODIS NDVI with rainfall, land surface temperature, soil moisture and groundwater storage over the monsoon core region of India | Same data pairing in India | (search for the exact citation) |
| To find | IISc (Chakraborty group): rainfall extremes defined with spatially collocated events on IMD data | The definition changes the conclusions, in India | (search for the exact citation) |

## Search log

| When | Query | Outcome |
|---|---|---|
| Dec 2026 | impact-based definition of extreme events optimal threshold selection climate extremes | OPT paper; impact-based threshold studies; WWA definitions |
| Dec 2026 | rainfall intensity-duration thresholds landslides ROC optimal threshold true skill statistic calibration | The landslide threshold literature (Paper 2 and relatives) |
| Dec 2026 | vegetation response to extreme rainfall events NDVI India monsoon threshold event definition | Vegetation and extremes studies; India NDVI studies |

## Gap statement (to write on Day 18 (Wed 30 Dec))

*One paragraph: what is known, what is not, and what this project adds.*

Draft thoughts so far: the broad idea is not new (impact-based thresholds exist in several fields; optimised thresholds exist in climate extremes without impacts and in landslides with impacts). Not yet found: a joint optimisation of threshold, duration, spatial extent and lag against a gridded vegetation response for monsoon rainfall, validated on held-out years and compared with the percentile rule. This is a hypothesis, not a finding.
