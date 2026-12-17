# 17 Aralık 2026 — İkinci araştırma ve doğrulama (PARTIAL)
Önceki ön aday raporu değişmedi: [ilk kesit](2026-12-17-on-analiz.md). Denetim 17:40–17:50 TSİ; tarihsel cutoff 17:24:23, güncel SXF 17:44:03; BSD 17:46:33. Al Ittihad kickoff sonrası sonuç/veri araştırılmadı. 7 maç/14 takım, ilk aşama 186 benzersiz takım-maç kontrolü; Hajduk isim varyantı ek 4 = 190 takım-maç/183 ayrı match ID. 190/190 stats xG = match_intelligence xG; 17/190 xG raw shots vs stats farkı >.10 (iki tarafın herhangi biri), 9 gol olay skoru uyumsuz, hiçbir eksik xG stat; 186 ana kontrolde duplicate shot ID 0 ve cutoff sonrası kullanılan raw revision 0; ek 4 xG ve event teyidi yapıldı. Own goal event team_id scoring side, şut üretiminden ayrı. Repeated goal events/VAR belirsizliği nedeniyle skor ağacından skor uyuşmayanlar çıkarıldı. Goal-minute shot sırası belirsiz olduğunda bütün o dakika şutları konservatif sensitivity için dışarıda bırakıldı; bu oranlar gerçek xG/15 toplamı değildir. Son5 gerçek arşiv ile temiz 11v11 farklı; geç kırmızı maçları pre-red segment ayrı. Tam arşiv dışı kupa/lig var, 'son5' tüm gerçek takvim iddiası değil. [33 metrik ve her pencere n/ID/coverage](2026-12-17-dogrulama-33-metrik.txt). Metrikler yeniden toplandı, ancak tüm türetilmiş metrik ham aksiyonlardan bağımsız yeniden hesaplandı iddiası yok. Raw kaynak doğrudan read-only current_response/raw_responses gzip ve match_intelligence. 61 outlet/maç-domen denemesi (her maç BBC/Sky/ESPN/Reuters/Guardian/UEFA; Ajax VI/NOS/Marca/AS/Mundo Deportivo; Monaco L’Equipe/RMC; Midtjylland Bold/Tipsbladet/DR; Thun SRF/Blick; Gent Sporza/RTBF/VoetbalPrimeur/Walfoot/TV2/VG/NRK). Her outlet için gerçek sorgu gönderildi; birleşik sonuç limitinde dönmeyenler 'ilgili içerik dönmedi' (erişim yok veya haber yok demek değil). Kaynaklar aşağıda; tam haber/oyuncu on/off, tüm tarihsel WS+ zincirleri ve skor ağacı eksik. WS+ pilot: 183 eski maçtan 12 pitchID map, 8 aksiyonlu/4 sıfır aksiyon; 4 capped, her aksiyonlu kayıtta unknown frames; süreklilik kesin kanıt değil. 14 bölüm aşağıda açık N/A/PARTIAL ile. Bu yedi maç yeniden incelendi; 44 maçın tümünün tamamlanmış olduğu iddia edilmedi. Nihai karar 0.

# Al Riyadh – Al Ittihad
## 1. Kimlik ve kalite
332ad26a-92bf-4b0d-8703-7c94bcc0843c · Pitch m_44eQYg · BSD 654230 · 17:45 TSİ. 11/11 temiz 11v11 n.

## 2. Bağlam
Suudi Pro Ligi, iki takım eşleşmesi doğrulandı. BSD Dulac/Wissing; tablo ayrıntısı eksik.

## 3. Form
Riyadh gerçek son5 arşiv 1G1B3M 4:14, xG/xGA 1.184/1.998; Ittihad 2G3B 7:4, 2.178/1.148. İlk kırmızıya kadar ham xG/90 1.298/1.940 (405 dk) vs 2.166/1.100 (450 dk).

