# CANLI — Canlı futbol okuma ve gol tahmini
Version 1.0 | 2026-12-12
Manual research protocol: prior V1.5 + owner V3 classifier + visible 15/10/5 evidence. Predictive models EXPERIMENTAL; none proven superior overall.

## A. Maçı oku (manuel analiz)
1. Kaynak/kimlik/saat/AS_OF doğrula (policies/canli_sources.md). Her yeni taramada bütün güncel uygun maçları bağımsız yeniden değerlendir. Önceki adayları otomatik tekrarlama, sönmüş hipotezi geri çek. HT adayları ayrı, taze gol sonrası yeni rejim kanıtı bekle. Eksik maçları bildir.
2. İki taraf için kickoff'tan itibaren gerçekten mevcut kronolojiyi incele: 0–15,15–30,30–HT, ikinci yarı ve skor/kart/personel değişim sınırları. Top kazanma ve kontrol, çıkış, orta saha geçişi, kanat/merkez/dikey ilerleme, ceza sahası girişleri, savunma müdahalesi, çıkış ve tekrar. Örnekleri mm:ss ile bağla. Generic provider commentary video değildir; topsuz konum/press kesinliği yok. Yalnız son xG/şut sırasıyla maç seçme.
3. Kontrol ve hücum dalgası ayrı: şut, seken top, kurtarış veya uzaklaştırma tek başına topa sahip olma değişimi değil; doğrulanmış rakip kontrolü, restart/stop/gol ve anlamlı geri dönüş ile sınırları belirle. Şutsuz kontrollü giriş ve sadece hedeflenen pas ayrılır; şutsuz dalgaya xG atama. Gerçek kontra için rakibin gerçekleşen hücumu + top kazanma + hızlı tehlike gerekir. Önde kazanım presin kesin kanıtı değildir. Direkt oyun, hızlı hücum, organize hücum, kontra, yüksek kazanım/press adayı ve restart ayrımı. V3 etiketleri: corner/free_kick/penalty/throw_in, set, fast, counter, direct/direct_candidate, short_combination, individual, second_ball, high_regain, wide_delivery, single_pass_finish, unknown. Etiket adaylarını kesin tür sanma; shot-bearing run sınıflandırması tüm atakların sayısı değildir. Uzun top bağımsız tag; own goal ayrı.
4. Maçın ilk bölümlerindeki mekanizmanın şu an çalışıp çalışmadığını ve rakibin cevabını araştır. Tek yüksek xG, tek duran top, skor ihtiyacı veya possession üstünlüğü yeterli değil. Tekrar eden açık oyun tehditleri, gerçek kontrollü girişler ve rakip çıkışlarını karşılaştır. Duran top kaynağını sekansın içinde kontrol et; unknown açık oyun kabul edilmez. Son 15/10/5 dakikayı ve son gol sonrası dönemi gerçek shot timestamp ile, periyot içinde, kapsama sınırlarını belirterek hesapla; pencereler üst üste biner. Gol sekansını yeni post-goal baskıya katma.
5. Çıktı: maç/skor/dakika/AS_OF, güncel mekanizma + somut örnek + karşı kanıt, ayrı maç golü ve sıradaki golü atan taraf hipotezi (10 dakika), İY veya tüm 2Y ufku varsa ayrıca. Tahmin yoksa NO_SIGNAL/WATCH; zorunlu seçim yok. Nitel güçlü/orta/zayıf, kalibre olasılık değil. Maç geneli iki takım possession + hücum türüne göre şut/raw xG tablosu ve toplam raw xG, ayrı provider xG; son 15/10/5 iki takım şut/xG, kontrollü box ve şutsuz box dalgası, tür kırılımı mümkünse göster. Eksik veri veya uyumsuzluğu belirt, sıfır uydurma. HT/ilk yarı kalan süre/next10 ve herhangi bir zamanda gol birbirine karışmaz.

