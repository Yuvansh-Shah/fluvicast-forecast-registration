# TatRekha: analysis plan on record

Written 11 October 2026, before any model or baseline was scored on a held-out year.
The git commit that adds this file is the timestamp. Anything analysed later that is not listed here is
labelled "unplanned" wherever it is reported.

## 1. Question

Can a model trained on past satellite maps predict, before the monsoon, where stable land along the
Brahmaputra and the Ganga will be lost during it, better than extending each bank's past erosion rate, and
does that advantage hold on stretches and on a river it has never seen?

## 2. Hypotheses

1. On monsoons held out of training, the model finds more of the bank that actually eroded than past-rate
   extrapolation does, for the same share of bank flagged.
2. The advantage holds on a reach, and on a river, that the model never trained on.
3. What the channels are doing (a channel swinging toward the bank, a bar growing opposite) carries more of
   the skill than flood size or bank type.
4. The probabilities are honest: of the places given a 30% risk, about 30% erode.
5. On the blind 2026 monsoon, performance falls inside the range predicted from earlier years.

## 3. Definitions (the values live in `src/tatrekha/config.py`)

| Term | Definition |
|---|---|
| Dry season *s* | 1 November of year *s*-1 to 28 February of year *s* |
| Monsoon *y* | June to September of year *y*; it lies between dry seasons *y* and *y*+1 |
| Classes | water, bare sand, land, from a per-season median composite |
| Stable land | land in 2 consecutive dry seasons (sensitivity: 3) |
| River belt | the largest connected body of everything that is not stable land; gaps under 60 m closed; stable specks under 1 ha removed; islands under 2 km2 absorbed |
| Mainland | non-belt pieces of at least 20 km2 (the transects measure to the mainland; islands are covered by the pixel version) |
| Erosion (pixel) | stable land in dry season *y* that is belt in dry season *y*+1 |
| Transect | a line across the bank every 250 m along a fixed reference line |
| Retreat | change in bank position along the transect over one monsoon, landward positive |
| Erosion (transect) | retreat above the noise floor of 60 m (two Landsat pixels); sensitivity 40, 90, 120 m |
| Jump | a one-year change above 1,500 m; treated as island attachment or channel switching and excluded |
| Forecast date | the end of dry season *y*; no input to a forecast for monsoon *y* is dated later |

## 4. Reaches and data

| Reach | River | Role |
|---|---|---|
| Dhubri to Barpeta | Brahmaputra | training and testing |
| Majuli and Jorhat | Brahmaputra | training and testing; also held out whole |
| Malda and Manikchak | Ganga | never used to train the forecast model |

Landsat 5, 7, 8, 9 (30 m) for dry seasons 1988 to 2026; Sentinel-2 (10 m) for 2016 to 2026. Images are
read from the Microsoft Planetary Computer because it needs no account; this is the build plan's stated
alternative to Earth Engine. Dry-season 2026-27 images are not processed until the forecast is committed
(the code refuses to: `search_scenes` raises for season 2027).

## 5. Splits

- Never a random split. Rows are split by time (train on monsoons before *y*, test on *y*, roll forward),
  by space (5 km blocks; a whole reach) and by river.
- Tuning uses rolling-year validation inside monsoons 2016 to 2020 only.
- Held-out years: monsoons 2021, 2022, 2023, 2024, 2025.
- A leaky split fails an assertion (`assert_no_leak`, tested in `tests/test_core.py`).

## 6. Primary analysis (one test)

Held-out monsoons 2021 to 2025, the two Brahmaputra reaches pooled. Measure: of all transects that truly
eroded, the share inside the top 10% of bank the method flagged (ranking within each monsoon; ties resolved
in expectation). Comparison: the full model against "the one to beat", which is the better of the end-point
rate and the regression rate on training years (monsoons before 2021), with its window chosen there too.
Effect: the paired difference, pooled, with a 95% interval from resampling 5 km blocks of bank (1,000
draws); year-by-year values are shown beside it. "The full model" is rung D if the image network improves
rolling validation inside 2016 to 2020, otherwise rung B; that choice is made before the test years are
scored.

## 7. Secondary analyses (planned)

- Every baseline: no change, last year again, historical frequency, end-point rate, regression rate, Kalman
  filter, bend physics, channel approach, excess shear.
- Model ladder: A logistic on bank history; B boosted trees on all features; C image network; D combined;
  E controls (location only; years scrambled).
- Capture at 5% and 20%; area-weighted capture; area under the precision-recall curve; absolute error in
  metres; hectares predicted against actual.
- Rung 3: each Brahmaputra reach predicted by a model trained on the other. Rung 4: the Ganga reach
  predicted by the Brahmaputra model untouched, then with 3, 5 and 10 local years added.
- Experiments: ablation by feature group; learning curve (5, 10, 20, 30 training years); resolution (30 m
  against 10 m); lead time (1, 2, 3 years); transfer.
- Forecast mode against hindsight mode (the model told the coming monsoon's size).
- Calibration (reliability diagram, expected calibration error, Brier decomposition); coverage of the 80%
  conformal range; the unusual-case flag; the season and corridor simulators.
- Sensitivity: block size 2 and 10 km; noise floor; three-season rule.
- Independent checks: incident register hit rates; buildings that vanished; two sensors; published maps.
- Ten seeds for the full model; the spread is reported.

## 8. Targets, fixed today

| # | Objective | Target | Measured by |
|---|---|---|---|
| 1 | Yearly maps for three reaches | 39 dry seasons each, 1988 to 2026 | count of usable seasons |
| 2 | Maps are accurate | at least 90% agreement with hand-checked points | 500 points per reach (by hand, pending); interim: agreement with published land cover of at least 85% |
| 3 | Beat past-rate extrapolation | 15 points more of the eroded bank inside the top 10% flagged | primary analysis |
| 4 | Hold up on an unseen reach and river | still ahead, 95% interval excluding zero | rungs 3 and 4 |
| 5 | Honest probabilities | calibration error under 5 points | reliability on held-out years |
| 6 | Pass the blind season | inside the 90% prediction interval from 2021 to 2025 | frozen forecast, scored later |
| 7 | Rank places at risk | more reported erosion events inside the flagged bank than the baseline | incident register |
| 8 | Ship a map tool | opens in a browser from a folder, no network | checked against the forecast file by script |

## 9. What had been seen when this was written

For honesty about the order of events: all Landsat composites had been downloaded, and the map, transect and
feature code had been run on seven Dhubri seasons (2019 to 2026) to test it. From that test the share of
Dhubri transects eroding in monsoons 2021, 2024 and 2025 (26%, 17%, 14%) was printed. No baseline or model
had been fitted or scored, and no relationship between any feature and any outcome had been looked at.

## 10. Rules for the blind season

1. Finish maps and model using images up to dry season 2025-26.
2. Freeze: `scripts/s07_forecast.py` writes `forecasts/forecast_2026.csv` and its metadata (code commit,
   file hashes, model settings, the range expected for the season's score).
3. Commit the forecast the same day.
4. Only then process dry-season 2026-27 images, with the frozen pipeline.
5. Score with `scripts/s12_score_blind.py`. No retuning, no changed thresholds, no dropped stretches.

The 2026 monsoon is over, so this is a blind test and not a true forecast.

## 11. What is not claimed

Not the date of a collapse; not a cause; not a replacement for an engineer's survey; no lives or money saved.
