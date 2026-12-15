# Source bake-off — Bear Paw Lodge (44.3206, -71.7439)

Site actuals: Ecowitt hourly means, 2025-08-18 to 2026-12-15.
Day-0 = archived freshest-run forecasts (Open-Meteo Historical Forecast API).

## Source in use, per variable

| variable | source |
|---|---|
| dewpoint_f | blend of ecmwf_aifs025_single, ecmwf_ifs025, gem_seamless, gfs_hrrr, gfs_seamless, icon_seamless, jma_seamless, knmi_seamless, meteofrance_seamless, metno_seamless, ukmo_seamless |
| gust_mph | blend of knmi_seamless, metno_seamless, ncep_nbm_conus |
| humidity_pct | weighted blend of ecmwf_aifs025_single (0.33), ecmwf_ifs025 (0.21), gfs_hrrr (0.14), gfs_seamless (0.14), icon_seamless (0.13), meteofrance_seamless (0.00) |
| precip_in | best_match |
| pressure_abs_hpa | blend of icon_seamless, knmi_seamless, metno_seamless, ncep_nbm_conus, ukmo_seamless |
| temp_f | ncep_nbm_conus |
| wind_mph | blend of gfs_hrrr, gfs_seamless, knmi_seamless, metno_seamless, ncep_nbm_conus |

## Site skill, shortlisted candidates (lower MAE = better)

### dewpoint_f

| candidate                                                                                                                                                                                 |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| stack:ecmwf_ifs025=0.085+gem_seamless=0.143+gfs_hrrr=0.027+gfs_seamless=0.027+icon_seamless=0.045+knmi_seamless=0.066+meteofrance_seamless=0.075+metno_seamless=0.066+ukmo_seamless=0.045 | 1219 |  1.83 |  -1.29 |   0.98 | bias               |            1.29 |      366.00 |                   1.29 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                           | 1219 |  1.67 |  -1.17 |   0.98 | bias               |            1.30 |      366.00 |                   1.31 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                     | 1219 |  1.87 |  -1.37 |   0.98 | bias               |            1.31 |      366.00 |                   1.30 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                                                                                                                            | 1219 |  1.92 |  -1.60 |   0.98 | bias               |            1.32 |      366.00 |                   1.30 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                               | 1219 |  1.68 |  -0.89 |   0.97 | bias               |            1.34 |      366.00 |                   1.34 |
| blend:gem_seamless+gfs_hrrr+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 1219 |  1.84 |  -1.34 |   0.97 | bias               |            1.35 |      366.00 |                   1.34 |
| stack:ecmwf_aifs025_single=0.058+gem_seamless=0.073+gfs_hrrr=0.062+gfs_seamless=0.062+icon_seamless=0.123+jma_seamless=0.073+meteofrance_seamless=0.14+ncep_nbm_conus=0.425               | 1219 |  1.50 |  -0.79 |   0.98 | bias               |            1.35 |      366.00 |                   1.34 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                           | 1219 |  1.68 |  -0.95 |   0.97 | bias               |            1.36 |      366.00 |                   1.38 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                     | 1219 |  2.23 |  -1.90 |   0.98 | bias               |            1.37 |      366.00 |                   1.34 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                         | 1219 |  1.68 |  -0.95 |   0.97 | bias               |            1.39 |      366.00 |                   1.41 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                        | 1219 |  1.62 |  -0.92 |   0.97 | bias               |            1.40 |      366.00 |                   1.43 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                             | 1219 |  1.91 |  -1.11 |   0.97 | bias               |            1.41 |      366.00 |                   1.42 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                          | 1219 |  2.02 |  -1.21 |   0.97 | bias               |            1.42 |      366.00 |                   1.42 |
| stack:ecmwf_ifs025=0.056+gfs_hrrr=0.015+gfs_seamless=0.015+icon_seamless=0.161+jma_seamless=0.013+knmi_seamless=0.047+metno_seamless=0.047                                                | 1219 |  1.97 |  -1.43 |   0.97 | bias               |            1.48 |      366.00 |                   1.51 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                             | 1219 |  2.03 |  -1.57 |   0.97 | bias               |            1.50 |      366.00 |                   1.47 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 1219 |  2.07 |  -1.59 |   0.97 | bias               |            1.51 |      366.00 |                   1.50 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                                         | 1219 |  1.83 |  -0.72 |   0.96 | bias               |            1.56 |      366.00 |                   1.59 |
| stack:ecmwf_aifs025_single=0.328+ecmwf_ifs025=0.212+gfs_hrrr=0.144+gfs_seamless=0.144+icon_seamless=0.127+meteofrance_seamless=0.002                                                      | 1219 |  2.22 |  -1.88 |   0.97 | bias               |            1.59 |      366.00 |                   1.60 |
| ncep_nbm_conus                                                                                                                                                                            | 1219 |  1.60 |  -0.23 |   0.96 | ridge              |            1.65 |      366.00 |                   1.63 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                                | 1219 |  2.44 |  -2.01 |   0.96 | bias               |            1.66 |      366.00 |                   1.63 |
| icon_seamless                                                                                                                                                                             | 1219 |  2.21 |  -1.61 |   0.97 | ridge              |            1.70 |      366.00 |                   1.73 |
| blend:ncep_nbm_conus+ukmo_seamless                                                                                                                                                        | 1219 |  2.24 |  -1.01 |   0.96 | bias               |            1.70 |      366.00 |                   1.67 |
| stack:ecmwf_aifs025_single=0.304+ecmwf_ifs025=0.455+meteofrance_seamless=0.186+ncep_nbm_conus=0.117                                                                                       | 1219 |  1.90 |  -0.91 |   0.96 | bias               |            1.71 |      366.00 |                   1.73 |
| gem_seamless                                                                                                                                                                              | 1219 |  2.34 |  -1.66 |   0.96 | bias               |            1.74 |      366.00 |                   1.74 |
| knmi_seamless                                                                                                                                                                             | 1219 |  2.18 |  -0.96 |   0.95 | bias               |            1.78 |      366.00 |                   1.81 |
| ecmwf_ifs025                                                                                                                                                                              | 1219 |  2.31 |  -1.24 |   0.95 | bias               |            1.94 |      366.00 |                   1.96 |
| ecmwf_aifs025_single                                                                                                                                                                      | 1219 |  2.33 |  -1.51 |   0.95 | bias               |            2.09 |      366.00 |                   2.11 |
| best_match                                                                                                                                                                                | 1219 |  3.40 |  -2.90 |   0.94 | bias               |            2.16 |      366.00 |                   2.15 |
| gfs_hrrr                                                                                                                                                                                  | 1219 |  3.40 |  -2.90 |   0.94 | bias               |            2.16 |      366.00 |                   2.15 |
| gfs_seamless                                                                                                                                                                              | 1219 |  3.40 |  -2.90 |   0.94 | bias               |            2.16 |      366.00 |                   2.15 |
| ukmo_seamless                                                                                                                                                                             | 1219 |  3.49 |  -1.79 |   0.93 | bias               |            2.41 |      366.00 |                   2.39 |
| meteofrance_seamless                                                                                                                                                                      | 1219 |  2.33 |   0.46 |   0.95 | bias               |            2.54 |      366.00 |                   2.57 |
| jma_seamless                                                                                                                                                                              | 1219 |  2.76 |  -0.00 |   0.90 | raw                |            2.54 |      366.00 |                   2.48 |

