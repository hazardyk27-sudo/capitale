# CANLI — Milestone
ACTIVE ROLE v1.0 | 2026-12-12
CANLI'nın teknik kararları, gerçek deneyleri ve açık işleri; geçmişi silme, eski sürümü superseded olarak işaretle. Ayrıntılı tarihsel kaynak: history/analyst-live-handoff-2026-12-12.md.

## 2026-12-11 — Manuel V1.5 + Attack V3 (EXPERIMENTAL)
İki tarafın kronolojik oyun mekanizması, tekrar eden tehlike, skor sonrası rejim, son 15/10/5, possession ve şut türü/raw xG tablosu. Tek duran top veya toplam xG ile seçim yapma. V3 46 canlı exportta unknown 671/1134→315/1134; 11 manuel regresyon ve yapısal testler geçti. Bu kapsama artışı, bağımsız sınıflandırma doğruluğu veya gol tahmini başarısı değildir. Şutsuz tür ve duplicate belirsizliği sürüyor.

## 2026-12-12 — STATS tahmini geçiş xG (mevcut yayın)
Şut bazlı Pitch FastBreak proxy: 38.945 test şutu, MAE .14151 vs .16391 sabit referans; 77 lig/385 maç kalite örneği, 598 tahmin,172 unavailable,3 geçerli sıfır. Bağımsız gerçek kontra etiketi yok; ayrı sağlayıcı değeri korunuyor. CANLI yeniden deploy etmedi.

## 2026-12-12 — Goal Engine V1 ve Action Value V1 (EXPERIMENTAL)
Goal Engine: 59 maç, Dec10 eğitim33/72 pencere, Dec11 test26/63. Logloss context .94325, Pitch .96329, BSD 1.01025, hybrid 1.00945. Referans geçilmedi. Action Value: 39 maç/54.420 aksiyon, 23/16 maç split. xT kapalı possession proxy Brier .006005 vs .005467; VAEP score logloss .081320 vs .080946 constant/.079835 location; concede .031932 vs .032909 constant. SPADL tam değil, receive-time ve final revizyon sorunu, canlı başarı yok. Yayın yok.

## 2026-12-12 — Takım/rakip profili (EXPLORATORY)
34.604 takım-maç/75 lig. Altı stil boyutu: territory, buildup, direct, press, regain, deep proxy. xG MAE .5926→.5783, xGA .5998→.5776. Küçük rakip alt grupları, coach/score-state eksik, tarihsel as-of doğrulanmadı. Diğer yetkili çalışmada STATS stil radar ekranı yayınlanmış (ANALYST son devir kaydı); bu yalnız tanımlayıcı profil, tahmin başarısı değil.

## 2026-12-12 — Pitch-only değer prior (DIAGNOSTIC)
62 eğitim maç/165 pencere,43 test maç/110 pencere; 43 gol,67 none. 4.003 geçmiş takım-maç/252 takım, xT/VAEP/PV çiftleri249/275 tam. Context logloss .941346, next-side 26/43; +live .973531,25/43; +historical value .943398,28/43; +live+value .978826,27/43; +full profile .984981,27/43. Genel iyileşme yok. Dec11 tekrar kullanıldı, bağımsız test değil; arşiv revizyonu as-of doğrulanmadı. /var/tmp/capitale-pitch-prior-diagnostic.py ve .json. Üretim değişmedi.

## 2026-12-12 — CANLI rolü oluşturuldu (ACTIVE)
Kullanıcı bağımsız canlı uzmanı, özel sohbet.md, milestone ve sistem dosyaları, yeni sohbette “sen canlıcısın” başlangıcı istedi. Geçmiş ANALYST kayıtları korunarak CANLI kapsamı devralındı. Dokümantasyon kurulumu; yeni model, otomatik servis veya production deploy değil.

## Sıradaki çalışma (PROPOSED, NOT IMPLEMENTED)
1. Kaynak kalitesi, receive-time ve gol etiketleri; ayrı Pitch-only/BSD-rich setleri.
2. Takım normaline/rakip ve skor state'e göre canlı sapma. Geçmiş xT/VAEP/PV prior, canlı ölçüm değil.
3. Goal Engine V2: ilk gol hazard + koşullu ilk gol tarafı; ablation, referans, kalibrasyon.
4. Dec11 artık geliştirme; yeni dondurulmuş kronolojik holdout. Kapsam, belirsizlik ve başarısızlık dahil. Production için ayrı onay.

