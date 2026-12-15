# GOL ARAŞTIRMASI — VISION birleşik formül ilk gerçek maç testi
2026-12-15. User asked actual replay. Read-only raw BSD, isolated /tmp/vision-research-20261215; no production changes.
## Data and protocol
Finished fixtures TSİ Dec10–14; receipt-prefix actions at first event clock >= target and <= target+45s, targets 10–40/55–85 in 2min steps; latest at cut per period,clock,side,player,type; v3 splitter uses only prefix; score monotonic transitions with raw goal action confirmation and terminal HT/FT, pass coverage. Retrospective eligibility and settled goal clock for post-goal boundary; cannot claim fully prospective validation. Day train10–12 134 matches/4756 team rows (1301 positive), val13 31/984 (188), test14 14/562 (163). Match rows 2378/492/281 positives1097/157/141. 259 fixture action/event frame sets (40,31,99,74,15), retained halves55,40,106,42,23. Score rejected7,10,52,33,4; Dec13 terminal missing16. Different cohort than previous canonical replay. L2 logistic match equal weight, train-only median/std missing flags, validation logloss selects l2 from .01,.05,.2,1; validation thresholds .45..85 step .05 select usable success among >=20 first team/half or match/half triggers. No refit on val. Target same-half any team goal / either team goal. Lead match clock not actual delivery. Separate scores all rows vs thresholded first trigger. Prior Dec14 already explored; chronological holdout not pristine independent data.
## Implemented/limitations
Approximate first pass across pressure, transition/direct/restart, dynamics, shots and context channels. Window attribution by wave end, may count earlier actions; not exact rolling receipt feature specification. V3 shot labels plus shotless candidates (direct and gain rules simplified, no fictional shot); causal split only frozen prefix but support lookahead within prefix; corrections changing event key unresolved. Intervention endpoint match <=8s/12m with 28s maturity; escape 15s proxy, not tracking. Counter risk proxy from opportunity start not exit completion. No historical strength, 2H possession, exact alternating sequence, full direct burst contract, full stoppage-time or live delivery validation. Red_diff when available. 521 varying team columns, 1040 match columns include duplicated/symmetric/context features; overparameterized and not final spec. Match model separate, coherence not enforced. Coverage 6302 team rows: 10m SBR2753, RE3 2029, TR4734, PR6297, RBR4940, CR6302 (proxy), resolved intervention ratio6132; missing not zero. Need exact metrics, dedup redundant inputs, shrink features, grouped calibration/holdout before adoption.
## Results
|Target|Model|Val Brier|Test Brier|Test logloss|Val first hits|Test first hits|Test usable >=90s|
|---|---|---:|---:|---:|---:|---:|---:|
|team|context|0.16065|0.18798|0.55723|20/63|13/34|12/34|
|team|vision_all|0.1631|0.19656|0.5817|8/26|4/12|2/12|
|team|xg_shot|0.16826|0.19037|0.56216|11/30|3/9|2/9|
|team|vision_no_pressure|0.16602|0.20234|0.59791|18/50|9/22|7/22|
|team|vision_no_shot|0.16303|0.20063|0.59447|8/22|5/12|3/12|
|match|context|0.21826|0.22136|0.63376|12/21|7/10|6/10|
|match|vision_all|0.21609|0.2195|0.62873|15/24|13/14|12/14|
Combined team inferior to context; no-shot and no-pressure variants higher selected hit fractions but worse overall loss. Combined match 13/14 (12 usable), val15/24, baseline test7/10 at different selected threshold, modest Brier improvement .22136→.21950; tiny sample, 14 triggers not 14 unique fixtures, no reliable long-term 92.86% claim. Mean hit lead match863.9s, team662.8s. Do not deploy.
## All first triggers combined model
### team
|Match|Team|Half|Clock|Score|P|Goal clock|Lead seconds|Hit|
|---|---|---:|---|---|---:|---|---:|---|
|Atalanta – Genoa|Genoa|1|10:12|0-0|0.4827|—|—|N|
|Juventus – Monza|Monza|1|10:26|0-0|0.4573|—|—|N|
|Juventus – Monza|Juventus|2|55:01|1-0|0.4694|—|—|N|
|CD Eldense – FC Andorra|CD Eldense|1|12:16|1-0|0.4581|—|—|N|
|Benfica – Sporting Braga|Sporting Braga|2|61:28|2-1|0.4962|61:46|18|Y|
|Espanyol – Celta Vigo|Celta Vigo|1|10:04|0-0|0.5412|—|—|N|
|Espanyol – Celta Vigo|Celta Vigo|2|55:07|1-0|0.4549|83:40|1713|Y|
|Gaziantep FK – Beşiktaş JK|Beşiktaş JK|1|14:21|0-0|0.4559|—|—|N|
|FK Teplice – AC Sparta Praha|AC Sparta Praha|1|10:20|0-0|0.4597|—|—|N|
|Hull City – Tottenham Hotspur|Hull City|2|57:23|2-0|0.4768|—|—|N|
|FC Volendam – FC Eindhoven|FC Volendam|2|55:14|2-0|0.5797|56:30|76|Y|
|FC Emmen – Helmond Sport|FC Emmen|2|57:13|1-2|0.5632|71:17|844|Y|
### match
|Match|Team|Half|Clock|Score|P|Goal clock|Lead seconds|Hit|
|---|---|---:|---|---|---:|---|---:|---|
|Atalanta – Genoa|Maçta gol|1|12:12|0-0|0.6848|27:05|893|Y|
|Atalanta – Genoa|Maçta gol|2|61:26|2-0|0.6842|90:59|1773|Y|
|Juventus – Monza|Maçta gol|1|10:26|0-0|0.6697|34:47|1461|Y|
|Juventus – Monza|Maçta gol|2|55:01|1-0|0.6799|76:35|1294|Y|
|SC Oțelul Galați – FC Petrolul Ploiești|Maçta gol|2|55:26|0-0|0.7|59:28|242|Y|
|CD Eldense – FC Andorra|Maçta gol|1|12:16|1-0|0.7209|19:23|427|Y|
|Benfica – Sporting Braga|Maçta gol|2|55:28|1-1|0.6975|57:16|108|Y|
|Espanyol – Celta Vigo|Maçta gol|1|12:04|0-0|0.8099|15:35|211|Y|
|Espanyol – Celta Vigo|Maçta gol|2|55:07|1-0|0.7991|83:40|1713|Y|
|Gaziantep FK – Beşiktaş JK|Maçta gol|2|55:21|0-0|0.7252|73:01|1060|Y|
|Hull City – Tottenham Hotspur|Maçta gol|2|61:23|2-0|0.6848|—|—|N|
|FC Volendam – FC Eindhoven|Maçta gol|2|55:14|2-0|0.8071|56:30|76|Y|
|FC Emmen – Helmond Sport|Maçta gol|1|10:21|0-0|0.6518|29:10|1129|Y|
|FC Emmen – Helmond Sport|Maçta gol|2|57:13|1-2|0.9118|71:17|844|Y|
## Reproducibility
replay.py SHA256 99aa9bf2c813bd3fd341e850f0bc5f3d2149a1236f0c9b712d850ba1ab5d3b2a; fit.py 26057c88a8eda2deafe20a26184cc524520d918b987d024e3be59ddcd9333f84; results.json c5aedcf79dda07f4dc98849a563277ff829ef5dcf0039328ca4891a6de1c74d0. Research copies on server under /tmp/vision-research-20261215 (temporary). Next: exact metric extractor, fewer nonduplicate columns, stronger context baseline with pre-match profile, unseen-date test.