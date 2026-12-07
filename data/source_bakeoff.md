# Source bake-off — Bear Paw Lodge (44.3206, -71.7439)

Site actuals: Ecowitt hourly means, 2025-08-18 to 2026-12-07.
Day-0 = archived freshest-run forecasts (Open-Meteo Historical Forecast API).

## Source in use, per variable

| variable | source |
|---|---|
| dewpoint_f | blend of ecmwf_aifs025_single, ecmwf_ifs025, gem_seamless, gfs_hrrr, gfs_seamless, icon_seamless, jma_seamless, knmi_seamless, meteofrance_seamless, metno_seamless, ukmo_seamless |
| gust_mph | blend of knmi_seamless, metno_seamless, ncep_nbm_conus |
| humidity_pct | blend of ecmwf_aifs025_single, ecmwf_ifs025, gem_seamless, gfs_hrrr, gfs_seamless, icon_seamless, jma_seamless, knmi_seamless, meteofrance_seamless, metno_seamless, ukmo_seamless |
| precip_in | best_match |
| pressure_abs_hpa | blend of icon_seamless, knmi_seamless, metno_seamless, ncep_nbm_conus, ukmo_seamless |
| temp_f | blend of knmi_seamless, metno_seamless, ncep_nbm_conus |
| wind_mph | blend of gfs_hrrr, gfs_seamless, knmi_seamless, metno_seamless, ncep_nbm_conus |

The coming season is **winter**, and the Bear Paw station has not lived through enough of it to judge, so candidates the Whitefield record shows are clearly poor in winter are not eligible. This switches itself off per variable as the station accumulates its own winter hours.

| variable | winter hours on site | candidates ruled out |
|---|---|---|
| dewpoint_f | 164 | 14 |
| gust_mph | 164 | 22 |
| humidity_pct | 164 | 20 |
| temp_f | 164 | 8 |
| wind_mph | 164 | 12 |

## Site skill, shortlisted candidates (lower MAE = better)

### dewpoint_f

| candidate                                                                                                                                                             |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless | 1047 |  1.82 |  -1.24 |   0.98 | bias               |            1.44 |      314.00 |                   1.44 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                         | 1047 |  1.90 |  -1.00 |   0.98 | bias               |            1.47 |      314.00 |                   1.47 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                     | 1047 |  1.66 |  -0.84 |   0.98 | bias               |            1.53 |      314.00 |                   1.53 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                       | 1047 |  1.67 |  -1.09 |   0.98 | bias               |            1.55 |      314.00 |                   1.55 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                               | 1047 |  2.02 |  -1.48 |   0.98 | bias               |            1.58 |      314.00 |                   1.58 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                         | 1047 |  1.99 |  -1.46 |   0.98 | bias               |            1.58 |      314.00 |                   1.58 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                    | 1047 |  1.64 |  -0.88 |   0.98 | bias               |            1.65 |      314.00 |                   1.65 |
| stack:gfs_hrrr=0.01+gfs_seamless=0.01+knmi_seamless=0.208+metno_seamless=0.208+ncep_nbm_conus=0.64                                                                    | 1047 |  1.66 |  -0.46 |   0.97 | ridge              |            1.78 |      314.00 |                   1.78 |
| blend:knmi_seamless+ncep_nbm_conus                                                                                                                                    | 1047 |  1.73 |  -0.49 |   0.97 | ridge              |            1.81 |      314.00 |                   1.81 |
| stack:icon_seamless=0.271+jma_seamless=0.097+ncep_nbm_conus=0.018                                                                                                     | 1047 |  1.95 |  -1.10 |   0.97 | bias               |            1.83 |      314.00 |                   1.83 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                            | 1047 |  2.39 |  -1.90 |   0.98 | bias               |            1.84 |      314.00 |                   1.84 |
| stack:knmi_seamless=0.085+metno_seamless=0.085+ncep_nbm_conus=0.83                                                                                                    | 1047 |  1.60 |  -0.26 |   0.97 | ridge              |            1.86 |      314.00 |                   1.86 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                     | 1047 |  1.85 |  -0.61 |   0.97 | ridge              |            1.86 |      314.00 |                   1.86 |
| knmi_seamless                                                                                                                                                         | 1047 |  2.19 |  -0.84 |   0.97 | bias               |            1.94 |      314.00 |                   1.94 |
| metno_seamless                                                                                                                                                        | 1047 |  2.19 |  -0.84 |   0.97 | bias               |            1.94 |      314.00 |                   1.94 |
| ncep_nbm_conus                                                                                                                                                        | 1047 |  1.63 |  -0.14 |   0.97 | raw                |            1.99 |      314.00 |                   1.99 |
| gem_seamless                                                                                                                                                          | 1047 |  2.31 |  -1.53 |   0.97 | bias               |            2.07 |      314.00 |                   2.07 |
| icon_seamless                                                                                                                                                         | 1047 |  2.26 |  -1.61 |   0.97 | bias               |            2.31 |      314.00 |                   2.31 |
| meteofrance_seamless                                                                                                                                                  | 1047 |  2.37 |   0.67 |   0.97 | ridge              |            2.43 |      314.00 |                   2.43 |
| best_match                                                                                                                                                            | 1047 |  3.35 |  -2.77 |   0.96 | bias               |            2.65 |      314.00 |                   2.65 |
| gfs_hrrr                                                                                                                                                              | 1047 |  3.35 |  -2.77 |   0.96 | bias               |            2.65 |      314.00 |                   2.65 |
| gfs_seamless                                                                                                                                                          | 1047 |  3.35 |  -2.77 |   0.96 | bias               |            2.65 |      314.00 |                   2.65 |
| jma_seamless                                                                                                                                                          | 1047 |  2.89 |   0.13 |   0.87 | ridge              |            4.08 |      314.00 |                   4.08 |