### gust_mph

| candidate                                                                                                                                                                                 |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| stack:ecmwf_aifs025_single=0.304+ecmwf_ifs025=0.455+meteofrance_seamless=0.186+ncep_nbm_conus=0.117                                                                                       | 3023 |  5.92 |   5.77 |   0.83 | ridge              |            2.10 |      907.00 |                   2.34 |
| stack:ecmwf_ifs025=0.085+gem_seamless=0.143+gfs_hrrr=0.027+gfs_seamless=0.027+icon_seamless=0.045+knmi_seamless=0.066+meteofrance_seamless=0.075+metno_seamless=0.066+ukmo_seamless=0.045 | 3023 |  4.55 |   4.18 |   0.80 | ridge              |            2.15 |      907.00 |                   2.41 |
| stack:ecmwf_aifs025_single=0.058+gem_seamless=0.073+gfs_hrrr=0.062+gfs_seamless=0.062+icon_seamless=0.123+jma_seamless=0.073+meteofrance_seamless=0.14+ncep_nbm_conus=0.425               | 3023 |  3.86 |   3.18 |   0.81 | ridge              |            2.15 |      907.00 |                   2.48 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                     | 3023 |  4.73 |   4.38 |   0.79 | ridge              |            2.16 |      907.00 |                   2.42 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                                         | 3023 |  4.81 |   4.46 |   0.80 | ridge              |            2.16 |      907.00 |                   2.44 |
| stack:ecmwf_aifs025_single=0.328+ecmwf_ifs025=0.212+gfs_hrrr=0.144+gfs_seamless=0.144+icon_seamless=0.127+meteofrance_seamless=0.002                                                      | 3023 |  5.39 |   5.08 |   0.79 | ridge              |            2.17 |      907.00 |                   2.51 |
| stack:ecmwf_ifs025=0.056+gfs_hrrr=0.015+gfs_seamless=0.015+icon_seamless=0.161+jma_seamless=0.013+knmi_seamless=0.047+metno_seamless=0.047                                                | 3023 |  5.36 |   5.08 |   0.79 | ridge              |            2.18 |      907.00 |                   2.53 |
| blend:gem_seamless+gfs_hrrr+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 3023 |  4.30 |   3.74 |   0.78 | ridge              |            2.19 |      907.00 |                   2.51 |
| ncep_nbm_conus                                                                                                                                                                            | 3023 |  3.45 |   2.32 |   0.80 | ridge              |            2.19 |      907.00 |                   2.55 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                           | 3023 |  3.81 |   3.05 |   0.78 | ridge              |            2.21 |      907.00 |                   2.57 |
| ecmwf_ifs025                                                                                                                                                                              | 3023 |  7.11 |   6.99 |   0.81 | ridge              |            2.22 |      907.00 |                   2.42 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                               | 3023 |  4.04 |   3.38 |   0.77 | ridge              |            2.22 |      907.00 |                   2.61 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 3023 |  4.76 |   4.27 |   0.78 | ridge              |            2.23 |      907.00 |                   2.53 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                        | 3023 |  4.05 |   3.35 |   0.78 | ridge              |            2.23 |      907.00 |                   2.65 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                             | 3023 |  4.54 |   4.10 |   0.77 | ridge              |            2.25 |      907.00 |                   2.55 |
| knmi_seamless                                                                                                                                                                             | 3023 |  5.79 |   5.52 |   0.77 | ridge              |            2.26 |      907.00 |                   2.56 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                           | 3023 |  3.69 |   2.67 |   0.75 | ridge              |            2.30 |      907.00 |                   2.74 |
| meteofrance_seamless                                                                                                                                                                      | 3023 |  5.40 |   4.97 |   0.77 | ridge              |            2.31 |      907.00 |                   2.61 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                                                                                                                            | 3023 |  3.71 |   2.55 |   0.75 | ridge              |            2.31 |      907.00 |                   2.70 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                         | 3023 |  3.29 |   1.82 |   0.74 | ridge              |            2.33 |      907.00 |                   2.77 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                             | 3023 |  4.14 |   3.16 |   0.76 | ridge              |            2.34 |      907.00 |                   2.68 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                          | 3023 |  3.96 |   3.15 |   0.74 | ridge              |            2.38 |      907.00 |                   2.76 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                     | 3023 |  3.93 |   2.88 |   0.73 | ridge              |            2.39 |      907.00 |                   2.71 |
| blend:ncep_nbm_conus+ukmo_seamless                                                                                                                                                        | 3023 |  3.63 |   2.54 |   0.73 | ridge              |            2.42 |      907.00 |                   2.70 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                                | 3023 |  4.45 |   3.44 |   0.73 | ridge              |            2.43 |      907.00 |                   2.79 |
| icon_seamless                                                                                                                                                                             | 3023 |  5.07 |   4.37 |   0.72 | ridge              |            2.48 |      907.00 |                   2.95 |
| best_match                                                                                                                                                                                | 3023 |  5.15 |   4.00 |   0.68 | ridge              |            2.63 |      907.00 |                   3.03 |
| gfs_hrrr                                                                                                                                                                                  | 3023 |  5.15 |   4.00 |   0.68 | ridge              |            2.63 |      907.00 |                   3.03 |
| gfs_seamless                                                                                                                                                                              | 3023 |  5.15 |   4.00 |   0.68 | ridge              |            2.63 |      907.00 |                   3.03 |
| gem_seamless                                                                                                                                                                              | 3023 |  3.87 |   1.31 |   0.63 | ridge              |            2.70 |      907.00 |                   3.21 |
| ukmo_seamless                                                                                                                                                                             | 3023 |  4.20 |   2.75 |   0.62 | ridge              |            2.84 |      907.00 |                   3.16 |

