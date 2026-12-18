# 18 Aralık Cuma — SXF ek analiz
SXF as-of 14:36:32 TSİ; ham son fiyatlar 14:34:04 TSİ (Sydney için başlama öncesi). 141 fixture, 113 gelecek, 71 fixture için 213 MARKET_DECISION satırı; 19 gerçek sinyal/güç etiketi; 11 maç, 12 pazar yönü (Sydney dahil), 19/19 kaynak odds/money/share eşit. Önceki futbol raporları değişmedi.
SXF public.sxf_base_signal_events + sxf_base_checkpoint_jobs + fixtures + moneyway_snapshots (doğrudan Supabase). T6 öncelik, T8 henüz bekleyenler ayrı. UNDER_RADAR ve 5X_DRAW_FLOW sunucu-yerel feed olduğundan DB'den doğrulanmadı, bu motorlarda sinyal yok iddiası yapılmıyor.
| event_id | Maç | Tür | Motor | Pazar | T | Ham zaman UTC | Sinyal oranı | GBP | % | Son odds / GBP / % |
|---:|---|---|---|---|---:|---|---:|---:|---:|---|
| 33078 | Sydney FC – Perth Glory | PRELIMINARY_SIGNAL | 1X2_CONCENTRATION_V1 | 1X2:1 | 8 | 2026-12-18T00:38:59+00:00 | 1.72 | 1320.25 | 80.6 | 1.57 / 20243.66 / 67 |
| 33139 | Al-Khaleej Saihat – Al Draih | PRELIMINARY_SIGNAL | SURPRISE_TEAM | 1X2:1 | 8 | 2026-12-18T04:57:21+00:00 | 2.94 | 177.36 | 76.5 | 2.98 / 475.86 / 54.6 |
| 33203 | Al-Khaleej Saihat – Al Draih | FINAL_SIGNAL | SURPRISE_TEAM | 1X2:1 | 6 | 2026-12-18T06:57:31+00:00 | 2.94 | 188.91 | 77.4 | 2.98 / 475.86 / 54.6 |
| 33222 | Farul Constanta – Arges Pitesti | PRELIMINARY_SIGNAL | BTTS_YES | BTTS:Y | 8 | 2026-12-18T06:57:31+00:00 | 1.87 | 7252.32 | 98.7 | 1.99 / 7368.33 / 98.2 |
| 33242 | Farul Constanta – Arges Pitesti | FINAL_SIGNAL | BTTS_YES | BTTS:Y | 6 | 2026-12-18T08:58:57+00:00 | 1.85 | 7327.89 | 98.7 | 1.99 / 7368.33 / 98.2 |
| 33246 | NK Istra – Osijek | PRELIMINARY_SIGNAL | BTTS_YES | BTTS:Y | 8 | 2026-12-18T08:58:57+00:00 | 1.73 | 3821.33 | 99.7 | 1.7 / 3833.52 / 99.5 |
| 33289 | Nice – Toulouse | FINAL_SIGNAL | STABLE_OVER_2_5 | OU25:O | 6 | 2026-12-18T10:57:38+00:00 | 1.7 | 7178.87 | 95.8 | 1.7 / 7525.8 / 95.2 |
| 33290 | Nice – Toulouse | FINAL_SIGNAL | PREMIUM_OVER_2_5 | OU25:O | 6 | 2026-12-18T10:57:38+00:00 | 1.7 | 7178.87 | 95.8 | 1.7 / 7525.8 / 95.2 |
| 33291 | Nice – Toulouse | FINAL_SIGNAL | PREMIUM_OVER_MIN1_70 | OU25:O | 6 | 2026-12-18T10:57:38+00:00 | 1.7 | 7178.87 | 95.8 | 1.7 / 7525.8 / 95.2 |
| 33295 | NK Istra – Osijek | FINAL_SIGNAL | BTTS_YES | BTTS:Y | 6 | 2026-12-18T10:57:38+00:00 | 1.7 | 3829.99 | 99.5 | 1.7 / 3833.52 / 99.5 |
| 33074 | Frosinone – Lazio | EARLY_SIGNAL | EARLY_MONEY_CORE | 1X2:2 | 24 | 2026-12-17T17:29:45+00:00 | 2.18 | 25861.88 | 56.7 | 2.18 / 99224.13 / 68 |
| 33247 | Cottbus – Holstein Kiel | PRELIMINARY_SIGNAL | 1X2_CONCENTRATION_V1 | 1X2:2 | 8 | 2026-12-18T09:28:37+00:00 | 1.92 | 4311.1 | 81.4 | 1.95 / 4656.46 / 79.8 |
| 33248 | Cottbus – Holstein Kiel | PRELIMINARY_SIGNAL | 1X2_CONCENTRATION_V2 | 1X2:2 | 8 | 2026-12-18T09:28:37+00:00 | 1.92 | 4311.1 | 81.4 | 1.95 / 4656.46 / 79.8 |
| 33249 | Cottbus – Holstein Kiel | PRELIMINARY_SIGNAL | STABLE_OVER_2_5 | OU25:O | 8 | 2026-12-18T09:28:37+00:00 | 1.58 | 8171.73 | 84.3 | 1.59 / 8209.02 / 84.3 |
| 33250 | Cottbus – Holstein Kiel | PRELIMINARY_SIGNAL | PREMIUM_OVER_2_5 | OU25:O | 8 | 2026-12-18T09:28:37+00:00 | 1.58 | 8171.73 | 84.3 | 1.59 / 8209.02 / 84.3 |
| 33273 | CFR Cluj – FC Hunedoara | PRELIMINARY_SIGNAL | BTTS_YES | BTTS:Y | 8 | 2026-12-18T09:58:15+00:00 | 1.7 | 5352.77 | 98.0 | 1.76 / 5357.36 / 97.8 |
| 33274 | FC Wil – Stade Lausanne-Ouchy | PRELIMINARY_SIGNAL | SURPRISE_TEAM | 1X2:1 | 8 | 2026-12-18T10:27:53+00:00 | 3.15 | 680.06 | 66.8 | 3.1 / 683.05 / 66.6 |
| 33306 | SC Telstar – Willem II | PRELIMINARY_SIGNAL | BTTS_YES | BTTS:Y | 8 | 2026-12-18T10:57:38+00:00 | 1.74 | 2327.3 | 72.8 | 1.74 / 2371.81 / 73.2 |
| 33307 | Anderlecht B – Seraing Utd | PRELIMINARY_SIGNAL | SURPRISE_TEAM | 1X2:2 | 8 | 2026-12-18T10:57:38+00:00 | 2.98 | 11.61 | 52.5 | 2.98 / 11.62 / 52 |

