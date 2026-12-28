# Source bake-off — Bear Paw Lodge (44.3206, -71.7439)

Site actuals: Ecowitt hourly means, 2025-08-18 to 2026-12-28.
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

| candidate                                                                                                                                                                              |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                     | 1544 |  1.64 |  -0.93 |   0.98 | bias               |            1.45 |      463.00 |                   1.58 |
| stack:ecmwf_aifs025_single=0.03+gem_seamless=0.118+gfs_hrrr=0.056+gfs_seamless=0.056+icon_seamless=0.179+jma_seamless=0.045+meteofrance_seamless=0.14+ncep_nbm_conus=0.396             | 1544 |  1.61 |  -1.01 |   0.98 | bias               |            1.47 |      463.00 |                   1.61 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                            | 1544 |  1.82 |  -1.21 |   0.98 | bias               |            1.48 |      463.00 |                   1.64 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                        | 1544 |  1.72 |  -1.22 |   0.98 | ridge              |            1.48 |      463.00 |                   1.59 |
| stack:ecmwf_aifs025_single=0.056+gem_seamless=0.109+gfs_hrrr=0.057+gfs_seamless=0.057+icon_seamless=0.134+jma_seamless=0.052+meteofrance_seamless=0.125+ncep_nbm_conus=0.428           | 1544 |  1.61 |  -1.00 |   0.98 | bias               |            1.48 |      463.00 |                   1.63 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                       | 1544 |  2.04 |  -1.31 |   0.98 | bias               |            1.59 |      463.00 |                   1.75 |
| stack:ecmwf_ifs025=0.1+gem_seamless=0.135+gfs_hrrr=0.025+gfs_seamless=0.025+icon_seamless=0.067+knmi_seamless=0.056+meteofrance_seamless=0.08+metno_seamless=0.056+ukmo_seamless=0.025 | 1544 |  2.02 |  -1.62 |   0.98 | ridge              |            1.61 |      463.00 |                   1.74 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                          | 1544 |  2.15 |  -1.63 |   0.98 | bias               |            1.63 |      463.00 |                   1.77 |
| stack:ecmwf_ifs025=0.06+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.16+jma_seamless=0.001+knmi_seamless=0.043+metno_seamless=0.043                                               | 1544 |  2.21 |  -1.85 |   0.98 | ridge              |            1.65 |      463.00 |                   1.79 |
| stack:ecmwf_ifs025=0.061+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.156+jma_seamless=0.001+knmi_seamless=0.046+metno_seamless=0.046                                             | 1544 |  2.21 |  -1.86 |   0.98 | ridge              |            1.66 |      463.00 |                   1.80 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                      | 1544 |  1.76 |  -1.08 |   0.98 | bias               |            1.66 |      463.00 |                   1.77 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                        | 1544 |  1.92 |  -1.42 |   0.98 | ridge              |            1.69 |      463.00 |                   1.80 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                  | 1544 |  2.14 |  -1.77 |   0.98 | ridge              |            1.71 |      463.00 |                   1.90 |
| icon_seamless                                                                                                                                                                          | 1544 |  2.14 |  -1.50 |   0.98 | ridge              |            1.75 |      463.00 |                   1.87 |
| stack:ecmwf_aifs025_single=0.323+ecmwf_ifs025=0.216+gfs_hrrr=0.143+gfs_seamless=0.143+icon_seamless=0.134                                                                              | 1544 |  2.43 |  -2.12 |   0.98 | ridge              |            1.77 |      463.00 |                   1.96 |
| stack:ecmwf_aifs025_single=0.285+ecmwf_ifs025=0.24+gfs_hrrr=0.149+gfs_seamless=0.149+icon_seamless=0.143                                                                               | 1544 |  2.43 |  -2.13 |   0.98 | ridge              |            1.77 |      463.00 |                   1.97 |
| blend:gem_seamless+gfs_hrrr+ncep_nbm_conus                                                                                                                                             | 1544 |  2.13 |  -1.83 |   0.98 | ridge              |            1.78 |      463.00 |                   1.97 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                            | 1544 |  2.25 |  -1.94 |   0.98 | ridge              |            1.78 |      463.00 |                   1.96 |
| ncep_nbm_conus                                                                                                                                                                         | 1544 |  1.68 |  -0.36 |   0.98 | bias               |            1.78 |      463.00 |                   1.98 |
| stack:ecmwf_aifs025_single=0.277+ecmwf_ifs025=0.429+gfs_hrrr=0.011+gfs_seamless=0.011+meteofrance_seamless=0.192+ncep_nbm_conus=0.138                                                  | 1544 |  1.97 |  -1.12 |   0.98 | bias               |            1.79 |      463.00 |                   1.85 |
| stack:ecmwf_aifs025_single=0.303+ecmwf_ifs025=0.425+meteofrance_seamless=0.186+ncep_nbm_conus=0.146                                                                                    | 1544 |  1.97 |  -1.09 |   0.98 | bias               |            1.79 |      463.00 |                   1.85 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                          | 1544 |  2.27 |  -1.85 |   0.97 | bias               |            1.93 |      463.00 |                   2.22 |
| ecmwf_aifs025_single                                                                                                                                                                   | 1544 |  2.47 |  -1.78 |   0.97 | ridge              |            1.93 |      463.00 |                   2.10 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                  | 1544 |  2.47 |  -2.18 |   0.97 | ridge              |            1.96 |      463.00 |                   2.21 |
| gem_seamless                                                                                                                                                                           | 1544 |  2.44 |  -1.80 |   0.97 | ridge              |            1.98 |      463.00 |                   2.04 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                | 1544 |  2.55 |  -2.25 |   0.97 | ridge              |            2.07 |      463.00 |                   2.33 |
| ecmwf_ifs025                                                                                                                                                                           | 1544 |  2.38 |  -1.43 |   0.97 | bias               |            2.09 |      463.00 |                   2.23 |
| knmi_seamless                                                                                                                                                                          | 1544 |  2.70 |  -2.11 |   0.96 | ridge              |            2.25 |      463.00 |                   2.47 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                             | 1544 |  2.73 |  -2.34 |   0.96 | ridge              |            2.26 |      463.00 |                   2.59 |
| meteofrance_seamless                                                                                                                                                                   | 1544 |  2.41 |   0.23 |   0.96 | ridge              |            2.29 |      463.00 |                   2.57 |
| jma_seamless                                                                                                                                                                           | 1544 |  2.78 |  -0.28 |   0.95 | raw                |            2.59 |      463.00 |                   2.88 |
| ukmo_seamless                                                                                                                                                                          | 1544 |  3.57 |  -2.07 |   0.94 | bias               |            2.71 |      463.00 |                   3.04 |
| gfs_seamless                                                                                                                                                                           | 1544 |  3.79 |  -3.33 |   0.94 | ridge              |            2.82 |      463.00 |                   3.24 |
| gfs_hrrr                                                                                                                                                                               | 1544 |  3.79 |  -3.33 |   0.94 | ridge              |            2.82 |      463.00 |                   3.24 |
| best_match                                                                                                                                                                             | 1544 |  3.79 |  -3.33 |   0.94 | ridge              |            2.82 |      463.00 |                   3.24 |

### gust_mph

