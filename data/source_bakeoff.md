# Source bake-off — Bear Paw Lodge (44.3206, -71.7439)

Site actuals: Ecowitt hourly means, 2025-08-18 to 2026-11-30.
Day-0 = archived freshest-run forecasts (Open-Meteo Historical Forecast API).

## Source in use, per variable

| variable | source |
|---|---|
| dewpoint_f | blend of ecmwf_aifs025_single, ecmwf_ifs025, gem_seamless, gfs_hrrr, gfs_seamless, icon_seamless, jma_seamless, knmi_seamless, meteofrance_seamless, metno_seamless, ukmo_seamless |
| gust_mph | blend of knmi_seamless, metno_seamless, ncep_nbm_conus |
| humidity_pct | blend of ecmwf_aifs025_single, ecmwf_ifs025, gem_seamless, gfs_hrrr, gfs_seamless, icon_seamless, jma_seamless, knmi_seamless, meteofrance_seamless, metno_seamless, ukmo_seamless |
| precip_in | best_match |
| pressure_abs_hpa | blend of icon_seamless, knmi_seamless, metno_seamless, ncep_nbm_conus, ukmo_seamless |
| temp_f | ncep_nbm_conus |
| wind_mph | blend of gfs_hrrr, gfs_seamless, knmi_seamless, metno_seamless, ncep_nbm_conus |

The coming season is **winter**, and the Bear Paw station has not lived through enough of it to judge, so candidates the Whitefield record shows are clearly poor in winter are not eligible. This switches itself off per variable as the station accumulates its own winter hours.

| variable | winter hours on site | candidates ruled out |
|---|---|---|
| dewpoint_f | 0 | 14 |
| gust_mph | 0 | 23 |
| humidity_pct | 0 | 22 |
| temp_f | 0 | 9 |
| wind_mph | 0 | 12 |

## Site skill, shortlisted candidates (lower MAE = better)

### dewpoint_f

| candidate                                                                                                                                                             |   n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless | 880 |  1.83 |  -1.23 |   0.98 | bias               |            1.52 |      264.00 |                   1.52 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                       | 880 |  1.70 |  -1.13 |   0.98 | bias               |            1.63 |      264.00 |                   1.63 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                               | 880 |  2.03 |  -1.47 |   0.97 | bias               |            1.74 |      264.00 |                   1.74 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                    | 880 |  1.67 |  -0.96 |   0.97 | ridge              |            1.75 |      264.00 |                   1.75 |
| stack:knmi_seamless=0.262+metno_seamless=0.262+ncep_nbm_conus=0.542                                                                                                   | 880 |  1.71 |  -0.54 |   0.98 | ridge              |            1.76 |      264.00 |                   1.76 |
| blend:knmi_seamless+ncep_nbm_conus                                                                                                                                    | 880 |  1.72 |  -0.54 |   0.98 | ridge              |            1.76 |      264.00 |                   1.76 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                         | 880 |  1.96 |  -1.43 |   0.97 | bias               |            1.77 |      264.00 |                   1.77 |
| ncep_nbm_conus                                                                                                                                                        | 880 |  1.56 |  -0.18 |   0.98 | raw                |            1.79 |      264.00 |                   1.79 |
| stack:knmi_seamless=0.091+metno_seamless=0.091+ncep_nbm_conus=0.814                                                                                                   | 880 |  1.56 |  -0.31 |   0.98 | raw                |            1.81 |      264.00 |                   1.81 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                     | 880 |  1.86 |  -0.66 |   0.98 | ridge              |            1.86 |      264.00 |                   1.86 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                         | 880 |  1.95 |  -1.03 |   0.98 | ridge              |            1.92 |      264.00 |                   1.92 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                     | 880 |  1.67 |  -0.82 |   0.98 | ridge              |            1.94 |      264.00 |                   1.94 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                            | 880 |  2.36 |  -1.84 |   0.96 | bias               |            2.05 |      264.00 |                   2.05 |
| knmi_seamless                                                                                                                                                         | 880 |  2.24 |  -0.91 |   0.97 | ridge              |            2.18 |      264.00 |                   2.18 |
| metno_seamless                                                                                                                                                        | 880 |  2.24 |  -0.91 |   0.97 | ridge              |            2.18 |      264.00 |                   2.18 |
| stack:icon_seamless=0.264+jma_seamless=0.094+ncep_nbm_conus=0.025                                                                                                     | 880 |  1.98 |  -1.17 |   0.97 | ridge              |            2.24 |      264.00 |                   2.24 |
| icon_seamless                                                                                                                                                         | 880 |  2.36 |  -1.74 |   0.95 | ridge              |            2.32 |      264.00 |                   2.32 |
| gem_seamless                                                                                                                                                          | 880 |  2.31 |  -1.46 |   0.95 | bias               |            2.45 |      264.00 |                   2.45 |
| gfs_hrrr                                                                                                                                                              | 880 |  3.31 |  -2.68 |   0.93 | ridge              |            3.00 |      264.00 |                   3.00 |
| best_match                                                                                                                                                            | 880 |  3.31 |  -2.68 |   0.93 | ridge              |            3.00 |      264.00 |                   3.00 |
| gfs_seamless                                                                                                                                                          | 880 |  3.31 |  -2.68 |   0.93 | ridge              |            3.00 |      264.00 |                   3.00 |
| jma_seamless                                                                                                                                                          | 880 |  2.89 |   0.17 |   0.87 | ridge              |            4.30 |      264.00 |                   4.30 |

### gust_mph

