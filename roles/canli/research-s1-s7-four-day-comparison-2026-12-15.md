# S1–S7 — 11–14 Aralık ortak test
Frozen original and selected previously tested relaxed variants, raw receipt-prefix replay, same prior reconciled cohort. 146 matches (28/73/31/14), 205 halves (40/104/40/21), 18282 team 10m checkpoints (3592/9620/3306/1764), 9141 match checkpoints, S2 15m 15242 team checkpoints, S6 14102 team checkpoints after observed regime filter. No score outcome mismatches. First trigger per scenario/variant/team-half, S5 match-half. Same-half own goal, S5 any goal. 90s lead secondary. Day cells hits/signals, ordered 11,12,13,14.
|Scenario|Original days|Original total|Selected relaxed days|Relaxed total|Relaxed >=90s hits|
|---|---|---|---|---|---|
|S1|0/0,0/1,1/1,0/0|1/2|0/1,0/3,1/3,2/3|3/10|3|
|S2|0/0,0/0,0/0,1/1|1/1|0/2,2/12,3/6,1/3|6/23|6|
|S3|1/4,1/12,0/2,0/0|2/18|1/6,4/19,1/3,1/1|7/29|7|
|S4|0/1,1/7,0/2,1/1|2/11|2/5,2/14,0/4,2/2|6/25|6|
|S5|0/0,0/0,0/0,0/0|0/0|3/4,2/8,1/4,0/1|6/17|6|
|S6|0/0,0/1,1/1,0/0|1/2|1/4,1/9,4/8,1/2|7/23|5|
|S7|0/0,0/0,0/0,0/0|0/0|0/1,0/4,1/4,1/1|2/10|2|
## Selected relaxed variants (not retuned)
S1 very flexible + xG .30: CSA>=1, failed>=2, TR>=.5, reattack>=2, opp CSA<=1, age<=180s; expanded clearance proxy. S2 balanced15m local-plus, N>=3 SBR>=.65 RE>=2 CSA>=1 within20s, age<=180, expanded endpoint tolerances. S3 >=2 regain transitions >=35m <20s, no CSA gate. S4 one qualifying CSA direct attack; other original gates unchanged. S5 both sides >=2 rapid waves and >=1 CSA each, no alternation gate (not a verified end-to-end mechanism). S6 last5 CSA>=2, danger increase>=40% from nonzero, same mechanism>=2, no exit-decline or freshness gate, prior regime filter. S7 prep>=2 x>=60 <=15s, >=2 rapid high regains, no CSA gate.
## Overlap
Earliest per team-half across six team scenarios: original 7/32 (all >=90s), relaxed 25/93 (23>=90s). S5 separately 6/17. Do not pool heterogeneous targets. Prior Dec13–14 counts reproduced. Dec11–12 extension not fully independent holdout; sparse retrospective eligible cohort, event proxies, no odds or profitability assessment. No production changes. Server research/vision-layered-v2/s_all_11_14.py, s_all_11_14_results.json and s_all_day{11,12,13,14}.json.