| candidate                                                                                                                                                                              |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| stack:ecmwf_aifs025_single=0.277+ecmwf_ifs025=0.429+gfs_hrrr=0.011+gfs_seamless=0.011+meteofrance_seamless=0.192+ncep_nbm_conus=0.138                                                  | 3348 |  5.83 |   5.67 |   0.85 | ridge              |            2.36 |     1005.00 |                   2.90 |
| stack:ecmwf_aifs025_single=0.303+ecmwf_ifs025=0.425+meteofrance_seamless=0.186+ncep_nbm_conus=0.146                                                                                    | 3348 |  5.84 |   5.68 |   0.85 | ridge              |            2.37 |     1005.00 |                   2.90 |
| ecmwf_ifs025                                                                                                                                                                           | 3348 |  7.18 |   7.06 |   0.83 | ridge              |            2.48 |     1005.00 |                   3.00 |
| stack:ecmwf_ifs025=0.1+gem_seamless=0.135+gfs_hrrr=0.025+gfs_seamless=0.025+icon_seamless=0.067+knmi_seamless=0.056+meteofrance_seamless=0.08+metno_seamless=0.056+ukmo_seamless=0.025 | 3348 |  4.69 |   4.29 |   0.81 | ridge              |            2.49 |     1005.00 |                   3.28 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                  | 3348 |  4.81 |   4.39 |   0.79 | ridge              |            2.53 |     1005.00 |                   3.37 |
| stack:ecmwf_aifs025_single=0.03+gem_seamless=0.118+gfs_hrrr=0.056+gfs_seamless=0.056+icon_seamless=0.179+jma_seamless=0.045+meteofrance_seamless=0.14+ncep_nbm_conus=0.396             | 3348 |  3.90 |   3.16 |   0.79 | ridge              |            2.56 |     1005.00 |                   3.43 |
| stack:ecmwf_aifs025_single=0.056+gem_seamless=0.109+gfs_hrrr=0.057+gfs_seamless=0.057+icon_seamless=0.134+jma_seamless=0.052+meteofrance_seamless=0.125+ncep_nbm_conus=0.428           | 3348 |  3.84 |   3.07 |   0.79 | ridge              |            2.56 |     1005.00 |                   3.43 |
| stack:ecmwf_aifs025_single=0.285+ecmwf_ifs025=0.24+gfs_hrrr=0.149+gfs_seamless=0.149+icon_seamless=0.143                                                                               | 3348 |  5.53 |   5.16 |   0.78 | ridge              |            2.56 |     1005.00 |                   3.41 |
| stack:ecmwf_ifs025=0.061+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.156+jma_seamless=0.001+knmi_seamless=0.046+metno_seamless=0.046                                             | 3348 |  5.43 |   5.09 |   0.78 | ridge              |            2.57 |     1005.00 |                   3.42 |
| stack:ecmwf_ifs025=0.06+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.16+jma_seamless=0.001+knmi_seamless=0.043+metno_seamless=0.043                                               | 3348 |  5.42 |   5.06 |   0.78 | ridge              |            2.57 |     1005.00 |                   3.43 |
| stack:ecmwf_aifs025_single=0.323+ecmwf_ifs025=0.216+gfs_hrrr=0.143+gfs_seamless=0.143+icon_seamless=0.134                                                                              | 3348 |  5.51 |   5.13 |   0.77 | ridge              |            2.58 |     1005.00 |                   3.43 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                            | 3348 |  4.36 |   3.69 |   0.76 | ridge              |            2.58 |     1005.00 |                   3.49 |
| knmi_seamless                                                                                                                                                                          | 3348 |  5.86 |   5.53 |   0.78 | ridge              |            2.59 |     1005.00 |                   3.32 |
| meteofrance_seamless                                                                                                                                                                   | 3348 |  5.59 |   5.17 |   0.82 | ridge              |            2.59 |     1005.00 |                   3.07 |
| ncep_nbm_conus                                                                                                                                                                         | 3348 |  3.49 |   2.30 |   0.79 | ridge              |            2.60 |     1005.00 |                   3.53 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                        | 3348 |  3.84 |   2.96 |   0.76 | ridge              |            2.61 |     1005.00 |                   3.55 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                | 3348 |  4.87 |   4.29 |   0.76 | ridge              |            2.62 |     1005.00 |                   3.52 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                          | 3348 |  4.62 |   4.10 |   0.77 | ridge              |            2.63 |     1005.00 |                   3.53 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                            | 3348 |  4.08 |   3.31 |   0.75 | ridge              |            2.64 |     1005.00 |                   3.59 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                     | 3348 |  4.11 |   3.32 |   0.76 | ridge              |            2.67 |     1005.00 |                   3.62 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                        | 3348 |  3.73 |   2.57 |   0.72 | ridge              |            2.76 |     1005.00 |                   3.80 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                          | 3348 |  4.24 |   3.17 |   0.73 | ridge              |            2.80 |     1005.00 |                   3.81 |
| blend:gem_seamless+gfs_hrrr+ncep_nbm_conus                                                                                                                                             | 3348 |  3.79 |   2.47 |   0.70 | ridge              |            2.80 |     1005.00 |                   3.86 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                      | 3348 |  3.33 |   1.68 |   0.70 | ridge              |            2.82 |     1005.00 |                   3.93 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                       | 3348 |  4.04 |   3.15 |   0.73 | ridge              |            2.83 |     1005.00 |                   3.84 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                  | 3348 |  4.04 |   2.85 |   0.69 | ridge              |            2.87 |     1005.00 |                   3.96 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                             | 3348 |  4.58 |   3.46 |   0.70 | ridge              |            2.90 |     1005.00 |                   3.93 |
| icon_seamless                                                                                                                                                                          | 3348 |  5.14 |   4.34 |   0.70 | ridge              |            2.95 |     1005.00 |                   3.92 |
| best_match                                                                                                                                                                             | 3348 |  5.33 |   4.04 |   0.64 | ridge              |            3.12 |     1005.00 |                   4.18 |
| gfs_hrrr                                                                                                                                                                               | 3348 |  5.33 |   4.04 |   0.64 | ridge              |            3.12 |     1005.00 |                   4.18 |
| gfs_seamless                                                                                                                                                                           | 3348 |  5.33 |   4.04 |   0.64 | ridge              |            3.12 |     1005.00 |                   4.18 |
| gem_seamless                                                                                                                                                                           | 3348 |  3.96 |   1.06 |   0.54 | ridge              |            3.31 |     1005.00 |                   4.66 |
| ukmo_seamless                                                                                                                                                                          | 3348 |  4.35 |   2.80 |   0.60 | ridge              |            3.34 |     1005.00 |                   4.51 |

### humidity_pct