| candidate                                                                                                                                                             |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| stack:knmi_seamless=0.262+metno_seamless=0.262+ncep_nbm_conus=0.542                                                                                                   | 2684 |  4.35 |   3.92 |   0.78 | ridge              |            1.89 |      805.00 |                   1.93 |
| blend:knmi_seamless+ncep_nbm_conus                                                                                                                                    | 2684 |  4.37 |   3.95 |   0.78 | ridge              |            1.89 |      805.00 |                   1.94 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                     | 2684 |  4.82 |   4.50 |   0.77 | ridge              |            1.90 |      805.00 |                   1.97 |
| stack:knmi_seamless=0.091+metno_seamless=0.091+ncep_nbm_conus=0.814                                                                                                   | 2684 |  3.66 |   2.91 |   0.77 | ridge              |            1.91 |      805.00 |                   1.92 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                               | 2684 |  4.73 |   4.29 |   0.75 | ridge              |            1.97 |      805.00 |                   1.97 |
| ncep_nbm_conus                                                                                                                                                        | 2684 |  3.40 |   2.30 |   0.76 | ridge              |            1.97 |      805.00 |                   1.95 |
| metno_seamless                                                                                                                                                        | 2684 |  5.83 |   5.59 |   0.74 | ridge              |            1.97 |      805.00 |                   2.08 |
| knmi_seamless                                                                                                                                                         | 2684 |  5.83 |   5.59 |   0.74 | ridge              |            1.97 |      805.00 |                   2.08 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless | 2684 |  4.72 |   4.41 |   0.75 | ridge              |            1.98 |      805.00 |                   2.04 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                    | 2684 |  4.02 |   3.40 |   0.77 | ridge              |            1.98 |      805.00 |                   2.07 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                         | 2684 |  4.53 |   4.15 |   0.75 | ridge              |            2.02 |      805.00 |                   2.13 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                       | 2684 |  3.63 |   2.74 |   0.75 | ridge              |            2.06 |      805.00 |                   2.09 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                         | 2684 |  4.07 |   3.15 |   0.72 | ridge              |            2.10 |      805.00 |                   2.05 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                     | 2684 |  3.21 |   1.87 |   0.73 | ridge              |            2.10 |      805.00 |                   2.05 |
| stack:icon_seamless=0.264+jma_seamless=0.094+ncep_nbm_conus=0.025                                                                                                     | 2684 |  4.86 |   4.30 |   0.74 | ridge              |            2.12 |      805.00 |                   2.31 |
| icon_seamless                                                                                                                                                         | 2684 |  5.06 |   4.49 |   0.73 | ridge              |            2.15 |      805.00 |                   2.37 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                            | 2684 |  4.37 |   3.43 |   0.70 | ridge              |            2.18 |      805.00 |                   2.12 |
| gfs_hrrr                                                                                                                                                              | 2684 |  5.05 |   3.99 |   0.65 | ridge              |            2.34 |      805.00 |                   2.28 |
| gfs_seamless                                                                                                                                                          | 2684 |  5.05 |   3.99 |   0.65 | ridge              |            2.34 |      805.00 |                   2.28 |
| best_match                                                                                                                                                            | 2684 |  5.05 |   3.99 |   0.65 | ridge              |            2.34 |      805.00 |                   2.28 |
| gem_seamless                                                                                                                                                          | 2684 |  3.73 |   1.44 |   0.63 | ridge              |            2.41 |      805.00 |                   2.38 |

### humidity_pct

| candidate                                                                                                                                                             |   n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                               | 880 |  6.17 |   3.30 |   0.92 | raw                |            5.81 |      264.00 |                   5.81 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                            | 880 |  6.82 |   3.28 |   0.91 | raw                |            6.34 |      264.00 |                   6.34 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                         | 880 |  7.19 |   4.69 |   0.91 | raw                |            6.41 |      264.00 |                   6.41 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless | 880 |  7.07 |   4.51 |   0.90 | raw                |            7.19 |      264.00 |                   7.19 |
| best_match                                                                                                                                                            | 880 |  7.62 |   0.46 |   0.85 | raw                |            7.72 |      264.00 |                   7.72 |
| gfs_seamless                                                                                                                                                          | 880 |  7.62 |   0.46 |   0.85 | raw                |            7.72 |      264.00 |                   7.72 |
| gfs_hrrr                                                                                                                                                              | 880 |  7.62 |   0.46 |   0.85 | raw                |            7.72 |      264.00 |                   7.72 |
| knmi_seamless                                                                                                                                                         | 880 |  7.71 |   3.33 |   0.86 | raw                |            8.11 |      264.00 |                   8.11 |
| metno_seamless                                                                                                                                                        | 880 |  7.71 |   3.33 |   0.86 | raw                |            8.11 |      264.00 |                   8.11 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                     | 880 |  8.00 |   5.19 |   0.87 | raw                |            8.17 |      264.00 |                   8.17 |
| blend:knmi_seamless+ncep_nbm_conus                                                                                                                                    | 880 |  8.48 |   6.12 |   0.88 | raw                |            8.48 |      264.00 |                   8.48 |
| stack:knmi_seamless=0.262+metno_seamless=0.262+ncep_nbm_conus=0.542                                                                                                   | 880 |  8.51 |   6.17 |   0.88 | raw                |            8.51 |      264.00 |                   8.51 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                       | 880 |  8.86 |   6.63 |   0.87 | raw                |            8.53 |      264.00 |                   8.53 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                         | 880 |  8.60 |   5.93 |   0.86 | raw                |            8.67 |      264.00 |                   8.67 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                     | 880 |  9.00 |   6.67 |   0.87 | raw                |            8.88 |      264.00 |                   8.88 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                    | 880 |  9.60 |   7.73 |   0.88 | raw                |            8.96 |      264.00 |                   8.96 |
| stack:knmi_seamless=0.091+metno_seamless=0.091+ncep_nbm_conus=0.814                                                                                                   | 880 |  9.74 |   7.89 |   0.88 | raw                |            9.31 |      264.00 |                   9.31 |
| icon_seamless                                                                                                                                                         | 880 |  9.72 |   6.54 |   0.84 | raw                |            9.31 |      264.00 |                   9.31 |
| gem_seamless                                                                                                                                                          | 880 |  9.21 |   4.42 |   0.82 | raw                |            9.59 |      264.00 |                   9.59 |
| ncep_nbm_conus                                                                                                                                                        | 880 | 10.65 |   8.91 |   0.87 | raw                |            9.90 |      264.00 |                   9.90 |
| stack:icon_seamless=0.264+jma_seamless=0.094+ncep_nbm_conus=0.025                                                                                                     | 880 | 10.52 |   7.88 |   0.84 | raw                |            9.96 |      264.00 |                   9.96 |
| jma_seamless                                                                                                                                                          | 880 | 14.58 |  11.36 |   0.68 | raw                |           14.06 |      264.00 |                  14.06 |