## 4. Ev profili
Riyadh ev5 1.156/1.794; açık oyun xGA 1.58 genel son5. Qadsiah 0–6 ham xGA 5.23 vs stats 5.07; izole aykırı. Abha 0–0 45. dakika kırmızı, ilk 45 xG .12/.29.

## 5. Depl profili
Ittihad depl5 1.942/1.436, 2G2B1M, açık oyun xG 1.824 son5. En-Nesyri 11 temiz maçta 646 dk, 7.92 ham xG; Bergwijn 754 dk 4.79.

## 6. Geçmiş gerçek maçlar / WS+
Riyadh Qadsiah, Fateh, Hazem, Abha; Ittihad Neom, Khaleej, Ahli. Son maçların xG stats ve hesaplanmış arşiv eşleşti; kendi kalesine gol dikkate alındı. Ittihad–Ahli BSD mapping var, aksiyon yok.

## 7. Benzer rakipler
Riyadh Qadsiah 0–6 .56, Kholood 2–0 .71, Hazem 2–6 .80. Ittihad Khaleej 2–2 .46, Abha 1–1 .50, Ettifaq 4–1 .63. Benzer örneklerden ikisi beraberlik.

## 8. Taktik çarpışma
Ittihad açık oyun üretimi ve Riyadh savunma gerilemesi güçlü gerekçe; Riyadh evde ilk gol attığında 3/3 kazanmış, Ittihad depl erken geride 2–3/2–2; otomatik galibiyet değil.

## 9. Oyuncular ve kadro
Confirmed XIs 13:52 UTC BSD. En-Nesyri/Bergwijn/Aouar ilk11. Hamed Al-Ghamdi BSD-only. Riyadh Victor Lekhal 10 Aralık kırmızı fakat bugünkü confirmed XI dışında; ceza teyit edilmedi.

## 10. NEWS
6 uluslararası outlet arandı; ilgili güncel bağımsız teyit dönmedi.

## 11. Skor ağacı
Ev erken geride 2/2 kayıp, Riyadh ilk gol for middle/late 3/3 galibiyet; Ittihad erken önde 2G, erken geride B/M, orta önde B; verified venue n5/5. Ham skor grubu dakika eşitliği belirsiz, gol-dakika şutlarını dışlayan konservatif rapor ayrı.

## 12. Fiyat öncesi görüş
MS2 futbol yönü korunur; beraberlik ciddi risk. KG/Üst ayrı kilit yok.

## 13. SXF ve karar
1.61, pre-kickoff snapshot 17:44:03; kickoff geçti, yalnız eski aday doğrulanıyor, yeni öneri yok. PARTIAL.

## 14. Maç sonrası
Henüz settlement yapılmadı; önceki as-of saklanır.

# Ajax – Getafe
## 1. Kimlik ve kalite
bc5a0efc-9118-4aab-abea-6f05494b0b6d · Pitch m_39esVc · BSD 601318 · 23:00; 17/11 temiz n.

## 2. Bağlam
UEFA son tur; Ajax 9 puan 10., Getafe 4 puan 25.; Ajax top8, Getafe mevcut durumda galibiyet arıyor.

## 3. Form
Gerçek son5 arşiv Ajax 3G1B1M 11:4 xG/xGA1.934/1.138; Getafe 1G1B3M 4:7 1.938/1.536. Getafe 5.22 Inter aykırı: diğer dört 1.118 xG. Ajax son5 ilk kırmızıya kadar xG/90 1.913/1.155 (445 dk); Getafe 2.029/1.746 (417 dk), Inter hariç 1.112/2.034 (327 dk).

## 4. Ev profili
Ajax ev temiz5 4G1B, 12:1, 1.872/.852; CS 20.8, şut19. Utrecht 4–0 skoruna rağmen 5 gol olayı, skor ağacında çıkarıldı.

## 5. Depl profili
Getafe depl temiz5 0G2B3M, 1:7 .654/1.578; CS4.6, possession %37.4. Son günlerde Valencia ve Sociedad maçında geç kırmızı; ilk 88 dk Sociedad 1.04/2.15, Valencia ilk 90 1.33/1.96. Üretimin tümü yok değil.