### gust_mph

| candidate                                                                                                                                                             |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| blend:knmi_seamless+ncep_nbm_conus                                                                                                                                    | 2851 |  4.36 |   3.92 |   0.80 | ridge              |            2.06 |      856.00 |                   2.49 |
| stack:gfs_hrrr=0.01+gfs_seamless=0.01+knmi_seamless=0.208+metno_seamless=0.208+ncep_nbm_conus=0.64                                                                    | 2851 |  4.12 |   3.59 |   0.80 | ridge              |            2.06 |      856.00 |                   2.47 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                     | 2851 |  4.81 |   4.46 |   0.79 | ridge              |            2.08 |      856.00 |                   2.56 |
| stack:knmi_seamless=0.085+metno_seamless=0.085+ncep_nbm_conus=0.83                                                                                                    | 2851 |  3.66 |   2.86 |   0.80 | ridge              |            2.09 |      856.00 |                   2.44 |
| ncep_nbm_conus                                                                                                                                                        | 2851 |  3.43 |   2.31 |   0.79 | ridge              |            2.15 |      856.00 |                   2.48 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless | 2851 |  4.72 |   4.37 |   0.78 | ridge              |            2.15 |      856.00 |                   2.61 |
| metno_seamless                                                                                                                                                        | 2851 |  5.80 |   5.53 |   0.76 | ridge              |            2.17 |      856.00 |                   2.75 |
| knmi_seamless                                                                                                                                                         | 2851 |  5.80 |   5.53 |   0.76 | ridge              |            2.17 |      856.00 |                   2.75 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                               | 2851 |  4.74 |   4.24 |   0.76 | ridge              |            2.18 |      856.00 |                   2.66 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                    | 2851 |  4.04 |   3.37 |   0.78 | ridge              |            2.20 |      856.00 |                   2.70 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                         | 2851 |  4.54 |   4.11 |   0.77 | ridge              |            2.20 |      856.00 |                   2.71 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                       | 2851 |  3.66 |   2.69 |   0.74 | ridge              |            2.30 |      856.00 |                   2.80 |
| meteofrance_seamless                                                                                                                                                  | 2851 |  5.41 |   4.98 |   0.74 | ridge              |            2.30 |      856.00 |                   2.79 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                         | 2851 |  4.11 |   3.11 |   0.73 | ridge              |            2.33 |      856.00 |                   2.76 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                     | 2851 |  3.25 |   1.82 |   0.73 | ridge              |            2.34 |      856.00 |                   2.79 |
| stack:icon_seamless=0.271+jma_seamless=0.097+ncep_nbm_conus=0.018                                                                                                     | 2851 |  4.94 |   4.30 |   0.73 | ridge              |            2.41 |      856.00 |                   3.11 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                            | 2851 |  4.41 |   3.38 |   0.70 | ridge              |            2.44 |      856.00 |                   2.92 |
| icon_seamless                                                                                                                                                         | 2851 |  5.08 |   4.43 |   0.72 | ridge              |            2.44 |      856.00 |                   3.17 |
| gfs_seamless                                                                                                                                                          | 2851 |  5.09 |   3.91 |   0.63 | ridge              |            2.63 |      856.00 |                   3.21 |
| best_match                                                                                                                                                            | 2851 |  5.09 |   3.91 |   0.63 | ridge              |            2.63 |      856.00 |                   3.21 |
| gfs_hrrr                                                                                                                                                              | 2851 |  5.09 |   3.91 |   0.63 | ridge              |            2.63 |      856.00 |                   3.21 |
| gem_seamless                                                                                                                                                          | 2851 |  3.83 |   1.33 |   0.61 | ridge              |            2.72 |      856.00 |                   3.42 |

### humidity_pct

| candidate                                                                                                                                                             |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                               | 1047 |  5.91 |   2.83 |   0.93 | bias               |            6.79 |      314.00 |                   6.79 |
| knmi_seamless                                                                                                                                                         | 1047 |  7.67 |   3.06 |   0.85 | ridge              |            7.43 |      314.00 |                   7.43 |
| metno_seamless                                                                                                                                                        | 1047 |  7.67 |   3.06 |   0.85 | ridge              |            7.43 |      314.00 |                   7.43 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                            | 1047 |  6.50 |   2.67 |   0.92 | bias               |            7.49 |      314.00 |                   7.49 |
| gfs_hrrr                                                                                                                                                              | 1047 |  7.54 |  -0.32 |   0.87 | ridge              |            7.78 |      314.00 |                   7.78 |
| gfs_seamless                                                                                                                                                          | 1047 |  7.54 |  -0.32 |   0.87 | ridge              |            7.78 |      314.00 |                   7.78 |
| best_match                                                                                                                                                            | 1047 |  7.54 |  -0.32 |   0.87 | ridge              |            7.78 |      314.00 |                   7.78 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                         | 1047 |  6.81 |   4.17 |   0.92 | bias               |            7.84 |      314.00 |                   7.84 |
| gem_seamless                                                                                                                                                          | 1047 |  8.94 |   3.88 |   0.86 | bias               |            8.12 |      314.00 |                   8.12 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless | 1047 |  6.77 |   3.84 |   0.91 | bias               |            8.40 |      314.00 |                   8.40 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                     | 1047 |  7.78 |   4.93 |   0.87 | bias               |            8.43 |      314.00 |                   8.43 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                       | 1047 |  8.46 |   6.14 |   0.89 | bias               |            8.61 |      314.00 |                   8.61 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                     | 1047 |  8.72 |   6.27 |   0.88 | bias               |            8.70 |      314.00 |                   8.70 |
| blend:knmi_seamless+ncep_nbm_conus                                                                                                                                    | 1047 |  8.20 |   5.86 |   0.87 | bias               |            8.72 |      314.00 |                   8.72 |
| stack:gfs_hrrr=0.01+gfs_seamless=0.01+knmi_seamless=0.208+metno_seamless=0.208+ncep_nbm_conus=0.64                                                                    | 1047 |  8.42 |   6.32 |   0.88 | bias               |            8.87 |      314.00 |                   8.87 |
| meteofrance_seamless                                                                                                                                                  | 1047 |  8.97 |   3.52 |   0.85 | ridge              |            9.22 |      314.00 |                   9.22 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                    | 1047 |  9.14 |   7.27 |   0.89 | bias               |            9.48 |      314.00 |                   9.48 |
| stack:knmi_seamless=0.085+metno_seamless=0.085+ncep_nbm_conus=0.83                                                                                                    | 1047 |  9.52 |   7.70 |   0.88 | bias               |            9.62 |      314.00 |                   9.62 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                         | 1047 |  8.15 |   5.39 |   0.89 | bias               |            9.62 |      314.00 |                   9.62 |
| icon_seamless                                                                                                                                                         | 1047 |  9.32 |   5.88 |   0.84 | bias               |            9.98 |      314.00 |                   9.98 |
| ncep_nbm_conus                                                                                                                                                        | 1047 | 10.38 |   8.65 |   0.87 | bias               |           10.20 |      314.00 |                  10.20 |
| stack:icon_seamless=0.271+jma_seamless=0.097+ncep_nbm_conus=0.018                                                                                                     | 1047 | 10.02 |   7.01 |   0.85 | bias               |           11.08 |      314.00 |                  11.08 |
| jma_seamless                                                                                                                                                          | 1047 | 14.04 |   9.88 |   0.64 | bias               |           17.41 |      314.00 |                  17.41 |