### humidity_pct

| candidate                                                                                                                                                                                 |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| stack:ecmwf_aifs025_single=0.328+ecmwf_ifs025=0.212+gfs_hrrr=0.144+gfs_seamless=0.144+icon_seamless=0.127+meteofrance_seamless=0.002                                                      | 1219 |  5.30 |   2.37 |   0.90 | raw                |            4.36 |      366.00 |                   4.47 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 1219 |  5.68 |   2.37 |   0.89 | raw                |            4.38 |      366.00 |                   4.41 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                             | 1219 |  6.50 |   3.75 |   0.88 | raw                |            4.68 |      366.00 |                   4.71 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                                | 1219 |  6.26 |   2.21 |   0.88 | raw                |            4.78 |      366.00 |                   4.78 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                     | 1219 |  6.89 |   3.03 |   0.86 | raw                |            4.99 |      366.00 |                   5.00 |
| blend:gem_seamless+gfs_hrrr+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 1219 |  6.27 |   3.24 |   0.86 | raw                |            5.03 |      366.00 |                   5.03 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                     | 1219 |  6.51 |   3.25 |   0.86 | raw                |            5.05 |      366.00 |                   5.09 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                                                                                                                            | 1219 |  6.61 |   3.66 |   0.86 | raw                |            5.14 |      366.00 |                   5.18 |
| stack:ecmwf_aifs025_single=0.058+gem_seamless=0.073+gfs_hrrr=0.062+gfs_seamless=0.062+icon_seamless=0.123+jma_seamless=0.073+meteofrance_seamless=0.14+ncep_nbm_conus=0.425               | 1219 |  7.64 |   5.54 |   0.85 | ridge              |            5.58 |      366.00 |                   5.67 |
| stack:ecmwf_ifs025=0.085+gem_seamless=0.143+gfs_hrrr=0.027+gfs_seamless=0.027+icon_seamless=0.045+knmi_seamless=0.066+meteofrance_seamless=0.075+metno_seamless=0.066+ukmo_seamless=0.045 | 1219 |  6.58 |   2.97 |   0.84 | raw                |            5.61 |      366.00 |                   5.63 |
| ncep_nbm_conus                                                                                                                                                                            | 1219 | 10.07 |   8.40 |   0.81 | ridge              |            5.69 |      366.00 |                   5.70 |
| stack:ecmwf_aifs025_single=0.304+ecmwf_ifs025=0.455+meteofrance_seamless=0.186+ncep_nbm_conus=0.117                                                                                       | 1219 |  6.94 |   3.81 |   0.82 | ridge              |            5.78 |      366.00 |                   5.95 |
| ecmwf_aifs025_single                                                                                                                                                                      | 1219 |  7.12 |   3.80 |   0.82 | ridge              |            5.83 |      366.00 |                   6.04 |
| stack:ecmwf_ifs025=0.056+gfs_hrrr=0.015+gfs_seamless=0.015+icon_seamless=0.161+jma_seamless=0.013+knmi_seamless=0.047+metno_seamless=0.047                                                | 1219 |  6.68 |   3.72 |   0.86 | ridge              |            5.90 |      366.00 |                   6.05 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                        | 1219 |  8.64 |   6.73 |   0.85 | ridge              |            5.93 |      366.00 |                   5.98 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                                         | 1219 |  7.57 |   4.55 |   0.80 | ridge              |            5.99 |      366.00 |                   6.12 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                           | 1219 |  8.08 |   5.64 |   0.83 | ridge              |            6.01 |      366.00 |                   6.11 |
| ecmwf_ifs025                                                                                                                                                                              | 1219 |  7.58 |   2.99 |   0.78 | ridge              |            6.13 |      366.00 |                   6.28 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                           | 1219 |  7.54 |   4.83 |   0.81 | raw                |            6.31 |      366.00 |                   6.27 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                               | 1219 |  8.29 |   5.71 |   0.82 | ridge              |            6.61 |      366.00 |                   6.79 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                             | 1219 |  7.77 |   4.75 |   0.83 | ridge              |            6.71 |      366.00 |                   6.86 |
| knmi_seamless                                                                                                                                                                             | 1219 |  7.60 |   2.62 |   0.77 | ridge              |            6.72 |      366.00 |                   6.89 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                         | 1219 |  8.43 |   5.93 |   0.80 | raw                |            7.02 |      366.00 |                   7.02 |
| best_match                                                                                                                                                                                | 1219 |  7.51 |  -0.89 |   0.84 | raw                |            7.25 |      366.00 |                   7.20 |
| gfs_hrrr                                                                                                                                                                                  | 1219 |  7.51 |  -0.89 |   0.84 | raw                |            7.25 |      366.00 |                   7.20 |
| gfs_seamless                                                                                                                                                                              | 1219 |  7.51 |  -0.89 |   0.84 | raw                |            7.25 |      366.00 |                   7.20 |
| gem_seamless                                                                                                                                                                              | 1219 |  8.76 |   3.46 |   0.75 | ridge              |            7.31 |      366.00 |                   7.47 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                          | 1219 |  8.98 |   6.17 |   0.82 | ridge              |            7.45 |      366.00 |                   7.46 |
| icon_seamless                                                                                                                                                                             | 1219 |  8.74 |   5.06 |   0.80 | ridge              |            7.72 |      366.00 |                   7.73 |
| blend:ncep_nbm_conus+ukmo_seamless                                                                                                                                                        | 1219 |  9.76 |   6.73 |   0.77 | ridge              |            8.14 |      366.00 |                   8.07 |
| meteofrance_seamless                                                                                                                                                                      | 1219 |  8.94 |   2.94 |   0.75 | ridge              |            8.48 |      366.00 |                   8.32 |
| ukmo_seamless                                                                                                                                                                             | 1219 | 12.60 |   5.05 |   0.63 | ridge              |           10.49 |      366.00 |                  10.10 |
| jma_seamless                                                                                                                                                                              | 1219 | 13.06 |   9.01 |   0.60 | ridge              |           10.68 |      366.00 |                  10.57 |

