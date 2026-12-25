# Rainy-day test: rules written before running

Date: 25 December 2026

## Idea
The same 16-day rain total can fall as a few heavy bursts or over many rainy, cloudy days. Long cloudy spells would hide the satellite and might also slow plant growth. If so, the number of rainy days should explain part of the gap between hidden and visible heavy-rain events.

## Set-up (unchanged from the matched comparison in notebook 05)
- Cells: driest two-thirds of land cells. Windows: 7 monsoon windows a year, 2001-2020.
- Heavy: top 5% of the cell's 16-day rain. Hidden: no usable NDVI in the same window.
- Outcome: NDVI anomaly in the next window.
- Controls: same cell and calendar window, year, rain class.
- Errors: leave out one year at a time (jackknife). This allows for neighbouring cells sharing storms.
- Rainy day: 2.5 mm or more (IMD definition).

## Steps and pass rules

| Step | Question | Passes if | Otherwise |
|---|---|---|---|
| A | Does the gap survive finer rain matching? | Gap is negative and more than 2 errors | Under 1 error: gone. Between 1 and 2: unresolved |
| B | Do hidden heavy events have more rainy days at the same total? | At least 0.5 day more, and more than 2 errors | The idea fails at its first link |
| C | At the same total, do more rainy days mean less later greening in heavy windows? | Slope is negative and more than 2 errors | No evidence that rainy days matter for greening |
| D | Does adding rainy days shrink the gap? | Shrinks by half or more: explains it | Under a quarter: does not. Between: partly |

Finer rain matching in step A: add z, z squared and z x heavy to the controls, where z = log(1 + rain) - log(1 + the cell's 95th percentile).

Step D is only meaningful if the gap is not gone at step A.

## What each result would mean
- **Gap gone at A:** rain amount alone accounts for the difference. The bias of visible-only results remains, and correcting by rain amount may be enough. A smaller but usable result.
- **A passes, D explains:** rainy days are the missing variable, and daily rain data can be used to correct the bias.
- **A passes, D does not:** something rain data does not capture is involved. Next step is the microwave cross-check and a Bayesian model with stated assumptions.

## Rules
- No changes to these definitions after seeing results. Anything extra is labelled exploratory.
- Already seen: the hidden-visible gap (-0.0099 +/- 0.0050). Not yet looked at: rainy-day counts.