### precip_in

| candidate                                                                                                                                                             |    n |   mae |   bias |   corr |   corrected_method |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|-------------------:|----------------:|------------:|-----------------------:|
| best_match                                                                                                                                                            | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gfs_seamless                                                                                                                                                          | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gfs_hrrr                                                                                                                                                              | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                            | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                         | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                               | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                       | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                         | 3264 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                     | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:icon_seamless=0.271+jma_seamless=0.097+ncep_nbm_conus=0.018                                                                                                     | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gem_seamless                                                                                                                                                          | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                    | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| meteofrance_seamless                                                                                                                                                  | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:gfs_hrrr=0.01+gfs_seamless=0.01+knmi_seamless=0.208+metno_seamless=0.208+ncep_nbm_conus=0.64                                                                    | 3264 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| icon_seamless                                                                                                                                                         | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:knmi_seamless=0.085+metno_seamless=0.085+ncep_nbm_conus=0.83                                                                                                    | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:knmi_seamless+ncep_nbm_conus                                                                                                                                    | 3264 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| jma_seamless                                                                                                                                                          | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| ncep_nbm_conus                                                                                                                                                        | 3264 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                     | 3264 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| knmi_seamless                                                                                                                                                         | 3264 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| metno_seamless                                                                                                                                                        | 3264 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |

### pressure_abs_hpa

| candidate                                                                                                                                                             |     n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                         | 10436 |  1.43 |  -0.64 |   0.97 | bias               |            0.84 |     3131.00 |                   0.52 |
| stack:gfs_hrrr=0.01+gfs_seamless=0.01+knmi_seamless=0.208+metno_seamless=0.208+ncep_nbm_conus=0.64                                                                    | 10436 |  1.36 |  -0.55 |   0.97 | bias               |            0.85 |     3131.00 |                   0.47 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                     | 10436 |  1.33 |  -0.50 |   0.97 | bias               |            0.85 |     3131.00 |                   0.45 |
| blend:knmi_seamless+ncep_nbm_conus                                                                                                                                    | 10436 |  1.33 |  -0.50 |   0.97 | bias               |            0.85 |     3131.00 |                   0.45 |
| knmi_seamless                                                                                                                                                         | 10436 |  1.33 |  -0.50 |   0.97 | bias               |            0.85 |     3131.00 |                   0.45 |
| metno_seamless                                                                                                                                                        | 10436 |  1.33 |  -0.50 |   0.97 | bias               |            0.85 |     3131.00 |                   0.45 |
| stack:knmi_seamless=0.085+metno_seamless=0.085+ncep_nbm_conus=0.83                                                                                                    | 10436 |  1.33 |  -0.50 |   0.97 | bias               |            0.85 |     3131.00 |                   0.45 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless | 10436 |  1.47 |  -0.69 |   0.97 | bias               |            0.86 |     3131.00 |                   0.63 |
| jma_seamless                                                                                                                                                          | 10436 |  1.45 |  -0.63 |   0.97 | bias               |            0.92 |     3131.00 |                   0.90 |
| stack:icon_seamless=0.271+jma_seamless=0.097+ncep_nbm_conus=0.018                                                                                                     | 10436 |  1.28 |  -0.44 |   0.97 | bias               |            0.93 |     3131.00 |                   0.76 |
| meteofrance_seamless                                                                                                                                                  | 10436 |  1.26 |  -0.33 |   0.97 | bias               |            0.93 |     3131.00 |                   0.67 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                       | 10436 |  1.21 |  -0.33 |   0.97 | bias               |            0.99 |     3131.00 |                   0.75 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                    | 10436 |  1.26 |  -0.37 |   0.97 | bias               |            0.99 |     3131.00 |                   0.77 |
| icon_seamless                                                                                                                                                         | 10436 |  1.26 |  -0.37 |   0.97 | bias               |            0.99 |     3131.00 |                   0.77 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                     | 10436 |  1.19 |  -0.29 |   0.97 | bias               |            1.02 |     3131.00 |                   0.76 |
| gem_seamless                                                                                                                                                          | 10436 |  1.19 |  -0.29 |   0.97 | bias               |            1.02 |     3131.00 |                   0.76 |
| best_match                                                                                                                                                            | 10436 |  2.14 |  -1.38 |   0.97 | ridge              |            1.19 |     3131.00 |                   1.25 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                         | 10436 |  2.14 |  -1.38 |   0.97 | ridge              |            1.19 |     3131.00 |                   1.25 |
| gfs_hrrr                                                                                                                                                              | 10436 |  2.14 |  -1.38 |   0.97 | ridge              |            1.19 |     3131.00 |                   1.25 |
| gfs_seamless                                                                                                                                                          | 10436 |  2.14 |  -1.38 |   0.97 | ridge              |            1.19 |     3131.00 |                   1.25 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                            | 10436 |  2.14 |  -1.38 |   0.97 | ridge              |            1.19 |     3131.00 |                   1.25 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                               | 10436 |  1.71 |  -0.94 |   0.97 | raw                |            1.57 |     3131.00 |                   1.54 |

