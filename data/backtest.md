# Offset model backtest

Source model: `best_match`. Rolling-origin CV, 4 folds. Winner must beat raw MAE by >2%.

## temp_f  (n=8376, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 4.019 |
| bias | 3.860 |
| ridge | 2.914 |

## humidity_pct  (n=8376, method=**raw**)
| method | CV MAE |
|--------|--------|
| raw | 9.633 |
| bias | 10.827 |
| ridge | 8.229 |

## dewpoint_f  (n=8376, method=**raw**)
| method | CV MAE |
|--------|--------|
| raw | 2.743 |
| bias | 2.559 |
| ridge | 2.546 |

## wind_mph  (n=15175, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 3.016 |
| bias | 2.694 |
| ridge | 0.943 |

## gust_mph  (n=15175, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 3.942 |
| bias | 4.337 |
| ridge | 2.762 |

## pressure_abs_hpa  (n=9366, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 0.965 |
| bias | 0.747 |
| ridge | 0.412 |
| lgbm | 0.471 |
