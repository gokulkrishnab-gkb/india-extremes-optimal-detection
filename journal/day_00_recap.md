# Day 0: Recap of what I understood before the journal started

*Written in my own words and corrected after review. Details are in `docs/background_notes.md` and `data_diary_IMD.md`.*

## The research question
Extreme rainfall events are usually defined by a fixed convention, such as days above the 95th percentile of monsoon-season rainfall at each grid cell. The choice of 95, and of what counts as an "event", is arbitrary, and the rule ignores duration, spatial extent and impact. I want to test whether the definition can be optimised.

## The data
- **IMD gridded daily rainfall, 0.25 degree, 2001-2020**, my baseline rainfall data. IMD makes it by interpolating readings from rain-gauge stations onto a regular grid.
- One day is a map of 129 x 135 = 17,415 **grid cells**. A cell is not one gauge: its value is estimated from nearby gauges, so values are interpolated, and quality is lower where gauges are few.
- 12,451 cells are NaN on every day, and no cell is NaN on only some days. The product only covers India's land area, so ocean and neighbouring countries have no data. That leaves **4,964 land cells**, each with all 7,305 days.
- Daily rainfall ranges from 0 to 822.06 mm.

## The suspicious maximum
- The 822 mm value is on 2001-10-06 at 22.25 N, 79.0 E (central India).
- I checked the days around it (about 1,950 mm over six days, then almost nothing), the neighbouring cells (one sharp peak, with 16 mm one cell to the south), and the top ten values with dates and coordinates.
- Conclusion so far: **suspicious, not proven to be an artefact.** It is also outside JJAS, so it does not enter the baseline. To settle it I need a second dataset (IMERG or ERA5) later.
- The map I drew was of 2005-07-27 (the Mumbai deluge), a real event shown for contrast. It was not a map of the 822 mm day.

## The seasonal cycle
- The curve is the **all-India area-weighted mean** rainfall (average over all land cells, weighted by cos(latitude)), averaged over the 20 years for each day of year.
- JJAS (days 152 to 273) holds **75.8%** of annual all-India rainfall, and a wider window (15 May to 15 Oct) holds 83.1%.

## Two different filters (important)
| Filter | What it removes | Why |
|---|---|---|
| **Season filter: JJAS only** | The dry season | A percentile assumes the days come from one distribution. Mixing the monsoon with the dry season would make the threshold meaningless. |
| **Wet-day filter: rain of 1 mm or more** | Dry days inside the season | The threshold then describes how hard it rains when it rains. |

The wet-day filter does **not** preserve how often it rains. It removes that information from the threshold, so the threshold measures intensity only. Frequency (the number of wet days) is tracked separately, which is what I count on Day 1. In the baseline I compute both versions (all days and wet days) and compare them. The wet-day version is a convention I chose, not a truth.

## Open questions
- Is the 822 mm value real? (Needs a second dataset.)
- How many wet days does each land cell have, and is any cell too thin for a reliable 95th percentile? (Day 1.)
