# Day 19 (23-24 December 2026): does rain hide its own effect?

## What I did

```mermaid
flowchart TD
    A[Grid of thresholds and lags, Cell 14] --> B[Found a flaw: the score prefers the loosest cut]
    B --> C[Searched for a better research question]
    C --> D[New question: does rain hide its own effect?]
    D --> E[Efficiency curve: usable NDVI against rainfall]
    E --> F[Common sample: same cases for both windows]
    F --> G[Probe: check hidden events using the next window]
    G --> H[Matched comparison: like with like]
    H --> I[Next: robustness checks]
```

## What I learned

- **Flaw in my score.** "Flagged minus unflagged" gets larger as the threshold gets looser, mostly because of dry windows. It cannot choose a good threshold.
- **What is already done.** Rainfall thresholds for Indian crop yields, and bootstrap checks of the "best lag", both exist. So neither is new.
- **Efficiency curve.** The share of usable data against rainfall, like a trigger efficiency curve.
- **Hidden.** A cell-window with no usable NDVI value (fewer than 100 good pixels of 900, or no anomaly).
- **Common sample.** Compare two lags using only cases where both are usable.
- **Tag-and-probe idea.** I cannot see a hidden event in its own window, but I can usually see the next window.
- **Matched comparison.** Compare the same cell on the same calendar dates, then also allow for year and rain amount.
- **Leave-one-year-out error (jackknife).** Drop one year, refit, repeat for all 20 years.
- **Reading the two columns.** The gap for heavy events is the "ordinary windows" number plus the "extra for heavy" number.

## Results

Grid (all windows, lag of one window): difference +0.0204 at the 50th percentile, +0.0109 at the 95th, +0.0068 at the 99th.

### Usable NDVI against rain

| Rain class (percentile) | Same window | Next window |
|---|---|---|
| below 50 | 0.906 | 0.876 |
| 50-75 | 0.838 | 0.850 |
| 75-90 | 0.792 | 0.845 |
| 90-95 | 0.759 | 0.861 |
| 95-99 | 0.741 | 0.852 |
| above 99 | 0.687 | 0.857 |

### Heavy minus other (NDVI anomaly)

| Sample | Same window | Next window | Next minus same |
|---|---|---|---|
| all usable | +0.0081 ± 0.0013 | +0.0109 ± 0.0024 | +0.0029 ± 0.0021 |
| common sample | +0.0082 ± 0.0014 | +0.0136 ± 0.0022 | +0.0054 ± 0.0017 |

Next window when the same window was hidden: -0.0008 ± 0.0039. When it was usable: +0.0136 ± 0.0022.

### Matched comparison (next window)

| Controls | Hidden effect, ordinary windows | Extra effect, heavy rain |
|---|---|---|
| none | +0.0072 ± 0.0028 | -0.0162 ± 0.0044 |
| same cell and dates | +0.0096 ± 0.0048 | -0.0179 ± 0.0045 |
| + same year | +0.0070 ± 0.0030 | -0.0169 ± 0.0037 |
| + similar rain amount | +0.0019 ± 0.0028 | -0.0119 ± 0.0035 |

Gap for heavy events, hidden minus visible, last row: -0.0099 ± 0.0050. That is just under twice its error, so it did **not** pass the rule set before running it.

## What it means so far

- **Clear:** usable data falls with rain in the same window.
- **Fairly clear:** hiding goes with a different next-window value after heavy rain than in ordinary windows (extra effect, 3.4 times its error).
- **Borderline:** hidden heavy events being followed by less greening than visible ones (2.0 times its error).

This is a promising lead, not yet a finding.

## Open questions

- Rain matching is coarse: heavy rain has only two classes (95-99 and above 99).
- Is it a real plant effect (long cloudy spell, little sunlight, waterlogging) or a satellite effect (poorer next-window data)?
- Does it hold with the strict mask, with EVI, and with another pixel-count limit?
- Is this finding really new? A first search found nothing doing this. A full literature review is still needed.

## Decision

- The cloud question is the project.
- Bayesian analysis comes at the correction step, after the simple tests.
- Exam for any correction: fit on visible events only, predict the next-window values of hidden events from their rain, and compare with what was measured.

## Next

0. Write down the test plan and the pass rule before running any new variant.
1. Finer rain control, and number of rainy days from the daily IMD data.
2. Use the good-pixel counts (n_loose) in the yearly files.
3. Robustness: strict mask, EVI, all land cells.
4. Cross-check with microwave vegetation data (VODCA).

## Glossary words to add

efficiency curve, common sample, fixed effect, jackknife, missing not at random