## 2026-12-12 — Game State & Reaction (owner priority; PROPOSED implementation)
Goal Engine V2 için maçın gidişatı ayrı araştırma boyutu. Mevcut skor tek başına yetmez: eşit/önde/geride, gol farkı, dakika, son golü kim/ne zaman attı, öne geçme/geriye düşme/eşitleme yolu, skor değişiminden beri süre, kart/personel değişimi. Geçmiş skor durumuna göre takım ve rakip üretimini dakika maruziyeti başına ölç; xG/xGA, şut ve açık oyun/duran top ayrımı kaynak izin verirse; rakip gücü, saha, dakika, coach ve kart kontrolü; az örnekte shrinkage. Gol öncesi/sonrası 5/10/15 pencere ayrı, gol sekansı hariç, sonraki rejim değişiminde sansür; yalnız AS_OF'a kadar mevcut kanıt. Pitch arşiv derived score_state/goal_window ve MI states/reactions önce kapsam/kalite açısından denetlenecek. BSD zengin sekans ek katmanı, WS+ olmayan maç için Pitch-only. Önerilen ablation: statik context → geçmiş score-state prior → score-path/reaction → canlı sapma; aynı örneklemde iki aşamalı V2 ve taze kronolojik holdout. Bu bir araştırma tasarımı; başarı, eşik, ağırlık, uygulama veya yayın iddiası yok.

## 2026-12-12 — WS+ goal-preceding sequences (EXPLORATORY retrospective)
31 fixtures screened, strict 10/23 goals/17,183 actions, 274 fixed-grid team windows/17 first-goal positives. Expanded separate verified event sample 80/104 goals across25 fixtures (21 ambiguous/unmatched,3 own goals). Median observed terminal run 12s/3 passes,22 wide-central links including restart origins,33/71 known starts own half; 67/73 nonpenalty central finishes. Strict shot conversion wide-central 7/47 vs16/192; no observed restart subset5/22 vs5/110; no causal or future prediction claim. 20 covered strict pre-run goal windows:11 had no earlier shot,10 neither earlier shot nor supported box wave; fixed-grid prior shots/high regain/vertical proxies did not demonstrate robust leading signal. Score states descriptive only, no exposure adjustment. Detailed result and hashes in sohbet.md; actual isolated scripts/results /opt/capitale-stats-v2/research/goal-preceding-20261212/. Next: pre-shot lane repetition/transition and score reaction with receive-time matched controls and fresh chronological validation. No production change, no validated model.

## 2026-12-12 — Corrected two-day WS+ sample (Dec10–11 TSİ)
User corrected dates. Read-only V3 replay 71 captured matches,234 final reconciled goals,183 uniquely matched WS+ goal sequences across63 matches;45 unmatched,6 own goals excluded. Fast24,direct20,set18,counter5,press candidate1; remaining labels and day breakdown in sohbet.md. Unknown40; restart origins separately preserved. New results /opt/capitale-stats-v2/research/goal-preceding-20261210-11/goal-route-expanded.json. This supersedes date scope for current count comparison only, not an updated live accuracy test. No production changes.

## 2026-12-12 — STATS fixture continuity / identity media repair (deployed, owner authorized)
Calendar midnight gap fixed using final live-engine fallback until durable archive catches up; Dec11 Pitch fixture count1→49, 31/31 captured identities verified in staged calendar. Exact BSD canonical media aliases, fetch header timeout, source and versioned bundle deployed. Stage/live browser QA passed for Bolton and Udinese BSD boards and both team logos, Hull/Tottenham native crests. Intercepted auth, real read API/published bundle; user session and all tabs untested. Archive guard retained, no collector/DB/model changes. Backup/rollback: /opt/capitale-stats-v2/fixture-continuity-20261212. See sohbet.md.

## 2026-12-12 — Grouped STATS performance table (deployed, owner authorized)
Three normal metric groups, paired team/opponent, omitted normal metrics moved to advanced, second half then first half expansion. Read projection exposes validated full xT and provider half setpiece xG; no invented half advanced values. Stage/live QA PASS on Elche, alignment and mobile horizontal scroll verified; auth intercepted, user's session untested. Backup /opt/capitale-stats-v2/grouped-history-20261212. No collection/model/DB mutation.

