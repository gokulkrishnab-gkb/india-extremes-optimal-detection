# Day 17: Literature search for the gap statement

Date: Tue 22 Dec 2026

## In one paragraph

I ran four searches (impact-based event definitions, vegetation response to monsoon rain in India, sensitivity of extreme-event definitions, and the greening of India). I read search snippets and abstracts, not the full papers, so everything below is a first pass to be checked by reading. The main points: (1) published work already finds that vegetation responses to wet extremes are mixed and not driven by severity, which agrees with our dose-response result; (2) the Indian greening trend is documented and mostly attributed to irrigation and cropland management, which agrees with our "second layer"; (3) several papers say the choice of extreme definition changes the results and that statistical extremes need not be impactful, but I did not find anything that optimises the definition against a satellite impact signal with held-out validation. That is a tentative gap, not yet a confirmed one. A second round of four searches (same day) found that calibrating rainfall thresholds against recorded impacts is an established idea in landslide, flood and crop-yield work, so the gap is narrower than first stated: it is the combination with satellite vegetation response over India, several event parameters at once, and held-out validation.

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

## 3b. Second round: the neighbouring fields

| Field | Source | What it says (snippet or abstract) | How it relates to us |
|---|---|---|---|
| Landslide thresholds | [Xiao et al., EGUsphere 2026 preprint](https://egusphere.copernicus.org/preprints/2026/egusphere-2026-1608/egusphere-2026-1608.pdf) | Rainfall thresholds optimised with ROC analysis against recorded typhoon-induced landslides. | Same logic as ours (tune the cut against an impact), different impact and region. |
| Landslide thresholds | [Validation procedure paper (CNR)](https://iris.cnr.it/retrieve/f4135d70-5f47-4df6-9052-2f46f495fed8/prod_298650-doc_85493.pdf) (authors not captured) | Optimal thresholds chosen with contingency tables, skill scores and ROC, with the choice depending on the aim of the warning system. | The closest methodological template: score a threshold by hits against false alarms. |
| Landslide thresholds | [Natural Hazards 2025](https://link.springer.com/article/10.1007/s11069-025-07835-7) | How the definition of a rainfall event (such as the minimum time between events) changes the estimated thresholds. | Event definition is itself a source of uncertainty, as in our plan. |
| Flood damage | [Water 2022](https://www.mdpi.com/2073-4441/14/6/994) | ROC-based threshold selection for the probability of flood damage measured by insurance claims. | Another impact-calibrated rainfall threshold. |
| Crop yield, India | [Threshold effects of extreme weather events on cereal yields in India](https://link.springer.com/content/pdf/10.1007/s10584-021-03051-x.pdf) (Climatic Change; year taken from the DOI) | A threshold model on district-level data for 1966 to 2011 objectively identifies thresholds (using SPEI) beyond which cereal yields change. | The closest India study: objective thresholds against an impact. It uses yields and SPEI, not rainfall events and satellite NDVI. |
| Crop yield | [Bogenreuther et al.](https://epub.uni-bayreuth.de/8863/1/1-s2.0-S0168192325004551-main.pdf) | Thresholds for extremes are often applied without justification; absolute thresholds explained crop yield variability better than relative ones. | A hint that percentile (relative) cuts may not be the best choice. |
| Impact-based definitions | [Alencar et al., EGU 2023](https://meetingorganizer.copernicus.org/EGU23/EGU23-13284.html) | A framework that first identifies which dry-spell duration, threshold and seasonality are critical to crop yield. | Same spirit as optimising duration and threshold against an impact. |
| Optimal thresholds | [Zhao, Horvat and Gao 2025, Environmental Research Letters](https://doaj.org/article/8c39f0ab36c14cfc9a1bb2e9ebb5cd08) | The Optimal Path Threshold method finds thresholds for events at specific severity levels by dynamic programming. | Already in `docs/papers/`. As far as the abstract says, it addresses consistency across event types, not calibration against an impact. |
| Event detection | [HESS 2026](https://hess.copernicus.org/articles/30/7083/2026/) | Clustering (DBSCAN) to detect heat and precipitation events in space and time; notes inconsistent event definitions. | Relevant to the spatial-extent part of the definition. |
| India vegetation and extremes | [EGU 2026 abstract](https://meetingorganizer.copernicus.org/EGU26/EGU26-635.html) | Rising GPP across India, driven by monsoon-season productivity; wet anomalies strongly enhance productivity; positive coupling with precipitation extremes. | The closest India result on extreme rain and vegetation, using GPP; the text I saw was cut off, so read the full abstract. |
| India NDVI and monsoon | [Climate Dynamics 2022](https://link.springer.com/article/10.1007/s00382-022-06426-7) | Interannual NDVI variability against Indian summer monsoon rainfall for 2001 to 2020, and more vegetation in the northwest and Indo-Gangetic plain over the last two decades. | The same period as ours; agrees with the northwest greening we saw. |

### Gap statement v1 (tentative)

> Tuning a rainfall threshold against recorded impacts, with skill scores or ROC, is established for landslides, floods and cereal yields, and several studies show that event definitions change results. To my search so far, I have not found a study that does this for Indian monsoon rainfall against a gridded satellite vegetation response, treating threshold, duration, spatial extent and lag together, and validating on held-out years.

What this means honestly: the idea of optimising a threshold against an impact is not new. The possible contribution is the transfer to a gridded satellite impact signal over India, with several event parameters and a held-out-year design, plus our finding about the shape of the NDVI response. That is a more modest claim than "nobody has optimised event definitions".

## 3c. The three closest papers, read through a page-fetching tool

I read these through a tool that returns a summary of each page, not the raw text, and for the Climatic Change paper only part of the page was available. Treat the details as a good first read and check them in the papers.

| Paper | What it does | What it means for us |
|---|---|---|
| Cheng, Zhan, De Kauwe, Hildebrandt and Orth, *Global vegetation responses to wet and dry soil moisture extremes*, Biogeosciences 23, 5117 (2026) | Extremes are defined from ERA5-Land **soil moisture** (not rainfall): overall and seasonal 5th/95th percentiles, events merged and short ones dropped, 2000 to 2023, global. The response is the mean MOD13C1 NDVI anomaly during each event (0.1 degree, linear trend and seasonal cycle removed). A random forest attributes the response to pre-event vegetation, event characteristics and background climate. Wet extremes give both greening and browning; negative responses are most tied to pre-event vegetation condition; timing is the top event characteristic and severity is not reported as dominant. | The closest conceptual match, but about soil moisture and not rain, and global and not India. Same steps as ours (NDVI anomaly, linear detrend, seasonal cycle removed). **Timing in the season matters, and we have not tested it yet.** Its stated limits match ours: percentiles miss absolute waterlogging thresholds, and 16-day NDVI smooths fast responses. |
| Fontes, Gorst and Palmer (2021), *Threshold effects of extreme weather events on cereal yields in India*, Climatic Change 165, 26 | A panel threshold model on district data from the ICRISAT database (1966 to 2011), with SPEI as the threshold variable and cereal yield as the impact. At most two thresholds, 1% trimming. Thresholds in dry conditions strongly reduce yield but are rarely crossed; severe thresholds have been crossed more often over time. | An objective, data-identified threshold against an impact in India, so that part is not new. The page I read described no held-out test (it may be in the supplement). It uses yield and SPEI, not rainfall events or satellite data. A candidate source of an impact target (district yields), to check. |
| Gariano et al., EGU 2015 abstract, *Validation and evaluation of epistemic uncertainty in rainfall thresholds for regional scale landslide forecasting* | Thresholds are scored with contingency tables, skill scores and ROC. Three weighted skill scores combine into one index whose weights depend on what the warning system needs. Thresholds were derived from 2002 to 2011 data (Sicily) and **validated on separate 2012 data**. Unreported landslides bias the scores. | A held-out time period is already used in this literature. The weighted objective makes explicit that "optimal" depends on the purpose, which we will have to state. Unreported impacts resemble our cloud-hidden NDVI. |

### Gap statement v2 (more modest, tentative)

> Each ingredient exists on its own: thresholds tuned against impacts with skill scores (landslides, floods), objective threshold identification against yields in India, held-out validation in time, and NDVI anomalies as a response to extremes (globally, for soil moisture). To my search so far, I have not found these combined for Indian monsoon rainfall events defined by threshold, duration, spatial extent and lag, scored against a gridded satellite vegetation response, and validated on held-out years.

Honest reading: this is a combination and a transfer, not a new method. It can still be a useful and publishable application, but the paper should say so, and the likeliest outlet and the strength of the claim should be discussed with a supervisor before we plan around them.

### What we add to our plan from these papers

- **Season timing:** stratify the heavy-rain result by when in the monsoon the window falls (June to July against August to September), because timing was the top factor in the global study.
- **A stated objective:** define in advance what "best" means for the event definition (as the landslide weights do), then optimise it.
- **Missing impacts:** treat cloud-hidden NDVI as an uncertainty of the impact label, as the landslide work does for unreported events.

## 4. What this changes

- Our dose-response result (flat above about the 75th percentile) is consistent with the literature's mixed response to wet extremes. It does not contradict anything I found.
- The fixed 95th-percentile rule is a convention, and the literature says the choice matters. That supports the project's premise.
- NDVI looks better suited to rain adequacy and drought than to extreme-rain damage. This feeds the Milestone 2 decision on the impact target.

## 5. What I have not verified

- I read snippets and abstracts, not the full papers. Claims about each paper should be checked in the paper.
- The Biogeosciences paper is Cheng et al. 2026 (section 3c), and it is about soil moisture extremes, not rainfall; my earlier summary in section 2 should be read with that in mind.
- The second round covered skill-based thresholds, crop-yield thresholds and optimal detection. The gap claim still rests on snippets; a full reading of the closest papers (the India cereal-yield threshold paper, the ROC validation paper, Zhao et al. 2025) is needed before it goes in the README.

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

- Read the three papers of section 3c yourself (they are short enough), and write a short note for each in `docs/papers/` in the same format as `zhao2025_opt.md`.
- Second search round: done (section 3b). Possible third round: satellite vegetation anomalies as an impact label for events; vegetation lag after rain.
- For Milestone 2, check whether district-level crop yield data for India exist and are usable, as an impact target that responds to damage.
- Then Day 18: refine the gap statement. Day 19: Milestone 2 (impact target).