# VISION v2 — two-layer optimization
2026-12-15, isolated research only. User approved four changes. Same179 matches,6302 team snapshots,3151 paired match snapshots; training10–12 Dec134 matches, validation13 Dec31, comparison14 Dec14. Reused comparison dates, not independent holdout.
- Context model fixed logit + separate L2 tactical offset, no intercept in offset. 12 context+34 tactical team inputs,11+38 match inputs (missing flags additional). History177 matched,1 conflict,1 missing; previous fixtures before kickoff minus3h, archive revision availability not certified. No remaining time in tactical input; indirect time dependence remains.
- Explicit paired interactions: penetration*trap, danger*reattack, rapid*box conversion, counter*opponent escape proxy, danger*counter risk, danger*freshness. Signal requires recent evidence, probability and positive uplift; validation picked team p>=.50/+8pp, match p>=.65/+2pp. Threshold grid selected on small validation; strict matchup gate not selected. No hard xG/possession gate.
- Second-ball endpoint match within8s/12m; missing endpoint uses separately tagged local proxy within5s/15m, supported control, not proof of path. Reattack20s/28s maturity. Escape failure checks actual opposing run start within15s; counter risk uses observed exit clock. Missing remains missing. SBR known5122/6302 vs2753; RE3 3085 vs2029; TR4591 vs4734. Window attribution and action revision resolution approximate.
- Team initial signals33/38 ->9/21. Match initial31/38 ->4/11. Enhanced history baseline improves loss substantially; tactical layer does not beat it on Dec14. No deployment.
## Results
|Target|Model|Val Brier|Test Brier|Val logloss|Test logloss|Val first hits|Test first hits|Test usable|
|---|---|---:|---:|---:|---:|---|---|---|
|Team|v1|.16310|.19656|.50473|.58170|8/26|4/12|2/12|
|Match|v1|.21609|.21950|.62115|.62873|15/24|13/14|12/14|
|team|context+history|0.14427|0.16833|0.45272|0.50911|—|—|—|
|team|v2 layered|0.14095|0.17813|0.44525|0.53413|6/10|3/11|2/11|
|match|context+history|0.17696|0.16732|0.53054|0.5136|—|—|—|
|match|v2 layered|0.17818|0.16897|0.53309|0.51721|4/8|2/3|2/3|
## All first signals
### team 13 Dec
|Match|Team|Trigger|Base|VISION|Uplift|Goal|Lead|Hit|
|---|---|---|---:|---:|---:|---|---|---|
|Crystal Palace – Manchester United|Manchester United|67:21|0.4341|0.5411|0.107|80:02|12:41|Y|
|AFC Ajax – SC Cambuur|AFC Ajax|10:09|0.6574|0.7571|0.0997|13:26|3:17|Y|
|AFC Ajax – SC Cambuur|SC Cambuur|16:09|0.3988|0.5624|0.1636|—|—|N|
|AFC Ajax – SC Cambuur|SC Cambuur|55:15|0.5096|0.5911|0.0815|—|—|N|
|Granada – Girona FC|Granada|10:10|0.4198|0.6301|0.2103|—|—|N|
|FC Porto – CF Estrela Amadora|FC Porto|59:17|0.5685|0.6667|0.0982|84:52|25:35|Y|
|Real Madrid – Osasuna|Real Madrid|73:04|0.5511|0.6331|0.0819|76:44|3:40|Y|
|SK Sigma Olomouc – 1. FC Slovácko|1. FC Slovácko|10:09|0.4459|0.6295|0.1836|18:48|8:39|Y|
|Südtirol – Hellas Verona|Hellas Verona|67:17|0.2473|0.544|0.2966|—|—|N|
|Boluspor – İstanbulspor|İstanbulspor|59:26|0.5372|0.7486|0.2114|72:53|13:27|Y|
### team 14 Dec
|Match|Team|Trigger|Base|VISION|Uplift|Goal|Lead|Hit|
|---|---|---|---:|---:|---:|---|---|---|
|Atalanta – Genoa|Genoa|12:12|0.4411|0.5747|0.1336|—|—|N|
|Atalanta – Genoa|Atalanta|16:12|0.577|0.7218|0.1449|27:05|10:53|Y|
|Juventus – Monza|Juventus|63:01|0.4614|0.6155|0.1541|—|—|N|
|CD Eldense – FC Andorra|CD Eldense|12:16|0.4703|0.5832|0.1129|—|—|N|
|Benfica – Sporting Braga|Sporting Braga|55:28|0.4683|0.6458|0.1775|61:46|6:18|Y|
|Gaziantep FK – Beşiktaş JK|Beşiktaş JK|10:21|0.6761|0.7564|0.0803|—|—|N|
|FK Teplice – AC Sparta Praha|AC Sparta Praha|10:20|0.4171|0.5261|0.109|—|—|N|
|Hull City – Tottenham Hotspur|Tottenham Hotspur|61:23|0.3439|0.5129|0.169|—|—|N|
|FC Volendam – FC Eindhoven|FC Volendam|55:14|0.5548|0.7083|0.1535|56:30|1:16|Y|
|FC Volendam – FC Eindhoven|FC Eindhoven|61:14|0.4381|0.5318|0.0937|—|—|N|
|FC Emmen – Helmond Sport|FC Emmen|16:21|0.5459|0.6267|0.0808|—|—|N|
### match 13 Dec
|Match|Team|Trigger|Base|VISION|Uplift|Goal|Lead|Hit|
|---|---|---|---:|---:|---:|---|---|---|
|SSC Napoli – AC Milan|Maçta gol|61:10|0.7259|0.7516|0.0257|—|—|N|
|Olympique Lyonnais – Olympique de Marseille|Maçta gol|55:22|0.6913|0.7123|0.0209|—|—|N|
|MKS Korona Kielce – Jagiellonia Białystok|Maçta gol|55:28|0.6902|0.7187|0.0285|88:37|33:09|Y|
|Lincoln City – Norwich City|Maçta gol|55:17|0.7589|0.7811|0.0222|63:53|8:36|Y|
|Atlético Madrid – Valencia|Maçta gol|59:01|0.6394|0.6609|0.0215|—|—|N|
|SK Sigma Olomouc – 1. FC Slovácko|Maçta gol|10:09|0.7486|0.7949|0.0462|18:48|8:39|Y|
|SK Sigma Olomouc – 1. FC Slovácko|Maçta gol|63:17|0.6444|0.6691|0.0247|—|—|N|
|Bandırmaspor – Kayserispor|Maçta gol|69:15|0.7408|0.7621|0.0213|70:26|1:11|Y|
### match 14 Dec
|Match|Team|Trigger|Base|VISION|Uplift|Goal|Lead|Hit|
|---|---|---|---:|---:|---:|---|---|---|
|Juventus – Monza|Maçta gol|63:01|0.6858|0.7201|0.0343|76:35|13:34|Y|
|Gaziantep FK – Beşiktaş JK|Maçta gol|12:21|0.7477|0.7731|0.0254|—|—|N|
|FK Teplice – AC Sparta Praha|Maçta gol|14:20|0.6351|0.6584|0.0232|27:38|13:18|Y|
## Inputs
Team combination, counter, danger_fresh, danger_rate, danger_trend, direct, entry_trend, freshness, high_regain, open_xg, opp_box, opp_rapid, opponent_counter_risk, opponent_exit, opponent_trapped, penetration, postgoal_change, pressure_counter_risk, pressure_recycle, pressure_trap, rapid_box, rapid_rate, rapid_speed, reattack_box_rate, reattack_rate, resolved_second_ball, restart, restart_xg, second_ball, shotless_entry, transition_exposure, transition_finish, wide, xg_concentration.
Match both_danger_rate, both_pressure_trap, both_rapid_rate, both_transition_finish, combination, counter, danger_fresh, danger_rate, danger_trend, direct, entry_trend, freshness, high_regain, open_xg, opp_box, opp_rapid, opponent_counter_risk, opponent_exit, opponent_trapped, penetration, postgoal_change, pressure_counter_risk, pressure_recycle, pressure_trap, rapid_box, rapid_rate, rapid_speed, reattack_box_rate, reattack_rate, resolved_second_ball, restart, restart_xg, second_ball, shotless_entry, transition_exposure, transition_finish, wide, xg_concentration.
## Reproducibility
Server /opt/capitale-stats-v2/research/vision-layered-v2/{replay.py,fit_layered.py,fit_helpers.py,rows.json,results.json}. Results SHA b62fb587acce28fd51a5e43ad1403753468b39e5896e3823f605a5ef24aa5bd7. Helper path made self-contained after replay; compile verified, equivalence not rerun. Some theoretically positive variables have negative fitted coefficients; no causal inference. Next verify local proxy, per-channel ablation and fresh date holdout; do not tune to Dec14.
