# Source bake-off — Bear Paw Lodge (44.3206, -71.7439)

Site actuals: Ecowitt hourly means, 2025-08-18 to 2026-12-21.
Day-0 = archived freshest-run forecasts (Open-Meteo Historical Forecast API).

## Source in use, per variable

| variable | source |
|---|---|
| dewpoint_f | weighted blend of ecmwf_aifs025_single (0.06), gem_seamless (0.11), gfs_hrrr (0.06), gfs_seamless (0.06), icon_seamless (0.13), jma_seamless (0.05), meteofrance_seamless (0.12), ncep_nbm_conus (0.43) |
| gust_mph | weighted blend of ecmwf_aifs025_single (0.30), ecmwf_ifs025 (0.42), meteofrance_seamless (0.19), ncep_nbm_conus (0.15) |
| humidity_pct | weighted blend of ecmwf_ifs025 (0.06), gfs_hrrr (0.02), gfs_seamless (0.02), icon_seamless (0.16), jma_seamless (0.00), knmi_seamless (0.05), metno_seamless (0.05) |
| precip_in | blend of gem_seamless, gfs_hrrr, gfs_seamless, ncep_nbm_conus, ukmo_seamless |
| pressure_abs_hpa | blend of icon_seamless, knmi_seamless, metno_seamless, ncep_nbm_conus, ukmo_seamless |
| temp_f | weighted blend of ecmwf_aifs025_single (0.30), ecmwf_ifs025 (0.42), meteofrance_seamless (0.19), ncep_nbm_conus (0.15) |
| wind_mph | weighted blend of ecmwf_aifs025_single (0.32), ecmwf_ifs025 (0.22), gfs_hrrr (0.14), gfs_seamless (0.14), icon_seamless (0.13) |

## Site skill, shortlisted candidates (lower MAE = better)

### dewpoint_f

| candidate                                                                                                                                                                                 |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| stack:ecmwf_aifs025_single=0.056+gem_seamless=0.109+gfs_hrrr=0.057+gfs_seamless=0.057+icon_seamless=0.134+jma_seamless=0.052+meteofrance_seamless=0.125+ncep_nbm_conus=0.428              | 1377 |  1.51 |  -0.88 |   0.98 | bias               |            1.35 |      413.00 |                   1.18 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                               | 1377 |  1.73 |  -1.09 |   0.98 | bias               |            1.38 |      413.00 |                   1.19 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                     | 1377 |  2.00 |  -1.60 |   0.98 | bias               |            1.43 |      413.00 |                   1.28 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                        | 1377 |  1.59 |  -0.89 |   0.98 | bias               |            1.45 |      413.00 |                   1.31 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                           | 1377 |  1.65 |  -1.14 |   0.98 | bias               |            1.46 |      413.00 |                   1.31 |
| stack:ecmwf_ifs025=0.061+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.156+jma_seamless=0.001+knmi_seamless=0.046+metno_seamless=0.046                                                | 1377 |  2.13 |  -1.76 |   0.98 | ridge              |            1.46 |      413.00 |                   1.37 |
| stack:ecmwf_ifs025=0.105+gem_seamless=0.138+gfs_hrrr=0.027+gfs_seamless=0.027+icon_seamless=0.052+knmi_seamless=0.058+meteofrance_seamless=0.073+metno_seamless=0.058+ukmo_seamless=0.038 | 1377 |  1.94 |  -1.52 |   0.98 | bias               |            1.50 |      413.00 |                   1.35 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                                                                                                                            | 1377 |  1.97 |  -1.66 |   0.98 | bias               |            1.51 |      413.00 |                   1.35 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                     | 1377 |  2.29 |  -1.97 |   0.98 | bias               |            1.51 |      413.00 |                   1.40 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                           | 1377 |  1.82 |  -1.30 |   0.98 | bias               |            1.53 |      413.00 |                   1.34 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                          | 1377 |  1.99 |  -1.19 |   0.98 | bias               |            1.54 |      413.00 |                   1.45 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                             | 1377 |  2.07 |  -1.50 |   0.98 | bias               |            1.54 |      413.00 |                   1.41 |
| blend:gem_seamless+gfs_hrrr+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 1377 |  2.11 |  -1.78 |   0.98 | bias               |            1.55 |      413.00 |                   1.38 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                         | 1377 |  1.67 |  -0.97 |   0.98 | bias               |            1.57 |      413.00 |                   1.40 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                             | 1377 |  2.11 |  -1.67 |   0.98 | bias               |            1.63 |      413.00 |                   1.49 |
| ncep_nbm_conus                                                                                                                                                                            | 1377 |  1.59 |  -0.29 |   0.98 | ridge              |            1.72 |      413.00 |                   1.54 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 1377 |  2.38 |  -2.06 |   0.98 | bias               |            1.75 |      413.00 |                   1.62 |
| blend:ncep_nbm_conus+ukmo_seamless                                                                                                                                                        | 1377 |  2.24 |  -1.05 |   0.97 | bias               |            1.78 |      413.00 |                   1.68 |
| stack:ecmwf_aifs025_single=0.323+ecmwf_ifs025=0.216+gfs_hrrr=0.143+gfs_seamless=0.143+icon_seamless=0.134                                                                                 | 1377 |  2.29 |  -1.97 |   0.98 | bias               |            1.78 |      413.00 |                   1.63 |
| stack:ecmwf_aifs025_single=0.328+ecmwf_ifs025=0.212+gfs_hrrr=0.144+gfs_seamless=0.144+icon_seamless=0.127+meteofrance_seamless=0.002                                                      | 1377 |  2.30 |  -1.98 |   0.98 | bias               |            1.79 |      413.00 |                   1.63 |
| icon_seamless                                                                                                                                                                             | 1377 |  2.13 |  -1.48 |   0.98 | raw                |            1.79 |      413.00 |                   1.73 |
| stack:ecmwf_aifs025_single=0.303+ecmwf_ifs025=0.425+meteofrance_seamless=0.186+ncep_nbm_conus=0.146                                                                                       | 1377 |  1.90 |  -0.98 |   0.97 | bias               |            1.79 |      413.00 |                   1.59 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                                         | 1377 |  2.07 |  -1.41 |   0.97 | bias               |            1.80 |      413.00 |                   1.64 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                                | 1377 |  2.54 |  -2.13 |   0.98 | bias               |            1.86 |      413.00 |                   1.75 |
| gem_seamless                                                                                                                                                                              | 1377 |  2.32 |  -1.65 |   0.97 | bias               |            1.98 |      413.00 |                   1.88 |
| meteofrance_seamless                                                                                                                                                                      | 1377 |  2.32 |   0.41 |   0.96 | raw                |            2.17 |      413.00 |                   2.16 |
| ecmwf_ifs025                                                                                                                                                                              | 1377 |  2.33 |  -1.33 |   0.96 | bias               |            2.18 |      413.00 |                   2.00 |
| ecmwf_aifs025_single                                                                                                                                                                      | 1377 |  2.39 |  -1.65 |   0.96 | bias               |            2.22 |      413.00 |                   1.96 |
| knmi_seamless                                                                                                                                                                             | 1377 |  2.61 |  -1.96 |   0.96 | bias               |            2.23 |      413.00 |                   2.11 |
| jma_seamless                                                                                                                                                                              | 1377 |  2.71 |  -0.08 |   0.95 | raw                |            2.34 |      413.00 |                   2.14 |
| best_match                                                                                                                                                                                | 1377 |  3.53 |  -3.05 |   0.96 | bias               |            2.51 |      413.00 |                   2.42 |
| gfs_hrrr                                                                                                                                                                                  | 1377 |  3.53 |  -3.05 |   0.96 | bias               |            2.51 |      413.00 |                   2.42 |
| gfs_seamless                                                                                                                                                                              | 1377 |  3.53 |  -3.05 |   0.96 | bias               |            2.51 |      413.00 |                   2.42 |
| ukmo_seamless                                                                                                                                                                             | 1377 |  3.47 |  -1.80 |   0.94 | bias               |            2.55 |      413.00 |                   2.49 |

