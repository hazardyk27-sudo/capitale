# Gol mekanizması — pilot maç seçimi
Discovery set only, purposively selected by known outcomes from prior BSD research, not validation. All 10-minute feature snapshots from prior corrected rolling10 results except separate Bournemouth–Arsenal case. Compare actual linked action sequences and unsuccessful similar sequences, not just totals.
|Pair|Positive|Negative|
|---|---|---|
|No SOT|13 Dec Arsenal–Bournemouth, Bournemouth 23:37, 3 CSA entries/3 inside passes/6 shots/0 SOT/.6291 xG, goal31:15|13 Dec Granada–Girona, Granada32:10,3/1/3/0/.943, no half goal|
|Early 0–0|13 Dec Sigma–Slovacko, Slovacko15:09,4/1/6/2/.3737, goal18:48|11 Dec Auxerre–Toulouse, Toulouse12:28,3/1/3/2/.404, no half goal|
|Second half 1–1|13 Dec Ajax–Cambuur, Ajax67:15,3/1/5/2/.4317, goal78:35|13 Dec Korona–Jagiellonia, Jagiellonia55:28,3/1/8/1/.3396, no half goal|
Supplementary same-team contrast: 10 Dec Bournemouth–Viktoria Plzen, Bournemouth79:29 trailing2–3,3 CSA entries/1 inside pass/3 shots/0 SOT/.689, no goal. Different game state; exploratory only.
## Planned research
Reconstruct linked possession chains and event revisions. Separate open-play/delivery/restart and single rebounds from repeatable independent waves. Measure central controlled receipt, lateral-to-central entry, cutback/line-breaking pass proxy, continuation after entry, opponent successful exits and counter-threat, danger recurrence and freshness. Compare fixed pre-signal 10m windows first; examine actual goal chain separately without leaking post-signal events into predictors. If Pitch contains off-ball coordinates, verify before using defender geometry. Add low-shot/low-xG goals and matched non-goals before finalizing. Derive few parsimonious candidate conditions from discovery cases, freeze before testing unseen dates/matches. No formula validated, no production change.
## Shot preparation review of all six pilots
Raw receipt-prefix BSD, existing signal clocks, V3 possession split and classification, extra 60s context, shot totals restricted to last10m. Same-player near-identical Slovacko 7:59/8:01 shot dedup (2s, same location and xG); Bournemouth corrected player attribution dedup. Missing names in Slovacko/Jagiellonia but IDs present. Classifier labels are event-chain interpretations, not tracking-confirmed defensive geometry; some links unresolved. Deep restarts initiating dynamic sequences must not be conflated with immediate dead-ball shots.
| Team | xG | shots | CSA shots | independent shot chains | largest shot share | blocked |
|---|---:|---:|---:|---:|---:|---:|
| Bournemouth |.6291|6|5|5|36.48%|3|
| Granada |.9430|3|3|3|80.45%|0|
| Slovacko |.3737|6|3|5|23.04%|2|
| Toulouse |.4041|3|3|3|59.61%|1|
| Ajax |.4317|5|4|5|42.58%|2|
| Jagiellonia |.3396|8|4|7|21.82%|5|
Bournemouth: high regain13:51 .042, FK15:26 .0273, set20:48 .145, corner21:33 .0335 + continuation21:36 .2295, corner22:26 .1518. Granada corner26:10 .7586, FK28:39 .1158, throw-in chain30:32 .0686. Slovacko6:49 .0861,6:56 .0445 (deep FK initiated progression),7:59 .0501 unknown,12:05 .0523 individual,13:06 .0639 unknown,13:57 .0768 direct (own-half prep, 60.8m/9s terminal burst, deep FK start). Toulouse5:25 .0362 combination,9:18 .127 combination from goal kick,11:08 .2409 set_candidate. Ajax59:02 .0509 unknown,61:18 .0506 fast,61:54 .1838 corner,63:15 .0592 set,65:51 .0872 individual. Jagiellonia47:15 .0425 set from throw,48:40 .0545 unknown deep FK long pass,50:14 .0287 goal-kick set_candidate,50:47 .0352 and50:51 .047 same unknown wave,51:33 .033 deep FK long pass,54:05 .0246 FK,54:09 .0741 unknown. No reliable universal discriminator yet: concentration separates first two pairs but not third; shot-wave count fails Ajax/Jagiellonia. Candidate combined quality/repetition research only. No new rule backtest or production change.