| candidate                                                                                                                                                                              |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| stack:ecmwf_ifs025=0.06+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.16+jma_seamless=0.001+knmi_seamless=0.043+metno_seamless=0.043                                               | 1544 |  6.01 |   2.37 |   0.84 | raw                |            4.67 |      463.00 |                   4.68 |
| stack:ecmwf_ifs025=0.061+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.156+jma_seamless=0.001+knmi_seamless=0.046+metno_seamless=0.046                                             | 1544 |  5.99 |   2.34 |   0.84 | raw                |            4.69 |      463.00 |                   4.69 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                     | 1544 |  7.78 |   5.69 |   0.83 | raw                |            4.86 |      463.00 |                   4.62 |
| stack:ecmwf_aifs025_single=0.03+gem_seamless=0.118+gfs_hrrr=0.056+gfs_seamless=0.056+icon_seamless=0.179+jma_seamless=0.045+meteofrance_seamless=0.14+ncep_nbm_conus=0.396             | 1544 |  6.97 |   4.15 |   0.81 | raw                |            4.97 |      463.00 |                   4.88 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                        | 1544 |  7.36 |   4.68 |   0.81 | raw                |            4.97 |      463.00 |                   4.78 |
| stack:ecmwf_aifs025_single=0.056+gem_seamless=0.109+gfs_hrrr=0.057+gfs_seamless=0.057+icon_seamless=0.134+jma_seamless=0.052+meteofrance_seamless=0.125+ncep_nbm_conus=0.428           | 1544 |  7.00 |   4.29 |   0.80 | raw                |            4.97 |      463.00 |                   4.84 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                            | 1544 |  7.54 |   4.51 |   0.80 | raw                |            4.99 |      463.00 |                   4.85 |
| stack:ecmwf_aifs025_single=0.323+ecmwf_ifs025=0.216+gfs_hrrr=0.143+gfs_seamless=0.143+icon_seamless=0.134                                                                              | 1544 |  5.31 |   1.32 |   0.84 | raw                |            5.10 |      463.00 |                   5.35 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                       | 1544 |  8.16 |   4.75 |   0.80 | raw                |            5.12 |      463.00 |                   5.17 |
| stack:ecmwf_aifs025_single=0.285+ecmwf_ifs025=0.24+gfs_hrrr=0.149+gfs_seamless=0.149+icon_seamless=0.143                                                                               | 1544 |  5.29 |   1.27 |   0.83 | raw                |            5.13 |      463.00 |                   5.40 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                          | 1544 |  7.16 |   3.52 |   0.81 | raw                |            5.17 |      463.00 |                   5.07 |
| icon_seamless                                                                                                                                                                          | 1544 |  8.05 |   3.97 |   0.80 | raw                |            5.35 |      463.00 |                   5.44 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                            | 1544 |  6.11 |   2.21 |   0.80 | raw                |            5.37 |      463.00 |                   5.63 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                  | 1544 |  6.33 |   1.93 |   0.81 | raw                |            5.41 |      463.00 |                   5.73 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                        | 1544 |  7.02 |   3.91 |   0.78 | raw                |            5.44 |      463.00 |                   5.30 |
| stack:ecmwf_aifs025_single=0.277+ecmwf_ifs025=0.429+gfs_hrrr=0.011+gfs_seamless=0.011+meteofrance_seamless=0.192+ncep_nbm_conus=0.138                                                  | 1544 |  6.42 |   2.80 |   0.80 | raw                |            5.44 |      463.00 |                   5.07 |
| stack:ecmwf_aifs025_single=0.303+ecmwf_ifs025=0.425+meteofrance_seamless=0.186+ncep_nbm_conus=0.146                                                                                    | 1544 |  6.52 |   2.95 |   0.80 | raw                |            5.47 |      463.00 |                   5.05 |
| stack:ecmwf_ifs025=0.1+gem_seamless=0.135+gfs_hrrr=0.025+gfs_seamless=0.025+icon_seamless=0.067+knmi_seamless=0.056+meteofrance_seamless=0.08+metno_seamless=0.056+ukmo_seamless=0.025 | 1544 |  6.26 |   1.91 |   0.80 | raw                |            5.55 |      463.00 |                   5.66 |
| blend:gem_seamless+gfs_hrrr+ncep_nbm_conus                                                                                                                                             | 1544 |  6.48 |   2.57 |   0.77 | raw                |            5.65 |      463.00 |                   6.01 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                | 1544 |  5.83 |   1.20 |   0.78 | raw                |            5.73 |      463.00 |                   6.38 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                          | 1544 |  6.54 |   2.52 |   0.72 | raw                |            6.01 |      463.00 |                   6.58 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                  | 1544 |  6.87 |   1.64 |   0.75 | raw                |            6.14 |      463.00 |                   6.74 |
| knmi_seamless                                                                                                                                                                          | 1544 |  7.30 |   1.67 |   0.76 | raw                |            6.67 |      463.00 |                   6.37 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                             | 1544 |  6.59 |   0.90 |   0.67 | raw                |            6.82 |      463.00 |                   7.68 |
| gem_seamless                                                                                                                                                                           | 1544 |  8.34 |   2.65 |   0.69 | raw                |            6.94 |      463.00 |                   6.95 |
| ecmwf_ifs025                                                                                                                                                                           | 1544 |  7.04 |   2.35 |   0.78 | ridge              |            7.07 |      463.00 |                   7.05 |
| ecmwf_aifs025_single                                                                                                                                                                   | 1544 |  6.59 |   2.79 |   0.82 | ridge              |            7.11 |      463.00 |                   7.39 |
| jma_seamless                                                                                                                                                                           | 1544 | 11.77 |   6.87 |   0.61 | raw                |            7.13 |      463.00 |                   6.90 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                      | 1544 |  7.80 |   5.03 |   0.75 | ridge              |            7.14 |      463.00 |                   7.57 |
| ncep_nbm_conus                                                                                                                                                                         | 1544 |  9.20 |   7.40 |   0.74 | ridge              |            7.26 |      463.00 |                   8.03 |
| meteofrance_seamless                                                                                                                                                                   | 1544 |  9.11 |   1.08 |   0.66 | raw                |            9.41 |      463.00 |                   9.83 |
| best_match                                                                                                                                                                             | 1544 |  8.24 |  -2.36 |   0.53 | raw                |            9.63 |      463.00 |                  10.76 |
| gfs_seamless                                                                                                                                                                           | 1544 |  8.24 |  -2.36 |   0.53 | raw                |            9.63 |      463.00 |                  10.76 |
| gfs_hrrr                                                                                                                                                                               | 1544 |  8.24 |  -2.36 |   0.53 | raw                |            9.63 |      463.00 |                  10.76 |
| ukmo_seamless                                                                                                                                                                          | 1544 | 12.13 |   2.88 |   0.57 | raw                |            9.90 |      463.00 |                  10.42 |

### precip_in

| candidate                                                                                                                                                                              |    n |   mae |   bias |   corr |   corrected_method |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|-------------------:|----------------:|------------:|-----------------------:|
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                  | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| ukmo_seamless                                                                                                                                                                          | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+gfs_hrrr+ncep_nbm_conus                                                                                                                                             | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_aifs025_single=0.03+gem_seamless=0.118+gfs_hrrr=0.056+gfs_seamless=0.056+icon_seamless=0.179+jma_seamless=0.045+meteofrance_seamless=0.14+ncep_nbm_conus=0.396             | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                       | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                             | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                          | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_aifs025_single=0.056+gem_seamless=0.109+gfs_hrrr=0.057+gfs_seamless=0.057+icon_seamless=0.134+jma_seamless=0.052+meteofrance_seamless=0.125+ncep_nbm_conus=0.428           | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                        | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gfs_hrrr                                                                                                                                                                               | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| best_match                                                                                                                                                                             | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gfs_seamless                                                                                                                                                                           | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_ifs025=0.1+gem_seamless=0.135+gfs_hrrr=0.025+gfs_seamless=0.025+icon_seamless=0.067+knmi_seamless=0.056+meteofrance_seamless=0.08+metno_seamless=0.056+ukmo_seamless=0.025 | 3761 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                  | 3761 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                            | 3761 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                            | 3761 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                          | 3761 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                      | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                        | 3761 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_ifs025=0.06+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.16+jma_seamless=0.001+knmi_seamless=0.043+metno_seamless=0.043                                               | 3761 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_ifs025=0.061+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.156+jma_seamless=0.001+knmi_seamless=0.046+metno_seamless=0.046                                             | 3761 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                     | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gem_seamless                                                                                                                                                                           | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_aifs025_single=0.285+ecmwf_ifs025=0.24+gfs_hrrr=0.149+gfs_seamless=0.149+icon_seamless=0.143                                                                               | 3761 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| icon_seamless                                                                                                                                                                          | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| meteofrance_seamless                                                                                                                                                                   | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| ncep_nbm_conus                                                                                                                                                                         | 3761 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_aifs025_single=0.323+ecmwf_ifs025=0.216+gfs_hrrr=0.143+gfs_seamless=0.143+icon_seamless=0.134                                                                              | 3761 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| jma_seamless                                                                                                                                                                           | 3761 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_aifs025_single=0.277+ecmwf_ifs025=0.429+gfs_hrrr=0.011+gfs_seamless=0.011+meteofrance_seamless=0.192+ncep_nbm_conus=0.138                                                  | 3761 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_aifs025_single=0.303+ecmwf_ifs025=0.425+meteofrance_seamless=0.186+ncep_nbm_conus=0.146                                                                                    | 3761 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| knmi_seamless                                                                                                                                                                          | 3761 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| ecmwf_ifs025                                                                                                                                                                           | 3761 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| ecmwf_aifs025_single                                                                                                                                                                   | 3761 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |

### pressure_abs_hpa