## 2026-12-12 — Independent team history for BSD-only fixtures (deployed, owner authorized)
Separated verified archive club IDs from fixture identity; removed blanket native UI history block, actual BSD result/H2H fallback, explicitly labeled prior-season fallback for native current-empty. Stage/live QA PASS Hull/Spurs, Feirense, Amiens, Bolton regression. Native Dec12 coverage 2 both/5 one/50 neither of57; true data/identity gaps remain, not fabricated. Backup /opt/capitale-stats-v2/native-team-history-20261212. No DB/collector changes; read service active. See sohbet.md.

## 2026-12-12 — Goal Engine V2 initial state-sensitive diagnostic (EXPERIMENTAL)
Actual isolated two-stage test, train105/275, partial Dec12 holdout14/30 with7 goals. V1 context loss .735068 vs V2 context .736632, raw live .752183, state .691700; state Brier .376525, conditional side5/7 vs V1 3/7. No >=.60 goal signals. Small sample, state completeness12/30, 19 final/score conflict matches,207 uncertain windows; live counter semantics and archive prior as-of unverified. Dec12 partial holdout consumed. No publication. Files /opt/capitale-stats-v2/research/goal-engine-v2-20261212; see sohbet for hashes and caveats.

## 2026-12-12 — WS+ first and commentary-aware reading (ACTIVE manual protocol; experimental evidence helper)
Owner approved WS+ priority. Raw livedata commentary/situation + action coordinates/clock supporting interpretation, not independent labels. Isolated as-of prefix helper audited on three Dec11 35min prefixes:1009 unique supported,795 unmatched,166 ambiguous,10 ineligible,16 duplicate. Revision and actor-side caveats; no proven prediction uplift. Method/source policy updated. V2 remains research, no production deployment. /opt/capitale-stats-v2/research/ws-commentary-v1/.

## 2026-12-12 — WS+ mechanism denominator and shot feature audit (EXPERIMENTAL)
59 matches135 prior windows; old open-chain xG severely restricted, 262 near-duplicate exclusions across windows. Receive-time reconciliation and all retained shot features diagnostic: old action loss1.010249 -> .941936 vs context .943251; conditional side9/23 ->12/23, context11/23. Not fresh holdout, different shot feature definitions, Brier not superior to context. Sustained threat5/19, no-exit5/17, shotless7/48; unstable across days. No calibrated signal rule or deployment. Files /opt/capitale-stats-v2/research/goal-mechanism-v1/. See sohbet for limitations.

## 2026-12-12 — Six-component goal mechanism study and frozen candidates (EXPERIMENTAL)
Implemented and tested 69 matches157 windows, Dec12 10/22 baseline .941419 vs persistence .929552/reaction .912685/all .925439; side5/8 baseline/persistence/reaction vs2/8 all. Small reused temporal test, no demonstrated side improvement; full tactical vulnerability/intent and commentary predictive value unverified. Frozen baseline/persistence/reaction/persistence_reaction on all69 matches for new disjoint test. /opt/capitale-stats-v2/research/goal-mechanism-v2/. No deployment; see sohbet for coverage and exact metrics.


## 2026-12-12 — Nihai CANLI rapor şablonu H (ACTIVE, owner approved)
Kullanıcı Pisa–Ascoli 13' örneğini yeniden ve açıkça zorunlu format olarak verdi. Metodoloji H, önceki E/F/G sunumlarını geçersiz kılar: tek maç başlığı, 2–3 cümle, üç sütunlu maç geneli hücum xG tablosu (kanat organizasyonu ve belirsiz ayrı), ardından ayrı Gol adayı, Neden ve gerekiyorsa PAS satırları. Örnek tam olarak metodolojiye eklendi. Varsayılan 10 maç dakikası ufku ve kaynak/analiz kuralları korunuyor; bu yalnız çıktı biçimi değişikliğidir, model veya üretim değişikliği yok.

## 2026-12-12 — Commentary numeric ablation and manual forecast ledger
69 matches157 reused windows. Dec12 base .941419 / reaction+persistence .914775 / plus numeric commentary .916083; conditional side5/8,5/8,3/8. No proven gain, qualitative WS+ remains primary. 106/157 complete commentary features. Research ledger append-only API/hash-chain, 5 synthetic checks, Pisa retrospective WATCH review (not prospective success), 2 verified records. No automated settlement/deployment. /opt/capitale-stats-v2/research/{goal-commentary-v2,canli-forecast-ledger}/.