### gust_mph

| candidate                                                                                                                                                                                 |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| stack:ecmwf_aifs025_single=0.303+ecmwf_ifs025=0.425+meteofrance_seamless=0.186+ncep_nbm_conus=0.146                                                                                       | 3181 |  5.78 |   5.62 |   0.82 | ridge              |            2.12 |      955.00 |                   2.28 |
| stack:ecmwf_ifs025=0.105+gem_seamless=0.138+gfs_hrrr=0.027+gfs_seamless=0.027+icon_seamless=0.052+knmi_seamless=0.058+meteofrance_seamless=0.073+metno_seamless=0.058+ukmo_seamless=0.038 | 3181 |  4.63 |   4.30 |   0.80 | ridge              |            2.19 |      955.00 |                   2.33 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                                         | 3181 |  4.82 |   4.46 |   0.79 | ridge              |            2.20 |      955.00 |                   2.45 |
| stack:ecmwf_aifs025_single=0.056+gem_seamless=0.109+gfs_hrrr=0.057+gfs_seamless=0.057+icon_seamless=0.134+jma_seamless=0.052+meteofrance_seamless=0.125+ncep_nbm_conus=0.428              | 3181 |  3.80 |   3.10 |   0.79 | ridge              |            2.22 |      955.00 |                   2.44 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                     | 3181 |  4.76 |   4.42 |   0.79 | ridge              |            2.22 |      955.00 |                   2.38 |
| ecmwf_ifs025                                                                                                                                                                              | 3181 |  7.13 |   7.01 |   0.81 | ridge              |            2.24 |      955.00 |                   2.36 |
| stack:ecmwf_ifs025=0.061+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.156+jma_seamless=0.001+knmi_seamless=0.046+metno_seamless=0.046                                                | 3181 |  5.37 |   5.11 |   0.78 | ridge              |            2.24 |      955.00 |                   2.43 |
| blend:gem_seamless+gfs_hrrr+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 3181 |  4.31 |   3.75 |   0.77 | ridge              |            2.24 |      955.00 |                   2.41 |
| stack:ecmwf_aifs025_single=0.323+ecmwf_ifs025=0.216+gfs_hrrr=0.143+gfs_seamless=0.143+icon_seamless=0.134                                                                                 | 3181 |  5.44 |   5.14 |   0.78 | ridge              |            2.25 |      955.00 |                   2.41 |
| stack:ecmwf_aifs025_single=0.328+ecmwf_ifs025=0.212+gfs_hrrr=0.144+gfs_seamless=0.144+icon_seamless=0.127+meteofrance_seamless=0.002                                                      | 3181 |  5.43 |   5.13 |   0.78 | ridge              |            2.25 |      955.00 |                   2.41 |
| ncep_nbm_conus                                                                                                                                                                            | 3181 |  3.46 |   2.34 |   0.78 | ridge              |            2.27 |      955.00 |                   2.59 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                           | 3181 |  3.81 |   3.04 |   0.77 | ridge              |            2.27 |      955.00 |                   2.46 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                               | 3181 |  4.04 |   3.38 |   0.76 | ridge              |            2.29 |      955.00 |                   2.50 |
| meteofrance_seamless                                                                                                                                                                      | 3181 |  5.43 |   5.01 |   0.78 | ridge              |            2.29 |      955.00 |                   2.38 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 3181 |  4.79 |   4.31 |   0.77 | ridge              |            2.29 |      955.00 |                   2.48 |
| knmi_seamless                                                                                                                                                                             | 3181 |  5.80 |   5.53 |   0.77 | ridge              |            2.30 |      955.00 |                   2.51 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                        | 3181 |  4.07 |   3.37 |   0.76 | ridge              |            2.32 |      955.00 |                   2.59 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                             | 3181 |  4.57 |   4.13 |   0.76 | ridge              |            2.33 |      955.00 |                   2.58 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                           | 3181 |  3.69 |   2.67 |   0.74 | ridge              |            2.38 |      955.00 |                   2.61 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                                                                                                                            | 3181 |  3.72 |   2.56 |   0.73 | ridge              |            2.40 |      955.00 |                   2.56 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                         | 3181 |  3.28 |   1.80 |   0.73 | ridge              |            2.43 |      955.00 |                   2.66 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                             | 3181 |  4.16 |   3.20 |   0.75 | ridge              |            2.43 |      955.00 |                   2.61 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                          | 3181 |  4.00 |   3.20 |   0.72 | ridge              |            2.50 |      955.00 |                   2.80 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                     | 3181 |  3.96 |   2.92 |   0.71 | ridge              |            2.50 |      955.00 |                   2.67 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                                | 3181 |  4.48 |   3.49 |   0.73 | ridge              |            2.53 |      955.00 |                   2.67 |
| icon_seamless                                                                                                                                                                             | 3181 |  5.08 |   4.40 |   0.70 | ridge              |            2.55 |      955.00 |                   2.73 |
| blend:ncep_nbm_conus+ukmo_seamless                                                                                                                                                        | 3181 |  3.69 |   2.60 |   0.70 | ridge              |            2.57 |      955.00 |                   2.91 |
| best_match                                                                                                                                                                                | 3181 |  5.19 |   4.07 |   0.68 | ridge              |            2.73 |      955.00 |                   2.83 |
| gfs_hrrr                                                                                                                                                                                  | 3181 |  5.19 |   4.07 |   0.68 | ridge              |            2.74 |      955.00 |                   2.84 |
| gfs_seamless                                                                                                                                                                              | 3181 |  5.19 |   4.07 |   0.68 | ridge              |            2.74 |      955.00 |                   2.84 |
| gem_seamless                                                                                                                                                                              | 3181 |  3.86 |   1.27 |   0.61 | ridge              |            2.82 |      955.00 |                   2.99 |
| ukmo_seamless                                                                                                                                                                             | 3181 |  4.30 |   2.86 |   0.57 | ridge              |            3.05 |      955.00 |                   3.46 |

### humidity_pct

