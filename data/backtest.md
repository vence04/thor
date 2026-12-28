# Offset model backtest

Source model: `best_match`. Rolling-origin CV, 4 folds. Winner must beat raw MAE by >2%.

## temp_f  (n=12352, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 3.443 |
| bias | 3.318 |
| ridge | 2.709 |

## humidity_pct  (n=12352, method=**raw**)
| method | CV MAE |
|--------|--------|
| raw | 8.846 |
| bias | 10.090 |
| ridge | 8.500 |

## dewpoint_f  (n=12352, method=**bias**)
| method | CV MAE |
|--------|--------|
| raw | 2.817 |
| bias | 2.722 |
| ridge | 2.786 |

## wind_mph  (n=17261, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 3.226 |
| bias | 2.299 |
| ridge | 1.067 |

## gust_mph  (n=17261, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 4.465 |
| bias | 4.260 |
| ridge | 2.992 |

## pressure_abs_hpa  (n=9863, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 0.996 |
| bias | 0.764 |
| ridge | 0.417 |
| lgbm | 0.533 |