### precip_in

| candidate                                                                                                                                                                                 |    n |   mae |   bias |   corr |   corrected_method |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|-------------------:|----------------:|------------:|-----------------------:|
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                     | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| best_match                                                                                                                                                                                | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gfs_hrrr                                                                                                                                                                                  | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gfs_seamless                                                                                                                                                                              | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                                | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                                                                                                                            | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                             | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                     | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_ifs025=0.085+gem_seamless=0.143+gfs_hrrr=0.027+gfs_seamless=0.027+icon_seamless=0.045+knmi_seamless=0.066+meteofrance_seamless=0.075+metno_seamless=0.066+ukmo_seamless=0.045 | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_aifs025_single=0.058+gem_seamless=0.073+gfs_hrrr=0.062+gfs_seamless=0.062+icon_seamless=0.123+jma_seamless=0.073+meteofrance_seamless=0.14+ncep_nbm_conus=0.425               | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| ukmo_seamless                                                                                                                                                                             | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                           | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                          | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+gfs_hrrr+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                               | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:ncep_nbm_conus+ukmo_seamless                                                                                                                                                        | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                             | 3436 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                         | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_ifs025=0.056+gfs_hrrr=0.015+gfs_seamless=0.015+icon_seamless=0.161+jma_seamless=0.013+knmi_seamless=0.047+metno_seamless=0.047                                                | 3436 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                           | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| gem_seamless                                                                                                                                                                              | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                        | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_aifs025_single=0.328+ecmwf_ifs025=0.212+gfs_hrrr=0.144+gfs_seamless=0.144+icon_seamless=0.127+meteofrance_seamless=0.002                                                      | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| meteofrance_seamless                                                                                                                                                                      | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| icon_seamless                                                                                                                                                                             | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| ncep_nbm_conus                                                                                                                                                                            | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| jma_seamless                                                                                                                                                                              | 3436 |  0.00 |  -0.00 |    nan |                nan |             nan |         nan |                    nan |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                                         | 3436 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| stack:ecmwf_aifs025_single=0.304+ecmwf_ifs025=0.455+meteofrance_seamless=0.186+ncep_nbm_conus=0.117                                                                                       | 3436 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| knmi_seamless                                                                                                                                                                             | 3436 |  0.00 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| ecmwf_ifs025                                                                                                                                                                              | 3436 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |
| ecmwf_aifs025_single                                                                                                                                                                      | 3436 |  0.01 |   0.00 |    nan |                nan |             nan |         nan |                    nan |

### pressure_abs_hpa

