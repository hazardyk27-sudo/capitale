# CAPITALE — Prematch analiz: 14 Aralık 2026
Durum: EXPERIMENTAL / sohbet araştırması / geriye dönük yöntem kaydı  
Sürüm: 0.1 — kayıt tarihi 2026-12-15 (TSİ)  
Kapsam: STATS + taktiksel eşleşme + sonuç formu + NEWS + SXF.  
Bu doküman 14 Aralık'ta fiilen uygulanan analizi, örnekleri ve 15 Aralık'ta yapılan açıklamayı korur. Üretim modeli, kanonik NEWS raporu veya doğrulanmış bir bahis sistemi değildir. AGENTS.md ve resmî NEWS v2.1.2 kaynak/rol ayrımı geçerlidir. Resmî NEWS N=null ve tahminsiz kalır; bağımsız departmanlar diğer departman verilerini kullanmaz. Bu sohbet araştırması resmî Software zincirine kaydedilmedi; yetki değişikliği gerektirmez ve yetki genişletmez.

## 1. Amaç ve akış
Amaç: takımların skor serisini değil, sahada oynadığı futbolun kalitesini ve bunun değişimini anlamak; ardından rakip ile karşılaştırarak uygun sonuç veya gol senaryolarını değerlendirmek.
1. STATS arşivinde geçmiş maçları ve veri kalitesini kontrol et.
2. 33 metriği yedi gruba ayır ve lig referansına göre normalize et.
3. Mevcut oyun gücü, son 3/önceki 3 ve son 5/önceki 5 değişimini hesapla.
4. İç/deplasman, rakip gücü, oyun tarzı ve karşı kanıtla eşleşmeyi yorumla.
5. Gol, puan, G/B/M, saha sonuçları ve market geçmişini ayrı karşılaştır.
6. NEWS ile kadro, TD, fikstür, yorgunluk, motivasyon, saha ve maç durumunu kontrol et.
7. SXF fiyatını son aşamada değerlendir; son kullanıcı sınırı 1,40 ve üzeri.
8. Tercih, öznel güven, risk, kaynak, AS_OF ve kapsamı yaz; pas mümkündür. Sonuçları daha sonra ayrı değerlendir.
Önemli ayrım: 14 Aralık hesaplamasında skor, galibiyet ve puan oyun gücü formülüne girmez. Bu, gerçek performansı sonuçlardan bağımsız görmeyi amaçlar.