| candidate                                                                                                                                                                              |     n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                          | 10933 |  1.44 |  -0.70 |   0.98 | bias               |            0.82 |     3280.00 |                   0.43 |
| knmi_seamless                                                                                                                                                                          | 10933 |  1.37 |  -0.60 |   0.98 | bias               |            0.82 |     3280.00 |                   0.43 |
| ecmwf_ifs025                                                                                                                                                                           | 10933 |  1.31 |  -0.51 |   0.98 | bias               |            0.83 |     3280.00 |                   0.48 |
| stack:ecmwf_aifs025_single=0.303+ecmwf_ifs025=0.425+meteofrance_seamless=0.186+ncep_nbm_conus=0.146                                                                                    | 10933 |  1.28 |  -0.48 |   0.98 | bias               |            0.83 |     3280.00 |                   0.45 |
| stack:ecmwf_aifs025_single=0.277+ecmwf_ifs025=0.429+gfs_hrrr=0.011+gfs_seamless=0.011+meteofrance_seamless=0.192+ncep_nbm_conus=0.138                                                  | 10933 |  1.30 |  -0.50 |   0.98 | bias               |            0.83 |     3280.00 |                   0.45 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                  | 10933 |  1.46 |  -0.72 |   0.98 | bias               |            0.84 |     3280.00 |                   0.48 |
| stack:ecmwf_ifs025=0.1+gem_seamless=0.135+gfs_hrrr=0.025+gfs_seamless=0.025+icon_seamless=0.067+knmi_seamless=0.056+meteofrance_seamless=0.08+metno_seamless=0.056+ukmo_seamless=0.025 | 10933 |  1.32 |  -0.55 |   0.98 | bias               |            0.85 |     3280.00 |                   0.47 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                            | 10933 |  1.25 |  -0.47 |   0.98 | bias               |            0.86 |     3280.00 |                   0.46 |
| stack:ecmwf_ifs025=0.061+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.156+jma_seamless=0.001+knmi_seamless=0.046+metno_seamless=0.046                                             | 10933 |  1.35 |  -0.58 |   0.98 | bias               |            0.86 |     3280.00 |                   0.48 |
| stack:ecmwf_ifs025=0.06+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.16+jma_seamless=0.001+knmi_seamless=0.043+metno_seamless=0.043                                               | 10933 |  1.35 |  -0.58 |   0.98 | bias               |            0.86 |     3280.00 |                   0.48 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                            | 10933 |  1.47 |  -0.72 |   0.98 | bias               |            0.86 |     3280.00 |                   0.50 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                        | 10933 |  1.24 |  -0.44 |   0.98 | bias               |            0.86 |     3280.00 |                   0.45 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                       | 10933 |  1.53 |  -0.79 |   0.98 | bias               |            0.87 |     3280.00 |                   0.54 |
| ecmwf_aifs025_single                                                                                                                                                                   | 10933 |  1.33 |  -0.50 |   0.98 | bias               |            0.87 |     3280.00 |                   0.55 |
| stack:ecmwf_aifs025_single=0.056+gem_seamless=0.109+gfs_hrrr=0.057+gfs_seamless=0.057+icon_seamless=0.134+jma_seamless=0.052+meteofrance_seamless=0.125+ncep_nbm_conus=0.428           | 10933 |  1.36 |  -0.59 |   0.98 | bias               |            0.89 |     3280.00 |                   0.54 |
| stack:ecmwf_aifs025_single=0.03+gem_seamless=0.118+gfs_hrrr=0.056+gfs_seamless=0.056+icon_seamless=0.179+jma_seamless=0.045+meteofrance_seamless=0.14+ncep_nbm_conus=0.396             | 10933 |  1.34 |  -0.56 |   0.98 | bias               |            0.89 |     3280.00 |                   0.55 |
| jma_seamless                                                                                                                                                                           | 10933 |  1.42 |  -0.63 |   0.97 | bias               |            0.92 |     3280.00 |                   0.68 |
| meteofrance_seamless                                                                                                                                                                   | 10933 |  1.23 |  -0.35 |   0.98 | bias               |            0.94 |     3280.00 |                   0.60 |
| stack:ecmwf_aifs025_single=0.323+ecmwf_ifs025=0.216+gfs_hrrr=0.143+gfs_seamless=0.143+icon_seamless=0.134                                                                              | 10933 |  1.51 |  -0.76 |   0.98 | ridge              |            0.96 |     3280.00 |                   0.70 |
| stack:ecmwf_aifs025_single=0.285+ecmwf_ifs025=0.24+gfs_hrrr=0.149+gfs_seamless=0.149+icon_seamless=0.143                                                                               | 10933 |  1.51 |  -0.76 |   0.98 | ridge              |            0.96 |     3280.00 |                   0.70 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                        | 10933 |  1.18 |  -0.33 |   0.98 | bias               |            0.96 |     3280.00 |                   0.55 |
| icon_seamless                                                                                                                                                                          | 10933 |  1.23 |  -0.38 |   0.98 | bias               |            0.96 |     3280.00 |                   0.58 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                     | 10933 |  1.23 |  -0.38 |   0.98 | bias               |            0.96 |     3280.00 |                   0.58 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                      | 10933 |  1.17 |  -0.29 |   0.98 | bias               |            0.99 |     3280.00 |                   0.60 |
| gem_seamless                                                                                                                                                                           | 10933 |  1.17 |  -0.29 |   0.98 | bias               |            0.99 |     3280.00 |                   0.60 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                | 10933 |  1.72 |  -1.00 |   0.98 | ridge              |            1.02 |     3280.00 |                   0.79 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                  | 10933 |  1.79 |  -1.07 |   0.98 | ridge              |            1.07 |     3280.00 |                   0.91 |
| ukmo_seamless                                                                                                                                                                          | 10933 |  1.90 |  -1.20 |   0.98 | ridge              |            1.08 |     3280.00 |                   0.94 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                             | 10933 |  2.12 |  -1.40 |   0.97 | ridge              |            1.23 |     3280.00 |                   1.13 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                          | 10933 |  2.12 |  -1.40 |   0.97 | ridge              |            1.23 |     3280.00 |                   1.13 |
| gfs_hrrr                                                                                                                                                                               | 10933 |  2.12 |  -1.40 |   0.97 | ridge              |            1.23 |     3280.00 |                   1.13 |
| best_match                                                                                                                                                                             | 10933 |  2.12 |  -1.40 |   0.97 | ridge              |            1.23 |     3280.00 |                   1.13 |
| gfs_seamless                                                                                                                                                                           | 10933 |  2.12 |  -1.40 |   0.97 | ridge              |            1.23 |     3280.00 |                   1.13 |
| blend:gem_seamless+gfs_hrrr+ncep_nbm_conus                                                                                                                                             | 10933 |  1.59 |  -0.84 |   0.98 | raw                |            1.53 |     3280.00 |                   1.12 |

### temp_f

