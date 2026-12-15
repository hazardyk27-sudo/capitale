# GOL ARAŞTIRMASI
Amaç: Gol öncesi tekrar eden futbol mekanizmalarını bulmak, doğru takım/maç hedefini seçmek, tetik ile gol arasında kullanılabilir süre bırakmak. Araştırma arşividir; kanıtlanmış üretim kuralı değildir. RULE ve VISION değişmez. Eski dosya isimleri/bağlantıları korunur.
## Gol öncesi hücum ve zamanlama
- [Düşük xG ilk yarı örnekleri — Sassuolo, Valladolid, UTA](research-three-low-xg-first-half-cases-2026-12-15.md)
- [CSA kombinasyon formülleri](research-csa-combination-formulas-2026-12-15.md)
- [Orta saha geçişi, devamlılık, isabetli şut](research-midfield-progression-2026-12-14.md)
- [Hızlı/kontra gol hedefi](research-fast-counter-goal-target-2026-12-15.md)
- [14 Aralık eski Attack V3 gol sınıflandırması](research-dec14-attack-v3-goals-2026-12-15.md)
- [13 Aralık 2 bağımsız hücum, <20s, >=35m, CSA](research-rapid-35m-csa-2026-12-13.md)
- [90 saniye–10 dakika, 68 filtre](research-rapid-goal-leadtime-2026-12-15.md)
- [Aynı formül + ilgili devre possession <=40%](research-rapid-35m-csa-possession40-2026-12-15.md) — BEKLEMEDE, daha sonra araştırılacak. 10m 65 tetik/20 herhangi gol/7 hedef gol;15m68/21/7. 90–600s 2/65 ve2/68. 2H possession tahmini, MAE7.45pp, eşik64/456 uyuşmazlık. Uplift yok. Gerçek devre possession kaynağı bulunmadan kesin filtre kabul edilmez.
## BSD anlatımı ve geometri
- [Beş ifade kümeleri](research-bsd-five-phrase-clusters-2026-12-14.md)
- [Anlatım yoğunluğu](research-bsd-commentary-density-2026-12-15.md)
- [BSD anlatım sözlüğü](research-bsd-commentary-glossary-2026-12-15.md)
- [Anlatım ve aksiyon semantiği](research-bsd-commentary-semantics-2026-12-15.md)
- [70 hücum / 140 aksiyon örneği](research-bsd-70-attack-examples-2026-12-15.md)
- [Next Goal literatür](research-next-goal-2026-12-14.md)
## VISION eski kararların öz değerlendirmesi
- [12 Aralık raporlarının takım takım incelemesi](research-vision-self-audit-2026-12-12.md) — yazılı karar gerekçeleri, WATCH vs SIGNAL, gol zamanı, yanlış takım/kaçırılan fırsatlar; sonraki araştırma adayları.
- [VISION matematiksel metrikler v1](research-vision-mathematical-metrics-v1.md) — devre sonuna kadar takım golü ana hedef; nedensel metrik taslağı, ikinci top/çıkış/penetrasyon/tehdit trendi ve öğrenilebilir model. Henüz test/uygulama yok.
- [VISION Birleşik Gol Formülü v1](VISION_BIRLESIK_GOL_FORMULU.md) — bütün metrikler, hücum kanalları, ana olasılık denklemi ve değerlendirme sözleşmesi tek dosyada. Ana hedef devre sonu, araştırma taslağı.
- [VISION birleşik gerçek maç testi](research-vision-combined-replay-2026-12-15.md) — 179 maç; takım modelinde 4/12, maçta gol 13/14 (küçük örnek), val15/24; yaklaşık metrikler, üretim yok.
- [VISION v2 iki katmanlı optimizasyon](research-vision-layered-v2-2026-12-15.md) — 34/38 taktik değişken, 179 maç, ilk tetik yığılması azaldı; taktiksel katkı henüz doğrulanmadı.
## Devam protokolü
Önce veriyi ve gerçek gol mekanizmasını doğrula; başarılı ve başarısız dönemleri karşılaştır; 90–600s lead ve HT/FT hedeflerini karıştırma. Eşikler keşif verisinde belirlenir, ayrı tarihte dondurulmuş değerlendirme yapılır. Arşivden gelecek bilgisi sızdırma yok. Yeni fikirler önce buraya eklenir. Kullanıcı onayı olmadan motor/üretim değişikliği yapılmaz.

## Senaryo tabanlı testler
- [S1 organize baskı](research-s1-organized-pressure-2026-12-15.md) — 13–14 Aralık 61 devre, 1/1 gol, örneklem yetersiz. Üretim yok.

- [S2 — İkinci toplarla sürekli hücum](research-s2-second-ball-pressure-2026-12-15.md) — 13–14 Aralık 61 devre, 1/1 gol, örneklem yetersiz. Üretim yok.

- [S3 — Hızlı geçişlerle savunmayı aşma](research-s3-rapid-transition-2026-12-15.md) — 13–14 Aralık 61 devre, 0/2 gol, örneklem yetersiz. Üretim yok.

- [S4 — Direkt paslarla savunma arkasına ulaşma](research-s4-direct-progression-2026-12-15.md) — 13–14 Aralık 61 devre, 1/3 gol, örneklem yetersiz. Üretim yok.

- [S5 — Karşılıklı, gitgelli oyun](research-s5-end-to-end-2026-12-15.md) — 13–14 Aralık, 0 sinyal.
- [S6 — Rakip savunmanın giderek çözülmesi](research-s6-defensive-deterioration-2026-12-15.md) — 13–14 Aralık, 1/1; örneklem yetersiz.

- [S7 — İleride top kazanımı ve pres](research-s7-high-regain-2026-12-15.md) — 13–14 Aralık, orijinal 0 sinyal; esnek 2/6. Üretim yok.

- [S1–S7 — 11–14 Aralık ortak karşılaştırma](research-s1-s7-four-day-comparison-2026-12-15.md) — 146 maç, 205 devre; orijinal ve sabit esnek varyantlar, örtüşme ayrıştırıldı.

- [Basit devre birikimli gol formülü](research-simple-half-accumulation-2026-12-15.md) — 13–14 Aralık 9/25, gol şutları hariç 8/25.

- [Gol öncesi davranış karşılaştırması](research-goal-precursor-contrast-2026-12-15.md) — 5125 gözlem, mevcut tekil metriklerde güçlü ve tutarlı ayrım yok.
