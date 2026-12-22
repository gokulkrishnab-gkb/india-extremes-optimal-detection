# Day 17: Literature search for the gap statement

Date: Tue 22 Dec 2026

## In one paragraph

I ran four searches (impact-based event definitions, vegetation response to monsoon rain in India, sensitivity of extreme-event definitions, and the greening of India). I read search snippets and abstracts, not the full papers, so everything below is a first pass to be checked by reading. The main points: (1) published work already finds that vegetation responses to wet extremes are mixed and not driven by severity, which agrees with our dose-response result; (2) the Indian greening trend is documented and mostly attributed to irrigation and cropland management, which agrees with our "second layer"; (3) several papers say the choice of extreme definition changes the results and that statistical extremes need not be impactful, but I did not find anything that optimises the definition against a satellite impact signal with held-out validation. That is a tentative gap, not yet a confirmed one.

## 1. What I did

```mermaid
flowchart TD
    A["Our findings so far<br/>NDVI follows rain adequacy,<br/>extremes not special,<br/>upward NDVI trend"] --> B["Four searches"]
    B --> C["Vegetation response to extremes"]
    B --> D["India NDVI and monsoon rain"]
    B --> E["How the extreme definition changes results"]
    B --> F["India greening trend and its causes"]
    C --> G["Tentative gap statement v0"]
    D --> G
    E --> G
    F --> G
    G --> H["Next: read the key papers in full,<br/>search the nearest neighbours"]
```

## 2. What I found

| Topic | Source | What it says (from snippet or abstract) | How it relates to us |
|---|---|---|---|
| Vegetation response to extremes | [Biogeosciences 23, 5117 (2026)](https://bg.copernicus.org/articles/23/5117/2026/) (title and authors not captured) | Vegetation generally loses greenness in dry extremes, with consistent negative NDVI anomalies. Wet extremes give heterogeneous responses, both positive and negative. Site factors such as vegetation type, soil and climate can matter more than the severity of the extreme. | Agrees with our finding that NDVI responds to rain adequacy and that extremes are not special. |
| India, NDVI and rain | [Singh et al., Remote Sensing 2021](https://www.mdpi.com/2072-4292/13/21/4474/xml) | Central Indian forests, MODIS NDVI and CHIRPS rainfall 2001 to 2018. Rainfall is the key climate variable regulating vegetation growth in the tropics. | Similar data and period, different approach (regional, trend and anomaly based). |
| India, NDVI and rain | [Western Ghats study, Natural Hazards 2016](https://ideas.repec.org/a/spr/nathaz/v84y2016i1d10.1007_s11069-016-2426-6.html) | MODIS NDVI and rainfall in the southwest monsoon. The NDVI-rain relation depended on soil moisture and elevation, and fitted better with an antecedent precipitation index. | Suggests accumulated rain over several windows may matter, as we noted in the open caveat. |
| India, vegetation recovery | [Chandel and Chauhan 2023](https://ageconsearch.umn.edu/record/343162/files/Attributing%20Vegetation%20Recovery.pdf) | Vegetation recovery in central India during the monsoon is driven by soil moisture. | Supports the idea that soil moisture is the link between rain and NDVI. |
| India greening | [Chen et al., 2019](https://pmc.ncbi.nlm.nih.gov/articles/6376198) | China and India lead the greening through land-use management; multiple cropping, fertiliser and irrigation. Also mentions sensor calibration loss as a problem in some older satellite data. | Supports the real-greening part of our trend. The sensor point is a reason to keep the drift question open. |
| India greening | [Communications Earth and Environment 2023](https://www.nature.com/articles/s43247-023-01078-9) | MODIS LAI: 64.6% of Indian croplands show greening; irrigation contributes strongly, especially in the dry season. | Fits our trend map (strongest in irrigated northwest) and the pre-monsoon trend. |
| Definition matters | [EGU 2026 abstract](https://meetingorganizer.copernicus.org/EGU26/EGU26-12895.html) | Defining extremes by a percentile involves several choices (percentile, aggregation period, reference period); different studies made different choices and there is no obvious best choice. | Supports the premise of optimising the definition. |
| Definition matters | [Sulikowska and Wypych 2020](https://link.springer.com/10.1007/s00704-020-03166-8) | Different percentile-based definitions of summer hot days change the geographic patterns of frequency and trends in Europe. | Same point, for temperature. |
| Definition matters | [Nature Communications 2024](https://www.nature.com/articles/s41467-024-46349-x) | Running-window percentile thresholds create a bias in extreme frequency. | A technical warning for how we compute thresholds. |
| Impact against statistics | [EGU 2024, Alps](https://meetingorganizer.copernicus.org/EGU24/EGU24-10058.html) | Statistical extremes are not necessarily extreme in impact; impact-related thresholds vary in space and time. | Same motivation as ours, for a European region and recorded impacts. |
| Definition matters | [NHESS 26 (2026)](https://nhess.copernicus.org/articles/26/1975/2026/nhess-26-1975-2026.html) | The choice of climate dataset and extreme definition affects which events are identified. | Supports running the definition across datasets later. |

## 3. Tentative gap statement (v0, to be tested)

> Percentile thresholds for extreme rainfall are usually chosen by convention, although several studies show that the choice changes the results and that statistical extremes need not be impactful. Vegetation responses to wet extremes are known to be mixed. To my search so far, I have not found a study that treats the threshold, duration, spatial extent and lag of a monsoon rainfall event as parameters to be optimised against a satellite vegetation response, with validation on held-out years, over India.

What would make this wrong: a paper that already does this, perhaps in another field (for example rainfall thresholds for landslides or floods calibrated against recorded impacts) or under different words (skill-based thresholds, impact-based forecasting). I have not searched those yet.

## 4. What this changes

- Our dose-response result (flat above about the 75th percentile) is consistent with the literature's mixed response to wet extremes. It does not contradict anything I found.
- The fixed 95th-percentile rule is a convention, and the literature says the choice matters. That supports the project's premise.
- NDVI looks better suited to rain adequacy and drought than to extreme-rain damage. This feeds the Milestone 2 decision on the impact target.

## 5. What I have not verified

- I read snippets and abstracts, not the full papers. Claims about each paper should be checked in the paper.
- I did not capture the authors or title of the Biogeosciences paper. Check them before citing.
- The searches covered four topics. The gap claim needs more: skill-based or ROC-calibrated rainfall thresholds, impact-based forecasting, and optimal detection (Zhao et al. 2025 is already in `docs/papers/`).

## 6. Update and commit

```bash
git status
git add journal docs
git commit -m "Day 17: first literature pass and tentative gap statement"
git push
```

- Add each row of section 2 to `docs/literature_log.md` (citation, what it says, how it relates, status: snippet only).
- Add the gap statement v0 to `docs/literature_log.md` with the date.
- Nothing is due for the README or CV yet. The gap statement goes into the README only after the full-paper reading.

## 7. Next

- Read the Biogeosciences paper in full (closest to our finding) and one India NDVI-rain paper.
- Run a second search round: threshold calibration against impacts (ROC or skill scores), impact-based forecasting, and optimal detection.
- Then Day 18: refine the gap statement. Day 19: Milestone 2 (impact target).