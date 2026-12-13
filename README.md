# FluviCast (working name TatRekha): pre-registered forecast of riverbank erosion, 2026 monsoon

This folder is the record of a forecasting study on the Brahmaputra (Dhubri to Barpeta; Majuli and Jorhat) and the Ganga (Malda and Manikchak). It holds the analysis plan, the list of deviations from it, the data dictionary, the frozen forecast for the 2026 monsoon, and the code that made it.

## Contents

| Path | What it is |
|---|---|
| `plan/analysis_plan.md` | Analysis plan, committed 11 Oct 2026 (commit `d2dbd60`) |
| `plan/deviations.md` | Changes made after the plan, and plan items not done. Added to the repository in commit `dcd8bfa` (12 Oct 2026), later edited in `46941df` and `5ea9d0b`; this is the HEAD version (`1da5de1`) |
| `plan/data_dictionary.md` | Columns and features. Added in `dcd8bfa`; HEAD version |
| `forecasts/forecast_2026.csv` | The frozen forecast, one row per bank transect, 2,670 rows |
| `forecasts/forecast_2026.json` | Metadata: model settings, feature list, expected score range, SHA-256 of the CSV |
| `tatrekha_code_b20e17d.zip` | `src/`, `scripts/`, `tests/`, `pyproject.toml` exactly as at commit `b20e17d`, made with `git archive --format=zip b20e17d src scripts tests pyproject.toml` |
| `LICENSE` | MIT licence text. It was added to the repository after `b20e17d` (commit `dcd8bfa`), so it is not inside the zip |
| `.gitattributes` | Stops git from changing line endings, so the recorded SHA-256 values hold for files downloaded from this repository |

Not included: satellite imagery, composites, maps and trained models (they are rebuilt from public archives by the scripts), the incident register, figures and the written report.

## Commits

| Commit | Date (IST) | Role |
|---|---|---|
| `d2dbd6024a99e6f93a411ac10d7ce2e2c180f298` | 2026-10-11 21:10:43 (author), 21:11:58 (committer) | Analysis plan and pipeline code |
| `b20e17d8d5a917fd499c8f02b01b8721c2fb3f9a` | 2026-10-12 02:04:07 | Frozen forecast; the forecast file was written at 01:40:42 |
| `8e90f0f73465dd53b364568cdc47a49cb760bb36` | 2026-10-12 02:37:03 | Stores the forecast files byte for byte (`.gitattributes`) so the recorded hash holds |
| `1da5de1` | 2026-10-13 13:59:18 | HEAD at the time of deposit preparation |

The forecast was made from a working tree that differed from `d2dbd60` (`code_dirty: true` in the JSON). The committed state `b20e17d` contains those changes. Reproduce from `b20e17d`, not `d2dbd60`. The forecast CSV as stored in `b20e17d` has line endings converted to LF by git (SHA-256 `0357af49f58ff6ca2208e208957f4c1ebcb6f1a5d1bca8af6b730ed491a2635d`); the file in this folder is the original CRLF file, identical to the one from commit `8e90f0f`.

## Verify the forecast file

The JSON records `forecast_sha256`. On Windows PowerShell:

    (Get-FileHash forecasts\forecast_2026.csv -Algorithm SHA256).Hash.ToLower()

On Linux or macOS, `sha256sum forecasts/forecast_2026.csv`. Do not open and re-save the CSV, and do not let git or an editor change line endings. Expected value, checked when this folder was prepared:

    f7791c91e339106ad2d0b42e7575d41fa4aedeedb6db9d722d8d8209311b55ce

This equals the `forecast_sha256` field in `forecast_2026.json`. Other SHA-256 values: `forecast_2026.json` 03bf925961aa43b35a18e8c2dbc49294bf46e6fc2b911aa19c7d1afca789c7b9; `tatrekha_code_b20e17d.zip` 40606642549d229d973d33b0cf2990010b028f545b52c6d307ecc8d0865b3c7c.

## What the dates do and do not show

All dates here come from git and from the files themselves. The deposit date is the first outside timestamp. Test-year scores for monsoons 2021 to 2025 were seen before the forecast was written (see `plan/deviations.md`); what the freeze protects is the 2026 monsoon outcome, scored later with `scripts/s12_score_blind.py`.

## Running the code

Python 3.11 or later; `pip install -e .` from the unpacked zip installs the dependencies listed in `pyproject.toml`. Scripts `s01` to `s14` are run in order and read from the folder named by the environment variable `TATREKHA_DATA` (default `~/tatrekha_data`). Satellite scenes come from the Microsoft Planetary Computer and need no account. The tests are in `tests/`.