### precip_in

| candidate                                                                                                                                                             |    n |   mae |   bias |   corr |   corrected_method |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|-------------------:|----------------:|------------:|-----------------------:|
| best_match                                                                                                                                                            | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gfs_seamless                                                                                                                                                          | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gfs_hrrr                                                                                                                                                              | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                            | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                               | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                         | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                       | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                         | 3097 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                     | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:icon_seamless=0.264+jma_seamless=0.094+ncep_nbm_conus=0.025                                                                                                     | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gem_seamless                                                                                                                                                          | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                    | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| icon_seamless                                                                                                                                                         | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:knmi_seamless=0.262+metno_seamless=0.262+ncep_nbm_conus=0.542                                                                                                   | 3097 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:knmi_seamless+ncep_nbm_conus                                                                                                                                    | 3097 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:knmi_seamless=0.091+metno_seamless=0.091+ncep_nbm_conus=0.814                                                                                                   | 3097 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                     | 3097 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| jma_seamless                                                                                                                                                          | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| ncep_nbm_conus                                                                                                                                                        | 3097 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| knmi_seamless                                                                                                                                                         | 3097 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| metno_seamless                                                                                                                                                        | 3097 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |

### pressure_abs_hpa

| candidate                                                                                                                                                             |     n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                         | 10269 |  1.44 |  -0.64 |   0.97 | bias               |            0.84 |     3081.00 |                   0.61 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless | 10269 |  1.47 |  -0.68 |   0.97 | bias               |            0.85 |     3081.00 |                   0.68 |
| stack:knmi_seamless=0.091+metno_seamless=0.091+ncep_nbm_conus=0.814                                                                                                   | 10269 |  1.34 |  -0.50 |   0.97 | bias               |            0.86 |     3081.00 |                   0.58 |
| blend:knmi_seamless+ncep_nbm_conus                                                                                                                                    | 10269 |  1.34 |  -0.50 |   0.97 | bias               |            0.86 |     3081.00 |                   0.58 |
| knmi_seamless                                                                                                                                                         | 10269 |  1.34 |  -0.50 |   0.97 | bias               |            0.86 |     3081.00 |                   0.58 |
| metno_seamless                                                                                                                                                        | 10269 |  1.34 |  -0.50 |   0.97 | bias               |            0.86 |     3081.00 |                   0.58 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                     | 10269 |  1.34 |  -0.50 |   0.97 | bias               |            0.86 |     3081.00 |                   0.58 |
| stack:knmi_seamless=0.262+metno_seamless=0.262+ncep_nbm_conus=0.542                                                                                                   | 10269 |  1.34 |  -0.50 |   0.97 | bias               |            0.86 |     3081.00 |                   0.58 |
| jma_seamless                                                                                                                                                          | 10269 |  1.46 |  -0.62 |   0.97 | bias               |            0.92 |     3081.00 |                   0.68 |
| stack:icon_seamless=0.264+jma_seamless=0.094+ncep_nbm_conus=0.025                                                                                                     | 10269 |  1.28 |  -0.44 |   0.97 | bias               |            0.93 |     3081.00 |                   0.68 |
| icon_seamless                                                                                                                                                         | 10269 |  1.26 |  -0.37 |   0.97 | bias               |            0.98 |     3081.00 |                   0.73 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                    | 10269 |  1.26 |  -0.37 |   0.97 | bias               |            0.98 |     3081.00 |                   0.73 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                       | 10269 |  1.21 |  -0.33 |   0.97 | bias               |            0.98 |     3081.00 |                   0.76 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                     | 10269 |  1.20 |  -0.28 |   0.97 | bias               |            1.02 |     3081.00 |                   0.81 |
| gem_seamless                                                                                                                                                          | 10269 |  1.20 |  -0.28 |   0.97 | bias               |            1.02 |     3081.00 |                   0.81 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                               | 10269 |  1.71 |  -0.93 |   0.97 | raw                |            1.54 |     3081.00 |                   1.69 |
| best_match                                                                                                                                                            | 10269 |  2.13 |  -1.36 |   0.97 | raw                |            1.98 |     3081.00 |                   2.55 |
| gfs_hrrr                                                                                                                                                              | 10269 |  2.13 |  -1.36 |   0.97 | raw                |            1.98 |     3081.00 |                   2.55 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                         | 10269 |  2.13 |  -1.36 |   0.97 | raw                |            1.98 |     3081.00 |                   2.55 |
| gfs_seamless                                                                                                                                                          | 10269 |  2.13 |  -1.36 |   0.97 | raw                |            1.98 |     3081.00 |                   2.55 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                            | 10269 |  2.13 |  -1.36 |   0.97 | raw                |            1.98 |     3081.00 |                   2.55 |

