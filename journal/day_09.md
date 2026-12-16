# Day 9: Literature, first two papers

Date done: 

## What I did today
- Read two papers: the Optimal Path Threshold (OPT) paper and the landslide rainfall-thresholds paper.
- Filled in their entries in `docs/literature_log.md`.

## Why these two

| Paper | Why it is first |
|---|---|
| **Zhao, Horvat and Gao (2025), "An optimal path threshold method for rigorously identifying extreme climate events", *Environmental Research Letters* 20, 024048** (open access; DOI 10.1088/1748-9326/adae24) | The closest paper in climate extremes that *optimises event definitions*. It also states the principle that a definition of extremes should not be mixed up with impacts, which is the main objection to my approach, so I need to understand it. |
| **Landslide rainfall thresholds paper, *Landslides*** (DOI 10.1007/s10346-021-01704-7) | The closest *method*: thresholds tuned against observed impacts using skill scores, with tests of robustness to wrong labels and of how many events are needed. |

## Reading plan (about 1 hour, skim the rest)

**Paper 1, the OPT paper (about 30 minutes).**
- Read: the abstract; the introduction (the paragraphs on how extremes are defined by percentile thresholds and durations, and why this is subjective); Section 2 (the method, with Figure 1); the last part of Section 4.1 (where it says definitions should not be conflated with impacts).
- Skim: the two case studies (Lake Mead heatwaves; hot, dry and windy events in California). Look only at what data they use and how they compare with a fixed percentile.
- Skip: reference lists, supplementary text.

**Paper 2, the landslide paper (about 30 minutes).**
- Read: the introduction; "Threshold estimation methods" (note the true skill statistic formula); "Assessment of statistical properties"; the conclusions.
- Skim: the results figures.
- Skip: "Synthetic data generation" (the rainfall and slope-stability model).

## What to extract (the same questions for both papers)

| # | Question | Where it goes in the log |
|---|---|---|
| 1 | What is the goal of the paper, in one sentence? | Goal |
| 2 | What does "optimal" mean here? What is being optimised? | Optimised quantity |
| 3 | What data are used, and is there an impact or outcome in the data? | Data and impact |
| 4 | What figure of merit or score is used? | Figure of merit |
| 5 | How is it validated? Is there a calibration and a validation split? | Validation |
| 6 | How do they test robustness and uncertainty? | Robustness |
| 7 | What are the stated limitations? | Limitations |
| 8 | How is my project different, and what could I reuse? | Relation to my project |

## Concepts that will come up (in simple words)

- **Occurrence rate (OPT).** The fraction of days on which an event of the chosen kind occurs. It is like a return period: a smaller rate means a more severe event.
- **"Optimal" has different meanings.** In the OPT paper it means choosing thresholds so that events of different kinds are *comparable in severity*. In the landslide paper it means choosing the threshold that best *separates triggering from non-triggering events*. Mine would mean the second kind, applied to vegetation impact.
- **Confusion matrix.** The four counts: hits (an alarm and an impact), misses (no alarm but an impact), false alarms (an alarm and no impact), correct negatives.
- **True skill statistic (TSS)** = hit rate minus false-alarm rate. In collider terms, the signal efficiency minus the background efficiency. It differs from the significance s/sqrt(b) that I know from cut-and-count, so choosing the figure of merit is a design decision for my project.
- **Class imbalance.** Impact events are rare, so plain accuracy is misleading. The landslide paper notes that non-triggering events outnumber triggering ones by about ten to one.
- **Calibration and validation.** Tune on one part of the data, test on another. My version is training years and held-out years.
- **Robustness to wrong labels, and sampling variation.** How much the result changes if some labels are wrong or if the sample is different. My NDVI-based impact labels will be noisy, and I have only 20 seasons, so both matter.

## My notes after reading

Paper 1 (OPT):

Paper 2 (landslides):

## What this means for my project

- Is my idea new? What is the difference from each paper?
- What can I reuse (the metric, the validation scheme, the robustness tests)?
- Which objection might a referee raise, and how would I answer it?

## Confusions and questions to ask
-

## Tomorrow (Day 10)
Literature, other strands, with Claude: how extreme events are defined in attribution studies, impact-based thresholds for crops and vegetation, and how definitions of rainfall extremes in India affect conclusions.