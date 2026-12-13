# Data dictionary

One row of the training table is one transect (250 m of bank) in one monsoon.
Rows: 103,245 labelled, 97,332 usable, 19,112 eroded. Written by `scripts/s14_data_dictionary.py`.

## Keys, labels and flags

| Column | Unit | Meaning |
|---|---|---|
| `reach` |  | dhubri, majuli or malda |
| `tid` |  | transect id = 2 x station + side |
| `station` |  | index along the reference line |
| `side` |  | 0 = left bank looking downstream, 1 = right bank |
| `s_km` | km | distance along the reference line |
| `monsoon` | year | monsoon y; features use dry seasons up to y, the label uses dry season y+1 |
| `d_m` | m | bank position along the transect at dry season y, from the reference line |
| `d_next_m` | m | bank position at dry season y+1 |
| `retreat_m` | m | d_next_m - d_m, landward positive |
| `eroded` | yes/no | retreat above the 60 m noise floor on a valid row |
| `valid` | yes/no | usable row under the rules fixed in advance |
| `area_main_ha` | ha | mainland stable land in the transect's strip that became belt (pixel count) |
| `area_island_ha` | ha | island stable land in the strip that became belt |
| `stable_1km_ha` | ha | stable land within 1 km of the belt in the strip |
| `gap_flag` | yes/no | pixels near the bank were filled from a neighbouring season |
| `edge_flag` | yes/no | the bank lies at the corridor edge |
| `jump_flag` | yes/no | one-year change above 1,500 m (island joining or leaving) |
| `span_years` | years | seasons between the two maps (1 unless a season is missing) |
| `block_id` |  | 5 km block of bank, used for cross-validation and the bootstrap |
| `lon` | deg | bank point, WGS84 |
| `lat` | deg | bank point, WGS84 |
| `bank_x` | m | bank point easting, UTM |
| `bank_y` | m | bank point northing, UTM |
| `noise_floor_m` | m | threshold used for `eroded` |

## Features: history (latest source date: season y)

| Column | Unit | Meaning | Missing |
|---|---|---|---|
| `r_lag1` | m | retreat in the previous monsoon | 6.3% |
| `r_lag2` | m | retreat two monsoons ago | 9.0% |
| `r_lag3` | m | retreat three monsoons ago | 11.5% |
| `r_sum5` | m | retreat summed over the last five monsoons | 0.0% |
| `epr5` | m/yr | end-point rate over 5 years (jump-free series) | 13.0% |
| `epr10` | m/yr | end-point rate over 10 years | 26.1% |
| `lrr5` | m/yr | regression rate over 5 years | 5.2% |
| `lrr10` | m/yr | regression rate over 10 years | 5.1% |
| `lrr_all` | m/yr | regression rate over all years so far | 5.1% |
| `yrs_since_erosion` | years | years since the transect last eroded (40 = never) | 0.0% |
| `r_std10` | m | standard deviation of retreat over the last 10 years | 2.7% |
| `r_max10` | m | largest retreat in the last 10 years | 2.7% |
| `ero_freq` | share | share of past years in which the transect eroded | 0.0% |
| `accreted_lag1` | yes/no | bank advanced by more than 60 m last year | 0.0% |

## Features: channel (latest source date: season y)

| Column | Unit | Meaning | Missing |
|---|---|---|---|
| `dist_channel` | m | distance from the bank to the nearest channel along the transect | 0.0% |
| `channel_width` | m | width of that channel along the transect | 0.0% |
| `approach1` | m | movement of that channel's edge toward the bank in one year | 3.0% |
| `approach3` | m/yr | the same over three years | 8.2% |
| `attack_angle` | deg | angle between the channel direction (structure tensor) and the bank | 0.0% |
| `water_frac_500` | share | water within 500 m riverward of the bank | 0.0% |
| `water_frac_1000` | share | water within 1 km | 0.0% |
| `water_frac_2000` | share | water within 2 km | 0.0% |
| `d_water_frac_500` | share | one-year change of water_frac_500 | 2.4% |
| `dist_thalweg` | m | distance from the bank to the dominant-channel centre line | 0.0% |
| `thalweg_approach1` | m | approach of the dominant channel in one year | 2.4% |
| `thalweg_approach3` | m/yr | the same over three years | 7.4% |

## Features: bars (latest source date: season y)

| Column | Unit | Meaning | Missing |
|---|---|---|---|
| `bar_width` | m | width of the bar across the nearest channel | 0.0% |
| `bar_growth1` | m | one-year change of bar_width | 2.4% |
| `bar_growth3` | m/yr | three-year change | 7.4% |
| `sand_frac_2000` | share | bare sand within 2 km riverward | 0.0% |
| `n_channels` | count | channels crossed by the full cross-section | 0.0% |
| `belt_width` | m | belt width at the station (both banks) | 0.0% |
| `d_belt_width1` | m | one-year change of belt width | 2.4% |
| `water_width` | m | total water width on the cross-section | 0.0% |
| `d_n_channels1` | count | one-year change in number of channels | 2.4% |