### temp_f

| candidate                                                                                                                                                             |   n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| ncep_nbm_conus                                                                                                                                                        | 880 |  4.06 |  -3.62 |   0.93 | ridge              |            2.44 |      264.00 |                   2.44 |
| stack:knmi_seamless=0.091+metno_seamless=0.091+ncep_nbm_conus=0.814                                                                                                   | 880 |  3.83 |  -3.36 |   0.94 | ridge              |            2.44 |      264.00 |                   2.44 |
| stack:knmi_seamless=0.262+metno_seamless=0.262+ncep_nbm_conus=0.542                                                                                                   | 880 |  3.48 |  -2.93 |   0.93 | ridge              |            2.55 |      264.00 |                   2.55 |
| blend:knmi_seamless+ncep_nbm_conus                                                                                                                                    | 880 |  3.48 |  -2.92 |   0.93 | ridge              |            2.55 |      264.00 |                   2.55 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                    | 880 |  4.27 |  -3.95 |   0.93 | ridge              |            2.62 |      264.00 |                   2.62 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                         | 880 |  3.80 |  -3.46 |   0.93 | ridge              |            2.65 |      264.00 |                   2.65 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                     | 880 |  3.34 |  -2.69 |   0.92 | ridge              |            2.66 |      264.00 |                   2.66 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                               | 880 |  3.44 |  -2.94 |   0.93 | ridge              |            2.68 |      264.00 |                   2.68 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless | 880 |  3.48 |  -3.06 |   0.93 | ridge              |            2.85 |      264.00 |                   2.85 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                            | 880 |  3.77 |  -3.41 |   0.92 | ridge              |            2.86 |      264.00 |                   2.86 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                       | 880 |  4.07 |  -3.68 |   0.91 | ridge              |            2.92 |      264.00 |                   2.92 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                     | 880 |  3.86 |  -3.38 |   0.91 | ridge              |            2.93 |      264.00 |                   2.93 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                         | 880 |  3.81 |  -3.38 |   0.92 | ridge              |            2.94 |      264.00 |                   2.94 |
| knmi_seamless                                                                                                                                                         | 880 |  3.22 |  -2.22 |   0.90 | ridge              |            2.96 |      264.00 |                   2.96 |
| metno_seamless                                                                                                                                                        | 880 |  3.22 |  -2.22 |   0.90 | ridge              |            2.96 |      264.00 |                   2.96 |
| best_match                                                                                                                                                            | 880 |  3.93 |  -3.31 |   0.91 | raw                |            4.13 |      264.00 |                   4.13 |
| gfs_hrrr                                                                                                                                                              | 880 |  3.93 |  -3.31 |   0.91 | raw                |            4.13 |      264.00 |                   4.13 |
| gfs_seamless                                                                                                                                                          | 880 |  3.93 |  -3.31 |   0.91 | raw                |            4.13 |      264.00 |                   4.13 |
| stack:icon_seamless=0.264+jma_seamless=0.094+ncep_nbm_conus=0.025                                                                                                     | 880 |  4.49 |  -4.18 |   0.91 | raw                |            4.64 |      264.00 |                   4.64 |
| gem_seamless                                                                                                                                                          | 880 |  4.03 |  -3.15 |   0.85 | raw                |            4.73 |      264.00 |                   4.73 |
| icon_seamless                                                                                                                                                         | 880 |  4.68 |  -4.28 |   0.89 | raw                |            4.86 |      264.00 |                   4.86 |
| jma_seamless                                                                                                                                                          | 880 |  4.64 |  -4.06 |   0.88 | raw                |            5.22 |      264.00 |                   5.22 |

### wind_mph