## 2. Veri, örneklem ve kalite
- Salt okunur STATS: /opt/capitale-stats-v2/archive-v1/archive.sqlite3; matches, teams, quality, match_intelligence, match_features; ham stats için archive_projection.source ve derive.flatten. Fikstür/sonuç: archive-v1/live_engine.sqlite3, fixtures ve observations.
- Deneysel sunucu dosyaları: /tmp/cap_formscan_1214.py, /tmp/cap_contrast_1214.py ve .json, /tmp/cap_multiform_1214.py ve .json, /tmp/cap_sxf_odds_1214.json. Geçici dosyalardır; kalıcı ve değişmez input snapshot olduğu varsayılmamalı. Bu kayıt bunların GitHub'a kopyalandığı veya yeniden çalıştırıldığı anlamına gelmez.
- Referans dönem: 2026-08-01 sonrası, hedef maçtan önceki mevcut lig verileri. Aynı lig, mevcut TD'nin kesintisiz dönemi, iki tarafın kırmızı kart görmediği ve iki tarafın match_xg kalite alanı geçerli olan maçlar. Teknik direktör adı coach_key ile normalize edilir. Bazı metriklerde ek domain kontrolleri kullanıldı (match_stats, advanced, ppda, possession, buildup). Tüm domain/revision kontrolleri eksiksiz denetlenmiş değildir.
- Eksik değer sıfır değildir; gerçek sayısal sıfır geçerli olabilir. Bir pencerenin bütün maçlarında mevcut ortak metrikleri kullan. Kontratak verisi bulunmadığında o grup çıkarıldı (örneğin Türkiye 1. Lig'de 31/33). Grupların ve veri kapsamının farklı olması karşılaştırılabilirliği sınırlar.
- En yeni 5 uygun maç (daha az varsa eldeki uygun maçlar) mevcut güç; en az 6 uygun maçta 3+3, en az 10'da 5+5 karşılaştırması. Daha azında trend yok. TD değişiminden önceki dönem yeni TD'ye mal edilmez. Uygun maçların tarihi, sayı ve atlanan maçlar belirtilmeli.
- İç/deplasman için aynı TD ve kalite filtresinde en yeni 5 uygun ilgili saha maçı. 14 Aralık tablosundaki saha puanları bazı takımlarda çok küçük örneklemdir. Skor sonuçları ayrı, kırmızı kartlı maçlar dahil ham lig sonuçları üzerinden.
- 14 Aralık ilk STATS taraması: 32 başlamamış maç; ilk xG temelli seçimde 10 maç iki taraf tam 5+5, 7 maç iki taraf kısa/karışık (5 adet 3+5, 2 adet 5+3), 15 maç en az bir taraf yetersiz. Son 33-metrik çalışmasında ek 1 Ağustos kısıtı nedeniyle örneklem sayıları değişti; bu kapsam sayısı 33 metrik için geçerli sayılmamalı.
- Kimlik eşleştirmesinde deneysel kodun bazı isim ve son lig eşleştirmeleri kesin registry ID kontrolü kadar güçlü değildi; üretim öncesi sağlayıcı fixture/team ID, lig, tarih ve kickoff doğrulanmalı. Örneğin Suudi lig fikstürü dış kaynakla uyuşmadığı için elendi, Zlín–Plzeň ertelenmiş olarak raporlandı.

## 3. Tam 33 metrik sözlüğü ve grup ağırlığı
| Grup | Metrikler (kod anahtarları) | Adet |
|---|---|---:|
| Hücum üretimi | match_xg, open_play_xg, shots, sot (isabetli şut), big (büyük fırsat), xgot, xt, sca (şut oluşturucu aksiyon) | 8 |
| Bölgesel üstünlük | box_entries, box_touches, final_third_entries, field_tilt, possession, opp_half (rakip yarı saha pası) | 6 |
| Pres | ppda, high_turnovers, counterpress_regains, ball_recovery_time | 4 |
| İlerletme | progressive_passes, through_balls, carry_prog (progresif taşıma), passacc, buildup_attacks | 5 |
| Savunma | against_xg, against_sot, against_box, against_touch, against_open | 5 |
| Duran top | set_play_xg, against_set, corners | 3 |
| Geçiş | fastbreak_xg, against_fb | 2 |
| Toplam | | 33 |

Kaynak: intelligence.metrics sayısal v değerleri, karşı takımın aynı maç metrikleri; match_features için creation.sca, carrying.progressive_carries, passing.pass_accuracy; ham maç stats için ShotsOnTarget, big_chance, expected_goals_on_target, opposition_half_passes ve corners. Rakip SOT aynı stats kaydından. Sağlayıcının resmi SOT değeri kullanıldı, bloklu şutları SOT sayan ham shot sınıflaması kullanılmadı. Girdi kaynağını ve birimi koru. Bu liste arşivdeki her olası metriği kapsamaz; doğrudan hız, pas/sekans, defansif aksiyon konumu, düello, ikinci top, vb. stil/gelecek geliştirme için ayrıca değerlendirilebilir.

## 4. Hesaplama formülleri — fiili v0.1
Her lig ve metrik için referans havuzundaki uygun takım-maç gözlemlerinin aritmetik ortalaması mu ve popülasyon standart sapması sigma (pstdev) hesaplandı. En az 20 mevcut sayısal gözlem ve sigma > 1e-8 gerekli. Referans yalnızca gerçek karar kesiminden önceki verilerden olmalıdır. Geçmiş maç testi yapılırken her karar tarihinde yeniden oluşturulmalıdır.
- z = (x - mu) / sigma.
- z = max(-3, min(3, z)).
- Düşük olması olumlu varsayılan ppda, ball_recovery_time ve tüm against_* metrikleri için işareti ters çevir.
- Örnek (temsili): isabetli şut 6, lig ortalaması 4, standart sapma 1,5 => +1,33.
- Grup puanı G = o grupta mevcut standardize metriklerin aritmetik ortalaması; pencere grup puanı maç-grup puanlarının ortalaması.
- Oyun gücü S = mevcut grupların eşit ağırlıklı ortalaması. Yedi grup varsa her biri 1/7 ≈ %14,29, altı grup varsa her biri 1/6. Eksik grup sıfır sayılmaz.
- Trend = ortak metrikler üzerinden son pencere grup puanı eksi önceki pencere grup puanı; ortak grupların farklarının ortalaması.
- Her trend için iki dönemdeki her maçta bulunan ve referansı geçerli olan aynı metrik kümesini kullan.
- Son 5 güç puanı ile 5+5 trendinin son dönem puanı farklı ortak metrik setine dayanabilir; aynı sayılar olmak zorunda değildir.
- S=0 lig ortalaması, pozitif üstün ve negatif düşük ölçülen profil demektir. Bir ligden diğerine mutlak kalite ya da kazanma ihtimali değildir.

Eşit grup ağırlığı araştırmacı tercihidir, öğrenilmiş ağırlık değildir. Aynı olaydan türeyen xG, şut, xT, alan ve diğer metrikler birbiriyle korelasyonlu olabilir; gruplama bunu tamamen çözmez. Topa sahip olmanın/field tilt'in yüksek olması ve PPDA'nın düşük olması her oyun tarzı için otomatik olarak iyi futbol anlamına gelmez. Reaktif ve düşük blok takımları bu formülde cezalandırılabilir. Kontratak etiketi tüm geçişleri kapsamaz. Saha, skor bağlamı ve rakip gücü tüm 33 metrikte sistematik düzeltilmedi. İlk xG taramasında mevcut rakip önceki8 baseline (en az4) ile net xG + rakibin ortalama net xG düzeltmesi kullanıldı; bu 33-metrik skoruna uygulanmadı. Skor durumunun etkisi de ayrıştırılmadı.

## 5. Oyun gücü ve trend — 14 Aralık gözlenen çıktı
| Takım | Güç | 5+5 değişim | 3+3 değişim |
|---|---:|---:|---:|
| Benfica | +0,88 | — | -0,08 |
| Dinamo Zagreb | +0,66 | — | — |
| Hapoel Beer Sheva | +0,54 | — | -0,41 |
| Montpellier | +0,40 | — | +0,09 |
| Juventus | +0,39 | — | — |
| Kifisia | +0,26 | +0,21 | +0,20 |
| Beşiktaş | +0,23 | -0,32 | -0,13 |
| Andorra | +0,21 | +0,23 | +0,27 |
| Espanyol | +0,17 | — | — |
| Erokspor | +0,10 | -0,10 | -0,35 |
| Piast Gliwice | -0,03 | +0,22 | -0,20 |
Kifisia ve Andorra iki pencerede yükselen adaylardı. Erokspor ve Beşiktaş'ın sonuç serisi oyun gücü trendinden daha olumluydu. — hesaplanamadı, sıfır değildir.

## 6. Gerçek örnekler: tercih gerekçeleri ve karşı kanıt
### Vanspor–Erokspor
Vanspor 3+3:
| Grup | Önceki | Son |
|---|---:|---:|
| Hücum | +0,43 | -0,70 |
| Bölge | +0,08 | -0,14 |
| Pres | +0,85 | +0,35 |
| İlerletme | -0,19 | -0,64 |
| Savunma | +0,99 | -1,00 |
| Duran top | +0,40 | -0,42 |
Ortalama değişim -0,85. Geçiş verisi yok. Vanspor son 3 xG/xGA 0,66/2,40 (önceki 1,68/0,40). Erokspor son5 sonuç 15 puan, 13 gol/3 yenilen; ancak 5+5 -0,10 ve 3+3 -0,35, pres/alan düşüyor.
| Metrik | Vanspor | Erokspor |
|---|---:|---:|
| Possession % | 45,6 | 50,6 |
| PPDA | 9,42 | 11,48 |
| CS giriş | 9,8 | 11,4 |
| CS topla buluşma | 22,6 | 22,8 |
| SOT | 3,6 | 4,6 |
| Duran top xG | 0,39 | 0,34 |
| İleride top kazanma | 12,6 | 8,4 |
| Verilen CS giriş | 10,4 | 6,4 |
Temel sinyal Erokspor'un her alanda gelişmesi değil, Vanspor'un çöküşü ve Erokspor savunma avantajıydı. İlk X2 görüşü son fiyat taramasında MS2 oldu. Akhisar'a taşınma haberi lehine yorumlandı; 9 deplasmanda 5 beraberlik karşı risk. 2,16 MS2, sonuç 0-2.

### Hull–Tottenham
Hull %33,6 possession, 5,8 CS giriş, 13,36 PPDA; Tottenham %57,2, 11,4, 8,48. Hull reaktif, Tottenham proaktif oyun hipotezi; gerçek diziliş/konumlar tahmin edilmedi. Tottenham son5 xGA 1,01, deplasman hücum gücü lig referansına göre -0,86. Hull iç saha 5/7 alt, Tottenham deplasman 5/6 alt, son5 lig 5/5 alt. NEWS oyuncu dönüş ihtimali karşı risk. 2,5 alt 1,96, sonuç 2-0. Bu sıklıklar tahmin olasılığı değildir; örneklemler bağımsız olmayabilir.

### Gaziantep–Beşiktaş
Beşiktaş sonuç puanı 9→11, oyun gücü 5+5 -0,32.
| Grup | Önceki | Son |
|---|---:|---:|
| Hücum | 0,70 | 0,32 |
| Bölge | 0,95 | 0,62 |
| Pres | 0,28 | 0,66 |
| İlerletme | 0,53 | 0,28 |
| Savunma | 0,84 | 0,20 |
| Duran top | 0,41 | -0,09 |
| Geçiş | 0,20 | -0,35 |
Gaziantep son10 lig 1 puan; mevcut TD ile 2 uygun maç. Beşiktaş son5 uygun %57,2 possession, PPDA7,30, CS giriş13,8, SOT5,8, verilen CS giriş8,0. Sonuç artışı oyun artışı değil. Mevcut güç farkı nedeniyle MS2 1,55, öznel %58, sonuç 1-3.

### Sochaux–Montpellier
| Metrik | Sochaux | Montpellier |
|---|---:|---:|
| Possession % | 42,8 | 61,6 |
| PPDA | 15,79 | 6,70 |
| CS giriş | 8,8 | 12,6 |
| CS topla buluşma | 20,0 | 26,4 |
| SOT | 4,2 | 5,8 |
| Duran top xG | 0,13 | 0,34 |
Sochaux son5 1 puan; Montpellier 7 deplasmanda 4 galibiyet. Genel güç +0,40, deplasman -0,05; rakipte dönüş haberleri karşı risk. MS2 2,14, 0-0. Genel oyun üstünlüğünün maç galibiyetine otomatik taşınmaması gerektiğini gösteren örnek.

### Kifisia–OFI
5+5 +0,21/-0,06, 3+3 +0,20/-0,37, saha gücü +0,16/-0,22. Kifisia puanı 10→7, OFI 7→10; CS giriş 11,4/5,2, SOT5,6/3,6, PPDA9,82/11,95, verilen CS giriş6,8/13,4. OFI Avrupa fikstürü ve eksik haberleri lehine; Kifisia 6 ev maçında 1 galibiyet, 3 beraberlik. İlk 1X görüşü MS1'e çevrildi (2,22); sonuç 2-2. Oran cazibesi, beraberlik riskini yok saymaya gerekçe olmamalı.

### Juventus–Monza
Juventus mevcut TD ile 4, Monza 2 uygun maç. Possession %57,75/%37, PPDA9,58/15,38, CS giriş13/10,5, CS topla buluşma30,5/25,5, SOT6/3,5, duran top xG0,59/0,14, verilen SOT2,25/5,5. Monza son5 deplasman 0 puan. Kolo Muani ceza haberi ve örneklem küçüklüğü karşı risk. MS1 1,41, %76 öznel güven, sonuç 1-2. Yüksek güvenin yeniden kalibrasyonu gerekli.

### Dinamo Zagreb–Lokomotiva (oran nedeniyle elendi)
Lokomotiva/Dinamo: possession %52,6/%61, PPDA9,91/8,53, CS giriş8,6/14, CS topla buluşma18,2/37, SOT3,8/7, xGOT0,72/2,16, duran top xG0,16/0,64, ileride kazanma7,6/10,67, verilen CS giriş15,6/6, verilen SOT5,4/2,67. Güç -0,26/+0,66; Dinamo yalnız 3 uygun mevcut TD maçı. Maksimir ve rotasyon haberleri. MS2 1,26, son 1,40 eşiği nedeniyle nihai listeye girmedi; 2,5 üst otomatik ikame edilmedi.

### Andorra–Eldense (nihai liste dışı)
Eldense/Andorra: possession %51,8/%55, PPDA9,90/8,36, CS giriş8/8,8, CS topla buluşma17,8/21, SOT2,6/6,6, xGOT0,56/1,43, duran top xG0,27/0,22, verilen CS giriş9,8/8,2. Andorra 5+5 +0,23, 3+3 +0,27; Eldense 3+3 -0,34. Eldense son uygun detaylı maç 21 Kasım, son5 ev 12 puan; Andorra depl4 puan. X2 görüşü, fiyat ve NEWS yeterli doğrulanmadığından nihai listeye alınmadı.

### Diğer nihai adaylar
- Piast–Zagłębie: 5+5 +0,22/-0,21; 3+3 -0,20/+0,02; saha +0,02/-0,43. Son3 saha net xG önceki→son Piast -0,45→+0,74, Zagłębie +0,09→-1,18. CS giriş11,6/8, SOT4,6/3, CS topla buluşma29,4/22,4. Rakip son5 10 puan, rakip gücü düzeltmesi sınırlı. MS1 2,18, 3-1.
- Espanyol–Celta: yeni TD Espanyol 3 uygun maç, Celta 3+3 -0,48; possession %58,7/%47,4, PPDA8,72/13,99, karşı pres14,33/7, top geri kazanma19,23/23,62 sn, verilen CS giriş8,33/14,8, verilen CS topla buluşma14/27,2, SOT3,33/4. Celta son3 Real Madrid/Villarreal/Barcelona, rakip zorluğu önemli. Espanyol düşük hücum ve güçlü pres/savunma. 2,5 alt 1,86, 1-1.
- Beer Sheva: 7 deplasmanda 6 galibiyet, %64 possession, PPDA6,32, CS giriş14, SOT5; depl güç +0,55, 3+3 -0,41. Haifa 3+3 +0,44. MS2 1,72, 1-3.
- Benfica: son5 uygun %62,4 possession, PPDA8,06, field tilt71,88, CS giriş21, CS topla buluşma39,6, SOT6, duran top xG0,41, verilen SOT2. İç saha gücü +1,10, son5 ev 15 puan. Braga yeni TD 2 uygun maç, güç +0,53; güçlü pres ve savunma karşı risk. MS1 1,42, 3-2.

## 7. NEWS incelemesi
Sadece sakatlık/ceza değil, iki tarafın hazırlık ve futbol mekanizmaları: TD açıklaması/değişimi, yeni veya eski eksik, oyuncunun rolü ve son dakika/maçları, muhtemel/teyitli XI, alternatif, rotasyon, yorgunluk, saha/seyirci, fikstür, motivasyon, kulüp gündemi, erteleme.
Resmî NEWS için BSD lineups/unavailable_players + onaylı kaynaklarda bağımsız doğrulama zorunluluğu değişmez. Sohbet araştırmasındaki haberler tam onaylı kaynak taraması olarak kaydedilmedi. 14 Aralık konuşmasında bildirilen haberler:
| Maç | Haber/iddia | Yön |
|---|---|---|
| Vanspor–Erokspor | Akhisar'a taşınma | Erok lehine |
| Kifisia–OFI | Hafta içi Benfica 6-1 yenilgisi, Bouchalakis ceza, Dickmann/Gonzalez eksik, rotasyon beklentisi | Kifisia lehine |
| Sochaux–Montpellier | Gomel, Masson, Gomis dönüş; N'Gatta yok | Montpellier için karma |
| Juventus–Monza | Kolo Muani ceza; Birindelli ve Akinsanmiro eksik bildirimi | Karma |
| Zlín–Plzeň | Toplu hastalık nedeniyle erteleme | Ele |
| Dinamo Zagreb | Maksimir, Mišić dönüş, Stojković hastalık, rotasyon | Karma |
| Gaziantep–Beşiktaş | Kamp kadrosu ile bazı dış eksik listeleri çelişkili | Belirsiz |
| Espanyol–Celta | Aspas sakat bildirimi; Espanyol evde gol sorunu | Karma |
| Hull–Tottenham | De Zerbi oyuncu durumunda olumlu açıklamalar | Alt için risk |
| Piast–Zagłębie | Reguła sakat bildirimi | Piast lehine |
Bunlar orijinal sohbetin iddialarıdır; bu dokümantasyon sırasında makale URL'leri, yayın tarihleri, AS_OF ve tam metinleri yeniden elde edilmedi. Bunlara yeni bağımsız doğrulama etiketi verilmez. Kesin XI'ler doğrulanmamıştı; NEWS faktörlerine sayısal ağırlık uygulanmadı. Kaynak eksikse bilinmiyor, kesin eksik veya olumlu varsayma. Geçmiş iddiaları yeni koşuda kopyalama.

## 8. SXF fiyat değerlendirmesi ve orijinal tahmin defteri
SXF fixtures ve moneyway_snapshots üzerinden salt okunur dinamik fiyat sorgusu; 14 Aralık 17:15:46 TSİ sorgusunda 69 ileri maç, kullanılan snapshot 17:13:22 TSİ (14:13:22 UTC). Snapshot T-6/T-8 FINAL_SIGNAL değildir. 1X2, OU25, BTTS; eksik çifte şans fiyatı uydurulmadı. İlk araştırmacı alt sınırı 1,55 idi, kullanıcının son talebi ile 1,40 oldu. Dinamo 1,26 çıkarıldı; Juventus 1,41 ve Benfica 1,42 dahil edildi. Tüm 69 maç aynı STATS/NEWS derinliğinde incelenmedi. Fiyat gerçekleşebilir bahis fiyatı veya gerçek işlem olarak doğrulanmadı.
Başa baş olasılığı = 1 / ondalık oran. Eğer gelecekte kalibre edilmiş p elde edilirse EV = p × oran - 1 (komisyon/vergiler hariç). 14 Aralık'ta p kalibrasyonu yoktur; öznel güvenler olasılık garantisi/ölçülmüş EV değildir.

| Saat TSİ | Maç | Nihai tercih | SXF oran | Öznel güven | Başa baş % |
|---|---|---|---:|---:|---:|
| 22:45 | Juventus–Monza | MS1 | 1,41 | %76 | 70,9 |
| 23:15 | Benfica–Braga | MS1 | 1,42 | %73 | 70,4 |
| 23:00 | Hull–Tottenham | 2,5 Alt | 1,96 | %65 | 51,0 |
| 20:00 | Vanspor–Erokspor | MS2 | 2,16 | %61 | 46,3 |
| 22:45 | Sochaux–Montpellier | MS2 | 2,14 | %60 | 46,7 |
| 20:00 | Gaziantep–Beşiktaş | MS2 | 1,55 | %58 | 64,5 |
| 21:00 | Haifa–Beer Sheva | MS2 | 1,72 | %57 | 58,1 |
| 20:00 | Kifisia–OFI | MS1 | 2,22 | %54 | 45,0 |
| 23:00 | Espanyol–Celta | 2,5 Alt | 1,86 | %53 | 53,8 |
| 21:00 | Piast–Zagłębie | MS1 | 2,18 | %52 | 45,9 |
En çok beğenilen fiyat/güven adayları o sırada Erokspor, Montpellier, Hull Alt. Fiyat eşiğinin üstünde olmak EV kanıtı değildir; örneğin Beşiktaş, Beer Sheva ve Espanyol öznel güveni başa baş eşiğinin altında. Gelecekte bunu ayrı işaretle, gerekçesiz önerme. İlk X2/1X görüşlerini son MS1/MS2 tercihi yerine geriye dönük sayma. Tek nihai tercih/maç.

## 9. 15 Aralık settlement — geçmiş karardan ayrı
15 Aralık 03:17 TSİ sunucu live_engine fixtures status=finished üzerinden 10 sonuç kontrol edildi. Orijinal karar değişmedi.
| Tercih | Fixture ID | Ev-depl skor | Sonuç | 1000 TL tekli net |
|---|---|---|---|---:|
| Juventus MS1 | m_3cM3xk | 1-2 | L | -1000 |
| Benfica MS1 | m_3aTcYX | 3-2 | W | +420 |
| Hull Alt | m_1AVQBI | 2-0 | W | +960 |
| Erokspor MS2 | m_29poF5 | 0-2 | W | +1160 |
| Montpellier MS2 | m_0ZTtrP | 0-0 | L | -1000 |
| Beşiktaş MS2 | m_4EXqjt | 1-3 | W | +550 |
| Beer Sheva MS2 | m_1ZbJHk | 1-3 | W | +720 |
| Kifisia MS1 | m_0oJT4h | 2-2 | L | -1000 |
| Espanyol Alt | m_0c0TBD | 1-1 | W | +860 |
| Piast MS1 | m_2KuTo6 | 3-1 | W | +1180 |
7/10 = %70, varsayımsal 10.000 TL yatırım, 12.850 TL brüt dönüş, +2.850 TL net, ROI %28,5. Gerçek bahis/komisyon/vergiler doğrulanmadı. 13 Aralık önceki sohbet 12/15 (%80) bildirdi; birlikte 19/25 (%76) fakat 13 Aralık kayıtları bu işlemde yeniden denetlenmedi; iki günlük örneklem uzun vadeli başarı kanıtı değildir.

## 10. Hatalar ve öğrenme
- Juventus: küçük TD örneklemi ve eksik haberine rağmen en yüksek güven. Sonuç kayıp; bunun tekil nedenini maç sonrası taktik kanıt olmadan kesinleştirme.
- Montpellier: genel pres/alan üstünlüğünün deplasman galibiyetine aşırı taşınması; saha puanı düşük ve rakip dönüşleri. Sonuç beraberlik.
- Kifisia: gerçek zıt form sinyali ama düşük ev galibiyeti ve yüksek beraberlik riski. 1X ilk görüşü tuttu fakat nihai MS1 kaybetti; yalnız nihaiyi say.
- Önceki günün dersi: Brann 0-2 (2,18/1,05 xG), Rapid 2-2 (2,58/1,84), Bayern 1-3 (1,07/4,11), Hajduk 0-2 (1,47/1,19; Rijeka kontratak xG1,05), Fiorentina 0-1 (2,18/0,63). Sonuç ve süreç aynı değildir, rakip geçiş mekanizması önemlidir; xG üstünlüğü kesin maç üstünlüğü değildir.
- Kazanan seçimlerde de süreç hatalarını incele. Tek gün sonuçlarıyla ağırlık optimize etme. Güven sıralaması başarılı sonuç oranıyla aynı şey değil.

## 11. Geliştirme yol haritası — uygulanmış değil
1. Rakip profiline göre koşullu oyun gücü: pres yoğunluğu, possession, direct/fast, düşük blok, build-up, alan ve duran top karakteri; benzer rakipleri yalnız maçtan önce bilinen profillerle seç. Yeterli ortak metrik ve örneklem, belirsizlik ve karşı kanıt.
2. Skor bağlamı: denge, önde, geride; 0-0, ev önde, depl önde senaryoları. Dakika ağırlıklı xG/xGA/15 ve diğer güvenilir metrikler, erken/geç gol, kırmızı kart ayrımı. 14 Aralık çok metrikli hesapta sistematik uygulanmadı.
3. Bütün metriklere rakip gücü, saha, skor ve tempo düzeltmesi; reaktif ve proaktif stillerin değerini ayrı mekanizma bazında ölç. Duran top xG/fırsat, geçiş xG/fırsat, pozisyon kalitesi/verim gibi paydaları doğrula.
4. TD, kadro ve oyuncu katkısı: doğrulanmış güncel değişim, gerçek dakika/rol, yeni vs eski eksik, alternatif. Küçük örnekleme shrinkage ve belirsizlik; kesin sayısal NEWS ağırlığı henüz yok.
5. Eşit grup/metric ağırlıklarını walk-forward geçmiş testlerle öğren; lig bazında karşılaştır, korelasyon ve çift sayımı azalt. Sadece kazanan örnekleri seçme; kronolojik train/validation/test, as-of leakage testi, sabit benchmark.
6. MS1/X/MS2 olasılıkları toplamı 1 olacak şekilde beraberlik riskini ayrı öğren; gol/BTTS kalibrasyonu ayrı. Güven aralıkları, Brier/log loss, reliability diagram ve minimum örneklem. Oran karşılaştırması için marj ve komisyon, gerçek fiyat zamanları, ROI ve drawdown. Pas kararı.
7. Tekrarlanabilirlik: kaynak/fixture kimliği, source revision, AS_OF, input hash, lig reference n, metrik n, uygun/elenen maçlar, coach, pencere, grup skorları, karşı kanıt, NEWS URL/tarih, SXF snapshot, karar ve sonradan ayrı settlement. Eksik kanıtı açıkça kaydet.
8. Üretim öncesi veri kalite/revision ve tam coverage kontrolü, bağımsız test ve kullanıcı onayı. Şu an kod kalıcı üretim modeline alınmadı; otomatik iş, yeni API, üretim değişikliği veya resmî rol değişikliği yok.

## 12. Yeniden kullanım için rapor şablonu
- Fikstür / gerçek başlangıç / karar AS_OF / kapsam.
- İki takımın mevcut TD, uygun maç sayıları ve tarihleri; 33 metrikten mevcut olanlar ve gruplar; lig referans n; son5 güç, 3+3/5+5 trend, ev/depl ve karşı kanıt.
- Oyun karakteri ve rakip mekanizması; ölçülen istatistik ile taktik hipotez ayrımı. Sonuç formu ve market geçmişi sonra.
- NEWS: BSD ve izinli kaynak doğrulaması; haber/tarih/URL/oyuncu rolü/alternatif/etki, belirsizlik. Çelişkileri koru.
- SXF market/selection/oran/timestamp, minimum fiyat, başa baş, kalibrasyon durumuna göre öznel güven veya gerçek p; değer kanıtı yoksa yalnız aday. Karar veya PAS.
- Sonuç sonrası ayrı satır: final skor, W/L/void, fiyat varsayımı, ROI, süreç doğruluğu ve öğrenme. Önceki tahmini değiştirme.

Bağlantılar: [NEWS rolü](../../news.md), [NEWS sohbet sürekliliği](../sohbet.md), [AGENTS](../../../AGENTS.md), [NEWS metodolojisi](../../../methods/news_methodology.md). Bu dosya resmî kuralları geçersiz kılmaz.