## Son karar
| Maç | Tercih | 14:34 SXF | Önceki futbol puanı | Birleşik |
|---|---|---:|---:|---:|
| De Graafschap – Heracles | MS2 | 1.77 | 86 | 85 |
| Nice – Toulouse | 2.5 Üst | 1.70 | 62* | 79 |
| Cottbus – Kiel | 2.5 Üst | 1.59 | 64* | 77 |
| CFR – Corvinul | MS2 | 2.64 | 80 | 74 |
| Istra – Osijek | KG Var | 1.70 | 64 | 72 |
| Nürnberg – Osnabrück | MS1 | 1.92 | 72 | 71 |
| West Brom – Sheffield Utd | MS1 | 2.22 | 74 | 70 |
| Al Khaleej – Diriyah | 2.5 Üst | 1.64 | 65* | 70 |
| Verona – Cremonese | MS1 | 1.99 | 67 | 69 |
* Önceden sayısal puanı yayınlanmayan yeni seçim için önceki futbol verisinden bugünkü karşılaştırma amacıyla öznel başlangıç; eski yayımlanmış puan değildir. Puanlar öznel, kalibre olasılık veya doğrulanmış EV değil; düşük puanlılar takip.
Amed MS1 2.42 75→68, NAC MS1 1.57 69→64 (eksik 1X2), Jong PSV MS1 2.00 65→66, Farul KG 1.99 62*→67, Lecce Üst 1.51 59→59, Cambridge Alt 1.74 51→53, Yverdon MS2 1.49 55→52. Frosinone MS1 3.35 71→52; Lazio MS2 2.18 65 takip. Lazio T24 £25861.88 pay 56.7%, kesitte £99224.13 %68, 334 snapshot min %56.4, 0 retention breach. Sydney T8 V1, geçerli T6 V1 yok (pay %68.5), geçmiş maç, yeni öneri değil.
Nice ev xG 1.784/xGA 1.574, Toulouse deplasman 1.376/1.324. Toulouse son3 xGA .673→1.77, Nice Lens 46-60 6 şut 1.25 xGA, Auxerre-Toulouse 31-60 8 şut .89 Toulouse. Nice rotasyon, Diop hazır, 3 uzun eksik: https://www.ogcnice.com/fr/article/131270/le-postec-envie-detre-tres-competitif.html
Cottbus son3 xGA 1.453→3.027, Kiel son3 xG3.027 (set1.18); Kiel deplasman 2 maç, 1.715/1.75; Cottbus ev 1.852/1.914. Dresden ilk15 6 şut 2.39; Kiel Hannover 30-60 15 şut 1.85. T8 Premium üst, T6 ham £8201.86 %84.3 odds1.59, resmi T6 motor bekliyor. Cottbus TD kadro değişiklik baskısı: https://www.sportschau.de/regional/rbb/rbb-energie-cottbus-wollitz-kuendigt-umbruch-an-100.html
Istra ev xG1.64/1.168, Osijek dep1.332/1.436; Osijek son3 2.667 SOT gerilemesi; son %99.5 ve fiyat1.70. Osijek 3 puan amacı ve agresif topsuz oyun: https://nk-osijek.hr/vijesti/37183/bessone-uoci-istre-1961-momcad-igra-dobro-i-imam-slatke-brige/
Farul KG T6 £7327.89 %98.7 1.85, son1.99 (adverse 7.57%); OU25 Alt £76.34 çok küçük karşı pazar, kuvvetli karşı oy sayılmaz. Farul 11 lig maçı gol yemiş, Arges en az SOT 59: https://lpf.ro/noutati/farul-fc-arges-sabau-350/6967. Farul son3 xG0.987 Arges0.837. 
CFR MS2 T24 %58.1→T8 %29.1→son %39.7; beraberlik son %57.7. KG T8 bağımsız pazar 1.70→1.76, 97.8%. CFR ev açık oyun0.61; KG sinyali doğrudan MS2 lehine değil.
Al Khaleej Surprise T6 %77.4→%54.6, ev £188.91→£475.86, odds2.94→2.98; yüksek pay düşük likidite. Üst ayrı ham veri T6 £201.83→£5915.73 %93.3 1.64. Resmi üst motoru yok. Son3 xGA .763→2.247; rakip dep xGA1.9. 
Wil ev 2.356/1.012, tek taraf, rakip kış şampiyonu yenilgisiz deplasman, Wil son5 13 puan; ev non-loss konsepti (1X fiyatı yok) takip: https://www.regiosport.ch/articles/426608-fc-wil-1900-misst-sich-mit-dem-souveraenen-leader
Telstar KG1.74 T8 %72.8, son %73.2; Alt £9735.88 %82; son3 xG0.74/0.633, Willem II deplasman 2 örnek. Telstar zorunlu kazanma motivasyonu ve Owusu eksik: https://www.nhnieuws.nl/nieuws/366582/zonder-owusu-leeft-telstar-toe-naar-willem-ii-moeten-winnen-om-de-aansluiting-te-vinden. KG geç.
Seraing Surprise £11.61, OU 1.01/100 anomalisi, rakip ev xG1.75, Seraing son3 xGA1.92. Geç.
Önceki [futbol raporu](2026-12-18-son-analiz.md), [33 metrik](2026-12-18-son-33-metrik-kaniti.md), [dk kanıtı](2026-12-18-son-canli-dakika-kaniti.md). Kesin XI yok; yeni SXF sinyalli adayların futbol kanıtları önceki kayıt, hedefli haber güncellemesi ile.