| candidate                                                                                                                                                                                 |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| stack:ecmwf_ifs025=0.061+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.156+jma_seamless=0.001+knmi_seamless=0.046+metno_seamless=0.046                                                | 1377 |  6.10 |   2.92 |   0.87 | raw                |            4.67 |      413.00 |                   4.43 |
| stack:ecmwf_aifs025_single=0.323+ecmwf_ifs025=0.216+gfs_hrrr=0.143+gfs_seamless=0.143+icon_seamless=0.134                                                                                 | 1377 |  5.29 |   1.96 |   0.87 | raw                |            4.87 |      413.00 |                   4.78 |
| stack:ecmwf_aifs025_single=0.328+ecmwf_ifs025=0.212+gfs_hrrr=0.144+gfs_seamless=0.144+icon_seamless=0.127+meteofrance_seamless=0.002                                                      | 1377 |  5.29 |   1.94 |   0.87 | raw                |            4.88 |      413.00 |                   4.80 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 1377 |  5.73 |   1.82 |   0.85 | raw                |            5.17 |      413.00 |                   5.13 |
| blend:gem_seamless+gfs_hrrr+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 1377 |  6.14 |   2.70 |   0.84 | raw                |            5.29 |      413.00 |                   5.04 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                               | 1377 |  7.82 |   5.04 |   0.83 | raw                |            5.30 |      413.00 |                   4.85 |
| stack:ecmwf_aifs025_single=0.056+gem_seamless=0.109+gfs_hrrr=0.057+gfs_seamless=0.057+icon_seamless=0.134+jma_seamless=0.052+meteofrance_seamless=0.125+ncep_nbm_conus=0.428              | 1377 |  7.26 |   4.86 |   0.84 | raw                |            5.35 |      413.00 |                   5.08 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                           | 1377 |  7.64 |   5.09 |   0.83 | raw                |            5.39 |      413.00 |                   5.06 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                     | 1377 |  6.42 |   2.57 |   0.84 | raw                |            5.40 |      413.00 |                   5.28 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                        | 1377 |  8.19 |   6.19 |   0.84 | raw                |            5.50 |      413.00 |                   5.17 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                             | 1377 |  7.45 |   4.04 |   0.82 | raw                |            5.55 |      413.00 |                   5.20 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                                                                                                                            | 1377 |  6.54 |   3.05 |   0.82 | raw                |            5.59 |      413.00 |                   5.56 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                             | 1377 |  6.56 |   3.13 |   0.81 | raw                |            5.59 |      413.00 |                   5.71 |
| stack:ecmwf_ifs025=0.105+gem_seamless=0.138+gfs_hrrr=0.027+gfs_seamless=0.027+icon_seamless=0.052+knmi_seamless=0.058+meteofrance_seamless=0.073+metno_seamless=0.058+ukmo_seamless=0.038 | 1377 |  6.37 |   2.39 |   0.82 | raw                |            5.65 |      413.00 |                   5.49 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                          | 1377 |  8.63 |   5.28 |   0.80 | raw                |            5.74 |      413.00 |                   5.50 |
| icon_seamless                                                                                                                                                                             | 1377 |  8.40 |   4.60 |   0.81 | raw                |            5.78 |      413.00 |                   5.49 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                           | 1377 |  7.17 |   4.28 |   0.80 | raw                |            5.80 |      413.00 |                   5.24 |
| ecmwf_aifs025_single                                                                                                                                                                      | 1377 |  6.72 |   3.45 |   0.82 | raw                |            5.89 |      413.00 |                   5.21 |
| stack:ecmwf_aifs025_single=0.303+ecmwf_ifs025=0.425+meteofrance_seamless=0.186+ncep_nbm_conus=0.146                                                                                       | 1377 |  6.67 |   3.51 |   0.81 | raw                |            5.94 |      413.00 |                   5.36 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                                         | 1377 |  7.18 |   4.04 |   0.80 | raw                |            5.98 |      413.00 |                   5.29 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                                | 1377 |  6.46 |   1.59 |   0.79 | raw                |            6.02 |      413.00 |                   6.29 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                     | 1377 |  6.99 |   2.22 |   0.81 | raw                |            6.09 |      413.00 |                   6.32 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                         | 1377 |  8.00 |   5.33 |   0.79 | raw                |            6.20 |      413.00 |                   5.71 |
| knmi_seamless                                                                                                                                                                             | 1377 |  7.31 |   2.17 |   0.77 | raw                |            6.70 |      413.00 |                   6.17 |
| ecmwf_ifs025                                                                                                                                                                              | 1377 |  7.21 |   2.70 |   0.77 | ridge              |            6.71 |      413.00 |                   6.53 |
| blend:ncep_nbm_conus+ukmo_seamless                                                                                                                                                        | 1377 |  9.52 |   5.62 |   0.71 | raw                |            6.90 |      413.00 |                   6.74 |
| ncep_nbm_conus                                                                                                                                                                            | 1377 |  9.58 |   7.77 |   0.77 | raw                |            7.55 |      413.00 |                   6.98 |
| jma_seamless                                                                                                                                                                              | 1377 | 12.32 |   7.78 |   0.66 | raw                |            7.57 |      413.00 |                   6.76 |
| gem_seamless                                                                                                                                                                              | 1377 |  8.42 |   2.88 |   0.75 | ridge              |            8.44 |      413.00 |                   8.54 |
| best_match                                                                                                                                                                                | 1377 |  7.89 |  -1.51 |   0.73 | raw                |            8.56 |      413.00 |                   8.93 |
| gfs_hrrr                                                                                                                                                                                  | 1377 |  7.89 |  -1.51 |   0.73 | raw                |            8.56 |      413.00 |                   8.93 |
| gfs_seamless                                                                                                                                                                              | 1377 |  7.89 |  -1.51 |   0.73 | raw                |            8.56 |      413.00 |                   8.93 |
| meteofrance_seamless                                                                                                                                                                      | 1377 |  8.95 |   2.08 |   0.72 | raw                |            8.56 |      413.00 |                   8.79 |
| ukmo_seamless                                                                                                                                                                             | 1377 | 12.77 |   3.47 |   0.54 | raw                |           11.18 |      413.00 |                  11.50 |

### precip_in

| candidate                                                                                                                                                                                 |    n |   mae |   bias |   corr |   corrected_method |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|-------------------:|----------------:|------------:|-----------------------:|
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                     | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| ukmo_seamless                                                                                                                                                                             | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                                                                                                                            | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                                | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                          | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                     | 3594 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_ifs025=0.105+gem_seamless=0.138+gfs_hrrr=0.027+gfs_seamless=0.027+icon_seamless=0.052+knmi_seamless=0.058+meteofrance_seamless=0.073+metno_seamless=0.058+ukmo_seamless=0.038 | 3594 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                             | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gfs_hrrr                                                                                                                                                                                  | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gfs_seamless                                                                                                                                                                              | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| best_match                                                                                                                                                                                | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_aifs025_single=0.056+gem_seamless=0.109+gfs_hrrr=0.057+gfs_seamless=0.057+icon_seamless=0.134+jma_seamless=0.052+meteofrance_seamless=0.125+ncep_nbm_conus=0.428              | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                           | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:ncep_nbm_conus+ukmo_seamless                                                                                                                                                        | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                               | 3594 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+gfs_hrrr+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 3594 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                             | 3594 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_ifs025=0.061+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.156+jma_seamless=0.001+knmi_seamless=0.046+metno_seamless=0.046                                                | 3594 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                           | 3594 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                         | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gem_seamless                                                                                                                                                                              | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                        | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_aifs025_single=0.323+ecmwf_ifs025=0.216+gfs_hrrr=0.143+gfs_seamless=0.143+icon_seamless=0.134                                                                                 | 3594 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_aifs025_single=0.328+ecmwf_ifs025=0.212+gfs_hrrr=0.144+gfs_seamless=0.144+icon_seamless=0.127+meteofrance_seamless=0.002                                                      | 3594 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| icon_seamless                                                                                                                                                                             | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| meteofrance_seamless                                                                                                                                                                      | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| ncep_nbm_conus                                                                                                                                                                            | 3594 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                                         | 3594 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| jma_seamless                                                                                                                                                                              | 3594 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_aifs025_single=0.303+ecmwf_ifs025=0.425+meteofrance_seamless=0.186+ncep_nbm_conus=0.146                                                                                       | 3594 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| knmi_seamless                                                                                                                                                                             | 3594 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| ecmwf_ifs025                                                                                                                                                                              | 3594 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| ecmwf_aifs025_single                                                                                                                                                                      | 3594 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |

### pressure_abs_hpa

