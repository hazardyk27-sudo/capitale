# CAPITALE — Milestone Log

Status: CANONICAL PROJECT HISTORY
Last updated: 2026-11-06

This file records active state, decisions, superseded rules, technical debt, and next work. Historical decisions are never deleted; replaced rules are marked SUPERSEDED.

## 2026-10-12 — Repository bootstrap

Created the standalone `capitale` repository and installed the initial governance/documentation structure.

### Role status

- ANALYST v1.0 — CANONICAL
- NEWS v1.0 — CANONICAL
- POLY v1.0 — CANONICAL
- SXF — DRAFT; detailed SmartXFlow filters and signal hierarchy intentionally postponed while the owner researches filters.
- FINAL — DRAFT; synthesis role exists but weighting/conflict/decision rules are not yet fully approved.
- ENGINEER — active implementation/governance role; no match predictions.

### System architecture

The four evidence departments are isolated: ANALYST, NEWS, SXF, POLY. Only FINAL may synthesize them. FINAL performs no raw research. NO BET was initially defined as a first-class result.

### Supabase implementation already present

Project: `moneyway/odds`
CAPITALE schema: `capitale`

Core objects include:
- system_settings
- research_runs
- agent_reports
- evidence_items
- final_recommendations
- bet_settlements
- daily_reports
- audit_log
- prompt_registry
- weight_versions
- calibration_metrics

Operational views include, among others:
- sxf_flow_summary
- run_readiness
- poly_wallet_bet_ledger_v1
- poly_wallet_prematch_bet_ledger_v1
- poly_wallet_market_performance_v1/v2
- poly_wallet_market_selection_performance_v1/v2
- poly_wallet_open_bets_v1
- poly_wallet_overall_performance_v2
- poly_wallet_watchlist_v2/v3
- poly_wallet_qualification_v1

### POLY v1.0 decisions

Primary truth is direct/public Polymarket data. SmartXFlow POLY is optional visualization/cache only.

Hierarchy:
1. All football bets
2. General football performance
3. Qualification as a successful football bettor
4. Sub-market specialization
5. Current-position relevance

General qualification must come before niche-market promotion.

Canonical general gate currently uses:
- at least 100 resolved prematch football positions;
- at least 60 distinct football events;
- positive edge versus entry probability;
- non-trading-heavy directional behavior.

Established/proven tiers require stronger sample/history and, when reliable, real PnL/ROI and CLV.

Market sample tiers:
- 0–14: INSUFFICIENT_SAMPLE
- 15–29: WATCH_SAMPLE
- 30–59: MEANINGFUL_SAMPLE
- 60–99: STRONG_SAMPLE
- 100+: ESTABLISHED_SAMPLE

PnL is not trusted when settlement coverage is incomplete. Current rule: ROI/PnL becomes decision-grade only when PnL coverage is at least 90%.

CLV canonical sign: closing probability minus entry probability. Positive means movement in the bettor's favor. Preferred closing snapshot is the last reliable prematch price within 60 minutes of kickoff; fallback may extend to six hours when necessary and must be marked.

Wallet lifecycle vocabulary:
CANDIDATE / WATCH / TRACK / REVIEW / INACTIVE / DOWNGRADED / IGNORE.

Behavioral clustering is required so several coordinated wallets are not automatically counted as independent sharp bettors.

### POLY shortlist

Operational shortlist was initially stored in Supabase as `poly.shortlist.v1`.

Initial status:
- `0x821dab0565ebf5b327f51db06223fdcfe01acf16` — VALIDATED_INTERNAL
- `0x2a69660046d7acc4ab204d7cc5ba78b0776cd2f7` — VALIDATED_INTERNAL
- `0x9319a045cdd0c2180e5eb7ad44374383db9a6410` / sainttroplay — BACKFILL_REQUIRED
- `0x51698a47f840a242abc2ca0351371c7ffac41842` / 00gringo00 — BACKFILL_REQUIRED
- NiNo999 — wallet resolution and football-history backfill required

Pending/backfill entries are NOT canonical successful football bettors until full football history passes the same qualification rules.

### Known POLY data-quality issue

Historical PnL fields are incomplete for many won positions. Earlier raw negative ROI impressions from partial `pnl_usdc` sums are invalid for skill assessment. Winning-position settlement must be reconstructed from buy cost, sell proceeds, redeem/settlement proceeds, and resolution state.

### Next technical backlog at bootstrap

1. Direct Polymarket wallet discovery/history collector.
2. Football-only historical backfill for candidate wallets.
3. Reconstruct settlement/PnL with explicit coverage and provenance.
4. Verify CLV snapshot pipeline and sign convention end-to-end.
5. Build behavioral wallet-cluster checks.
6. Complete SXF methodology after owner research.
7. Complete FINAL synthesis and conflict rules.
8. Backtest each department independently, then calibrate FINAL weights/thresholds from evidence rather than intuition.

---

## 2026-10-13 — SXF core design and dynamic match horizon approved

The previous statement that SXF filters were still awaiting owner research is now SUPERSEDED by SXF DRAFT v0.4.

### SXF DRAFT v0.4 active core set

Approved core engines:
- EARLY MONEY with T-72/T-60/T-40/T-24/T-12 trigger logic;
- Retention 55 for T-72/T-60/T-40/T-24 Early Money origins;
- 1X2 CONCENTRATION V1;
- 1X2 CONCENTRATION V2 as a quality layer on V1;
- HEAVY 1X2 as a premium Concentration tag;
- SURPRISE TEAM as upset/non-loss risk rather than an automatic win call;
- STABLE OVER 2.5;
- PREMIUM OVER 2.5, superseding Stable on the same selection;
- BTTS YES.

Key relationship rules:
- V2 is not a second independent vote over V1;
- HEAVY is not a second independent vote;
- Premium Over supersedes Stable Over on the same selection;
- Retention break cancels only Early Money, not the whole match;
- Early + Concentration overlap and BTTS + Over overlap do not receive automatic confidence bonuses.

### Dynamic per-match horizon

T-6/T-5/T-4/T-3 are reference/control buckets, not one shared batch horizon.

For each match independently:

`hours_to_kickoff = kickoff_utc - as_of_utc`

The exact match-specific `as_of_utc` is the real data cutoff. A batch may contain one match near T-3 and another near T-6. SXF must analyze each at its own exact remaining time and may only use the latest SmartXFlow snapshot at or before that timestamp.

Future data, closing data, later alarms, or later snapshots are forbidden.

Supabase settings:
- `sxf.core_engines.v0.3`
- `sxf.dynamic_horizon.v0.4`

SXF remains DRAFT pending prospective validation and calibration; its core methodology design is no longer an open architecture blocker.

---

## 2026-10-13 — POLY operational tracked pool expanded to 24 wallets

The five-wallet operational shortlist description above is SUPERSEDED for current tracking operations.

Current Supabase configuration:
- `poly.shortlist.v2`
- `poly.current_shortlist`
- operational category: `POLY_FOOTBALL_TRACKED`

All 24 selected wallets are in the same operational tracking category. This does NOT mean all 24 are canonically proven sharp bettors.

Wallet quality, bettor style, sample strength, entry edge, ROI/PnL reliability, CLV, market specialty, lifecycle, and current relevance remain individually measured.

Known remaining POLY work:
- direct 30/60/90-day football-history backfill where current raw coverage is insufficient;
- settlement/PnL reconstruction and coverage verification;
- bettor-style classification and specialty evaluation;
- wallet resolution cleanup for entries whose operational record still contains only a partial address.

---

## 2026-10-13 — FINAL synthesis architecture approved as DRAFT v0.2

The previous FINAL v0.1 BET/WATCH/NO BET architecture is SUPERSEDED.

### Current output model

FINAL now uses only:
- `A`
- `B`
- `C`
- `NO_RECOMMENDATION`

There is no separate BET/WATCH/NO BET action class in the current FINAL architecture.

Only FINAL assigns A/B/C. Departments provide evidence, strength, uncertainty, and data quality but do not assign FINAL categories.

A/B/C are absolute cross-match quality standards. Numerical thresholds remain intentionally uncalibrated until backtesting.

### FINAL synthesis rules

Approved architecture includes:
- FINAL uses department reports only and performs no new raw research;
- strict as-of/future-data rule;
- match thesis with no category of its own;
- no fixed maximum number of recommendations per match;
- derived safer markets and logical combination markets allowed with explicit evidence trace;
- each combination leg must have separate support;
- combination category cannot exceed its weakest leg;
- singles and supported combinations may coexist;
- mutually opposite recommendations are forbidden;
- highly correlated recommendations may coexist only with correlation tagging and without independent-evidence double counting;
- duplicate underlying evidence must be deduplicated;
- each recommendation gets an evidence trace, category rationale, and failure mode;
- B/C include explicit limiting factors;
- same-category outputs may be ranked A1/A2/A3 etc.;
- confidence and value are separate axes;
- weak value does not automatically demote A or B;
- no stake sizing yet.

### FINAL structural weighting

POLY is the only structurally lower-weight department:
- POLY = 5%-15%;
- remaining 85%-95% split equally between ANALYST, NEWS, and SXF;
- POLY cannot structurally outweigh the other three.

Weights are support structure, not majority voting.

Report-level reliability and freshness may modify effective contribution. NEWS/SXF/POLY are more freshness-sensitive than ANALYST.

Missing data is `NO EVIDENCE`; most unused contribution may be redistributed while retaining a small missing-data confidence penalty. Exact redistribution, freshness decay, reliability multipliers, and conflict penalties remain calibration parameters.

Strong conflicting evidence causes a real confidence penalty but is not an automatic veto. A single exceptionally strong department may still support an A recommendation if stronger contrary evidence is absent.

When new important information arrives after a FINAL run, generate a new immutable FINAL run/version rather than mutating history.

FINAL remains DRAFT because numerical category thresholds and penalty/multiplier functions still require backtest calibration.

### FINAL Supabase persistence completed

FINAL v0.2 is now represented in `capitale.system_settings` through:
- `final.methodology.v0.2`;
- `final.weights.v0.2`;
- `final.recommendations.v0.2`;
- `final.current_methodology`.

The `capitale.final_recommendations` storage model was migrated for the new architecture. The old action constraint `bet/no_bet/watch` is SUPERSEDED for new rows by:
- `recommendation`;
- `no_recommendation`.

New storage fields support A/B/C category, within-category rank, derived/combination flags, value assessment, evidence trace, limiting factors, failure mode, and correlation metadata. Stake/confidence legacy numeric columns remain available but are not active decision rules in FINAL v0.2.

---

## 2026-10-17 — ANALYST v1.2 experimental shadow backtest started

ANALYST v1.1 remains CANONICAL and frozen as the production baseline.

The owner approved an EXPERIMENTAL v1.2 design to test whether market-specific football logic improves calibration and reduces false high-confidence selections.

### v1.2 experimental changes

- SIDE/1X2 and BTTS/KG VAR use separate analytical engines.
- SIDE selections emphasize baseline xGD/xPts, opponent-adjusted form, meaningful home/away structure, finishing/goalkeeping variance, matchup mechanisms, and explicit failure modes.
- BTTS is decomposed into two independent scoring questions: `home team to score` and `away team to score`.
- BTTS support may not exceed the weaker goal leg.
- zero-goal frequency and opponent clean-sheet strength become first-class BTTS risk variables.
- raw `last 5 BTTS`, raw W/D/L streaks and H2H are low-weight descriptive evidence unless corroborated by underlying football data.
- H2H is material only when structural/tactical continuity makes it comparable.
- extreme finishing overperformance is not treated as sustainable positive evidence.

### Validation protocol

- v1.1 historical decisions are immutable.
- v1.2 runs in shadow/experimental mode at the same AS_OF.
- no post-match data may enter pre-match reconstruction.
- settlements must be verified before entering the learning ledger.
- results are measured separately for SIDE, BTTS and COMBINATION selections.
- key metrics: hit rate by verdict, false-STRONG rate, calibration ordering, coverage, BTTS limiting-leg failure rate, and side-selection upset profile.
- use walk-forward validation; do not tune and evaluate on the same chronological block.
- run feature ablations for opponent adjustment, home/away split, zero-goal rate, clean-sheet rate, finishing variance, H2H, raw last-5 results, and tactical matchup layers.

Files added:
- `methods/analyst_v1_2_experimental.md`
- `schemas/analyst_v1_2_experimental_report.md`
- `experiments/analyst_v1_2_backtest.md`

No canonical promotion is authorized yet. v1.2 must demonstrate repeatable out-of-sample improvement before replacing v1.1.

---

## 2026-10-19 — ANALYST v1.3 experimental failure-path update approved

The original ANALYST v1.1 canonical decisions and v1.2 experimental pre-match reports remain unchanged. The owner requested a new update after apparent 18 October score-band failures; reported outcomes and counts from prior conversations are **UNVERIFIED_CONVERSATION_SUMMARY** until independently audited.

v1.3 EXPERIMENTAL is added for NEW shadow analyses:
- SINGLE WIN explicitly tests win, draw and loss routes, scoring floor and whether 0-0/1-1 can persist; stronger underlying side does not automatically imply a high-confidence win.
- 1X/X2 treat a draw as success and opponent victory as the sole failure path.
- OVER 2.5 tests distinct three-plus-goal routes and two-or-fewer match-lock scenarios, rather than relying on aggregate total xG.
- BTTS retains v1.2 two independent goal legs and weaker-leg cap.
- Away favorites, cup matches, cross-league comparisons, low-scoring fixtures and small home/away samples receive explicit quality checks, without invented penalties or automatic categorical disapproval.
- Operational 0–100 scores remain ordinal football-evidence strength, NOT probabilities. Experimental 75+ review requires independent evidence, venue/opponent comparability and examined/countered failure paths. Threshold is uncalibrated.
- Historical decisions are immutable; post-match settlement and feature calibration must not leak backward.
- Before entering the backtest ledger, verify scores through two independent sources (official + independent preferred) and settle cup normal time vs extra time correctly; prior conversational records are not yet a verified dataset.

New:
- `methods/analyst_v1_3_experimental.md`
- `schemas/analyst_v1_3_experimental_report.md`
- `experiments/analyst_v1_3_validation.md`

Canonical promotion BLOCKED until audit, chronological out-of-sample testing and meaningful comparison vs frozen v1.2 show improvements in false-high-score rate and score ordering without excessive coverage loss.

---

## Current role status — 2026-10-17

- ANALYST v1.1.2 — CANONICAL role instructions; v1.2 EXPERIMENTAL historical comparison; v1.3 EXPERIMENTAL new-run shadow testing
- NEWS v1.1 — CANONICAL
- POLY v1.2 — CANONICAL active split source model
- SXF v0.4 — DRAFT, approved core engine architecture and per-match dynamic horizon; validation/calibration pending
- FINAL v0.2 — DRAFT, approved synthesis architecture and operational persistence; numerical calibration pending
- ENGINEER — active implementation/governance role; no match predictions

## Current next work

1. Run new user selections through ANALYST v1.1 plus v1.2 shadow output at the same AS_OF.
2. Build an auditable settlement ledger with verified results and market-type tags.
3. Accumulate enough SIDE and BTTS samples for walk-forward comparison.
4. Measure false-STRONG rate and BTTS limiting-leg failures before any promotion decision.
5. Continue existing FINAL/POLY/SXF validation work.

## Change policy

When an approved rule changes, append a dated entry. Do not rewrite history. Mark the previous rule SUPERSEDED and identify the new rule/version that replaced it.

---

## 2026-10-17 — NEWS v1.2 promoted to CANONICAL

The owner approved NEWS v1.2 as the active production NEWS model. NEWS v1.1 remains part of project history but is SUPERSEDED for new NEWS runs.

The earlier `Current role status — 2026-10-17` block above is SUPERSEDED by the status block in this entry.

### NEWS v1.2 canonical changes

- Preference-aware NEWS interpretation is now split into `SIDE` and `GOALS_BTTS` families.
- NEWS remains fully isolated from odds, bookmaker markets, SmartXFlow, Polymarket and all other department reports.
- A user preference changes only the interpretation target; research coverage must remain symmetric across both teams.
- Every material directional factor must pass the causal-chain test:
  `current fact -> lineup/role/preparation change -> football mechanism -> preference effect`.
- Simple absence counting is replaced by replacement-first evaluation and interacting `absence chain` analysis.
- Every important absence distinguishes `ABSENCE_IMPORTANCE` from match-specific `ABSENCE_EFFECT`.
- Important absences are classified as NEW, RECENT, or LONG-TERM / ALREADY ABSORBED.
- Likely replacement, replacement confidence and role fit are mandatory whenever credible information is available.
- Related absences from the same functional unit are treated as one interacting structural chain and are not double-counted as independent confirmation.
- Generic manager motivation language is filtered out; only operationally meaningful availability, rotation, fitness, role, fixture-priority or preparation information is material.
- Schedule/congestion becomes material only when it has a plausible interaction with recovery, squad depth, availability or rotation.
- NEWS reports now include explicit pre-match failure modes.

### NEWS 0-100 evidence-confidence score

For user-supplied selections, NEWS v1.2 uses a canonical operational score:
- source reliability and verification: 0-25;
- freshness / match-time relevance: 0-20;
- causal connection to the supplied selection: 0-25;
- structural impact: 0-20;
- resistance to opposing evidence and unresolved uncertainty: 0-10.

Total: 0-100.

Operational bands:
- 90-100: VERY_STRONG_NEWS_EVIDENCE
- 80-89: STRONG_NEWS_EVIDENCE
- 70-79: MODERATE_STRONG_NEWS_EVIDENCE
- 60-69: MODERATE_NEWS_EVIDENCE
- 50-59: WEAK_MIXED_NEWS_EVIDENCE
- 0-49: INSUFFICIENT_OR_UNRELIABLE_NEWS_EVIDENCE

The score is explicitly NOT a win probability, bookmaker probability, value score or FINAL A/B/C category. Example: `86/100` means the NEWS case is strong, fresh and causally coherent; it does not mean an 86% chance that the selection wins.

These weights/bands are CANONICAL bootstrap rules for operational consistency but remain uncalibrated as probabilities. Future numerical revisions require versioning and out-of-sample evidence.

### Post-match NEWS learning

Performance review must track both result and process:
- selection hit/miss;
- whether the predicted NEWS mechanism actually appeared;
- whether the expected structural advantage/disadvantage appeared on the field when observable;
- whether failure was a NEWS interpretation error or outcome variance.

Standard review tags now include:
- REPLACEMENT_EFFECT_UNDERESTIMATED
- REPLACEMENT_EFFECT_OVERESTIMATED
- ABSENCE_ALREADY_ABSORBED
- ABSENCE_CHAIN_MISREAD
- ROTATION_MISREAD
- SOURCE_UNCERTAINTY
- CAUSAL_LINK_TOO_WEAK
- OPPOSING_NEWS_UNDERWEIGHTED
- MATCH_STATE_VARIANCE
- FINISHING_VARIANCE

Historical pre-match NEWS runs remain immutable; post-match information may evaluate them but cannot alter the original evidence or score.

### Files updated

- `AGENTS.md` -> System Constitution v1.5
- `roles/news.md` -> NEWS v1.2 CANONICAL
- `methods/news_methodology.md` -> v1.2 CANONICAL
- `schemas/news_report.md` -> v1.2 CANONICAL
- `prompts/news_start.md` -> v1.2 runtime bootstrap
- `MILESTONE.md` -> this change record

### Current role status — after NEWS v1.2 promotion

- ANALYST v1.1 — CANONICAL; v1.2 EXPERIMENTAL shadow/backtest active
- NEWS v1.2 — CANONICAL active production model
- POLY v1.2 — CANONICAL active split source model
- SXF v0.4 — DRAFT, approved core engine architecture and per-match dynamic horizon; validation/calibration pending
- FINAL v0.2 — DRAFT, approved synthesis architecture and operational persistence; numerical calibration pending
- ENGINEER — active implementation/governance role; no match predictions

### NEWS next validation work

1. Accumulate an auditable NEWS v1.2 settlement ledger split by SIDE and GOALS_BTTS.
2. Track hit rate and mechanism-confirmation rate by NEWS confidence band.
3. Compare v1.2 confidence ordering and false-high-confidence misses over time.
4. Review failure tags to identify systematic replacement, absence-chain, rotation or causal-link errors.
5. Use chronological/walk-forward validation before changing the 25/20/25/20/10 scoring architecture or confidence bands.

---

## 2026-10-19 — POLY v1.3 quality-first operational update (CANONICAL safeguards; predictive uplift UNVALIDATED)

**This entry supersedes POLY v1.2 as the latest POLY operational methodology/report/bootstrap; its approved two-source boundary remains unchanged.** The previous 24-wallet / direct raw wallet routing rule remains SUPERSEDED for active POLY. Previous historical research remains audit-only.

Owner requested a correction after 18 October POLY confidence/contrary-evidence failures. v1.3 changes **evidence gating, missing-data abstention, interpretation symmetry and reproducibility**; it does NOT claim a newly calibrated winner model or modify FINAL weights.

Operational rules:
- Direct/public Polymarket = general market price/volume/liquidity/concentration only. **SXF POLY page = only active bettor/user source**. A raw public wallet may inform concentration but not bettor-specific confidence.
- One bettor/event/market/economic position, not independent votes per trade fill; identify opposite YES/NO positions, sells/hedges and distinct contract payout semantics.
- Eligibility screen for main bettor signal: decimal odds >=1.40. Reference to odds 1.40–2.50 versus >2.50 is a testing cohort, NOT proven performance.
- A bettor's normal stake is the median of previous 20–30 comparably defined SXF POLY prematch positions, strictly preceding the target position's entry. If missing, `BASELINE_UNKNOWN`, not a numeric estimate.
- Descriptive sizing labels: <0.25× disregard, 0.25–<0.75× small, 0.75–<1.50× normal, 1.50–<3× strong size, 3–<5× very strong size, >=5× special size. **No numeric conviction score or 5× edge is validated**.
- Inherit existing QUALIFIED quality gate: >=100 verified resolved prematch positions, >=60 distinct events, positive entry edge and directional behavior. ESTABLISHED needs >=250 positions, >=150 events, >=3 active months and >=2pp edge; PROVEN needs reliable positive ROI and adequate CLV. PnL is decision-grade only at >=90% coverage. A sample of 30–99 is provisional, <30 or unknown data is UNKNOWN.
- Both opposing and supporting bettor claims pass the same skill/sample/clean-position/size/independence tests; loss-making or unknown bettor opposition never automatically vetoes independent support.
- No SXF POLY or no verifiable bettor history -> `YETERLİ POLY KANITI YOK` where appropriate. Abstentions, confidence and sources are recorded before settlement, never cherry-picked after.

Initial ENGINEER-only historical data audit (2026-10-09 to 2026-10-18 kickoff UTC):
- `capitale.poly_recent_football_bets` returned 3,253 rows across only seven wallets, 3,101 resolved, with 2,040 showing `first_traded_at >= kickoff_utc` — broad contamination/aggregation review needed.
- After resolved + stake >=100 + odds >=1.40: 1,561 records; only 142 have `last_traded_at < kickoff_utc` (strict whole-position prematch proxy), covering five wallets; 65 of these 142 have missing `pnl_usdc`.
- Chronological provisional baseline sample: 92 eligible positions with >=20 earlier comparable rows, only two >=5× and only one >=5× at odds 1.40–2.50.
- The -13.3% naive flat-stake return on the 142 strict rows is NOT financial settlement-verified ROI. Do not treat this sample as a validated calibrated bettor-ranking test.
- Full reproducible audit and next walk-forward protocol: `experiments/poly_v1_3_audit.md`.

Important correction: earlier conversational analysis that promoted raw public/tracked-wallet identities into active POLY bettor confidence **violated the existing canonical SXF POLY-only source rule**; do not reuse those decisions as compliant v1.3 evidence.

Files updated: `AGENTS.md`, `MILESTONE.md`, `roles/poly.md`, `methods/poly_methodology.md`, `policies/poly_sources.md`, `schemas/poly_report.md`, `prompts/poly_start.md`, new `experiments/poly_v1_3_audit.md`.

Current status: **POLY v1.3 CANONICAL process/guardrails; bettor predictive thresholds not calibrated; backtest validation BLOCKED by source coverage, timing and settlement**. Do not promote a 5× signal to statistically proven ELITE and do not feed raw audit wallets into active POLY reports.

---

## 2026-10-19 — NEWS v1.3 CANONICAL correction

NEWS v1.2 is SUPERSEDED for new NEWS runs; historic prematch reports remain immutable. The owner approved v1.3 to separate source/fact verification, replacement- and adaptation-adjusted effect confidence, and selection-specific NEWS direction. Missing compensation or causal evidence requires abstention. The uncalibrated 25/20/25/20/10 confidence score and invented 0-100 preference-support figures are retired for new runs; numeric fields are null until separate owner-approved out-of-sample calibration. NEWS cannot infer overall team strength or match outcome from injuries. The three-axis changes are operational, NOT validated predictive improvements.

Updated: AGENTS.md v1.7; roles/news.md, methods/news_methodology.md, schemas/news_report.md and prompts/news_start.md v1.3; experiments/news_v1_3_validation.md new. Subsequent audits track factual claims, on-field mechanism and selection results separately, with exact AS_OF and clustered match samples.

---

## 2026-10-19 — POLY v1.3 Supabase registration and backward-compatibility

- New `capitale.system_settings['poly.methodology.v1.3']`: v1.3 source split, quality gates, odds floor 1.40, 20–30 prior-position baseline, descriptive stake tiers, abstention logging and UNVALIDATED-lift markers.
- New `capitale.system_settings['poly.current_methodology']` points to `poly.methodology.v1.3`.
- Registered `capitale.prompt_registry` (`role=POLY`, `version=v1.3`, `status=active`, `repository_path=prompts/poly_start.md`, commit `ec18a555764ae0517d4ed9f5692fd1c79ce1e4b4`).
- Historical `poly.current_shortlist`, `poly.shortlist.v2` and `poly.methodology.v1.0` records were **retained unchanged** for historical compatibility. They are not authorized as active bettor data; readers must resolve `poly.current_methodology` and load the repo's active prompt.
- **Deployment limitation:** this verifies repository and configuration registration. It does **not** prove every external agent runner automatically loads the new prompt or enforces these policies. Verify a runtime POLY run's reported `methodology_version`, `source_as_of_utc`, `bettor_history_source` and `decision_audit` before treating full system activation as proven.

---