| candidate                                                                                                                                                                                 |     n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                             | 10608 |  1.42 |  -0.65 |   0.97 | bias               |            0.83 |     3183.00 |                   0.45 |
| ecmwf_ifs025                                                                                                                                                                              | 10608 |  1.33 |  -0.51 |   0.97 | bias               |            0.83 |     3183.00 |                   0.45 |
| stack:ecmwf_aifs025_single=0.304+ecmwf_ifs025=0.455+meteofrance_seamless=0.186+ncep_nbm_conus=0.117                                                                                       | 10608 |  1.30 |  -0.47 |   0.97 | bias               |            0.84 |     3183.00 |                   0.48 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                                         | 10608 |  1.32 |  -0.51 |   0.97 | bias               |            0.84 |     3183.00 |                   0.44 |
| knmi_seamless                                                                                                                                                                             | 10608 |  1.32 |  -0.51 |   0.97 | bias               |            0.84 |     3183.00 |                   0.44 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                     | 10608 |  1.46 |  -0.69 |   0.97 | bias               |            0.85 |     3183.00 |                   0.53 |
| stack:ecmwf_ifs025=0.085+gem_seamless=0.143+gfs_hrrr=0.027+gfs_seamless=0.027+icon_seamless=0.045+knmi_seamless=0.066+meteofrance_seamless=0.075+metno_seamless=0.066+ukmo_seamless=0.045 | 10608 |  1.35 |  -0.56 |   0.97 | bias               |            0.86 |     3183.00 |                   0.52 |
| stack:ecmwf_ifs025=0.056+gfs_hrrr=0.015+gfs_seamless=0.015+icon_seamless=0.161+jma_seamless=0.013+knmi_seamless=0.047+metno_seamless=0.047                                                | 10608 |  1.33 |  -0.53 |   0.97 | bias               |            0.87 |     3183.00 |                   0.52 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                          | 10608 |  1.54 |  -0.79 |   0.97 | bias               |            0.87 |     3183.00 |                   0.54 |
| ecmwf_aifs025_single                                                                                                                                                                      | 10608 |  1.35 |  -0.49 |   0.97 | bias               |            0.87 |     3183.00 |                   0.58 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                               | 10608 |  1.26 |  -0.45 |   0.97 | bias               |            0.87 |     3183.00 |                   0.56 |
| blend:gem_seamless+gfs_hrrr+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 10608 |  1.45 |  -0.67 |   0.97 | bias               |            0.87 |     3183.00 |                   0.54 |
| stack:ecmwf_aifs025_single=0.058+gem_seamless=0.073+gfs_hrrr=0.062+gfs_seamless=0.062+icon_seamless=0.123+jma_seamless=0.073+meteofrance_seamless=0.14+ncep_nbm_conus=0.425               | 10608 |  1.40 |  -0.61 |   0.97 | bias               |            0.88 |     3183.00 |                   0.60 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                           | 10608 |  1.23 |  -0.40 |   0.97 | bias               |            0.89 |     3183.00 |                   0.52 |
| jma_seamless                                                                                                                                                                              | 10608 |  1.44 |  -0.63 |   0.97 | bias               |            0.90 |     3183.00 |                   0.73 |
| meteofrance_seamless                                                                                                                                                                      | 10608 |  1.25 |  -0.34 |   0.97 | bias               |            0.93 |     3183.00 |                   0.63 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                           | 10608 |  1.20 |  -0.33 |   0.97 | bias               |            0.97 |     3183.00 |                   0.65 |
| icon_seamless                                                                                                                                                                             | 10608 |  1.25 |  -0.38 |   0.97 | bias               |            0.97 |     3183.00 |                   0.65 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                        | 10608 |  1.25 |  -0.38 |   0.97 | bias               |            0.97 |     3183.00 |                   0.65 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 10608 |  1.70 |  -0.95 |   0.97 | ridge              |            0.99 |     3183.00 |                   0.67 |
| gem_seamless                                                                                                                                                                              | 10608 |  1.18 |  -0.29 |   0.97 | bias               |            1.01 |     3183.00 |                   0.68 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                         | 10608 |  1.18 |  -0.29 |   0.97 | bias               |            1.01 |     3183.00 |                   0.68 |
| ukmo_seamless                                                                                                                                                                             | 10608 |  1.91 |  -1.20 |   0.97 | ridge              |            1.04 |     3183.00 |                   0.78 |
| blend:ncep_nbm_conus+ukmo_seamless                                                                                                                                                        | 10608 |  1.91 |  -1.20 |   0.97 | ridge              |            1.04 |     3183.00 |                   0.78 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                                | 10608 |  2.13 |  -1.39 |   0.97 | ridge              |            1.19 |     3183.00 |                   0.95 |
| gfs_seamless                                                                                                                                                                              | 10608 |  2.13 |  -1.39 |   0.97 | ridge              |            1.19 |     3183.00 |                   0.95 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                             | 10608 |  2.13 |  -1.39 |   0.97 | ridge              |            1.19 |     3183.00 |                   0.95 |
| best_match                                                                                                                                                                                | 10608 |  2.13 |  -1.39 |   0.97 | ridge              |            1.19 |     3183.00 |                   0.95 |
| gfs_hrrr                                                                                                                                                                                  | 10608 |  2.13 |  -1.39 |   0.97 | ridge              |            1.19 |     3183.00 |                   0.95 |
| stack:ecmwf_aifs025_single=0.328+ecmwf_ifs025=0.212+gfs_hrrr=0.144+gfs_seamless=0.144+icon_seamless=0.127+meteofrance_seamless=0.002                                                      | 10608 |  1.52 |  -0.75 |   0.97 | raw                |            1.37 |     3183.00 |                   1.15 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                                                                                                                            | 10608 |  1.60 |  -0.84 |   0.97 | raw                |            1.51 |     3183.00 |                   1.34 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                     | 10608 |  1.80 |  -1.07 |   0.97 | raw                |            1.71 |     3183.00 |                   1.57 |

### temp_f

