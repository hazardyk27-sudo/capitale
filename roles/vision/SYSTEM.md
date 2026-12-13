# VISION — Sistem ve uygulama kılavuzu
Aktif 2026-12-13 | Tek SCOUT + tek VISION

## Sunucu
Yetkili Remote Desktop Commander üzerinden smartxflow Hetzner. Kök: /opt/capitale-stats-v2/vision-standard-v1/live-standard-v1. Sunucudaki SCOUT.md komut/şema referansıdır. Gizli anahtar gerekmez; veri kaynakları salt okunur.

| Dosya | İşlev |
|---|---|
| scout.py | Aktif yerel BSD/WS+ envanteri, süre ve kapsam, tam kaynak/analiz paketi, önceki arşivden fark |
| scout-state/latest.json | Son tam canlı SCOUT çalışmasının özel işaretçisi ve manifest SHA256 |
| runs/SC-*/manifest.json | Tüm tarama kapsamı ve her maçın hazır/engelli/süre dışı durumu |
| match-ID.json | Normalize aksiyon, canlı anlatım, koordinat, zincir, dakika grafikleri/taktik, BSD/Pitch, gol/değişiklik, kalite |
| source-ID.json.gz | Yakalanmış izinli ham futbol frameleri, tam niteleyiciler, subscription geçmişi, varsa Pitch detayları; market/odds yok |
| delta-ID.json.gz | Doğrulanmış önceki arşive bağlı kayıpsız farklar + önceki analiz |
| review-ID.json | Navigasyon; tek başına tam analiz değil |
| scout_read.py | İndeksli veri sayfaları ve access.jsonl teslim kayıtları |
| review.py | Maç bazında yapısal kanıt, kapsam, hash, SIGNAL tazelik kontrolü, tam rapor arşivi |
| scout_memory.py | Gerçek canlı arşive bağlı per-fixture checkpoint |
| scout_status.py | Paket hazır / veri sayfası teslimi / arşivlenmiş güncel inceleme ayrımı |

## İşletim
SCOUT: python3 scout.py && python3 scout_status.py
VISION: son işaretçiyi ve manifest hash'ini doğrula. READY maç için:
python3 scout_read.py --run RUN --eid ID --section actions --offset 0 --limit 100
next_offset ile ilerle. Zorunlu çekirdek: actions, all_commentary, linked_commentary, chains, chart_minutes, last_window, markers, quality, provider_xg, bsd_cumulative, pitch_latest, source_inventory, capture_health; varsa source.pitch_details son gerçek kayıt. tactical_minutes, bsd_event_snapshots, raw_frames, pitch_observations vb. tam paket erişilebilir; gerekli geçmişi, çelişkileri ve niteleyicileri ayrıca incele. --kind source veya delta ile ek dosyaları aç. Büyük tek sayfa çıktısı kesilirse teslim kaydını okunmuş kanıt sayma. Canlı anlatım aynı sağlayıcıdan; bağımsız doğrulama değil. Gerçek video/topsuz konum gözlemlemediysen iddia etme.

Kuyruk uzarsa tazelik kontrolü yap; python3 scout.py --event-id ID tek maç refresh (tam tarama işaretçisi değişmez). FULL ilk inceleme; CONTINUE önceki gerçek analizi + yeni/revize verileri; REVIEW_REGIME eski çıkarımı etkileyen değişiklikleri de yeniden incele. Fark dosyasında base/target/analysis_checkpoint/changes_requiring_regime_review ve packet_ops/source_ops değişiklikleri bulunur. Eski rapor arşivi ve hash doğrulanmadan kullanma. Okunmamış temel veriyi tamamlandı sayma.

## Rapor ve hafıza
SCOUT.md / README.md review şemasına göre per-match JSON listesi: eid, state, packet_sha256, cut, score, horizon, reviewed_sections, teams A/B (game_character, mechanism, opponent_response, regime, remaining_time_projection, counterevidence, evidence[{section,index,meaning}]), source_notes, targets A/B/MATCH (prediction,decision,reason), primary. INCOMPLETE reason + no targets.
python3 review.py --run RUN --match-id ID --review FILE --report FILE
Gerçek çıktı ARCHIVED olmadan yayınlanmış/arşivlenmiş iddiası yok. --check-only testtir. Gerçek LIVE arşiv ile scout-state/memory/ID.json oluşur; replay ile oluşturulmaz. Arşiv: /opt/capitale-stats-v2/research/canli-model-comparison/report-archive/reports/. Eski 600s ledger kullanma. Geçmiş tahmini düzeltme; yeni AS_OF ayrı kayıt. Arşivlenmiş yapı kontrolü futbol muhakemesini matematiksel garanti etmez.