### temp_f

| candidate                                                                                                                                                             |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| meteofrance_seamless                                                                                                                                                  | 1047 |  2.60 |  -0.67 |   0.94 | bias               |            3.02 |      314.00 |                   3.02 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                     | 1047 |  3.19 |  -2.50 |   0.92 | bias               |            3.21 |      314.00 |                   3.21 |
| blend:knmi_seamless+ncep_nbm_conus                                                                                                                                    | 1047 |  3.32 |  -2.73 |   0.93 | bias               |            3.23 |      314.00 |                   3.23 |
| stack:gfs_hrrr=0.01+gfs_seamless=0.01+knmi_seamless=0.208+metno_seamless=0.208+ncep_nbm_conus=0.64                                                                    | 1047 |  3.42 |  -2.88 |   0.93 | bias               |            3.25 |      314.00 |                   3.25 |
| knmi_seamless                                                                                                                                                         | 1047 |  3.12 |  -2.03 |   0.90 | bias               |            3.26 |      314.00 |                   3.26 |
| metno_seamless                                                                                                                                                        | 1047 |  3.12 |  -2.03 |   0.90 | bias               |            3.26 |      314.00 |                   3.26 |
| stack:knmi_seamless=0.085+metno_seamless=0.085+ncep_nbm_conus=0.83                                                                                                    | 1047 |  3.68 |  -3.19 |   0.93 | bias               |            3.33 |      314.00 |                   3.33 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                               | 1047 |  3.25 |  -2.71 |   0.94 | bias               |            3.37 |      314.00 |                   3.37 |
| ncep_nbm_conus                                                                                                                                                        | 1047 |  3.90 |  -3.43 |   0.93 | bias               |            3.40 |      314.00 |                   3.40 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                     | 1047 |  3.71 |  -3.21 |   0.92 | bias               |            3.58 |      314.00 |                   3.58 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                         | 1047 |  3.59 |  -3.23 |   0.95 | bias               |            3.63 |      314.00 |                   3.63 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless | 1047 |  3.26 |  -2.79 |   0.94 | bias               |            3.70 |      314.00 |                   3.70 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                            | 1047 |  3.56 |  -3.17 |   0.95 | bias               |            3.76 |      314.00 |                   3.76 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                         | 1047 |  3.58 |  -3.11 |   0.93 | bias               |            3.90 |      314.00 |                   3.90 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                       | 1047 |  3.86 |  -3.43 |   0.94 | bias               |            3.91 |      314.00 |                   3.91 |
| gem_seamless                                                                                                                                                          | 1047 |  3.89 |  -2.99 |   0.89 | bias               |            4.03 |      314.00 |                   4.03 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                    | 1047 |  4.01 |  -3.66 |   0.94 | bias               |            4.05 |      314.00 |                   4.05 |
| best_match                                                                                                                                                            | 1047 |  3.72 |  -3.04 |   0.94 | bias               |            4.10 |      314.00 |                   4.10 |
| gfs_seamless                                                                                                                                                          | 1047 |  3.72 |  -3.04 |   0.94 | bias               |            4.10 |      314.00 |                   4.10 |
| gfs_hrrr                                                                                                                                                              | 1047 |  3.72 |  -3.04 |   0.94 | bias               |            4.10 |      314.00 |                   4.10 |
| stack:icon_seamless=0.271+jma_seamless=0.097+ncep_nbm_conus=0.018                                                                                                     | 1047 |  4.17 |  -3.78 |   0.93 | bias               |            4.82 |      314.00 |                   4.82 |
| icon_seamless                                                                                                                                                         | 1047 |  4.35 |  -3.88 |   0.93 | bias               |            4.98 |      314.00 |                   4.98 |
| jma_seamless                                                                                                                                                          | 1047 |  4.36 |  -3.57 |   0.85 | bias               |            5.39 |      314.00 |                   5.39 |

### wind_mph