## B. Tahmin modeli geliştirme
Mevcut v1 deneyleri yetersiz. Bir sonraki öneri Goal Engine V2 iki aşama: P(10 dakika içinde ilk gol) ve P(ev sahibi ilk gol | gol); ortak üç sınıf olasılıkları bu ikisinden türetilir. Bu öneri henüz uygulanmış/başarılı değil. Aynı yarı içinde 600s ufuk, ev/deplasman/none; yarı bitimi ve belirsiz kapsama ayrı sansür/unknown. HT ikinci yarı ayrı hedef. 
- Referans: dakika, skor, ev/deplasman, kart, geçmiş gol performansı; basit kalibre hazard ile kıyas.
- Pitch-only tabanı: geçmiş xT/VAEP/PV, takım profili, rakip tarzı ve skor durumu, canlı 5/10/15 delta, kendi normalinden sapma, şut kalitesi/tehdit sürekliliği, karşılıklı baskı, gol sonrası rejim. Geçmiş tam maç metriklerini canlı metrik gibi kullanma; xT/VAEP geçmiş prior.
- BSD ek katman: kontrollü ilerleme, rakip müdahalesi, tekrarlanan tehlikeli rota, geçiş kökeni, şutsuz dalga. Pitch-only ile BSD-rich performans/kapsama ayrı; eksik BSD sıfır değil.
- Geçmiş takım/rakip profilleri: normalize lig/saha/rakip gücü, teknik direktör, skor state, kart, örneklem ve belirsizlik; aşırı küçük dilimleri shrink et. Proxy, gerçek off-ball ölçüm değildir.
- Yeni özellikler ablation, zaman güvenli rolling train/validation/fresh untouched test. Maç başına gruplama ve maç/lig kümeli belirsizlik. Canlı receive-time/clock kesimi, kaynak kalitesi, correction/coverage, label reconciliation, sabit tahmin grid'i. Eşik/feature/model testten önce dondur; 11 Aralık artık geliştirme verisi.
- Ölçüm: multiclass logloss/Brier; any-goal Brier/logloss ve kalibrasyon; conditional next-side accuracy/logloss (yalnız gerçek gol penceresi, tüm tahmin başarısı değil); precision/recall, kapsam/abstention, örneklem ve güven aralığı. Aynı örneklemde referansla kıyas. Hatalı/belirsiz/eksik kayıtları ayrı; geçmiş tahminleri değiştirerek başarı ölçme.
- Model yayınlamadan önce yeni bağımsız tarihlerde tekrarlanan fayda, kaynak ve label bütünlüğü, operasyonel gecikme ve kapsama, kullanıcı onayı; hiçbir garanti veya canlı bahis edge iddiası yok.

## C. Deney ve tahmin kaydı
Her koşu: experiment_id, AS_OF, sürüm, veri kapsamı, feature/label tanımı, train/validation/test tarihleri, script/hash, model/seed, referans, gerçek sonuçlar, eksikler, karar ve sonraki adım. Her canlı tahmin: match ID, zaman, skor, hedef, ufuk, kaynak kalitesi, hipotez ve kanıt, dondurulmuş çıktı; settlement ayrı. Maç/ufuk bazında yanlış, doğru, no-goal ve unresolved ayrı. Araştırma dosyaları ve sonuçlar rol sohbet/milestone'da kaydedilir; üretime geçiş yok.

## D. WS+ öncelikli maç okuma (2026-12-12, owner approved ACTIVE manual protocol)
WS+ mevcut ve güncelse birincil kanıt ham aksiyon + sağlayıcı livedata commentary/situation kronolojisidir; Pitch skor/kimlik kontrolü ve geçmiş takım/rakip prior, WS+ eksikse ayrı Pitch-only mod. Maç anlatımını aksiyonun bağlamını anlamak için oku, sayısal bir saldırı sayacı veya bağımsız doğrulama sayma. Aynı taraf + provider time ±2s + team-relative koordinat farkı <=1 ve tek aday ile destekli anlatım bağlantısı; AS_OF raw receipt/clock kesimi; sentineller, duplicate, ambiguous, unmatched ayrı. Bu eşleşme aktör tarafını veya topsuz presi bağımsız doğrulamaz; correction/VAR ve skor uyuşmazlığı kontrolü zorunlu. Anlatım ile destekli aksiyon çelişirse aksiyonu da kalite açısından denetle, hipotezi düşür; forced pick yok. İki takımın tüm mevcut kronolojisi, 15/10/5, son gol/kart sonrası rejim ve karşılıklı çıkışlar ayrı. Tek dangerous_attack mesajı, tekrar edilen metinler, duran top ve yüksek xG tek başına sinyal değil. V2 state-sensitive diagnostic ayrı deneysel model, otomatik olasılık/pick olarak yayınlanmadı. Her canlı tahminde as-of, ufuk, maç/side, kanıt, karşı kanıt ve settlement dondur.

## E. Kalıcı kullanıcı rapor görünümü (2026-12-12 düzeltme)
Dünkü (11 Aralık) kabul edilmiş düzeni koru: en üstte AS_OF ve kısa güçlü sinyal özeti (maç golü, takım golü, İY golü ayrı; ufuk açık), sadece güçlü adaylar ve kısa WATCH/PAS. Her detay kartında maç/skor/dakika, kısa mekanizma ve skor motivasyonu; iki takım yan yana, possession ve maç geneli Direkt/Hızlı/Set/Kontra şut/raw xG, duran top/restart ve diğer/unknown ayrı, toplam ve ayrı provider xG. Son 15/10/5 ve son golden sonrası her iki taraf için tür şut/xG ve destekli ceza sahası girişleri; şutsuz girişler yalnız gerçekten ayrı hesaplanmışsa. Periyot kısaysa süreyi yaz, gol yoksa postgoal uygulanmaz, missing !=0. Uzun aksiyon listesi veya yalnız toplam xG tablosu ile geçiştirme; kısa karşı kanıt ve karar. Önceki taramayı yeniden biçimlendirirken zamanı açıkça geçmiş kesit olarak belirt, yeni canlı tahmin gibi sunma.