| candidate                                                                                                                                                             |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                               | 2684 |  3.01 |   2.97 |   0.65 | ridge              |            0.76 |      805.00 |                   0.81 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless | 2684 |  2.66 |   2.61 |   0.63 | ridge              |            0.77 |      805.00 |                   0.81 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                     | 2684 |  2.91 |   2.82 |   0.61 | ridge              |            0.79 |      805.00 |                   0.84 |
| knmi_seamless                                                                                                                                                         | 2684 |  3.09 |   3.00 |   0.59 | ridge              |            0.79 |      805.00 |                   0.86 |
| metno_seamless                                                                                                                                                        | 2684 |  3.09 |   3.00 |   0.59 | ridge              |            0.79 |      805.00 |                   0.86 |
| blend:knmi_seamless+ncep_nbm_conus                                                                                                                                    | 2684 |  2.83 |   2.74 |   0.60 | ridge              |            0.79 |      805.00 |                   0.83 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                            | 2684 |  3.01 |   2.95 |   0.60 | ridge              |            0.80 |      805.00 |                   0.85 |
| stack:knmi_seamless=0.262+metno_seamless=0.262+ncep_nbm_conus=0.542                                                                                                   | 2684 |  2.82 |   2.73 |   0.60 | ridge              |            0.80 |      805.00 |                   0.83 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                         | 2684 |  2.90 |   2.83 |   0.60 | ridge              |            0.80 |      805.00 |                   0.84 |
| stack:icon_seamless=0.264+jma_seamless=0.094+ncep_nbm_conus=0.025                                                                                                     | 2684 |  2.41 |   2.34 |   0.61 | ridge              |            0.81 |      805.00 |                   0.85 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                    | 2684 |  2.53 |   2.45 |   0.59 | ridge              |            0.81 |      805.00 |                   0.84 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                         | 2684 |  2.72 |   2.64 |   0.58 | ridge              |            0.82 |      805.00 |                   0.86 |
| gfs_seamless                                                                                                                                                          | 2684 |  3.26 |   3.19 |   0.56 | ridge              |            0.82 |      805.00 |                   0.88 |
| gfs_hrrr                                                                                                                                                              | 2684 |  3.26 |   3.19 |   0.56 | ridge              |            0.82 |      805.00 |                   0.88 |
| best_match                                                                                                                                                            | 2684 |  3.26 |   3.19 |   0.56 | ridge              |            0.82 |      805.00 |                   0.88 |
| jma_seamless                                                                                                                                                          | 2684 |  2.19 |   2.07 |   0.57 | ridge              |            0.82 |      805.00 |                   0.87 |
| stack:knmi_seamless=0.091+metno_seamless=0.091+ncep_nbm_conus=0.814                                                                                                   | 2684 |  2.70 |   2.57 |   0.57 | ridge              |            0.82 |      805.00 |                   0.85 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                       | 2684 |  2.44 |   2.35 |   0.59 | ridge              |            0.82 |      805.00 |                   0.86 |
| icon_seamless                                                                                                                                                         | 2684 |  2.52 |   2.42 |   0.59 | ridge              |            0.83 |      805.00 |                   0.88 |
| ncep_nbm_conus                                                                                                                                                        | 2684 |  2.65 |   2.48 |   0.54 | ridge              |            0.84 |      805.00 |                   0.87 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                     | 2684 |  2.45 |   2.32 |   0.55 | ridge              |            0.84 |      805.00 |                   0.87 |
| gem_seamless                                                                                                                                                          | 2684 |  2.33 |   2.16 |   0.51 | ridge              |            0.87 |      805.00 |                   0.91 |

## Regional skill — KHIE, Whitefield NH, every season

Ranks models with 13k hours and two winters; the site record above decides. KHIE is 16 km east and is not this hollow: over the hours both stations recorded, temperature correlates 0.88 and dew point 0.92, but wind only 0.57.

### dewpoint_f

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14238 |  1.97 |   0.80 |   2.64 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14238 |  1.99 |   0.44 |   2.63 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14238 |  2.02 |   0.62 |   2.73 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14238 |  2.04 |   0.89 |   2.69 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14238 |  2.06 |   0.27 |   2.77 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14238 |  2.08 |   0.96 |   2.74 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14238 |  2.10 |   0.50 |   2.74 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14238 |  2.10 |   0.93 |   2.89 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14238 |  2.17 |   1.22 |   2.97 |
| ncep_nbm_conus                                                                | 14101 |  2.19 |   0.21 |   2.86 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14238 |  2.24 |   0.60 |   2.93 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14238 |  2.28 |   1.24 |   3.16 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14238 |  2.36 |   1.56 |   3.23 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14238 |  2.38 |   1.65 |   3.06 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14238 |  2.48 |   1.72 |   3.39 |
| gem_seamless                                                                  | 14238 |  2.51 |   0.32 |   3.42 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14238 |  2.54 |   1.47 |   3.42 |
| knmi_seamless                                                                 | 14238 |  2.55 |   1.33 |   3.42 |
| metno_seamless                                                                | 14238 |  2.55 |   1.33 |   3.42 |
| best_match                                                                    | 14238 |  2.74 |   0.79 |   3.56 |
| gfs_hrrr                                                                      | 14238 |  2.74 |   0.79 |   3.56 |
| gfs_seamless                                                                  | 14238 |  2.74 |   0.79 |   3.56 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14238 |  2.83 |   2.23 |   3.67 |
| icon_seamless                                                                 | 14238 |  3.07 |   2.24 |   4.18 |
| jma_seamless                                                                  | 14238 |  3.32 |   1.98 |   4.40 |
| ecmwf_ifs025                                                                  | 14238 |  3.33 |   2.76 |   4.26 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14238 |  3.60 |   3.18 |   4.55 |
| ukmo_seamless                                                                 | 14238 |  3.68 |   2.68 |   4.86 |
| ecmwf_aifs025_single                                                          | 14238 |  3.98 |   3.61 |   4.99 |
| meteofrance_seamless                                                          | 14238 |  7.32 |   7.12 |   8.40 |

### gust_mph

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| gem_seamless                                                                  | 14127 |  4.58 |   3.02 |   6.55 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14127 |  4.75 |   3.44 |   6.21 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14127 |  5.24 |   4.27 |   6.61 |
| ncep_nbm_conus                                                                | 13993 |  5.30 |   3.88 |   6.70 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14127 |  5.77 |   4.86 |   7.10 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14127 |  5.85 |   5.07 |   7.19 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14127 |  5.85 |   4.89 |   7.30 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14127 |  5.97 |   5.13 |   7.28 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14127 |  6.10 |   5.23 |   7.68 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14127 |  6.24 |   5.28 |   7.52 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14127 |  6.49 |   5.77 |   7.76 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14127 |  6.57 |   5.95 |   7.85 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14127 |  6.61 |   5.80 |   7.92 |
| best_match                                                                    | 14127 |  6.68 |   5.91 |   8.63 |
| gfs_seamless                                                                  | 14127 |  6.68 |   5.91 |   8.63 |
| gfs_hrrr                                                                      | 14127 |  6.68 |   5.91 |   8.63 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14127 |  6.84 |   6.08 |   8.08 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14127 |  7.06 |   6.53 |   8.42 |
| ukmo_seamless                                                                 | 14127 |  7.45 |   6.65 |   8.86 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14127 |  7.51 |   7.13 |   8.97 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14127 |  7.62 |   7.04 |   8.84 |
| icon_seamless                                                                 | 14127 |  8.25 |   7.68 |   9.73 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14127 |  8.69 |   8.35 |  10.12 |
| metno_seamless                                                                | 14127 |  8.90 |   8.47 |  10.31 |
| knmi_seamless                                                                 | 14127 |  8.90 |   8.47 |  10.31 |
| meteofrance_seamless                                                          | 14127 | 10.11 |   9.68 |  12.03 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14127 | 13.77 |  13.69 |  15.45 |
| ecmwf_ifs025                                                                  | 14127 | 13.77 |  13.69 |  15.45 |