| candidate                                                                                                                                                             |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                               | 2851 |  3.03 |   2.98 |   0.66 | ridge              |            0.80 |      856.00 |                   0.94 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless | 2851 |  2.67 |   2.62 |   0.66 | ridge              |            0.80 |      856.00 |                   0.92 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                     | 2851 |  2.93 |   2.85 |   0.64 | ridge              |            0.82 |      856.00 |                   0.95 |
| blend:knmi_seamless+ncep_nbm_conus                                                                                                                                    | 2851 |  2.87 |   2.78 |   0.64 | ridge              |            0.83 |      856.00 |                   0.94 |
| stack:gfs_hrrr=0.01+gfs_seamless=0.01+knmi_seamless=0.208+metno_seamless=0.208+ncep_nbm_conus=0.64                                                                    | 2851 |  2.83 |   2.74 |   0.64 | ridge              |            0.83 |      856.00 |                   0.94 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                         | 2851 |  2.94 |   2.87 |   0.63 | ridge              |            0.84 |      856.00 |                   0.97 |
| knmi_seamless                                                                                                                                                         | 2851 |  3.10 |   3.00 |   0.61 | ridge              |            0.84 |      856.00 |                   1.01 |
| metno_seamless                                                                                                                                                        | 2851 |  3.10 |   3.00 |   0.61 | ridge              |            0.84 |      856.00 |                   1.01 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                            | 2851 |  3.04 |   2.97 |   0.63 | ridge              |            0.84 |      856.00 |                   0.99 |
| stack:knmi_seamless=0.085+metno_seamless=0.085+ncep_nbm_conus=0.83                                                                                                    | 2851 |  2.76 |   2.63 |   0.62 | ridge              |            0.85 |      856.00 |                   0.95 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                         | 2851 |  2.74 |   2.66 |   0.61 | ridge              |            0.85 |      856.00 |                   0.99 |
| stack:icon_seamless=0.271+jma_seamless=0.097+ncep_nbm_conus=0.018                                                                                                     | 2851 |  2.42 |   2.34 |   0.62 | ridge              |            0.86 |      856.00 |                   1.01 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                    | 2851 |  2.57 |   2.49 |   0.62 | ridge              |            0.86 |      856.00 |                   0.98 |
| jma_seamless                                                                                                                                                          | 2851 |  2.20 |   2.07 |   0.63 | ridge              |            0.87 |      856.00 |                   1.01 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                       | 2851 |  2.46 |   2.37 |   0.61 | ridge              |            0.87 |      856.00 |                   0.98 |
| ncep_nbm_conus                                                                                                                                                        | 2851 |  2.73 |   2.56 |   0.60 | ridge              |            0.87 |      856.00 |                   0.96 |
| best_match                                                                                                                                                            | 2851 |  3.27 |   3.18 |   0.58 | ridge              |            0.88 |      856.00 |                   1.08 |
| gfs_seamless                                                                                                                                                          | 2851 |  3.27 |   3.18 |   0.58 | ridge              |            0.88 |      856.00 |                   1.08 |
| gfs_hrrr                                                                                                                                                              | 2851 |  3.27 |   3.18 |   0.58 | ridge              |            0.88 |      856.00 |                   1.08 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                     | 2851 |  2.48 |   2.34 |   0.59 | ridge              |            0.88 |      856.00 |                   0.98 |
| icon_seamless                                                                                                                                                         | 2851 |  2.53 |   2.42 |   0.58 | ridge              |            0.88 |      856.00 |                   1.07 |
| meteofrance_seamless                                                                                                                                                  | 2851 |  1.55 |   1.19 |   0.51 | ridge              |            0.90 |      856.00 |                   1.06 |
| gem_seamless                                                                                                                                                          | 2851 |  2.32 |   2.13 |   0.52 | ridge              |            0.94 |      856.00 |                   1.10 |

## Regional skill — KHIE, Whitefield NH, every season

Ranks models with 13k hours and two winters; the site record above decides. KHIE is 16 km east and is not this hollow: over the hours both stations recorded, temperature correlates 0.88 and dew point 0.92, but wind only 0.57.

### dewpoint_f

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14407 |  1.97 |   0.79 |   2.64 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14407 |  2.00 |   0.43 |   2.64 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14407 |  2.02 |   0.62 |   2.73 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14407 |  2.04 |   0.88 |   2.69 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14407 |  2.07 |   0.26 |   2.78 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14407 |  2.08 |   0.94 |   2.73 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14407 |  2.11 |   0.49 |   2.74 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14407 |  2.11 |   0.92 |   2.90 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14407 |  2.18 |   1.22 |   2.98 |
| ncep_nbm_conus                                                                | 14270 |  2.20 |   0.20 |   2.87 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14407 |  2.24 |   0.58 |   2.93 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14407 |  2.29 |   1.23 |   3.16 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14407 |  2.36 |   1.56 |   3.23 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14407 |  2.38 |   1.64 |   3.05 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14407 |  2.48 |   1.71 |   3.39 |
| gem_seamless                                                                  | 14407 |  2.51 |   0.31 |   3.42 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14407 |  2.55 |   1.45 |   3.42 |
| knmi_seamless                                                                 | 14407 |  2.55 |   1.33 |   3.43 |
| metno_seamless                                                                | 14407 |  2.55 |   1.33 |   3.43 |
| best_match                                                                    | 14407 |  2.74 |   0.76 |   3.56 |
| gfs_hrrr                                                                      | 14407 |  2.74 |   0.76 |   3.56 |
| gfs_seamless                                                                  | 14407 |  2.74 |   0.76 |   3.56 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14407 |  2.83 |   2.23 |   3.67 |
| icon_seamless                                                                 | 14407 |  3.08 |   2.24 |   4.19 |
| jma_seamless                                                                  | 14407 |  3.32 |   1.98 |   4.41 |
| ecmwf_ifs025                                                                  | 14407 |  3.34 |   2.76 |   4.27 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14407 |  3.60 |   3.18 |   4.55 |
| ukmo_seamless                                                                 | 14407 |  3.67 |   2.66 |   4.85 |
| ecmwf_aifs025_single                                                          | 14407 |  3.99 |   3.60 |   4.99 |
| meteofrance_seamless                                                          | 14407 |  7.31 |   7.10 |   8.39 |