| candidate                                                                                                                                                                                 |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| ncep_nbm_conus                                                                                                                                                                            | 1219 |  3.82 |  -3.38 |   0.94 | ridge              |            1.91 |      366.00 |                   1.88 |
| stack:ecmwf_aifs025_single=0.058+gem_seamless=0.073+gfs_hrrr=0.062+gfs_seamless=0.062+icon_seamless=0.123+jma_seamless=0.073+meteofrance_seamless=0.14+ncep_nbm_conus=0.425               | 1219 |  3.32 |  -2.91 |   0.95 | ridge              |            1.91 |      366.00 |                   1.87 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                             | 1219 |  3.50 |  -3.15 |   0.95 | ridge              |            1.94 |      366.00 |                   1.92 |
| stack:ecmwf_aifs025_single=0.304+ecmwf_ifs025=0.455+meteofrance_seamless=0.186+ncep_nbm_conus=0.117                                                                                       | 1219 |  2.77 |  -2.31 |   0.94 | ridge              |            1.96 |      366.00 |                   1.94 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                                                                                                                            | 1219 |  3.52 |  -3.08 |   0.94 | ridge              |            2.02 |      366.00 |                   1.97 |
| blend:gem_seamless+gfs_hrrr+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 1219 |  3.20 |  -2.63 |   0.94 | ridge              |            2.04 |      366.00 |                   1.99 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                           | 1219 |  3.32 |  -2.77 |   0.93 | ridge              |            2.05 |      366.00 |                   2.00 |
| stack:ecmwf_ifs025=0.085+gem_seamless=0.143+gfs_hrrr=0.027+gfs_seamless=0.027+icon_seamless=0.045+knmi_seamless=0.066+meteofrance_seamless=0.075+metno_seamless=0.066+ukmo_seamless=0.045 | 1219 |  3.10 |  -2.46 |   0.94 | ridge              |            2.07 |      366.00 |                   2.02 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                                | 1219 |  3.46 |  -3.07 |   0.94 | ridge              |            2.07 |      366.00 |                   2.05 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 1219 |  3.15 |  -2.63 |   0.94 | ridge              |            2.07 |      366.00 |                   2.05 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                     | 1219 |  3.16 |  -2.68 |   0.94 | ridge              |            2.08 |      366.00 |                   2.04 |
| stack:ecmwf_aifs025_single=0.328+ecmwf_ifs025=0.212+gfs_hrrr=0.144+gfs_seamless=0.144+icon_seamless=0.127+meteofrance_seamless=0.002                                                      | 1219 |  3.18 |  -2.86 |   0.95 | ridge              |            2.08 |      366.00 |                   2.07 |
| meteofrance_seamless                                                                                                                                                                      | 1219 |  2.53 |  -0.64 |   0.94 | raw                |            2.10 |      366.00 |                   2.10 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                         | 1219 |  3.66 |  -3.17 |   0.93 | ridge              |            2.11 |      366.00 |                   2.06 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                     | 1219 |  3.63 |  -3.22 |   0.93 | ridge              |            2.13 |      366.00 |                   2.10 |
| ecmwf_ifs025                                                                                                                                                                              | 1219 |  2.88 |  -2.33 |   0.93 | ridge              |            2.14 |      366.00 |                   2.14 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                               | 1219 |  3.48 |  -3.05 |   0.94 | ridge              |            2.17 |      366.00 |                   2.13 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                           | 1219 |  3.72 |  -3.30 |   0.94 | ridge              |            2.18 |      366.00 |                   2.14 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                                         | 1219 |  3.10 |  -2.43 |   0.93 | ridge              |            2.21 |      366.00 |                   2.18 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                             | 1219 |  3.43 |  -2.96 |   0.93 | ridge              |            2.32 |      366.00 |                   2.32 |
| ecmwf_aifs025_single                                                                                                                                                                      | 1219 |  3.23 |  -2.89 |   0.93 | ridge              |            2.33 |      366.00 |                   2.33 |
| blend:ncep_nbm_conus+ukmo_seamless                                                                                                                                                        | 1219 |  4.01 |  -3.67 |   0.91 | ridge              |            2.40 |      366.00 |                   2.38 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                        | 1219 |  3.82 |  -3.48 |   0.94 | ridge              |            2.42 |      366.00 |                   2.44 |
| best_match                                                                                                                                                                                | 1219 |  3.59 |  -2.91 |   0.93 | ridge              |            2.45 |      366.00 |                   2.46 |
| gfs_seamless                                                                                                                                                                              | 1219 |  3.59 |  -2.91 |   0.93 | ridge              |            2.45 |      366.00 |                   2.46 |
| gfs_hrrr                                                                                                                                                                                  | 1219 |  3.59 |  -2.91 |   0.93 | ridge              |            2.45 |      366.00 |                   2.46 |
| stack:ecmwf_ifs025=0.056+gfs_hrrr=0.015+gfs_seamless=0.015+icon_seamless=0.161+jma_seamless=0.013+knmi_seamless=0.047+metno_seamless=0.047                                                | 1219 |  3.34 |  -2.88 |   0.94 | ridge              |            2.46 |      366.00 |                   2.45 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                          | 1219 |  3.94 |  -3.63 |   0.93 | ridge              |            2.50 |      366.00 |                   2.52 |
| knmi_seamless                                                                                                                                                                             | 1219 |  3.04 |  -1.96 |   0.90 | ridge              |            2.61 |      366.00 |                   2.60 |
| gem_seamless                                                                                                                                                                              | 1219 |  3.84 |  -2.96 |   0.89 | ridge              |            2.79 |      366.00 |                   2.75 |
| jma_seamless                                                                                                                                                                              | 1219 |  4.14 |  -3.37 |   0.89 | ridge              |            3.39 |      366.00 |                   3.42 |
| icon_seamless                                                                                                                                                                             | 1219 |  4.05 |  -3.57 |   0.93 | ridge              |            3.55 |      366.00 |                   3.64 |
| ukmo_seamless                                                                                                                                                                             | 1219 |  4.69 |  -3.95 |   0.84 | ridge              |            3.64 |      366.00 |                   3.64 |

### wind_mph

