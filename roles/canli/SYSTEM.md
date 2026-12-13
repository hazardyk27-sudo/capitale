# CANLI — Sistem ve veri haritası
Snapshot: 2026-12-12. Canlı durum ve sayılar her araştırmada yeniden doğrulanır.

## Capitale yapısı
Repo hazardyk27-sudo/capitale, main: rol talimatları, metodoloji, kaynak politikaları ve süreklilik. AGENTS.md genel anayasa; root MILESTONE.md proje geçmişi. ANALYST/NEWS/SXF/POLY/FINAL pre-match iş akışı; ENGINEER teknik bakım/üretim. CANLI bağımsız canlı araştırma rolü, mevcut Software zincirinin dışında. SmartXFlow repo ve Hetzner üzerindeki STATS/BSD verileri araştırmanın fiziksel altyapısıdır; SXF para/oran sinyalleri CANLI girdisi değildir.

## Yetkili araştırma ortamı
Desktop Commander, smartxflow (Hetzner). Cihaz listesi üzerinden güncel bağlantı doğrulanır, kişisel bilgisayara dokunulmaz. Salt okunur SQLite bağlantısı: file:...?...mode=ro ve uri=True. Gerçek kaynak erişimini doğrula, eski snapshotı canlı sanma. Kimlik bilgilerini yazma/gösterme.