## 2026-12-12 — Opponent-style prior and shotless sequence ablations (EXPERIMENTAL)
Actual tactical prior tested 15 leagues8272 paired team rows,31/114 team-side coverage,23/157 complete windows. Dec12 reaction+persistence .914775 vs +style .914306; Dec11 worse .980691 vs .940383. Shotless closed linked box-entry/no-retained-shot features complete107/157, Dec12 .898442 vs .914775, Dec11 worse .947196 vs .940383, conditional side unchanged5/8 on Dec12. No proven generalizable uplift. Both reused developmental windows, no deployment. /opt/capitale-stats-v2/research/{goal-tactical-v1,goal-shotless-v1}/. See sohbet for method and caveats.

## 2026-12-12 — Historical score-state prior (EXPERIMENTAL)
138 teams,5363 candidate historical team-match rows,5684 eligible score states and4006 postgoal rows. Reused157 windows; complete state37,postgoal8. Dec11 reaction .940383 -> +state .914461; Dec12 .914775 -> .914909. Historical path/venue/opponent/ingestion as-of limitations; no independent gain. /opt/capitale-stats-v2/research/goal-score-prior-v1/. No deployment.


## 2026-12-12 — CANLI son10 ve çizgi grafik (ACTIVE presentation)
Owner requested additional last10 stats and explicitly rejected bar chart in favor of line chart. Method I and startup updated: two-team last10 shots/raw xG by origin and supported box/open entry waves, then two-line rolling 5-minute raw xG plotted each minute over last10 with real clock, coverage/missing caveats. H otherwise unchanged. No production or prediction model changes.

## 2026-12-12 — Live xT pass-only approximation (EXPERIMENTAL)
20 Dec10 grid training matches,611 shots63 goals8279 linked moves809 supported losses,8859 unknown excluded; 48 cells. Dec11 downstream train63, Dec12 test22: reaction .940099 vs +xT .949853; side4/8 vs2/8. No benefit, no deployment. New normalized action quarantine boundaries honored; earlier research raw parsing can reintroduce quarantined actions, rerun required before conclusions. /opt/capitale-stats-v2/research/goal-xt-v2/.


## 2026-12-12 — Readable two-team momentum chart (ACTIVE presentation)
Owner approved the labeled two-color rolling5 step line with separate supported entry timeline. Method J/start updated; real shot arrival and expiry steps, common clock/scale, missing tail shaded, open/restart markers and short team direction. No model or production change.

## 2026-12-12 — Quarantine fix, corrected replay, disjoint validation and first prospective shadow record
Research safe parser fixes raw/normalized type mismatch and preserves quarantine boundaries; unit test passed. Replayed matched157 windows and 135 old shot windows, reran shotless and corrected downstream fits. Dec12 reaction+persistence .893770 vs base .941419, side5/8 unchanged. Separate disjoint5 matches11 windows baseline1.009051 vs combined1.070892, all side3/5, no evidence of uplift. Corrected frozen candidates saved; one-shot shadow recorded Wieczysta–Radomiak61:36 2–1, outcome pending, ledger3 verified records. Research only, no automatic service/production changes. /opt/capitale-stats-v2/research/goal-quality-fix-20261212/. Prior affected metrics superseded; see sohbet.

## 2026-12-12 — CANLI v1.1 mandatory protocol (ACTIVE, owner approved)
Owner closed current research round and requested mandatory GitHub rules. Canonical methodology K1–K5 now binding via AGENTS/role/startup/source policy/system map; per-fixture mechanism-first two-team WS+ analysis, six evidence dimensions, quality and quarantine gate, score/target separation, immutable-by-interface prediction history/settlement discipline, genuine coverage reporting, H/I/J approved presentation. Experimental models remain unvalidated; no automatic weighting, deployment or service. Incomplete tasks explicitly remain incomplete. Main methodology dbf2a6307ec582174b6f4560bb6242867034ef65, AGENTS dd2825c04b4b57982cc537fdde56f63827eeffb7; six core file writes readback verified. See sohbet.

## 2026-12-12 — Zorunlu iki bağımsız pozisyon kapısı (ACTIVE, owner approved)
Owner rejected recommendation based on one exceptional chance; K6 mandates at least two independent valid positive raw-xG positions by the same team, default current score/card regime within last15 same half (implementation choice, not user-specified), recent10/5 continuity and all K gates. Same possession/rebound/revision not multiple; no sum across teams for match goal. No automatic recommendation from threshold alone. Report all qualified candidates, no single-match cap. Documentation only; no production/model change.

