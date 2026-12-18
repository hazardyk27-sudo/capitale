# PREMATCH — Derin maç analizi standardı v1.1
Onay/talep: kullanıcı, 16 Aralık 2026. Kapsam: NEWS ile yapılan **deneysel ortak maç önü sohbet araştırması** (STATS + NEWS + SXF); resmî NEWS v2.1.2 tarafsız, tahminsiz ve kaynak listesiyle sınırlı kalır. Bu doküman bir üretim algoritması, kalibre tahmin modeli veya resmi NEWS validator'ı değildir. Kullanıcının talebi: her maçı aynı kapsamlı şablonla, kayıtları açarak, titizlikle incelemek; ortalamaları sıralayıp tercih üretmemek.

Güncelleme (19 Aralık 2026, kullanıcı talimatı): **SXF sinyalleri yalnızca ek bilgidir; futbol tahminine ve puanlamaya ağırlıkları kesinlikle %0'dır.** Bu kural önceki raporlardaki SXF ağırlıklandırmalarının yerine geçer.

## 0. Çalışma sözleşmesi
- Önce SXF fikstür evreninin tamamını listele; STATS/BSD/kupa verisiyle ID, iki takım, lig/seviye, cinsiyet/yaş kategorisi, yer/saat ve maç formatını eşleştir. Saat TSİ, AS_OF UTC+TSİ, kaynak veri zamanı ayrı. Başlamış/ertelenmiş/yanlış kimlik/format dışı maçları gerekçesiyle ayır; fixture kimliğini tahmin etme.
- Her fikstür için bir dosya/kayıt ve aşağıdaki aynı bölüm başlıkları. Araştırma yapılamayan bölüm veya maç: N/A (neden) ya da INCOMPLETE; hiçbir eksik veri sıfır değil. Tüm maçlar tamamlanmadan tam tarama iddiası yok. Ön eleme bir analiz değildir. Uygun veri yoksa sadece kaynakla destekli sınırlı tespit veya PAS; listeyi uzatmak için uydurma.
- Sıra: ham kayıtlar → iki takımın karakteri → rakip eşleşmesi → güncel kadro/NEWS → senaryolar → **futbol görüşü, yön, puan (100 üzerinden) ve sıralamayı dondur** → SXF fiyatı ve yalnızca ayrı ek bilgi olarak sinyaller. Futbol değerlendirmesini SXF sinyallerini, para akışını ve piyasa hareketlerini görmeden tamamla. Oran düşükse başka marketi sırf fiyat için seçme. Yeni doğrulanmış futbol verisi gelirse gerekçesiyle güncelle; SXF tek başına hiçbir değişiklik gerekçesi olamaz. Eski as-of kayıtları değişmez.
- **SXF kesin kuralı (%0 ağırlık):** Resmî veya ön sinyal, para hacmi/yoğunlaşması, T-6/T-8/T-24, sharp/insider etiketi, oran düşüşü/yükselişi ya da başka piyasa göstergesi futbol tahminini, market yönünü, 100'lük puanı, güven seviyesini, aday sıralamasını, aday seçimini veya eleme kararını hiçbir şekilde artırmaz, azaltmaz veya değiştirmez. SXF sinyali olmayan maç dezavantajlı değildir. Fikstür envanteri ve mevcut minimum oran kontrolü ayrı işlevlerdir; bunlar SXF sinyal ağırlığı sayılmaz.
- 33 temel metrik zorunlu hesaplama matrisi; **tavan değil**. İlgili tüm diğer güvenilir veri alanları kullanılacak. Her ölçüm kaynak, tanım, birim, dönem, n, eksik/kalite bilgisiyle raporlanır. Metrikler birbirini tekrar ediyorsa birden fazla bağımsız kanıt diye sayma. Öznel görüşü p/EV olarak sunma; garanti yok.
- Yeterli veriyle bir maçın iki tarafına aynı kapsamda bak; en az son 3 uygun maçın tekil dosyasını ve bulunan en benzer karşılaşmaları gerçekten aç. Üçten azsa hepsini aç, küçük örneklem yaz. Yalnız sonuç satırı veya ortalama okumak bu işi tamamlamaz. Daha fazla maç gerekiyorsa genişlet; olumlu/olumsuz örnekleri dengeli incele. Video izlenmediyse izlendi deme; olay verisiyle yapılmış rekonstrüksiyon ayrı.
- Dünkü/önceki tüm hata derslerini [günlük](../gunluk.md) üzerinden analizden önce oku. Güncel hipotezler, ters senaryolar ve sonuç sonrası inceleme aynı dosyaya işlenir.