### gust_mph

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| gem_seamless                                                                  | 14294 |  4.59 |   2.99 |   6.57 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14294 |  4.76 |   3.42 |   6.22 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14294 |  5.24 |   4.24 |   6.61 |
| ncep_nbm_conus                                                                | 14160 |  5.30 |   3.86 |   6.71 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14294 |  5.78 |   4.85 |   7.10 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14294 |  5.85 |   5.05 |   7.19 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14294 |  5.85 |   4.87 |   7.30 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14294 |  5.97 |   5.10 |   7.28 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14294 |  6.10 |   5.21 |   7.68 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14294 |  6.24 |   5.24 |   7.53 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14294 |  6.49 |   5.75 |   7.76 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14294 |  6.57 |   5.92 |   7.85 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14294 |  6.61 |   5.78 |   7.93 |
| best_match                                                                    | 14294 |  6.67 |   5.88 |   8.63 |
| gfs_seamless                                                                  | 14294 |  6.67 |   5.88 |   8.63 |
| gfs_hrrr                                                                      | 14294 |  6.67 |   5.88 |   8.63 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14294 |  6.84 |   6.06 |   8.08 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14294 |  7.05 |   6.50 |   8.41 |
| ukmo_seamless                                                                 | 14294 |  7.45 |   6.61 |   8.87 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14294 |  7.50 |   7.12 |   8.97 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14294 |  7.61 |   7.01 |   8.84 |
| icon_seamless                                                                 | 14294 |  8.25 |   7.68 |   9.74 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14294 |  8.69 |   8.36 |  10.13 |
| metno_seamless                                                                | 14294 |  8.89 |   8.44 |  10.30 |
| knmi_seamless                                                                 | 14294 |  8.89 |   8.44 |  10.30 |
| meteofrance_seamless                                                          | 14294 | 10.12 |   9.69 |  12.04 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14294 | 13.79 |  13.72 |  15.48 |
| ecmwf_ifs025                                                                  | 14294 | 13.79 |  13.72 |  15.48 |

### humidity_pct

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14407 |  7.11 |  -0.11 |   9.19 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14407 |  7.17 |   1.39 |   9.36 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14407 |  7.39 |  -0.82 |   9.62 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14407 |  7.63 |  -1.57 |   9.90 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14407 |  7.70 |  -2.07 |  10.15 |
| ncep_nbm_conus                                                                | 14270 |  7.72 |  -1.06 |  10.19 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14407 |  8.31 |  -2.97 |  10.95 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14407 |  8.36 |  -2.57 |  10.99 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14407 |  8.50 |  -2.76 |  11.09 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14407 |  8.67 |  -2.64 |  11.17 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14407 |  8.70 |  -2.09 |  11.02 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14407 |  8.74 |  -2.93 |  11.50 |
| ukmo_seamless                                                                 | 14407 |  8.78 |   3.75 |  11.72 |
| icon_seamless                                                                 | 14407 |  8.83 |  -3.07 |  11.83 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14407 |  8.90 |  -2.64 |  11.35 |
| knmi_seamless                                                                 | 14407 |  8.94 |  -1.88 |  11.81 |
| metno_seamless                                                                | 14407 |  8.94 |  -1.88 |  11.81 |
| jma_seamless                                                                  | 14407 |  9.02 |   2.90 |  11.81 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14407 |  9.12 |  -3.35 |  11.80 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14407 |  9.71 |  -3.16 |  12.37 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14407 |  9.73 |  -1.84 |  12.73 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14407 |  9.78 |  -2.79 |  12.59 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14407 |  9.93 |  -0.39 |  12.77 |
| ecmwf_aifs025_single                                                          | 14407 |  9.94 |  -1.28 |  12.86 |
| ecmwf_ifs025                                                                  | 14407 | 10.38 |   0.50 |  13.29 |
| gem_seamless                                                                  | 14407 | 11.03 |  -4.75 |  15.08 |
| gfs_hrrr                                                                      | 14407 | 11.81 |  -4.20 |  15.04 |
| gfs_seamless                                                                  | 14407 | 11.81 |  -4.20 |  15.04 |
| best_match                                                                    | 14407 | 11.81 |  -4.20 |  15.04 |
| meteofrance_seamless                                                          | 14407 | 11.91 |   2.44 |  14.87 |

### temp_f

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14407 |  3.09 |   1.13 |   4.05 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14407 |  3.09 |   1.56 |   4.17 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14407 |  3.12 |   1.37 |   4.15 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14407 |  3.14 |   1.58 |   4.30 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14407 |  3.15 |   1.41 |   4.26 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14407 |  3.19 |   1.42 |   4.30 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14407 |  3.22 |   1.40 |   4.37 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14407 |  3.23 |   1.61 |   4.40 |
| ncep_nbm_conus                                                                | 14270 |  3.28 |   0.39 |   4.14 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14407 |  3.30 |   1.18 |   4.43 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14407 |  3.33 |   1.67 |   4.48 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14407 |  3.35 |   0.71 |   4.30 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14407 |  3.36 |   1.86 |   4.61 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14407 |  3.39 |   1.82 |   4.52 |
| best_match                                                                    | 14407 |  3.39 |   1.86 |   4.52 |
| gfs_hrrr                                                                      | 14407 |  3.39 |   1.86 |   4.52 |
| gfs_seamless                                                                  | 14407 |  3.39 |   1.86 |   4.52 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14407 |  3.40 |   1.56 |   4.50 |
| metno_seamless                                                                | 14407 |  3.44 |   1.84 |   4.71 |
| knmi_seamless                                                                 | 14407 |  3.44 |   1.84 |   4.71 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14407 |  3.53 |   2.39 |   4.97 |
| jma_seamless                                                                  | 14407 |  3.63 |   0.64 |   4.83 |
| gem_seamless                                                                  | 14407 |  3.75 |   1.95 |   5.38 |
| ukmo_seamless                                                                 | 14407 |  3.81 |   1.03 |   4.98 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14407 |  3.95 |   2.74 |   5.69 |
| ecmwf_ifs025                                                                  | 14407 |  4.12 |   2.40 |   5.78 |
| icon_seamless                                                                 | 14407 |  4.15 |   3.23 |   5.76 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14407 |  4.34 |   3.13 |   6.15 |
| ecmwf_aifs025_single                                                          | 14407 |  4.80 |   3.87 |   6.70 |
| meteofrance_seamless                                                          | 14407 |  6.42 |   6.07 |   8.31 |

