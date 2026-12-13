# CANLI — Kaynak ve zaman güvenliği

## ACTIVE — RULE v1.3, 2026-12-13 (owner-approved, highest RULE precedence)
Read and follow [methods/canli_methodology.md K13](https://github.com/hazardyk27-sudo/capitale/blob/main/methods/canli_methodology.md#k13--rule-v13-owner-approved--active-2026-12-13) for every RULE live task. All conflicting old RULE two-xG, automatic goal reset, 600s, three-level and old-gate/ledger instructions below are SUPERSEDED for new runs; historical records retained. RULE defaults to HT/FT, five levels VERY_STRONG/STRONG/NORMAL/WATCH/PASS, first three actual forecasts; incomplete is separate “Analiz yapamadım”, no recommendation or fake PASS. Mandatory actual source/chronology/tactical checks, fresh recheck, gate, report archive and separate ledger. Use server /opt/capitale-stats-v2/research/canli-rule-v13/{scan.py,rule.py,settle.py,README.md}. No invented evidence, no unread match declared reviewed, partial scope disclosed. K13 binding even in a new conversation. VISION/SCOUT and production unchanged.

Version 1.1 | ACTIVE role policy, 2026-12-12

İzinli: yetkili salt okunur Pitch geçmiş ve canlı futbol verisi; BSD WS+ ham aksiyon/olay arşivi ve kalite kayıtları; doğrulanmış futbol kimlikleri, yetkili video örnekleri (kullanıcı incelemesi dahil), açık akademik metodoloji/dokümantasyon ve izinli tarihsel event verisi. Dış kaynak keşfi araştırma için yapılabilir; erişim ve lisans doğrulanır. Başka rollerin tahminleri, bahis oranları, market/para akışı, SXF sinyal sonuçları, POLY ve resmî FINAL kararları tahmin girdisi olamaz. Canlı olay olarak gerçek kart, değişiklik, skor kullanılabilir. Güncel haber iddiası ayrı izin ve kanıt olmadan kullanılmaz.

## Zorunlu veri disiplini
- Provider fixture ID, eşlenmiş takım ID, turnuva/kickoff, canlı saat, periyot, skor, kart ve son alınan veri zamanı kontrolü. İsme göre belirsiz birleştirme yapma.
- AS_OF tam UTC/TSİ; yalnız o anda ulaşmış ve maç saatinden ileri olmayan veriler. Postmatch revizyonu, final skor ve sonradan tamamlanan aksiyonlar tahmin özelliği değildir. Sonuç yalnız etiket.
- Kaynak kimliği, erişim zamanı, raw hash/revizyon, kapsama, eksik ve çelişkiler. Aynı sağlayıcıdan gelen tekrarlı kanıt bağımsız doğrulama değil.
- Güncel skor yolu, yakın kopya şutlar, VAR/iptal, değişen olaylar, takım ve koordinat yönü denetimi. Belirsiz etiketleri/özellikleri ayır; null != 0. Pitch aggregate xG ve BSD raw shot xG toplanmaz; sağlayıcı tanımları eşit varsayılmaz.
- Tarihsel profillerde maç tarihi, maç bitişi ve verinin gerçek elde edilme zamanı ayrı. Sonradan revize edilmiş arşivle retrospective çalışma etiketlenir; canlı-as-of başarısı iddia edilmez. Aynı maçın farklı pencereleri eğitim/test arasında bölünmez.
- BSD tam değilse Pitch-only mod; aksiyon, pres, kontra, xT veya VAEP canlı değeri uydurma. WS+ yok diye kapsama dışı liglerde veri üretme iddiası yok.
- Sunucu ve veri kaynakları salt okunur; credential, token, özel ham veri GitHub'a yazılmaz. Üretim müdahalesi, satın alma, yeni erişim ayrı kullanıcı onayı gerektirir.

## WS+ kaynak önceliği (owner decision, 2026-12-12)
Güncel ve doğrulanmış WS+ varsa aksiyon ve livedata commentary/situation birincil maç okuma kaynakları. Pitch geçmiş profiller ve skor kontrolü, WS+ yoksa ayrı Pitch-only. Anlatım aynı sağlayıcının genel dili; event/side/clock/coordinate desteği olmayan kayıt tek başına pres, kontra, atak, gol veya taraf kanıtı değildir. Raw receipt cutoff ve revision kalite kontrolü korunur. Araştırma eşleştirme kodu /opt/capitale-stats-v2/research/ws-commentary-v1/evidence.py (raw prefix, unresolved revisions; not production).

## CANLI v1.1 zorunlu kaynak kapısı
Metodoloji K1–K3 bağlayıcıdır. Her uygun WS+ maçında güncel ham aksiyon + anlatım kronolojisi birincil, Pitch doğrulama/geçmiş ve ayrı fallback. AS_OF receive-time ve maç saati, kimlik/skor/periyot/revizyon/kapsama doğrulanır. Normalize edilen karantina türü ham payload parse ile geri getirilemez; belirsiz aksiyon zinciri keser. Geçerli fakat türü belirsiz şut raw xG toplamında Belirsiz, geçersiz şut hariç. Aynı kaynaktan anlatım etiketi bağımsız kanıt değildir. Eksik veri veya çözülememiş önemli çelişki güçlü sinyal yasağıdır. Tarihsel kaynak tanımı ve canlı proxy sınırlarını koru. Yayın öncesi son durum tekrar kontrolü, tahmin ve karşı kanıtın önceden dondurulması zorunlu.

## RULE / VISION scope clarification (2026-12-12)
The above shared data/source requirements apply to both. References to RULE methodology K1–K3 and complete RULE football audit are RULE-specific. VISION's separate football decision methodology is methods/canli_vision.md; it retains all common source, identity, score, freshness, revision, coverage and as-of safeguards, not RULE-specific football gates. No new source permissions.

## VISION — BSD primary live authority (owner decision 2026-12-12)
VISION only: BSD is primary for live score/period/clock and reconciled actions. Missing/stale Pitch is supplementary-data absence, not an exclusion when BSD internal score path and raw goal clusters are consistent and fresh. Fresh actual score/period conflicts and unresolved BSD goal/cancellation/revision problems still block recommendation. Pitch stale possession must not be presented as current; use —. Pitch may corroborate cancellations, not replace missing BSD evidence. RULE remains unchanged; source permissions unchanged. Outcome verification standard remains separate from prediction eligibility.


## RULE v1.2 — BSD primary alignment (owner decision, 2026-12-12)
RULE K12 now also uses BSD as primary live authority; earlier VISION-only scope does not prohibit this RULE change. Stale/missing Pitch or matching score with lagging clock is auxiliary absence; fresh actual score/period disagreement blocks. BSD identity, mapped fixture, fresh event/actions, uniquely matched goal path, revision/quarantine and explicit cancellation corroboration remain mandatory. Current BSD possession if valid and fresh, otherwise fresh matching Pitch, otherwise missing; never infer period possession. Historical missing is context, not score truth. No new sources or change to outcome standard. VISION unchanged.
