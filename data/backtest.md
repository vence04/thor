# Offset model backtest

Source model: `best_match`. Rolling-origin CV, 4 folds. Winner must beat raw MAE by >2%.

## temp_f  (n=7040, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 4.951 |
| bias | 3.884 |
| ridge | 2.877 |

## humidity_pct  (n=7040, method=**raw**)
| method | CV MAE |
|--------|--------|
| raw | 10.126 |
| bias | 12.337 |
| ridge | 10.077 |

## dewpoint_f  (n=7040, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 2.723 |
| bias | 2.502 |
| ridge | 2.470 |

## wind_mph  (n=13839, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 2.983 |
| bias | 2.579 |
| ridge | 0.931 |

## gust_mph  (n=13839, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 3.900 |
| bias | 4.253 |
| ridge | 2.674 |

## pressure_abs_hpa  (n=9199, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 0.964 |
| bias | 0.752 |
| ridge | 0.412 |
| lgbm | 0.500 |
