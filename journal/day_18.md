# Day 18: Does the timing in the monsoon change the response?

Date: Tue 22 Dec 2026

## In one paragraph

The global study by Cheng et al. (2026) found that timing in the season is the most important event characteristic for the vegetation response to soil moisture extremes. I tested the same question on our data by splitting the monsoon windows into early (June to July) and late (August to September). For the top-5% rule the response is the same in both parts. For the broad contrast of wet against dry windows it is larger early (+0.028 against +0.019), but this is only about 2.2 standard errors if treated as independent, so it is a hint. The main lever for the event definition is still the threshold, because the response saturates near the 75th percentile.

## 1. What I did

```mermaid
flowchart TD
    A["Literature: timing is the top factor<br/>in the global study"] --> B["Split monsoon windows<br/>early days 161 to 193<br/>late days 209 to 257"]
    B --> C["Two contrasts in each part<br/>top 5 percent against other<br/>wet 75th percentile and up against dry below median"]
    C --> D["Within-year differences<br/>NDVI anomaly in the next window<br/>20 yearly values each"]
    D --> E["Top 5 percent: same early and late<br/>Wet against dry: larger early, 2.2 SE"]
    E --> F["Keep timing as a minor parameter,<br/>threshold stays the main lever"]
```

## 2. Method

- **Windows:** early = composite start days 161, 177, 193 (about 10 June to 28 July); late = days 209, 225, 241, 257 (about 28 July to 30 September).
- **Response:** the NDVI anomaly (detrended) in the **next** window, since the same-window NDVI is thinner in heavy rain because of cloud.
- **Contrast 1:** top 5% of the cell's own windows against all other windows (the Day 16 baseline rule).
- **Contrast 2:** windows at or above the cell's 75th percentile (wet) against windows below its median (dry).
- **Statistics:** for each year, the difference of the mean anomaly between the two groups (within the same year, so wet years cannot favour either group); the mean and SE across the 20 years. Region: the driest two-thirds by mean JJAS rainfall.

## 3. Results

| Part of the monsoon | Top 5% minus other | Wet minus dry |
|---|---|---|
| Early (days 161 to 193) | +0.0109 (SE 0.0040) | +0.0278 (SE 0.0034) |
| Late (days 209 to 257) | +0.0100 (SE 0.0027) | +0.0188 (SE 0.0023) |

- **Top 5%:** the difference between early and late is 0.0009, much smaller than the SEs. No dependence on timing.
- **Wet against dry:** early minus late = 0.009. The SE of the difference would be about 0.004 if the two were independent. They share the same 20 years, so this is only a rough indication (about 2.2 SE).
- **The extreme contrast is about half the broad contrast** in both parts of the season. This agrees with the Day 16 dose-response: the "other" group of the top-5% contrast still contains wet-but-not-extreme windows with a similar response, which dilutes the contrast.
- **Possible reason for the larger early response (a guess, untested):** early monsoon rain starts the change from dry to green when vegetation is most water-limited.

## 4. Caveats

- Four contrasts were tested, so the 2.2 SE hint is weaker than it looks.
- July cloud makes the NDVI coverage of the early next-windows thinner; the number of valid cells was not compared between the groups.
- The pooled result covers the driest two-thirds of cells, which mix several vegetation types.
- The early and late groups have different numbers of windows, which explains the different SEs.

## 5. What I learned

- A question taken from the literature (does timing matter?) can be tested quickly on our own data once the pipeline exists.
- Two contrasts can tell different stories: the extreme tail contrast was flat in timing, while the broad one was not.
- A smaller contrast for "extreme" than for "wet" is the same saturation message seen from another side.
- (Add your own lines here.)

## 6. Decisions and open questions

| Question | Answer today |
|---|---|
| Does timing matter for the top-5% response? | No (+0.0109 early against +0.0100 late) |
| Does timing matter for the wet-against-dry response? | Maybe, larger early; a hint at about 2.2 SE |
| Keep timing as a parameter in the optimisation? | Yes, as a minor one. Threshold is the main lever. |
| What does "best" mean for an event definition? | Open. To define before optimising (Milestone 2/3). |
| Impact target (NDVI only, or add crop yield)? | Open, Milestone 2 |

## 7. Next

- Check whether district-level crop yield data for India are available and usable (candidate second impact target).
- Define the objective for "best" event definition (what the optimisation will maximise).
- Check the number of valid NDVI cells in early against late next-windows (to rule out a coverage effect).
- Milestone 2 write-up: impact target, objective, parameters to optimise, validation design (held-out years).

## 8. Update and commit

```bash
git status
git add journal docs
git commit -m "Day 18: season timing split of the rain response"
git push
```

- Add the numbers above to the data diary or `docs/stats_notes.md` (within-year difference, SE across years).
- Add to `docs/glossary.md`: contrast, stratify (split by a variable).
- Commit the notebook only after Kernel, then Restart and Run All, works.