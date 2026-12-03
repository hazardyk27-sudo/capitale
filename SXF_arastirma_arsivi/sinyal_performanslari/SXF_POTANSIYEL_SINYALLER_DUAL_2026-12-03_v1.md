# SXF — Potansiyel sinyaller: DUAL RISK ve DUAL FLOW (v1)
2026-12-03 | Owner approved candidate registration only | EXPERIMENTAL, NOT CANONICAL, NOT DEPLOYED.

## Common protocol
Pratik Arşiv 2026-10-09–2026-12-01, 54 days, settlement audits 2026-12-03 (366 + 541 backfilled outcomes). Reused 53,894 eligible feature rows for 5,655 fixtures; 466 previously missing labels recovered in that feature set. 1X2 MS1/MS2 combined, lower-priced home/away favorite (home on tie), not priced above draw. Normalized p_i=(1/o_i)/sum(1/o). Money share=amount_i/sum(amounts). Checkpoint PRESENT, observation at/before target and <=900 seconds old, strictly before kickoff; odds >1, finite, nonnegative amounts, total >0, stated shares sum within 1 percentage point of 100. First qualifying checkpoint T-24 through T-1 per unique fixture. One signal per fixture per candidate. Regulation-time FT, unknown excluded from performance. Equal theoretical stakes, gross ROI=mean(odds*win-1); no costs. Evaluation windows Oct 9–Nov 8, Nov 9–16, Nov 17–Dec 1; final period not used to rank candidate search. It has now been inspected and is no longer pristine for further tuning.

## DUAL RISK
Reference variant: 1.30–2.00 odds, p_draw <=0.20, p_opponent minus opponent amount share >=0.05. No absolute volume minimum. 829 signals, 828 settled, 587 wins, 241 losses, 131 draws, 70.89% success, 1.481 mean odds, +4.23% gross ROI. Final period 146/209 (69.86%), mean 1.467, ROI +1.78%. Other tested caps 1.70: 563/784 (71.81%), avg 1.458; 1.85: 581/815 (71.29%), avg 1.473; 2.20: 591/839 (70.44%), avg 1.490. The cap is a research variant, not approved live configuration.

## DUAL FLOW
Odds 1.40–2.00; p_draw <=0.20; p_opponent minus opponent money share >=0.10. New money support: use nearest eligible older 1X2 checkpoint with target 3–12 hours earlier and actual timestamp strictly earlier. For each side delta amount=current minus prior amount; require min(delta)>=-0.01 GBP and positive sum(delta), and favorite delta/sum(delta)>=current normalized favorite probability. Missing prior invalidates flow criterion. No absolute volume minimum. 241 settled, 168 wins, 73 losses (39 draws), 69.71% success, mean odds 1.559, +8.05% ROI, 4.46/day. Periods 103/147 (70.07%), 19/27 (70.37%), 46/67 (68.66%), final ROI +5.87%. 34 configurations passed development/validation success >=70% and mean odds >=1.55; none retained both on final period. Multiple-testing/overfit risk.

## League review
114 organizations in FLOW; only two >=10 picks. Posthoc removing 10 organizations with >=3 picks and <=60% win yields 147/198 (74.24%), odds 1.547, ROI +14.19%; this is retrospective and not independent. Using only pre-Nov17 outcomes to identify excluded organizations (>=3 picks, <=60%) leaves 44/64 (68.75%) in final period. No league filter approved or implemented. RISK and FLOW overlap, not independent corroboration. Next: test relative league volume and draw-risk mechanisms prospectively, with minimum sample sizes and unseen period.

No live engine, site or database changes.
