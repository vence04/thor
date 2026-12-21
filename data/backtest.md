# Offset model backtest

Source model: `best_match`. Rolling-origin CV, 4 folds. Winner must beat raw MAE by >2%.

## temp_f  (n=11016, method=**raw**)
| method | CV MAE |
|--------|--------|
| raw | 3.485 |
| bias | 3.303 |
| ridge | 2.745 |

## humidity_pct  (n=11016, method=**raw**)
| method | CV MAE |
|--------|--------|
| raw | 9.129 |
| bias | 9.996 |
| ridge | 8.609 |

## dewpoint_f  (n=11016, method=**bias**)
| method | CV MAE |
|--------|--------|
| raw | 2.839 |
| bias | 2.729 |
| ridge | 2.843 |

## wind_mph  (n=17094, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 3.229 |
| bias | 2.365 |
| ridge | 0.961 |

## gust_mph  (n=17094, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 4.367 |
| bias | 4.256 |
| ridge | 2.796 |

## pressure_abs_hpa  (n=9696, method=**ridge**)
| method | CV MAE |
|--------|--------|
| raw | 0.997 |
| bias | 0.761 |
| ridge | 0.418 |
| lgbm | 0.487 |