| candidate                                                                                                                                                                              |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| stack:ecmwf_aifs025_single=0.277+ecmwf_ifs025=0.429+gfs_hrrr=0.011+gfs_seamless=0.011+meteofrance_seamless=0.192+ncep_nbm_conus=0.138                                                  | 1544 |  2.68 |  -2.17 |   0.97 | ridge              |            2.00 |      463.00 |                   2.10 |
| stack:ecmwf_aifs025_single=0.303+ecmwf_ifs025=0.425+meteofrance_seamless=0.186+ncep_nbm_conus=0.146                                                                                    | 1544 |  2.70 |  -2.19 |   0.97 | ridge              |            2.00 |      463.00 |                   2.11 |
| stack:ecmwf_aifs025_single=0.056+gem_seamless=0.109+gfs_hrrr=0.057+gfs_seamless=0.057+icon_seamless=0.134+jma_seamless=0.052+meteofrance_seamless=0.125+ncep_nbm_conus=0.428           | 1544 |  3.10 |  -2.65 |   0.97 | ridge              |            2.05 |      463.00 |                   2.21 |
| stack:ecmwf_aifs025_single=0.03+gem_seamless=0.118+gfs_hrrr=0.056+gfs_seamless=0.056+icon_seamless=0.179+jma_seamless=0.045+meteofrance_seamless=0.14+ncep_nbm_conus=0.396             | 1544 |  3.09 |  -2.61 |   0.97 | ridge              |            2.07 |      463.00 |                   2.24 |
| blend:gem_seamless+gfs_hrrr+ncep_nbm_conus                                                                                                                                             | 1544 |  3.34 |  -2.92 |   0.97 | ridge              |            2.15 |      463.00 |                   2.26 |
| icon_seamless                                                                                                                                                                          | 1544 |  3.63 |  -3.04 |   0.97 | raw                |            2.15 |      463.00 |                   2.08 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                          | 1544 |  3.32 |  -2.97 |   0.97 | ridge              |            2.18 |      463.00 |                   2.34 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                        | 1544 |  3.34 |  -2.90 |   0.97 | ridge              |            2.19 |      463.00 |                   2.28 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                            | 1544 |  3.27 |  -2.87 |   0.97 | ridge              |            2.20 |      463.00 |                   2.32 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                            | 1544 |  3.33 |  -2.92 |   0.97 | ridge              |            2.21 |      463.00 |                   2.35 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                      | 1544 |  3.45 |  -2.95 |   0.97 | ridge              |            2.26 |      463.00 |                   2.34 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                        | 1544 |  3.43 |  -2.98 |   0.97 | ridge              |            2.28 |      463.00 |                   2.42 |
| ncep_nbm_conus                                                                                                                                                                         | 1544 |  3.59 |  -3.09 |   0.97 | ridge              |            2.28 |      463.00 |                   2.48 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                     | 1544 |  3.47 |  -3.07 |   0.97 | raw                |            2.34 |      463.00 |                   2.21 |
| ecmwf_ifs025                                                                                                                                                                           | 1544 |  2.87 |  -2.30 |   0.96 | ridge              |            2.35 |      463.00 |                   2.49 |
| stack:ecmwf_ifs025=0.06+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.16+jma_seamless=0.001+knmi_seamless=0.043+metno_seamless=0.043                                               | 1544 |  3.24 |  -2.83 |   0.97 | raw                |            2.42 |      463.00 |                   2.36 |
| meteofrance_seamless                                                                                                                                                                   | 1544 |  2.54 |  -0.22 |   0.96 | raw                |            2.42 |      463.00 |                   2.58 |
| ecmwf_aifs025_single                                                                                                                                                                   | 1544 |  3.18 |  -2.80 |   0.96 | ridge              |            2.43 |      463.00 |                   2.52 |
| stack:ecmwf_ifs025=0.061+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.156+jma_seamless=0.001+knmi_seamless=0.046+metno_seamless=0.046                                             | 1544 |  3.23 |  -2.82 |   0.97 | raw                |            2.44 |      463.00 |                   2.39 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                  | 1544 |  3.05 |  -2.61 |   0.97 | raw                |            2.45 |      463.00 |                   2.37 |
| stack:ecmwf_ifs025=0.1+gem_seamless=0.135+gfs_hrrr=0.025+gfs_seamless=0.025+icon_seamless=0.067+knmi_seamless=0.056+meteofrance_seamless=0.08+metno_seamless=0.056+ukmo_seamless=0.025 | 1544 |  2.97 |  -2.41 |   0.97 | raw                |            2.47 |      463.00 |                   2.34 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                          | 1544 |  3.43 |  -3.02 |   0.96 | ridge              |            2.48 |      463.00 |                   2.58 |
| jma_seamless                                                                                                                                                                           | 1544 |  3.80 |  -2.88 |   0.95 | raw                |            2.64 |      463.00 |                   2.63 |
| stack:ecmwf_aifs025_single=0.285+ecmwf_ifs025=0.24+gfs_hrrr=0.149+gfs_seamless=0.149+icon_seamless=0.143                                                                               | 1544 |  3.04 |  -2.73 |   0.97 | raw                |            2.65 |      463.00 |                   2.59 |
| stack:ecmwf_aifs025_single=0.323+ecmwf_ifs025=0.216+gfs_hrrr=0.143+gfs_seamless=0.143+icon_seamless=0.134                                                                              | 1544 |  3.05 |  -2.74 |   0.97 | raw                |            2.67 |      463.00 |                   2.61 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                       | 1544 |  3.65 |  -3.18 |   0.96 | raw                |            2.69 |      463.00 |                   2.67 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                  | 1544 |  3.43 |  -3.00 |   0.97 | raw                |            2.82 |      463.00 |                   2.74 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                             | 1544 |  3.30 |  -2.94 |   0.97 | raw                |            2.83 |      463.00 |                   2.76 |
| knmi_seamless                                                                                                                                                                          | 1544 |  3.45 |  -2.79 |   0.94 | ridge              |            2.90 |      463.00 |                   3.06 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                | 1544 |  3.25 |  -2.88 |   0.96 | raw                |            2.91 |      463.00 |                   2.87 |
| best_match                                                                                                                                                                             | 1544 |  3.47 |  -2.86 |   0.96 | raw                |            3.02 |      463.00 |                   3.02 |
| gfs_hrrr                                                                                                                                                                               | 1544 |  3.47 |  -2.86 |   0.96 | raw                |            3.02 |      463.00 |                   3.02 |
| gfs_seamless                                                                                                                                                                           | 1544 |  3.47 |  -2.86 |   0.96 | raw                |            3.02 |      463.00 |                   3.02 |
| gem_seamless                                                                                                                                                                           | 1544 |  3.69 |  -2.81 |   0.95 | raw                |            3.30 |      463.00 |                   3.14 |
| ukmo_seamless                                                                                                                                                                          | 1544 |  4.57 |  -3.41 |   0.88 | raw                |            4.07 |      463.00 |                   4.35 |

### wind_mph