## 6. Geçmiş gerçek maçlar / WS+
Ajax Cambuur 2–1 (85' rakip kırmızı), Utrecht 4–0, STVV 0–2; STVV WS+ 1923 aksiyon kapsama uygun fakat 53 unknown; Getafe Sociedad, Inter 4–1 (5.22 stats, 5.41 raw; WS+ capped/2 disconnect), Valencia 0–3. Inter aykırı.

## 7. Benzer rakipler
Aynı lig çapraz stil benzeri yok; N/A. Ligler arası ham kıyas güç olarak kullanılmadı.

## 8. Taktik çarpışma
Ajax'ın evde dengedeki üretimi ve Getafe deplasman düşük hücum verimi belirgin. Getafe kazanmak zorunda fakat dengede düşük tempo beraberlik riski.

## 9. Oyuncular ve kadro
BSD 14:32 UTC predicted, Ter Stegen/Marcos Leonardo hâlâ injured; NOS/Michel dönüş, VI antrenmanda görüldü, Edvardsen ayrı çalıştı ve NOS yok diyor (BSD predicted XI içinde). Terrats 5 start, 323 dk, 1.70 şut xG, 13 key pass son5; 14 Aralık kas sorunu ilgili haber, kesin statü açık. Mangala 203 dk, 2 start. Arokodare 347 dk 2.33 xG.

## 10. NEWS
11 outlet arandı; NOS ve VI güncel kadro haberi okundu, Mundo Deportivo Getafe/Terrats haberi amp erişilemedi; 17 Aralık kriz haberi ve AS/Bordalás açıklaması (gerginliğin çözüldüğü beyan) karşı kanıt. https://nos.nl/artikel/2644186-berghuis-ter-stegen-en-drietal-terug-bij-ajax-voor-getafe-edvardsen-ontbreekt ; https://www.vi.nl/nieuws/ajax-training-voor-afsluiter-tegen-getafe-berghuis-janse-leonardo-en-ter-stegen ; https://www.mundodeportivo.com/futbol/getafe/20261216/1004263949/bordalas-no-arrepentido-hablado-solucionado.html

## 11. Skor ağacı
Ev gol olayı tutarlı 4 ev maçında 3G1B, ilk golü Ajax; geride örnek yok. Getafe 5 depl: ilk golü yediği 4 maç 1B3M, 0–0 bir. Dengede 285 dk konservatif .081/.187 xG/15 (gol dakikası şutları dışlandı), Ajax 180 dk .25/.10. Tam ağaç eksik.

## 12. Fiyat öncesi görüş
MS1 öncelikli aday; beraberlik ters senaryo. İlk11, Terrats ve kaleci gerçek status beklenmeli.

## 13. SXF ve karar
1.52, 17:44:03 TSİ, başa baş %65.79. PARTIAL, öncelikli aday.

## 14. Maç sonrası
Henüz settlement yapılmadı; önceki as-of saklanır.

# Crewe – Salford
## 1. Kimlik ve kalite
95bf393d-0e45-4ba0-afb7-71d2a01e8d77 · Pitch m_3rEsg8 · BSD 224775 · 23:00; 18/16.

## 2. Bağlam
League Two Mornflake; Sky fikstür doğru. Arşiv kupaları içermez, 6 Aralık Crewe Plymouth maçını istatistik penceresine eklemedim.

## 3. Form
Crewe son5 11:12 1.39/2.152; Salford gerçek arşiv son5 5:6 .786/1.398, temiz son5 6:6 .934/1.22. Son5 pre-red 90 dk 1.416/2.162 (450 dk) vs .842/1.341 (418 dk).

## 4. Ev profili
Crewe ev temiz5 KG5/5, xG/xGA1.37/1.16; güncel savunma daha kırılgan. McNeill son5 367 dk 3.45 şut xG; Josh March 247 dk .11 xG.

## 5. Depl profili
Salford depl temiz5 KG4/5, 11:7, 1.314/1.256. Son5 üretimi belirgin düşük; Langstaff 453 dk 1.05 xG, Cesay 351 dk .70, Sarpong-Wiredu 456 dk .76.

## 6. Geçmiş gerçek maçlar / WS+
Crewe Grimsby 2–3, Accrington 2–0, Cheltenham 2–4; Salford Gillingham 1–2 (xGA raw2.41 vs stats2.22), Tranmere1–2, Colchester1–0. WS+ Cheltenham/Colchester mapping fakat 0 aksiyon.

## 7. Benzer rakipler
Saha eşleşmeli 6/6 KG; Crewe Grimsby xG1.42/3.18, Rochdale1.49/.87; Salford Oldham1.62/.79, Tranmere1.23/1.31, Bristol Rovers .64/1.61, Walsall2.31/1.70. Karşı saha analoglarında Exeter0–2 ve Accrington2–0; tüm analoglar KG değil. Salford Bristol depl 2 gol .64 xG; bitiricilik etkisi.

## 8. Taktik çarpışma
Crewe savunması rakip hücumunu açabilir, Salford gol sonrası rakip riskini artırıyor; fakat Salford son5 hücum düşük ve Crewe'nin on-side xG birkaç maçta yetersiz.

## 9. Oyuncular ve kadro
17:32 TSİ BSD predicted, 17:46 sorgusunda aynı oyuncular ve boş eksik listeleri; ikisi de kesin fitness değil. Aday McNeill/Langstaff predicted.

## 10. NEWS
6 uluslararası outlet arandı. Sky maç bilgisi, geçmiş skorlar okundu. Guardian tablosu aramada göründü fakat açma erişilemedi. Kulüp Salford bilet/fixture ayrı deneysel teyit, kadro yok. https://www.skysports.com/football/crewe-alexandra-vs-salford-city/7341705130658801232

## 11. Skor ağacı
Crewe ev 5/5 event-score uyumlu KG; erken geri 2/2, öne 2/2 ve orta geri 1/1. Salford depl ilk gol for erken/orta 3/3 KG; geride erken 1/1, geç 0/1. Sonuç sayısı kalibre olasılık değil.

## 12. Fiyat öncesi görüş
KG Var öncelikli aday; Salford 0 gol en güçlü karşı senaryo. Kupa eksikliği ve kadro teyidi gerekiyor.

## 13. SXF ve karar
1.71 (%58.48 başa baş), 17:44:03. PARTIAL, öncelikli aday.

## 14. Maç sonrası
Henüz settlement yapılmadı; önceki as-of saklanır.

# Monaco – Lincoln
## 1. Kimlik ve kalite
5abb6576-0d79-44ad-8724-da7f47c059dd · Pitch m_3UxMvy · BSD 601324 · 23:00; n18/4.

## 2. Bağlam
UEFA lider Monaco 13 puan ve top8 çok yakın, Lincoln 3 puan. Monaco birincilik, 3 gün sonra kupa. Avrupa maçları teyit.

## 3. Form
Monaco son5 12:10, 1.414/1.440, her maç KG. Lincoln 5 Avrupa gerçek maç 4:12, .278/2.832, dört maçta skor golü, bunlardan Hajduk maçı kendi kalesine. Temiz4 3:10 .212/2.965; pre-red 383 dk .233/2.825.

## 4. Ev profili
Monaco ev5 xGA .666, açık .316; fakat son3 Angers2–1, Brighton2–2, Rennes2–4; Rennes ham hücum2.05 vs stats1.48 büyük fark. Savunma sezon değil güncel risk.

## 5. Depl profili
Lincoln çok düşük üretim ama yalnız 1 temiz depl örneği Egnatia 1–2. Rakip kendi kalesine golünü gerçek şut üretimi diye sayma.

## 6. Geçmiş gerçek maçlar / WS+
Rennes/Brighton WS+ aksiyon 2081/1870, capped yok, unknown77/49. Lincoln Midtjylland 0–4, WS+ 1667 capped, disconnect2. 4 temiz maç raw xG ve stats uyumu iyi.

## 7. Benzer rakipler
Ligler arası aynı lig stil analogları yok; N/A.

## 8. Taktik çarpışma
Monaco yoğun saha kontrolü; Lincoln nadir kontra/duran top tehlikesi. Monaco öne geçince savunma açılıyor, erken gol sonra gevşeme önemli.

## 9. Oyuncular ve kadro
BSD predicted, Brunner/Vanderson/Salisu eksik listesi. Vanderson son5 dört start 320dk, 8 key pass; resmi kulüp seçimi ve tedavi bilgisi ayrı deneysel. Dier/Sané predicted; kesin XI yok.

## 10. NEWS
8 outlet arandı; UEFA skorlar okundu, RMC maç sayfası kadro açıklanmadığını söylüyor. Kulüp basın toplantısı ayrı deneysel (TD orta blok savunma düşüşünü kabul ediyor); https://www.asmonaco.com/fr/news/conference-de-presse-lincoln-filipe-luis-si-lon-ne-se-donne-pas-a-100-contre-lincoln-on-va-souffrir

## 11. Skor ağacı
Monaco ev5 başlangıç ilk gol 3 kez for (2–2, 3–0, 2–0), 2 kez against (1–1,2–1). Lincoln depl tek örnek ilk gol orta bölümde rakipten sonra 1–2. Lincoln KG Yok tezi küçük saha n.

## 12. Fiyat öncesi görüş
KG Yok bağımsız zayıf Lincoln hücum tezi; Monaco savunma güncel risk ve tek venue n nedeniyle BEKLE.

## 13. SXF ve karar
1.67 (%59.88), 17:44:03. PARTIAL.

## 14. Maç sonrası
Henüz settlement yapılmadı; önceki as-of saklanır.

# Midtjylland – Hajduk
## 1. Kimlik ve kalite
0d003d09-2978-453a-81d1-1752ba38a8cc · Pitch m_26MJSg · BSD 601348 · 23:00. Hajduk alias correction 1→17 clean n; Midtjylland17.

## 2. Bağlam
UEFA lig aşaması son maç; Midtjylland 7 puan, Hajduk 6; ikisi de puana ihtiyaç. Kupa maçları mevcut arşivde eksik. UEFA aynı TD adı Gonzalo García, BSD aynı; arşiv Gonzalo Manuel García García diğeri.

## 3. Form
Midtjylland son5 temiz 4G1B 11:1,1.75/.714; Hajduk alias corrected son5 3G2M 7:6,1.628/1.108; son5 actual archive 2G3M 6:10,1.434/1.338. Pre-red xG/90 1.76/.722 vs 1.591/1.193.

## 4. Ev profili
Midtjylland ev5 3G1B1M 10:7,2.28/1.334; son5 iyi, Avrupa ev geçmiş STVV0–1/Ajax1–6 (UEFA).

## 5. Depl profili
Hajduk depl clean5 3G1B1M 6:4,1.364/.962; tüm TD n17 10G2B5M 29:19. Avrupa son3 mağlubiyet, Nordsjaelland 0–4 45' kırmızı ve kırmızıya kadar .11/.04 xG, top üretimi zayıf ama sonucun tümü 11v11 değil.

## 6. Geçmiş gerçek maçlar / WS+
Alias 4 ekstra: Ajax2–1 (m_4Ulbll), Thun1–0(m_2XMbf3), Lincoln0–1(m_03vbsy own goal), STVV0–2(m_1dk1dM stats xGA1.65 ham1.98). Hepsi stats/arşiv xG match. Midtjylland–Lincoln WS+ 1667 capped.

## 7. Benzer rakipler
Aynı lig çifte stil analoğu yok, N/A.

## 8. Taktik çarpışma
Midtjylland hücum gelişimi kanıtlı; Hajduk'un depl fiziksel savunma profili öncekinden güçlü. Kupa/lig Avrupa performans ayrımı.

## 9. Oyuncular ve kadro
Hajduk Šotiček 232dk 3 start, .59 xG; Hadzikadunic 184dk 3 start, ceza (BSD+ kırmızı). Livaja Tipsbladet haberinde sorun, BSD listesinde yok. David Martínez Midtjylland predicted XI ama Tipsbladet sakat diyor. Kesin XI gelmedi.

## 10. NEWS
9 outlet arandı; UEFA oyuncu/TD/fixture; Tipsbladet 16 Aralık takım haberi (tahmin kısmı yok sayıldı), Midtjylland kupada Kopenhag3–0 / 2–0. https://www.tipsbladet.dk/nyhed/conference-league/fc-midtjylland-hajduk-split ; https://www.uefa.com/uefaconferenceleague/clubs/52359/squad/

## 11. Skor ağacı
Midtjylland ev erken önde 2G, geride erken 1G1B, geride orta 1M. Hajduk depl 5, ilk kendi erken 1G1B, geç1G, erken geride1G, geç geride1M. Tam kadro alternatifleri eksik.

## 12. Fiyat öncesi görüş
MS1 zayıflatıldı; ev avantajına rağmen Hajduk savunma örneklemi ve Avrupa ev kayıpları, oran başa baş eşiği yüksek.

## 13. SXF ve karar
1.49 (%67.11), 17:44:03. PARTIAL BEKLE.

## 14. Maç sonrası
Henüz settlement yapılmadı; önceki as-of saklanır.

# CSKA Sofia – Thun
## 1. Kimlik ve kalite
ab99d693-f1d2-4c54-8db6-a7b3367d0529 · Pitch m_0fyAsg · BSD 601334 · 23:00. 3/17 clean n.

## 2. Bağlam
UEFA 26. 4 puan ve 31. 3 puan; iki takıma da kazanma ihtiyacı mevcut, diğer sonuçlara bağlı. CSKA domestic data yok.

## 3. Form
CSKA beş Avrupa 1G1B3M 6:8, 1.516/1.654, 4/5 KG; temiz3 1–2 üç kez, 1.14/1.973. Pre-red 430dk 1.442/1.532. Thun son5 8:12 1.674/2.376.

## 4. Ev profili
CSKA KuPS 1–0; ilk 84 dk 2.46/.30, Nordsjaelland 2–2 76' red (rakip). İki clean ev maçında 1–2, xG1.18/1.68.

## 5. Depl profili
Thun depl clean5 10:14 1.45/2.282, KG4/5; UEFA depl 0–1 Twente, 0–4 Ajax, ikisinde gol yok. Domestic performansı doğrudan Avrupa'ya taşımama.

## 6. Geçmiş gerçek maçlar / WS+
CSKA Monaco, Pana, Trabzon, KuPS ve Nordsjaelland. Thun Lugano son maçında 1–2 skora karşı ekstra 90' isimsiz gol olayı; ham xG1.14/stats1.04 farkı. Gent WS+ 1691, Lugano 1706 capped. CSKA WS+ mapping yok.

## 7. Benzer rakipler
Stil benzerliği N/A; CSKA sadece Avrupa, domestic arşiv yok.

## 8. Taktik çarpışma
Thun savunma kırılgan, CSKA'nın KuPS hücum üretimi olumlu; ancak Thun skor dengede zayıf, Avrupa depl üretimi sınırlı ve orta saha belirsiz.

## 9. Oyuncular ve kadro
BSD güncel liste 5→8 oyuncu; Käit/Roth (son5 3+3 start, 284+272 dk), Balaruban yeni listede. Predicted Kristal/Strannegard girdi. Christoffersson 131dk 1.33 xG son5 eksik BSD-only; Labeau 5 start 420dk 2.16 xG. Teyit yok.

## 10. NEWS
8 outlet arandı; UEFA fixture/sonuçlar okundu, SRF/Blick takım haberleri dönmedi. Club fan seyahati kadro kanıtı değil. https://www.uefa.com/uefaconferenceleague/news/02a8-217779a8ad3a-b4c75bb82a48-1000--conference-league-league-phase-fixtures/

## 11. Skor ağacı
CSKA venue n2 first for/against birer, ikisi KG. Thun 3/5 event tutarlı venue, 2/3 KG, 0–4. Dengede 103dk gol-dakika shot hariç .033 xG/15; çok küçük n. Erken gol açabilir, ilk gol gecikirse ters.

## 12. Fiyat öncesi görüş
KG Var zayıflatıldı. Gol ihtiyacı tek başına yeterli değil ve yeni Thun orta saha kaybı tezi kırıyor.

## 13. SXF ve karar
1.59 (%62.89), 17:44:03. PARTIAL BEKLE.

## 14. Maç sonrası
Henüz settlement yapılmadı; önceki as-of saklanır.

# Gent – Brann
## 1. Kimlik ve kalite
74fb2a1b-fba6-467e-a5e2-7aa4c28663b2 · Pitch m_4aAK0X · BSD 601384 · 23:00 n15/15.

## 2. Bağlam
Gent 8 puan 18., Brann 10 puan 9.; ikisi top8 için oynuyor, Gent playoff garanti. Gent teknik direktörü rotasyon az ancak fiziksel riske girmeme.

## 3. Form
Gent actual last5 1G2B2M 7:9, .998/1.472; pre-red 416dk .870/1.508. Brann last5 2G3M6:9 1.516/1.364, pre-red450dk1.514/1.380.

## 4. Ev profili
Gent ev5 9:2 fakat son5 oyun üretimi gerilemiş. Van der Heyden son5 5 start 458dk; doubtful ciddi.

## 5. Depl profili
Brann depl5 11:12 xG1.32/1.788; possession61.8, PPDA7.914; son maç Aalesund yenilgisine rağmen xG2.18/1.05.

## 6. Geçmiş gerçek maçlar / WS+
Gent STVV 2–2 (rakip 90' red), Union1–3, Thun3–2. Brann Aalesund0–2, Braga1–0, Sarpsborg2–3; Braga WS+ capped, Gent-Thun 1691. Brann bazı gol olayları çift (KFUM/Kristiansund vb), iki venue state maçı çıkarıldı.

## 7. Benzer rakipler
Aynı lig karşılıklı analog yok; N/A.

## 8. Taktik çarpışma
Gent ev avantajı var ama yeni üretim düşüşü ve Brann baskısı ev üstünlüğünü bozabilir. Gent önde rakibin üretimi yükseliyor.

## 9. Oyuncular ve kadro
BSD predicted Van der Heyden ilk11 ama VoetbalPrimeur doubtful. Burgess, Ngom, De Vlieger; Brann 6 BSD-only. Kesin kadro yok.

## 10. NEWS
13 outlet arandı. VoetbalPrimeur 16/17 Aralık coach/expected XI okundu; UEFA eski 3 maç tablosu kullanılmadı, 5 maç sonuçları doğrulandı. https://www.voetbalprimeur.be/nieuws/2171080/vermoedelijke-opstelling-kaa-gent-tegen-sk-brann.html ; https://www.voetbalprimeur.be/nieuws/2170991/rik-de-mil-over-belang-van-kaa-gent-brann.html

## 11. Skor ağacı
Gent ev ilk gol 5/5, 4G1B; önde 200dk konservatif .175/.206 xG/15, +2 17dk .0/.618 küçük. Brann venue event tutarlı n3; geride 1B? 2B1M; iki event tutarsız. İlk gol Gent lehine garanti değil.

## 12. Fiyat öncesi görüş
MS1 geri çekildi, PAS. Genel form ve kadro belirsizliği aleyhte; yeni market zorlanmadı.

## 13. SXF ve karar
2.02 (%49.50), 17:44:03. PARTIAL PAS.

## 14. Maç sonrası
Henüz settlement yapılmadı; önceki as-of saklanır.