### wind_mph

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| ncep_nbm_conus                                                                | 14160 |  2.11 |   0.08 |   3.16 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14294 |  2.28 |   0.16 |   3.01 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14294 |  2.31 |   0.51 |   2.98 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14294 |  2.35 |   0.67 |   2.99 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14294 |  2.36 |   0.42 |   2.98 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14294 |  2.37 |   0.53 |   2.96 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14294 |  2.39 |   0.60 |   3.02 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14294 |  2.42 |   0.49 |   3.10 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14294 |  2.44 |   0.61 |   3.02 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14294 |  2.45 |   0.64 |   3.05 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14294 |  2.47 |   0.87 |   3.08 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14294 |  2.48 |   0.91 |   3.04 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14294 |  2.50 |   0.75 |   3.04 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14294 |  2.53 |   0.97 |   3.11 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14294 |  2.53 |   1.11 |   3.08 |
| icon_seamless                                                                 | 14294 |  2.61 |   0.93 |   3.19 |
| gem_seamless                                                                  | 14294 |  2.63 |   0.24 |   3.32 |
| jma_seamless                                                                  | 14294 |  2.67 |   0.29 |   3.32 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14294 |  2.71 |   1.40 |   3.24 |
| metno_seamless                                                                | 14294 |  2.78 |   1.48 |   3.44 |
| knmi_seamless                                                                 | 14294 |  2.78 |   1.48 |   3.44 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14294 |  2.79 |   1.50 |   3.41 |
| gfs_hrrr                                                                      | 14294 |  2.81 |   1.26 |   3.45 |
| best_match                                                                    | 14294 |  2.81 |   1.26 |   3.45 |
| gfs_seamless                                                                  | 14294 |  2.81 |   1.26 |   3.45 |
| ukmo_seamless                                                                 | 14294 |  2.86 |   0.90 |   3.49 |
| ecmwf_aifs025_single                                                          | 14294 |  2.93 |   1.63 |   3.65 |
| meteofrance_seamless                                                          | 14294 |  3.08 |  -0.62 |   3.92 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14294 |  3.10 |   2.13 |   3.83 |
| ecmwf_ifs025                                                                  | 14294 |  3.37 |   2.62 |   4.17 |

## Regional MAE by season (temperature)

| candidate                                                                     |   fall |   spring |   summer |   winter |
|:------------------------------------------------------------------------------|-------:|---------:|---------:|---------:|
| best_match                                                                    |   3.52 |     3.05 |     3.51 |     3.47 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       |   4.70 |     3.67 |     4.34 |     4.70 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          |   4.29 |     3.34 |     3.95 |     4.27 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    |   3.81 |     3.02 |     3.61 |     3.69 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         |   3.41 |     2.85 |     3.28 |     3.13 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   |   3.42 |     2.72 |     3.21 |     3.16 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                |   3.38 |     2.87 |     3.16 |     3.16 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   |   3.45 |     3.02 |     3.11 |     3.38 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               |   3.59 |     3.04 |     3.25 |     3.65 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              |   3.55 |     2.85 |     3.19 |     3.27 |
| blend:gem_seamless+ncep_nbm_conus                                             |   3.64 |     3.04 |     3.17 |     3.35 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       |   3.32 |     2.70 |     3.23 |     3.04 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    |   3.25 |     2.88 |     3.22 |     3.07 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 |   3.27 |     2.87 |     3.14 |     2.99 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless |   3.58 |     2.93 |     3.36 |     3.43 |
| blend:icon_seamless+ncep_nbm_conus                                            |   3.57 |     3.17 |     3.21 |     3.71 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              |   3.62 |     3.15 |     3.33 |     3.52 |
| blend:ncep_nbm_conus+ukmo_seamless                                            |   3.68 |     3.13 |     3.33 |     3.16 |
| ecmwf_aifs025_single                                                          |   5.11 |     4.07 |     4.94 |     5.10 |
| ecmwf_ifs025                                                                  |   4.53 |     3.54 |     3.96 |     4.54 |
| gem_seamless                                                                  |   3.97 |     3.44 |     3.64 |     3.99 |
| gfs_hrrr                                                                      |   3.52 |     3.05 |     3.51 |     3.47 |
| gfs_seamless                                                                  |   3.52 |     3.05 |     3.51 |     3.47 |
| icon_seamless                                                                 |   4.18 |     3.90 |     3.85 |     5.04 |
| jma_seamless                                                                  |   3.52 |     3.92 |     3.28 |     4.02 |
| knmi_seamless                                                                 |   3.72 |     2.88 |     3.55 |     3.57 |
| meteofrance_seamless                                                          |   7.01 |     5.21 |     6.08 |     7.85 |
| metno_seamless                                                                |   3.72 |     2.88 |     3.55 |     3.57 |
| ncep_nbm_conus                                                                |   3.68 |     3.12 |     3.09 |     3.17 |
| ukmo_seamless                                                                 |   4.14 |     3.46 |     3.92 |     3.53 |

## MAE by lead time, days 1-7 (previous-runs, site)

### gust_mph

