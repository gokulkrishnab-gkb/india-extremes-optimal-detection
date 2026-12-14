# Day 8: Milestone 1: the baseline is complete

Date done: 

## What I did today
- Wrote the baseline up in one page (below).
- Updated the project README, the data diary heading, the timeline, the GitHub profile README and the CV.

## The baseline in one page

**Question.** How does the conventional definition of an extreme rainfall day behave on IMD gridded rainfall, 2001-2020?

**Method.** For each of the 4,964 land cells: take the June to September days (122 days x 20 years = 2,440 per cell), keep the wet days (rain of 1 mm or more), compute the 95th percentile as the cell's threshold, and call a day extreme if it is above it. Count extreme days per season, and fit trends.

| Result | Value |
|---|---|
| Data | 7,305 days, 129 x 135 grid, 4,964 land cells, fixed land mask |
| Wet days per cell | median 1,094 of 2,440 (about 45%); range 0 to 2,266; 10 cells below 200 |
| 95th percentile, median over cells | 31.0 mm/day (all days), 46.2 mm/day (wet days); the wet-day threshold is higher in every cell |
| Closure test | 4.99% of days exceed the all-days threshold; 2.27% of all days (5.05% of wet days) exceed the wet-day threshold |
| Extreme days per season | 2.77 on average (0 to 5.7 per cell); all-India value by season from 2.09 to 3.44 |
| Count vs wet days | correlation 1.0 |
| All-India trend | 0.016 per year (standard error 0.014, p = 0.264): no detectable trend |
| Per-cell trend test | 572 of 4,964 cells (11.5%) pass the 5% test; about 248 expected by chance; 55.9% have a positive slope |

## Five lessons

1. **Check the data first.** The land mask, NaN versus 0, and the suspicious extremes (for example about 1,950 mm in six days in central India in October 2001) came before any science.
2. **A threshold is a choice.** Dropping dry days raises the median threshold from 31 to 46 mm/day and cuts the number of extreme days per season from about 6.1 to 2.8.
3. **A definition can be tested.** The closure test confirmed that the code does what the definition says.
4. **A count of days above a percentile mostly measures how often it rains.** The map of extreme days is the map of wet days, scaled by 0.05. It mixes frequency with intensity, which is the weakness this project addresses.
5. **Twenty seasons are too few for trends, and maps of tests need multiple-testing care.** 572 passing cells against 248 expected does not prove real trends; the strongest blocks are in sparse-gauge regions.

## Limitations
- JJAS misses the main rains in the southeast and parts of the northwest.
- IMD values are interpolated and smooth extremes; some large values look suspicious.
- The baseline counts days, not events.
- Twenty seasons; neighbouring years and cells are not independent.

## What this sets up
The baseline is what the optimised definition must beat. The next question is what counts as "impactful", so the next steps are the literature search, the application deadlines, and the vegetation data (MODIS NDVI) as the impact target.

## Updates made today
- [ ] Project README replaced with the Milestone 1 version
- [ ] Data diary: heading "Planned baseline definition" changed to "Baseline results"
- [ ] `docs/timeline.md`, `docs/update_triggers.md`, `docs/targets_and_outreach.md` re-dated
- [ ] GitHub profile README: status and data lines
- [ ] CV: "Current research" entry
- [ ] Optional: git tag `milestone-1`

## Confusions and questions to ask
-

## Tomorrow (Day 9)
Read one background paper on extreme-event definitions (Claude will suggest one).