| candidate                                                                                                                                                                                 |     n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                             | 10766 |  1.45 |  -0.69 |   0.98 | bias               |            0.82 |     3230.00 |                   0.38 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                                         | 10766 |  1.38 |  -0.60 |   0.98 | bias               |            0.82 |     3230.00 |                   0.41 |
| knmi_seamless                                                                                                                                                                             | 10766 |  1.38 |  -0.60 |   0.98 | bias               |            0.82 |     3230.00 |                   0.41 |
| ecmwf_ifs025                                                                                                                                                                              | 10766 |  1.32 |  -0.51 |   0.98 | bias               |            0.83 |     3230.00 |                   0.45 |
| stack:ecmwf_aifs025_single=0.303+ecmwf_ifs025=0.425+meteofrance_seamless=0.186+ncep_nbm_conus=0.146                                                                                       | 10766 |  1.29 |  -0.47 |   0.98 | bias               |            0.83 |     3230.00 |                   0.42 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                     | 10766 |  1.46 |  -0.71 |   0.98 | bias               |            0.84 |     3230.00 |                   0.43 |
| stack:ecmwf_ifs025=0.105+gem_seamless=0.138+gfs_hrrr=0.027+gfs_seamless=0.027+icon_seamless=0.052+knmi_seamless=0.058+meteofrance_seamless=0.073+metno_seamless=0.058+ukmo_seamless=0.038 | 10766 |  1.35 |  -0.57 |   0.98 | bias               |            0.85 |     3230.00 |                   0.43 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                               | 10766 |  1.26 |  -0.47 |   0.98 | bias               |            0.86 |     3230.00 |                   0.44 |
| stack:ecmwf_ifs025=0.061+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.156+jma_seamless=0.001+knmi_seamless=0.046+metno_seamless=0.046                                                | 10766 |  1.36 |  -0.58 |   0.98 | bias               |            0.86 |     3230.00 |                   0.43 |
| blend:gem_seamless+gfs_hrrr+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 10766 |  1.47 |  -0.72 |   0.98 | bias               |            0.86 |     3230.00 |                   0.46 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                           | 10766 |  1.25 |  -0.44 |   0.98 | bias               |            0.86 |     3230.00 |                   0.43 |
| ecmwf_aifs025_single                                                                                                                                                                      | 10766 |  1.34 |  -0.50 |   0.98 | bias               |            0.87 |     3230.00 |                   0.52 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                          | 10766 |  1.53 |  -0.79 |   0.98 | bias               |            0.87 |     3230.00 |                   0.46 |
| stack:ecmwf_aifs025_single=0.056+gem_seamless=0.109+gfs_hrrr=0.057+gfs_seamless=0.057+icon_seamless=0.134+jma_seamless=0.052+meteofrance_seamless=0.125+ncep_nbm_conus=0.428              | 10766 |  1.36 |  -0.58 |   0.98 | bias               |            0.88 |     3230.00 |                   0.49 |
| jma_seamless                                                                                                                                                                              | 10766 |  1.43 |  -0.63 |   0.97 | bias               |            0.91 |     3230.00 |                   0.62 |
| stack:ecmwf_aifs025_single=0.323+ecmwf_ifs025=0.216+gfs_hrrr=0.143+gfs_seamless=0.143+icon_seamless=0.134                                                                                 | 10766 |  1.51 |  -0.75 |   0.98 | ridge              |            0.95 |     3230.00 |                   0.61 |
| stack:ecmwf_aifs025_single=0.328+ecmwf_ifs025=0.212+gfs_hrrr=0.144+gfs_seamless=0.144+icon_seamless=0.127+meteofrance_seamless=0.002                                                      | 10766 |  1.52 |  -0.75 |   0.98 | ridge              |            0.95 |     3230.00 |                   0.61 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                           | 10766 |  1.19 |  -0.33 |   0.98 | bias               |            0.96 |     3230.00 |                   0.52 |
| icon_seamless                                                                                                                                                                             | 10766 |  1.24 |  -0.38 |   0.98 | bias               |            0.96 |     3230.00 |                   0.53 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                        | 10766 |  1.24 |  -0.38 |   0.98 | bias               |            0.96 |     3230.00 |                   0.53 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                         | 10766 |  1.17 |  -0.29 |   0.98 | bias               |            0.99 |     3230.00 |                   0.57 |
| gem_seamless                                                                                                                                                                              | 10766 |  1.17 |  -0.29 |   0.98 | bias               |            0.99 |     3230.00 |                   0.57 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 10766 |  1.73 |  -1.00 |   0.97 | ridge              |            1.01 |     3230.00 |                   0.74 |
| meteofrance_seamless                                                                                                                                                                      | 10766 |  1.24 |  -0.34 |   0.98 | raw                |            1.05 |     3230.00 |                   0.67 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                     | 10766 |  1.80 |  -1.07 |   0.97 | ridge              |            1.06 |     3230.00 |                   0.84 |
| blend:ncep_nbm_conus+ukmo_seamless                                                                                                                                                        | 10766 |  1.90 |  -1.20 |   0.97 | ridge              |            1.06 |     3230.00 |                   0.92 |
| ukmo_seamless                                                                                                                                                                             | 10766 |  1.90 |  -1.20 |   0.97 | ridge              |            1.06 |     3230.00 |                   0.92 |
| best_match                                                                                                                                                                                | 10766 |  2.12 |  -1.39 |   0.97 | ridge              |            1.22 |     3230.00 |                   1.08 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                                | 10766 |  2.12 |  -1.39 |   0.97 | ridge              |            1.22 |     3230.00 |                   1.08 |
| gfs_hrrr                                                                                                                                                                                  | 10766 |  2.12 |  -1.39 |   0.97 | ridge              |            1.22 |     3230.00 |                   1.08 |
| gfs_seamless                                                                                                                                                                              | 10766 |  2.12 |  -1.39 |   0.97 | ridge              |            1.22 |     3230.00 |                   1.08 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                             | 10766 |  2.12 |  -1.39 |   0.97 | ridge              |            1.22 |     3230.00 |                   1.08 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                                                                                                                            | 10766 |  1.60 |  -0.84 |   0.98 | raw                |            1.52 |     3230.00 |                   1.10 |

### temp_f