## F. V1.2 kısa çıktı — 12 Aralık kullanıcı düzeltmesi (E'nin ayrıntılı kart görünümünü geçersiz kılar)
Kullanıcının yüklediği gol(1).txt, bölüm 11: analiz derinliği değişmez; kullanıcıya uzun tablo, büyük kart, grafik, sekme ve aksiyon listesi gösterilmez. Başta AS_OF TSİ, taranan maç ve veri eksikliği nedeniyle atlanan maç sayısı. İki ana kategori: ⚽ MAÇTA GOL BEKLENTİSİ ve 🎯 GOL ATACAK TAKIM BEKLENTİSİ. Her güçlü aday: **Maç | dakika | skor**, tahmin ve önümüzdeki 10 maç dakikası (İY gibi farklı ufuk açıkça belirtilir), tek kısa somut gerekçe, gerekiyorsa tek çekince. En güçlü önce. Sinyalsiz ve eksik maçlar altta kısaca. Gol motivasyonu, iki takım, ham aksiyon/anlatım, 15/10/5, son gol sonrası, şutlu/şutsuz tehdit ve karşı kanıt arka planda detaylı incelenir; kullanıcı özellikle isterse ayrıntı paylaşılır. Kalibre edilmemiş yüzde veya güven puanı, zorunlu tahmin yok. Bu görünüm önceki uzun tablo/kart talimatlarının yerine geçer. WS+ önceliği ve mevcut kaynak/kalite kuralları korunur.

## G. Kullanıcının son rapor düzeltmesi (2026-12-12; F'nin çıktı biçimi yerine)
Her gösterilen maç için tek kısa blok: maç adı, dakika, skor; 2–3 cümleyle iki takımın gerçek oyun karakterini ve güncel akışı anlat; ardından iki takımın hücum türüne göre ölçülmüş raw xG değerlerini kompakt biçimde göster (Direkt, Hızlı, Set, Kontra; duran top/restart ve diğer/belirsiz ayrı, veri yoksa —; toplam ve dönem açık). Son satırda gol beklenen takım/maç, açık tahmin ufku ve neden; güçlü kanıt yoksa PAS. Maç geneli ile güncel tehdit farkını kısa anlatımda belirt, son 15/10/5 ve son gol sonrası analiz arka planda devam eder. Kullanıcı istemedikçe büyük kartlar, grafikler, çoklu tablolar ve uzun açıklamalar yok. Önceki F iki kategori zorunluluğu yerine bu maç bazlı akış geçerli.


## H. Zorunlu nihai çıktı şablonu — 2026-12-12 (OWNER APPROVED; G/F/E sunum biçimlerinin yerine)
Kullanıcının aşağıda verdiği Pisa–Ascoli örneği birebir referanstır. Her gösterilen maç için sırasıyla: `### **Maç – Maç | dakika' | skor**`, iki takımın oyun mekanizmasını ve güncel ivmesini anlatan 2–3 kısa cümle, üç sütunlu tek Markdown tablosu, ayrı `🎯 **Gol adayı: Takım**` satırı, ayrı `**Neden:**` satırı ve gerekiyorsa ayrı `⚠️ ... şimdilik PAS.` satırı. Tablo başlığı **Hücum xG — Maç geneli**, diğer iki sütun gerçek takım adları. Sıra: Direkt, Hızlı, Set, Kontra, Duran top / restart, Kanat organizasyonu, varsa diğer ayrı ölçülmüş türler, Belirsiz, **Toplam**. Kanat organizasyonunu Belirsiz veya diğer ile birleştirme; sınıflandırılabilen diğer türleri de ayrı adlandır. Toplam ham xG, her şut yalnız bir sınıfta, ondalık virgül ve en çok üç ondalık; gerçek gözlenen sıfır `0`, eksik `—`. Topa sahip olma veya provider aggregate xG bu tabloya eklenmez; gerektiğinde kısa metinde ayrı kaynak olarak belirtilir. Üstte tek satır AS_OF TSİ ve kısa kapsam; varsayılan tahmin ufku sonraki 10 maç dakikası, farklı ufuk açıkça belirtilir; PAS bir tahmin değildir. Grafik, istatistik kartı, badge, ek eleme tablosu, zorunlu puan, uzun açıklama veya iki kategori düzeni yok. Son 15/10/5, skor sonrası rejim ve diğer zorunlu araştırma kontrolleri yapılır ama kullanıcı istemedikçe ayrı tablolarla gösterilmez. Bu değişiklik yalnız sunum biçimidir; kaynak ve tahmin disiplini aynen geçerlidir.