## 2026-10-21 — SXF GitHub-only archive architecture v1.0 approved; documentation initialized

The owner approved a four-part daily SXF research archive **without Supabase and without adding a separate hosting/storage platform**:

1. Frozen pre-match **Tarama Sonuclari**, including match/side/engine/odds/money-share/GBP selection-money and brief important notes.
2. Separately appended **Tarama ve Mac Sonuclariyla Performans Olcumu** with verified match settlements and engine-level results.
3. **Tam Snapshot Arsivi** for all fixtures and all captured pre-match SmartXFlow market snapshots, not only triggered matches.
4. **Konsantre Arsivi** for all fixtures at the nine checkpoints **T-72, T-60, T-40, T-24, T-12, T-8, T-6, T-3, T-1**, preserving original observation time/lag and MISSING status.

GitHub text/manifest storage and optional GitHub Releases compressed assets are the approved destinations. Runtime scan and snapshot methods must respect canonical SXF v0.4 dynamic per-match AS_OF; an explicitly requested T-6/T-8 checkpoint comparison must be labelled research mode, not a live canonical scan. Owner global min publication odds 1.30 must be applied without overwriting engine-specific odds ranges.

Documents created: `methods/sxf_archive_methodology.md`, `schemas/sxf_archive_schema.md`, `archive/README.md`, and `prompts/sxf_archive_scan.md`, `prompts/sxf_archive_save.md`, `prompts/sxf_archive_settle.md`.

**Deployment status: PARTIAL / DOCUMENTATION-ONLY.** No GitHub Actions collector or Releases uploader has been deployed; direct SmartXFlow source acquisition without Supabase remains a blocker. No historical full snapshot or checkpoint archive is represented as already imported. Current public GitHub repository means any uploaded report or raw data is publicly accessible; verify authorization to redistribute raw source data before uploading. GitHub service limits and source collection continuity require a pilot test. This approval concerns archival architecture only, not SXF predictive rule changes.


---

## 2026-10-21 — Owner clarification: Supabase READ-ONLY inputs permitted, GitHub-only archive storage

This entry clarifies (and supersedes the broader "no Supabase" language in the earlier 2026-10-21 archive architecture entry): **The owner forbids Supabase for archiving/storage, NOT for reading already collected SmartXFlow market history.**

- **Scan source:** Supabase `SELECT` read-only access to already existing SmartXFlow fixtures, money/odds snapshots, and result observations is explicitly allowed for live SXF scans and retrospective research. No extra database writes just to execute a scan.
- **Archive destination:** GitHub repository files and GitHub Releases ONLY. Do not create or persist `Tarama Sonuçları`, `Performans`, `Tam Snapshot Arşivi`, or `Konsantre Arşivi` on Supabase.
- **Automation:** GitHub upload/export remains NOT DEPLOYED; the previous claim that direct SmartXFlow access without Supabase must exist before scans can run is SUPERSEDED. Reading Supabase does not itself establish automatic archive publication or eliminate ongoing operational Supabase costs.
- **Unchanged:** SXF v0.4 role/data-source isolation, exact per-match AS_OF, approved motors, global publication odds floor 1.30, no future-data leakage, and the nine research checkpoints.

Updated `methods/sxf_archive_methodology.md`, `schemas/sxf_archive_schema.md`, `prompts/sxf_archive_scan.md`, `prompts/sxf_archive_save.md`, `prompts/sxf_archive_settle.md`, `prompts/README.md`, `archive/README.md`.


---

## 2026-10-23 — Owner mandate: independent POLY bettor discovery; CAPITALE Supabase completely prohibited (POLY v1.4 CANONICAL)

The owner rejected use of previously collected CAPITALE/SXF Supabase data for POLY and instructed the agent to **find football bettors and their records independently**, not by accessing or seeding from earlier dataset content. **This owner source change supersedes the entire v1.2/v1.3 SXF POLY-only active bettor source routing** and the obsolete earlier `poly.current_shortlist` / Supabase-driven methodology for POLY.

New approved POLY-only source contract:
- Official public **Polymarket Data API v2**: direct discovery via leaderboard, football-market participants, wallet history/activity/positions and supported PnL. Verify current version and pagination; Data API v1 scheduled to retire 2026-10-24.
- Official **Gamma** event/sports metadata to classify real football fixtures, condition/token IDs and settlement.
- Official public **CLOB** for entry/current feasible quote and depth; **Polygon** chain trade/settlement/redemption logs as needed for independent cashflow verification.
- **NEVER read, query, import, compare, or use for seeding active bettor candidates** any historical or current CAPITALE/SXF Supabase table/view/cache/export, including `public.polymarket_trades`, `public.polymarket_matches`, `tracked_wallets`, `tracked_wallet_bets`, `capitale.poly_wallet_*` and related objects.
- **Never use SXF POLY page** for POLY bettor discovery, selection, performance or current trade evidence.
- Previous ChatGPT/GitHub bettor identities/results may be read only as part of historical methodology/governance, never treated as a candidate list or fresh wallet data.
- POLY's new task is to **find / verify profitable football bettors / follow next clean bets**. Do not use aggregate market enthusiasm as bettor skill or substitute personal team predictions.

v1.3 position safety remains: 1.40+ odds screen for highlighted new bets; one economic position per wallet/event/market/side; hedge/SELL scrutiny; personal stake median previous 20–30 comparable positions; no empirically established stake-multiple uplift; quality tiers QUALIFIED / ESTABLISHED / PROVEN require verifiable history and adequate PnL completeness. Independent direct-source discovery must be demonstrated by exact origin URL, timestamp, sampling coverage and market/cashflow reconciliation.

**Do not modify any Supabase object as part of this POLY transition.** Old Supabase records remain historical and may still be read by separately governed SXF when permitted, but POLY must not access them for any purpose. GitHub serves the updated POLY rules; a runtime integration must load this new GitHub prompt rather than earlier Supabase current-methodology pointers.

Updated:
- `AGENTS.md` v1.8;
- `roles/poly.md` v1.4;
- `policies/poly_sources.md` v1.4;
- `methods/poly_methodology.md` v1.4;
- `schemas/poly_report.md` v1.4;
- `prompts/poly_start.md` v1.4.

Status: **POLY v1.4 CANONICAL source/method change, implemented in GitHub documentation**. No new direct API-wallet scan, verified bettor shortlist, continuous collector, or prospective performance improvement is claimed to have been completed by this documentation change. A future independently run report must prove the source boundary with official API evidence before any success claims.

---

## 2026-10-23 — NEWS MATCH IMPACT v1.4 CANONICAL

The owner explicitly replaced NEWS's older injury-led research and three-axis qualitative presentation with the Stuttgart–Gladbach-style comprehensive **NEWS MATCH IMPACT** report. NEWS v1.0–v1.3 research/presentation instructions are SUPERSEDED for new runs only. Their Git history and completed pre-match research snapshots must not be deleted.

### New mandatory research

Both clubs' coach/manager statements, player interviews, organized supporter actions and credible fan sentiment, stadium environment, local club journalism, match stakes, management/off-field developments, squad absences/returns, and rest/travel/training/material weather must ALL be investigated. Absences are one news family, not the default main lens. Research is symmetric and time-cutoff verified, with every material H# story sourced and deduplicated.

### New scoring and user-visible format

For each distinct sourced H# news event, show seven **-3 to +3 integer NEWS effect points**: home win 1, draw X, away win 2, Over 2.5, Under 2.5, KG Var, KG Yok. Do this even if the user supplied only one of the seven selections. Group multiple reports of the same underlying event, zero unsupported directional claims, and keep goal and KG complements reciprocal. Summarize with exact column totals; points are transparent uncalibrated subjective news effects, NOT win probabilities or calibrated confidence.

Exactly match the four numbered sections demonstrated in the Stuttgart–Gladbach v1 user-facing example: (1) sourced H# news/events; (2) 1X2 scored matrix/totals; (3) 2.5 Over/Under and KG Yes/No scored matrix/totals; (4) seven-outcome summary and brief submitted-pick NEWS effect. Include a short header and match-atmosphere opening. No extra numerical layers, confidence scores, arbitrary default injury emphasis or irrelevant appendices.

### Preserved base contract

CAPITALE agent separation; N1–N4 sources and explicit fan-source limitations; accurate factual provenance; no bettor/betting odds/SmartXFlow/Polymarket/ANALYST reports in NEWS; no future-data leakage after AS_OF; missing data is not positive or neutral evidence; historical run immutability and independent post-match reviews; FINAL alone makes A/B/C and betting recommendations.

### Updated files and status

- `roles/news.md` v1.4 CANONICAL — replaced previous active instructions.
- `methods/news_methodology.md` v1.4 CANONICAL — replaced previous research workflow.
- `policies/news_sources.md` v1.1 CANONICAL — extended fan/atmosphere evidentiary guidance without relaxing N1–N4 base rules.
- `schemas/news_report.md` v1.4 CANONICAL — seven-outcome H# impact matrix and arithmetic totals.
- `prompts/news_start.md` v1.4 CANONICAL — exact new runtime presentation.
- `AGENTS.md` version 1.9 — NEWS current-state and base governance alignment verified.

NEWS v1.4 is the active **methodology**; the point weights are explicitly UNVALIDATED as predictive effectiveness. Historical v1.3 data stay preserved.


---

## 2026-10-23 — ANALYST v1.4 — possession-opponent profiles and recent-match trend (EXPERIMENTAL)

The owner explicitly requested that **opponent habitual possession style** and **last 3 / last 1 match performance curves (score AND match statistics)** become the default primary research steps for future ANALYST analyses. The user rejected replacing them with speculative Monte Carlo calculations or subjective weight explanations.

New active EXPERIMENTAL workflow:
- Classify each analyzed team's **past opponents** using opponents' own pre-fixture habitual possession percentages, not the possession recorded solely against the analyzed team. Preliminary descriptive cohorts: HIGH >=53%, BALANCED strictly 47–53%, LOW <=47%, UNKNOWN where source unavailable. Report historic-profile verification status and prevent future-data leakage.
- Show real matches and split W-D-L, points, goals, xG/xGA/xGD and shots against possession groups, alongside venue and opponent-strength confounding. In small cohorts show limits rather than causal claims.
- For each team plot sourced **(i) match score/results** and **(ii) underlying statistical performance** chronologically. Discuss latest-three trajectory, whether last match improved vs preceding two, and previous-three benchmark when sample permits. Distinguish RESULT_UP from STATS_UP; do not infer reliable acceleration from only one fixture.
- Explain implications for the upcoming match with win/draw/loss or exact market preference routes; maintain v1.3 selection-specific failure modes, BTTS weaker-leg checks, source isolation, 0-100 ordinal score cautions, immutable as-of, and settlement audit.
- Missing stats/possession snapshots => explicit partial report. No invented values, charts or confident style classifications.

Created:
- `methods/analyst_v1_4_possession_form_experimental.md`
- `schemas/analyst_v1_4_possession_form_report.md`

Updated `roles/analyst.md` and `AGENTS.md` state/pointers. Original v1.1 canonical analytical baseline and historical v1.2/v1.3 reports remain preserved. **No empirical uplift or algorithm calibration claimed**; prospective evaluation remains open.


---

## 2026-10-23 — ANALYST v1.4.1 owner refinement: 55/45, first/second halves, opponent difficulty

The owner amended the active EXPERIMENTAL v1.4 methodology (no backdated alteration to historical v1.4/v1.3 match records):

1. Possession categories now HIGH **>=55%**, BALANCED **>45% and <55%**, LOW **<=45%**, based on each opponent's **historical pre-fixture habitual possession**, never in-game possession against the analysed team alone. Earlier v1.4 descriptive 53/47 bands are SUPERSEDED for NEW analyses, retained as historical method documentation in Git history.
2. Mandatory reporting order: **ALL current-season league games** and their opponent strength/style cohorts; THEN **latest 3 league games** results and underlying stats trend; THEN **latest 1 league game** versus the preceding two in both result and xG/xGA/shots/sot terms. Cups/European competitions separate; no selective omission.
3. If sourced, add **first-half vs second-half** possession, results, xG and shot splits and optional opponents' habitual pregame possession per half; if not available do not fabricate. A half-time score is not proof of half-by-half xG or possession.
4. Opponent **difficulty** is mandatory in every cohort and recent-form evaluation. A Real Madrid-level opponent and a Levante-level opponent cannot be treated as equally hard solely based on score/xGD. Baseline opponent strength, home/away, current form and tactical style are distinct; a strong team's recent poor form does not automatically make a lesser baseline team favored.
5. Quantitative opponent-adjusted xGD residual = observed xGD minus an actually available and defensible *pre-match expected xGD* conditioned on opponent strength and venue. If no validated historical baseline exists, do NOT fabricate a number; explain difficulty qualitatively. Recent results and performance graphs remain independent observations.

Updated: `methods/analyst_v1_4_possession_form_experimental.md` (1.4.1), `schemas/analyst_v1_4_possession_form_report.md` (1.4.1), `roles/analyst.md` (1.1.4) and `AGENTS.md` (1.11). No predictive improvement or half-time data availability has been claimed or measured. Prior snapshots preserved.


---

## 2026-10-23 — ANALYST v1.4.2 — owner confirms 3 factors, third is opponent logic (EXPERIMENTAL)

The owner finalized the **visible three-factor ANALYST research structure** for all new match analyses:

1. **TOPA SAHIP OLMA OYUNU:** Compare full current league season against opponent normal pre-match possession HIGH >=55%, BALANCED >45% and <55%, LOW <=45%, including first/second half where verified.
2. **FORM IVMESI:** Full league-season baseline, then last 3 league matches, then last 1 league match; separate score/points and statistical underlying-performance xG/xGA/xGD/shots/sot curves, with opponent-strength and venue context.
3. **RAKIP MANTIGI:** A distinctly labelled **qualitative football-reasoning** section analyzing current opponent strength and tactical matchup against recent opponents, why and whether prior results transfer, structural strength versus present form, and plausible win/draw/loss scenarios. Do not mechanically favor a seemingly in-form but weaker opponent; a Sociedad result against Levante is not equivalent to Sociedad performing against Real Madrid. No arbitrary number or unvalidated equation substitutes for contextual football reasoning.

The report must visibly contain all three in that order, then a brief evidence-based synthesis; preserve uncertainty and counterarguments, permitted ANALYST sources, and source cutoffs. v1.3 experimental selection-specific gating remains supplementary, not a replacement.

Updated:
- `methods/analyst_v1_4_possession_form_experimental.md` (v1.4.2);
- `schemas/analyst_v1_4_possession_form_report.md` (v1.4.2);
- `roles/analyst.md` (v1.1.5);
- `AGENTS.md` (v1.12).

No backtest, prospective improvement, real team match study, or change to historical picks is claimed. This is an owner-directed EXPERIMENTAL workflow refinement; existing canonical governance continues.


---

## 2026-10-23 — ANALYST v2.0 CANONICAL — owner locks exact Torino–Monza report plus full home/away opponent analysis

**Explicit owner instruction:** The TORINO–MONZA three-factor output is to be the EXACT format of every future ANALYST fixture/prediction-list evaluation, with ONLY one additional integrated requirement: both sides' complete current-season home-vs-away form against named opponents. No further or missing analytical factor. Old versions must be forgotten/deactivated for new analyses while historic outputs remain preserved.

### Active output and football reasoning (ONLY version for future runs)

1. TOPA SAHIP OLMA OYUNU: ALL completed current-season league matches for BOTH teams, opponent's historically habitual possession HIGH >=55%, BALANCED >45% and <55%, LOW <=45%, opponent-by-opponent score + xG/xGA/shot stats where sourced, group WDL/xGD. First/second-half comparison only when available.
2. FORM IVMESI: FULL league season summary first, then last THREE league matches, then LATEST ONE versus previous two, independently for score/points and underlying xG/xGA/xGD/shots/sot with two real source-backed graphs and consideration of rival difficulty.
3. RAKIP MANTIGI: football reasoning that compares opponent's actual quality and playing style to earlier opponents, transferability of results, base ability against recent form, home and away matchup mechanics and realistic win/draw/loss scenarios. **Mandatory HOME/AWAY subsection within #3, never fourth factor**: list ALL HOME and ALL AWAY league games of EACH of the two clubs, match-by-match with named opponents, score, venue, quality and available xG/shots; emphasize HOME-TEAM-at-HOME vs AWAY-TEAM-away. Neither party's opposite venue games are omitted.
4. Short THREE-FACTOR SYNTHESIS and evidence-based football interpretation / conditional lean only; no extra factor, old arbitrary 0–100 score, Monte Carlo, unsupported probabilities, current injury/news or odds/market/sxf/poly evidence.

### Governance and execution

- `methods/analyst_methodology.md` now v2.0 CANONICAL, official single source of current analyst method.
- `schemas/analyst_report.md` now v2.0 CANONICAL, new report shape.
- `roles/analyst.md` now v2.0 CANONICAL.
- `prompts/analyst_start.md` now v2.0 CANONICAL, actual runtime bootstrap used for new runs.
- `AGENTS.md` v1.13 routes to v2.0.
- `prompts/README.md` documents one active analyst route.

All preexisting ANALYST v1.1, experimental v1.2/v1.3/v1.4.x selection/score/probability or optional-report logic are **SUPERSEDED and INACTIVE** for new analyst reports. Historical reports and old method/code revisions remain in the repository's git history for auditing, never retrospectively mutated or represented as calibrated. Old method files are marked superseded where update succeeded; legacy schemas should be treated as superseded regardless of historic file header. Prior experimental validation notes remain historical, not instructions. Other departments' methods stay untouched.

This action changes GitHub instructions and the analyses produced when those instructions are followed. It does NOT claim an autonomous agent/deployment was changed or that predictive accuracy has been validated.

---

## 2026-10-23 — NEWS MATCH IMPACT v1.4.1 — fan-event materiality filter

Owner correction to NEWS: arranging an ordinary away-fan coach/bus for HB Køge at Hvidovre is not reliable evidence of a material on-field effect, even if officially confirmed. Previously assigning -1 to home and +1 to away merely because a bus was organized was unjustified. **Original pre-match reports remain immutable**; this rule corrects all NEW runs instead of silently changing historical picks.

Active v1.4.1 CANONICAL NEWS filter:
- Continue researching both teams' fan/stadium atmosphere as one of eight mandatory categories, but **exclude ordinary fan travel buses, supporter meet-ups, ticket campaigns, scheduled commonplace choreography, routine sellouts, normal generic support, and equivalent PR as non-material H# stories**. They are neither news-table filler nor 1X2/Over/Under/BTTS points.
- Only report extraordinary, independently verified events with a credible specific match-operation, preparation or playing-condition mechanism, such as material boycotts/protests, crowd incidents, stand closures or substantial attendance restrictions. Even verified exceptional crowd events do NOT automatically imply positive/negative score; interpret uncertainty separately.
- Apply the match-specific football-impact gate to all stories; ordinary coach platitudes and generic promotional narratives also get excluded. If researched fan/stadium category has no material event, state `NO_MATERIAL_FAN_NEWS` in evidence gaps.
- Preserve seven outcome scoring, -3..+3 points for material events, exact sums, N1–N4 credibility, exact AS_OF, role isolation and independent immutable pre-match archive.

Files modified: `roles/news.md` v1.4.1; `methods/news_methodology.md` v1.4.1; `policies/news_sources.md` v1.1.1; `schemas/news_report.md` v1.4.1; `prompts/news_start.md` v1.4.1; `AGENTS.md` v1.14; `MILESTONE.md` new section. No model calibration or outcome improvement is claimed.

---

## 2026-10-27 — Owner-approved EARLY CORE odds ceiling 2.35 (v0.4.1)

The owner explicitly approved a **maximum SmartXFlow 1X2 team-win odds of 2.35 inclusive** for the T-72/T-60/T-40/T-24-origin **EARLY CORE** signal at the exact match-specific **decision timestamp**. The gate is on the selected side's current decision-snapshot quote, not on the historical early-origin quote. Missing valid decision odds produces no EARLY CORE recommendation. Existing Retention-55 and money/share checkpoint thresholds remain unchanged. EARLY T12, V1, V2, HEAVY, SURPRISE and non-1X2 engines are unaffected; other engines can still trigger after EARLY CORE is excluded. No older archived v0.4 signals/results are modified.

Historical 9–25 October retrospective coverage: original EARLY CORE 55/83 (66.27%); applying <=2.35 to the recorded decision odds produces 52/77 (67.53%). Six archived signals >2.35 (3 wins / 3 losses) are excluded by the newly approved ceiling. This is an **in-sample descriptive comparison**, not prospective evidence of improved prediction. Separate 26 October scan lists four qualifying EARLY CORE signals, all winning based on independent dated result reports; these are not yet incorporated into the canonical 9–25 October outcome table.

Source of research: `SXF_arastirma_arsivi/sinyal_performanslari/EARLY_CORE_235_Kazanan_Kaybeden_T8_Research_2026-10-27_v1.md`. Canonical changes: `roles/sxf.md` and `methods/sxf_methodology.md` v0.4.1 and `AGENTS.md`. This is a **methodology/rulebook update**, not evidence of a deployed live SXF scraper/alert-engine change or altered Supabase settings. The runtime must be synced and independently checked before asserting that the cap is enforced by production services.


---

## 2026-10-28 — Owner retires standalone EARLY_T12 recommendations (SXF v0.4.2 documentation)

**Explicit owner instruction:** Remove EARLY_T12 as an independent signal motor for ALL new SXF recommendation scans. Do not create new EARLY_T12 labels/recommendations merely because T-12 top-money TEAM >= £1,000 and >=80% selected share occurs. T-12 money/odds checkpoints can still be retained as neutral observational data and can contribute to measuring the existing EARLY CORE Retention-55 rule; they cannot originate a new EARLY CORE trigger. When separate active V1/V2/HEAVY engines fire, those can still be reported on their own terms, without an EARLY_T12 vote or signal duplication.

**Preservation:** No historical raw data, Pratik Arşiv, T-12 output, results, settlement, or performance research should be deleted or rewritten. Distinguish past frozen EARLY_T12 tags from forbidden *new* tags. EARLY CORE T-72/T-60/T-40/T-24 and its prior <=2.35 decision odds cap remain effective in the documented active v0.4.2 rules. The proposed EARLY CORE v2 research (<2.00 odds and early-origin share <95%) is a separate NOT-YET-ACTIVATED candidate.

**Rationale:** Retrospective 9–26 Oct EARLY_T12: 106 wins / 166 settled signals = 63.86%, including 1 unresolved historical signal; without HEAVY 64/108 = 59.26%, with HEAVY 42/58 = 72.41%; overlap is not independent confirmation. Source: `SXF_arastirma_arsivi/sinyal_performanslari/EARLY_T12_PERFORMANCE_2026-10-09_26_RESEARCH_v1.md`. These are historical descriptive rates, not predictive guarantees.

**Scope / runtime truth:** `roles/sxf.md`, `methods/sxf_methodology.md`, `AGENTS.md` updated. This is a repository methodology/rulebook decision, **NOT proof that executable code, GitHub Actions, Supabase configuration, Telegram delivery or a running live deployment has been disabled**. Runtime changes and smoke-test are a separate task. Historic outputs are untouched.

---

## 2026-10-28 — Owner selects DAILY T-6 primary, T-8 fallback as the SXF default (v0.4.3 docs)

The owner explicitly corrects the earlier assistant's omitted Parma–Udinese BTTS YES signal: **all routine daily SXF scans must use each fixture/market's T-6 decision point if formed and valid; only if T-6 is not yet reached or is missing/invalid, fall back to T-8 if already reached and valid.** The 2026-10-28 20:30 TSİ Parma–Udinese BTTS YES T-6 observation at 14:27 TSİ: SXF 1.84, share 62.4%, money £1,996.3, qualifying despite current share later dropping to 51.4% at 16:00. The assistant's previously shown live-current-only omission was wrong.

Operational semantics: per-fixture target T-6 = kickoff minus 6h, T-8 = kickoff minus 8h (never one shared batch clock); distinct `run_at_utc` vs `decision_as_of_utc`; strictly <= checkpoint-source timestamps and correct source freshness; preserve checkpoint signals independently of later market changes, with optional later-state note. **A valid T-6 that did not trigger does NOT permit a switch to T-8 merely to obtain a positive signal.** No data at either point produces an explicit pending/missing case. The global odds floor >=1.30 and underlying engine rules are unchanged. EARLY_T12 remains retired; EARLY CORE v2 / EKOL 3 / OVER_STRONG stay shadow. Old pre-match and retrospective archive outputs remain untouched.

New default mode: `CHECKPOINT_DAILY_T6_FALLBACK_T8`. Former `DYNAMIC_AS_OF_V04` remains available by **explicit user request only**. `CHECKPOINT_RESEARCH_T6_FALLBACK_T8` describes retrospectively reconstructed historical cohorts and must remain provenance-distinct from the daily pre-match scan. Updated: `AGENTS.md` 1.16, `roles/sxf.md` 0.4.3, `methods/sxf_methodology.md` 0.4.3, `schemas/sxf_report.md` 0.4.3, `prompts/sxf_archive_scan.md` 1.1.0, `methods/sxf_archive_methodology.md` 1.1 and `schemas/sxf_archive_schema.md` 1.1. **Only repository documents/schema were updated; production/SXF dashboard alert runner, Supabase configuration, or deployed bots were not verified/modified.**


---

## 2026-11-06 — ANALYST v2.1 CANONICAL: owner approves 0–100 user-selection SUPPORT score

Owner instructed ANALYST to continue its exact three-factor Torino–Monza v2.0 method, but include a score out of 100 for each user's specific pick. A v2.1 additive output field is approved: "Tercih destek puanı: N/100", with explicit evidence for and against, and data coverage limits. This is an ordinal evidence support score only, NOT a calibrated win probability, bookmaker-implied probability, expected value, or FINAL category. Descriptive anchors: 0–39 strongly contradicted; 40–49 tending against; 50 mixed; 51–69 conditional support; 70–84 strong support; 85–100 exceptionally convergent strong evidence and rare. No artificial mathematical formula or historical v1.3 scoring engine; score null ("veri yetersiz") if sufficient evidence unavailable.

The full same-season opponent-possession records, last-three and last-one performance graphs, opponent quality and ALL home/away fixtures of BOTH sides remain mandatory as in v2.0; no fourth factor. Other-department inputs, future information and mutation of historical reports remain prohibited. Updated: AGENTS.md, roles/analyst.md, methods/analyst_methodology.md, schemas/analyst_report.md, prompts/analyst_start.md. Previous v2.0 ban on any numeric score is superseded only in this specific respect.