| candidate                                                                                                                                                                                 |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| stack:ecmwf_aifs025_single=0.303+ecmwf_ifs025=0.425+meteofrance_seamless=0.186+ncep_nbm_conus=0.146                                                                                       | 1377 |  2.74 |  -2.28 |   0.97 | ridge              |            2.07 |      413.00 |                   1.98 |
| icon_seamless                                                                                                                                                                             | 1377 |  3.81 |  -3.25 |   0.96 | raw                |            2.15 |      413.00 |                   2.11 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                           | 1377 |  3.36 |  -2.92 |   0.96 | ridge              |            2.18 |      413.00 |                   2.16 |
| blend:gem_seamless+gfs_hrrr+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 1377 |  3.30 |  -2.89 |   0.96 | ridge              |            2.18 |      413.00 |                   2.17 |
| stack:ecmwf_aifs025_single=0.056+gem_seamless=0.109+gfs_hrrr=0.057+gfs_seamless=0.057+icon_seamless=0.134+jma_seamless=0.052+meteofrance_seamless=0.125+ncep_nbm_conus=0.428              | 1377 |  3.19 |  -2.75 |   0.97 | ridge              |            2.20 |      413.00 |                   2.17 |
| ncep_nbm_conus                                                                                                                                                                            | 1377 |  3.65 |  -3.19 |   0.96 | ridge              |            2.22 |      413.00 |                   2.22 |
| stack:ecmwf_aifs025_single=0.328+ecmwf_ifs025=0.212+gfs_hrrr=0.144+gfs_seamless=0.144+icon_seamless=0.127+meteofrance_seamless=0.002                                                      | 1377 |  3.11 |  -2.81 |   0.97 | ridge              |            2.23 |      413.00 |                   2.17 |
| stack:ecmwf_aifs025_single=0.323+ecmwf_ifs025=0.216+gfs_hrrr=0.143+gfs_seamless=0.143+icon_seamless=0.134                                                                                 | 1377 |  3.11 |  -2.82 |   0.97 | ridge              |            2.23 |      413.00 |                   2.18 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 1377 |  3.29 |  -2.92 |   0.96 | ridge              |            2.24 |      413.00 |                   2.23 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                             | 1377 |  3.37 |  -3.03 |   0.97 | ridge              |            2.24 |      413.00 |                   2.21 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                                         | 1377 |  3.40 |  -2.95 |   0.96 | ridge              |            2.28 |      413.00 |                   2.30 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                                                                                                                            | 1377 |  3.37 |  -2.94 |   0.97 | ridge              |            2.29 |      413.00 |                   2.27 |
| ecmwf_ifs025                                                                                                                                                                              | 1377 |  2.88 |  -2.33 |   0.96 | ridge              |            2.30 |      413.00 |                   2.25 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                     | 1377 |  3.11 |  -2.68 |   0.97 | raw                |            2.32 |      413.00 |                   2.32 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                         | 1377 |  3.48 |  -2.97 |   0.96 | ridge              |            2.34 |      413.00 |                   2.34 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                                | 1377 |  3.36 |  -2.98 |   0.97 | ridge              |            2.34 |      413.00 |                   2.31 |
| stack:ecmwf_ifs025=0.105+gem_seamless=0.138+gfs_hrrr=0.027+gfs_seamless=0.027+icon_seamless=0.052+knmi_seamless=0.058+meteofrance_seamless=0.073+metno_seamless=0.058+ukmo_seamless=0.038 | 1377 |  3.04 |  -2.49 |   0.97 | raw                |            2.37 |      413.00 |                   2.36 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                               | 1377 |  3.40 |  -3.01 |   0.97 | ridge              |            2.37 |      413.00 |                   2.39 |
| ecmwf_aifs025_single                                                                                                                                                                      | 1377 |  3.23 |  -2.91 |   0.95 | ridge              |            2.42 |      413.00 |                   2.32 |
| meteofrance_seamless                                                                                                                                                                      | 1377 |  2.57 |  -0.40 |   0.96 | raw                |            2.46 |      413.00 |                   2.45 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                             | 1377 |  3.50 |  -3.10 |   0.96 | ridge              |            2.50 |      413.00 |                   2.57 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                           | 1377 |  3.51 |  -3.06 |   0.97 | ridge              |            2.53 |      413.00 |                   2.54 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                     | 1377 |  3.46 |  -3.02 |   0.96 | raw                |            2.56 |      413.00 |                   2.57 |
| stack:ecmwf_ifs025=0.061+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.156+jma_seamless=0.001+knmi_seamless=0.046+metno_seamless=0.046                                                | 1377 |  3.32 |  -2.94 |   0.97 | ridge              |            2.60 |      413.00 |                   2.64 |
| jma_seamless                                                                                                                                                                              | 1377 |  3.94 |  -3.01 |   0.95 | raw                |            2.62 |      413.00 |                   2.62 |
| knmi_seamless                                                                                                                                                                             | 1377 |  3.45 |  -2.83 |   0.94 | ridge              |            2.71 |      413.00 |                   2.77 |
| best_match                                                                                                                                                                                | 1377 |  3.52 |  -2.87 |   0.96 | raw                |            2.76 |      413.00 |                   2.86 |
| gfs_hrrr                                                                                                                                                                                  | 1377 |  3.52 |  -2.87 |   0.96 | raw                |            2.76 |      413.00 |                   2.86 |
| gfs_seamless                                                                                                                                                                              | 1377 |  3.52 |  -2.87 |   0.96 | raw                |            2.76 |      413.00 |                   2.86 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                        | 1377 |  3.61 |  -3.22 |   0.97 | ridge              |            2.79 |      413.00 |                   2.84 |
| blend:ncep_nbm_conus+ukmo_seamless                                                                                                                                                        | 1377 |  3.89 |  -3.29 |   0.95 | ridge              |            2.80 |      413.00 |                   2.90 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                          | 1377 |  3.76 |  -3.28 |   0.96 | ridge              |            2.94 |      413.00 |                   3.07 |
| gem_seamless                                                                                                                                                                              | 1377 |  3.66 |  -2.75 |   0.95 | raw                |            2.96 |      413.00 |                   2.95 |
| ukmo_seamless                                                                                                                                                                             | 1377 |  4.64 |  -3.39 |   0.90 | raw                |            3.87 |      413.00 |                   3.86 |

### wind_mph