| candidate                                                                                                                                                                                 |    n |   mae |   bias |   corr | corrected_method   |   corrected_mae |   holdout_n |   corrected_recent_mae |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----:|------:|-------:|-------:|:-------------------|----------------:|------------:|-----------------------:|
| stack:ecmwf_aifs025_single=0.328+ecmwf_ifs025=0.212+gfs_hrrr=0.144+gfs_seamless=0.144+icon_seamless=0.127+meteofrance_seamless=0.002                                                      | 3023 |  3.09 |   3.05 |   0.69 | ridge              |            0.80 |      907.00 |                   0.88 |
| stack:ecmwf_aifs025_single=0.304+ecmwf_ifs025=0.455+meteofrance_seamless=0.186+ncep_nbm_conus=0.117                                                                                       | 3023 |  2.86 |   2.79 |   0.69 | ridge              |            0.82 |      907.00 |                   0.86 |
| blend:ecmwf_aifs025_single+ecmwf_ifs025+gem_seamless+gfs_hrrr+gfs_seamless+icon_seamless+jma_seamless+knmi_seamless+meteofrance_seamless+metno_seamless+ukmo_seamless                     | 3023 |  2.67 |   2.62 |   0.67 | ridge              |            0.82 |      907.00 |                   0.90 |
| stack:ecmwf_ifs025=0.056+gfs_hrrr=0.015+gfs_seamless=0.015+icon_seamless=0.161+jma_seamless=0.013+knmi_seamless=0.047+metno_seamless=0.047                                                | 3023 |  2.82 |   2.77 |   0.67 | ridge              |            0.82 |      907.00 |                   0.91 |
| blend:gfs_hrrr+gfs_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 3023 |  3.03 |   2.98 |   0.67 | ridge              |            0.82 |      907.00 |                   0.92 |
| stack:ecmwf_ifs025=0.085+gem_seamless=0.143+gfs_hrrr=0.027+gfs_seamless=0.027+icon_seamless=0.045+knmi_seamless=0.066+meteofrance_seamless=0.075+metno_seamless=0.066+ukmo_seamless=0.045 | 3023 |  2.58 |   2.52 |   0.66 | ridge              |            0.83 |      907.00 |                   0.91 |
| blend:gem_seamless+gfs_hrrr+knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                   | 3023 |  2.83 |   2.77 |   0.66 | ridge              |            0.83 |      907.00 |                   0.92 |
| ecmwf_ifs025                                                                                                                                                                              | 3023 |  3.43 |   3.37 |   0.67 | ridge              |            0.83 |      907.00 |                   0.88 |
| stack:ecmwf_aifs025_single=0.058+gem_seamless=0.073+gfs_hrrr=0.062+gfs_seamless=0.062+icon_seamless=0.123+jma_seamless=0.073+meteofrance_seamless=0.14+ncep_nbm_conus=0.425               | 3023 |  2.47 |   2.39 |   0.66 | ridge              |            0.84 |      907.00 |                   0.93 |
| blend:knmi_seamless+metno_seamless+ncep_nbm_conus                                                                                                                                         | 3023 |  2.94 |   2.86 |   0.66 | ridge              |            0.84 |      907.00 |                   0.90 |
| blend:gem_seamless+icon_seamless+jma_seamless+metno_seamless+ncep_nbm_conus                                                                                                               | 3023 |  2.51 |   2.43 |   0.65 | ridge              |            0.85 |      907.00 |                   0.94 |
| blend:gfs_hrrr+ncep_nbm_conus                                                                                                                                                             | 3023 |  2.94 |   2.87 |   0.64 | ridge              |            0.85 |      907.00 |                   0.96 |
| blend:gem_seamless+knmi_seamless+ncep_nbm_conus                                                                                                                                           | 3023 |  2.66 |   2.56 |   0.65 | ridge              |            0.85 |      907.00 |                   0.93 |
| blend:gfs_hrrr+gfs_seamless+ncep_nbm_conus                                                                                                                                                | 3023 |  3.04 |   2.97 |   0.63 | ridge              |            0.85 |      907.00 |                   0.97 |
| blend:gem_seamless+gfs_seamless+ncep_nbm_conus                                                                                                                                            | 3023 |  2.71 |   2.62 |   0.64 | ridge              |            0.86 |      907.00 |                   0.97 |
| blend:icon_seamless+ncep_nbm_conus                                                                                                                                                        | 3023 |  2.58 |   2.49 |   0.63 | ridge              |            0.86 |      907.00 |                   0.97 |
| ecmwf_aifs025_single                                                                                                                                                                      | 3023 |  3.11 |   3.01 |   0.65 | ridge              |            0.86 |      907.00 |                   0.94 |
| knmi_seamless                                                                                                                                                                             | 3023 |  3.10 |   3.00 |   0.63 | ridge              |            0.87 |      907.00 |                   0.93 |
| blend:icon_seamless+knmi_seamless+metno_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                             | 3023 |  2.74 |   2.66 |   0.62 | ridge              |            0.87 |      907.00 |                   0.94 |
| blend:gem_seamless+icon_seamless+ncep_nbm_conus                                                                                                                                           | 3023 |  2.47 |   2.36 |   0.63 | ridge              |            0.87 |      907.00 |                   0.98 |
| blend:gem_seamless+gfs_hrrr+gfs_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                     | 3023 |  2.76 |   2.67 |   0.61 | ridge              |            0.87 |      907.00 |                   0.98 |
| ncep_nbm_conus                                                                                                                                                                            | 3023 |  2.75 |   2.57 |   0.62 | ridge              |            0.87 |      907.00 |                   0.96 |
| blend:gem_seamless+ncep_nbm_conus                                                                                                                                                         | 3023 |  2.48 |   2.34 |   0.62 | ridge              |            0.88 |      907.00 |                   0.97 |
| icon_seamless                                                                                                                                                                             | 3023 |  2.53 |   2.41 |   0.58 | ridge              |            0.89 |      907.00 |                   1.02 |
| jma_seamless                                                                                                                                                                              | 3023 |  2.20 |   2.06 |   0.61 | ridge              |            0.89 |      907.00 |                   1.00 |
| meteofrance_seamless                                                                                                                                                                      | 3023 |  1.54 |   1.18 |   0.58 | ridge              |            0.90 |      907.00 |                   0.98 |
| gfs_hrrr                                                                                                                                                                                  | 3023 |  3.27 |   3.17 |   0.58 | ridge              |            0.90 |      907.00 |                   1.05 |
| best_match                                                                                                                                                                                | 3023 |  3.27 |   3.17 |   0.58 | ridge              |            0.90 |      907.00 |                   1.05 |
| gfs_seamless                                                                                                                                                                              | 3023 |  3.27 |   3.17 |   0.58 | ridge              |            0.90 |      907.00 |                   1.05 |
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                                                                                                                                          | 3023 |  2.56 |   2.44 |   0.58 | ridge              |            0.90 |      907.00 |                   0.99 |
| blend:ncep_nbm_conus+ukmo_seamless                                                                                                                                                        | 3023 |  2.62 |   2.46 |   0.55 | ridge              |            0.92 |      907.00 |                   0.99 |
| gem_seamless                                                                                                                                                                              | 3023 |  2.32 |   2.11 |   0.55 | ridge              |            0.95 |      907.00 |                   1.09 |
| ukmo_seamless                                                                                                                                                                             | 3023 |  2.67 |   2.34 |   0.41 | ridge              |            1.01 |      907.00 |                   1.08 |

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
| blend:icon_seamless+ncep_nbm_conus+ukmo_seamless                              | 14581 |  2.47 |   1.69 |   3.38 |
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
| ecmwf_aifs025_single                                                          | 14581 |  3.97 |   3.59 |   4.98 |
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
| ecmwf_ifs025                                                                  | 14467 |  3.38 |   2.64 |   4.18 |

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
| best_match           | 6.91 |   3.82 |   4.26 |   4.59 |   4.96 |   5.26 |   5.52 |
| gem_seamless         | 4.30 |   3.86 |   4.11 |   4.18 |   4.72 |   5.02 |   5.24 |
| gfs_hrrr             | 6.91 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 6.91 |   3.82 |   4.26 |   4.59 |   4.96 |   5.26 |   5.52 |
| icon_seamless        | 4.84 |   5.00 |   5.20 |   5.54 |   5.85 |   6.59 | nan    |
| meteofrance_seamless | 5.08 |   4.95 |   5.27 | nan    | nan    | nan    | nan    |
| ncep_nbm_conus       | 3.40 |   3.63 |   3.83 |   4.01 |   3.95 |   4.09 |   3.97 |
| ukmo_seamless        | 4.66 |   4.88 |   5.09 |   5.12 |   5.01 |   5.67 | nan    |