---

## 2026-11-06 — NEWS MATCH IMPACT v1.5 CANONICAL — per-selection /100 news-support index

Owner-approved change **ONLY to user-facing scoring presentation**: keep all NEWS v1.4.1 two-team research, eight news categories, fan-event match-materiality exclusion, N1-N4 citations/AS_OF, H# news rows, seven signed -3..+3 event columns, seven signed market totals, no contamination and independent FINAL role unchanged. After scoring each match, the **exact user-supplied preference** receives one transparent NEWS support index out of 100: `clamp(50 + 10 × corresponding signed NEWS total T, 0, 100)`. Examples: +3→80/100, +2→70/100, +1→60/100, 0→50/100, -1→40/100, -2→30/100, -3→20/100. Show ONLY in existing 4. NEWS sonucu and aggregate selected-preference table; no additional system or section.

IMPORTANT: **100-point index is not a predicted win probability, calibrated model confidence, bookmaker odds or FINAL decision**. If T=0 due to no credible relevant news say "veri yetersiz"; if independent credible impacts net to zero say "haber etkileri dengelendi". The earlier v1.2 arbitrary 0-100 confidence remains retired; this v1.5 score is only a deterministic display conversion of the owner's v1.4 signed NEWS sum. Do not retroactively modify any archived prematch report.

Repository docs updated: `roles/news.md` v1.5; `methods/news_methodology.md` v1.5; `schemas/news_report.md` v1.5; `prompts/news_start.md` v1.5; `policies/news_sources.md` v1.2 source provisions unchanged; `AGENTS.md` v1.18. No runtime deployment or empirical calibration is claimed.

---

## 2026-11-06 — NEWS MATCH IMPACT v1.6 CANONICAL — owner-selected exact /100 judgments

The owner rejected NEWS v1.5's automatic 10-point jumps (`50 + 10 * signed_news_total`) and explicitly requires NEWS itself to choose a single precise integer out of 100 for **each user-supplied preference** (for example 75, 83, 61). The prior v1.5 fixed conversion is **SUPERSEDED for new reports**; its historical repository record must be preserved.

NEWS v1.6 keeps ALL original v1.4.1 research, eight news categories, direct on-field impact and routine-fan-event exclusion, N1–N4 evidence policy, independence, prematch AS_OF, numbered H# stories, per-story -3..+3 seven outcome matrix, seven signed totals, same four numbered report sections, and historical prematch immutability. The ONLY change from v1.5 is: for EACH supplied selection, assign one **individually reasoned 0–100 integer NEWS support score** considering quality/strength of actual sourced news, direct football mechanism, current significance, credible replacements/mitigation and opposed evidence. Do NOT use fixed multiples of ten, rounding to tens, any simple conversion of signed impact totals, or a percentage interpretation. The /100 should be coherent with signed NEWS direction; if no material source exists display 50/100 with explicit **veri yetersiz**, not invented confidence. Display only in existing "4. NEWS sonucu" and optional selected-preference list summary. Score is subjective and UNCALIBRATED, never win probability or FINAL betting decision.

Updated: `roles/news.md` v1.6, `methods/news_methodology.md` v1.6, `schemas/news_report.md` v1.6, `prompts/news_start.md` v1.6, `policies/news_sources.md` v1.3 (same source rules), `AGENTS.md` v1.19. This is methodology/documentation only; no predictive calibration or deployed runtime update is claimed.

## 2026-11-20 — Owner-approved sequential manual report handoff (operational)

User approved `SXF → ANALYST → NEWS → FINAL → website` manual report workflow; no betting methodology, weights, evidence scopes, as-of gates or category thresholds changed. `prompts/manual_report_chain.md` defines full reports, two closing SXF tables, two closing ANALYST tables, NEWS closing table, and FINAL output/publishing state. The next specialist receives ONLY neutral match/selection/fixture/run/as-of routing; original full reports are retained for FINAL, not recycled as independent evidence. For SXF daily run the **active v0.4.3 T-6 primary/T-8 permissible fallback** wins over superseded dynamic-default wording in old bootstrap; dynamic AS_OF is explicit-only. Missing POLY report is NO_EVIDENCE under existing FINAL v0.2 missing-data rules. Current live Commander local uploader supports ANALYST/NEWS/SXF only; the FINAL writer and end-to-end site persistence still need engineering and verification. Do not mark them completed until live read-back.

### 2026-11-20 — Commander staging script implemented (not website persistence)

`tools/manual_report_inbox.py` committed; deployed as private `/opt/capitale-report-chain-inbox.py` on authorized smartxflow server. Tested synthetic `save` SXF/ANALYST/NEWS, SHA256 manifests, `status` and `bundle`, deleted all synthetic staged artifacts. This permits FINAL to retrieve all three unchanged full reports when supplied only NEWS's last run_id table, provided each prior agent had Commander access and successfully staged its own report. Not an end-to-end live report publication. FINAL's authorized DB writer and /admin/software display still pending.

## 2026-11-20 — Agent-tree cleanup: single active sequential workflow

**Owner request: remove obsolete agent files directly; preserve source/method integrity.** The active default is `SXF → ANALYST → NEWS → FINAL → website` (see `prompts/manual_report_chain.md` v2.0). SXF full reports always end with 1–3 numbered findings **per fixture/market/selection**, minimum one even when the finding is a clearly labelled nonverification; then only neutral selection routing reaches ANALYST. ANALYST and NEWS deliver their full independent reports with simple handoff tables. FINAL alone may synthesize the three original full reports, with optional independent POLY; absence is `NO_EVIDENCE`.

