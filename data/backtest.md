# Offset model backtest

Source model: `best_match`. Rolling-origin CV, 4 folds. Winner must beat raw MAE by >2%.

## temp_f  (n=9752, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 4.574 |
| bias | 3.701 |
| ridge | 2.961 |

## humidity_pct  (n=9752, method=**raw**)
| method | CV MAE |
|--------|--------|
| raw | 8.408 |
| bias | 8.746 |
| ridge | 7.449 |

## dewpoint_f  (n=9752, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 2.802 |
| bias | 2.591 |
| ridge | 2.568 |

## wind_mph  (n=16551, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 3.022 |
| bias | 2.711 |
| ridge | 0.922 |

## gust_mph  (n=16551, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 3.964 |
| bias | 4.299 |
| ridge | 2.676 |

## pressure_abs_hpa  (n=9538, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 0.963 |
| bias | 0.739 |
| ridge | 0.414 |
| lgbm | 0.464 |