| candidate                                                                                                                                                                              |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| stack:ecmwf_aifs025_single=0.277+ecmwf_ifs025=0.429+gfs_hrrr=0.011+gfs_seamless=0.011+meteofrance_seamless=0.192+ncep_nbm_conus=0.138                                                  | 3348 |  2.86 |   2.80 |   0.76 | ridge              |            0.99 |     1005.00 |                   1.39 |
| stack:ecmwf_aifs025_single=0.303+ecmwf_ifs025=0.425+meteofrance_seamless=0.186+ncep_nbm_conus=0.146                                                                                    | 3348 |  2.87 |   2.81 |   0.76 | ridge              |            0.99 |     1005.00 |                   1.39 |
| ecmwf_ifs025                                                                                                                                                                           | 3348 |  3.47 |   3.41 |   0.75 | ridge              |            1.00 |     1005.00 |                   1.35 |
| stack:ecmwf_ifs025=0.061+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.156+jma_seamless=0.001+knmi_seamless=0.046+metno_seamless=0.046                                             | 3348 |  2.88 |   2.81 |   0.70 | ridge              |            1.00 |     1005.00 |                   1.43 |
| stack:ecmwf_ifs025=0.06+gfs_hrrr=0.021+gfs_seamless=0.021+icon_seamless=0.16+jma_seamless=0.001+knmi_seamless=0.043+metno_seamless=0.043                                               | 3348 |  2.87 |   2.80 |   0.70 | ridge              |            1.00 |     1005.00 |                   1.43 |
| stack:ecmwf_aifs025_single=0.285+ecmwf_ifs025=0.24+gfs_hrrr=0.149+gfs_seamless=0.149+icon_seamless=0.143                                                                               | 3348 |  3.10 |   3.06 |   0.73 | ridge              |            1.00 |     1005.00 |                   1.47 |
| stack:ecmwf_aifs025_single=0.323+ecmwf_ifs025=0.216+gfs_hrrr=0.143+gfs_seamless=0.143+icon_seamless=0.134                                                                              | 3348 |  3.10 |   3.06 |   0.73 | ridge              |            1.01 |     1005.00 |                   1.47 |
| stack:ecmwf_ifs025=0.1+gem_seamless=0.135+gfs_hrrr=0.025+gfs_seamless=0.025+icon_seamless=0.067+knmi_seamless=0.056+meteofrance_seamless=0.08+metno_seamless=0.056+ukmo_seamless=0.025 | 3348 |  2.58 |   2.50 |   0.72 | ridge              |            1.01 |     1005.00 |                   1.43 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                  | 3348 |  2.67 |   2.61 |   0.70 | ridge              |            1.02 |     1005.00 |                   1.48 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                            | 3348 |  2.83 |   2.75 |   0.68 | ridge              |            1.04 |     1005.00 |                   1.50 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                | 3348 |  3.03 |   2.96 |   0.66 | ridge              |            1.04 |     1005.00 |                   1.53 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                            | 3348 |  2.51 |   2.42 |   0.68 | ridge              |            1.05 |     1005.00 |                   1.50 |
| knmi_seamless                                                                                                                                                                          | 3348 |  3.12 |   3.01 |   0.68 | ridge              |            1.05 |     1005.00 |                   1.46 |
| stack:ecmwf_aifs025_single=0.03+gem_seamless=0.118+gfs_hrrr=0.056+gfs_seamless=0.056+icon_seamless=0.179+jma_seamless=0.045+meteofrance_seamless=0.14+ncep_nbm_conus=0.396             | 3348 |  2.44 |   2.35 |   0.68 | ridge              |            1.05 |     1005.00 |                   1.50 |
| stack:ecmwf_aifs025_single=0.056+gem_seamless=0.109+gfs_hrrr=0.057+gfs_seamless=0.057+icon_seamless=0.134+jma_seamless=0.052+meteofrance_seamless=0.125+ncep_nbm_conus=0.428           | 3348 |  2.48 |   2.39 |   0.68 | ridge              |            1.05 |     1005.00 |                   1.51 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                        | 3348 |  2.66 |   2.55 |   0.68 | ridge              |            1.05 |     1005.00 |                   1.50 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                          | 3348 |  2.76 |   2.67 |   0.66 | ridge              |            1.06 |     1005.00 |                   1.50 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                     | 3348 |  2.60 |   2.50 |   0.66 | ridge              |            1.06 |     1005.00 |                   1.52 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                        | 3348 |  2.47 |   2.35 |   0.65 | ridge              |            1.08 |     1005.00 |                   1.54 |
| ecmwf_aifs025_single                                                                                                                                                                   | 3348 |  3.16 |   3.06 |   0.72 | ridge              |            1.08 |     1005.00 |                   1.56 |
| ncep_nbm_conus                                                                                                                                                                         | 3348 |  2.78 |   2.59 |   0.65 | ridge              |            1.09 |     1005.00 |                   1.56 |
| meteofrance_seamless                                                                                                                                                                   | 3348 |  1.57 |   1.18 |   0.66 | ridge              |            1.09 |     1005.00 |                   1.43 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                      | 3348 |  2.48 |   2.32 |   0.65 | ridge              |            1.09 |     1005.00 |                   1.57 |
| icon_seamless                                                                                                                                                                          | 3348 |  2.55 |   2.40 |   0.62 | ridge              |            1.09 |     1005.00 |                   1.55 |
| blend:gem_seamless+gfs_hrrr+ncep_nbm_conus                                                                                                                                             | 3348 |  2.69 |   2.58 |   0.63 | ridge              |            1.09 |     1005.00 |                   1.60 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                          | 3348 |  2.94 |   2.85 |   0.62 | ridge              |            1.09 |     1005.00 |                   1.61 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                       | 3348 |  2.57 |   2.45 |   0.61 | ridge              |            1.11 |     1005.00 |                   1.59 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                             | 3348 |  3.03 |   2.93 |   0.60 | ridge              |            1.12 |     1005.00 |                   1.65 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                  | 3348 |  2.76 |   2.64 |   0.59 | ridge              |            1.12 |     1005.00 |                   1.65 |
| jma_seamless                                                                                                                                                                           | 3348 |  2.20 |   2.04 |   0.65 | ridge              |            1.13 |     1005.00 |                   1.65 |
| gem_seamless                                                                                                                                                                           | 3348 |  2.31 |   2.05 |   0.58 | ridge              |            1.18 |     1005.00 |                   1.67 |
| best_match                                                                                                                                                                             | 3348 |  3.25 |   3.10 |   0.50 | ridge              |            1.19 |     1005.00 |                   1.77 |
| gfs_seamless                                                                                                                                                                           | 3348 |  3.25 |   3.10 |   0.50 | ridge              |            1.19 |     1005.00 |                   1.77 |
| gfs_hrrr                                                                                                                                                                               | 3348 |  3.25 |   3.10 |   0.50 | ridge              |            1.19 |     1005.00 |                   1.77 |
| ukmo_seamless                                                                                                                                                                          | 3348 |  2.69 |   2.34 |   0.46 | ridge              |            1.25 |     1005.00 |                   1.79 |

## Regional skill — KHIE, Whitefield NH, every season

Ranks models with 13k hours and two winters; the site record above decides. KHIE is 16 km east and is not this hollow: over the hours both stations recorded, temperature correlates 0.88 and dew point 0.92, but wind only 0.57.

### dewpoint_f

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14904 |  1.98 |   0.73 |   2.64 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14904 |  2.01 |   0.36 |   2.65 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14904 |  2.03 |   0.58 |   2.74 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14904 |  2.05 |   0.80 |   2.69 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14904 |  2.08 |   0.86 |   2.74 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14904 |  2.09 |   0.23 |   2.79 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14904 |  2.11 |   0.90 |   2.90 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14904 |  2.12 |   0.41 |   2.75 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14904 |  2.17 |   1.18 |   2.97 |
| ncep_nbm_conus                                                                | 14767 |  2.21 |   0.18 |   2.88 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14904 |  2.26 |   0.49 |   2.95 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14904 |  2.28 |   1.21 |   3.15 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14904 |  2.35 |   1.51 |   3.22 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14904 |  2.37 |   1.57 |   3.04 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14904 |  2.47 |   1.67 |   3.38 |
| gem_seamless                                                                  | 14904 |  2.53 |   0.27 |   3.44 |
| knmi_seamless                                                                 | 14904 |  2.54 |   1.28 |   3.41 |
| metno_seamless                                                                | 14904 |  2.54 |   1.28 |   3.41 |
| best_match                                                                    | 14904 |  2.77 |   0.64 |   3.59 |
| gfs_seamless                                                                  | 14904 |  2.77 |   0.64 |   3.59 |
| gfs_hrrr                                                                      | 14904 |  2.77 |   0.64 |   3.59 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14904 |  2.81 |   2.18 |   3.65 |
| icon_seamless                                                                 | 14904 |  3.06 |   2.23 |   4.17 |
| ecmwf_ifs025                                                                  | 14904 |  3.31 |   2.73 |   4.25 |
| jma_seamless                                                                  | 14904 |  3.31 |   1.96 |   4.41 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14904 |  3.57 |   3.14 |   4.52 |
| ukmo_seamless                                                                 | 14904 |  3.65 |   2.57 |   4.82 |
| ecmwf_aifs025_single                                                          | 14904 |  3.95 |   3.55 |   4.95 |
| meteofrance_seamless                                                          | 14904 |  7.26 |   7.04 |   8.35 |