| candidate                                                                                                                                                                                 |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| stack:ecmwf_aifs025_single=0.323+ecmwf_ifs025=0.216+gfs_hrrr=0.143+gfs_seamless=0.143+icon_seamless=0.134                                                                                 | 3181 |  3.09 |   3.06 |   0.69 | ridge              |            0.84 |      955.00 |                   1.01 |
| stack:ecmwf_aifs025_single=0.328+ecmwf_ifs025=0.212+gfs_hrrr=0.144+gfs_seamless=0.144+icon_seamless=0.127+meteofrance_seamless=0.002                                                      | 3181 |  3.09 |   3.06 |   0.69 | ridge              |            0.84 |      955.00 |                   1.01 |
| stack:ecmwf_ifs025=0.061+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.156+jma_seamless=0.001+knmi_seamless=0.046+metno_seamless=0.046                                                | 3181 |  2.87 |   2.82 |   0.66 | ridge              |            0.85 |      955.00 |                   0.99 |
| stack:ecmwf_aifs025_single=0.303+ecmwf_ifs025=0.425+meteofrance_seamless=0.186+ncep_nbm_conus=0.146                                                                                       | 3181 |  2.85 |   2.78 |   0.70 | ridge              |            0.85 |      955.00 |                   0.98 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                     | 3181 |  2.67 |   2.62 |   0.67 | ridge              |            0.86 |      955.00 |                   1.00 |
| ecmwf_ifs025                                                                                                                                                                              | 3181 |  3.44 |   3.38 |   0.69 | ridge              |            0.86 |      955.00 |                   0.97 |
| stack:ecmwf_ifs025=0.105+gem_seamless=0.138+gfs_hrrr=0.027+gfs_seamless=0.027+icon_seamless=0.052+knmi_seamless=0.058+meteofrance_seamless=0.073+metno_seamless=0.058+ukmo_seamless=0.038 | 3181 |  2.60 |   2.54 |   0.67 | ridge              |            0.86 |      955.00 |                   0.98 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 3181 |  3.03 |   2.98 |   0.65 | ridge              |            0.87 |      955.00 |                   1.03 |
| blend:gem_seamless+gfs_hrrr+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 3181 |  2.83 |   2.76 |   0.65 | ridge              |            0.87 |      955.00 |                   1.01 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                                         | 3181 |  2.95 |   2.86 |   0.66 | ridge              |            0.88 |      955.00 |                   1.01 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                               | 3181 |  2.51 |   2.43 |   0.64 | ridge              |            0.89 |      955.00 |                   1.03 |
| stack:ecmwf_aifs025_single=0.056+gem_seamless=0.109+gfs_hrrr=0.057+gfs_seamless=0.057+icon_seamless=0.134+jma_seamless=0.052+meteofrance_seamless=0.125+ncep_nbm_conus=0.428              | 3181 |  2.48 |   2.39 |   0.64 | ridge              |            0.89 |      955.00 |                   1.04 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                           | 3181 |  2.66 |   2.56 |   0.64 | ridge              |            0.89 |      955.00 |                   1.02 |
| knmi_seamless                                                                                                                                                                             | 3181 |  3.10 |   3.00 |   0.64 | ridge              |            0.89 |      955.00 |                   1.01 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                             | 3181 |  2.75 |   2.67 |   0.61 | ridge              |            0.91 |      955.00 |                   1.04 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                        | 3181 |  2.59 |   2.49 |   0.62 | ridge              |            0.91 |      955.00 |                   1.07 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                             | 3181 |  2.94 |   2.86 |   0.62 | ridge              |            0.91 |      955.00 |                   1.08 |
| ecmwf_aifs025_single                                                                                                                                                                      | 3181 |  3.13 |   3.03 |   0.67 | ridge              |            0.91 |      955.00 |                   1.08 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                                                                                                                            | 3181 |  2.70 |   2.61 |   0.62 | ridge              |            0.91 |      955.00 |                   1.06 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                           | 3181 |  2.47 |   2.36 |   0.61 | ridge              |            0.91 |      955.00 |                   1.06 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                                | 3181 |  3.03 |   2.96 |   0.61 | ridge              |            0.91 |      955.00 |                   1.09 |
| meteofrance_seamless                                                                                                                                                                      | 3181 |  1.55 |   1.18 |   0.61 | ridge              |            0.91 |      955.00 |                   0.97 |
| icon_seamless                                                                                                                                                                             | 3181 |  2.54 |   2.41 |   0.57 | ridge              |            0.93 |      955.00 |                   1.07 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                         | 3181 |  2.48 |   2.34 |   0.61 | ridge              |            0.93 |      955.00 |                   1.06 |
| ncep_nbm_conus                                                                                                                                                                            | 3181 |  2.76 |   2.58 |   0.61 | ridge              |            0.93 |      955.00 |                   1.09 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                     | 3181 |  2.76 |   2.67 |   0.58 | ridge              |            0.93 |      955.00 |                   1.09 |
| jma_seamless                                                                                                                                                                              | 3181 |  2.19 |   2.04 |   0.62 | ridge              |            0.94 |      955.00 |                   1.11 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                          | 3181 |  2.57 |   2.45 |   0.56 | ridge              |            0.95 |      955.00 |                   1.11 |
| best_match                                                                                                                                                                                | 3181 |  3.26 |   3.15 |   0.55 | ridge              |            0.96 |      955.00 |                   1.14 |
| gfs_hrrr                                                                                                                                                                                  | 3181 |  3.26 |   3.15 |   0.55 | ridge              |            0.96 |      955.00 |                   1.14 |
| gfs_seamless                                                                                                                                                                              | 3181 |  3.26 |   3.15 |   0.55 | ridge              |            0.96 |      955.00 |                   1.14 |
| blend:ncep_nbm_conus+ukmo_seamless                                                                                                                                                        | 3181 |  2.63 |   2.47 |   0.54 | ridge              |            0.98 |      955.00 |                   1.13 |
| gem_seamless                                                                                                                                                                              | 3181 |  2.31 |   2.10 |   0.54 | ridge              |            0.98 |      955.00 |                   1.08 |
| ukmo_seamless                                                                                                                                                                             | 3181 |  2.69 |   2.36 |   0.38 | ridge              |            1.07 |      955.00 |                   1.22 |

## Regional skill — KHIE, Whitefield NH, every season

Ranks models with 13k hours and two winters; the site record above decides. KHIE is 16 km east and is not this hollow: over the hours both stations recorded, temperature correlates 0.88 and dew point 0.92, but wind only 0.57.

### dewpoint_f

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14581 |  1.97 |   0.77 |   2.64 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14581 |  2.00 |   0.40 |   2.64 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14581 |  2.02 |   0.60 |   2.73 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14581 |  2.04 |   0.85 |   2.69 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14581 |  2.08 |   0.91 |   2.74 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14581 |  2.08 |   0.24 |   2.79 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14581 |  2.11 |   0.91 |   2.89 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14581 |  2.11 |   0.46 |   2.74 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14581 |  2.17 |   1.21 |   2.97 |
| ncep_nbm_conus                                                                | 14444 |  2.20 |   0.19 |   2.87 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14581 |  2.25 |   0.55 |   2.93 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14581 |  2.28 |   1.23 |   3.15 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14581 |  2.35 |   1.54 |   3.22 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14581 |  2.38 |   1.62 |   3.05 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14581 |  2.47 |   1.70 |   3.38 |
| gem_seamless                                                                  | 14581 |  2.52 |   0.29 |   3.44 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14581 |  2.54 |   1.43 |   3.41 |
| knmi_seamless                                                                 | 14581 |  2.55 |   1.31 |   3.42 |
| metno_seamless                                                                | 14581 |  2.55 |   1.31 |   3.42 |
| best_match                                                                    | 14581 |  2.75 |   0.72 |   3.57 |
| gfs_hrrr                                                                      | 14581 |  2.75 |   0.72 |   3.57 |
| gfs_seamless                                                                  | 14581 |  2.75 |   0.72 |   3.57 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14581 |  2.82 |   2.21 |   3.67 |
| icon_seamless                                                                 | 14581 |  3.07 |   2.24 |   4.18 |
| jma_seamless                                                                  | 14581 |  3.31 |   1.98 |   4.40 |
| ecmwf_ifs025                                                                  | 14581 |  3.33 |   2.76 |   4.26 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14581 |  3.59 |   3.17 |   4.54 |
| ukmo_seamless                                                                 | 14581 |  3.66 |   2.63 |   4.83 |
| ecmwf_aifs025_single                                                          | 14581 |  3.98 |   3.59 |   4.98 |
| meteofrance_seamless                                                          | 14581 |  7.28 |   7.08 |   8.36 |

### gust_mph

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| gem_seamless                                                                  | 14467 |  4.60 |   3.01 |   6.59 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14467 |  4.77 |   3.44 |   6.23 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14467 |  5.25 |   4.26 |   6.63 |
| ncep_nbm_conus                                                                | 14333 |  5.31 |   3.87 |   6.72 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14467 |  5.79 |   4.86 |   7.12 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14467 |  5.86 |   4.89 |   7.32 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14467 |  5.86 |   5.06 |   7.20 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14467 |  5.98 |   5.12 |   7.30 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14467 |  6.11 |   5.23 |   7.69 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14467 |  6.25 |   5.26 |   7.54 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14467 |  6.51 |   5.76 |   7.78 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14467 |  6.58 |   5.94 |   7.87 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14467 |  6.63 |   5.80 |   7.94 |
| best_match                                                                    | 14467 |  6.69 |   5.90 |   8.65 |
| gfs_seamless                                                                  | 14467 |  6.69 |   5.90 |   8.65 |
| gfs_hrrr                                                                      | 14467 |  6.69 |   5.90 |   8.65 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14467 |  6.85 |   6.07 |   8.09 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14467 |  7.07 |   6.52 |   8.43 |
| ukmo_seamless                                                                 | 14467 |  7.46 |   6.63 |   8.88 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14467 |  7.53 |   7.14 |   9.00 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14467 |  7.63 |   7.03 |   8.86 |
| icon_seamless                                                                 | 14467 |  8.27 |   7.70 |   9.75 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14467 |  8.72 |   8.38 |  10.16 |
| metno_seamless                                                                | 14467 |  8.91 |   8.45 |  10.31 |
| knmi_seamless                                                                 | 14467 |  8.91 |   8.45 |  10.31 |
| meteofrance_seamless                                                          | 14467 | 10.15 |   9.72 |  12.07 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14467 | 13.82 |  13.75 |  15.52 |
| ecmwf_ifs025                                                                  | 14467 | 13.82 |  13.75 |  15.52 |

