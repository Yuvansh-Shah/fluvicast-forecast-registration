# Deviations from the plan on record

The plan (`plan/analysis_plan.md`) was committed on 11 October 2026, before any method was scored on a
held-out year. Everything below was decided or discovered after that, and is listed so that a reader can
tell planned analyses from later ones.

## Changes that affect results

| # | What changed | When and why | Effect |
|---|---|---|---|
| 1 | Rate baselines (end-point rate, regression rate, Kalman filter) are computed on a jump-free bank position series | After the first trial run, in which both rate methods scored below chance. Jumps of kilometres, where an island joins or leaves the mainland, dominated every rate | Makes the baselines stronger (regression rate 8.8% to 15.6% on held-out years). The model's features use the same corrected series |
| 2 | A second, harder comparator is reported: the strongest simple rule on training years ("last year again") | Same trial run: a simpler rule beat both rate methods on training years | Adds a column; the comparator named in advance is unchanged |
| 3 | Three label-noise checks: the same forecasts scored on Sentinel-2 labels, on erosion both sensors show, and on erosion that persists three seasons | After the two-sensor comparison showed that only 41 to 47% of Landsat erosion events are confirmed by Sentinel-2 | Unplanned analysis, labelled as such. The model's lead is smaller on Sentinel-2 labels and larger on confirmed erosion |
| 4 | Two-class (belt against land) agreement with published land cover, beside the three-class figure | After the three-class agreement came out at 74 to 78% on the Brahmaputra | Unplanned; the three-class figure is still the one judged against the target |
| 5 | The pixel probability map is recalibrated (isotonic, mainland and islands separately) on the held-out years 2021 to 2025 | Its first version overstated loss on the held-out years (stated 70%, observed 31%) | Changes the village table (expected land, buildings, people). The transect forecast file `forecasts/forecast_2026.csv` is untouched; the village table committed with it was replaced and the first version is in the git history |
| 6 | The case-study stretch (Figure 2 of the report) is the one that lost most mainland counted in pixels, not the one with the largest change in bank position | The first choice turned out to be land cut off by a thin channel, not eroded | Illustration only |

| 7 | A second round of model development: a random search over tree settings, 47 wider-context features, a bank sequence network (dilated convolutions and self-attention along the bank) and a stacked ensemble | 12 October 2026, after the held-out years had been scored once and the forecast frozen. Every choice in it used rolling validation over monsoons 2016 to 2020 only | No measurable gain on the held-out years (see `reports/round2.json`). The round-1 model stays the result on record and the frozen forecast is unchanged |
| 8 | Two reference points for the score: a perfect forecast, and the bank ranked by the retreat a second satellite measured over the same monsoon | Same day, to understand why tuning did not help | Unplanned. Shows that the capture measure tops out near 63% on the test years and that a second sensor's hindsight agrees with the labels no better than the forecast does |
| 9 | Three descriptive analyses: class changes as a Markov chain, Kaplan-Meier survival of new land, autocorrelation of erosion along the bank and in time | Same day | Unplanned; they test claims made elsewhere (the weak rate baselines, the bare-bank feature, the 5 km bootstrap block). No model uses them |
| 10 | The maps were checked by vision-language models reading image sheets (1,500 points, 100 bank sites), and research agents opened every register link and checked the reference list and the burden figures | Same day, because the hand check needs a person | This is not the hand check of the plan, which stays open. The image-reader agreement is 83%, below the 90% target |

## Things in the plan that were not done, or done differently

| Item | Status |
|---|---|
| Google Earth Engine | Replaced by the Microsoft Planetary Computer (the plan's stated alternative): no account needed |
| CHIRPS rainfall; measured discharge | ERA5 precipitation at basin points and GloFAS reanalysis discharge. The discharge service starts in 1997; 1988 to 1996 are reconstructed from rainfall and flagged |
| Dynamic World, JRC yearly water history | Available only through Earth Engine. Replaced by Impact Observatory annual land use, ESA WorldCover and JRC occurrence |
| 2,000 hand-labelled training points | Not done. The classifier is trained on weak labels (strict spectral rule plus agreement of published maps) |
| 500 hand-checked points per reach; bank line at 100 sites | Not done by a person. Read by image models instead (row 10 above; `reports/reader_check.json`); the files for a person are still in `checks_by_hand/` |
| Census village boundaries | Not used (licence unclear). Places are the land nearest a named settlement in OpenStreetMap or GeoNames, up to 8 km |
| Soil texture; mapped embankments as model features | Left out: both would postdate most forecasts. Embankments are used only in the exposure table |
| Incident register of 150 to 300 events | 67 events after merging; 19 could be placed on the map and 10 lie near a mapped bank. Several official and news sites could not be opened by the research tools |
| Hand-drawn bank lines at 30 named sites; radar check; expert review | Not done |
| Resolution experiment (train and test at 10 m) | Not run. Sentinel-2 maps and bank positions were made at 10 m for all seasons and used for the two-sensor comparison and the label-noise checks |
| Held-out-reach test of the image network | Not run for the U-Net (the single-reach networks were dropped to save training time); rung 3 reports the boosted trees, and in round 2 the stack including the sequence network |
| Forecast on record for the 2027 monsoon | Due before June 2027 |
| Ten seeds for the image network | One seed; the boosted trees use ten |
| Three mock question sessions; lab notebook; video recording | For the student |

## Order of events worth knowing

- The frozen forecast was written on 12 October 2026 at 01:40 IST and committed at once (commit `b20e17d`). The
  code state it was made from had uncommitted changes relative to the plan commit; that commit contains them.
- The incident register was compiled before the freeze. It is never an input to any model.
- Dry-season 2026-27 images have not been searched for, downloaded or opened.
- On 12 October 2026 the project's display name was changed from TatRekha to FluviCast (fluvial forecast). Nothing else changed:
  the code package, the folders, this plan and the frozen forecast files keep the working name.