### gust_mph

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| gem_seamless                                                                  | 14789 |  4.61 |   3.02 |   6.61 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14789 |  4.78 |   3.45 |   6.26 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14789 |  5.28 |   4.29 |   6.68 |
| ncep_nbm_conus                                                                | 14655 |  5.32 |   3.89 |   6.76 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14789 |  5.82 |   4.89 |   7.15 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14789 |  5.89 |   5.10 |   7.26 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14789 |  5.90 |   4.92 |   7.38 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14789 |  6.00 |   5.13 |   7.33 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14789 |  6.15 |   5.27 |   7.77 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14789 |  6.53 |   5.78 |   7.81 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14789 |  6.61 |   5.96 |   7.91 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14789 |  6.66 |   5.83 |   7.98 |
| best_match                                                                    | 14789 |  6.75 |   5.96 |   8.74 |
| gfs_hrrr                                                                      | 14789 |  6.75 |   5.96 |   8.74 |
| gfs_seamless                                                                  | 14789 |  6.75 |   5.96 |   8.74 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14789 |  6.88 |   6.10 |   8.13 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14789 |  7.11 |   6.55 |   8.49 |
| ukmo_seamless                                                                 | 14789 |  7.49 |   6.65 |   8.91 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14789 |  7.57 |   7.18 |   9.06 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14789 |  7.66 |   7.05 |   8.89 |
| icon_seamless                                                                 | 14789 |  8.32 |   7.74 |   9.80 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14789 |  8.74 |   8.40 |  10.19 |
| metno_seamless                                                                | 14789 |  8.93 |   8.47 |  10.35 |
| knmi_seamless                                                                 | 14789 |  8.93 |   8.47 |  10.35 |
| meteofrance_seamless                                                          | 14789 | 10.20 |   9.77 |  12.14 |
| ecmwf_ifs025                                                                  | 14789 | 13.86 |  13.78 |  15.57 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14789 | 13.86 |  13.78 |  15.57 |

### humidity_pct

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14904 |  7.13 |  -0.23 |   9.22 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14904 |  7.41 |  -0.92 |   9.65 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14904 |  7.63 |  -1.64 |   9.89 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14904 |  7.67 |  -2.05 |  10.11 |
| ncep_nbm_conus                                                                | 14767 |  7.72 |  -1.03 |  10.19 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14904 |  8.30 |  -2.99 |  10.93 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14904 |  8.38 |  -2.61 |  10.99 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14904 |  8.52 |  -2.85 |  11.10 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14904 |  8.68 |  -2.78 |  11.18 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14904 |  8.75 |  -2.30 |  11.10 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14904 |  8.75 |  -2.96 |  11.49 |
| icon_seamless                                                                 | 14904 |  8.78 |  -3.06 |  11.77 |
| ukmo_seamless                                                                 | 14904 |  8.88 |   3.35 |  11.87 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14904 |  8.91 |  -2.77 |  11.36 |
| metno_seamless                                                                | 14904 |  8.94 |  -1.95 |  11.81 |
| knmi_seamless                                                                 | 14904 |  8.94 |  -1.95 |  11.81 |
| jma_seamless                                                                  | 14904 |  8.98 |   2.68 |  11.75 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14904 |  9.14 |  -3.46 |  11.81 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14904 |  9.72 |  -1.91 |  12.71 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14904 |  9.74 |  -3.34 |  12.40 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14904 |  9.79 |  -2.94 |  12.59 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14904 |  9.89 |  -0.44 |  12.74 |
| ecmwf_aifs025_single                                                          | 14904 |  9.91 |  -1.34 |  12.83 |
| ecmwf_ifs025                                                                  | 14904 | 10.34 |   0.46 |  13.25 |
| gem_seamless                                                                  | 14904 | 11.07 |  -4.84 |  15.10 |
| best_match                                                                    | 14904 | 11.89 |  -4.49 |  15.13 |
| gfs_hrrr                                                                      | 14904 | 11.89 |  -4.49 |  15.13 |
| gfs_seamless                                                                  | 14904 | 11.89 |  -4.49 |  15.13 |
| meteofrance_seamless                                                          | 14904 | 11.89 |   2.22 |  14.90 |

### temp_f

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14904 |  3.07 |   1.10 |   4.03 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14904 |  3.07 |   1.53 |   4.14 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14904 |  3.09 |   1.34 |   4.12 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14904 |  3.13 |   1.55 |   4.27 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14904 |  3.14 |   1.38 |   4.24 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14904 |  3.17 |   1.41 |   4.27 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14904 |  3.21 |   1.37 |   4.35 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14904 |  3.22 |   1.60 |   4.38 |
| ncep_nbm_conus                                                                | 14767 |  3.29 |   0.36 |   4.14 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14904 |  3.30 |   1.15 |   4.41 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14904 |  3.31 |   1.66 |   4.45 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14904 |  3.35 |   1.84 |   4.59 |
| best_match                                                                    | 14904 |  3.36 |   1.84 |   4.48 |
| gfs_hrrr                                                                      | 14904 |  3.36 |   1.84 |   4.48 |
| gfs_seamless                                                                  | 14904 |  3.36 |   1.84 |   4.48 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14904 |  3.37 |   1.79 |   4.50 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14904 |  3.39 |   1.55 |   4.49 |
| knmi_seamless                                                                 | 14904 |  3.42 |   1.81 |   4.69 |
| metno_seamless                                                                | 14904 |  3.42 |   1.81 |   4.69 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14904 |  3.51 |   2.36 |   4.93 |
| jma_seamless                                                                  | 14904 |  3.62 |   0.69 |   4.83 |
| gem_seamless                                                                  | 14904 |  3.73 |   1.93 |   5.35 |
| ukmo_seamless                                                                 | 14904 |  3.82 |   1.09 |   5.01 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14904 |  3.92 |   2.71 |   5.65 |
| ecmwf_ifs025                                                                  | 14904 |  4.09 |   2.38 |   5.74 |
| icon_seamless                                                                 | 14904 |  4.12 |   3.21 |   5.72 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14904 |  4.31 |   3.11 |   6.10 |
| ecmwf_aifs025_single                                                          | 14904 |  4.76 |   3.84 |   6.65 |
| meteofrance_seamless                                                          | 14904 |  6.44 |   6.09 |   8.31 |

### wind_mph

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| ncep_nbm_conus                                                                | 14655 |  2.11 |   0.10 |   3.18 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14789 |  2.28 |   0.19 |   3.01 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14789 |  2.31 |   0.54 |   2.99 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14789 |  2.35 |   0.70 |   3.00 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14789 |  2.36 |   0.45 |   2.98 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14789 |  2.38 |   0.56 |   2.96 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14789 |  2.39 |   0.63 |   3.03 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14789 |  2.44 |   0.63 |   3.02 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14789 |  2.45 |   0.67 |   3.05 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14789 |  2.48 |   0.90 |   3.09 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14789 |  2.48 |   0.94 |   3.05 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14789 |  2.50 |   0.78 |   3.04 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14789 |  2.53 |   1.01 |   3.11 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14789 |  2.54 |   1.14 |   3.10 |
| icon_seamless                                                                 | 14789 |  2.62 |   0.97 |   3.20 |
| gem_seamless                                                                  | 14789 |  2.63 |   0.27 |   3.32 |
| jma_seamless                                                                  | 14789 |  2.66 |   0.32 |   3.31 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14789 |  2.72 |   1.44 |   3.26 |
| metno_seamless                                                                | 14789 |  2.79 |   1.51 |   3.45 |
| knmi_seamless                                                                 | 14789 |  2.79 |   1.51 |   3.45 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14789 |  2.80 |   1.53 |   3.42 |
| gfs_seamless                                                                  | 14789 |  2.82 |   1.29 |   3.47 |
| gfs_hrrr                                                                      | 14789 |  2.82 |   1.29 |   3.47 |
| best_match                                                                    | 14789 |  2.82 |   1.29 |   3.47 |
| ukmo_seamless                                                                 | 14789 |  2.86 |   0.94 |   3.50 |
| ecmwf_aifs025_single                                                          | 14789 |  2.95 |   1.67 |   3.66 |
| meteofrance_seamless                                                          | 14789 |  3.06 |  -0.59 |   3.90 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14789 |  3.12 |   2.16 |   3.85 |
| ecmwf_ifs025                                                                  | 14789 |  3.40 |   2.65 |   4.20 |

## Regional MAE by season (temperature)