### humidity_pct

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14238 |  7.08 |  -0.11 |   9.16 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14238 |  7.14 |   1.41 |   9.33 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14238 |  7.36 |  -0.83 |   9.59 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14238 |  7.60 |  -1.58 |   9.87 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14238 |  7.68 |  -2.11 |  10.12 |
| ncep_nbm_conus                                                                | 14101 |  7.68 |  -1.12 |  10.13 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14238 |  8.29 |  -3.00 |  10.94 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14238 |  8.33 |  -2.60 |  10.96 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14238 |  8.48 |  -2.77 |  11.07 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14238 |  8.65 |  -2.65 |  11.17 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14238 |  8.69 |  -2.07 |  11.02 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14238 |  8.71 |  -2.97 |  11.47 |
| ukmo_seamless                                                                 | 14238 |  8.76 |   3.85 |  11.70 |
| icon_seamless                                                                 | 14238 |  8.83 |  -3.10 |  11.83 |
| metno_seamless                                                                | 14238 |  8.90 |  -1.90 |  11.76 |
| knmi_seamless                                                                 | 14238 |  8.90 |  -1.90 |  11.76 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14238 |  8.90 |  -2.65 |  11.35 |
| jma_seamless                                                                  | 14238 |  9.01 |   2.95 |  11.79 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14238 |  9.12 |  -3.36 |  11.80 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14238 |  9.70 |  -1.86 |  12.71 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14238 |  9.72 |  -3.15 |  12.38 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14238 |  9.77 |  -2.78 |  12.59 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14238 |  9.89 |  -0.41 |  12.72 |
| ecmwf_aifs025_single                                                          | 14238 |  9.90 |  -1.30 |  12.83 |
| ecmwf_ifs025                                                                  | 14238 | 10.33 |   0.47 |  13.23 |
| gem_seamless                                                                  | 14238 | 11.02 |  -4.76 |  15.08 |
| gfs_hrrr                                                                      | 14238 | 11.83 |  -4.16 |  15.05 |
| gfs_seamless                                                                  | 14238 | 11.83 |  -4.16 |  15.05 |
| best_match                                                                    | 14238 | 11.83 |  -4.16 |  15.05 |
| meteofrance_seamless                                                          | 14238 | 11.88 |   2.49 |  14.84 |

### temp_f

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14238 |  3.09 |   1.14 |   4.06 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14238 |  3.10 |   1.57 |   4.18 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14238 |  3.12 |   1.39 |   4.16 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14238 |  3.15 |   1.59 |   4.30 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14238 |  3.16 |   1.42 |   4.27 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14238 |  3.19 |   1.43 |   4.30 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14238 |  3.22 |   1.41 |   4.37 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14238 |  3.23 |   1.62 |   4.40 |
| ncep_nbm_conus                                                                | 14101 |  3.27 |   0.42 |   4.13 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14238 |  3.30 |   1.20 |   4.43 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14238 |  3.33 |   1.68 |   4.48 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14238 |  3.35 |   0.72 |   4.30 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14238 |  3.36 |   1.88 |   4.62 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14238 |  3.38 |   1.84 |   4.52 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14238 |  3.40 |   1.56 |   4.50 |
| gfs_hrrr                                                                      | 14238 |  3.40 |   1.87 |   4.53 |
| gfs_seamless                                                                  | 14238 |  3.40 |   1.87 |   4.53 |
| best_match                                                                    | 14238 |  3.40 |   1.87 |   4.53 |
| metno_seamless                                                                | 14238 |  3.44 |   1.85 |   4.72 |
| knmi_seamless                                                                 | 14238 |  3.44 |   1.85 |   4.72 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14238 |  3.54 |   2.39 |   4.98 |
| jma_seamless                                                                  | 14238 |  3.63 |   0.62 |   4.82 |
| gem_seamless                                                                  | 14238 |  3.75 |   1.96 |   5.40 |
| ukmo_seamless                                                                 | 14238 |  3.81 |   1.03 |   4.98 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14238 |  3.95 |   2.74 |   5.70 |
| ecmwf_ifs025                                                                  | 14238 |  4.12 |   2.40 |   5.78 |
| icon_seamless                                                                 | 14238 |  4.16 |   3.23 |   5.77 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14238 |  4.34 |   3.14 |   6.16 |
| ecmwf_aifs025_single                                                          | 14238 |  4.80 |   3.87 |   6.71 |
| meteofrance_seamless                                                          | 14238 |  6.42 |   6.07 |   8.31 |

### wind_mph