### humidity_pct

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14581 |  7.11 |  -0.13 |   9.19 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14581 |  7.18 |   1.35 |   9.37 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14581 |  7.40 |  -0.84 |   9.63 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14581 |  7.63 |  -1.57 |   9.90 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14581 |  7.70 |  -2.04 |  10.14 |
| ncep_nbm_conus                                                                | 14444 |  7.73 |  -1.03 |  10.20 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14581 |  8.31 |  -2.96 |  10.94 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14581 |  8.37 |  -2.58 |  10.99 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14581 |  8.51 |  -2.78 |  11.09 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14581 |  8.67 |  -2.68 |  11.17 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14581 |  8.71 |  -2.16 |  11.04 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14581 |  8.75 |  -2.93 |  11.50 |
| ukmo_seamless                                                                 | 14581 |  8.79 |   3.63 |  11.73 |
| icon_seamless                                                                 | 14581 |  8.82 |  -3.04 |  11.80 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14581 |  8.90 |  -2.67 |  11.35 |
| knmi_seamless                                                                 | 14581 |  8.94 |  -1.89 |  11.81 |
| metno_seamless                                                                | 14581 |  8.94 |  -1.89 |  11.81 |
| jma_seamless                                                                  | 14581 |  9.00 |   2.85 |  11.78 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14581 |  9.13 |  -3.38 |  11.80 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14581 |  9.71 |  -3.22 |  12.38 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14581 |  9.73 |  -1.85 |  12.72 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14581 |  9.78 |  -2.83 |  12.58 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14581 |  9.92 |  -0.38 |  12.76 |
| ecmwf_aifs025_single                                                          | 14581 |  9.93 |  -1.28 |  12.85 |
| ecmwf_ifs025                                                                  | 14581 | 10.38 |   0.51 |  13.28 |
| gem_seamless                                                                  | 14581 | 11.05 |  -4.78 |  15.09 |
| gfs_hrrr                                                                      | 14581 | 11.83 |  -4.30 |  15.06 |
| gfs_seamless                                                                  | 14581 | 11.83 |  -4.30 |  15.06 |
| best_match                                                                    | 14581 | 11.83 |  -4.30 |  15.06 |
| meteofrance_seamless                                                          | 14581 | 11.90 |   2.40 |  14.86 |

### temp_f

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14581 |  3.08 |   1.11 |   4.04 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14581 |  3.08 |   1.55 |   4.16 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14581 |  3.11 |   1.36 |   4.14 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14581 |  3.13 |   1.56 |   4.28 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14581 |  3.14 |   1.39 |   4.25 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14581 |  3.17 |   1.41 |   4.28 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14581 |  3.21 |   1.38 |   4.35 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14581 |  3.22 |   1.60 |   4.38 |
| ncep_nbm_conus                                                                | 14444 |  3.28 |   0.37 |   4.14 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14581 |  3.30 |   1.16 |   4.41 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14581 |  3.32 |   1.66 |   4.46 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14581 |  3.35 |   0.71 |   4.29 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14581 |  3.35 |   1.85 |   4.60 |
| gfs_hrrr                                                                      | 14581 |  3.38 |   1.86 |   4.50 |
| best_match                                                                    | 14581 |  3.38 |   1.86 |   4.50 |
| gfs_seamless                                                                  | 14581 |  3.38 |   1.86 |   4.50 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14581 |  3.38 |   1.80 |   4.50 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14581 |  3.39 |   1.55 |   4.49 |
| metno_seamless                                                                | 14581 |  3.42 |   1.83 |   4.70 |
| knmi_seamless                                                                 | 14581 |  3.42 |   1.83 |   4.70 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14581 |  3.52 |   2.38 |   4.96 |
| jma_seamless                                                                  | 14581 |  3.63 |   0.65 |   4.82 |
| gem_seamless                                                                  | 14581 |  3.73 |   1.93 |   5.36 |
| ukmo_seamless                                                                 | 14581 |  3.80 |   1.05 |   4.98 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14581 |  3.94 |   2.72 |   5.67 |
| ecmwf_ifs025                                                                  | 14581 |  4.10 |   2.39 |   5.76 |
| icon_seamless                                                                 | 14581 |  4.14 |   3.22 |   5.74 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14581 |  4.32 |   3.12 |   6.13 |
| ecmwf_aifs025_single                                                          | 14581 |  4.78 |   3.85 |   6.68 |
| meteofrance_seamless                                                          | 14581 |  6.41 |   6.06 |   8.29 |

### wind_mph

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| ncep_nbm_conus                                                                | 14333 |  2.10 |   0.09 |   3.16 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14467 |  2.28 |   0.17 |   3.00 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14467 |  2.31 |   0.52 |   2.98 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14467 |  2.35 |   0.68 |   2.99 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14467 |  2.35 |   0.43 |   2.98 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14467 |  2.37 |   0.54 |   2.96 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14467 |  2.38 |   0.61 |   3.02 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14467 |  2.41 |   0.50 |   3.10 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14467 |  2.44 |   0.62 |   3.02 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14467 |  2.45 |   0.65 |   3.05 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14467 |  2.47 |   0.88 |   3.08 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14467 |  2.48 |   0.92 |   3.04 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14467 |  2.50 |   0.76 |   3.04 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14467 |  2.53 |   0.99 |   3.10 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14467 |  2.53 |   1.13 |   3.08 |
| icon_seamless                                                                 | 14467 |  2.61 |   0.95 |   3.19 |
| gem_seamless                                                                  | 14467 |  2.63 |   0.25 |   3.32 |
| jma_seamless                                                                  | 14467 |  2.67 |   0.30 |   3.31 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14467 |  2.71 |   1.42 |   3.25 |
| metno_seamless                                                                | 14467 |  2.78 |   1.49 |   3.44 |
| knmi_seamless                                                                 | 14467 |  2.78 |   1.49 |   3.44 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14467 |  2.79 |   1.51 |   3.42 |
| gfs_hrrr                                                                      | 14467 |  2.81 |   1.27 |   3.45 |
| best_match                                                                    | 14467 |  2.81 |   1.27 |   3.45 |
| gfs_seamless                                                                  | 14467 |  2.81 |   1.27 |   3.45 |
| ukmo_seamless                                                                 | 14467 |  2.86 |   0.91 |   3.49 |
| ecmwf_aifs025_single                                                          | 14467 |  2.94 |   1.65 |   3.65 |
| meteofrance_seamless                                                          | 14467 |  3.08 |  -0.61 |   3.91 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14467 |  3.11 |   2.14 |   3.84 |
| ecmwf_ifs025                                                                  | 14467 |  3.38 |   2.63 |   4.18 |

## Regional MAE by season (temperature)