Old individual SXF/ANALYST/NEWS web-publishing instruction sections were **replaced** by private report staging + FINAL-only website ownership; authentic backend/publisher authorization and admin read-back remain necessary. Reports are not published by merely saving to the private Commander inbox. Final site writer **still not implemented/verified** (issue #8): this documentation cleanup must not be described as an end-to-end production data publishing test.

**Deleted from main, recoverable from Git history:** `methods/analyst_v1_2_experimental.md`, `methods/analyst_v1_3_experimental.md`, `methods/analyst_v1_4_possession_form_experimental.md` and their three `schemas/analyst_v1_[2,3,4]*` experimental schema documents; plus two obsolete root-level `CAPITALE_SXF_YENI_SOHBET_TAM_DEVIR_2026-10-26.md` and `CAPITALE_SXF_YENI_SOHBET_TAM_DEVIR_2026-10-27_EARLY_CORE_FIYAT_ESIGI.md`. Historical mentions of these old paths earlier in this MILESTONE refer to Git history, not present-day active files. Core methods v2.1 / NEWS v1.6 / SXF v0.4.3, research archives, POLY and founder/media scripts were retained untouched.

**Remaining validation risk:** `tools/manual_report_inbox.py` checks UUID syntax and stored report SHA256 but does not independently prove that the UUID is a live `capitale.research_runs` record nor that the three reports match the same fixture/market/selection and AS_OF; FINAL must verify canonical run metadata, pairwise matching and provenance before publishing. Future owner-approved engineering should close that gap rather than declaring every `ready_for_final:true` a successful validated report. Existing independent report sources, past frozen runs and historical data are unchanged.

## 2026-11-20 — Per-agent independent contract audit and Commander smoke checks

User requested individual recheck of the cleaned active system. Reopened active role + method + schema + bootstrap for each SXF/ANALYST/NEWS/FINAL and their source policies. **Static contract tests passed 27/27:** SXF 6/6, ANALYST 6/6, NEWS 8/8, FINAL 7/7. These are **GitHub document-consistency checks**, not evidence that live research agents or web publishing have successfully completed end-to-end runs.

Fixes after audit (presentation/metadata compatibility only, no research thresholds):
- ANALYST and NEWS complete original three-factor/five-part analysis before appending owner-required **unscored handoff summaries**; corrected old "no additional section" wording. ANALYST's numeric placeholder now explicitly belongs to A (not NEWS N).
- FINAL POLY is truly optional. Schema marks a missing POLY structural/effective percentage **null**, not a fabricated 5%-15% vote. When a genuine qualified POLY report is present, the previous lower band remains unchanged; no new redistribution or reliability formula.
- Added `run_id` and `fixture_uid` neutral metadata to all four role report schemas. Removed duplicate SXF `run_at_utc` line. This metadata does not validate a canonical DB research run.
- The SXF routing-AS_OF timestamp remains the SXF signal checkpoint; ANALYST and NEWS record their **own actual report-AS_OF** as separate pre-match evidence cutoffs. FINAL validates each against FINAL decision time, not by artificially forcing all three to have equal AS_OF.

**Live Commander private inbox smoke tests** ran in auto-cleaned temporary directory with synthetic original reports: staged 3 different specialist texts, SHA256 checked, status returned `ready_for_final: true`, bundle assembled, invalid UUID rejected. This exposed a real gap: *even different/mismatched fixture reports* under a syntactically valid random UUID receive `ready_for_final:true`, because the inbox checks role presence and SHA256, **not canonical `research_runs` existence or pairwise fixture/market/selection consistency**. FINAL must explicitly verify these before synthesis; the CLI semantics must be hardened before unrestricted publish automation. No sample/test bets or site records written.

**Live site writer check:** `/opt/capitale-report-uploader.py` exists for SXF/ANALYST/NEWS, `/opt/capitale-final-publish.py` not installed, `POST /api/capitale/agent-bridge/reports/final` returned 404 for empty test payload; GitHub issue #8 remains OPEN. No honest end-to-end FINAL publication claim is possible yet. No GPT Action or user-visible token is required for the intended Commander flow; the actual authorized FINAL publisher is still separate engineering.

Historical ANALYST experimental markdown was previously deleted from main; Git history retains it. No live research run, production analysis, source archive, or actual report was modified by this audit.

## 2026-11-20 — DIRECT SITE workflow, live real SXF import (replaces staged-only default)

Owner-approved direct department publication: **SXF → ANALYST → NEWS → FINAL**, with each specialist writing ONLY its own FULL original report to the canonical site's run, while neutral fixture/market/selection/run routing protects the next specialist's independence. Canonical v3.0 `prompts/manual_report_chain.md`. Private Commander inbox remains an optional manual fallback.

**Live SXF verified implementation:** `tools/capitale_sxf_software_sync.py` deployed as `/opt/capitale-sxf-software-sync.py`; polls raw SmartXFlow `public.sxf_base_signal_events` `kind=FINAL_SIGNAL` with eligible original engine/fixture/checkpoint/market/selection, source observed no later than decision, odds >=1.30. V1+V2 and Stable+Premium collapse into one selection with source engine tags. Watch-only SURPRISE remains informational. Reference price movement O% is calculated only with verified same-market older moneyway snapshot. 1–3 truthful source-based SXF bullets per selection. No preprocessing from future data or fake fixture.

**Production verified 2026-11-20 UTC ~17:08:** 18 original `FINAL_SIGNAL` events yielded 14 unique fixture/market/selection groups; 14 canonical research_runs and 14 SXF agent_reports persisted; each returned actual report_id/version and readback original input SHA256. `public.capitale_admin_software_feed()` readback contains exactly 14 runs. All 14 are partial (SXF ready; A/N missing). Fourteen real source entries are published as data, NOT proven successful betting picks. At this point five SURPRISE entries have `watch_only=true` and are NOT direct winner recommendations. These signals were generated by original SXF motor V3, not invented by assistant.

Production DB bug `public.capitale_submit_agent_report` used malformed JSONB key operator `p_report? | array` and returned SQL error 42883; corrected to `p_report ?| array` with function grants and method otherwise preserved. Its report-time validation now keeps SXF as_of tied to original checkpoint cutoff while allowing independent ANALYST/NEWS research as_of before kickoff (and before now), so later specialist reports can attach to the SAME run. This is time validity only, not permission to use post-match data.

**Auto sync:** `tools/capitale_sxf_software_watch.py` / `/opt/capitale-sxf-software-watch.py` is scheduled by server `/etc/cron.d/capitale-sxf-software-sync` every 3 minutes and uses bounded monotonic event watermark, a lock, retry and source-hash idempotency. Initialized after first 14 readback verifications. Original public tokenless writer endpoint `/api/capitale/agent-bridge/reports/:department` blocked externally by nginx 403; direct writes use private server-side Commander and private role credentials (never in chat/browser). Nginx config validated and reloaded successfully, site otherwise unchanged.

**Reader and future A/N publishing:** `tools/capitale_report_uploader.py` is live `/opt/capitale-report-uploader.py` (role-isolated exact report ID/version/input-hash readback). `tools/capitale_site_report_reader.py` live `/opt/capitale-site-report-reader.py`: validates canonical fixture/run, all three role report statuses, market/selection match and pre-kickoff as_of; blocks FINAL unless all three are actually recorded. Tested live SXF-only run: ready_for_final=false, A/N MISSING and --require-all exit 2 (correct). No fabricated A/N report was uploaded.

**Not yet complete:** a single fixture with multiple different active market/selections is fail-closed by the importer to avoid silently hiding one; expand Software projection before declaring full support. FINAL's own secure A/B/C writer and display/readback still missing (GitHub issue #8); final site record must not be claimed until real verified. Independent A/N upload of a genuine complete pre-match report still awaits the user's first actual report; synthetic DB reports were not created. These gaps are tracked, do not call this full end-to-end ready.

## 2026-11-20 — OWNER OVERRIDE: actual browser UI direct per-agent forms (v4.0)

The previous v3.0 instruction to use Commander's CLI report uploader for each department was explicitly REJECTED by the owner. The new ACTIVE default is physical browser navigation to `https://betcapitale.com/admin/software?agent=sxf|analyst|news|final`, choosing a real match/run and **clicking the role's own on-page Edit and Save controls**. User does not want a hidden API/JSON CLI workflow.

Implemented on live `/app/betcapitale/dist` from `/opt/capitale-agent-bridge-stage-20261120/betcapitale-site` built source with rollback copy at `/app/betcapitale/dist.rollback-direct-agent-ui-20261120`: on-page SXF/ANALYST/NEWS editors accepting actual research AS_OF, original full report, ordinal A/N if applicable, 1-3 source-grounded English bullets, genuine source evidence; FINAL has its own decision/category/full report editor, visible only when all three original specialist full reports are present. Agent focus modes hide other researchers' contents in ANALYST/NEWS pages.

Authenticated/admin-only same-origin POST `/api/admin/capitale/software/role-report/:runId/:role` builds per-role version with real market/selection derived from verified original SXF report and source-specific role server credential, requires pre-match evidence cut and minimum original report/evidence, computes full content hash and checks actual role/run/report_id/version/hash readback. FINAL separate authenticated/admin-only `/api/admin/capitale/software/final/:runId` endpoint uses dedicated public PostgREST service_role-only functions `capitale_admin_save_final_browser` / `capitale_admin_get_final_browser`; refuses if fewer than 3 full matched reports, kickoff passed, mismatched market/selection or stale cuts. Storage in `capitale.final_recommendations` is append-only versioned and returns ID/version readback. No sample fabricated reports/decisions have been published. Other role records are not altered.

`npm run build` + tsc passed; live admin page and home returned 200; unauthenticated write POSTs returned 401, old public tokenless bridge remains blocked with nginx 403. Migration privilege check: service_role=true, anon/authenticated=false for FINAL RPC. Need first **genuine authenticated browser GUI** run (SXF full specialist report, ANALYST full, NEWS full, FINAL full) to claim end-to-end operation. Commander provides OS shell/files, NOT a first-party browser click tool; individual agent must have actual browser-control capability (e.g. Work) or use a specifically authorized GUI/browser automation session. Prompt messages may not silently claim clicks happened.

Source code stage: `server/agent-report-routes.ts`, `client/src/pages/admin-software.tsx`, `client/src/pages/admin-software-reports.tsx`. Rollback copy retained. This section supersedes earlier v3.0 and FINAL-writer-missing notes, which refer to the pre-browser-editor state. Preserved SXF source auto-import, current 1–3 mandatory SXF findings, source isolation and existing analysis methodologies.

## 2026-11-24 — Human editorial source shortlist (DRAFT)

Owner asked to retain Sports Mole, Sportsgambler, SportyTrader and Betfair Blog as candidate supplementary human-analysis sources and prevent ANALYST from adopting their predictions automatically. Registered in `policies/analyst_human_sources.md` v0.1. Proposed independent frozen baseline, separate claim-only extraction, forecast/odds exclusion, primary-source verification, counterevidence and deduplication are DRAFT; no active role/method/source-policy change, implementation or empirical validation is claimed. Existing NEWS/current-news separation and ANALYST v2.1 remain active pending owner approval of the new method.

## 2026-11-24 — Editorial source registry expanded to 14 (DRAFT)

Owner approved retaining ten additional country-specific sources: Wettbasis (Germany), InfoBetting (Italy), BetBrothers (Spain), Ligaportal (Austria), RueDesJoueurs (France), Foxbet and Betarades (Greece), PariuriX (Romania), Rekatochklart (Sweden), BetXpert (Denmark), alongside the previous four international sources. Single registry `policies/analyst_human_sources.md` v0.2 includes URLs, languages, competition-country routing, discovery status and anti-anchoring rules. Added explicit startup pointers to `policies/analyst_sources.md`, `roles/analyst.md`, and `prompts/analyst_start.md`. Only documentation/registry changed: canonical ANALYST v2.1, A1–A4 source restrictions and NEWS isolation unchanged; claim-only extraction and live usage remain pending approval and implementation.

## 2026-11-24 — ANALYST DATA source directory (CANONICAL REFERENCE)

Owner approved adding the 18 previously proposed DATA sources in their stated priority order. Added `policies/analyst_data_sources.md` v1.0 with four ordered groups, individual source URLs, data-need routing, official-source priority, AS_OF/provider/coverage checks, and strict exclusion of forecasts/odds/news. Linked from `policies/analyst_sources.md` v1.1, `roles/analyst.md`, and `prompts/analyst_start.md`. The 14 HUMAN sources remain separately registered as DRAFT; total named references 32. ANALYST v2.1 methodology, scoring, department boundaries and runtime unchanged. No live coverage or automated-access audit claimed.

## 2026-11-24 — ANALYST v3.0 CANONICAL autonomous evidence research

Owner approved independent DATA baseline, isolated HUMAN claim-only discovery, autonomous hypothesis/questions and iterative research, mandatory counterevidence, and evidence-only report. Retired v2.1 three-factor format, mandated graphs, A/100, directional lean and predictions for new runs; historical reports immutable. DATA 18 and HUMAN 14 registries active within source boundaries. Whole-fixture research isolated from routing selection; no NEWS or other department evidence. Required READY gate with structured audit and repository validator; incomplete or unavailable isolated extraction/validation is BLOCKED/PARTIAL, no completed site save. Genuine no usable HUMAN coverage after compliant discovery is a limitation. Updated constitution, ANALYST role/method/schema/bootstrap/source registries, browser chain v4.1, FINAL intake and NEWS handoff references. Legacy A field must be blank/null, no invented replacement. NEWS and FINAL methodologies otherwise unchanged. Repository policy and structural validation are not proof of model compliance, factual research, isolated extractor deployment or live website/API enforcement. Production integration and genuine match trials remain pending.

### ANALYST v3.0 gate and routing verification
Added `tools/validate_analyst_v3.mjs`: structural READY audit checker, rejects wrong version/status, missing startup/isolation, temporal violations, missing teams/local HUMAN discovery, absent counter-tests/inquiries, disallowed score/routing fields and broken references. 17 synthetic cases executed against the validator function (17/17 expected outcomes); CLI execution, semantic/factual verification and production server gate not yet independently tested. Added isolated HUMAN worker prompt `prompts/analyst_human_extract.md`; documented separate blind fixture input and post-freeze routing in SXF role/prompt/schema and browser chain. SXF research/engine thresholds, NEWS analysis/scoring and FINAL weighting unchanged. No real production report or website changes performed.

## 2026-11-24 — ANALYST per-match report download and findings (owner-approved)
Admin Software V29 live: optional .md import, immutable stored report export via Download full ANALYST report (.md), latest actual saved 1–3 bullets under Statistical analysis, A field hidden/null. Full report includes all research, verification, source and audit records, user can download and forward to FINAL. Sequential per-fixture completion/save/download check and concise batch summary. No public report exposure, no database or other-role method changes. Exact patch and deployment note in deployments/betcapitale/. Syntax and 7 exporter checks passed; isolated real Chromium file download matched full UTF-8 body; live HTTP 200 and asset hash verified. Authenticated real save/readback and integrated v3.0 quality gate/isolated extractor still not verified; no fake reports saved.

## 2026-11-24 — ANALYST v3.0.1 operational correction (ACTIVE)
Observed failure: user supplied nine fixtures and agent marked all BLOCKED before DATA because the mandatory independent HUMAN worker was unavailable. This was an engineering design error: a non-deployed optional anti-anchoring mechanism was a hard startup dependency. Superseded that requirement. Default one ANALYST, frozen DATA baseline then self-filtered HUMAN claims, source-attempt/exposure log and independent verification/counter-tests. Real isolated worker optional; self-filtering not equivalent to blindness. No usable HUMAN coverage after actual attempts is a limitation. DATA starts without checking worker/validator/browser capability as prerequisites; actual validator PASS still required at report stage; unavailable validation preserves research as PARTIAL, site failure affects delivery only. Same agent may switch to post-freeze routing/delivery. New audit protocol_revision 3.0.1; unchanged report file and 1–3 bullets. No new server deployment or live research claim. Earlier mandatory separate-worker notes are historical. Other department methodologies unchanged.

Verification: readback of 14 updated files; executed actual retrieved validator function against 15 synthetic cases, 15/15 expected results (single-agent no-worker and logged exposure accepted; fake worker, missing source/countertest, old revision, prohibited inputs and scores rejected). No real match report submitted; no live server change in this correction.

## 2026-11-24 — ANALYST v3.0.2 (ACTIVE): HUMAN is a source category only
Owner clarified that no HUMAN agent was ever planned. Removed the entire separate-worker concept (including optional worker mode, identity, isolation metadata and validation branches) from active ANALYST instructions, policy, schema and validator. One ANALYST directly researches the 18 DATA and 14 HUMAN sources, verifies claims, performs autonomous inquiry and counter-tests, and saves full Markdown plus short findings in Software. No new department, runtime or deployment dependency. Existing DATA→HUMAN sequence, source boundaries, quality gate and delivery contract unchanged. Earlier separate-worker descriptions in historical milestones are superseded, not current instructions. New audits use protocol_revision 3.0.2; browser chain v4.4. Readback of 13 active files checked for old worker requirements; acceptance checklist corrected. Actual retrieved validator function tested with 13 synthetic cases, all expected outcomes: valid source-only research and evidence checks retained; obsolete worker metadata rejected. No real match analysis or site change in this correction.

## 2026-11-24 — NEWS source directory (owner-approved source expansion)
Created canonical `policies/news_source_directory.md` and linked it to NEWS role, startup, method, schema, source policy and system constitution. 52 named entry URLs across international media/UEFA and 19 domestic football jurisdictions: 17 from the 34-league crest catalog plus Romania and Slovakia. Public entry retrieval: 36 readable, 16 limited/unavailable in this tool; not a universal free-access guarantee. Primary club/organizer, local-language beat reporters, supporter and local sources are discovered dynamically per fixture. Require actual source search/provenance log, material follow-up and appropriate alternatives; no mandatory all-domain scan or blocked startup for an individual unavailable publisher. No new agent, paid access, scraper or site/DB changes. NEWS v1.6 scoring and output contract retained pending separate owner decision on redesign. Other role methods unchanged.

## 2026-11-24 — ANALYST v3.0.3 research quality (ACTIVE, owner-approved)
Bodø/Glimt–LASK review exposed incomplete comparable xG coverage, low incremental HUMAN value, insufficient matchup analysis and premature closure in a nine-fixture batch despite structural PASS. Preserve the single ANALYST, 18 DATA/14 HUMAN registry, independent baseline, evidence-only research, countertests and Software Markdown/short findings contract. Added mandatory DATA COMPLETENESS, RESEARCH DEPTH and RESEARCH CLOSURE duties with structured quality audit: both teams' justified data scopes and actual per-unit attempts/gaps/alternative retrieval, editorial contribution review, two attack-defense matchup directions, evolving lead log and closure review. Material NOT_SEARCHED, critical unresolved gaps, open material leads, or unfinished material work due to batch/session limits prevent READY. Genuinely unavailable noncritical evidence can remain with documented attempts and limitations. No fixed question/metric quota, new score, agent or runtime dependency. New research uses protocol_revision 3.0.3; previous versions are immutable. Browser chain v4.5 and FINAL intake aligned; NEWS/SXF/FINAL decision methods and production site unchanged. The actual updated validator function passed 27/27 synthetic acceptance/rejection cases. The original Bodø report's JSON was rerun unchanged and rejected for new intake (old revision and absent quality records); this is not independent proof of research quality or a revision of its original status. Structural checks cannot prove factual truth, authentic searches, actual completeness or semantic depth. No new match research or production server gate deployment performed. Next empirical step: real fixture report quality review, including full match-series source checking and a comparison with the original report.

## 2026-11-24 — NEWS v2.0 autonomous evidence research (ACTIVE; Software upgrade pending)
Owner approved NEWS redesign. Retired v1.6 -3/+3 and N/100, neutral numeric placeholders, preference-directed research and signed totals for new reports. Retained 52 source entries, N1–N4 reliability, eight families, both teams, AS_OF, materiality and role separation. One NEWS agent performs discovery, autonomous follow-up, verification, conditional mechanisms, counterevidence and closure. NEWS COMPLETENESS, RESEARCH DEPTH and RESEARCH CLOSURE required, with structured audit and actual tools/validate_news_v2.mjs PASS plus factual/semantic review. Retrieved validator executed against 24 synthetic cases, 24/24 expected; no real match research or end-to-end save tested. FINAL intake updated only, decision/weighting method unchanged. Analyst-to-NEWS neutral fixture handoff, separate post-freeze routing. Full Markdown plus 1–3 factual English findings or truthful no-material-news coverage statement. Existing admin V29 editor inspected: NEWS full report field exists, N is optional and backend permits null; NEWS download/import button and retired N display still require deployment. Attempted live V30 modification was blocked by tool security control; no successful deployment confirmed. Current operational bridge: research normally, leave N blank, save full original via existing field if possible, verify ID/version, keep original Markdown; record download pending/unavailable honestly. Do not invent a saved/downloaded file, N value, or block research over missing export. Historical reports untouched; no new agents, DB changes or production validator enforcement claimed.

## 2026-11-24 — ANALYST v3.0.4 efficient execution (ACTIVE, owner-approved)
Owner reported Bodø/Glimt–LASK research approximately 18 minutes (DATA ~5 min, deep research/countertests 8 min 42 s, reporting/validation ~4 min). Optimize elapsed time without reducing v3.0.3 evidence standard. Batch compatible searches and permitted match-level data retrieval within stages, preserve DATA freeze before HUMAN, maintain fixture-scoped evidence ledger and reuse source IDs, merge overlapping material questions, share actual countertests only when each linked claim is substantively tested, reopen sources only for genuine needs, populate complete audit incrementally, assemble one compact Markdown and execute structural validator on completed audit (rerun after corrections). Indicative planning targets DATA 2–3 min, deep research 4–5 min, reporting 1–2 min, total 7–10 min when feasible; not measured results or time-based READY thresholds. All three quality gates, applicable HUMAN attempts, both-team relevant match-series coverage, matchup depth, actual counterevidence and factual/semantic review preserved. No new agent, service, score, timing field or forced question quota. New protocol_revision 3.0.4, browser chain 4.7. Readback of 14 active files confirmed; retrieved previous and current validator source compared byte-for-byte after revision-string substitution, identical validation logic. Previous 27/27 v3.0.3 synthetic tests remain historical; not rerun in this update. No live match benchmark, no production site deployment and no NEWS/SXF/FINAL decision-method changes. Next evaluation: compare actual measured elapsed time and content quality against a real equivalent-scope fixture report.

## 2026-11-24 — NEWS v2.0.1 strict single-fixture acceptance (ACTIVE, owner-approved)
Owner supplied a nine-fixture PARTIAL archive: index records 9 PARTIAL, 0 READY, 0 site saves; no full audit or validator PASS. Sample active-fixture reports explicitly list unresolved material work and missing time/coverage records. Existing permission to proceed after PARTIAL allowed shallow batch completion behavior. New lock: one active fixture; no next-fixture research until full READY artifact or explicit owner override after genuine blocker; remaining fixtures QUEUED. Actual source-body receipts, search stage/results, five routes, 16 coverage rows, substantive follow-up and distinct counter-search, material-lead links, actual alternatives for exhausted material leads, explicit quality review, complete Markdown with embedded revision 2.0.1 audit, actual full-report structural validation. Preserve legitimate no-news path, no quotas, no scoring, no new agent/service, no all-domain crawl. True constraints preserve PARTIAL and next actions. Delivery-only block does not undo completed research. FINAL intake aligned; other role decisions unchanged. Constitution v1.25, browser chain v4.8. Executed updated retrieved validator functions in JS against 27 synthetic acceptance/rejection cases: 27/27 expected outcomes. Not a Node CLI run, factual audit or live-site server enforcement test. No real match research, source verification, or live deployment performed. Structural validation cannot prove truth, real searches or semantic adequacy. Next test is genuine one-fixture completion.

## 2026-11-24 — ANALYST v3.0.5 HUMAN source discovery (ACTIVE)
Owner identified the country filter in Galatasaray–Aston Villa research: the previous routing expected only four international sources when neither club country had a registered local publisher. Removed country-based exclusion from method, source policy, role, bootstrap, schema and validator. All 14 existing registered sources eligible for every fixture; batch domain-targeted discovery after independent DATA freeze and open only relevant articles, not all homepages. Actual per-source attempt/contribution required, no invented coverage and no forced usable article. Source list, anti-anchoring, three quality gates, efficient execution, historical reports, NEWS/SXF and FINAL decision method unchanged. New protocol_revision 3.0.5, browser chain v4.8. No assertion of real article availability for the fixture or latency improvement; no production Software change.

### v3.0.5 HUMAN consistency review
Re-read 17 active instruction/reference files and the repository validator. Removed the leftover country-routing phrase in the audit schema, clarified regional source labels, synchronized prompts/README.md to v3.0.5, and required one compact actual discovery query_or_url per HUMAN source attempt in the schema, source procedure and validator. No added duplicate research log. All 14 registry domains matched the expected source list. Executed the complete current validator against 14 synthetic positive/negative cases; 14/14 behaved as expected, including domestic and international fixtures, four-source and country-filtered subsets, missing/blank query, omitted/duplicate attempt, genuine inaccessible-source record, missing contribution, NOT_SEARCHED, old revision and missing closure. Structural validation cannot prove actual browsing or article availability. No new match research, timing benchmark, site deployment or other-role changes.

## 2026-11-24 — NEWS v2.1 closed source scan (ACTIVE, owner correction)
Owner explicitly rejected unnecessary research/acceptance complexity and instructed NEWS to stay inside existing sources, scan them properly and report what it finds. Preserve named source table unchanged; use applicable domestic entries and international entries, no unlisted dynamic sources. Retire v2.0 and v2.0.1 mandatory validator, JSON audits, quality gates, compulsory counter-tests/inquiries and single-fixture lock. A complete real source attempt list and news Markdown suffice; access gaps and factual uncertainty are disclosed, not automatic blockers. Historical validator retained for history only. No changes to ANALYST/SXF/POLY methodology, FINAL decision weights, site or database. Browser chain v4.9, constitution v1.26. No live match or site test claimed.

## 2026-11-24 — ANALYST v3.0.6 compact reporting (ACTIVE, owner-approved)
Based on the Galatasaray–Aston Villa v3.0.4 PERFORMANCE AUDIT (report generation 116.63s, post-PASS review/transition about 43.8s; 80,098 total characters, audit 67,380), change reporting representation only. Current protocol_revision 3.0.6, report_format ledger-v1. One DATA unit catalog and retrieval ledger, grouped identical check coverage, HUMAN discovery and contribution in one record, inquiry-linked findings/matchups/leads, shared countertest references and baseline limitation references. Existing validator expands references in memory and runs the previous substantive quality checks; agent never authors expanded JSON. Full original Markdown with concise readable synthesis, actual statistics, complete compact ledger and actual validation result, existing Software save/download contract. The v3.0.5 research scope, 14 HUMAN domains for every fixture, 18 DATA registry, baseline freeze, actual counterevidence, semantic review and three gates remain unchanged. No NEWS/SXF/FINAL decision method changes, additional agent, API or production deployment.
Verification: mechanically converted the original uploaded Galatasaray v3.0.4 JSON solely for a format comparison, without inventing the 10 missing HUMAN results or changing the historical report. Canonicalized expanded structure equals the original (including all distinct records, disregarding ordering of DATA units/attempts); expansion errors zero. Comparable minified JSON character counts: 65,496 -> 47,606 (-27.3146%); 131 unit occurrences represented by 36 catalog units, 51 retrieval occurrences by 25 catalog retrievals, 53 coverage groups, all 6 findings and both matchup records linked to inquiries. This is a size benchmark, not a timed research or reporting benchmark. Current validator blob 75a1181b7becf34cf55956030432cc103b50d4e3 passed 21/21 expected synthetic acceptance/rejection cases using a synthetic complete 14-source fixture copy; historical actual research not certified as a new READY. 15 active files re-read; MILESTONE is the 16th changed file. Measure actual elapsed time in next ordinary match run; no time-saving guarantee.

## 2026-11-24 — ANALYST v3.0.7 execution correction (ACTIVE, owner-approved)
Owner reported four independent ANALYST sessions failed; supplied five-fixture session ended 0 READY, five PARTIAL reports, no Software saves. Live v3.0.6 instructions contained conflicting sequential-completion versus PARTIAL-and-advance wording and a per-fixture repeated startup sweep. The 13 previously required instruction/reference files totaled 234,262 characters; historical MILESTONE alone 94,098. This is document volume, not measured processing time or proof of the cause of all four failures.
Active workflow: prompts/analyst_start.md is the single binding operational instruction (9,383 characters), read once per session; use source/method references at relevant stages, schema/validator at reporting, delivery references after freeze. Do not reread history or repeat role summaries. One active fixture per ANALYST instance; other assigned fixtures QUEUED, no search/draft/validator runs. Complete recoverable research and validation on the active fixture. Actual unresolvable research/validation blockers preserve real work and pause the queue; only explicit owner authorization permits skipping. READY with delivery-only blocker stays READY, original Markdown retained and delivery status separate; next fixture may proceed. Incomplete research is not a validator task; NOT_RUN when not executed. No placeholder reports for queued fixtures. No planned time/batch target authorizes stopping. Multiple independent instances may work on disjoint fixtures.
Research method, source policies, 18 DATA registry, 14 HUMAN per fixture, DATA freeze, autonomous questions, both matchups, countertests, all three quality gates, ledger-v1 reporting and FINAL decision method unchanged. New audit protocol_revision 3.0.7; validator byte-for-byte identical after revision-string substitution versus v3.0.6 commit 59a982b6302e3b3ff29709bced145297e5558c28. Browser chain v4.10. Readback checked 15 active files and removed old unconditional PARTIAL-to-next wording; MILESTONE is 16th updated file. No production change, no new real fixture test, no assertion of improved runtime or resolved platform/tool limits; failed sessions' raw logs and PARTIAL attachments not available for verification. Prior conflicting operational history is superseded, historical reports immutable. Next empirical check: one fixture per independent session, record actual stage/blocker and complete original report before expanding queue.

## 2026-11-24 — ANALYST v3.0.8 HUMAN source registry (ACTIVE, owner-approved)
Owner explicitly retained Ligaportal and Rekatochklart and approved adding the four proposed editorial sources. Remove Wettbasis and RueDesJoueurs from the active registry; add Sporting Life, Racing Post, Squawka and Bet Football. Twelve existing sources retained, four added, total 16 (8 international + 8 regional). Prior 14-source lists superseded for new reports only. All 16 domains require actual fixture-specific discovery after DATA freeze irrespective of country; read only relevant candidate articles, require confirmed permitted human-authored content, no paywall bypass or forecasts used as evidence. No forced article availability or novelty. Source-content policies, 18 DATA registry, v3.0.7 single-active-fixture workflow, ledger-v1, quality gates, Software delivery and FINAL decision methodology unchanged. New protocol_revision 3.0.8. All 15 updated active files re-read: exact registry count 16, every registry name/domain present in startup, no stale 14-source or removed-source reference in active files. Validator logic differs from v3.0.7 only by revision and registry membership. Executed 16/16 expected synthetic tests, including full 16-source domestic/cross-border acceptance, missing retained/new source, removed source substitution, missing query, old revision, PARTIAL, missing DATA and open lead rejection. No live fixture coverage benchmark or production deployment; historical reports preserved. MILESTONE is the 16th updated file.

## 2026-11-24 — ANALYST v3.0.9 HUMAN registry expansion (ACTIVE)
Owner approved adding the five prioritized European sources: ApostaGanha (Portugal), Legalbet (Spanish-language), Betliga (Poland), Bettingstugan (Sweden), Tipsbladet (Denmark). All 16 existing sources retained; new registry total 21 (8 international + 13 regional). The four lower-confidence candidates from the earlier discussion are not included. All 21 require actual fixture-specific discovery after DATA freeze, with only relevant candidate articles opened and confirmed permitted human-authored football content extracted. The v3.0.8 16-source registry is superseded for new research. New audit protocol_revision 3.0.9; ledger-v1 unchanged. DATA registry, source-content restrictions, single-active-fixture workflow, three quality gates, Software delivery and FINAL decision methodology unchanged. Readback verified all 15 active updated files, exact 21-source registry, all domains and names in startup, no stale 16-source count. Validator differs from v3.0.8 only by revision and five added source names. 31/31 synthetic acceptance/rejection tests passed, including full domestic/cross-border reports, removal of each individual source, old 16-only registry, duplicate or unapproved source, old revision, missing query, PARTIAL, missing DATA and open lead. No live match coverage or research-speed benchmark performed; no production changes. Historical reports remain immutable.

## 2026-11-24 — ENGINEER v1.1 mandatory MILESTONE maintenance (ACTIVE, owner-approved)
Owner requires continuous MILESTONE updates after substantive ENGINEER discussions and changes, including reviews/decisions with no code edits. Made this a binding closure requirement in roles/engineer.md v1.1 and AGENTS.md v1.27. Record actual work, approved versus proposed decisions, evidence/tests, blockers, deployment limits and next action; commit with related changes when practical and verify main readback. Preserve history and identify superseded versions. Read MILESTONE at startup. No trivial or duplicate logs, separate memory file, new agent, scheduler or background service. Other roles and live Software unchanged.

### Current handoff — NEWS v2.1 review and remaining work
Previous ENGINEER conversation assessed the nine-fixture NEWS v2.1 report batch favorably and recommended retaining the simple fixed-source method. That review reported 9/9 completed reports; independent article verification and actual Software saves were not established. The original archive was not reopened for this governance update; prior review counts/content observations are not newly audited findings. No further NEWS method change approved. NEWS v2.1 supersedes historical NEWS v2.0/v2.0.1 gates and validators regardless of older ACTIVE labels in this journal. ANALYST v3.0.9 uses 18 DATA and 21 HUMAN sources; unchanged here. Pending: verify genuine Software delivery and assess real ANALYST research/report performance as appropriate. No new match research, deployment or test run in this governance change.

## 2026-11-27 — SXF league-by-engine performance research (descriptive, no rule change)
Owner asked for strongest/weakest leagues by signal from 9 October through 27 November. Combined 505 historical archived selections (9–27 Oct, original scope/reconstructed provenance including 27 Oct dynamic) with 1,207 eligible event rows (28 Oct onward, kickoff <= 27 Nov 14:39 UTC) and exact fixture_uid match to live FT plus daily practical archive FT (4,904 archive score rows fetched, including older lookup day). Deduplicated fixture_uid+engine+side; 2,110 engine-selection rows, 1,844 graded, 266 ungraded; 21 rows without league excluded from league grouping. No live/archive FT score conflicts among matched records. No external score re-verification; league labels preserved. Main results: V1 256/432, V2 192/329, HEAVY 88/143, STABLE OVER 63/100, PREMIUM OVER 48/67, BTTS 55/96, SURPRISE nonloss 147/252. Exploratory >=5 settled: Bundesliga V1 7/7, V2 6/6, HEAVY 7/7; Conference League V1 9/22, V2 6/17; Champions League STABLE 9/11, PREMIUM 7/8; Premier League STABLE 4/11, PREMIUM 4/7; Championship BTTS 7/10, La Liga BTTS 3/8; Surprise Portugal Segunda and Argentina Primera Nacional each 6/6, Peru Primera 1/6. EARLY historical decisions 61/89; later eligible origins 53/90, not comparable to retained/decision-price-verified picks. EARLY_T12 retired; experimental motors sparse. League comparisons are descriptive and potentially affected by missing data, overlapping tags and small N. No filter, engine rule, database or live site changed. Detailed all-league results and caveats: SXF_arastirma_arsivi/sinyal_performanslari/SXF_LEAGUE_PERFORMANCE_2026-10-09_2026-11-27_v1.json. Next research: recover missing FT/league identities and evaluate league effects on a genuinely unseen holdout before proposing rule changes.


## 2026-12-01 — Manual SXF daily checkpoint scan (BLOCKED by source coverage)
Owner requested independent manual daily scan. Fixed AS_OF 13:37 UTC (16:37 Istanbul), Istanbul kickoff day, SXF v0.4.3 T-6 primary/T-8 fallback; used read-only SmartXFlow fixtures and raw moneyway_snapshots through server-side reader, not existing signal outputs. 105 fixture UIDs, 388 raw rows in checkpoint/history query windows, 69 invalid/incomplete groups, zero read errors; 0/105 eligible decision checkpoints across all three markets. Independent narrow-window audit found zero raw rows at reached T-6 (69 fixtures) or T-8 (105 fixtures) within current 59-minute freshness window; 36 T-6 checkpoints not yet reached. 74 fixtures created after their T-8; latest source observation at scan was 13:33:44 UTC. No verified signal can be emitted; this is missing evidence, not a negative engine result. Raw observations exist outside eligible windows; no archive recovery or root-cause investigation completed. No engine, database, live deployment, or signal records changed. Next: investigate historical source collection/fixture coverage and recover eligible snapshots if independently verifiable, then rerun with original AS_OF.


## 2026-12-01 — Owner-requested current-time SXF diagnostic (DYNAMIC_AS_OF_V04, experimental run)
Owner asked to treat now as T-6 following unavailable historical T-6/T-8 snapshots. Fixed AS_OF 13:41:36.334571 UTC (16:41 Istanbul), 105 not-started fixtures in Istanbul day. Read-only independent raw Moneyway evaluation, virtual decision horizon for base rules and actual fixture kickoff for EARLY origins; 59-minute freshness, real three-hour V2 anchors and all observed selected-side EARLY retention records. 1,629 rows in queried windows, 160 discarded groups, zero read errors. Valid decision market counts 1X2 89/105, OU25 86/105, BTTS 63/105. All emitted selections source timestamp 13:39:08 UTC. 24 fixtures, 28 distinct market selections: V1 13 (one HEAVY tag), EARLY CORE 1 (Bayern T-60 origin), PREMIUM OVER 5, STABLE OVER 3, BTTS 2, SURPRISE 4 (watch only). V2 missing three-hour coverage on all 13 V1 candidates; 88 fixtures lacked qualifying observed EARLY origin, 16 lacked current 1X2. Not a genuine historical T-6 scan, no calibrated performance claim, no engine thresholds changed, no DB or production writes. Current source fixture identities as recorded; no external fixture verification. Next: restore historical checkpoint coverage and retest V2/EARLY eligibility without substituting current observations for missing historical evidence.


## 2026-12-03 — SXF DUAL candidates and league T-8 volume (EXPERIMENTAL; owner-approved registry only)
Owner requested saving DUAL RISK and DUAL FLOW as potential signals, not live promotion, and league mean 1X2 volume at T-8 (explicitly supersedes T-1 for this volume study). Candidate definitions, temporal protocol, outcome/league research, holdout limitations and exact metrics stored in `SXF_arastirma_arsivi/sinyal_performanslari/SXF_POTANSIYEL_SINYALLER_DUAL_2026-12-03_v1.md` (commit 4a363f66857423e278552e2ce5f974cf2c50db1e; exact main readback). RISK reference 587/828 settled (70.89%), mean odds 1.481, +4.23% gross ROI, 1 unresolved; FLOW 168/241 (69.71%), mean 1.559, +8.05% gross ROI. FLOW final period 46/67 (68.66%); posthoc league exclusions not approved and not independent. No live engine modification.
Volume: Pratik archive 9 Oct–1 Dec 2026 inclusive (54 days; latest index date verified; Dec 2–3 not covered). 11,202 distinct fixture_uids (index has 11,208 fixture rows), 474 original league/organization labels, 5,302 valid T-8 observations; one per fixture, PRESENT 1X2, observation at/before target within 900s and before kickoff, finite nonnegative amounts, sum amt1+amtx+amt2 GBP; missing excluded, zero preserved if recorded valid. Arithmetic mean and median, sample count and archived fixture count per league, no signal/odds/result filter. Belgian Pro League 52/54 observations, mean GBP 2,069.07, median 1,447.27. Complete 474-row CSV `SXF_arastirma_arsivi/sinyal_performanslari/SXF_LEAGUE_VOLUME_T8_2026-10-09_2026-12-01.csv` (commit f51a0373d913c0cd6fe54494e38e5974c397aa81; exact main readback). T-8 coverage 47.33%; missing values are not zero and potential selection bias remains. Original archive untouched. Next: compare relative volume to league-specific prior-only baselines, test genuinely unseen fixtures; do not calibrate against these descriptive means as if known at earlier historical decisions. No live site, database, or engine changes.


## 2026-12-03 — SXF T-8 relative league volume >=5x and directional money share >=80% (exploratory)
Owner requested retrospective outcome audit, no odds filter and no live rule change. Same 5,302 eligible T-8 1X2 observations from Oct 9–Dec 1 as the league volume study (324 league labels with observed T-8), exact means reproduced against saved league table. Use sum amt1+amtx+amt2 >=5 times full-window same-league arithmetic mean, and max(home,away) amount share >=0.80 (reported pct gives identical sample). One per fixture_uid; no draw-side picks; FT only, missing excluded, settlement audit overrides applied. 86 matches in 68 league labels, 83 settled, 60 wins, 18 draws, 5 defeats, 3 unresolved; 72.29% wins, 1.645 mean odds, +14.71% theoretical gross flat-stake ROI, 1.59 candidates/day. 5x alone 71/117 (60.68%); 80% alone 1042/1713 (60.83%). Odds <1.30 20/20 settled; >=1.30 40/63 (63.49%), mean 1.793, +13.68% ROI. Full-window mean uses current and later fixtures, thus descriptive only. Separate strictly earlier archive-day baseline with at least 10 previous valid same-league observations: 77 candidates, 74 settled, 52 wins (70.27%), 13 draws, 9 defeats, mean odds 1.719, +19.85% ROI; >=1.30 41/59 (69.49%), mean 1.857, +28.73%; Nov17–Dec1 13/19 (68.42%), odds 1.905. Not a clean prospective holdout; earlier archive-day grouping is conservative proxy for data available before decision, verify exact as-of timestamps before operational use. Full-window min league N>=20: 47/69 (68.12%), emphasizing small-sample sensitivity. Match list `SXF_arastirma_arsivi/sinyal_performanslari/SXF_T8_5X_80_SHARE_2026-12-03_v1.csv` commit 18b21719f7b7a5a48a38925dbf8c2a52ffea72ab, exact readback verified. 2–3 Dec missing from archive; no external result checks this turn, use existing archived outcomes. No new candidate promotion, engine, site or database change. Next: strict decision timestamp baseline and unseen-period testing; investigate draw risk and price mix without posthoc rule claims.


## 2026-12-04 — Archive freshness and failing learning archive workers (read-only diagnosis)
Owner asked why Dec 2–4 were missing. Current Pratik index on main now includes Dec 2 (151 fixtures, 92 results, 59 missing) and Dec 3 (114, 109 results, 1 missing, 4 live), both PARTIAL; Dec 4 not yet present, current local day just started. Earlier research used archive through Dec 1. At server inspection 2026-12-03 22:16 UTC both learning archive timers scheduled but services failed with exit 1; SSH archive write probe OK. Journals show PREMATCH_ENQUEUE_FAIL and POSTMATCH_STRICT_FAIL: production tracked worktree is dirty, observed since Dec 1 13:34 and 13:41 UTC respectively. /opt/smartxflow HEAD a738ae83, 11 tracked modified files, 363 additions/20 deletions (prematch scraper, identity writer, lease, sync, service and tests). No rollback, commit, restart or bypass performed. This is verified blocker for learning archive workers, not proof that separate Pratik publisher delay has the same cause; newly published Pratik days demonstrate some archive writes succeed. Next: review/coordinate existing production modifications, restore approved clean deploy safely and verify both workers plus Pratik publication/settlement; do not discard uncommitted changes. No live changes.


## 2026-12-04 — Learning archive recovery preparation (preview committed; production pending)
Owner requested repair of failing archive workers. Root cause confirmed: operator-requested Dec 2 emergency prematch hardening exists only in live /opt/smartxflow tracked working tree (11 modified files) and seven documented untracked support sources; both remote SmartXFlow main and preview originally a738ae83a591884b24718d3a58a00e5c0b3e47f9. The clean-worktree guard correctly blocks prematch enqueue and postmatch settlement. Preserved exact tracked diff in isolated /tmp/sxf-archive-reconcile-UZdrMx/production.patch and assembled 18-file source tree (518 insertions, 20 deletions) in isolated clone; no production edits or guard bypass. Python compile check and 54 targeted identity/lease/watchdog/archive tests passed, 1 warning, isolated pytest dependencies. Git HTTPS direct push unavailable; transferred exact source blobs via GitHub connector, all 18 SHA matches and whole Git tree 2c88ec87e3fb88b0e8ee7da3ff38bdce813477d4 matched isolated tree. Fast-forwarded preview only to b944b12e3095cac1bd7665d688defdb5dc140c22 and verified readback. Five push CI workflows in progress at check. Canonical SmartXFlow RELEASE_FLOW requires exact preview sync/approval and production approval before main promotion; production deploy also explicitly rejects dirty tree. Production reconciliation must preserve local bytes, back up current runtime, verify clean approved exact tree and service/queue/settlement health; do not reset, force push or disable guard. Replit sync, production deployment, service recovery and catch-up are NOT completed. No live site, database or engine changes. Next: CI and required approved release/reconciliation, then run both archive workers and check Pratik coverage and missing FT.


## 2026-12-04 — Owner approves live archive-recovery release (deployment blocked at release gates)
Owner explicitly requested live deployment and successful verification. SmartXFlow preview b944b12e3095cac1bd7665d688defdb5dc140c22, main and live a738ae83a591884b24718d3a58a00e5c0b3e47f9. Verified four GitHub push workflows PASS (precleanup readonly safety, Alarm Rule Tests, Hash System Tests, Hetzner Runtime Contract Tests); Build SmartXFlow Apps still in_progress at latest check. In separate temporary clone reproduced exact current production patch and seven allowlisted new files, staged only those paths, verified exact candidate tree 2c88ec87e3fb88b0e8ee7da3ff38bdce813477d4 and no residual working-tree diff; standard git merge --ff-only of local candidate equivalent tree succeeded, final tracked tree clean, no reset or force. This is a dry run, not a live deployment. Canonical RELEASE_FLOW requires exact Replit Preview sync/verification or specifically authorized Replit-excluded release; only SmartXFlow server reachable via Commander, no permitted Replit Shell tool. User live approval received, Replit exception not explicitly authorized. Do not promote main yet; deploy workflow also fails on dirty live tree. Current scraper and web active; both learning-archive workers still exit 1, no live changes or service restarts. Next: finish CI, satisfy Preview sync gate or explicit one-release exception, preserve and reconcile verified live tree under release controls, deploy exact main and verify workers/queue/archive publication and missing outcomes. Do not bypass dirty-tree guard.


## 2026-12-04 — Archive recovery deployed; Replit requirement removed by owner
Owner explicitly removed mandatory Replit sync and authorized live Hetzner deployment. Exact SmartXFlow preview b944b12e3095cac1bd7665d688defdb5dc140c22: 54 targeted tests and all five preview CI workflows passed. Verified live source content using separate temporary Git index matched candidate tree 2c88ec87e3fb88b0e8ee7da3ff38bdce813477d4 exactly. Backup /var/backups/smartxflow/archive-reconcile-XxzBIc (tracked patch, exact source files and original index); main fast-forwarded without force to approved SHA, live source reconciled via exact-tree staged fast-forward, no source edits/lost local content. Initial root-created Git objects and remote refs had inaccessible permissions for service user; restored ownership and modes. Parallel manual archive runs caused a transient remote ref race; ran services sequentially. Prematch NO_DUE/QUEUE_EMPTY, postmatch POSTMATCH_DONE/errors empty, both Result=success and status=0, timers active. Automated deploy first failed on Git object permissions, re-run after repair completed SUCCESS (run 47217321139, job 144651427326). Live HEAD equals main, tracked tree clean, web HTTP 200 and scraper/alarm/live/base/poly active; predictor activation transitional at last independent check (deployment job passed). Two separate legacy Windows desktop builds failed because desktop_app.py is absent; not changed in this release and no desktop build success claimed. Pratik index still through Dec 3 (Dec 2: 59 missing, Dec 3: 1 missing +4 live), no catch-up/settlement of those records proven; learning-archive worker recovery is not proof of Pratik publication recovery. No Replit/personal PC access, no new signal thresholds. Permanent owner governance: CAPITALE AGENTS main updated b3d19edab9d03a2105b51a9a94c942dbc4cc0293; SmartXFlow preview RELEASE_FLOW v3 saved 575b8c210d253b37671ce3f82c7eedd8d081a3ba, policy-only preview change not promoted to main to avoid unnecessary second deployment. Replit optional on explicit request only; user production approval, CI, exact SHA, and clean-tree safety gates remain. Next: verify recurring timer cycles and separate Pratik publisher/backfill missing outcomes; consider serializing archive fetches if recurring ref race appears.


## 2026-12-04 — Independent SXF preview environment and league averages
Owner requested a separate test screen before production promotion. Implemented five checkpoint 1X2 league averages (T-24/12/8/4/1), 7/15/30/45/all windows, search, sort and sample counts; 56 days through Dec 3, 11,467 unique fixtures, 475 league labels, 388 in rolling 30d. Daily aggregation and runtime signal performance snapshots prepared on Hetzner, no Supabase queries or schema changes. 80 verified league logo mappings, 28px square contain slots and neutral fallback. 36 targeted tests passed. Exact source tree 95287437c904e396278d0e970537e8bab0f5a60e transferred to SmartXFlow preview commit 47a497473de3a94f7369e6483eaee768878add48; main remains b944b12e3095cac1bd7665d688defdb5dc140c22. Deployed matching source tree from local commit 98e1477567625278142d6bab56e78357476c4f15 to separate /opt/smartxflow-preview, state /var/lib/smartxflow-preview, dynamic unprivileged systemd smartxflow-preview.service on loopback port 8022, network restricted, read-only runtime, no production app import or credential/DB access. Public HTTPS URL https://preview-smartxflow.91.99.6.245.sslip.io/app?tab=leagues, separate Nginx virtual host and Let's Encrypt cert; nginx config test passed, HTTP 200, API 475 leagues, write endpoint 405. Password gate not installed because access configuration tool call blocked; public preview uses already-public archive-derived aggregates and labeled demonstration match rows only, no personal/production account data; robots noindex. Desktop Chromium browser confirmed 388/475 leagues, search, windows, 28px logo and return to match tab, no page errors. Mobile test not fully verified at time of entry. New production feature/timer NOT deployed; preview state is static snapshot as of Dec 3, not daily refreshed yet. Existing archive workers independently showed failed at initial inspection; not modified by preview task. Replit and personal PC untouched. Future preview deployments should publish exact preview tree, keep isolation/read-only boundary, validate browser and update preview state without live DB. Production requires separate approval and CI.


## 2026-12-04 — SXF preview: 90-day default and T-0 column
Owner requested 90-day default and kickoff volume. Audited Pratik archive exporter/README: existing immutable schedule has 34 points T-72 through T-1, no T-0. Scanned 11,208 historical records through Dec 1 confirming zero T-0 points; refreshed all 56 archived dates through Dec 3 (11,467 unique fixtures, 475 leagues), zero valid T-0 samples. No fabricated interpolation or T-1 substitution. Added 90-day window/default and sortable T-0 column with explicit unavailable state; parser now accepts source-backed T-0 observations strictly before scheduled kickoff and at most 15 minutes old, cache version bumped to 2. Six targeted tests passed. SmartXFlow preview commit 3a0e0d64431dc4dd4457f7ab05b944e4464a9e70, exact tree f2b95e1b63e17e42e9e209b32045a82c2b689e23, deployed to independent preview only with backup and changed-file hash verification. Public HTTPS API verified default 90, all six checkpoints and 475 leagues, HTML default selected and T-0 column present, both preview and production web active. Production main/server unchanged b944b12e3095cac1bd7665d688defdb5dc140c22. Actual kickoff values require separately approved archival capture/backfill from retained raw prematch source; existing archived historical T-0 unavailable. No live database, signal, archive exporter or production changes.


## 2026-12-04 — League averages global rank and remove T-0
Owner requested removal of unavailable T-0 and persistent rank under league search. Preview commit d83a12ba0e1cf7a7534b887fac745dade1f927a8, exact tree b34eb51e9cd589548c9edce403c1f8e1e111f88a, deployed preview only. Five checkpoints restored, 90-day default retained. Rank calculated on all leagues with valid sample and finite mean for selected checkpoint (default T-8) before search or sample filters; equal means share rank; missing data unranked; clicking T column changes rank basis; other sorts preserve basis. Refreshed 475 league rows through Dec 3. Six unit tests passed, desktop 1440px and mobile 390px browser acceptance verified Belgian Pro League remains #46 at T-8 and #45 at T-1 under search, 475 rows restored, T-0 absent, no page errors. Fixed scoped mobile toolbar visibility. Preview URL unchanged. Production not deployed; no Supabase or archive exporter changes.


## 2026-12-04 — League Averages reuse Moneyway 1X2 design
Owner requested exact Moneyway visual consistency. Inspected templates/index.html, static/css/style.css.src and static/js/app.js.src Moneyway row/card renderer, then measured actual loaded CSS in Chromium. Replaced duplicate league typography/layout with shared matches-section, toolbar, table-container, matches-table, match-date/date-line/time-line, match-league, mw-money and match-count classes. Desktop at 1440px measured equal table top (264px), toolbar height (38px), header height (32.6875px), row height (65.390625px), league text color/size/weight/padding, money font (12px/500) and green (#22c55e), borders/background. Metadata footer retained; league-specific columns/logo alignment differ by content. Mobile now uses existing match-card/odds-card/moneyway-card and mw-block structure with five checkpoint values (3+2 grid), mobile sort selector; fixed selector bug after first browser test. Final SmartXFlow preview commit 8050555aeeba985c481cca71190e3b0cac713a89 exact tree 71b602af3c7315f2cc40d19a589ecd5352056d1b, deployed preview only, changed-file hashes verified. Six unit tests passed; desktop and mobile browser tests passed, 475 rows/cards, Belgian rank #46 T8 and #45 T1 under search, return to Moneyway, no page errors. Preview and live web active; production main/head unchanged b944b12e3095cac1bd7665d688defdb5dc140c22. No data, signal engine or database changes.


## 2026-12-04 — League averages backend read-only audit
Owner requested backend/load review. Inspected exact preview source (SmartXFlow 8050555aeeba985c481cca71190e3b0cac713a89), aggregation, API/auth, units and deploy manifest. No production changes. 56 days, 11,467 fixtures, 475 league labels; valid samples T24 2516, T12 4079, T8 5470, T4 7282, T1 8699. Local volumes cache 1.5 MiB, averages 476 KiB, performance 112 KiB. Full warm daily refresh in isolated research state succeeded (6.00s wall, 2.31s user CPU, 0.30s system CPU, 60076 KiB peak RSS), 540 league-engine groups/1718 canonical signals. 50 isolated Flask API requests median 23.2ms, p95 31.75ms, 102422-byte response; invalid window HTTP400. Not a production concurrency or auth benchmark. Server 4 cores, 7741 MiB RAM, 4588 MiB available, load 0.44/0.58/0.53, disk 52%. No Supabase aggregation queries; production endpoint reuses 60s cached auth/profile validation, so cache misses can make existing auth calls. Issues: daily timer not installed yet; proposed sync_runtime_units.sh uses new install/enable commands absent from tracked deploy sudoers allowlist; must resolve authorized deployment permissions before production. API reparses entire averages snapshot each request; client caches five minutes; consider process-local snapshot cache by file identity, atomic invalidation. Performance refresh downloads all daily signal logs each run; add incremental caching for long-term scale; cache obsolete volume digests need retention. Existing preview unexpectedly HTTP502, failed startup after five restarts due PermissionError importing newly added scripts/redesign_v4.py; preview runtime sxf_preview_app.py modified outside audited Git tree at 23:23:26 UTC, separate work not overwritten. Production web/scraper active. Daily feature and runtime signal consumption not deployed; user-facing preview was unavailable during audit. No claim of measured production API latency or fully validated performance-settlement parity. Next: coordinate preview repair, deploy permissions, initial snapshot and timer validation, freshness checks, production auth/end-to-end verification before approval.


## 2026-12-04 — League backend hardening and isolated automatic refresh
Owner requested robust operation after backend audit. Preview commit 17ee959df649e218471789f983009b0b35df1dfb, tree a7578a5c2e8cdba2f06a27243bd4780ed29ac54b verified against isolated candidate. Added process-local snapshot cache keyed by file identity/mtime/size with atomic invalidation; incremental canonical signal-day cache keyed by Git blob SHA and verified payload; corrupt cache recovery; post-success scoped pruning; exclusive refresh lock; last good snapshots retained on source failure; memory/CPU/IO limits and bounded retries. Exact data parity verified for 475 leagues and 540 league-engine groups; unchanged warm refresh 2.338 s, zero daily gz downloads (two indexes plus Git tree metadata); 50 isolated Flask requests median 6.83 ms/p95 9.01 ms. 40 targeted tests passed including checksum failure, snapshot invalidation and deployment allowlist source coverage. Deployed only changed league backend modules into independent preview, preserved unrelated local redesign modules, backed up prior files at /var/backups/smartxflow-preview-backend-e0rtWI. Created separate preview refresh systemd unit and daily 03:30 Europe/Istanbul timer; worker runs unprivileged smartxflow with read-only filesystem except separate state directory, no DB credentials/environment, .env inaccessible, public aggregate snapshots only readable by preview. Real systemd run Result=success/exit 0, 475 leagues, 540 performance groups, all six HTTPS period endpoints match new snapshots exactly, write endpoint 405, timer active next 04 Dec 03:30 TSİ. Preview service and live web/scraper active; live HEAD b944b12e3095cac1bd7665d688defdb5dc140c22 unchanged. Previous preview redesign permission error no longer present at start of this work; no unrelated redesign changes made. Tracked production deploy allowlist prepared, but actual privileged policy installation/visudo validation unavailable under Commander blocked command policy; do not bypass. Production feature/timer NOT deployed, no Supabase schema/data changes, separate production approval and authorized permission validation required. Scheduled timer first natural cycle pending; no claim of full production stress test or signal-engine consumption. GitHub tree API dependency and external archive freshness remain monitored failure modes.


## 2026-12-04 — 5X DRAW FLOW research shadow activated
Owner requested start of new signal after league backend hardening. Verified original research script and exact replay: through Dec 1 55 candidates/54 settled/40 wins/9 draws/5 defeats, 74.07%, mean odds 1.787; through Dec 3 57 candidates/55 settled/40 wins/10 draws/5 defeats, 72.73%, mean odds 1.781, flat unit theoretical ROI +31.55%, 3 flow-unverified candidates. Strict verified-flow subset 54 candidates/52 settled/38 wins/9 draws/5 defeats, 73.08%, mean odds 1.790. New Dec2 Rayo Majadahonda–Mallorca MS2 1.83 unresolved in archive; Dec3 Athletico-PR–Sao Paulo MS1 1.49 draw 1-1. Rule: T8 15m freshness, prior-day rolling 90d valid league T8 volume n>=10, total >=5x mean, home/away matched share >=80%, odds>=1.30, selected side favorite, nearest eligible earlier archived T11/12/14/16/18/20 anchor with delta nonnegative to 0.01 tolerance and positive total, draw share of increment <=20%; missing flow flagged PASS_FLOW_UNVERIFIED, not confirmed PASS. No max odds imposed (historical candidate unchanged). Historical replay uses earlier archive dates, not proven publication-time availability; prospective uses available preceding-day snapshot, rounded GBP means, recorded snapshot SHA/as-of/update, refuses stale >48h or future cutoff. SmartXFlow preview commit b3994695119abbf1c7f5649dc998bfb265bf6d6f, exact tree 23c3cf80c76452fe8d67f86f3bd0221a9904c231, 13 targeted tests pass and simulated complete scan/dedup pass. Installed independent read-only shadow worker into isolated preview; existing verified Base UID/time composite index gate respected; no Supabase writes, no core engine edits, no customer publication. Separate local private SQLite evidence journal 0600, five-minute timer active, bounded 25 due fixtures/750 source rows per query, 10–25m after T8 with 15m quote freshness, history queried only for candidates meeting other rules; errors/overflow fail closed, no coverage guarantee on missed windows. Real supervised cycle exit0 at 02:40 TSİ, one catalog GET, zero due fixtures (not a positive real-signal verification); timer next 02:45 TSİ. Existing production web/scraper/base worker active; production main HEAD unchanged b944b12e3095cac1bd7665d688defdb5dc140c22. Actual new-match source reads are additional bounded Supabase GETs, not zero load; no measured full-day load/coverage or automatic settlement of prospective private journal yet. First natural timer cycle and real qualifying fixture pending. Archive replay report stored in /tmp/sxf-draw-flow-shadow-20261204/report.json. No public signal integration until prospective evidence and separate release approval; Replit/personal PC untouched.


## 2026-12-04 — 5X DRAW FLOW in SXF preview signal directory
Owner requested visible app integration and regular operation. SmartXFlow preview commit e81a20c9b467dba5d13d1f540f0b667be5750426, exact Git tree ae7bed1f226360f7b01accbd0d61456266fc209e. Integrated 5X DRAW FLOW into existing base-signals motor card and match details, enabled only by preview feed metadata; production approved engine list unchanged. Isolated preview GET /api/base-signals/feed serves sanitized local aggregate snapshots (no credentials, raw fixture/source IDs, or live DB reads from browser); archive replay verified-flow records through Dec3 are explicitly marked Archive replay/valid_on_time=false, not prospective; three research-only unverified flow candidates excluded. Current private SQLite records remain unchanged by settlement; bounded scoreboard enrichment reuses existing exact fixture identity/hash, kickoff, teams/league and FT validation, up to 25 due records, retry 30min for pending and daily for FT up to14 days, preserve prior FT on source unavailability. Separate settlement table; preview safe export of verified prospective signals after each scan; stale/error after 12min and health timestamp displayed; panel refresh every 60s while open. 15 targeted tests pass including dedup, replay freshness, separate settlement, no raw IDs. Four earlier real five-minute scans successful, all zero due fixtures, supervised updated worker exit0, HTTPS feed 8 historical records in default Nov24+ window, zero prospective, health OK, league API200. Desktop 1440/mobile390 actual browser tests passed opening /app?view=signals, motor card, archive row and details (Athletico-PR–Sao Paulo MS1 odds1.49, £50,891.95 total, £7,757.66 baseline, 6.56x, 82.46% share, 16.5% draw flow, FT1-1), no JS errors. Preserved unrelated preview redesign modules via scoped route patch; backup /var/backups/smartxflow-preview-draw-ui-4nwdQN. Public preview contains only archive-derived replay and sanitized test signals authorized for display, other live motors not connected to this preview feed. Existing shadow timer active; production web/base worker active, no production promotion or Supabase writes/schema changes. Actual positive prospective checkpoint/settlement and whole-day coverage remain unverified; 25-fixture/750-row caps and bounded T8 overlap can leave gaps during outages or unusually dense kickoff windows. Archive replay initial history fixed through Dec3, live-test settlements automated when exact scoreboard result available. No claim of production readiness or guaranteed win rates.


## 2026-12-04 — Owner-approved live 5X DRAW FLOW and League Averages release
Owner explicitly requested deployment to https://smartxflow.com/app. Added authenticated production feed merger behind existing PRO license/session guard, preserving existing Base engine items, excluding all retrospective replay and flow-unverified candidates, and sharing physical fixture identity for grouping. Production observation worker uses /opt/smartxflow, production daily league baseline and private 0640 snapshot under 0750 state directory; single existing timer/journal migrated from preview without duplicate source readers. Earlier history now reads only bounded 15-minute anchors (T11/12/14/16/18/20); stale archive cutoff rejected. Preview remains retrospective; no new production picks exposed to public preview. Initial standalone partial-template i18n contract and VM setInterval test failures resolved by moving league include to templates/partials and browser timer capability guard. 152 targeted Python tests and 23 JS interaction tests pass; exact preview a6690131793eea9cde0de45193503efeb250ca3a/tree 8049d630cad1041917c765adfb620037ff4ed925; relevant Draw Flow, League Averages, Analizler V3, responsive Chromium, Hetzner Runtime and frontend CI successful. Repaired pre-existing permission fault in production .git metadata: 4 loose-object directories, 5 loose objects and origin/preview ref were root-owned and unreadable to smartxflow; changed only those 10 entries to smartxflow ownership, preserved tracked source, both existing prematch/postmatch archive services then returned success/0. Verified GitHub main b944b12e3095cac1bd7665d688defdb5dc140c22 ancestor, preview ahead 10/behind 0, fast-forward main exact candidate, canonical deploy workflow 47233756981 success. Live HEAD a6690131793eea9cde0de45193503efeb250ca3a, clean tracked tree; web/scraper/alarm/live/poly/predictor/Base worker active; both new timers active/enabled. First production cold league refresh 26.383s/162.1MB peak, 475 leagues through Dec3 and 540 performance groups. Production 5X manual run success, first natural cycle 03:10 TSİ success: one actual fixture evaluated, INSUFFICIENT_LEAGUE_HISTORY, zero picks; only one catalog GET. Live JS served SHA256 matches tracked file. /app 302 then login 200, unauthenticated protected signal and league endpoints 403 LOGIN_REQUIRED. No authenticated real-member session available for direct live browser verification; CI and isolated preview browser tested. No Supabase schema/writes, no existing engine changes, no personal PC/Replit. New engine has not yet produced a qualifying prospective signal, no verified first live settlement or full-day coverage; do not represent historical replay as live signal. User-facing live rollout authorized and completed; existing production Base queues unchanged by new engine. Other main-triggered build/audit workflows not necessary for web deploy verification, not all inspected to completion. Timer scheduled 5min; league refresh 03:30 TSİ daily. Retained independent prospective observations and separate settlement evidence.


## 2026-12-04 — Early concentrated low-volume anomaly research (not deployed)
Owner requested matches analogous to Sunderland U21–Anderlecht. Read-only replay of checksum-verified Pratik archive Oct9–Dec3 (56 days, 11,467 unique fixtures, 5,470 valid T8 observations, 3,120 eligible feature rows with n>=5 and odds 1.30–3.00), using strictly prior archive days for each league baseline. Research artifact /tmp/sxf-anomaly-study-20261204.json on authorized Hetzner. Candidate rule n>=10, prior league T8 mean <=£1,000, selected side T8 amount >=£1,000 and >=5x league mean, T12 and T8 same side share >=90%, T12 selected amount >=5x prior T8 league mean and >=70% of T8 selected amount; no future checkpoint used. 11 candidates, 7/9 archived settled wins; missing Moquegua–Atletico Grau (Nov16) 2-1 and Sunderland U21–Anderlecht (Dec2) 0-1 separately confirmed by external result sources, not written to archive; 9/11 combined 81.82%, avg T8 odds 1.86, 0.196 candidates/calendar day. At 85% both checkpoints: 14 candidates, 8/12 archive settled wins, 10/14 with the two external results (71.43%). Reference match post-hoc included, repeated exploratory split not independent validation; initial developmental subset through Nov16 5/7, later 4/4 including reference; sample too small for production claim. No changes to signal engine, live site, database or original archive. New candidate merits prospective validation, not activation.


## 2026-12-04 — Multi-checkpoint volume anomaly research (read-only)
Owner requested extending early anomaly search beyond T8 after removal of maximum league mean, minimum concentration, and earlier 5x requirement. Checksum-verified frozen Pratik source 6e51c27987892bb238b27c180ccbe410f5d1b937, Oct9–Dec3, 11,467 distinct fixtures. Independently rebuilt checkpoint-specific prior league means, excluding archive days on/after decision local date and current fixture archive day; prior n>=10, exact targets, PRESENT, <=15min fresh. Select dominant home/away amount at each checkpoint without conditioning on later T8. Odds 1.30–3.00, selected money >=£1,000 and >=5x checkpoint league mean. Persistence >=70% already present at previous anchor (T24/T30 because T28 absent; T16/T20, T12/T16, T8/T12, T6/T10, T4/T8, T1/T5). First qualifying event per UID, odds frozen at signal. T24..T4 base only 146 candidates/143 settled/72 wins 50.35% avg1.870 ROI -9.73%, 2.61/day; persistence 84/83/47 56.63% avg1.883 ROI+3.87%,1.50/day; persistence plus earlier 5x current checkpoint baseline 72/71/41 57.75% avg1.881 ROI+5.85%,1.29/day; persistence plus 90% concentration at both checkpoints 46/46/29 63.04% avg1.818 ROI+13.70%,0.82/day. With T1 included persistence 92/91/51 56.04%, 1.64/day; base 196/193/105 54.40%,3.50/day. Single T16 persistence 38/37/23 62.16%, T8 35/34/20 58.82%. Two prior reported external score overrides retained, not new verification or archive writes. Exact script /tmp/sxf-anomaly-multi-t30-20261204.py and JSON /tmp/sxf-anomaly-multi-20261204.json on authorized server. Exploratory historical results do not meet target 70% and >=2/day; no live code, DB, or production changes. Archive day cutoffs do not prove actual publication availability.


## 2026-12-04 — Volume Anomaly research rule: owner-approved minimum odds 1.40
Research-only candidate; not live activation. T16/T12/T8 only; respective prior anchors T20/T16/T12. Prior league checkpoint total 1X2 mean <= GBP 1000, >=10 historical samples strictly preceding decision day; dominant home/away selection money >= GBP 1000 and >=5x current checkpoint league mean; same selection at prior anchor >=5x current checkpoint league mean and >=70% of current selected amount; concentration >=90% at both checkpoints. Current checkpoint odds inclusive 1.40–3.00 (owner changed minimum from 1.30). Apply odds gate BEFORE first qualifying UID dedup, allow later checkpoint qualification. Replayed frozen Oct9–Dec3 dataset /tmp/sxf-anomaly-multi-20261204.json: 14 distinct candidates on 13 days, 11 wins, 2 draws, 1 defeat, 78.57% hit, mean first eligible odds 1.82714, theoretical gross flat-unit ROI +48.57%, 0.25/day. Toluca excluded; Celta Vigo requalifies at T8 exactly 1.40 after earlier T16 1.33 fails. Earlier informal estimate 13/11 wins 84.62% was post-filtered and not a valid prospective replay. Retains two previously reported external score overrides (not independently reverified here). Small post-hoc sample, not independent validation. No change to 5X DRAW FLOW, live software, database or archive.


## 2026-12-04 — UNDER RADAR V1 implementation candidate (preview; production not promoted)
Owner selected name UNDER RADAR and requested integration. Canonical SmartXFlow preview candidate 17c0838f06d0434cadea48d0f9f744f1b51bdfcd, tree 6f4555437f1856807f993393e5f82e2fa6cb4791, verified ahead 1 / behind 0 from production main a6690131793eea9cde0de45193503efeb250ca3a. Frozen rule per approved milestone: T16/T12/T8, anchors T20/T16/T12; dominant MS1/MS2 side, current odds inclusive 1.40–3.00, current amount >=£1000 and >=5x checkpoint league mean <=£1000 with n>=10, same side share >=90% at both observations, prior amount >=5x current checkpoint mean and >=70% of current amount. No added favorite or draw-flow filter. Strict checkpoint freshness <=15m; 10–25 minute ingestion window; first prospective qualifying physical UID only, prior failed checkpoint can qualify later. New under_radar.py + scripts/under_radar_worker.py with bounded indexed read-only Supabase queries, private SQLite immutable observation and separate settlements, atomic private feed and health; no schema changes, no existing 5X/Base rule changes, no historical replay inserted into live feed. Authenticated app merge and UR tile with selected amount, checkpoint, league baseline/multiple and previous checkpoint evidence. Production unit/timer and canonical deploy workflow prepared, five-minute offset :02/:07 to reduce overlap, not installed or enabled. Daily league cache upgraded v3 with T16 and exact GBP sums; isolated real refresh 19.085s through Dec3 475 leagues, T16 3444 valid samples/48 eligible leagues, T12 4079/59, T8 5470/95. Existing 90d checkpoint aggregates matched exactly. Targeted local tests 156 Python and 34 JS all passed (includes new boundary, later qualification and duplicate suppression, feed privacy, UI and regression tests), workflow YAML/shell/JS/systemd/calendar validation completed. Isolated one-shot systemd validation at 2026-12-04 01:06:02 UTC from exact staged source with real read-only source: 4 due fixtures, 3 fixture queries, 0 signals, status OK, runtime 738ms, memory peak 32MB; no production writes. Separate read-only historical reference query (not a live signal) found original Sunderland U21–Anderlecht T12/T8 complete and evaluator PASS: £4697.35, odds 2.10, share 93.2393%, league baseline £430.069375 n16. Validation code /opt/sxf-under-radar-validation-17c0838-Qw0aC9 and private test state /var/lib/smartxflow-under-radar-validation, no timer. GitHub Actions query for exact preview SHA returned zero runs repeatedly (also public REST head_sha query confirmed zero), so required CI gate not verified; explicit production release approval for this exact candidate and relevant CI required. Main and production remain unchanged. No actual new prospective positive record or real-member UI verified yet. Historical research 11/14 (78.57%), avg1.83 and theoretical ROI +48.57%, 0.25/day, small post-hoc sample not guaranteed. No new archive results or old records changed.


## 2026-12-04 — UNDER RADAR production release approval; CI gate blocked
Owner explicitly approved production publication to SXF App of the existing preview candidate 17c0838f06d0434cadea48d0f9f744f1b51bdfcd (tree 6f4555437f1856807f993393e5f82e2fa6cb4791). Verified GitHub main and Hetzner production HEAD remain a6690131793eea9cde0de45193503efeb250ca3a, tracked tree clean, candidate ahead 1/behind 0. Exact candidate has zero GitHub Actions runs, zero check runs and combined status pending with zero statuses, verified repeatedly via GitHub connector and public REST; Draw Flow workflow active, latest previous preview run belongs to a669013. Existing authorized GitHub connector has no workflow-dispatch action and server gh CLI is absent. Local 156 Python/34 JS passes and isolated live read-only validations from previous milestone do not replace required CI. Under release contract v3 stopped before main promotion/deploy. Existing web, draw-flow and league-average services active; HTTPS /app returned expected 302 login redirect. No changes to main, server runtime, or DB. Approval recorded; require exact candidate CI before canonical deploy, no force or bypass.


## 2026-12-04 — UNDER RADAR exact candidate CI began; release gate still pending
On owner continuation request, GitHub Actions now returns 10 push runs for approved preview SHA 17c0838f06d0434cadea48d0f9f744f1b51bdfcd. Successful: Draw Flow Shadow Tests 47241789435, League Averages Tests 47241789468, Analizler V3 Base Signal UI Contracts 47241789612, Analizler V4 Responsive Chromium Smoke 47241789401, Match History Performance Tests 47241789392, Favorites Performance Tests 47241789621. Hetzner Runtime Contract Tests 47241789467 job 144734433248 remains in_progress, no completed steps visible as of repeated checks; CAPITALE archive security, Alarm and Build Apps also in_progress. Release gate not yet fully satisfied. Exact approved candidate unchanged. Last main/Hetzner HEAD a6690131793eea9cde0de45193503efeb250ca3a, tracked production tree clean, web/league/draw-flow services active. No main promotion or deployment performed. Owner approval remains applicable to exact SHA.


## 2026-12-04 — UNDER RADAR V1 production activation
Owner-approved exact SHA 17c0838f06d0434cadea48d0f9f744f1b51bdfcd promoted main fast-forward from a6690131793eea9cde0de45193503efeb250ca3a after all relevant preview gates passed, including Hetzner Runtime Contract Tests 47241789467. Canonical deployment run 47242957566 job 144737993311 triggered. Actual Hetzner HEAD/tree verified 17c0838f06d0434cadea48d0f9f744f1b51bdfcd / 6f4555437f1856807f993393e5f82e2fa6cb4791; tracked worktree clean, main=preview. New timer enabled and active, first production scan 01:23:21 UTC (04:23:21 TSİ) UNDER_RADAR_OK, 12 due fixtures, 5 source reads, 0 passes, 0 missing, 12 durable attempts. Private feed status OK, results source ok, mode 0640. League refresh through Dec3 475 leagues, 540 performance groups; existing Draw Flow and both archive jobs successful. Web restarted 01:23:38 UTC. Ten runtime services/timers active at verification. Live HTTPS base-signals.js SHA256 ff4ca1e545c6cd05c074d351df51628255271ffe76e0a02bbfb157d1e7426971 identical to server file with UR tile and protected backend merge; /app HTTP302 expected unauthenticated redirect. Real authenticated member UI and new natural positive signal not independently observed yet. GitHub deployment job still in_progress at last query despite verified active runtime; unrelated build/security/alarm runs not fully verified. No existing rules or historical events relabeled; no DB migration. Historical 11/14 result is exploratory, not live performance.


## 2026-12-04 — Actual V3 signal performance audit (read-only; no replay)
Audit requested by owner. Pinned SXF learning-archive commit 825f4a49ad486d26b2ed9edaeb535185e68c5ca6 (54 daily files Oct11–Dec3; source_complete=false), CAPITALE practical archive commit 95d4d18073d60b3f3a02475a56aea72fdd58f4a5 (56 days Oct9–Dec3). Verified every raw daily signal blob Git SHA and matched canonical cached rows; verified every practical archive raw checksum/fixture count. Raw archive 3130 signal records, 3130 statuses, 658 settlements; latest valid on-time eligible, excludes superseded T8/late/retention-broken, earliest per engine+UID, recorded before kickoff. 1718 canonical signals, 927 distinct fixtures, actual V3 recorded dates Oct24–Dec3. 1716 joined practical by UID, exact kickoff and normalized ordered team names; original settlement grade verified, FT only, prior recorded external backfill evidence used as stored (not newly reverified); no score conflicts. 392 original settled +1293 matched results =1685 settled, 33 unknown across 19 fixtures. Source additional scores: 928 live_fixtures, 195 external archived, 169 practical final without source_table metadata, 1 DB backfill. Results W/settled; mean recorded odds; flat gross ROI: V1 242/429 56.41% 1.784 -2.40%; V2 176/307 57.33% 1.762 -1.57%; Heavy 74/129 57.36% 1.731 -3.79%; Early Core 77/130 59.23% 1.862 +7.82%; Early Core V2 37/62 59.68% 1.645 -3.82%; Stable Over 94/145 64.83% 1.593 +3.10%; Premium Over 61/85 71.76% 1.593 +14.34%; Premium Min1.70 14/19 73.68% 1.750 +28.95%; BTTS 43/90 47.78% 1.745 -16.99%; EKOL3 11/22 50% 1.807 -14.50%; Over Strong 8/11 72.73% 1.665 +22.45%; Surprise non-loss 143/256 55.86%, native odds 3.395 not valid for non-loss ROI; strict win alternative 69/256 26.95% -8.95%. Native excluding Surprise 837/1429 58.57% -0.42% (-6.02u), through Nov16 502/823 61.00% +4.70%, Nov17–Dec3 335/606 55.28% -7.38%. Native unique fixture+market+selection earliest 432/744 -0.24%; overlap substantial: all V2 and Heavy in V1; all Early Core V2 in Early Core; all Premium in Stable; all Premium Min1.70 in Premium, Over Strong 10/11 in Premium. Stable excluding Premium 33/60 55% -12.82%; Core excluding Core V2 40/68 58.82% avg2.06 +18.44%. Strict source subset original settlements or explicit live_fixtures, excluding external and missing provenance: 643/1122 57.31% -1.96%; Premium 39/57 68.42% +9.68%, Min1.70 10/14 71.43% +24.79%, Over Strong 7/10 70% +17.4%, Early Core 72/118 61.02% +12.42%. Odds exploratory V1 1.40–<1.50 52/63 +19.35%, V2 38/47 +17.11%, Heavy 19/23 +19.78%, high overlap; no parameter change. Draws account 99/187 V1 losses, 74/131 V2, 33/55 Heavy. 5X and Under Radar runtime journals no PASS yet at initial audit; research histories separate. Script /tmp/sxf-real-performance-20261204.py, JSON /tmp/sxf-real-performance-20261204.json, log same basename .log on authorized Hetzner. Results only research report, no permanent score backfill, no live changes. Source completeness limitation, all archived records flagged shadow; not actual bet execution/P&L. No guarantee and post-hoc subgroup exploration.


## 2026-12-04 — Motor improvement options (research only)
Owner explicitly protects Premium Over 2.5, Premium Over Min1.70 and Over Strong; 5X Draw Flow and Under Radar unchanged. Audited actual V3 canonical sample from preceding audit, pinned same source SHAs. Script /tmp/sxf-options-20261204.py and JSON/log on authorized Hetzner. Current quote must match archived observed timestamp, odds, amount and share for new market features; earlier anchors <=15min old, no later-than-signal observations; positive aggregate growth >=GBP100 and nonnegative outcome deltas for flow features. Exact match coverage V1 337/440, V2 234/315, Heavy 28/130, Early 74/132; flow coverage V1 250/440, V2 172/315, Heavy 26/130. Static original signal fields use all records. Development completed-fixture cutoff Nov16 21:00 TR; later decision >=Nov17 00:00 TR; boundary records excluded from split, retained overall. Prior period already explored, not independent prospective validation. V1 odds 1.40–1.49: 52/63 82.54% avg1.445 ROI19.35; later 18/23 78.26% ROI13.04; 1.40–1.69 + drawflow<=10%: 51/70 72.86% avg1.540 ROI11.16; later18/25 72% ROI10.8, 72 signals/41 days. Development grid 111 eligible combos: V1 odds1.40–1.90 share>=85 drawshare<=10 draw devig<=25 drawflow<=20: 62/92 67.39% avg1.608 ROI6.23, later22/32 68.75% ROI7.66; 96 signals. Matched available-feature baseline 82/126 65.08% ROI4.06 vs filtered 62/92. V2 drawflow<=20: 92/145 63.45% avg1.752 ROI8.61 later31/45 68.89% ROI16.62; BTTS Yes odds>=1.70 same timestamp 55/85 64.71% avg1.728 ROI9.32 later21/29 72.41% ROI16.45. Heavy odds1.40–1.69 48/65 73.85% avg1.536 ROI13.25 later17/25 68% ROI2.92; Heavy flow sample insufficient. Early original first T24 cohort 20/26 76.92% avg1.856 ROI40.31, dev8/12 later12/14; T72 41/74 ROI-.11, T60 14/22 ROI18.64 but later2/7 ROI-58.86, T40 2/8 ROI-54.12. T24-only re-evaluation of all matches is separate untested rule. Early V2 T24 subset10/12; existing Core V2 not compelling. Stable-only excludes Premium overlap:33/60 ROI-12.82; amount>=5000 7/10 ROI19.10 small. BTTS share>=90 12/20 ROI4.65; no compelling repair. Surprise strict win baseline69/256 ROI-8.95; non-loss grading mismatches win price. EKOL3 max1.69 6/8 ROI15.62 no earlier validation. Proposed: research V1/V2 draw-risk, Early T24, Heavy odds and relative volume; consider hide standalone Stable (preserve internal prerequisites), BTTS and Surprise after owner approval; no deletes or deployments. No candidate robustly satisfies all owner target hit>=70%, avg odds>=1.55, >=2/day. Scores/provenance limitations same as previous audit.


## 2026-12-04 — Correction to motor option analysis: archive rounding
On owner questioning Heavy 28/130 match coverage, compared original signal and practical archive: same timestamp/odds/share but archived amounts rounded (e.g. Arsenal–Everton GBP339709.97 versus 339710). Original 0.011 GBP tolerance falsely excluded large-volume records. Re-ran with amount tolerance max(0.011, half unit of six significant digit precision +0.00501), still requiring exact time/odds and prior share tolerance. Revised current-point matches Heavy 130/130, V1 439/440, V2 314/315; valid T8–T6 flow Heavy119, V1 343, V2 247. All prior dynamic filter findings superseded by corrected run /tmp/sxf-options-rounded-20261204.py/.json/.log. Heavy drawflow<=20 now 62/109 56.88% avg1.746 ROI-4.06%, <=10 41/74 55.41% ROI-3.84%, odds no rise 54/90 60% ROI+.68%. Static share>=95 unchanged 10/13 76.92% avg1.651 ROI25.23%. V1 1.40–1.69 + drawflow<=10 now 68/96 70.83% avg1.544 ROI8.56%, 99 signals, later24/35 68.57% ROI5.17%. V2 same 50/72 69.44% avg1.538 ROI6%, drawflow<=20 128/215 59.53% ROI1.9%, BTTS odds>=1.70 82/137 59.85% ROI1.15%. Corrected grid no qualifying development >=65% candidate beyond static V1 odds1.40–1.90/share85 among top-ranked; latter overall131/205 63.9%, later46/74 62.16%, ROI-1.09. Do not rely on prior dynamic subgroup results. Early T24 static results unchanged, Core 20/26 and V2 10/12, latter subset of former with identical event fields. Match list from original audit rows, not independently reverified external scores. No production edits.


## 2026-12-04 — Early Core T24 hypothesis expanded archive validation (research only)
Owner asked whether observed first T24 cohort is genuine or chance, not explicit release approval. Full checksummed CAPITALE practical archive pinned 95d4d18073d60b3f3a02475a56aea72fdd58f4a5, Oct9–Dec3, 11473 unique exact fixture identity tuples, 2530 valid T24 quotes. Re-evaluated all T24 fixtures independently of prior signals using existing Core amount>=GBP10000, share>=50%, odds>=1.30, top home/away selection; V2 additionally odds<2 and share<95. All matching T24 observations <=15m old. FT result reconciliation with practical, stored backfills and audited signal scores, no conflicts; no new external verification. T24-only Core 228 signals/224 settled,132W52D40L,58.93%,avg1.900,ROI+8.71%; V2 134/131,82W28D21L,62.60%,avg1.634,ROI+.58%. Same V3 match-day period Oct24–Dec3: Core 183/179,100W55.87%,avg1.912 ROI+2.12%; V2 109/106,66W62.26%,avg1.639 ROI-.06%. Later decision >=Nov17 TR: Core35/76 46.05% ROI-17.46%, V2 23/46 50% ROI-22.59%. Development completed before Nov17, boundary omitted. Actual recorded first-T24 Core20/26 76.92% avg1.856 ROI40.31%, other times57/104 54.81% ROI-.30%; first-T24 V2 10/12 83.33% avg1.619 ROI32.33%, other27/50 54% ROI-12.50%. Nominal one-sided Fisher .0314/.0591, exploratory selection/multiple comparisons and correlated subsets preclude confirmatory significance. Core first-T24 Wilson95% 57.9–89.0%; 22 explicit DB/original settlement source picks17/22 77.27% ROI45.41%; V2 strict-source8/10 80% ROI29.7%. All 26 first-T24 Core have no observed earlier T72/T60 qualifying snapshot; archive lacks T40 anchor, so independent first-hit recreation cannot be guaranteed; actual recorded first-hit is authoritative for existing cohort. Replay V2 threshold candidates15 among Core first-T24 vs actual V2 records12; archive replay not a substitute for actual V2 eligibility/record coverage. All-T24 broad replay earlier actual Core cohort51/98 52.04% ROI-4.27%, V3 no recorded actual Core29/55 52.73% ROI-4.56%. Do not replace Early with broad T24-only rules. Candidate future first-hit-T24-only publication requires preserving earlier checks and recording all initial candidates including nonretained; retain actual original grading and compare prospective outcomes; no promise. Original archive completeness/retention hindsight limitations persist. Research code /tmp/sxf-early-t24-validation-20261204.py, JSON/log same basename. No live changes.


## 2026-12-04 — Early first-T24 initial-event and arrival validation (research)
Reopened raw signal events at pinned 825f4a49ad486d26b2ed9edaeb535185e68c5ca6, verified raw day Git blob IDs; exact identity FT join to practical 95d4d18073d60b3f3a02475a56aea72fdd58f4a5 and archived backfills. Include all on-time CHECKPOINT_WINDOW EARLY_SIGNAL initial records even later retention BROKEN, eligible at recorded odds>=1.30; earliest per engine and exact fixture. Core raw171, initial148/146 settled82 wins56.16% avg1.955 ROI4.26%; first T24 28/28,21W4D3L75%,avg2.002 ROI39.57%; 2 previously excluded broken cases Rayo-Celta 2.60 win and West Ham-Stoke5.20 loss. Other anchors61/11851.69% ROI-4.12%. V2 initial64/63 settled38W60.32% ROI-2.38%; T24 unchanged10/12 83.33% avg1.619 ROI32.33%; other28/51 54.90% ROI-10.55%. Core initial T24 chronological dev9/13 69.23% ROI38.08%, later12/15 80% ROI40.87%; V2 dev2/4 later8/8 small. Expanded proxy first-hit rule: all four pre-T24 checkpoints T72,T60,T42,T39 present <=15min; at T72/T60 dominant home/away side does not meet amount>=5000 AND share>=50; at T42/T39 does not meet amount>=10000 AND share>=50; T24 current top home/away >=10000, share>=50, odds>=1.30. T42/T39 bracket absent actual T40 and are NOT identical to it. Full 228 T24-qualified matches filtered to35/35 26W6D3L74.29%,avg1.985 ROI39.71%,22 signal days/56,0.625/day; dev14/20 70% avg1.947 ROI38.85; later12/15 80% avg2.035 ROI40.87. V2 additional odds<2/share<95:14/18 77.78% avg1.595 ROI22.33; dev6/10 60% ROI-2.9 later8/8 avg1.539 ROI53.88. All 28 original initial Core T24 in 35; 7 genuinely additional archive candidates, 5 wins/7, all earlier development period (5 pre-Oct24), no additional later test cases; no earlier-initial Core among proxy pass. Thus corroborates but not independent validation. Relax missing earlier coverage gives40/59 67.8% ROI27.44, later15/24 62.5%. Median same team amount as share of T24 amount for original canonical first24 vs earlier recorded Core: T42 46.9% vs68.5%, T39 57.5% vs74.0%, T30 74.3% vs82.6%; supports later threshold crossing, not causal. No future retention as initial selection filter. New prospective validation recommended before replacement, keep T72/T60/T40 internal audits; consider first-hit24-only visible motor only after owner approval, preserve other motor definitions/history. No live changes. Files /tmp/sxf-early-first24-audit-20261204.py/json/log, /tmp/sxf-early-arrival-20261204.py/json/log.


## 2026-12-04 16:22 TR — Live 5X DRAW FLOW / UNDER RADAR evidence audit
Read-only runtime inspection on authorized Hetzner HEAD 17c0838f06d0434cadea48d0f9f744f1b51bdfcd. Both timers and league averages active; feeds OK and fresh. Draw Flow 167 journal decisions, 3 PASS: Liefering–Amstetten MS2 odds1.80 T8 team2833.71 total2951.52 share96.0085% baseline316.03 n33 total multiple9.3394 drawflow7.7409%; St Polten–Sturm Graz II MS1 odds1.74 team5154.95 total5184.09 share99.4379% same baseline n33 multiple16.4039 drawflow0.067918%; Duisburg–Waldhof Mannheim MS1 odds1.79 team1385.46 total1454.74 share95.2376%, baseline214.88 n40 multiple6.7700 drawflow3.3252%. All use T11 anchor, source observation lag <=2.034m and prior lag<=1.45m, recorded ~10.05m after target. Under Radar one PASS same Duisburg match T8: exact baseline214.88225 n40, team multiple6.44753, prior T12 team1275.61 prior share96.8521%, prior/current92.0712%, prior multiple5.93632, prior lag2.5667m, record lag12.0268m; T16/T12/T8 attempts exist. Baseline pinned 01aa9f0755020a6030ed4b177a14ede8930de304, Oct9–Dec3 (56 days), sum Austrian T8 10428.92/33, German T8 8595.29/40; journal commits, counts, means match snapshot. All four journal-derived picks pass deployed conditions with arithmetic recheck; actual raw source-ID re-fetch blocked by execution safety control, connected Supabase plugin only BOKGAME (not SXF), so no independent raw confirmation of previous volumes, favorite ordering, or earlier UR rejection reason. No production changes or database writes. All match outcomes pending.


## 2026-12-05 — Early first-T24 prospective revision staged; updated performance
Owner requested both Early motors switch to first-hit T24. Built isolated staging from production 17c0838f06d0434cadea48d0f9f744f1b51bdfcd. Only scheduler.py and its tests changed; existing pure rules, T72/T60/T40 causal exclusion checks, T24 thresholds, V2 price/share gates, retention, job keys, schema and all other motors unchanged. EARLY_FIRST_T24_V1 publication policy for checkpoint timestamps >=2026-12-05T12:00Z; suppress earlier eligible publication, preserve pre-cutover replay and historical events, missing earlier evidence remains HISTORY_INCOMPLETE not eligible. Explicit policy metadata in new evaluation/signal details; no migration. 137 targeted and 353 full local CI-suite tests passed; candidate 5a9e6436e6fa20425aee6b934fb351f5a5ae2316 tree 4bc284070a094a26fe09126202829905f9d5bdc4, fast-forward preview one commit. Exact tested blob hashes scheduler86ff42d7af3a9be56a1a3d8fababff6901250666, tests315d340f00ac9d2100b1552536cdafa9c679b5d3. GitHub Base source/persistence run47515291181 and Part3 preflight47515291215 both success. Preflight auto-advanced preview to 215137121355cd330013178a2792b3e85117acea, docs-only preflight report change (293 passed), identical scheduler/tests blobs. No runs for new exact preview head at check; main and Hetzner unchanged 17c0838. Per release flow exact release approval/head validation pending; no production changes. Updated raw audit pinned learning-archive59286327ff8d11967e43b64e297a2d544bd11881 through partial Dec5; practical bde36e86bfa043e4dbb62d195b14b59b8302116a through Dec4 57 days11653 unique identity tuples,2559 valid T24 observations. First-T24 initial actual Core32 signals/28 settled21W7L75%,avg2.002 ROI39.57%,4 pending; V2 15/12 10W2L83.33%,avg1.619 ROI32.33%,3 pending. All initial old Core83/14955.70% ROI3.17%; old V2 39/64 60.94% ROI-1.55%. New Dec5 actual Core Chelsea–Liverpool MS2 2.12; Wolves–Southampton MS1 1.91; Aston Villa–Crystal Palace MS1 1.73; Napoli–Lecce MS1 1.39 (last three V2), all unsettled in archive. Strict proxy expanded historical T72/60/42/39 no earlier threshold pass unchanged 26/35 74.29% avg1.985 ROI39.71%, V2 14/18 77.78% avg1.595 ROI22.33%; T40 absent, proxy not exact historical recreation. No same-day claims beyond latest archive, no scores newly verified externally. Scripts /tmp/sxf-early-first24-audit-20261205.py/.json/.log, /tmp/sxf-early-t24-validation-20261205.py/.json/.log and /tmp/sxf-early-arrival-20261205.py/.json/.log; local staging /tmp/sxf-early-t24-release-xBK4nz. No live changes.


## 2026-12-05 14:40 TR — Early first-T24 production release verified
Owner explicitly approved live release. Exact tested preview candidate 5a9e6436e6fa20425aee6b934fb351f5a5ae2316 fast-forward promoted main from 17c0838f06d0434cadea48d0f9f744f1b51bdfcd; preview remains descendant 215137121355cd330013178a2792b3e85117acea containing solely CI-generated report docs/SIGNAL_MOTOR_PART3_PREFLIGHT_20261021.txt. Verified diff and unchanged tested source/test blob hashes, kept report-only commit out of production to deploy exact CI-tested SHA. Preview CI 47515291181 and 47515291215 success; 353 local tests passed. Canonical Deploy to Hetzner run47515573422 job145660245069 completed success. Actual production HEAD/tree 5a9e6436e6fa20425aee6b934fb351f5a5ae2316 / 4bc284070a094a26fe09126202829905f9d5bdc4; tracked clean. Web restarted 11:40:03 UTC, Base worker restarted 11:40:09 UTC, new PID420575; first worker cycle healthy, claimed24 completed6 skipped18, no uncertain/expired leases. All ten runtime services/timers active; league average/Draw Flow/Under Radar one-shot result success, HTTPS /app 302 expected auth redirect. Pre-existing queue coverage DEGRADED, reconcile_pending_due5811, checkpoint_pending_due31 at postrestart sample (8 before deployment, active live batch); no claim full queue healthy. EARLY_FIRST_T24_V1 effective for checkpoint timestamps >=2026-12-05T12:00Z (15:00 TR), so actual first post-cutover signal not observed at 11:40:30Z verification. Preserved existing event history, prior checks, retention, other engine rules. No DB migration. User-facing authenticated UI not independently verified.


## 2026-12-05 14:50 TR — Hide obsolete Early checkpoint records in member UI
Owner requested only new Early type visible. Filter applied solely in authenticated /api/base-signals/feed after shared reader, before 5X/UNDER RADAR merge: EARLY_MONEY_CORE and EARLY_MONEY_CORE_V2 must have checkpoint=24 and source_checkpoint=24. Existing T24 records retained, older T72/T60/T40 hidden across all UI dates, not deleted from immutable signal archive or raw reader; no rule changes, no DB migration, other engines/retention unchanged. Isolated staged local tests 107 Python and24 JS passed; candidate31f7f8ed5b2c719e13a71be48b72357baaf5563c tree8fa80e8e56cfd6cbd2311d339be39bcb586c3d10, app blob7be9143c10b6601d32e92422f3c81d02cb354f63 and test blob c394444217c241a20dd96242517ee0524fc4e45e. Includes prior report-only descendant2151371; main and preview fast-forward to candidate. Relevant preview CI UI47516088401, Draw Flow47516088373, archive security47516088391, favorites47516088383, match history47516088537 passed; unrelated desktop build still running at promotion. Canonical deployment47516159700 first attempt failed prematch cleanliness check: tracked public deploy/logrotate directory root:root0700 blocked service; corrected only that directory to0755. Second attempt failed Git index permission (root-side status inspection had refreshed index as root); restored .git/index owner smartxflow:smartxflow, use GIT_OPTIONAL_LOCKS=0 for subsequent root status. No safety checks bypassed or tracked files edited in place. Third attempt job145662809177 completed success. Verified exact server HEAD/tree and clean tracked status, web restart11:49:47Z PID423669, Base restart11:49:53Z PID423792, all ten services/timers active, archive prematch/postmatch success, index owned by smartxflow. /app HTTP302, unauthenticated signal API403 expected. Existing reconciliation backlog5811, checkpoint pending8; healthy worker cycle but coverage DEGRADED unchanged. No actual authenticated member UI test. New publication filter is deployed; previously recorded T24 signals visible by design. No live changes to any other signal logic.


## 2026-12-07 — NEWS conversation continuity and material-claim accuracy (operational revision 2.1.1)
Owner requested concise rolling NEWS conversation handoff and correction of stale injury/status claims and unsupported football impact. Added roles/news/sohbet.md, mandatory per-substantive-turn maintenance, and one-time startup read. Approved operational revision 2.1.1 updates role, methodology, Markdown schema and active browser instructions: target-fixture and AS_OF freshness, focused in-allowlist follow-up on material uncertainty, explicit player availability states, evidence-supported recent involvement/role and new-vs-existing loss/return, mitigation and conditional football mechanisms, final claim/source reread. No new source permissions, fixed quotas, separate gate, validator, betting direction or N score; original NEWS v2.1 evidence-only contract and historical reports preserved. Separate retrospective review distinguishes wrong claims, missed updates, post-AS_OF changes and unverifiable claims; experimental score calibration not promoted. Documentation implementation only; synthetic examples included, actual two-day retrospective and live match validation pending. User-reported Maddison error motivates correction; original report and precise timeline still need verification. No Software or other role changes.


## 2026-12-07 — Last three completed days signal performance audit
Read-only audit at 12:42 UTC: Dec4–6 match dates, separate partial Dec7. Pinned signal archive 071c766c335ce3584d2b87307c140f6a39b7139f and practical 8844363ed9a6f7b74e41bb748aa01b6b84703de0, 798 practical fixtures, raw 304 signal events for Dec4–6, verified day blobs/checksums, canonical on-time eligible records, active Early T24 only, live prospective Draw Flow/Under Radar feeds, no score conflicts, 167/167 settled. W/N and flat gross ROI: UR1/1 +79%; Stable10/16 -.69%; 5X3/5 -1.4%; EKOL4/7 +2.71%; Premium5/9 -9.56%; V2 12/24 -14.62%; V1 16/35 -19.23%; BTTS4/9 -18.89%; Strong2/5 -33.6%; Heavy4/11 -41.18%; Early Core2/6 -33.83%; Early V2 1/4 -52.25%; Premium Min1.70 1/4 -55%; Surprise nonloss23/31, strict win13/31 +38.45% at win odds. Native excluding Surprise65/136 47.79% ROI-18.04%, unique fixture/market/selection earliest33/68 ROI-16.59%. New postcutover Early only Core1/2 +3%, V2 0/1; pre-cutover T24 cohort included in date table. Partial Dec7 UR OHiggins–Coquimbo 2-1 odds1.83 win; prospective cumulative UR2/2 and 5X4/8 through checked time. Dec5–7 partial alternative Stable10/14 +13.5%, Premium5/7 +16.29%, UR1/1 +83%, Surprise strict9/24 +22.38%. Source scores not newly externally verified, archive completeness not guaranteed. Research script and rows /tmp/sxf-last3-20261207.py/.json. No production changes.


## 2026-12-07 — CAPITALE published coupon vs single selection retrospective audit
Owner requested trailing month comparison. Read-only public betcapitale.com History API date window Nov7–Dec6 inclusive (30 completed calendar days), 20 populated dates Nov14–Dec6, 60 settled archived coupons, all stakes EUR100,24W36L, turnover6000, archived net4309.99, ROI71.8332%. Downloaded all 60 settled coupon images and manually visually transcribed 166 leg occurrences (117W49L; mean decimal odds1.6731); no OCR. Flat identical aggregate turnover6000 split equally among 166 occurrences: net1025.42 ROI17.0904%; per-coupon stake divided equally among its legs: net1003.67 ROI16.7278%; per-day turnover divided equally among that day's legs net992.83 ROI16.5472%. 14 doubles6W ROI49.0386% vs singles12.4286%; 46 trebles18W ROI78.7707% vs singles18.0362%. Daily coupon-positive15/20, split-single-positive17/20; max end-of-day cumulative drawdown EUR436.76 vs123.00, worst day -300 vs-109.50. November subset 42 coupons ROI101.2088% vs22.8690% split-single; Dec1–6 18 coupons ROI3.29% vs2.3981%. Actual historic grouping vs expected random within-day partition holding same coupon sizes and stake: retrospective mean random net2979.32 ROI49.6554%; not independently prospective or proof of grouping edge. 23 coupons exactly one losing leg,13 exactly two,24 no losing legs. Archive integrity limitations: coupon335 (Nov22) image odds1.85*1.75*1.45=4.694375 and image net369.44 versus API total4.0944/net309.44, coupon324 image net253.28 versus API253.00; used archive financial amounts for published-coupon baseline, image prices/outcomes for counterfactual singles. Exclude both: 58 coupons,161 legs112W, turnover5800, coupon ROI64.6129%, split-single14.6092%; conclusion unchanged. API publishedAt==settledAt and firstKickoffAt='00:00' all 60, no independent prematch publication verification. Some today metadata mismatched image (332/333 duplicate names in API, distinct image fixtures; 335 missing matchNames); 166 selection occurrences not independently deduplicated across all coupon images. No external score verification, no actual betting account transactions/commission/tax/fees, no forecast or recommended staking. Local read-only research artifacts on authorized Hetzner /tmp/capitale-coupon-audit-20261207/{coupons.json,verified.json,calc.py,60 settled images}. No production changes.


## 2026-12-08 — Exploratory SXF temporal cycle audit
Owner clarified goal is repeatable good/bad periods, not daily rankings. Reused pinned Dec8 raw reconciled archive /tmp/sxf-daily-20261208.json (SXF 021417e9c78cfef810953fe4e9a9a95dc7cadc6a; CAPITALE cfb8bb9b2a727c2bf9ace3b9989eca321d6852d2); exclude unknown results and Surprise Team, keep earliest settled unique fixture/market/selection. 825 picks 470W, 56.97%, gross flat ROI -2.02%, 45 match days Oct24–Dec7 (Dec7 incomplete), no valid earlier dates. 8 days >70%,14 at60–70%,23 below60%; 23 positive ROI days22 negative; longest winning ROI run5, losing5, low-hit run6 Nov27–Dec2. Archive-only early period Oct24–Nov16 267/442 60.41% +4.46% ROI; Nov17–Dec7 203/383 53% -9.50%; stricter provenance 205/339 60.47% +5.38%,171/329 51.98% -10.8%. Fixed 3-good/4-bad phase selected solely on early period: good 78/116 +18.41% ROI vs bad189/326 -.50%; same phase later good52/94 -6.65% vs bad151/289 -10.43%. 3/3,4/4 also fail later. Max periodogram scan periods3–14 days, 2500 day-order permutations: p=.5434 hit,.465 ROI; max abs lag1–14 correlation p=.0988 hit,.0632 ROI (exploratory null ignores weekday/trend). No reliable fixed cycle. Lag2 conservative historical grouping after three prior losing ROI days 37/62 59.68% +1.74%,5 target days; after three days hit<60% 43/76 56.58% -3.66%; not reliable live strategy, settlement as-of unavailable. Friday six of six negative,35/78 44.87% -25.38%; Friday 1X2 21/50 42% -29.08% vs rest298/515 57.86% +2.04%; Friday BTTS4/12 -41.92%, over10/16 -1.44%. Early Friday19/40 -20.9%, late16/38 -30.11%; all six also negative in strict-source and previous filled-result sensitivity. Posthoc weekday selection and small number of days, conditional exact p=.00916 unadjusted, seven-day Bonferroni .0641, not proof. Primary excludes 46 missing signal scores; prior matrix's manual external additions not independently reverified in this audit, used only sensitivity. Scripts /tmp/sxf-cycle-audit-20261208.py and .log. No live changes.


## 2026-12-08 — PREMIUM_OVER_2_5 only: temporal cycles
Pinned previous Dec8 archive audit, only native Premium Over, no sibling engines. 95 unique eligible signals, 94 settled (66W/28L, 70.21%, avg1.5985, flat gross ROI+12.05%), one unresolved Portugal–Denmark excluded. 36 active days Oct24–Dec6, 24 positive/12 negative, 9 empty calendar dates through Dec7; 23 active days <=2 picks. Longest consecutive calendar positive run Nov12–17 11/11 +55.27%, longest negative Dec1–4 3/12 -59.58%; Nov25–29 13/14 +52.86%; no-signal dates break calendar streaks. Early Oct24–Nov16 32/45 +12.16%; late Nov17–Dec7 34/49 +11.96%. Fixed phases selected on early period: 3/4 and 4/3 reverse in late; 4/4 candidate anchored Oct25 (4 presumed good calendar days then 4 presumed bad): early good18/20 +41.75% vs bad14/25 -11.52%; late good21/28 +21.71% vs bad13/21 -1.05%; combined good39/48 +30.06% vs bad27/46 -6.74%. Strict-source subset good31/39 +28.03% vs bad13/27 -23.22%; previous unverified manual fill sensitivity same direction. Late fixed-phase one-sided day-bundle permutation p=.2010 (10000 shuffles), not significant; phase scan3–14 days 5000 shuffles max power p=.1126 hit/.1218 ROI, best11-day, no confirmed cycle; max lag1–14 correlation adjusted p=.4855/.6579. Monday6/6 +62%, Wednesday4/7 -6.14%, Friday6/10 -6.9%; small samples. After3 prior losing calendar days with d-2 lag:7/9 +23.67% only3 target dates, after4 1/2 -20.5%; no reliable reversal rule. Latest good-labelled block Dec4–7 5/9 -9.56%, actual contradictory blocks Nov14–17 and Nov22–25. No production changes, no new recommended wagers; prospective validation only. Script /tmp/sxf-premium-cycle-20261208.py and log. Same archival completeness/as-of and independent score limitations as previous audit.


## 2026-12-09 — CAPITALE STATS Tactical Intelligence V2 experimental deployment 0.1.0
Owner explicitly requested implementation of previously agreed STATS V2 plan, excluding Player Impact. Authorized smartxflow device only, separate /opt/capitale-stats-v2/ (700) and stats-v2.sqlite3 (600, WAL), existing root-only /root/.config/capitale-pitchapi/pilot.env (600, key never committed). Created core.py (API/catalog/fixtures, immutable payload hash+current pointer, paced 1.05s requests, 401/403/429 stops, staging), derive.py (shot count/xG tolerance .10 and final goal score fail-closed, 15min, approximate regulation-clock score state, fixed and isolated goal +/-5/10/15 windows, ambiguous same-minute shots excluded from state, stoppage flags), profiles.py (last20 features, min5 per feature, league standardized independent historical opponent matching min8 common features, counterexamples, insufficient flag), live_math.py (counter delta, denominator-zero/counter reset/freshness checks, possession requires time counters), run.py (init/smoke/pilot/status/capture/profile/matchup/derive), test_stats.py. This is EXPERIMENTAL, no canonical promotion or new authorized ANALYST source, no Software integration, no changes to existing SXF/STATS or personal PC. Real catalogue 77 competitions/20 selected IDs (DEN Superligaen corrected l_49Zmno); smoke Arsenal–Coventry 3–0 all six endpoints, 20/4 shots, 1.79/.28 shot-sum xG vs 1.80/.28 match stats, score/TD/halves/momentum/PPDA/buildup checks PASS; 94 derived rows after fixed-window addition, two feature rows, integrity_check ok, 4/4 unit/integration tests PASS (goal path, own goal, counter diff and smoke DB/idempotency/insufficient profile). Initial DB+code 432KiB. Started actual transient systemd unit capitale-stats-v2-pilot.service, bounded RuntimeMaxSec1800, nice10, CPUQuota50%, MemoryMax256MiB, idle IO, no recurring timer. Verified active running PID729821; 16.7MB memory, CPU329615000ns at check; catalog20, 520 fixture metadata, second real READY_HISTORICAL Burnley–Liverpool (3/27 shots, .14/2.64 xG sum vs .13/2.65); 2 verified games total at checkpoint (smoke plus first sampled), not full 100. Pilot samples five per season across ten agreed leagues, cached endpoint resume. 100 sample coverage, independent source/metric/rights verification, precise period clock and red-card timeline (currently red-card flag, exclude whole games from state rollup), live actual freshness/PPDA and buildup counters, role-safe as-of publication availability (currently retrospective kickoff cutoff only), missing shot classification handling/robustness, full schema, profile calibration, API pagination/backup/restore, full 20-league ingest, service automation, read-only web API, and canonical integration pending. Live capture CLI exists, no continuous live ingestion or interval publish; synthetic counter tests do not prove live availability. Previous free API quota 15k/day. Code currently on server only; hashes core 3a874776ed5c477d7969745ab26cf0316b90672014826ccab62edfc286370dbf, derive c826892de3e4553dc118f95fcba0ca0389ab4e309f7609dd4644099292b957bf, profiles f9b4f03baa2d7c3d4ea5ca3542acb8d3b54dd61fb0ce312cb1fd82fbeff6a216, live_math 1985465d93ab808b2420083ba251c464612344e554e6e8acbff1b02ffa183dac, run 7a066eb3bab557b72fc1eb4eeaa7d02d3c94882b76cc2c53cc90974264302804, test e7f8358a4844333df3c0245ae9b3557fbae2117d35135bef5c275e09d59b3440. Next: inspect completed unit logs/quality, repair validation, confirm real live matches and safe resource/retention limits, backup/version implementation before expanding. No paid subscription or player-impact work.


## 2026-12-09 — STATS V2 pilot discrepancy root-cause audit (read-only)
Owner requested distinguishing API errors from validator/metric semantics. Read actual archived raw stats/shots/events on smartxflow; final audit checkpoint 94 processed matches (pilot still active, includes one extra smoke match), 70 original READY,24 quarantined; no logged HTTP errors. Overlapping failures:12 shot counts,11 xG (>0.10 absolute),3 score paths. Counterfactual replay in memory (no data or code writes): excluding is_own_goal shot-map rows fixes 11/12 count discrepancies; own goals retained in scoring timeline. Duplicate adjacent-minute goal records with same player/team/pre-score/period and uniquely corroborated shot-map goal: Hoffenheim–Dortmund Hajdari86/87, Stuttgart–Gladbach Demirovic83/84, Bodo–Rosenborg Helmersen77/78; all 3 score paths reconcile after removing unmatched duplicate. Combined strict old xG gate + corrected shot/goal checks 82/94 (87.23%) vs70/94 (74.47%); corrected shot+score+timed xG presence 93/94 (98.94%) but not proven total xG accuracy. Remaining Lincoln–West Ham away33 shot-map vs32 box score (no own goal; 82' zero-xG shot is only a lead, not deletion justification). 11 xG gaps: City–Newcastle H1.64/1.35; Boro–Oxford A.70/.82; Wrexham–Birmingham H1.54/1.42; Espanyol–Villarreal A2.05/1.61; Betis–Osasuna A1.81/1.51; Sassuolo–Atalanta H1.65/1.52; Angers–Marseille A3.30/2.74; Le Havre–Strasbourg A3.77/3.38; Tondela–Estoril H3.11/2.87; Estrela–Porto H1.90/1.76; Genclerbirligi–Trabzon A2.78/2.60. Six gaps closely match product of two nearby shot xGs (within .03): Wrexham .16*.72=.115, Villarreal .45*.98=.441, Marseille penalty .79*.70=.553, Tondela .26*.94=.244, Estrela .18*.78=.1404, Trabzon .26*.68=.1768. Conditional/rebound sequence aggregation strong hypothesis (Hudl StatsBomb cumulative xG docs), not confirmed PitchAPI implementation; lack of possession sequence ID/seconds means no blind corrections. Negative Boro–Oxford difference cannot be explained by downward aggregation alone. PitchAPI docs/shots, docs/events, docs/metrics reviewed; event period inferred, own goals flag, shot on-target includes some blocks. Recommendation: retain raw shot-sum xG as distinct metric from provider match total; validate per-domain instead of excluding all features, preserve duplicate audit/raw originals, no arbitrary tolerance relaxation, explicit unresolved conflicts and contact provider for definitions/sequence IDs and Lincoln discrepancy; independent source comparison and live freshness still pending. No code modifications, no canonical promotion; pilot continues within previously bounded transient service. 


## 2026-12-09 — STATS V2 experimental 0.1.1 domain-level quality fix (deployed and verified)
Owner authorized fixing pilot validation and requested clean reliable operation. Previous bounded pilot completed exit success (100 sampled plus 1 smoke; 101 matches, 4925 fixture metadata, 606 raw responses, 621 API calls, 14356 quota remaining at completion, peak34.2M, 8.076s CPU/10m51.536s wall; 76 ready,25 quarantined, zero logged HTTP errors). Used authorized smartxflow only. Offline backup /opt/capitale-stats-v2/backup-v010-20261208T232353Z with all prior Python files and SQLite backup integrity ok; staging-v011 isolated copy. Implemented own-goal shot exclusion (11 actual records, goals preserved), strict duplicate-goal repair only for identical player/team/pre-score/period/own-goal flag within adjacent minute and unique corroborating shot plus reconciled final score (3 actual cases; originals preserved, detailed audit). Separate match_xg/opp_match_xg from shot_xg_sum/opp_shot_xg_sum; team match profile xg aliases provider match totals; period/score state uses explicitly labelled shot sum; preserve per-match differences, not adjust .10 comparison tolerance or infer possession sequence. Domain flags and nulls rather than discard entire match; shot count mismatch withholds event-derived shots/xG and keeps independently checked match totals, PPDA, possession, coach and momentum; independent PPDA ratio verified from numerator/denominator tolerance .011, possession both in range/sum100±1, buildup nonnegative integer. Missing/ambiguous fields withheld; score clock approximate, raw shots in same goal minute linked by player/shot identity or excluded; no exact time/independent external verification. Profiles guard nullable xG/counterexamples. quality_retry.py + run.py retry and post-ingest retry: target problematic endpoints once per match/endpoint/version, record result, preserve raw revisions, 429/auth stops, no infinite retries. Actual refresh 13 partial matches × shots/stats =26 requests, all hashes unchanged, no new errors; repeated retry on deployed DB made 0 requests. Rebuilt all 101 records; 88 READY_HISTORICAL,13 PARTIAL_HISTORICAL,0 completely quarantined; 100/101 shot count/timed shot xG/score-state domain, 101/101 score timeline, match stats/xG, advanced, PPDA, possession, buildup, momentum, coaches. 12 unresolved match-vs-shot xG differences retained as distinct metrics; Lincoln–West Ham 33 vs32 shots remains withheld at event-derived domain (not fabricated). 9326 derived rows,202 feature rows, all 606 original hash tuples unchanged, DB integrity ok. 11/11 unit/regression tests pass in staging and deployed root, version 0.1.1-experimental for all 101; no active pilot process or recurring collector. Published only isolated /opt/capitale-stats-v2 root files and DB after checking old pilot inactive and WAL checkpoint, no existing production STATS/SXF/Software changes, no personal PC. Hashes core 7f0492d500b15087f66e2e2771adceca6caf9da470eb340d8ada5744a3b5243e; derive e61483a28014aac3e2bb0a792fc487dec21d0f046b2f5bbf4a6fd3c527c62207; profiles a6f9e391318a24ae4989ac7f0b5fc4de7869e27d31c099a98dadd0b2eae0844e; run f961081a200726e5131e2f1e603211174a5a609b8571d213b5e2843fa3a2ae45; quality_retry 2698ae91dd3a84d241f1e69d938c617bf8c4f55328143e304cb971c29068120e; test_quality 6f7b33a0e5a90b547c6d2739df6555001548874de39dc4fe04adb504d4e6178f. Still experimental; ongoing autonomous/live collection, real live advanced counter freshness, provider's sequence xG definition, independent checks, 20-league full backfill, API/Software integration and canonical source approval pending. No paid plan. 


## 2026-12-09 — STATS V2 upcoming UCL/Championship fixture and data smoke test
Owner requested adding tomorrow's fixtures; at 02:33 Turkey Dec9, checked Dec9 and Dec10; UEFA confirms nine UCL on Dec9, PitchAPI returns 9 UCL +4 Championship Dec9, zero these competitions Dec10. Real OpenAPI status default played, upcoming/all required for future fixtures; scheduled invalid 400 diagnostic, upcoming status not_started, null scores, date payload may lack date but time_utc present. Added 13 genuine PitchAPI match IDs to isolated /opt/capitale-stats-v2/stats-v2.sqlite3 with correct season and UTC, readback verified. UCL Betis–Como m_2Hvwlr, Slovan–Shakhtar m_1bwCon, Arsenal–Real m_2ATpSk, Dortmund–Inter m_3tud4E, LASK–Fener m_20P8vs, Liverpool–Porto m_2zlOGw, PSV–Atletico m_2fFtXy, Lens–Bodo m_3iox8a, Stuttgart–Lille m_1NrXcr; Championship Lincoln–Stoke m_0GwqjM, Preston–Portsmouth m_1qnWOB, Derby–Bristol m_0XOwuh, Southampton–Burnley m_0WWPIk. All 13 prematch_lineups responses saved as distinct endpoint (26 coaches and 11 starters each side, all confirmed=false; UCL predicted, Championship lastStarting11); pre-match match detail/refs checked on Arsenal/ Lincoln, stats empty and advanced no data as expected before kickoff. Current-season finished fixture lists UCL99 Championship236, each target UCL team5 completed, Championship team19, metadata persisted, not full detailed history. Imported six historical endpoints for latest Arsenal–Dortmund m_2cwDyu, PSV–Real m_3H4WRT, Lincoln–Cardiff m_4crx1x, Stoke–QPR m_32DwMl: 2 READY,2 PARTIAL, latter retry shots/stats four hashes unchanged (Lincoln count mismatch; Stoke total vs shot xG difference). All four advanced/coach/possession/PPDA/halves/momentum pass. 105 completed detailed matches total, 90 READY/15 PARTIAL, 5037 fixture metadata, 13 prematch lineups, integrity ok. No continuous scheduler/live validation, full 26-team historical backfill, site publication or canonical approval; no SXF/production changes. Display timezone UTC+1. 


## 2026-12-09 — STATS web V24 isolated PitchAPI integration
Owner noted imported 13 fixtures not visible and explicitly authorized web connection. Inspected active STATS V23 import map and legacy snapshot publisher; old UI used domesticRows from legacy SQLite and Software metadata, no PitchAPI link. On authorized smartxflow only added /opt/capitale-stats-v2/publish_web.py + pitch-panel.js: bounded read-only SQLite projection for 9 Dec nine UCL/four Championship fixtures, 26 teams, 242 current-season team-match rows (198 unique matches, initially nine detailed team rows/seven unique); separate PitchAPI tab and new fixture default, CET times, predicted/last-starting-11 coach and formation (not confirmed), metadata-only/partial/ready labels, null metrics, 18 historical metrics, sample-count averages, home/away filters and per-match 15min/score state shot-xG; Buildup Attacks count not legacy MARKSTATS percentage. Old static V23 asset and domesticRows preserved, old views still available, no backend auth/API route change, no credentials/raw payloads in new browser asset. Existing static asset delivery means projected football data is accessible as static JS; no private/admin-specific data included; commercial redisplay rights and provider definitions still pending. Versioned module publication under existing publish.lock with syntax check, index backup/atomic swap; live HTTP200 /admin/stats and asset; active admin-stats-pitch-v24-a92fc60c7160a628.js, initial rollback /opt/capitale-stats-v2/web-index-before-20261208T234115667916Z.html and intermediate backup /opt/capitale-stats-v2/web-index-before-20261208T234207385085Z.html. Initial QA hit offscreen period action, corrected to near row start; syntax check caught intermediate bracket error before publish; final actual live frontend Puppeteer mock-admin test PASS 13 fixtures, Arsenal/Dortmund and Real/PSV actual data, period detail, home/away, 19 Championship rows, 1440/390 viewport no page overflow, old WH–Middlesbrough table intact, no JS error. Unauthenticated guard tested, real admin login not available (mock only, no actual protected API access). Added backfill_web.py bounded one-off systemd unit capitale-stats-v2-dec09-backfill.service, active PID732425, 191 remaining unique current-season historical matches from target 26 teams only, recent-first, cached six endpoints, quality retry, 1.08s pacing, 1600 attempt limit, quota reserve3000, disk reserve5GB, runtime2700s, CPUQuota50%, MemoryMax256MiB, nice10, idle IO, periodic snapshots after 3/10/every20 + final, lock and fail closed on auth/rate-limit. Verified first match m_3SO8Q5 READY, six requests, remaining14264, memory14.95MB, not completed. Site refresh required for updated version. No SXF/Software modifications, no full continuous/live collector or canonical source approval. Publisher is a scoped Dec9 snapshot, not generalized future fixture/live publishing; legacy publisher coexistence needs follow-up if both write mapping. Existing crests used when available, fallback initials for missing logos. 


## 2026-12-09 — STATS V25 Football Intelligence workspace (experimental TEAM/COACH/PLAYER DNA)
Owner deferred paid tracking/shape data and requested real system with corporate premium, clear differentiated layout. Read AGENTS, ENGINEER and milestone. Verified prior bounded backfill completed 191/191,1190 API attempts, exit0, all 242 team-match rows/198 unique in selected 13 UCL/Championship fixtures have detailed data, 215 full/27 partial team rows; total archive 296 completed detailed matches (260 READY/36 PARTIAL),592 features,27382 derived,5037 fixtures. Tested real player endpoints: players returns list (not dict), advanced/players dict and players/halves dict. Added collect_player_sample.py bounded latest two matches/team, dedupe 40 unique matches, 118 new requests after two smoke cached, all three endpoints 40/40 each, remaining quota14627, no paid subscription. Immutable raw archive. Added dna_data.py projection by league/team/player IDs, reject duplicate player rows, preserve conflicting/missing basic stats null, use actual separate basic/advanced minutes denominators; 26 teams all two sampled matches,804 played player-match records,482 unique player IDs, not whole season. Coach projection based on names in prematch lineup, 26 names/211 observed historical match rows, club/league/season grouping, no exact identity/appointment dates/trophies claim; coverage not complete career. Added dna-workspace.js and updated publish_web.py with separate match center (season/5/10 and venue comparison 20 raw metrics, sample counts, no calibrated score), TEAM DNA (results, group metrics, 15min shot xG and exposure-pooled score state excluding dismissals), COACH DNA (current scope/all observed, win%/3-1-0 PPG, formation and first/last observations per club/season/competition), PLAYER DNA (search and select, totals/per90 with metric-specific minutes, basic/advanced separate, historical/halves), and existing archive. Premium navy/white/copper, distinct nav, retained legacy views and original database, no new tracking, no causal player-absence calculation or similar opponent model beyond existing experimental profile code. All work on authorized smartxflow only, no SXF/Software or private PC. Previous scripts saved publish_web-v24.py and pitch-panel-v24.js; index backup /opt/capitale-stats-v2/web-index-before-20261209T002825738980Z.html; active live HTTP200 admin-stats-pitch-v25-4f0733231e13f58e.js. Browser actual public route, unauth guard PASS; mock admin response only (not real signed-in user), 13 fixtures, Arsenal-Real, venue/period filter, Arteta/Mourinho profiles, Ødegaard search/advanced/halves, Lincoln 19 match rows, archive, 1440/390 all five views no overflow, legacy PASS no JS errors. First mobile QA timed out because click after viewport change not centered; rerun with scrollIntoView and hit-test passed all. Screenshot desktop visual review. 11/11 regressions and SQLite integrity ok. Projection fixed Dec9 fixtures (13), current season selected competition not complete all domestic/UCL cross-league history; no continuous ingestion/live freshness verification, canonical source permission or commercial redisplay clearance. Scope next: full player/coach domestic and multiseason history, generalized date/fixture publisher, license, real live counter testing and player impact/matchup similarity evidence with enough samples, not implemented by this turn. No automatic purchase or new recurring service.


## 2026-12-09 — STATS V26 flat dark terminal, unified history and domestic expansion
Owner rejected V25 fragmented old/new screens and mockup-only response; explicitly requested actual website deployment with flat, simple dark design, no noisy background/filler. Read AGENTS/ENGINEER/source policy and milestone. On authorized smartxflow only created terminal_data.py, terminal.js, publish_terminal.py, cache_terminal_logos.py, backfill_domestic.py, qa_v26.cjs. V26 rebuilds from preserved V23 legacy source, retains sortable paired table and filters, defaults to history Stuttgart–Lille, date-filtered fixture list, compact hero/last-10 available same-provider comparison, separate matches/team/coach/player navigation, advanced columns toggle, hides entirely unavailable buildup column; distinguishes legacy MARKSTATS percentage from PitchAPI count; merges reviewed legacy and PitchAPI rows by date/canonical normalized home/away and exact score, retains legacy on conflict, uses separate source labels, no raw provider credentials. Modal on historical row opens actual score/paired stats/halves, validated shot coordinates and xG, 15min/score/goal windows and recorded lineups; Escape closes without losing table filters. Legacy old-only fixtures remain accessible via date selection (AEK 23 rows verified). Flat charcoal panels, blue selections, restrained gold selected metrics; corrected dark opponent text/competition labels after screenshot review. Local logo manifest /team-logos/stats-pitch-logos.json uses existing verified local paths or actual provider team IDs/CDN images cached under existing logo directory; 204/204 target/opponent logos resolved, all 26 upcoming team crests rendered. No other site pages, Software or SXF changes. Live initial V26 asset admin-stats-terminal-v26-f19708e67ab39e53.js; backup /opt/capitale-stats-v2/web-index-before-v26-20261209T005555493227Z.html; latest manually tested asset admin-stats-terminal-v26-e965e2b41db00338.js; subsequent bounded backfill refreshes versioned asset. Live HTTP verified; real admin session unavailable, unauth guard plus mock-admin Puppeteer test PASS, Stuttgart 17 all 12 domestic+5 UCL, Lille 18 all 13 domestic+5 UCL, 29 baseline/35 advanced columns, 46 shot dots real Elversberg-Stuttgart, modal/escape/side/league/filter, team/coach/player navigation, desktop 1670/1440/mobile390 no body overflow (table internally scrollable), old AEK 23 rows, no JS errors. SQLite integrity ok. Scope: 491 team-match rows across 26 clubs from available 2026/27 or Norway 2026 catalog; pulled additional Austria and Slovakia fixture lists; no Ukraine domestic or local cup coverage in this catalog. Bounded service capitale-stats-v2-domestic-dec09.service (CPUQuota50%,256MiB memory,nice10,idle IO,3000s limit, quota/disk reserve, six cached endpoints/quality retry, periodic publication only when V26 active) initiated 230 unique missing detailed domestic matches prioritizing Stuttgart/Lille. At verified checkpoint 55/230 processed,356 API calls, active memory36.8MB; DB projection 491 rows:273 READY,40 PARTIAL,178 metadata-only; Stuttgart15 READY+2 PARTIAL, Lille15 READY+3 PARTIAL; Shakhtar only five UCL because Ukraine league absent. Full domestic detail still in progress; periodic refresh uses actual persisted data, no recurring scheduler or paid API purchase. No fabricated missing data, no claimed full-season player/coach careers or confirmed live coverage. Existing role source approvals remain pending.


## 2026-12-09 — STATS V27 compact comparison/period/modal corrections and coverage audit
Owner reported missing match data and supplied six UI screenshots showing horizontally clipped first/second halves, overwide comparisons and difficult tactical tables. Audited running V26 domestic backfill and real Cardiff–Lincoln raw halves: all seven requested metrics actually present, CSS/layout was clipping numeric columns. On smartxflow preserved terminal-v26.js and publish_terminal-v26.py, created terminal_v27_parts.js and updated terminal.js/publish_terminal.py. Symmetric home blue/away muted copper comparison, separate attack/defence/style groups, last5/10/season and venue filters, same-source recent match window including missing matches (no silent substitution), metric sample counts; compact top comparison. Modal mirrored values plus single five-column half table (metric, both clubs first half, both clubs second half), scoped fixed-layout compact CSS prevents global table min-width conflicts. Tactics six paired xG bars and compact score-state table, venue/period filters and explicit low exposure (<30 min) annotation; historical shot xG versus match xG distinction retained. History coverage line counts complete paired baseline metrics, fixture green only if both complete, amber partial, gray absent; no fabrication or silent removal of score-only rows. Actual live publication admin-stats-terminal-v27-de0983dff98c44f2.js, initial rollback /opt/capitale-stats-v2/web-index-before-v27-20261209T010345575827Z.html; existing bounded backfill publisher accepts V27 and continues atomic version refresh. QA qa_v27.cjs passed unauth guard, mock-admin browser Cardiff–Lincoln first-half xG1.31/.57, second .27/1.38, all seven half metrics; 1440/390 half table width944/322 no horizontal scroll, actual all four numbers visible; Lens–Bodo comparison groups, season filter and tactics team switching, 1440/390 tactical no table/body overflow, no JS errors. Screenshots inspected. 11 regression tests passed, SQLite integrity ok. Final checkpoint: 491 team-match rows,321 READY/56 PARTIAL/114 METADATA_ONLY,328 unique detailed target matches; domestic unit active 118/230 processed,775 API calls. Not all data complete, missing source coverage (Ukraine and cups) remains, no paid plan/other system changes; real signed-in admin session unavailable. Existing backfill refreshes snapshots, no new recurring job or promises of completed data.


## 2026-12-09 — STATS V28 recent-three filters and first-visit clarity
Owner requested Son 3 and clearer first-time usability. Implemented on authorized smartxflow only: backed up terminal-v27.js, dna-workspace-v27.js, publish_terminal-v27.py; added recent-three actual match window to comparison, tactics and team profile; explicit period/venue/team labels, comparison venue scope spelled out (home team's home, away team's away matches), team names and coverage counts, per-category team-color legends, expandable metric glossary and hover definitions, concise history instruction and labeled team/match-type/competition controls, sidebar status key, two-line tab names/descriptions. Removed duplicate mini comparison outside history, compacted match header there. No prediction or data methodology change; existing paired history preserved. Published live admin-stats-terminal-v28-7cac5abf24b9e550.js, rollback /opt/capitale-stats-v2/web-index-before-v28-20261209T011649786010Z.html; bounded backfill publisher accepts V28. QA qa_v28.cjs PASS against live page with mock-admin only: Betis–Como 3/3 each comparison and no duplicated panel, glossary opens, Betis tactical 3/3, team profile exactly 3 matches and xG 1.37, desktop 1440 and mobile 390 no body overflow on team page, no JS errors, unauth guard; 11 regression tests passed. Actual signed-in admin session unavailable. No SXF or Software changes. Data import not modified; latest published projection 491 team rows,419 unique match details, coverage still limited by provider. No claim of user-tested usability.


## 2026-12-09 — STATS V29 Betis alias/duplicate fixture repair
Owner screenshot showed Betis–Como with Betis 0/0 and no kickoff, despite prior correct archive. Read-only database projection confirmed Real Betis t_0HSzvM 20 detailed historical matches (15 READY,5 PARTIAL), Como t_0oXTvZ 19 (17 READY,2 PARTIAL); provider fixture m_2Hvwlr intact. Root cause reproduced by short-name Software fixture lacking provider identity: Betis was not mapped to Real Betis, creating duplicate selectable fixture without archive/time. Added explicit aliases Betis/Real Betis Balompié and unaccented variant, deduplicate initial and fetched fixture lists on normalized date/home/away, prefer PitchAPI fixture so IDs/kickoff/lineups remain intact. No database modification or deletion. Backup terminal-v28.js and publish_terminal-v28.py; V29 live asset admin-stats-terminal-v29-89b0af30afb495f0.js, rollback /opt/capitale-stats-v2/web-index-before-v29-20261209T011911056336Z.html; existing bounded publisher accepts V29. QA qa_v29.cjs PASS against live route with mock admin and three short/full-name Software rows: exactly one Betis–Como fixture 18:45 CET, 20/19 table rows, lineup retains Pellegrini, no JS errors. Actual signed-in Software response unavailable, tested reproduction rather than authenticated session. No SXF/Software changes. Other unknown name variants may still require explicit mapping; no fuzzy matching.


## 2026-12-09 — STATS V30 canonical team identity registry and system audit
Owner explicitly requested one standard display name/identity and one fixture, followed by system audit. Added owner-approved STATS identity contract to AGENTS.md, verified commit 0b3f5e7812919d92f96f76f84c125d0ff399de27. On authorized smartxflow only: team_registry.py, persistent team_registry.json, identity_ui.js, updated terminal.js, terminal_data.py, publish_terminal.py; previous V29 backups retained. Registry uses actual provider IDs, reviewed legacy FotMob IDs and explicit normalized aliases; name-only legacy observations provisional, cannot admit new Software fixtures. 244 provider identities + 85 observed legacy-name identities =329 registry entries, 34 legacy FotMob IDs mapped,434 normalized name keys. 255 identities have verified local crest paths; all 26 target clubs and their current provider historical opponents covered; 74 broader registry entries lack local crest. Standard display names and IDs used by history/fixture/logo lookup; dedupe by exact date and team IDs, provider fixture preferred, conflicting time/competition, unknown or same-team fixtures held in visible in-browser review list, no fuzzy matching. Actual source fixture IDs retained. Publisher rejects alias collisions, unapproved identity drift, missing/duplicate provider team/fixture references, mismatched historical IDs/venue, and conflicting historical scores. Full DB 5229 fixtures,244 teams,0 duplicate date/team fixture keys,0 orphan references,0 same-team games,0 raw provider team-ID mismatch, SQLite integrity ok. 177 cross-source historical overlaps,0 score conflicts. V30 published admin-stats-terminal-v30-0e0eefac7b568b79.js, latest rollback /opt/capitale-stats-v2/web-index-before-v30-20261209T012636869437Z.html; later strengthened server-side publication gate --check PASS, no UI difference. QA qa_v30.cjs PASS twice: unauth guard, mock-admin 26 injected alias fixture variants plus 4 deliberate invalid/conflicting rows correctly held for review, exactly 30 fixture list entries, all 26 actual target team histories and header crests, no duplicate history match IDs, Betis20/Como19, Son3 each3/3, desktop1440/mobile390 no body overflow, no JS errors. 11 regressions PASS. Actual authenticated Software payload not accessible, mock integration verification only; future unknown aliases require review and visible queue currently session-local, not persistent backend inbox. No claims of universal perfect matching; Software/SXF source ingestion untouched, STATS-only implementation. Domestic bounded collector 230/230 finished success, total DB 526 detailed historical (435 READY,91 PARTIAL), target 440 unique detailed matches/491 team-match rows (406 READY,85 PARTIAL,0 metadata-only). All 19 checked baseline paired metric fields non-null on all491. Target unique-match reconciliation flags: xG66,shot counts14,score path20,momentum17; score_state domain29; overlapping. Corrected green status to require READY as well as baseline coverage, partial count visible. Player samples only2 matches/team, coaches incomplete career, zero live snapshots; missing Ukraine/domestic cups outside provider catalog; no automatic collection schedule or paid plan. Remaining: review actual new Software names, broaden approved identity mapping, resolve upstream discrepancies, player/coach collection/live validation, cross-system ID migration separately if authorized.


## 2026-12-09 — STATS V31 historical coach-change divider
Owner requested a compact TD Değişikliği bar between matches when recorded coaches change. Implemented in terminal.js and publish_terminal.py on authorized smartxflow; V30 backups retained. Compare chronological consecutive nonmissing coach records from full pre-cutoff history (not filtered subsets); normalize accents/case and explicit Gnégnéri Yaya Touré/Yaya Touré alias, canonical Emre Belözoğlu/İsmail Kartal/Niko Kovač spellings. Render full-column muted amber divider with old → new coach and observed date interval, not official appointment date; one-match departure/return flagged as potentially temporary. Preserve filters, omit separators under non-date sorting, no inferred change across unknown coach data. Actual Derby Oct24 Sheffield United m_2Ojcy6 and Oct31 Millwall m_4S9a9k both confirmed lineup coach John Eustace, so no unsupported divider there. Published V31 asset admin-stats-terminal-v31-24ee4d96f0a16c08.js, rollback /opt/capitale-stats-v2/web-index-before-v31-20261209T013129617418Z.html. qa_v31.cjs PASS using mock admin: Lincoln two actual boundaries (Tom Shaw→Shaun Pearson 24–28 Nov, Chris Cohen→Tom Shaw 19 Sep–10 Oct), 29/29 column span, ascending and descending chronology, nondate sort hides, Derby no false change, Slovan alias no false change, Arsenal two temporary Arteta/Stuivenberg observations, desktop/mobile no body overflow, zero JS errors. 11 regressions PASS. Provider lineup names do not prove official appointment or distinguish all interim roles; not externally verified. Real authenticated session unavailable. No database/SXF/Software changes.


## 2026-12-09 — STATS V32 shot map redesign (implemented)
Owner explicitly requested actual live STATS page edit, no generated mockup, readable xG inside each shot bubble. On authorized smartxflow updated terminal.js, terminal_data.py, publish_terminal.py; shotmap-v32.js contains new component/layout, V31 backups retained. Separate attacking half-pitches in all-teams view, larger single-team view, full pitch if a real long-range shot falls outside attacking half. Result color based on raw event_type and is_blocked (blocked takes precedence over AttemptSaved; Goal green, saved blue, blocked orange, post purple, miss gray; unknown separate). Two-decimal Turkish xG inside bubbles, minimum readable radius with increasing xG, deterministic collision avoidance with leader lines and true source coordinate anchor; no raw coordinates changed. Keyboard/click shot detail, team/half/result/high-xG>=.25 filters, match xG separately labeled from selected shot xG sum, collapsible shot list; no big chance inference, no invented data. Existing quality gates and own-goal exclusion retained. Published admin-stats-terminal-v32-0164c1da36897377.js, rollback /opt/capitale-stats-v2/web-index-before-v32-20261209T014714138586Z.html. Geometry test 12,373 projected shot markers across all available historical details: 0 overlap and 0 fallback overflow for full per-team sets. qa_v32.cjs PASS against live route with mock admin: Middlesbrough–Derby m_4DDm4C 16/16 and 6/6 labeled shots, match xG 1.40/0.48, shot selection, team, goal and half filters, dialog fits desktop1440/mobile390, no JS errors. 11 regression tests pass, identity gate unchanged. Actual authenticated session unavailable; no database/SXF/Software or provider-quality changes. User's requested implementation is on live site; no standalone generated image.


## 2026-12-09 — STATS V33 reversible PitchAPI quality normalization (implemented)
Owner approved temporary local repair and durable tracking so provider fixes can replace workarounds. Public support issue https://github.com/pitchapi/sdk-python/issues/4 (created 04:41 TSİ, zero replies when checked); not a provider-side resolution. AGENTS.md source-quality normalization v2 added and verified at commit 9a031c9433b9c15856c6f7807f57b05e7840ce7c. On authorized smartxflow /opt/capitale-stats-v2: core version 0.2.0-quality-v2; derive.py uses quality_normalization.py; raw source stays intact, quality_revision stores checks and input hash revision, provider_quality_issue records OPEN / LOCAL_NORMALIZATION / BLOCKED_BY_SHOTS / SOURCE_RESOLVED, with first/last dates and support URL. Pre/post-goal convention requires unique complete final-score path; prior adjacent-minute same-player fix retained; new same-clock cross-player duplicates require unique matching goal shot and one-to-one corroboration of all scoring shots. 17 Slovak post-score matches and 3 duplicate/conflicting-scorer matches (m_2fv7yB, m_11MHyk, m_4VkOJv) repaired. Same-ID identical shots only, no eligible fixes among 14 current shot mismatches; don't infer missing shots. Match xG and sum of shots kept separate; 66 original flags =52 actual unresolved comparable differences +14 blocked by count conflict in current 440 target matches. Momentum missing 17, net shot intensity fallback available for 12 of those, not called momentum; remaining 5 withheld because shot counts fail. Target 440 unique matches: score path 20->0 failures; score-state usable in 426/440 vs411/440; full ready 359->362, partial81->78; union unresolved four checks 81->78. All 526 detailed DB matches rederived; global ready435->438, partial91->88. Stage rehearsal and actual migration no regressions in four reconciliation booleans. Raw metadata fingerprint unchanged 49aa788369240e185ed00bef45da270d0c2d8493e6b4ef7630131528897abd67, 3289 raw rows, 526 quality revisions, integrity ok. Backups of scripts and stage rehearsal DB in quality-v2-backup. quality_recheck.py defaults dry-run, bounded --limit 10 (max100), --apply required for network requests; includes local normalized and open issues, archives fetched candidate payloads, stages in temporary DB, holds regressions/empty replacement, guards pointer drift, atomic promotion/rederive, source-corrected issue closes without carrying previous repair. Existing retry code remains for ingest, no recurring schedule. Synthetic regression tests verified acceptance of corrected post-to-pre source and rejection of empty replacement; no actual new upstream revisions fetched in this turn. 11 existing +6 new tests pass. STATS V33 asset admin-stats-terminal-v33-9e7509f273d7dac9.js, rollback /opt/capitale-stats-v2/web-index-before-v33-20261209T104221786811Z.html. Modal quality disclosure and separate 15min net-shot column; existing shot map QA pass on live route using mock admin, no actual authenticated session. Identity gate unchanged. No changes to SXF/Software, player archive/live capture remain unfinished. Next: inspect PitchAPI #4 reply, manually recheck relevant sources after provider changes, validate and republish; pursue unresolved xG definition/shot coverage, never force equality or synthesize momentum.


## 2026-12-09 — STATS-only Contact Us exclusion (implemented)
Owner requested removing floating Contact Us from STATS only. On authorized smartxflow published /capitale-contact-widget-v3-stats-exclusion-20261209.js via atomic index update under existing publish lock. Exact /admin/stats route (trailing slash normalized) hides widget host and closes panel; other routes retain existing contact functionality. Existing route-change observer retained. Backup /opt/capitale-stats-v2/index-before-contact-exclusion-20261209T104954Z.html. Node syntax check and live direct-route browser QA PASS: /admin/stats and /admin/stats/ display none; /admin/software and / display block. No authenticated session tested, no data or other route design changes.


## 2026-12-09 — STATS V34 history table readability and compact filters (implemented)
Owner requested readable advanced columns, more minimal premium team/competition/possession filters, visible active sort. On authorized smartxflow updated terminal.js and publish_terminal.py, retained V33 copies. Explicit minimum pixel width budget per column (48 numeric, 62 percent, 58 passes; wider date/match/competition); scroll inside table rather than shrink or clip, no page overflow. Removed inactive sorting arrows; active header/group and exact sorted column blue background, active direction and metric status above table, reset to date descending when advanced sorted metric hidden. Smaller crests and compact low-contrast segmented filter controls with selected underline; renamed possession bands without equating low possession to reactive intent. Sticky cloned header rebuilds when advanced mode changes. Published admin-stats-terminal-v34-bcc998eb8059e317.js; rollback /opt/capitale-stats-v2/web-index-before-v34-20261209T105547239281Z.html. qa_v34.cjs PASS on live route mock admin: Lincoln 35 advanced columns at 1920/1622/1440/390px, 2104px table with local horizontal scroll, zero clipped numeric labels/header buttons/date cells, no body overflow, coach bars 35/35, Field Tilt correct descending/ascending and entire selected column highlighted, reset on hiding advanced, no JS errors. Identity gate PASS, 26 teams/491 rows/440 details unchanged. Actual authenticated user session not available; no data or other page changes. Horizontal scrolling intentionally used to preserve legibility.


## 2026-12-09 — STATS V35 history header simplification (implemented)
Owner requested removal of unnecessary text in history controls screenshot. Removed duplicate history instruction and sort/scroll explanation strips; reduced team summary to team name, match count and G/B/M; moved coverage detail to title and visually hidden accessible text, preserving modal quality disclosure. Filters, sorting arrows/highlights and horizontal scrolling remain functional. Published admin-stats-terminal-v35-80185a11ade0c6a6.js; rollback /opt/capitale-stats-v2/web-index-before-v35-20261209T105805149442Z.html. Identity check and existing qa_v34.cjs PASS on live mock-admin route across four widths, sorting, no numeric clipping or body overflow. No data changes or real authenticated session test.


## 2026-12-09 — STATS V36 desktop fit-all history table (implemented)
Owner explicitly rejected V34 horizontal scrolling on desktop and requested narrower sidebar and optimized empty space. Updated terminal.js/publish_terminal.py on authorized smartxflow; V35 copies preserved. Desktop >=1200px uses percentage widths with compact date/result/match/score/competition columns, smaller crests, no empty inactive sort arrow spans, tighter cell padding, sidebar170px (148px at 1200–1450), full-width table without forced minimum. Full values and all columns retained, wrapped names, active blue sort highlights. Below1200px retain local horizontal scrolling and 1.45x minimum width to preserve legibility (initial mobile clipping corrected). Published admin-stats-terminal-v36-bfb6ac4c2577672e.js, V35 rollback /opt/capitale-stats-v2/web-index-before-v36-20261209T110637102865Z.html; second V36 backup 20261209T110700913873Z. qa_v36.cjs PASS on live mock-admin Lincoln history: 35 advanced cols all fit at 1920 (1727px),1622 (1429px),1440 (1272px), zero clipped numeric labels/header buttons/date cells and no page overflow; 390px local scroll with no clipping. Coach bars 35/35, Field Tilt ascending/descending and highlight, basic reset pass. Identity gate PASS, no data changes. Actual authenticated session unavailable; not exhaustive all teams or viewport sizes.


## 2026-12-09 — STATS V37 inline first-half history layer (implemented)
Owner requested first-half statistics expanding below a clicked history row, preserving the existing table layout. On authorized smartxflow updated terminal_data.py, terminal.js, publish_terminal.py with V36 backups. FirstHalf stats projection now includes box shots; halftime score from normalized unique goal path (including own goals and stoppage before halftime), all 440 projected match scores available. Child row uses identical column grid and selected-team/rival orientation; own half data and half-only per-100-pass ratios, G/B/M, score, KG and 2.5 goals; PPDA/buildup/direct attacks/field tilt and missing provider values show em dash, never use full-match substitutes. Row click or Enter/Space toggles one child row, original score button and child detail link preserve modal access. Existing sorting, filters, coach bars and desktop fit retained; child stays attached to parent, filter/team change clears expansion. Published admin-stats-terminal-v37-46eea5c827d3cca1.js; rollback /opt/capitale-stats-v2/web-index-before-v37-20261209T111212851287Z.html. qa_v37.cjs PASS using live mock-admin route: Stuttgart away at Elversberg m_2R6XdR halftime 3–0, xG selected1.26/rival1.88, PPDA unavailable; 35/35 aligned columns and no numeric clipping at 1920/1622/1440/390; desktop no horizontal scroll, mobile unchanged; expand/collapse and modal access verified, no JS errors. No database or raw source changes, no authenticated user session tested.


## 2026-12-09 — STATS V38 dedicated halftime toggle and neutral inline layer (implemented)
Owner rejected row-click expansion and heavy blue halftime styling; requested original match modal on row click and a dedicated IY toggle. Restored row-click/keyboard modal, added compact İY button with chevron inside existing match column, stopPropagation and aria-expanded; no new columns. Inline halftime row now neutral charcoal with subtle warm accent, concise İlk yarı / 45′ label, removed redundant detail link/source label and inherited sorting highlight; unavailable metrics remain muted em dash. All original columns and data unchanged. Published admin-stats-terminal-v38-1a97e09362c8085e.js; rollback /opt/capitale-stats-v2/web-index-before-v38-20261209T111547306291Z.html, source backups terminal-v37.js and publish_terminal-v37.py. Identity gate PASS, qa_v38.cjs PASS on live mock-admin route: dedicated toggle opens/closes child without modal, row click opens modal, exact halftime data and 35-column alignment at 1920/1622/1440/390, no numeric clipping or desktop table overflow. No raw/db changes, no actual authenticated user session tested.


## 2026-12-09 — STATS V39 result column and independent halftime toggles (implemented)
Owner requested G/B/M beside score/competition and simultaneous open halftime rows. On authorized smartxflow updated publish_terminal.py: first five columns date, match, score, result, competition; parent cells mapped by data-stat key rather than position, child and header share same column definitions. Expansion uses independent match-ID Set; one toggle no longer closes others, reset on team/venue/history change retained. Published admin-stats-terminal-v39-4597a2a42511a4a1.js; rollback /opt/capitale-stats-v2/web-index-before-v39-20261209T111853505015Z.html, V38 source backups retained. qa_v39.cjs PASS live mock-admin: two simultaneous expanded rows, independent close, exact header/parent/child order, modal access, 35 aligned columns at 1920/1622/1440/390, no numeric clipping or desktop overflow. Identity gate PASS, no source/data changes. Actual authenticated session unavailable.


## 2026-12-09 — STATS V40 dedicated halftime column (implemented)
Owner requested a more polished IY control in its own column. On authorized smartxflow updated publish_terminal.py and terminal.js: separate non-sortable İY column after competition, compact bordered toggle with distinct open/closed states, reclaimed previously reserved space from match column, adjusted group spans and metric-pair separators; blank corresponding cell in first-half child row. Original metric and match column ordering retained, independent multi-open state and row modal retained. Published admin-stats-terminal-v40-58299695ca85aa6a.js; rollback /opt/capitale-stats-v2/web-index-before-v40-20261209T112055069918Z.html; V39 source backups. Identity gate PASS and qa_v40.cjs PASS on live mock-admin route: correct separate column/header, six match-info columns, 36 aligned advanced columns, multi-open/independent close, modal, exact sample half values; no clipped numeric cells or desktop overflow at 1920/1622/1440; mobile local scroll retained. No source or database changes, no actual authenticated session tested.