| candidate                                                                     |     n |   mae |   bias |   rmse |
|:------------------------------------------------------------------------------|------:|------:|-------:|-------:|
| ncep_nbm_conus                                                                | 13993 |  2.10 |   0.09 |   3.16 |
| blend:gem_seamless+ncep_nbm_conus                                             | 14127 |  2.27 |   0.17 |   3.00 |
| blend:icon_seamless+ncep_nbm_conus                                            | 14127 |  2.30 |   0.52 |   2.97 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 | 14127 |  2.34 |   0.69 |   2.97 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               | 14127 |  2.35 |   0.43 |   2.97 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                | 14127 |  2.37 |   0.54 |   2.95 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              | 14127 |  2.38 |   0.62 |   3.01 |
| blend:ncep_nbm_conus+ukmo_seamless                                            | 14127 |  2.41 |   0.50 |   3.09 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   | 14127 |  2.43 |   0.62 |   3.01 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14127 |  2.44 |   0.65 |   3.04 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    | 14127 |  2.46 |   0.88 |   3.06 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   | 14127 |  2.47 |   0.92 |   3.03 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         | 14127 |  2.49 |   0.77 |   3.02 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless | 14127 |  2.52 |   0.99 |   3.10 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       | 14127 |  2.52 |   1.13 |   3.07 |
| icon_seamless                                                                 | 14127 |  2.61 |   0.95 |   3.18 |
| gem_seamless                                                                  | 14127 |  2.62 |   0.26 |   3.31 |
| jma_seamless                                                                  | 14127 |  2.66 |   0.31 |   3.30 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    | 14127 |  2.70 |   1.42 |   3.23 |
| metno_seamless                                                                | 14127 |  2.78 |   1.49 |   3.43 |
| knmi_seamless                                                                 | 14127 |  2.78 |   1.49 |   3.43 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          | 14127 |  2.79 |   1.51 |   3.41 |
| gfs_hrrr                                                                      | 14127 |  2.80 |   1.28 |   3.43 |
| best_match                                                                    | 14127 |  2.80 |   1.28 |   3.43 |
| gfs_seamless                                                                  | 14127 |  2.80 |   1.28 |   3.43 |
| ukmo_seamless                                                                 | 14127 |  2.85 |   0.91 |   3.48 |
| ecmwf_aifs025_single                                                          | 14127 |  2.93 |   1.64 |   3.64 |
| meteofrance_seamless                                                          | 14127 |  3.07 |  -0.61 |   3.90 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       | 14127 |  3.10 |   2.13 |   3.82 |
| ecmwf_ifs025                                                                  | 14127 |  3.37 |   2.61 |   4.17 |

## Regional MAE by season (temperature)

| candidate                                                                     |   fall |   spring |   summer |   winter |
|:------------------------------------------------------------------------------|-------:|---------:|---------:|---------:|
| best_match                                                                    |   3.52 |     3.05 |     3.51 |     3.54 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025                                       |   4.71 |     3.67 |     4.34 |     4.74 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless                          |   4.29 |     3.34 |     3.95 |     4.32 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless    |   3.82 |     3.02 |     3.61 |     3.75 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless         |   3.41 |     2.85 |     3.28 |     3.16 |
| blend:gem_seamless+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus   |   3.42 |     2.72 |     3.21 |     3.18 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                |   3.38 |     2.87 |     3.16 |     3.17 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus   |   3.46 |     3.02 |     3.11 |     3.38 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                               |   3.59 |     3.04 |     3.25 |     3.68 |
| blend:gem_seamless+metno_seamless+ncep_nbm_conus                              |   3.55 |     2.85 |     3.19 |     3.26 |
| blend:gem_seamless+ncep_nbm_conus                                             |   3.64 |     3.04 |     3.17 |     3.32 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus       |   3.32 |     2.70 |     3.23 |     3.06 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                    |   3.25 |     2.88 |     3.22 |     3.10 |
| blend:gfs_hrrr+ncep_nbm_conus                                                 |   3.27 |     2.87 |     3.14 |     2.98 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless |   3.58 |     2.93 |     3.36 |     3.44 |
| blend:icon_seamless+ncep_nbm_conus                                            |   3.57 |     3.17 |     3.21 |     3.71 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              |   3.62 |     3.15 |     3.33 |     3.52 |
| blend:ncep_nbm_conus+ukmo_seamless                                            |   3.68 |     3.13 |     3.33 |     3.11 |
| ecmwf_aifs025_single                                                          |   5.12 |     4.07 |     4.94 |     5.14 |
| ecmwf_ifs025                                                                  |   4.54 |     3.54 |     3.96 |     4.56 |
| gem_seamless                                                                  |   3.97 |     3.44 |     3.64 |     4.06 |
| gfs_hrrr                                                                      |   3.52 |     3.05 |     3.51 |     3.54 |
| gfs_seamless                                                                  |   3.52 |     3.05 |     3.51 |     3.54 |
| icon_seamless                                                                 |   4.18 |     3.90 |     3.85 |     5.16 |
| jma_seamless                                                                  |   3.52 |     3.92 |     3.28 |     4.02 |
| knmi_seamless                                                                 |   3.73 |     2.88 |     3.55 |     3.57 |
| meteofrance_seamless                                                          |   7.01 |     5.21 |     6.08 |     7.95 |
| metno_seamless                                                                |   3.73 |     2.88 |     3.55 |     3.57 |
| ncep_nbm_conus                                                                |   3.68 |     3.12 |     3.09 |     3.07 |
| ukmo_seamless                                                                 |   4.14 |     3.46 |     3.92 |     3.49 |

## MAE by lead time, days 1-7 (previous-runs, site)

### gust_mph

