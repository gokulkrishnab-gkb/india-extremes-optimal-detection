# Paper notes: Zhao, Horvat and Gao (2025), the Optimal Path Threshold (OPT) method

**Citation.** Bingjie Zhao, Christopher Horvat and Huilin Gao (2025), "An optimal path threshold method for rigorously identifying extreme climate events", *Environmental Research Letters* 20, 024048. DOI: 10.1088/1748-9326/adae24. Open access (CC BY 4.0). A Letter, from the focus issue on natural hazards, disasters and extreme events. Published 4 February 2025.

**Code and data.** Code: https://github.com/EMPIRIC2/OPT_method. Data: gridMET (air temperature, vapour pressure deficit, wind) and a global lake surface temperature dataset on Zenodo.

**Status.** Read by me (Gokul) on Day 9. These notes were prepared from my reading and a second pass by Claude, and paraphrase the paper. Anything marked **(reconstruction)** is not stated in the text I could read.

---

## 1. One-sentence summary

The paper proposes a dynamic-programming method that chooses, for events defined by several thresholds, the threshold combination whose **occurrence rate** matches a chosen severity level, so that different kinds of extreme events can be compared at the same rarity.

## 2. The problem it addresses

- The same word "extreme" is defined differently across studies and variables, so severity and counts cannot be compared.
- Single-variable events (heatwaves) are usually defined by a fixed percentile, a seasonally varying percentile and a minimum duration, with parameters chosen subjectively. Compound events (hot, dry and windy) involve several thresholds, and there is no accepted standard.
- Floods are easy by comparison, because one variable and a return period set the severity.
- Aim: a general, adaptive way to define events by their **severity, meaning their average occurrence rate** in a baseline period.

## 3. The key idea: occurrence rate

The occurrence rate **p** is the share of days in the baseline period that belong to an extreme event, after applying all the threshold filters. In symbols, p = (sum of the durations D_i of the n events) / N, the total number of days **(reconstruction: equation 1 was not visible; this follows from the definitions given)**.

- A smaller p means a stricter screening, so a more severe event.
- It plays the role of a return period.
- Different threshold combinations give different p, and the same p can come from many combinations. OPT picks one combination per p.
- p depends on the chosen baseline period.

## 4. The method

**The four steps.**
1. Choose the **range and interval** of each threshold, according to the research subject.
2. For every threshold combination, identify the events and compute p. This gives an occurrence-rate matrix **P**.
3. Pick the **optimal path** through P: the series of p values, with their threshold combinations, from the strictest to the loosest.
4. For a target occurrence rate p_t, find the p on the path that is closest to it, and use that threshold combination.

**The path.** Take two thresholds Ti and Tj. Start at the strictest corner (100th and 100th percentile, where p = 0), and lower one threshold by one interval at each step until reaching (0th, 0th) where p = 100%. With a 10% interval that is always 20 steps. All such monotone routes are "shortest paths". The **optimal** one is the route with the **largest sum of p values** along it.

**Why that criterion.** The paper's argument: the path with the largest sum makes both thresholds matter, while the path with the smallest sum can make one threshold ineffective. So "optimal" means "all thresholds act".

**Dynamic programming.** The best sum up to each cell (i, j) is built iteratively, keeping the path information, and the last cell gives the optimal path. The standard recurrence is dp[i][j] = P[i][j] + max(dp[i-1][j], dp[i][j-1]) **(reconstruction: equation 2 was not visible)**. A three-threshold version is in the supplement (text S1).

**Parameters.** Typical ranges: 100th to 80th percentile for two thresholds, 100th to 60th for three. A smaller interval gives more precision and costs more computation.

## 5. Case studies and findings

| Case | Data | Definition | Main findings |
|---|---|---|---|
| **Lake Mead heatwaves** (air vs lake), baseline 1981-2020 | gridMET air temperature (about 4 km), lake surface temperature (satellite and model), lake polygon from GRanD | 15-day moving window, then a fixed percentile and a seasonally varying percentile, lasting more than 3 days | With the same 95th or 90th thresholds, lake heatwaves are about 3.5 times as frequent as air heatwaves. At 95th, air heatwaves appear once in 40 years; at 90th, in 5 years. At p = 1 per mille, the thresholds are fixed 99th and seasonal 97th (lake), and fixed 97th and seasonal 91st (air). At equal severity the counts become comparable. Both kinds have become more frequent recently, air heatwaves more so. |
| **Hot, dry and windy events, Whiskeytown, California**, 1980-2022 | gridMET temperature, vapour pressure deficit, 2 m wind speed | simultaneous exceedance of three fixed thresholds | At p = 0.5 per mille: temperature 96th (30.3 C), VPD 96th (3.5 kPa), wind 88th (3.3 m/s). At 1 per mille: 94th, 96th, 86th. At 2.5 per mille: 94th, 94th, 80th. The wind percentile comes out much lower than the other two. The most severe events are mostly after 2014, with 2017 the most frequent year, and the only 3-day moderate-severity event is in 2018, the year of the Carr Fire. |

**Other statements.**
- The method works at any spatial scale, but traversing all combinations is costly, so for large areas the authors suggest aggregating to regions (watersheds, counties) instead of running it on millions of grid cells.
- Daily data are recommended, and monthly or yearly data are discouraged.
- Different datasets give different absolute thresholds at the same percentile, for example reanalysis wind versus station wind. The authors say the number and timing of events is unaffected.
- Sensitivity test: the interval was varied (0.5%, 1%, 2%) on the Lake Mead data. The authors report that the overall shape and direction of the paths remain similar, with minor differences at some points, and that this does not significantly affect the method (supplementary figure S3, which I have not seen).

