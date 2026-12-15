# Gol öncesi davranış karşılaştırması
Existing raw causal replay rows, 10–14 Dec. Fixed 90–600s own-goal lead band, >=10 nominal minutes remaining, exclude own goals <90s. 10–12 Dec 3875 clocks,455 positive (11.74%); 13–14 Dec 1250 clocks,136 positive (10.88%). Same-half targets 1115 and301 respectively. Fixed upper-quintile thresholds estimated only on 10–12, binary rare features min positive when quintile zero; 25 eligible features. Compare exposed vs unexposed clocks within date, half, remaining time 5min bin, score difference category and home/away. Ratio observed exposed hits / expected from unexposed clocks in comparable strata. Repeated clocks correlated; no significance or independent validation claim. Both date groups used in previous research. No production changes.
| Feature | 10–12 observed/expected | 13–14 observed/expected |
|---|---:|---:|
| Danger trend |1.085|1.768|
| At least 1 shot last5 |1.083|1.273|
| At least 1 direct wave last5 |1.056|1.094|
| Open xG last5 |.960|2.026|
| CSA wave last5 |.926|1.860|
| Danger waves last5 |.909|1.986|
| Opp failed exits last10 >=2 |1.138|.612|
| Second-ball reattack last5 |.805|.708|
| Second-ball CSA last5 |.592|.462|
No stable large positive effect among tested univariate features; danger trend, recent shot and direct wave weakly consistent. Need actual defensive geometry/pressure/receiver context, distinct goal-preceding chains with matched unsuccessful controls, causal snapshots and independent future matches. Tracking availability not verified. These are observational associations, not causal. Server research/vision-layered-v2/goal_precursor_contrast.py and goal_precursor_contrast_results.json.