### humidity_pct

| model                |     1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|------:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           |  8.09 |  10.76 |  10.90 |  11.09 |  11.67 |  13.55 |  14.61 |
| ecmwf_aifs025_single |  6.64 |   7.37 |   8.36 |   8.76 |   8.87 |   9.70 |  11.07 |
| ecmwf_ifs025         |  9.20 |   9.87 |  10.45 |  10.61 |  10.79 |  11.93 |  13.58 |
| gem_seamless         |  8.91 |  11.12 |  10.27 |  10.40 |  11.29 |  11.25 |  13.01 |
| gfs_hrrr             |  8.09 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         |  8.09 |  10.76 |  10.90 |  11.09 |  11.67 |  13.55 |  14.61 |
| icon_seamless        |  9.25 |   9.93 |  10.07 |  11.08 |  11.16 |  12.21 | nan    |
| jma_seamless         | 13.03 |  13.03 |  13.62 |  13.98 |  13.93 |  14.89 |  14.27 |
| knmi_seamless        |  8.99 |   9.54 |  10.13 |  10.69 |  11.11 |  12.33 |  13.79 |
| meteofrance_seamless |  9.92 |  10.38 |  11.22 | nan    | nan    | nan    | nan    |
| metno_seamless       |  8.99 |   9.54 |  10.13 |  10.69 |  11.11 |  12.33 |  13.79 |
| ncep_nbm_conus       | 10.67 |  11.02 |  11.95 |  11.90 |  12.42 |  13.53 |  14.17 |
| ukmo_seamless        | 13.49 |  14.72 |  15.73 |  16.46 |  16.20 |  16.90 | nan    |

### temp_f

| model                |    1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|-----:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           | 3.12 |   3.85 |   4.05 |   4.40 |   4.83 |   5.33 |   6.30 |
| ecmwf_aifs025_single | 2.90 |   2.93 |   3.22 |   3.43 |   3.50 |   3.88 |   4.06 |
| ecmwf_ifs025         | 3.05 |   3.32 |   3.49 |   3.78 |   4.16 |   4.85 |   5.03 |
| gem_seamless         | 4.22 |   5.89 |   3.95 |   4.53 |   4.87 |   5.33 |   6.29 |
| gfs_hrrr             | 3.12 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 3.12 |   3.85 |   4.05 |   4.40 |   4.83 |   5.33 |   6.30 |
| icon_seamless        | 4.23 |   4.39 |   4.33 |   4.62 |   4.96 |   6.00 | nan    |
| jma_seamless         | 4.48 |   4.70 |   4.92 |   5.19 |   5.49 |   6.07 |   7.20 |
| knmi_seamless        | 3.15 |   3.33 |   3.45 |   3.87 |   4.26 |   5.07 |   5.08 |
| meteofrance_seamless | 2.79 |   3.12 |   3.37 | nan    | nan    | nan    | nan    |
| metno_seamless       | 3.15 |   3.33 |   3.45 |   3.87 |   4.26 |   5.07 |   5.08 |
| ncep_nbm_conus       | 3.97 |   4.03 |   4.30 |   4.53 |   4.87 |   5.22 |   5.86 |
| ukmo_seamless        | 4.66 |   4.77 |   4.74 |   4.95 |   5.41 |   5.44 | nan    |

### wind_mph

| model                |    1 |      2 |      3 |      4 |      5 |      6 |      7 |
|:---------------------|-----:|-------:|-------:|-------:|-------:|-------:|-------:|
| best_match           | 4.18 |   2.49 |   2.49 |   2.59 |   2.65 |   2.60 |   2.53 |
| ecmwf_aifs025_single | 3.50 |   3.49 |   3.48 |   3.49 |   3.49 |   3.62 |   3.57 |
| ecmwf_ifs025         | 3.60 |   3.65 |   3.57 |   3.75 |   3.90 |   3.59 |   3.72 |
| gem_seamless         | 2.43 |   2.00 |   1.97 |   1.97 |   2.04 |   2.07 |   2.07 |
| gfs_hrrr             | 4.18 | nan    | nan    | nan    | nan    | nan    | nan    |
| gfs_seamless         | 4.18 |   2.49 |   2.49 |   2.59 |   2.65 |   2.60 |   2.53 |
| icon_seamless        | 2.56 |   2.64 |   2.68 |   2.81 |   2.79 |   3.13 | nan    |
| jma_seamless         | 2.24 |   2.30 |   2.37 |   2.36 |   2.41 |   2.31 |   2.38 |
| knmi_seamless        | 3.23 |   3.28 |   3.28 |   3.42 |   3.65 |   3.33 |   3.44 |
| meteofrance_seamless | 1.53 |   1.50 |   1.58 | nan    | nan    | nan    | nan    |
| metno_seamless       | 3.23 |   3.28 |   3.28 |   3.42 |   3.65 |   3.33 |   3.44 |
| ncep_nbm_conus       | 2.89 |   3.00 |   3.08 |   3.10 |   2.84 |   2.79 |   2.49 |
| ukmo_seamless        | 2.90 |   3.03 |   3.02 |   2.99 |   2.89 |   3.17 | nan    |
