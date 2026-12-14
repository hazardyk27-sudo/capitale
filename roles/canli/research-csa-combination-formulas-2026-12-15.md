# Frozen CSA combination research — 2026-12-15
Research only; not production RULE. Same-half rolling event-clock windows, earliest fulfillment per team/half, 10/15-minute cooldown for additional triggers. No retrospective window choice by outcome. Dec13 and Dec14 TSİ kickoff-date cohorts; 74 and 15 eligible fixtures, 102404 and 20509 first eligible raw keys. Dec13 2508 box groups/380 multi, Dec14 492/73.
## Exact inputs and grouping
Pair raw action/livedata within .25s same side/coordinates; normal actions with player ID, period1/2, coordinates 0<x,y<=100, receive minus provider timestamp -2..20s; first per team/half minute/second/player/type. Box x>=84.285714 and y20.35..79.65; assumed pitch105x68. Contact proxy pass/miss/attempt_saved/ball_recovery/ball_touch/take_on/post with origin inside. Exclude goal actions; merge same-player shot records <=3s and <=1m, first valid q321; exclude goal-associated shots by same match. Same-player near-simultaneous contacts <=.7s and <=1m merged, prefer pass endpoint. Group consecutive contacts with provider timestamp gap <=5s, split at opponent controlled action (pass/touch/shot/recovery/take_on/interception/tackle/claim/clearance), out/foul/corner or recorded goal. A group can last >5s by chaining. Group clipped to window and trigger; no future contacts. CSA pass = q140/141 target inside from origin outside, includes direct restarts and unsuccessful deliveries. Inside combo = inside-origin pass targeting inside followed by different teammate contact <=5s and <=4m target distance within group. Delivery multi = distinct outside-in pass linked to first contact of distinct multi-contact group <=5s/4m, no opponent control/interruption/goal between, both inside window. Contact/receipt/possession proxies, not video confirmed.
## Formulas
G=number of separate groups; C=groups with >=1 inside teammate combo; P=outside-in pass targets; D=distinct deliveries initiating separate >=2-contact groups; S=distinct non-goal shots with valid q321; X=sum q321.
A: W=600s AND G>=5 AND C>=2 AND P>=3 AND S>=2 AND X>=.20.
B: W=900s AND G>=5 AND P>=5 AND D>=2. Optional Bshot adds S>=2,X>=.20; Bcombo requires both delivery groups include inside teammate link. Any15m same-half equals rolling endpoint scan.
C: W=900s AND G>=5 AND C>=2 AND P>=5 AND S>=2 AND X>=.20. C does not require the combos to begin with outside delivery.
Success = scoring team's score increases after trigger by same-half end, HT from opening second-half pass/consistent boundary, FT finished event. Stoppage allowed, no min remaining time; unknown separate. Event-time not causal receipt-time, no matched baseline, no video verification, Sunday previously used in research, no calibrated edge. Real Madrid5s and Volendam8s trigger-to-goal risk.
| Rule | Dec13 | Dec14 | Combined |
|---|---|---|---|
|A|4/10|3/4|7/14=50%|
|B|4/12|0/1|4/13=30.8%|
|C|9/21|3/5|12/26=46.2%|
Full rows and audit: [previous research](research-bsd-five-phrase-clusters-2026-12-14.md). No engine changes.