| Kaynak | Konum ve içerik |
|---|---|
| Pitch canlı | /opt/capitale-stats-v2/archive-v1/live_engine.sqlite3 — fixtures, observations, snapshots, detail_observations, extension_observations |
| Pitch geçmiş | /opt/capitale-stats-v2/archive-v1/archive.sqlite3 — matches, match_features, match_intelligence, raw_responses, current_response, quality, derived, archive_scope |
| BSD ham | /var/lib/capitale-bsd-pilot/pilot.sqlite3 — fixtures, catalog_fixtures, raw_frames, actions, action_variants, latest_snapshots, match_health, capture_audit |
| BSD arşiv | /var/lib/capitale-bsd-pilot/ai-exports/*.jsonl.gz, cold index; gerçek kapsamı denetle |
| BSD collector | /opt/capitale-bsd-pilot/collector.py — capitale-bsd-pilot servisi; değiştirme |
| STATS read | /opt/capitale-stats-v2/ — capitale-stats-read.service; değiştirme |

Pitch canlı /live gömülü skor, saat, kadro, kart, olaylar, oyuncu ve takım kümülatif verisi; ayrı shots/momentum endpointleri boş ve advanced HTTP404 olabiliyor. BSD WS+ yalnız desteklenen/gerçekten yakalanan lig ve maçlarda. İki kaynağın eksikliği farklı şeylerdir. Eski canlı veri tam değildir, raw frame receive time ve revizyon gerekli. Postmatch ileri bilgi canlı tahmine girmez.

Pitch geçmiş match_features içinde possession_value.xt_total, possession_value.vaep_total, possession_value.pv_total ve hücum/savunma, tempo, territory, pas, taşıma, yaratım alanları gerçekten doğrulandı. Geçmiş takım profilinde kullanılabilir; canlı xT/VAEP/PV ölçümü değildir. FastBreak xG (Pitch) sağlayıcı etiketi, gerçek kontra xG değil. Tahmini geçiş xG ayrı, geriye dönük model; eski maçlara ait tahminde eğitim zamanından önce kullanma.

## Araştırma kodları ve çıktı yolları
- /opt/capitale-stats-v2/research/attack-v3/ — classifier.py, base_v2.py, audit.py, checks.py, results.json; deneysel sınıflandırıcı.
- /opt/capitale-stats-v2/research/goal-engine-v1/ — replay.py, checks.py, results.json ve model parametreleri.
- /opt/capitale-stats-v2/research/action-value-v1/ — train.py, audit.py, results.json, audit.json, dataset.json.
- /var/tmp/capitale-matchup-profile-v1/ — study.py, result.json; takım/rakip profili.
- /var/tmp/capitale-pitch-prior-diagnostic.py ve .json — son Pitch-only deney; /var/tmp kalıcılık garantisi yok.
- /opt/capitale-stats-v2/transition_xg.py ve transition_model.json — mevcut STATS tahmini geçiş xG.
Bu yollar devir sırasında kayıtlardan doğrulandı; her çalıştırmadan önce güncel varlık, sürüm ve checksum kontrol et. Geçici dosyalar kaybolursa yeniden oluşturulduğunu açıkça belirt; kodun GitHub'da bulunduğunu varsayma. Ana araştırma verisini repo'ya kopyalama.

## CANLI v1.1 — Güncel araştırma ve kayıt envanteri
Kural kaynağı: methods/canli_methodology.md bölüm K, H/I/J; policies/canli_sources.md. Düzeltme araştırma yolu /opt/capitale-stats-v2/research/goal-quality-fix-20261212/ (safe_parse.py, mechanism.py, shots.py, shotless.py, downstream.py, frozen.json, validation.json, shadow.py). Önceki araştırma metrikleri karantina raw/normalized hatasından etkilenmiş olabilir; düzeltilmiş sonuçlar öncelikli. Deneysel kaynaklar goal-mechanism-v2, goal-commentary-v2, goal-tactical-v1, goal-shotless-v1, goal-score-prior-v1, goal-xt-v2. Manuel kayıt /opt/capitale-stats-v2/research/canli-forecast-ledger/ledger.py ve ledger.jsonl; hash zinciri fiziksel değişmezlik değil, otomatik settlement ve entegrasyon yok. Shadow.py tek seferlik araştırma çalıştırıcısıdır, servisi yoktur. Gerçek görevde dosya/erişim/tazelik yeniden doğrulanır; mevcut dondurulmuş modeller doğrulanmış canlı edge değildir. Üretim/collector/DB değişikliği yok.

## CANLI model comparison (2026-12-12)
Separate experimental manual comparison utility /opt/capitale-stats-v2/research/canli-model-comparison/comparison.py; comparison.jsonl created on first actual record. RULE legacy ledger unchanged. Paired state/revision, separate model records, manually verified outcome, no service or automatic prediction. See methods/canli_vision.md. Synthetic tests passed; no real comparisons yet.

## 2026-12-12 21:10 TSİ — VISION BSD-primary source policy
Owner directed BSD as live authority after discussion of Pitch delays. Scope interpreted as VISION (current conversation), RULE unchanged. Missing/stale Pitch alone no veto; BSD internal score path/unique raw goals, fresh actions, identity/period/clock and quality remain required. Fresh genuine score/period contradiction blocks; unconfirmed cancellation remains unresolved; Pitch can corroborate, stale possession omitted. Independent outcome verification unchanged. GitHub method/role/start/source policy updated and read back. Isolated /var/tmp/capitale-live-scan/vision/scan.py imports bsd_score_path.py, emits pitch_status MATCH/STALE/MISSING/CONFLICT; recheck_bsd.py revalidates BSD state, score path, personnel/cards, coverage, remaining time and fresh Pitch contradiction without requiring fresh Pitch. Four synthetic BSD score cases passed (0-0, matched goal, unmatched goal, unconfirmed cancellation); 21:10:07 test snapshot v-181007.json 27 catalog/16 processed, three actual unresolved BSD score paths (Cesena, Motor, Levadiakos), latter also stale Pitch. Fresh recheck 21:11:22 exercised 13 rows, 7 pass, 5 insufficient time, 1 changed score. No actual clean-BSD/stale-Pitch example in this snapshot; no prediction or performance claim. No collector, DB, service or RULE modification. Next VISION scan must use new recheck helper, not old mandatory Pitch snippets.


## 2026-12-12 — RULE v1.2 manual scanner alignment
Updated /var/tmp/capitale-live-scan/scan_k6.py and compliance/gate.py; rule-sync/{policy.py,rule_score_path.py,rule_recheck.py}; backups rule-sync/{scan_k6.pre-sync.py,gate.pre-sync.py}. New gate 31 synthetic checks, 13 policy assertions, live smoke k-185745.json 9 rows, final recheck rollback safeguard. Hash scan 4fa4cf6bdd0126048173eff1c46104aaaeb636fc3454a23d15231d12b401521a, gate beaab3d2ca947fc6eb28a09cca12ccb7a0b2ae727964e2b32965a2b70c7ac6a0, recheck 08bf2256c89bec7c8e9fd13c84690a96d71018a84d8276e19c756c466ff876c1. Source BSD primary, current fresh conflict still veto; identity and raw coverage mandatory. Scanner emits hard regime and review events, eligible fragments only; manually verify independent waves and actual tactical continuity before SIGNAL. No automatic approval. Gate requires source_review and regime_review; optional auxiliary gaps only if not relied upon. RULE_REPLAY and RULE_LEGACY diagnostic modes, separate output paths for replay, no ledger writes. Frozen reconstructed metadata and as-of actions are screening comparison not predictive test. No collector/DB/service/production or VISION change.


## 2026-12-13 — Zorunlu tam metin rapor arşivi (owner talimatı)
Her CANLICI/VISION kullanıcı raporu ve maç özelindeki taktik yorum, PASS/WATCH/SIGNAL fark etmeksizin, kullanıcıya gönderilmeden önce sunulacak tam Markdown metniyle arşivlenir. Özet veya yalnız karar kaydı yeterli değildir. Kaynağın gerçek as-of zamanı, maç ID ve saat/skor, karar/ufuk, kullanılan snapshot/revizyon ve veri eksikleri metadata'da korunur. Sunucuda `/opt/capitale-stats-v2/research/canli-model-comparison/report-archive/save_report.py --report <markdown-dosyası> --metadata <json-dosyası>` kullan; başarılı hash ve dosya yolunu doğrula. Metadata alanları asof (timezone), model, matches (id, clock, decision; skor da ekle), sources, horizon. Birden fazla maç tek raporda saklanabilir. Yorumun sonradan yeniden yazılmış hali özgün metin olarak kaydedilemez; düzeltme yeni kayıt. Bu manuel agent teslim adımıdır, sohbet mesajlarını otomatik yakalayan entegrasyon yoktur. Kayıt başarısızsa kullanıcıya açıkça bildir. 
Referans: 12 Aralık Lecce–Sassuolo (BSD 210203), kullanıcı en beğendiği canlı analiz olarak işaretledi. 40 özgün tarama satırı ve 4 karar kalıcı `report-archive/reference/210203/` altında manifest/checksum ile korundu; özgün sohbet metni bulunamadı, MISSING olarak işaretlendi. Kullanıcı metni sağlarsa aynen arşivle, uydurma. Gelecek analizlerde bu referansı incele, başarılı olduğunu varsayarak kuralları sonuçlara uydurma.