## 1. Kaynak/envanter ve veri kalitesi
| Alan | Ev | Depl | Kaynak/revizyon/eksik |
|---|---|---|---|
| Fikstür, TD, lig, saha, taraf kimliği | | | |
| 33 temel metrik (genel, son3, önceki3, son5, önceki5, saha, skor durumu) | | | |
| Ham shots, events, stats, lineups, advanced, advanced/network, advanced/players, players/halves, momentum | | | |
| BSD tarihsel olay/WS+ ve doğrulanmış kayıt sürekliliği | | | |
| Güncel BSD lineup ve iki tarafın unavailable_players | | | |
| Onaylı NEWS kaynakları ve yayın tarihleri | | | |
| SXF (yalnız fikstür kimliği; fiyat ve sinyaller bölüm 12'de ayrı ek bilgi, futbol kilidinden sonra) | | | |

CAPITALE salt okunur kaynakları: /opt/capitale-stats-v2/archive-v1/archive.sqlite3 (matches, teams, leagues, quality, current_response, raw_responses, match_features, match_intelligence, derived, live_intervals), archive_projection.source(c,match_id,endpoint); live_engine.sqlite3 fixtures/observations/snapshots; BSD mevcut yetkili endpoint ve doğrulanmış yerel arşiv, SXF fixtures/moneyway_snapshots. Kaynak kimliği ve endpoint kapsamı doğrulanmadan okundu varsayma. Raw response/metric version/revision ve fetched_at kaydet, tarihi cutoff sonrası revizyonu geriye dönük tahmin kanıtı yapma. Kalite alanına göre filtre; eksik tracking, minute granularity, kapalı/eksik WS bağlantısı, pas sonucu/alıcısı belirsizliği ve canlı/final xG ayrımını koru. Tracking yoksa oyuncuların off-ball dizilişini, blok kompaktlığını, gerçek basınç mesafesini veya koşularını kesin ölçtüğünü söyleme.

## 2. Maçın bağlamı ve hedefi
- Lig tablosu, puan/gol farkı, kalan maç ve hedef (şampiyonluk, playoff, düşme), kupa turu, tek/çift maç, rövanş skoru, uzatma/penaltı kuralları; motivasyonu gerçek hedef ve açıklamayla temellendir, sırf puana ihtiyaç var diye hücum bekleme.
- Son maç/kickoff aralığı, son 7/14 günde dakika/seyahat, sonraki maç, rotasyon beklentisi, saha tarafsız mı, zemin/hava/seyirci (kanıt varsa), maç temposunu değiştirebilecek doğrulanmış durum. Lig/kupa ayrımı.
- Mevcut TD'nin atanma tarihi, önceki ve güncel dizilişler, değişen taktik/oyuncular. Koç dönemlerini birleştirme; önceki dönem veya sezon gerekiyorsa ayrı referans.

## 3. Formu nedenleriyle incele
Her takım: sezon, mevcut TD, son 10, son 5, son 3, önceki karşılaştırma pencereleri, ev/depl, güçlü/zayıf rakipler, 11v11. Sonuç (G/B/M, puan, gol, ilk gol, clean sheet, gol atamama) ile oyun üretimi ayrı. Genel/form/saha karşılaştırmalarında ortak metrikler; her metrik için n, ortalama, mümkünse medyan/dağılım, aykırı maç, rakip zorluğu ve skor bağlamı.
- 33 metrik: hücum 8 (match_xg, open_play_xg, shots, sot, big, xgot, xt, sca); bölge 6 (box_entries, box_touches, final_third_entries, field_tilt, possession, opp_half); pres 4 (ppda, high_turnovers, counterpress_regains, ball_recovery_time); ilerletme 5 (progressive_passes, through_balls, carry_prog, passacc, buildup_attacks); savunma 5 (against_xg, against_sot, against_box, against_touch, against_open); duran top 3 (set_play_xg, against_set, corners); geçiş 2 (fastbreak_xg, against_fb).
- Grup z-skorunu yalnız aynı lig, dönem, referans n ve ortak metriklerde kullan; negatif yönleri çevir. Ligler arası ham/normalize puan kıyasını kalite farkı olarak alma. Ortalama skoru tahmine çevirmeden gerçek maçlardaki değişimi açıkla.
- Form sıçraması/çöküşü neden: kadro, TD, rakipler, saha, skor etkisi, maç temposu, kart, bitiricilik, fikstür zorluğu, şans. Her neden için kanıt ve karşı kanıt. Üretim artışı sonuç artışı mıdır? Eski form yeni rejimi maskeliyor mu? Notts örneği. Tüm 33'e deneysel rakip gücü düzeltmesi mümkünse uygula; tarihsel rakibin yalnız o gün öncesi son 4–8 uygun karşılaşması, common coverage; yapamadığın metrikleri açıkla. Skor, saha, tempo düzeltmeleri gerçekten hesaplanmadıysa işaretle.

## 4. İki takımın ayrıntılı oyun karakteri (her biri için ayrı)
Her satırda **ölçüm + gerçek maç örneği/ID/dakika + yorum + kırılganlık**. Birbirini tamamlayan metrikler, fırsat başına payda ve mümkünse skor dengesi.
| Mekanizma | İncelenecek veri |
|---|---|
| Topa sahip olma ve tempo | Possession/advanced possession, field tilt, pas/sekans, süre, direct_speed, rakip yarı saha, topu geri kazanma, skor/15 dk kırılımı |
| Oyun kurulum ve pres kırma | Build-up sayısı, progresif pas ve taşıma, ileriye pas oranı, pas ağı, tehlikeli top kayıpları, karşı pres sonrası çıkış; doğrulanmış aksiyon zinciri varsa |
| Yerleşik hücum | Set/normal açık oyun, merkez/kanat, orta ve cutback yalnız kaynak izin veriyorsa, CS girişleri, CS teması, şutsuz tehdit, xT/VAEP/SCA, şut/CS girişi ve xG/şut, tekrar üretilebilirlik |
| Direkt/hızlı hücum/kontra | Direct_attacks/speed, fastbreak etiketli xG ve şut; fırsat başına oran mümkünse, WS+ zaman/mesafe zinciri ayrı, geçişin tanımı ve kalite. Her hızlı hücum kontra değildir. |
| Pres ve karşı pres | PPDA + high turnovers, counterpress, recovery time, kazanım konumu/sonrası fırsat, rakip çıkış başarısı, presin sürekliliği; tek PPDA yeterli değil |
| Savunma | Rakip şut/CS giriş/temas/xG/şut, açık oyun xGA, hızlı/kontra xGA, savunma aksiyon x, müdahale/uzaklaştırma, kaleci ve şut kalitesi. Blok tipi yalnız gözlenebilir kanıtla hipotez |
| Duran top | Korner/serbest vuruş/penaltıyı ayır, hücum/savunma, shot situation, xG/100 korner (per-corner zincir yoksa proxy), uzman oyuncu, hava topu/ikinci top güvenilir ise |
| Bitiricilik ve kaleci | Gol-xG, xGOT, isabet/şut, şut konumları, yüksek kaliteli fırsatlar, kurtarış; tek maçtan oyuncu kalitesi sonucu çıkarma |
| Maç içi süreklilik | 15 dk dilimleri, ilk/ikinci yarı, ilk 15, son 15, gol sonrası 5/10/15 dk (ölçülebilir ise), değişiklik etkisi, skorla tempo değişimi, örneklem dakika |
| Oyuncu ve diziliş | Gerçek başlangıç dizilişleri, rol/dakika, oyuncu xG/xA/xT/VAEP, progresyon, pres/defans mevcutsa; birlikte oynama/alternatifler; pas ağı konumlarının tracking olmadığı belirt |

## 5. Gerçek geçmiş maç dosyalarını aç (ortalama yeterli değil)
Her takımın son 3 uygun maçını + en benzer en az 3 rakip maçını (varsa) ve ters örneklerini incele. Örnekleri sonuçlarına göre seçme; seçim ölçütünü maç öncesi rakip profiliyle dondur. Aynı maç birden fazla grupta sayılabilir ama bağımsız örnek sayısını şişirme.
| Tarih / fixture ID / rakip / saha | TD/ilk11/kart | Skor yolu | xG/xGA, şut kalitesi | 15 dk + skor durumu | Hücum türü/duran top/geçiş | Neyi gösteriyor / sınır |
|---|---|---|---|---|---|---|
| | | | | | | |
- Ham shots: konum, inside_box, xG, xGOT, situation, şutçu, dakika, gol/kaçan fırsat. Tek penaltı/büyük pozisyon toplamı şişiriyor mu? Aynı tür pozisyon tekrar üretildi mi?
- Events ve lineups: gol/kart/değişiklik sırası, oyuncu rolü; advanced/network, players ve halves ile pas/taşıma, pres ve rol bağlantısını destekle. Derived 15min ve score_state ile dönemsel resim; match_intelligence states/reactions ile dakika-ağırlıklı değerler. BSD WS+ mevcutsa güvenilir top kazanımı/kaybı/pas/taşıma zincirini zaman/mesafe/konum bazında aç, ID+timestamp; veri boşluğu varsa zincir icat etme.
- Maçın skoru başka, futbolu başka olabilir. Örn. Port Vale baskısı 0-2 sonrasında şişmiş olabilir. Oyun planı sonucunu test et; gerçek gol sebebi için ham olay/şut/video kanıtı yoksa hipotez olarak bırak.

## 6. Rakip benzerliği — karşılıklı, tarihsel, sahaya özel
A'nın geçmişte B gibi oynayan rakipleri; B'nin geçmişte A gibi oynayan rakipleri. Genel güç değil stil profili: possession, field tilt, PPDA, buildup, direct_speed/attacks, progressive, setpiece, fastbreak, high turnover, counterpress, recovery. Aday rakibin **o geçmiş maç öncesindeki** mevcut TD/son5 profilini kullan. Hedefin güncel profilini AS_OF öncesi hesapla. Aynı lig/ortak metrik, standartlaştırılmış mesafe; kullanılan özellikler, referans n, mesafe, eşik, n, tarih, saha, rakip gücü. Başlangıç deneysel RMS z mesafesi <=0,85 ve >=5 ortak özellik, önceki rakip >=4 maç; eşik kalibre değil. Yeterli örnek yoksa genişletme yapıldığını belirt; farklı stil, farklı lig ve eski TD'yi aynı örnek diye sunma.
| Takım | Benzer rakip / maç ID | Önceki profil yakınlığı | Saha | G/B/M | xG/xGA | Türler/şut kalitesi | Skor yolu ve neden |
|---|---|---|---|---|---|---|---|
| | | | | | | | |
Özet: sadece G/B/M değil, hangi mekanizma çalıştı/çalışmadı? İlgili ev/depl örneklemi ayrı; güçlü/zayıf rakip ve stil etkisi ayrımı. Olumlu ve olumsuz örnekler. Benzerlik hipotezini gerekirse maç kayıtlarıyla düzelt; sonraki sonuçla eşik ayarlama yok.

## 7. Bugünkü taktiksel çarpışma
| Mekanizma | Ev'in saldırısı → depl'in savunması | Depl'in saldırısı → ev'in savunması | Kanıt/karşı kanıt |
|---|---|---|---|
| Build-up vs pres | | | |
| Yerleşik hücum vs blok/CS koruma | | | |
| Geçiş vs top kaybı/geri dönüş | | | |
| Duran top hücumu vs savunması | | | |
| Kanat/merkez, oyuncu eşleşmeleri | | | |
| Tempo ve son bölüm | | | |
Öngörü: top kimde olabilir, rakip nerede kazanabilir, pozisyon nasıl/nereden çıkabilir, kim neyi engelleyebilir? Ayrı fırsat sıklığı ve kalite. İki tarafın oyun planı için alternatif. Maçın genel ortalama üstünlüğünü otomatik skora çevirmeme.

## 8. Oyuncu, sakatlık, ceza, dönüş ve rotasyon (iki taraf)
Önce BSD event ID ve /api/v2/events/{event_id}/lineups/; sorgu UTC, updated_at, lineup_status, iki takım unavailable_players, doğrulanmış kimlikler. Boş liste tam kadro değil. Tahmini XI kesin değil.
| Oyuncu / ID / takım | Güncel statü (confirmed_out/doubtful/available/confirmed_XI/bench/unknown) | Kaynak tarihi/URL | Son maç ve dakika, başlangıç oranı, rol | Yeni/eski kayıp | Alternatif ve kalite | Hangi mekanizma değişiyor |
|---|---|---|---|---|---|---|
| | | | | | | |
- Geçmiş gerçek lineups ve player stats/advanced/players: son5/10 dakika, rol, başlangıçlar, hücum katkısı, ilerletme/şans yaratma, savunma; mevcut veriyle on/off ve yerine oynayan oyuncu örnekleri (n, rakip/saha/skor etkisi). On/off korelasyon, kesin nedensellik değil. Yedek kalitesi, olası formasyon, aynı bölgedeki toplu kayıplar ve yorgunluk. Eskiden eksik oyuncuyu yeni kayıp diye sayma.
- Her önemli BSD iddiası güncel bağımsız onaylı yayınla doğrulanmalı. BSD_ONLY_UNVERIFIED ayrı. Yanlış takım/oyuncu eşleşmesi, eski haber, sakatlığın sona ermesi ve çelişki kontrolü. Kesin XI yoksa olası A/B kadrolarıyla senaryo; sonucu değiştirecek belirsizlik açık.

## 9. NEWS — iki takımın güncel gündemi
Resmî [NEWS rolü](../../news.md), [kaynak politikası](../../../policies/source_policy.md), [kaynak dizini](../../../policies/news_source_directory.md). Ülkeler + uluslararası onaylı kaynakların **hepsinde** gerçek arama/erişim denemesi; ilgili erişilebilir yazıların içeriğini oku. Son 24/72 saat, 7 gün, gerekiyorsa önceki TD dönemi; yayın ve olay tarihi farklı olabilir. Başlık/snippet tek başına doğrulama değildir. Kaynak kapsamı her yayın için ayrı: ilgili içerik okundu / sonuç yok / erişim yok / denenmedi; URL, tarih ve ilgili gerçek. Oyuncular dışında TD basın toplantısı, taktik plan, takım içi gündem, motivasyon, rotasyon, seyahat, zemin, fikstür yoğunluğu. Söylenti ve çelişkili haberleri ayır. Haber sayısı değil futbol etkisi: olumlu/olumsuz/karma, hangi oyuncu/mekanizma, geçici mi, bilinen formda zaten içerilmiş mi. Kulüp/diğer kaynaklar ayrı deneysel sohbet araştırmasında açık etiketlenebilir, kanonik NEWS doğrulaması diye sayılmaz; resmi kaynak listesi değişmez.

## 10. Senaryo ağacı (her iki takım için zorunlu)
| Senaryo | Örneklem dk/n | Ev xG/xGA/15, şut/15, mekanizma | Depl xG/xGA/15, şut/15, mekanizma | Olası değişim/karşı kanıt |
|---|---|---|---|---|
| 0-0 / skor dengede | | | | |
| Ev erken (0–30) öne geçer | | | | |
| Depl erken (0–30) öne geçer | | | | |
| İlk gol orta bölümde | | | | |
| İlk gol geç (60+) | | | | |
| Ev +1 / depl +1 | | | | |
| Beraberliğe dönüş / +2 fark | | | | |
| İY/2Y ve son 15 | | | | |
| Kadro/rotasyon alternatifleri | | | | |
Minute-weighted rate = 15*sum(xG)/sum(exposure dk). Yalnız ilgili tarihsel maçlar ve kalite uygunsa; bilinmeyen / sıfır exposure null. Erken/orta/geç gol koşulları için ham events + derived/shots; aynı skor durumu tüm maç ortalaması değil. Kırmızı kartlı bölümleri ayır. Farklı skor durumlarının gol olasılıklarını kalibre olmadan çarpma. Sonuçlar farklı senaryolara ne kadar duyarlı? En kuvvetli karşı senaryoyu özellikle yaz.

## 11. Fiyat öncesi futbol görüşü
- Maçın beklenen akışını 3–6 somut cümleyle açıkla. Başlangıç temposu, pozisyon mekanizmaları, hangi takım hangi alanda üstün, geriye düşme reaksiyonu, sonuç ve gol riskleri. Kanıtla tutarlı en az bir ters senaryo.
- MS1/X/MS2, 2,5 Alt/Üst, KG Var/Yok ayrı tezler (hepsi için bahis önerisi zorunlu değil); kazanmak ile üstün oynamak ayrı, gol atmak ile fırsat üretmek ayrı. Beraberlik, tek tarafın gol atamaması, erken gol, duran top ve kaleci/bitiricilik varyansı.
- Kanıt gücü: ölçülen veri, çapraz teyit, çelişki, örneklem, kadro etkisi; sonucu güçlü/zayıf diye kalibre olasılık iddia etme. Eksik kritik veri karar değiştiriyorsa İNCELEME BEKLİYOR / PAS. Zayıf maç için tercih zorlanmaz.
- **Sonuç kilidi (tahmin öncesi kontrol):** 1–10 bölümlerin tamamında gerçek inceleme veya gerekçeli N/A var mı? Her iki takımın gerçek maçları, benzer rakipler, kadro/haber, skor senaryoları ve ters örnekler mevcut mu? Yoksa ANALİZ EKSİK olarak etiketle; tamamlanmış güçlü analiz diye sunma. Bu sohbet araştırmasının kalite kontrolüdür, kanonik NEWS kaydına engel/validator değildir.

## 12. SXF fiyat ve karar kaydı — SADECE EK BİLGİ
- Önce bölüm 11'de futbol yönünü, 100 üzerinden futbol puanını, güven seviyesini ve aday sıralamasını SXF sinyallerinden bağımsız olarak dondur.
- Sonra fixture ID, market, seçim, 90 dk tanımı, as-of snapshot zamanı ve oranı kaydet; 1,40 alt sınırı (mevcut kullanıcı tercihi) ve implied break-even = 1/odds yalnızca fiyat uygunluğu kontrolüdür. Oran alt sınırını karşılamayan futbol tezi dışarıda kalabilir, fakat sportif puanı veya yönü değişmez. Kalibrasyon yoksa EV veya güven yüzdesini gerçekleşme olasılığı diye sunma.
- SXF sinyallerini ayrı bir **EK PİYASA BİLGİSİ — KARARA ETKİSİ YOK (%0)** alanında yaz: motor/etiket, checkpoint, yön, hacim, pay, kaynak zamanı, veri kalitesi; futbol görüşüyle uyumlu/çelişkili/nötr olarak sadece betimle. Yüksek hacim, birden fazla sinyal, devamlılık veya resmî sinyal dahi puan bonusu, ceza, doğrulama, eleme ya da sıralama gerekçesi değildir. Çelişki nedeniyle otomatik yön değişimi veya tekrar araştırma/eleme yapılmaz.
- Zorunlu kontrol: SXF sinyallerini hiç görmemiş olsaydık futbol yönü, puanı, güven seviyesi ve sıralama birebir aynı mı? Hayır ise SXF etkisini kaldır, futbol değerlendirmesini yeniden yap. Bu kontrol raporda açıkça işaretlenir.
- Farklı market kendi futbol kanıtını ister. Bir maç için nihai tek tercih varsa dondur, alternatifleri ayrı. PAS/BEKLE/ön aday/nihai etiketleri. SXF sinyal performansı istenirse ayrı geriye dönük raporda ölçülür; futbol analizi puanına karıştırılmaz. İyileştirme: geçmişe bakan walk-forward kalibrasyon ayrı iş; gerçek performans ölçülene kadar sayı üretme.

## 13. Günlük özet ve maç sonrası denetim
Fikstür evreni, incelenen/eksik/PAS/adayı/nihai sayıları; her maç için özet durum ve ayrıntı kayıt yolu. Tam tarama iddiası yalnız tamamı için kayıt. Kullanıcıya kısa nihai sonuç listesi + seçilen maçların kanıtları ve karşı riskleri; ayrıntılı şablon kayıtları saklanır. Sonuç sonrası 90 dk/settlement, gerçek oyun verisi ve maç içi mekanizma; her tahmini yanlış/doğru, süreç doğruluğu ve varyans ayrı, eşit birim getiri. Özgün AS_OF ve kararları değiştirme. [Günlük](../gunluk.md) ve [sohbet sürekliliği](../sohbet.md) güncelle, readback doğrula. Otomatik görev ve üretim değişikliği bu şablonla yapılmış değildir.

## Kopyalanabilir maç dosyası iskeleti
```md
# [Maç] — [AS_OF TSİ/UTC] — [COMPLETE / PARTIAL / NO DATA]
1. Fikstür/kalite/kapsam: kimlik, kaynak, n, 33 metrik matrisi, diğer alanlar
2. Bağlam: lig/kupa, hedef, dinlenme, TD
3. Form: sezon/TD/3+3/5+5/ev-depl/rakip; nedenler
4. Ev oyun profili: mekanizma + kanıt + zayıflık
5. Depl oyun profili: mekanizma + kanıt + zayıflık
6. Geçmiş gerçek maç dosyaları: ID, skor yolu, shot/lineup/events/15dk/WS+ kanıtları
7. Karşılıklı benzer rakipler: profil mesafesi, saha, maç listesi ve mekanizmalar
8. Taktik çarpışma: iki yönlü matris
9. Oyuncular: BSD, son dakika/rol, yeni/eski, alternatif, etki, teyit
10. NEWS kaynak günlüğü: her outlet/URL/tarih/erişim/iddia ve ters haber
11. Skor ağacı: dengede/iki ilk gol/erken-geç/önde-geride/rotasyon
12. Fiyat öncesi futbol görüşü: MS1/X/MS2, gol/KG senaryoları, en güçlü karşı kanıt; dondurulmuş futbol yönü, puanı/100, güven seviyesi ve sırası
13. Fiyat uygunluğu ve SXF ek bilgisi: fiyat zamanı, başa baş, PAS/BEKLE/aday/nihai, eksikler; SXF sinyalleri ayrı ve %0 ağırlık; futbol kararının değişmediği kontrolü
14. Maç sonrası: ayrı settlement ve süreç denetimi (henüz oynanmadıysa boş)
```

İlk referans: [14 Aralık metodolojisi](14-aralik-2026-metodoloji.md). Özellikle 15 Aralık Notts/Port Vale/Oxford hataları, yeni formu eski sonuçlarla bastırmama, skor durumu etkisi ve fırsat kalitesini dikkate alma yükümlülüğü.