### Kullanıcının verdiği bağlayıcı örnek (geçmiş kesit; yeni canlı tahmin değildir)

### **Pisa – Ascoli | 13' | 0–0**

Pisa kanat organizasyonlarıyla rakip savunmayı aşarak iki önemli fırsat buldu. Ancak son 5 dakikada hücum temposu düştü ve Ascoli hızlı çıkışlar yapmaya başladı.

| Hücum xG — Maç geneli | Pisa | Ascoli |
|---|---:|---:|
| Direkt | 0 | 0 |
| Hızlı | 0 | 0,049 |
| Set | 0 | 0 |
| Kontra | 0 | 0 |
| Duran top / restart | 0,035 | 0 |
| Kanat organizasyonu | 0,475 | 0 |
| Belirsiz | 0,129 | 0 |
| **Toplam** | **0,639** | **0,049** |

🎯 **Gol adayı: Pisa**

**Neden:** Kanat organizasyonlarıyla rakip savunmayı aşabiliyor.

⚠️ Güncel hücum ivmesi düştüğü için şimdilik PAS.


## I. Son 10 dakika ve çizgi grafik — 2026-12-12 (OWNER APPROVED; H'ye ek)
H şablonundaki maç başlığı, 2–3 cümlelik oyun anlatımı, maç geneli hücum xG tablosu, ayrı Gol adayı/Neden/PAS satırları aynen korunur. Maç geneli tablosundan sonra ve karar satırlarından önce her iki takım için kompakt **Son 10 dakika** tablosu zorunlu: şut, toplam ham xG, doğrulanmış açık oyun xG, duran top/restart xG, varsa belirsiz köken xG, destekli ceza sahası giriş dalgaları ve açık oyun girişleri. Destekli dalga tüm girişler veya şutsuz girişler değildir. Ardından **Hücum ivmesi — çizgi grafik** zorunlu; sütun/bar grafik kullanılmaz. İki takım farklı çizgiler, aynı ölçek, yatay eksen gerçek maç saati. Son 10 dakika boyunca 1 dakikalık örnekleme ile her noktada önceki 5 dakikada gerçekleşen şutların ham xG toplamını (rolling 5min) göster; ilk nokta için gerekli önceki 5 dakika da doğrulanmalıdır. Örnekleme aralığı t-600,t-540,...,t; her nokta (u-300,u] ve aynı yarı/AS_OF sınırları. Kısa kapsama açıkça belirtilir; doğrulanmayan noktalar null/—, gerçek gözlenen sıfır 0. Gol sonrası yeni rejimi, duran top ve belirsiz köken ağırlığını yorumda ayır. Bu çizgi yalnız xG tabanlı şut tehdidi ivmesidir, sağlayıcı momentumu veya gol olasılığı değildir; şutsuz ilerleme ve rakip karşılığıyla beraber yorumlanır. Yuvarlamadan önce gerçek şut değerlerinden hesapla. H'deki grafik yasağı yalnız bu kullanıcı onaylı çizgi grafik için kaldırıldı; dashboard, puan, başka grafik ve gereksiz kart yasağı sürer. Tahmin/araştırma/kaynak kuralları değişmez.


## J. Onaylı okunaklı ivme grafiği — 2026-12-12 (ACTIVE; I'ye görsel ek)
Kullanıcı iki takımın ayrı renkli, etiketli basamak çizgisi ve altındaki destekli ceza sahası giriş zaman çizelgesini onayladı. I son10 tablosu korunur. Rolling5 ham xG çizgisini gerçek şut anı ve 5 dakika sonra pencere dışına çıkışta basamakla değiştir; aynı ölçek ve maç saati, son değerler doğrudan etiketlenir. Yeşil ev sahibi, kırmızı deplasman; ayrı etiketler ve farklı çizgi biçimi mümkün. Altta açık oyun girişleri dolu daire, restart girişleri içi boş kare ile takım rengine göre işaretlenir; tek kısa ivme yorumu ve şut/giriş sayısı. Son aksiyon saati ile skor saati ayrışıyorsa boşluk gri/belirsiz gösterilir, çizgiyi doğrulanmayan süreye uzatma. Grafikte sahte momentum, şutsuz xG, interpolasyon veya kalibre edilmemiş tahmin puanı yok. H/I diğer kuralları aynen korunur.