| candidate                                                                     |   fall |   spring |   summer |   winter |
|:------------------------------------------------------------------------------|-------:|---------:|---------:|---------:|
| best_match                                                                    |   3.52 |     3.05 |     3.51 |     3.38 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       |   4.70 |     3.67 |     4.34 |     4.60 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          |   4.29 |     3.34 |     3.95 |     4.17 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    |   3.81 |     3.02 |     3.61 |     3.60 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         |   3.41 |     2.85 |     3.28 |     3.06 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   |   3.42 |     2.72 |     3.21 |     3.09 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                |   3.38 |     2.87 |     3.16 |     3.09 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   |   3.45 |     3.02 |     3.11 |     3.31 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               |   3.59 |     3.04 |     3.25 |     3.57 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              |   3.55 |     2.85 |     3.19 |     3.21 |
| blend:gem_seamless+ncep_nbm_conus                                             |   3.64 |     3.04 |     3.17 |     3.30 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       |   3.32 |     2.70 |     3.23 |     2.98 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    |   3.25 |     2.88 |     3.22 |     3.00 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 |   3.27 |     2.87 |     3.14 |     2.94 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless |   3.58 |     2.93 |     3.36 |     3.37 |
| blend:icon_seamless+ncep_nbm_conus                                            |   3.57 |     3.17 |     3.21 |     3.63 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              |   3.62 |     3.15 |     3.33 |     3.46 |
| blend:ncep_nbm_conus+ukmo_seamless                                            |   3.68 |     3.13 |     3.33 |     3.13 |
| ecmwf_aifs025_single                                                          |   5.11 |     4.07 |     4.94 |     4.99 |
| ecmwf_ifs025                                                                  |   4.53 |     3.54 |     3.96 |     4.43 |
| gem_seamless                                                                  |   3.97 |     3.44 |     3.64 |     3.90 |
| gfs_hrrr                                                                      |   3.52 |     3.05 |     3.51 |     3.38 |
| gfs_seamless                                                                  |   3.52 |     3.05 |     3.51 |     3.38 |
| icon_seamless                                                                 |   4.18 |     3.90 |     3.85 |     4.89 |
| jma_seamless                                                                  |   3.52 |     3.92 |     3.28 |     3.98 |
| knmi_seamless                                                                 |   3.72 |     2.88 |     3.55 |     3.49 |
| meteofrance_seamless                                                          |   7.01 |     5.21 |     6.08 |     7.68 |
| metno_seamless                                                                |   3.72 |     2.88 |     3.55 |     3.49 |
| ncep_nbm_conus                                                                |   3.68 |     3.12 |     3.09 |     3.18 |
| ukmo_seamless                                                                 |   4.14 |     3.46 |     3.92 |     3.52 |

## MAE by lead time, days 1-7 (previous-runs, site)

### gust_mph

| model                |    1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|-----:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           | 6.92 |   3.86 |   4.36 |   4.73 |   5.27 |   5.61 |   5.59 |
| gem_seamless         | 4.33 |   4.07 |   4.22 |   4.38 |   4.80 |   5.18 |   5.51 |
| gfs_hrrr             | 6.92 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 6.92 |   3.86 |   4.36 |   4.73 |   5.27 |   5.61 |   5.59 |
| icon_seamless        | 4.96 |   5.13 |   5.34 |   5.68 |   6.14 |   6.62 | nan    |
| meteofrance_seamless | 5.05 |   5.04 |   5.39 | nan    | nan    | nan    | nan    |
| ncep_nbm_conus       | 3.44 |   3.66 |   3.83 |   4.02 |   4.00 |   4.02 |   3.97 |
| ukmo_seamless        | 4.79 |   4.97 |   5.21 |   5.29 |   5.11 |   5.79 | nan    |

### humidity_pct

| model                |     1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|------:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           |  8.29 |  10.21 |  10.60 |  11.15 |  11.96 |  13.78 |  14.60 |
| ecmwf_aifs025_single |  6.40 |   7.07 |   7.99 |   8.38 |   8.58 |   9.50 |  10.77 |
| ecmwf_ifs025         |  8.70 |   9.41 |  10.15 |  10.57 |  11.03 |  12.45 |  13.30 |
| gem_seamless         |  8.61 |  10.55 |  10.00 |  10.05 |  11.00 |  11.01 |  13.20 |
| gfs_hrrr             |  8.29 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         |  8.29 |  10.21 |  10.60 |  11.15 |  11.96 |  13.78 |  14.60 |
| icon_seamless        |  8.92 |   9.55 |   9.73 |  10.57 |  10.72 |  11.93 | nan    |
| jma_seamless         | 12.40 |  12.38 |  12.93 |  13.40 |  13.60 |  14.91 |  14.26 |
| knmi_seamless        |  8.59 |   9.22 |  10.05 |  10.73 |  11.39 |  12.90 |  13.63 |
| meteofrance_seamless |  9.82 |  10.41 |  11.35 | nan    | nan    | nan    | nan    |
| metno_seamless       |  8.59 |   9.22 |  10.05 |  10.73 |  11.39 |  12.90 |  13.63 |
| ncep_nbm_conus       | 10.10 |  10.42 |  11.29 |  11.42 |  12.04 |  13.06 |  13.65 |
| ukmo_seamless        | 13.44 |  14.33 |  14.93 |  15.59 |  16.06 |  17.31 | nan    |

### temp_f

| model                |    1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|-----:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           | 3.05 |   3.77 |   4.01 |   4.41 |   4.88 |   5.43 |   6.35 |
| ecmwf_aifs025_single | 2.83 |   2.86 |   3.07 |   3.38 |   3.60 |   4.12 |   4.47 |
| ecmwf_ifs025         | 3.12 |   3.32 |   3.48 |   3.70 |   4.30 |   5.09 |   5.38 |
| gem_seamless         | 4.04 |   5.65 |   3.77 |   4.38 |   4.69 |   5.19 |   6.48 |
| gfs_hrrr             | 3.05 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 3.05 |   3.77 |   4.01 |   4.41 |   4.88 |   5.43 |   6.35 |
| icon_seamless        | 3.97 |   4.17 |   4.13 |   4.44 |   4.87 |   5.97 | nan    |
| jma_seamless         | 4.29 |   4.48 |   4.68 |   4.97 |   5.26 |   6.17 |   7.03 |
| knmi_seamless        | 3.60 |   3.75 |   3.90 |   4.19 |   4.74 |   5.52 |   5.71 |
| meteofrance_seamless | 2.92 |   3.26 |   3.47 | nan    | nan    | nan    | nan    |
| metno_seamless       | 3.60 |   3.75 |   3.90 |   4.19 |   4.74 |   5.52 |   5.71 |
| ncep_nbm_conus       | 3.77 |   3.84 |   4.15 |   4.47 |   4.87 |   5.37 |   6.03 |
| ukmo_seamless        | 4.64 |   4.72 |   4.67 |   4.89 |   5.28 |   5.47 | nan    |

### wind_mph

| model                |    1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|-----:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           | 4.18 |   2.45 |   2.45 |   2.63 |   2.75 |   2.68 |   2.53 |
| ecmwf_aifs025_single | 3.49 |   3.47 |   3.51 |   3.51 |   3.53 |   3.58 |   3.56 |
| ecmwf_ifs025         | 3.63 |   3.67 |   3.62 |   3.79 |   3.95 |   3.56 |   3.86 |
| gem_seamless         | 2.41 |   2.05 |   1.98 |   1.99 |   2.03 |   2.07 |   2.14 |
| gfs_hrrr             | 4.18 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 4.18 |   2.45 |   2.45 |   2.63 |   2.75 |   2.68 |   2.53 |
| icon_seamless        | 2.59 |   2.68 |   2.72 |   2.84 |   2.88 |   3.14 | nan    |
| jma_seamless         | 2.28 |   2.33 |   2.42 |   2.42 |   2.51 |   2.41 |   2.41 |
| knmi_seamless        | 3.29 |   3.31 |   3.32 |   3.47 |   3.73 |   3.34 |   3.56 |
| meteofrance_seamless | 1.51 |   1.50 |   1.59 | nan    | nan    | nan    | nan    |
| metno_seamless       | 3.29 |   3.31 |   3.32 |   3.47 |   3.73 |   3.34 |   3.56 |
| ncep_nbm_conus       | 2.94 |   3.05 |   3.10 |   3.12 |   2.91 |   2.75 |   2.45 |
| ukmo_seamless        | 2.94 |   3.07 |   3.07 |   3.07 |   2.94 |   3.24 | nan    |