## Features: shape (latest source date: season y)

| Column | Unit | Meaning | Missing |
|---|---|---|---|
| `bank_curv_1km` | 1/km | bank-line curvature at 1 km scale, positive on the outer bank | 0.0% |
| `bank_curv_3km` | 1/km | the same at 3 km scale | 0.0% |
| `bank_curv_up2` | 1/km | upstream-weighted bank curvature, fade distance 2 km | 0.0% |
| `bank_curv_up6` | 1/km | fade distance 6 km | 0.0% |
| `thal_curv_outer` | 1/km | dominant-channel curvature at the nearest point, positive on the outer bank | 0.0% |
| `thal_curv_up3` | 1/km | upstream-weighted, fade distance 3 km | 0.0% |
| `thal_curv_up10` | 1/km | fade distance 10 km | 0.0% |

## Features: physics (latest source date: season y)

| Column | Unit | Meaning | Missing |
|---|---|---|---|
| `q_near_max` | share per 10 km | largest share of flood discharge per unit width within 500 m of the bank (flow model) | 0.0% |
| `q_near_mean` | share per 10 km | mean of the same | 0.0% |
| `q_normal_max` | share per 10 km | largest flux directed at the bank within 300 m | 0.0% |
| `tau_near_max` | relative | largest bed shear stress within 500 m (flow model, normalised) | 0.0% |
| `u_near_max` | relative | largest velocity within 500 m | 0.0% |
| `d_q_near1` | share per 10 km | one-year change of q_near_max | 2.4% |
| `depth_near_max` | m | largest inferred flood depth within 500 m | 0.0% |

## Features: flow (latest source date: monsoon y-1)

| Column | Unit | Meaning | Missing |
|---|---|---|---|
| `q_peak_z_prev` | z-score | flood peak of the previous monsoon | 0.0% |
| `q_jjas_z_prev` | z-score | June to September mean flow of the previous monsoon | 0.0% |
| `q_highdays_prev` | days | days above the long-term 90th percentile, previous monsoon | 0.0% |
| `rain_z_prev` | z-score | basin rainfall, previous monsoon | 0.0% |
| `q_peak_z_prev3` | z-score | mean flood peak of the last three monsoons | 0.0% |

## Features: bank (latest source date: season y)

| Column | Unit | Meaning | Missing |
|---|---|---|---|
| `ndvi_bank` | index | vegetation index, 0 to 300 m landward of the bank | 0.3% |
| `ndvi_inland` | index | vegetation index, 300 m to 1 km landward | 0.3% |
| `stable_frac_300` | share | stable land within 300 m landward | 0.0% |
| `offbelt_frac_300` | share | non-stable, non-belt land within 300 m landward | 0.0% |
| `bright_bank` | reflectance | mean reflectance within 300 m landward | 0.3% |
| `elev_rel` | m | bank height above the lowest belt elevation within 1 km (none before 2000) | 30.8% |

## Features: neighbours (latest source date: season y)

| Column | Unit | Meaning | Missing |
|---|---|---|---|
| `up_r_lag1` | m | mean positive retreat last year, 1 km upstream | 5.4% |
| `up_eroded_lag1` | share | share of the four upstream neighbours that eroded last year | 0.2% |
| `up_dist_channel` | m | dist_channel 1 km upstream | 0.2% |
| `up_approach1` | m | approach1 1 km upstream | 2.9% |
| `up_q_near` | share per 10 km | q_near_max 1 km upstream | 0.2% |
| `up3_r_lag1` | m | mean positive retreat last year, 1 to 3 km upstream | 5.6% |
| `dn_r_lag1` | m | the same 1 km downstream | 5.5% |
| `dn_eroded_lag1` | share | share of the four downstream neighbours that eroded last year | 0.2% |
| `dn_dist_channel` | m | dist_channel 1 km downstream | 0.2% |
| `dn_approach1` | m | approach1 1 km downstream | 3.0% |

## Features: context (latest source date: season y)

| Column | Unit | Meaning | Missing |
|---|---|---|---|
| `reach_code` |  | 0, 1, 2 for dhubri, majuli, malda | 0.0% |
| `side` |  | 0 = left bank looking downstream, 1 = right bank | 0.0% |
| `s_frac` | 0 to 1 | position along the reach | 0.0% |
| `d_m` | m | bank position along the transect at dry season y, from the reference line | 0.0% |

## Hindsight-mode columns (not forecast features)

`q_peak_z_now`, `q_jjas_z_now`, `q_highdays_now`, `rain_z_now`: the same monsoon-size measures for the monsoon being predicted.

## Baseline-only columns

`kf_v_25` to `kf_v_6400`: Kalman-filter velocity for each process-noise setting. `epr_all`: end-point rate over all years so far.

## Image-network summaries (rungs C and D)

`unet_p300`: mean network probability on mainland stable land within 300 m of the belt in the transect's strip. `unet_pmax`: the largest. `unet_exp_ha`: sum of probability times pixel area within 1 km.