## 2026-12-12 — Possession display (ACTIVE owner decision)
K7 requires verified match-to-date possession percentages for both teams in every displayed match, separate line after narrative; no inferred interval possession or missing-as-zero. Existing H/I/J, K1–K6 unchanged. Documentation only.


## 2026-12-12 — Possession field mandatory (ACTIVE)
Owner requested possession in every output. K7 and startup add both teams' match-wide observed possession in a separate short line with source clock; missing/stale explicitly identified. No inferred rolling possession or model change.

## 2026-12-12 — Kalan süre kapısı (ACTIVE owner decision)
Owner requires goal recommendations account for remaining time, explicitly no first-half goal recommendation at minute44. K8 mandatory: conservative implementation minimum5 regular minutes (40:00/85:00 cutoff), same-half full10-minute horizon only if available, distinct shorter half-end target if >=5min and all evidence gates pass; no stoppage-time assumption/override, explicit remaining time and target. Not a validated performance threshold. No production/model changes.

## 2026-12-12 — İkinci yarı üç dönemli çıktı (ACTIVE owner decision)
K9: every displayed second-half match must separately show match-to-date, second-half-to-date and last10 data, paired attack-type xG, period statistics and genuinely available possession, with half boundaries and missing coverage explicit. First-half output unchanged; prior decision and visualization rules retained. Documentation only.


## 2026-12-12 — Second-half report window (ACTIVE)
Owner requires three data windows in second-half reports: full-match attack xG, second-half-only attack xG by identical types, last10 statistics plus existing line chart. Short second-half windows labeled; no cross-half padding. K7 possession and K6 unchanged; presentation only.

## 2026-12-12 — K1–K9 compliance gate (manual, tested)
Owner requested near-complete actual compliance. Removed duplicate K7 and mislabeled K8 presentation headings from methodology/startup, preserving canonical K8 time and K9 half report. Isolated /var/tmp/capitale-live-scan/compliance/gate.py: 18 evidence fields, critical gate, current score/period/regime and freshness, K6 independently validated two positions, K8 horizon, H/I/J/K7/K9 required report slots. 14 synthetic tests passed; retrospective 237 scan rows, 0 complete gate audit. Manual invocation mandatory before SIGNAL; not integrated in production, not proof of evidence correctness. Existing ledger hardcodes600s, alternate horizons withheld until supported. Actual full analysis compliance still incomplete.


## 2026-12-12 — K10 relaxation and score-path repair (manual research ACTIVE)
Owner approved 5 completed minutes in second half instead of 10 and historical missing/partial as confidence reduction; current evidence and K6 unchanged. Isolated score_path.py separates goal scoreboard from shot quarantine, verifies BSD event transitions and Pitch observations plus unique raw goal groups; Q28/OWN_GOAL correct beneficiary, confirmed cancellation excluded. Frozen 19:07:17 sample33: 11/12 old mismatches resolved, 1 unresolved; of21 formerly not raw mismatch,17 verified and4 newly blocked by stricter path validation (including stale/conflicting score). Total verified28/33, not all solved. scan_k6.py updated and gate.py 17 synthetic tests passed; live smoke test 19:14:18 38 rows produced. Backups /var/tmp/capitale-live-scan/scorefix/{scan_k6.before.py,gate.before.py}. Historical model performance not validated, provider/collector no changes. Regime substitution policy proposal pending approval.


## 2026-12-12 — K11 three-tier reporting (ACTIVE owner decision)
Owner requests strong signal, near-strong signal and monitoring candidate, with match-goal vs team-goal targets distinguished. Only full critical gate SIGNAL; near-strong and monitor remain WATCH, no invented confidence or performance credit. PAS not detailed. Existing K6/K7/K9/K10 retained; presentation/decision labels only, no production changes.