| candidate                                                                     |   fall |   spring |   summer |   winter |
|:------------------------------------------------------------------------------|-------:|---------:|---------:|---------:|
| best_match                                                                    |   3.52 |     3.05 |     3.51 |     3.28 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       |   4.70 |     3.67 |     4.34 |     4.47 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          |   4.29 |     3.34 |     3.95 |     4.08 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    |   3.81 |     3.02 |     3.61 |     3.52 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         |   3.41 |     2.85 |     3.28 |     3.05 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   |   3.42 |     2.72 |     3.21 |     3.07 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                |   3.38 |     2.87 |     3.16 |     3.07 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   |   3.45 |     3.02 |     3.11 |     3.28 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               |   3.59 |     3.04 |     3.25 |     3.53 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              |   3.55 |     2.85 |     3.19 |     3.21 |
| blend:gem_seamless+ncep_nbm_conus                                             |   3.64 |     3.04 |     3.17 |     3.31 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       |   3.32 |     2.70 |     3.23 |     2.93 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    |   3.25 |     2.88 |     3.22 |     2.94 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 |   3.27 |     2.87 |     3.14 |     2.90 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless |   3.58 |     2.93 |     3.36 |     3.34 |
| blend:icon_seamless+ncep_nbm_conus                                            |   3.57 |     3.17 |     3.21 |     3.58 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              |   3.62 |     3.15 |     3.33 |     3.46 |
| ecmwf_aifs025_single                                                          |   5.11 |     4.07 |     4.94 |     4.84 |
| ecmwf_ifs025                                                                  |   4.53 |     3.54 |     3.96 |     4.33 |
| gem_seamless                                                                  |   3.97 |     3.44 |     3.64 |     3.89 |
| gfs_hrrr                                                                      |   3.52 |     3.05 |     3.51 |     3.28 |
| gfs_seamless                                                                  |   3.52 |     3.05 |     3.51 |     3.28 |
| icon_seamless                                                                 |   4.18 |     3.90 |     3.85 |     4.72 |
| jma_seamless                                                                  |   3.52 |     3.92 |     3.28 |     3.93 |
| knmi_seamless                                                                 |   3.72 |     2.88 |     3.55 |     3.46 |
| meteofrance_seamless                                                          |   7.01 |     5.21 |     6.08 |     7.67 |
| metno_seamless                                                                |   3.72 |     2.88 |     3.55 |     3.46 |
| ncep_nbm_conus                                                                |   3.68 |     3.12 |     3.09 |     3.23 |
| ukmo_seamless                                                                 |   4.14 |     3.46 |     3.92 |     3.64 |

## MAE by lead time, days 1-7 (previous-runs, site)

### gust_mph

| model                |    1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|-----:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           | 6.88 |   4.19 |   4.66 |   5.16 |   5.60 |   6.00 |   5.89 |
| gem_seamless         | 4.39 |   4.09 |   4.34 |   4.52 |   4.91 |   5.42 |   5.70 |
| gfs_hrrr             | 6.88 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 6.88 |   4.19 |   4.66 |   5.16 |   5.60 |   6.00 |   5.89 |
| icon_seamless        | 4.99 |   5.18 |   5.42 |   5.63 |   6.14 |   6.77 | nan    |
| meteofrance_seamless | 5.31 |   5.36 |   5.59 | nan    | nan    | nan    | nan    |
| ncep_nbm_conus       | 3.48 |   3.63 |   3.82 |   3.95 |   4.09 |   4.18 |   4.10 |
| ukmo_seamless        | 4.92 |   5.14 |   5.42 |   5.39 |   5.28 |   5.95 | nan    |

### humidity_pct

| model                |     1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|------:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           |  8.60 |  10.17 |  10.48 |  11.03 |  11.73 |  13.59 |  14.16 |
| ecmwf_aifs025_single |  6.22 |   6.83 |   7.61 |   8.10 |   8.38 |   9.30 |  10.47 |
| ecmwf_ifs025         |  8.45 |   9.11 |   9.74 |  10.16 |  10.80 |  12.11 |  12.98 |
| gem_seamless         |  8.59 |  10.29 |   9.78 |   9.80 |  10.70 |  10.73 |  12.60 |
| gfs_hrrr             |  8.60 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         |  8.60 |  10.17 |  10.48 |  11.03 |  11.73 |  13.59 |  14.16 |
| icon_seamless        |  8.52 |   9.32 |   9.33 |  10.50 |  10.44 |  11.47 | nan    |
| jma_seamless         | 11.89 |  11.88 |  12.40 |  12.89 |  13.39 |  14.37 |  13.73 |
| knmi_seamless        |  8.55 |   9.07 |   9.80 |  10.42 |  11.14 |  12.74 |  13.24 |
| meteofrance_seamless |  9.67 |  10.15 |  10.99 | nan    | nan    | nan    | nan    |
| metno_seamless       |  8.55 |   9.07 |   9.80 |  10.42 |  11.14 |  12.74 |  13.24 |
| ncep_nbm_conus       |  9.77 |  10.06 |  10.90 |  11.01 |  11.67 |  12.55 |  13.13 |
| ukmo_seamless        | 12.96 |  13.62 |  14.21 |  15.01 |  15.50 |  16.48 | nan    |

### temp_f

| model                |    1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|-----:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           | 3.13 |   3.85 |   4.07 |   4.38 |   4.74 |   5.38 |   6.22 |
| ecmwf_aifs025_single | 2.80 |   2.85 |   3.05 |   3.34 |   3.60 |   4.15 |   4.61 |
| ecmwf_ifs025         | 3.16 |   3.37 |   3.49 |   3.67 |   4.28 |   4.95 |   5.27 |
| gem_seamless         | 3.97 |   5.42 |   3.63 |   4.25 |   4.51 |   5.04 |   6.34 |
| gfs_hrrr             | 3.13 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 3.13 |   3.85 |   4.07 |   4.38 |   4.74 |   5.38 |   6.22 |
| icon_seamless        | 3.79 |   4.05 |   4.02 |   4.25 |   4.63 |   5.73 | nan    |
| jma_seamless         | 4.19 |   4.41 |   4.64 |   5.04 |   5.25 |   6.07 |   6.84 |
| knmi_seamless        | 3.65 |   3.81 |   3.90 |   4.12 |   4.71 |   5.41 |   5.54 |
| meteofrance_seamless | 2.86 |   3.16 |   3.37 | nan    | nan    | nan    | nan    |
| metno_seamless       | 3.65 |   3.81 |   3.90 |   4.12 |   4.71 |   5.41 |   5.54 |
| ncep_nbm_conus       | 3.73 |   3.79 |   4.06 |   4.30 |   4.71 |   5.22 |   5.86 |
| ukmo_seamless        | 4.54 |   4.58 |   4.52 |   4.84 |   5.27 |   5.39 | nan    |

### wind_mph

| model                |    1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|-----:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           | 3.96 |   2.45 |   2.48 |   2.73 |   2.83 |   2.77 |   2.65 |
| ecmwf_aifs025_single | 3.51 |   3.48 |   3.52 |   3.56 |   3.53 |   3.66 |   3.61 |
| ecmwf_ifs025         | 3.66 |   3.69 |   3.65 |   3.85 |   3.96 |   3.61 |   4.00 |
| gem_seamless         | 2.26 |   1.94 |   1.97 |   2.01 |   2.06 |   2.12 |   2.20 |
| gfs_hrrr             | 3.96 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 3.96 |   2.45 |   2.48 |   2.73 |   2.83 |   2.77 |   2.65 |
| icon_seamless        | 2.56 |   2.65 |   2.70 |   2.76 |   2.84 |   3.14 | nan    |
| jma_seamless         | 2.26 |   2.29 |   2.37 |   2.40 |   2.47 |   2.47 |   2.45 |
| knmi_seamless        | 3.27 |   3.28 |   3.28 |   3.46 |   3.65 |   3.30 |   3.62 |
| meteofrance_seamless | 1.54 |   1.55 |   1.60 | nan    | nan    | nan    | nan    |
| metno_seamless       | 3.27 |   3.28 |   3.28 |   3.46 |   3.65 |   3.30 |   3.62 |
| ncep_nbm_conus       | 2.91 |   3.02 |   3.10 |   3.06 |   2.90 |   2.82 |   2.53 |
| ukmo_seamless        | 2.97 |   3.09 |   3.14 |   3.10 |   2.98 |   3.26 | nan    |