## Kaynak ve kalite
BSD birincil. Pitch yardımcı; eksik/bayat tek başına veto değil; güncel gerçek skor/periyot çatışması ve çözülmemiş BSD kritik hata SIGNAL engeli. xg/expected_goals/aksiyon xG/Pitch ayrı etiketli, SOT onTarget; eksik ≠ sıfır. Cutoff sonrasında alınmış veri analiz girdisi değil. Kalite ve kapsam eksikleri raporlanır. Tam sağlayıcı yakalaması bağımsız kanıtlanmış değildir. Kaynak hazırlama süresi GPT süresi değildir. 40/85 üst sınırı ve SIGNAL öncesi skor, önemli olay, veri revizyonu, süre doğrulaması. Tam canlı uçtan uca henüz doğrulanmadı.


## 2026-12-13 14:39 TSİ — SCOUT live clock and goal quality fix
Owner requested full data with tolerance for small 1–2min gaps. Isolated live-standard-v1/live_quality.py + prepare.py/scout.py/review.py now use latest real precise event within 120s when later minute-only event has same score/period and <=2min discrepancy; no fabricated seconds. Cutoff exact unix float retained, age and coarse update gap explicit; later records remain for next packet. Score/period changes, stale/large time disagreement block fallback; conservative 40/85 expiration. For surviving_goal_ambiguous only: current Pitch score corroboration, complete unit-increment BSD score path, one unique raw goal group per transition matching embedded score, no reversals, actor mismatch explicitly unresolved, no invented scorer/own goal; disputed shot quarantined, score boundary retained, review allowed but SIGNAL blocked until attribution clarified. Actual Korona goal03:43 credited home by score path, raw actor away, own/scorer null; raw unchanged. Earlier failed 14:31 cuts now PSV14:22/Korona15:07 ready, precise events age42s; 5/5 synthetic clock safety tests. Latest audit SC-20261213T113905Z-c9dd53: 2 READY (PSV22:22 0–0, Korona23:07 1–0 review-only), 4 time/HT excluded, 4 capture blocked (league IDs36,101 outside approved capture allowlist); 1.177s compile; 2,045/2,045 raw allowed source frames + both packet hashes per match verified, action lag77/67s. Capture allowlist/collector/shared projection/DB untouched, provider completeness not proven; Pitch player details absent. No real VISION decision/memory publication in audit. Backups rollback-20261213-clock. Actual live SIGNAL end-to-end still pending. Source hash live_quality.py 0021bedc80d65f283cde92a3708456a31f5692191fbba85db11030ddf4eeed5c.


## 2026-12-13 15:04 TSİ — SCOUT data reconciliation v2
Owner-approved source precedence: score BSD/Pitch corroboration; goal clock verified raw action, football chronology BSD, xG verified shot ledger, narration BSD. Normal freshness target 60s, bounded reconciliation grace 120s (not a claim that all live data is <60s). Report match-clock gap, receipt age and event age separately. Current full packet generation retains safe receive-time tail at/before exact clock, stops at actual future action/score/period conflict; unclocked tail narration preserved in raw source only, no fabricated match clock. 
Goal fallback v2: initial missing BSD 0–0 can be recovered from actual earlier Pitch 0–0 + first score and unique received raw goal revisions, no synthetic raw DB data. Missing definitive action: retain observed score transition interval with uncertainty (temporary goal not shot/xG), mark affected shot minutes unknown, allow review only. Matching prior Pitch score within 120s of unit BSD goal/half transition = PENDING_SCORE_SYNC; exclude current Pitch xG and block SIGNAL until synchronized; other actual fresh contradictions still blocked. Actor-side conflict quarantined and review-only. Verified same player red/sub revisions within six seconds collapse to one marker; original raw rows unchanged. Action coverage >120s retained as explicitly stale review-only rather than discard otherwise valid source packet. No change to collector, shared charts, RULE or source DB.
Tests: frozen old Kocaeli57:27 three goals 02:57/30:01/36:17 verified; Bolu54:26 score1–1 with temporary away goal, no fabricated shot, one red marker (17:43/17:46 same player), later real goal52:28 resolves; Korona 03:43 actor conflict still unresolved. Bandirma old72:45 safe tail reduces clock gap to52s, BSD2–2/Pitch2–1 pending sync with signal veto; 3/3 synchronization safety tests. Live run SC-20261213T120350Z-943aaf at15:03:50 TSİ: 4/4 in-scope time-eligible ready (Kocaeli72:27, Bandirma74:15, Bolu69:26, Lazio32:03); 3 time excluded, 6 leagues36/101/115 outside capture allowlist. All 10,001 allowed source frame payloads + hashes verified, 4494 actions,4588 direct commentary,2004 linked,76 chains; 8.998s compile. Clock gaps32/63/33/84s, last included action receipt ages0.89/0.505/0.48/22.112s; not network latency estimate. Earlier sample 4 matches median provider timestamp-to-receipt 1.59–2.52s (recent samples, not true end-to-end). Original five frozen blind packets 5/5 ready and nine core sections unchanged after regression. Latest minor pending-sync patch separately tested on old Bandirma and negative synthetic cases, not a new full live run. Remaining gaps: >60s clock gap in two matches, absent Pitch player details, off-allowlist capture, Korona attribution; no live VISION report/continuity end-to-end tested. Files private, backups rollback-20261213-goal-v2. 