| model                |    1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|-----:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           | 6.77 |   3.66 |   4.05 |   4.21 |   4.62 |   4.98 |   4.82 |
| gem_seamless         | 4.02 |   3.75 |   3.96 |   4.17 |   4.54 |   4.63 |   4.90 |
| gfs_hrrr             | 6.77 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 6.77 |   3.66 |   4.05 |   4.21 |   4.62 |   4.98 |   4.82 |
| icon_seamless        | 4.81 |   5.00 |   5.01 |   5.44 |   5.63 |   6.57 | nan    |
| meteofrance_seamless | 4.90 |   4.78 |   5.12 | nan    | nan    | nan    | nan    |
| ncep_nbm_conus       | 3.35 |   3.58 |   3.80 |   3.89 |   3.89 |   3.95 |   3.86 |
| ukmo_seamless        | 4.51 |   4.68 |   4.80 |   4.80 |   4.77 |   5.55 | nan    |

### humidity_pct

| model                |     1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|------:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           |  8.25 |  11.23 |  11.69 |  12.04 |  12.74 |  14.87 |  15.94 |
| ecmwf_aifs025_single |  7.07 |   8.01 |   9.09 |   9.41 |   9.69 |  10.55 |  11.39 |
| ecmwf_ifs025         |  9.39 |  10.21 |  10.88 |  10.69 |  11.20 |  13.03 |  13.30 |
| gem_seamless         |  9.26 |  12.62 |  11.10 |  11.66 |  12.35 |  12.28 |  13.22 |
| gfs_hrrr             |  8.25 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         |  8.25 |  11.23 |  11.69 |  12.04 |  12.74 |  14.87 |  15.94 |
| icon_seamless        | 10.49 |  10.98 |  11.02 |  11.76 |  11.90 |  12.72 | nan    |
| jma_seamless         | 14.54 |  14.68 |  15.33 |  15.94 |  15.66 |  16.10 |  15.11 |
| knmi_seamless        |  9.42 |  10.18 |  10.78 |  10.97 |  11.74 |  13.51 |  13.73 |
| meteofrance_seamless | 10.34 |  10.84 |  11.98 | nan    | nan    | nan    | nan    |
| metno_seamless       |  9.42 |  10.18 |  10.78 |  10.97 |  11.74 |  13.51 |  13.73 |
| ncep_nbm_conus       | 11.60 |  11.96 |  12.81 |  13.00 |  13.30 |  14.45 |  15.24 |
| ukmo_seamless        | 14.88 |  15.85 |  16.94 |  17.65 |  17.70 |  18.49 | nan    |

### temp_f

| model                |    1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|-----:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           | 3.19 |   4.05 |   4.29 |   4.55 |   5.07 |   5.65 |   6.67 |
| ecmwf_aifs025_single | 3.06 |   3.14 |   3.43 |   3.59 |   3.64 |   4.03 |   4.32 |
| ecmwf_ifs025         | 3.14 |   3.45 |   3.69 |   4.00 |   4.23 |   5.07 |   5.20 |
| gem_seamless         | 4.23 |   6.15 |   4.15 |   4.66 |   5.10 |   5.76 |   6.69 |
| gfs_hrrr             | 3.19 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 3.19 |   4.05 |   4.29 |   4.55 |   5.07 |   5.65 |   6.67 |
| icon_seamless        | 4.91 |   5.01 |   4.93 |   5.09 |   5.16 |   6.20 | nan    |
| jma_seamless         | 4.89 |   5.17 |   5.42 |   5.68 |   5.78 |   6.35 |   7.81 |
| knmi_seamless        | 3.34 |   3.58 |   3.73 |   4.21 |   4.43 |   5.32 |   5.33 |
| meteofrance_seamless | 3.08 |   3.41 |   3.72 | nan    | nan    | nan    | nan    |
| metno_seamless       | 3.34 |   3.58 |   3.73 |   4.21 |   4.43 |   5.32 |   5.33 |
| ncep_nbm_conus       | 4.22 |   4.33 |   4.60 |   4.83 |   5.23 |   5.80 |   6.52 |
| ukmo_seamless        | 5.04 |   5.14 |   5.01 |   5.08 |   5.63 |   5.62 | nan    |

### wind_mph

| model                |    1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|-----:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           | 4.16 |   2.42 |   2.43 |   2.49 |   2.54 |   2.51 |   2.34 |
| ecmwf_aifs025_single | 3.39 |   3.38 |   3.35 |   3.33 |   3.36 |   3.54 |   3.43 |
| ecmwf_ifs025         | 3.55 |   3.61 |   3.47 |   3.67 |   3.77 |   3.66 |   3.76 |
| gem_seamless         | 2.48 |   2.02 |   1.93 |   1.95 |   1.97 |   1.96 |   1.97 |
| gfs_hrrr             | 4.16 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 4.16 |   2.42 |   2.43 |   2.49 |   2.54 |   2.51 |   2.34 |
| icon_seamless        | 2.55 |   2.64 |   2.61 |   2.75 |   2.72 |   3.13 | nan    |
| jma_seamless         | 2.22 |   2.28 |   2.34 |   2.33 |   2.39 |   2.36 |   2.29 |
| knmi_seamless        | 3.24 |   3.28 |   3.24 |   3.39 |   3.56 |   3.39 |   3.55 |
| meteofrance_seamless | 1.52 |   1.51 |   1.59 | nan    | nan    | nan    | nan    |
| metno_seamless       | 3.24 |   3.28 |   3.24 |   3.39 |   3.56 |   3.39 |   3.55 |
| ncep_nbm_conus       | 2.75 |   2.86 |   2.94 |   2.97 |   2.75 |   2.66 |   2.41 |
| ukmo_seamless        | 2.84 |   2.95 |   2.90 |   2.85 |   2.80 |   3.17 | nan    |