## 2026-12-12 — CANLI VISION v1.0 (owner approved, experimental manual method)
RULE remains unchanged (K1–K11). Separate VISION method methods/canli_vision.md; role/start/source policy routing updated and verified. Four questions: goal mechanism, present game support, opponent response, conditional opportunities for both sides in next10. Pressure/transition/organized/restart, no mandatory two-shot/last5/fixed xG/substitution reset gates; history supporting only. Shared verification and report template retained. Unqualified scan default RULE pending explicit owner change. Isolated server comparison /opt/capitale-stats-v2/research/canli-model-comparison/comparison.py, SHA256 0e8e9d0246f5f067109851bb9308a147d1e1a4b5407af475717d3ee1b59662e5; synthetic matched pair, duplicate rejection, outcome and chain passed; zero actual pairs, separate prospective/retrospective reports. Manual record/settlement, no automated predictor/settlement, no validated advantage, no production changes. Next: matched comparison on >=100 windows, independent decisions, same snapshot/horizon and result labels.

## 2026-12-12 21:10 TSİ — VISION BSD-primary source policy
Owner directed BSD as live authority after discussion of Pitch delays. Scope interpreted as VISION (current conversation), RULE unchanged. Missing/stale Pitch alone no veto; BSD internal score path/unique raw goals, fresh actions, identity/period/clock and quality remain required. Fresh genuine score/period contradiction blocks; unconfirmed cancellation remains unresolved; Pitch can corroborate, stale possession omitted. Independent outcome verification unchanged. GitHub method/role/start/source policy updated and read back. Isolated /var/tmp/capitale-live-scan/vision/scan.py imports bsd_score_path.py, emits pitch_status MATCH/STALE/MISSING/CONFLICT; recheck_bsd.py revalidates BSD state, score path, personnel/cards, coverage, remaining time and fresh Pitch contradiction without requiring fresh Pitch. Four synthetic BSD score cases passed (0-0, matched goal, unmatched goal, unconfirmed cancellation); 21:10:07 test snapshot v-181007.json 27 catalog/16 processed, three actual unresolved BSD score paths (Cesena, Motor, Levadiakos), latter also stale Pitch. Fresh recheck 21:11:22 exercised 13 rows, 7 pass, 5 insufficient time, 1 changed score. No actual clean-BSD/stale-Pitch example in this snapshot; no prediction or performance claim. No collector, DB, service or RULE modification. Next VISION scan must use new recheck helper, not old mandatory Pitch snippets.

- 2026-12-12 21:17 TSİ — Owner requested possession, both teams' goal minutes and post-goal metrics in VISION reports. Updated method and startup instructions; isolated vision/scan.py now prefers paired BSD stats.ball_possession (valid ranges/sum) with fresh consistent Pitch fallback, records possession provider/timestamp, goal_minutes from verified BSD score path, after_last_goal raw mechanism totals/shots/entries/defensive counts after scoring action across periods. No-goal and unresolved distinct; period-specific possession not available in inspected BSD event stats, remains null for 2H/last10/postgoal; do not infer by subtraction. Test frozen v-181735.json 13 processed, all 13 BSD possession available, 11 verified goal paths including two 0–0, 2 unresolved. Earlier v-181243 example: St Gallen goal36:57, Vaduz48:37, BSD possession47/53 at55:14, after equalizer St Gallen0 shots/0 xG, Vaduz2/.1832 both restart, no entries either, defensive actions6/3. FCSB goal4:49, BSD possession67/33 at12:29, postgoal2/.0666 vs0, restart .0383 unknown .0283, entries1/0, defense3/5. Values based on frozen historical receive-time, not later revision. No new forecast or RULE/production change. New report extension tested in live extraction; full-period possession unavailable unless actual measurement sourced.


## 2026-12-12 — RULE v1.2 (ACTIVE manual research, owner requested resynchronization)
K12 reduces unnecessary hard filters while preserving two independent xG positions and actual quality/continuity, score and time gates. Routine substitutions/formation changes reviewed rather than automatically reset, goal/red/half mandatory reset. BSD primary with stale/missing Pitch optional, fresh contradiction/unresolved BSD/identity/kapsama veto. Historical and genuinely unused auxiliary data missing allowed with evidence. Isolated scanner/gate/recheck updated; 13 policy assertions and 31 gate synthetic tests pass, live extraction 9 rows. Same frozen 21:50:18 sample 12 processed: old 1 vs new 6 unblocked matches with >=2 eligible fragments, not verified independent pairs or predictions. One replay metadata caveat (fixture identity reconstructed from frozen row/current mapping); no final outcomes or success claim, no historical full audits (237 checked, 0 complete). No calibration, production/collector/DB/ledger rewrite or VISION change. Next real RULE scan use v1.2 and manually review before publication, prospectively compare coverage and result quality.