## 6. Strengths

- Simple, interpretable, and no complex statistics.
- Gives a common scale for different kinds of events, like a return period.
- Handles several thresholds and variables, and does not need the variables' distributions or independence.
- Code and data are public.

## 7. Critique

### A. Key criticism (mine, retained)

> The authors have proposed a systematic optimisation algorithm. They have not demonstrated that the resulting threshold combinations are independent of the researcher's initial definition of the search space.

**Checked against the paper (added by Claude).** The criticism is largely right, but the paper does test one part of the search space, so the wording should be precise:

| Part of the search space or set-up | Tested in the paper? |
|---|---|
| Step size (interval): 0.5%, 1%, 2% | **Yes**, but only on the Lake Mead heatwave data, only for the two-threshold case, in the supplement, and described qualitatively ("similar shape, minor differences"). No measure of how much the selected threshold combinations change. |
| Range (for example 100th to 80th versus wider) | **Not in the main text.** It is set by a rule of thumb because "the probability is very low" beyond that. |
| The objective: largest sum of p along the path | **Not tested.** The justification is an argument (all thresholds act), not a comparison with alternative objectives. |
| Baseline period | Acknowledged as a dependence, not tested. |
| Duration rule (more than 3 days) and 15-day smoothing | Taken from the traditional framework, not varied. |
| Choice of which thresholds form the definition (fixed plus seasonal percentile) | Taken as given. |

So the output is **conditional on choices the researcher makes**, which the paper partly acknowledges ("key parameters ... varying trajectories"). The word "independent" may be too strong a standard, since a search space always bounds the answer. A sharper form of the criticism: *the paper shows stability only with respect to the step size, qualitatively and in one case, and does not show that the selected threshold combinations are stable with respect to the range, the path-sum objective or the other set-up choices, so the claim of "objective" thresholds is stronger than what is demonstrated.*

### B. Further points from the reading (added by Claude; to confirm or discard on a second read)

1. **"Optimal" is a path-selection rule, not optimality for any outcome.** The largest-sum criterion ensures every threshold participates. It is not tied to a loss, an impact or a skill score. Non-uniqueness (many combinations give the same p) is resolved by this convention.
2. **No uncertainty on the thresholds or event counts.** At p = 0.5 per mille over 43 years (about 15,700 days), the expected number of event days is about 8 (my arithmetic); at 1 per mille about 16. Statements about "most frequent year" and trends rest on a handful of events, and no bootstrap or confidence interval is reported.
3. **No validation.** There is no held-out period or comparison with an independent measure. The link to wildfires is a coincidence of dates (2017 and 2018, the Carr Fire), not a test.
4. **Severity here means rarity.** Equal occurrence rate means equally rare, not equally damaging.
5. **Single-threshold case is trivial.** For one threshold, the percentile equals the occurrence rate, so the method adds nothing there. The value is in multi-threshold definitions.
6. **Computation.** Traversing all combinations is costly, which the authors acknowledge. For a 4,964-cell grid it would need aggregation.

## 8. What the paper says about impacts

The method **follows the principle that the definition of an extreme event should not be conflated with its impacts.** Impacts are meant to come afterwards: with historical loss records one can relate losses to severity levels (occurrence rates) for each region, and then find the occurrence rate that corresponds to a given level of loss. So impact enters as a mapping from loss to occurrence rate, in a second step, and not inside the optimisation.

## 9. Relation to my project

| | OPT (this paper) | My project |
|---|---|---|
| What "optimal" means | equal rarity (occurrence rate) across kinds of events; all thresholds effective | best separation of impactful from non-impactful events, by a skill or significance score |
| Impact in the optimisation | no, by principle | yes, as the target |
| What is varied | threshold percentiles (two or three) | threshold, duration, spatial extent, lag |
| Validation | none shown | calibration years versus held-out years |
| Uncertainty | not quantified | bootstrap or similar, and a trial-factor correction for scanning many cuts |
| Variable | heat, VPD, wind (temperature-like) | rainfall, with a vegetation response |
| Scale | single sites or regions | a national grid of 4,964 cells |

**A connection to my own Day 3 result.** The "95th percentile" label gave different occurrence rates in my two conventions: the share of all days above the threshold was 4.99% for the all-days version and 2.27% for the wet-day version. In OPT's language, the same percentile label did not mean the same severity. That is the problem the paper describes.

**What I could reuse.**
- Occurrence rate as a way to compare conventions on equal footing.
- Aggregating to regions to cut computation.
- Their sensitivity analysis on the interval as a model for my robustness tests, but extended to the range and the objective.
- The public code, as a check of my own implementation.

**Likely referee objection, and my answer.** The paper states that definitions should not be mixed with impacts. My answer would be that I do not *define* extremes by their impacts. I *calibrate an event definition for detecting an impact*, as in landslide research, and I evaluate it out of sample. This needs to be argued explicitly in my introduction, with the landslide paper as precedent.

## 10. Open questions for a second reading
- What exactly does supplementary figure S3 show, and how large are the "minor differences"?
- Is the choice of the largest-sum path justified anywhere beyond the paper's own argument (its section 2)?
- Does the three-threshold case (supplement text S1) behave like the two-threshold case?
- What are the exact equations (1) and (2)? Check them against the PDF.
- Does the public code include any sensitivity tests that the text does not mention?
