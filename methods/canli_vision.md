# CANLI — VISION v1.1
Status: ACTIVE manual live analysis, 2026-12-13. Binding workflow: [VISION LIVE STANDARD v1](canli_vision_standard.md).
RULE is the unchanged K1–K11 method in canli_methodology.md. VISION is separate; do not apply RULE's football decision gates to VISION. Both share source discipline and approved report layout.

## Four questions (the entire football decision method)
1. Which team can score, and by which mechanism?
2. Does the actual game support that mechanism now?
3. Can the opponent stop it or create a counterthreat?
4. How might BOTH teams create opportunities from the analysis cut to the end of the current half? Describe the likely route (e.g. wide-to-central combination, regain/vertical pass, restart), why the opportunity could recur, and what could invalidate it. This is a conditional football projection, not a claim of future events.

## Mechanisms
- Pressure: repeated attacks, high regains, interrupted opponent exits, deteriorating defensive resistance.
- Transition: opponent turnovers, fast/direct progression, exposure after opponent attacks.
- Organized attack: wide organization, central combination, linked progression into dangerous areas.
- Restart: separate legitimate mechanism; judge actual delivery, repeat access and defensive response. Do not require open play.
One persuasive mechanism can suffice; no requirement to satisfy all mechanisms or all four questions positively.

## Application
Read both teams' actual action chronology and supported commentary first, in match context, before treating shot/xG as explanation. Then use verified xG, shots, possession and historical context as supporting or contrary evidence. Do not invent positioning, tracking, defenders beaten or shotless xG. Recent 15/10/5 windows describe change; not mandatory thresholds. No fixed xG weights, minimum independent shot count, mandatory last5 production, or automatic substitution reset. Interpret the actual effect of a substitution, goal, red card, score and time; do not mechanically discard preceding evidence. History is support, not a veto. Strong evidence may compensate for weak evidence; no checklist score or forced picks.

## Common non-negotiable data discipline
Apply policies/canli_sources.md identity, AS_OF receive-time and clock, score/period, revisions/quarantine, source coverage, uncertainty and fresh recheck. BSD/WS+ is the primary live authority. Verify BSD fixture identity, event score path, period, clock, freshness, reconciled actions and unique goal clusters internally. Pitch is supplementary: stale/missing Pitch alone is NOT a veto; label it and show unavailable possession as —. Fresh contradictory score/period is a genuine unresolved conflict, not ignored. Unconfirmed goal cancellations remain unresolved; Pitch can corroborate them. Distinct Pitch-only limited analysis, no invented tactical actions. Do not describe same-provider evidence as independent verification. Critical unresolved identity/score/period/freshness prevents recommendation. First-half analysis targets actual HT; second-half targets actual FT, added time included, excluding extra time and shootouts. Ten-minute windows are descriptive, not a settlement or minimum-time condition. No odds/markets/other role outputs. No calibrated probability without validation. Coverage and missing data explicitly reported. Do not use RULE gate.py/K6 as VISION decision gate.

## Decisions and output
SIGNAL = experimental strongest credible mechanism and conditional remaining-half outlook, verified current BSD data. Near-strong and monitoring = WATCH (distinguish levels). PASS = insufficient credible mechanism. Explicit team target and any-goal target separately, avoid double counting. No mandatory number. H/I/J and K7/K9 display sections in canli_methodology.md retained: match header, short game reading, possession, match/2H/last10 data, actual rolling5 step chart, goal candidate, reason and caveat. Add a concise remaining-half projection for both sides before decision. Data absent = dash. Same report for RULE comparison, with model label.

## Comparison
For direct model comparisons use identical fixture, AS_OF, period, clock, score, evidence-source revision and explicitly matched horizon; do not compare old RULE next600 with VISION HT/FT as the same metric. Independent analyses before revealing other model decision or result; no posthoc modification. Freeze both decisions and target, mechanism, evidence/counterevidence, time and coverage including abstentions. Use isolated model-labelled comparison ledger, never overwrite legacy RULE ledger. One primary forecast per model per matched window; separate any-goal/team scoring. Resolve HT/FT team targets against any goal by the named team within horizon; any-goal separately; independently verify when possible and label source limits; cancellation/unresolved excluded and reported. WATCH/PASS not successful recommendations. Compare matched coverage, signal precision, correct side, missed goal windows, false signals, elapsed time and unresolved counts; include no-goal baseline. Aim >=100 distinct match windows, preferably distinct fixtures and chronological holdout. Retrospective labelled, prior exposure noted, not live performance. No new thresholds or production deployment from pilot alone.

## VISION report extension — owner approved 2026-12-12
Every displayed match: show verified goal clocks for EACH team (period + mm:ss, own-goal attribution if relevant; no goals = none, unresolved = —), and match-to-date possession with provider and observation minute. Prefer current BSD stats.home/away.ball_possession; valid paired values only; fresh consistent Pitch fallback if BSD missing. For second half and last10 and after-last-goal possession show actual period-specific measure if available, else —; never subtract/average cumulative percentages. After the most recent verified goal by either team, add both teams' raw shots, xG by mechanism, total xG, supported box entries, open/restart/shotless entries, defensive actions, and actual period possession if available. Exclude scoring action itself; define start/end clocks and include subsequent half if relevant. 0–0: no postgoal window; unresolved goal path: —. Keep match, second-half and last10 sections and rolling graph unchanged. Discuss how the goal changed both teams' mechanisms and remaining-half outlook. No new decision gate.

- 2026-12-12 21:18 TSİ — Owner clarified report layout: preserve the previous VISION report format exactly; only add compact goal times for both teams, possession percentages, and post-last-goal metrics to existing sections. No redesign, no new numbered layout, no new decision criteria. Existing match header, narrative, attack xG tables, 2H/last10, momentum graph and next10/decision retained. Use BSD possession first, timestamp/source, period-specific possession only if measured. No scan requested in this clarification.


## 2026-12-13 — ACTIVE implementation
[Full evidence live standard](canli_vision_standard.md) is binding and supersedes historical conflicting next10 statements. Every VISION scan starts with prepare.py and ends with review.py and exact report archive. Legacy next600 records remain unchanged; no new HT/FT predictions in old ledger.