| model                |    1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|-----:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           | 6.87 |   3.71 |   4.28 |   4.46 |   4.78 |   5.12 |   5.34 |
| gem_seamless         | 4.20 |   3.80 |   4.04 |   4.21 |   4.73 |   4.87 |   5.01 |
| gfs_hrrr             | 6.87 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 6.87 |   3.71 |   4.28 |   4.46 |   4.78 |   5.12 |   5.34 |
| icon_seamless        | 4.85 |   5.03 |   5.15 |   5.61 |   5.94 |   6.57 | nan    |
| meteofrance_seamless | 5.05 |   4.92 |   5.19 | nan    | nan    | nan    | nan    |
| ncep_nbm_conus       | 3.37 |   3.60 |   3.82 |   4.01 |   3.89 |   4.03 |   3.99 |
| ukmo_seamless        | 4.56 |   4.70 |   4.83 |   4.91 |   4.99 |   5.69 | nan    |

### humidity_pct

| model                |     1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|------:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           |  8.02 |  10.92 |  11.18 |  11.41 |  12.24 |  14.03 |  15.15 |
| ecmwf_aifs025_single |  6.76 |   7.66 |   8.63 |   9.08 |   9.16 |   9.96 |  10.96 |
| ecmwf_ifs025         |  9.39 |  10.09 |  10.68 |  10.67 |  10.91 |  12.35 |  13.16 |
| gem_seamless         |  9.02 |  11.74 |  10.71 |  11.13 |  11.94 |  11.79 |  13.42 |
| gfs_hrrr             |  8.02 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         |  8.02 |  10.92 |  11.18 |  11.41 |  12.24 |  14.03 |  15.15 |
| icon_seamless        |  9.97 |  10.53 |  10.66 |  11.56 |  11.65 |  12.46 | nan    |
| jma_seamless         | 13.89 |  13.93 |  14.51 |  14.95 |  14.96 |  15.52 |  14.72 |
| knmi_seamless        |  9.21 |   9.83 |  10.43 |  10.76 |  11.26 |  12.75 |  13.56 |
| meteofrance_seamless | 10.10 |  10.63 |  11.57 | nan    | nan    | nan    | nan    |
| metno_seamless       |  9.21 |   9.83 |  10.43 |  10.76 |  11.26 |  12.75 |  13.56 |
| ncep_nbm_conus       | 11.18 |  11.52 |  12.43 |  12.50 |  12.87 |  14.05 |  14.89 |
| ukmo_seamless        | 13.98 |  15.04 |  15.70 |  16.58 |  16.60 |  17.92 | nan    |

### temp_f

| model                |    1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|-----:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           | 3.14 |   3.97 |   4.17 |   4.56 |   5.01 |   5.42 |   6.50 |
| ecmwf_aifs025_single | 2.92 |   3.00 |   3.26 |   3.40 |   3.48 |   3.88 |   4.12 |
| ecmwf_ifs025         | 3.04 |   3.35 |   3.53 |   3.76 |   4.24 |   5.00 |   5.17 |
| gem_seamless         | 4.19 |   5.90 |   4.02 |   4.52 |   4.95 |   5.56 |   6.42 |
| gfs_hrrr             | 3.14 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 3.14 |   3.97 |   4.17 |   4.56 |   5.01 |   5.42 |   6.50 |
| icon_seamless        | 4.52 |   4.61 |   4.53 |   4.71 |   5.10 |   6.15 | nan    |
| jma_seamless         | 4.63 |   4.88 |   5.09 |   5.38 |   5.63 |   6.16 |   7.48 |
| knmi_seamless        | 3.20 |   3.43 |   3.53 |   3.94 |   4.39 |   5.22 |   5.22 |
| meteofrance_seamless | 2.91 |   3.28 |   3.53 | nan    | nan    | nan    | nan    |
| metno_seamless       | 3.20 |   3.43 |   3.53 |   3.94 |   4.39 |   5.22 |   5.22 |
| ncep_nbm_conus       | 4.03 |   4.08 |   4.36 |   4.63 |   5.04 |   5.48 |   6.20 |
| ukmo_seamless        | 4.77 |   4.87 |   4.79 |   4.95 |   5.45 |   5.49 | nan    |

### wind_mph

| model                |    1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|-----:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           | 4.16 |   2.45 |   2.53 |   2.59 |   2.58 |   2.53 |   2.46 |
| ecmwf_aifs025_single | 3.48 |   3.47 |   3.44 |   3.45 |   3.47 |   3.56 |   3.54 |
| ecmwf_ifs025         | 3.60 |   3.65 |   3.54 |   3.71 |   3.81 |   3.61 |   3.80 |
| gem_seamless         | 2.46 |   2.00 |   1.95 |   1.96 |   2.02 |   2.02 |   2.00 |
| gfs_hrrr             | 4.16 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 4.16 |   2.45 |   2.53 |   2.59 |   2.58 |   2.53 |   2.46 |
| icon_seamless        | 2.56 |   2.64 |   2.65 |   2.83 |   2.83 |   3.13 | nan    |
| jma_seamless         | 2.22 |   2.28 |   2.33 |   2.34 |   2.38 |   2.31 |   2.32 |
| knmi_seamless        | 3.25 |   3.29 |   3.27 |   3.41 |   3.59 |   3.36 |   3.55 |
| meteofrance_seamless | 1.52 |   1.50 |   1.58 | nan    | nan    | nan    | nan    |
| metno_seamless       | 3.25 |   3.29 |   3.27 |   3.41 |   3.59 |   3.36 |   3.55 |
| ncep_nbm_conus       | 2.87 |   2.97 |   3.05 |   3.06 |   2.77 |   2.72 |   2.47 |
| ukmo_seamless        | 2.86 |   2.95 |   2.89 |   2.89 |   2.89 |   3.18 | nan    |
