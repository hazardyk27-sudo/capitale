# ANALYST — Sohbet özeti
Son güncelleme: 2026-12-07 (TSİ). Çalışma sürekliliği; resmî metodoloji değildir.

## Kaldığımız yer
- Son çalışma: 5–6 Aralık STATS risk değerlendirmesi; 15+9 tercih, maç öncesi 0–100 olumsuzluk puanları. Önceki sohbet tablosunda 15K/9B (%62,50), ROI -%3,50; <=35 puan 6K/1B (%85,71), ort. oran 1,534, ROI +%30,86 bildirildi. Bunlar sohbetten aktarılan GEÇİCİ sonuçlardır; maç kimliği/skor/kaynak ve hesap dökümü tekrar doğrulanmadan kesin performans sayma.
- Sonraki adım: önce orijinal 24 tercih/puan/oran ve gerçek 90 dakika sonuçlarını doğrula; hatalı/eşleşmeyen kayıtları, iadeleri ve eksikleri ayır. Eşik 35 sonradan seçildi, bağımsız test değildir. Yeni maçlarda önceden sabitlenmiş risk değerlendirmesiyle en az 100 sonuçluk ileri dönem örneklem topla; geriye dönük puanı değiştirme.
- Önceki değerlendirmede çok yüksek riskli Bournemouth 2.5 Üst (78) ve Castellón–Almería 2.5 Üst (81) kayıp, Freiburg takım 1.5 Üst (26) kayıp olarak bildirildi; bunlar da doğrulama bekliyor. 51–70 grubunun 31–50'den daha iyi görünmesi kalibrasyon sorununa işaret ediyor, kesin çıkarım değil.

## Kullanıcı tercihleri ve araştırma pratiği
- Okunabilir, maç/tercih bazında olumlu ve olumsuz maddeler, somut sayı ve örneklem; iki takımın ev/deplasman, yakın form, rakip gücü, gol üretimi/yeme, ilgili piyasanın gerçekleşme sıklığı ve karşı örnekleri.
- STATS-only istenirse haber, sakatlık, rotasyon, HUMAN tahmini ve para hareketi hariç. Deneysel sohbet risk puanı yüksekse daha olumsuz; kaybetme olasılığı veya resmî A puanı değildir.
- Kombine tercihte her şartı ayrı incele; 1X/X2, DNB, AH, takım golü ve maç golü birbirine karışmasın. H2H tek başına karar gerekçesi olmasın; sezon, saha ve örneklem uyumunu kontrol et.
- HUMAN ayrı sohbet araştırmasında güncel kayıtlı 21 kaynağı gerçekten tara; yazar/tarih/URL doğrula. Aynı maç+aynı tercih tek satır; bağımsız isimli analist sayısı ile yayın sayısını ayır; kombine/tekli/skor tahminlerini karıştırma. Eski sayfa, model tahmini, belirsiz yazar ve erişim engelini dürüstçe kaydet.
- HUMAN 2–5 Aralık sohbet listelerinin tam kaynak envanteri ve geçmiş başarıları yeniden doğrulanmadı; ortak görüş tek başına kanıt değil. İstenen günlük sonuç takibinde her farklı tercihi bir kez say; iade ve özel piyasa eksiklerini ayır.
- Performans hedefi: MS1/MS2 aynı grup (MS X hariç); en az %70 başarı ve yaklaşık 1,55 ortalama oran, yalnız düşük oranla yüzdelik yükseltme. Eşit birim ROI, alarm sayısı, örneklem, eksik sonuçlar ve dönemsel istikrarı ayrı göster.

## Ayrı deneysel SHARP çalışması (resmî ANALYST girdisi değil)
- Kullanıcı kararı: mevcut lineer SHARP formülü/katsayıları aynen, yalnız 12 saat karşılaştırma; pay puanı tavanı 1. Logaritmik öneri reddedildi. Canlı motor değişmedi.
- 25 Kasım–1 Aralık ham snapshot testinde 100+ 107K/97B (%52,45), 200+ 11K/7B (%61,11); 150+ ve oran <=1,80 24K/6B (%80), ort. 1,507. SXF kayıtlarına dayalı hesaplar; bağımsız maç sonucu denetimi yok.
- 9 Ekim–1 Aralık karma checkpoint+ham testinde 150+/<=1,80: 129K/63B/22 eksik (%67,19 sonuçlular), ort. 1,507, ROI -%0,19. 100+/<=1,60: %74,70 ama ort. 1,387, kullanıcı reddetti.
- Keşif adayı 150+, oran >1,40 ve <=1,70, oran puanı 125, artış <£5.000: 26K/10B/2 eksik, %72,22, ort. 1,564, ROI +%12,33; yalnız 38 alarm/54 gün. Sonuç sonrası seçilmiş küçük örneklem, canlıya alınmadı. Geniş bağımsız test ve eksik sonuç doğrulaması bekliyor.
- Ham veri testleri son 20 gerçek gözlem ve 12 saat önceki <=15 dk eski kayıt; eski checkpoint arşivindeki 20 gözlem yaklaşık, eşdeğer değil. Veri kesintisi, yanlış tarih/kimlik, uç oran ve eksik sonuçlar araştırma sınırlarıdır. Bu notları kanonik maç araştırmasına taşımama.

## ANALYST geliştirme önerisi (2026-12-07 — henüz onay/uygulama yok)
- v3.0.9 zaten rakip kalitesi, iki yönlü taktik eşleşme ve karşı test ister. Daha fazla kaynak/rapor uzunluğu değil, mevcut araştırmanın niteliği hedefleniyor.
- Öneri: maç öncesi rakip profili ve güç/saha uyumuyla karşılaştırma; gol ortalaması yanında dağılım, medyan, 0/1/2+ gol ve uç skor etkisi; sezon/son dönem ayrımı; sonuç-xG ayrışması ve veri varsa maç durumu/kırmızı kart etkisi; iki yönlü mekanizma ve en güçlü karşı örnek. Birleşik şartların birlikte gerçekleşme sıklığını ayrı göster, marjinal oranları çarpma.
- Önce eski 24 maçın gerçek kimlik/skor/hesap denetimi; sonra değişmeyen v3.0.9 ile önerilen daha derin araştırmayı aynı maçlar üzerinde kör, zaman-güvenli karşılaştır; sonuç ve eksik/veri kalitesi ayrı. Sohbet risk puanı varsa ileri dönemde dondur ve en az 100 sonuçla değerlendir; resmî ANALYST raporu puansız kalır. Kullanıcı onayı olmadan metodoloji değişikliği yok.

- Kullanıcının asıl ANALYST beklentisi (7 Aralık): genel takım gücü değil, bugünkü rakip karşısındaki oyun uyumu. Arsenal örneği kullanıcı hipotezi, doğrulanmış olgu değil. Onaylı HUMAN kaynaklarında sadece bugünkü önizleme değil, iki takımın geçmiş maçlarına ilişkin insan yazarlı taktik analizleri de araştır; tekrar eden oyun karakteri, hangi rakip profiline neden zorlandığı/üstün geldiği, karşı örnek ve iki yönlü etkileşimi DATA ile doğrula. Analistin yorumunu kopyalama veya tahmin oylaması yapma; gözlem/yorum/kanıt ayrımıyla kısa, rakibe özgü futbol raporu üret. Bu kullanıcı tercihidir, henüz yeni metodoloji sürümü değil; mevcut DATA freeze, kaynak izinleri ve AS_OF korunur. Sonraki adım bu yaklaşımı gerçek bir maçta örnekleyip kullanıcıyla değerlendirmek.

- 7 Aralık Fiorentina–Cagliari pilotu: resmî lig verileri ve erişilebilir insan yazarlı taktik yazılarıyla Fiorentina'nın dikine/geçiş oyunu ile Cagliari'nin kompakt savunma/uzun pas çıkışı eşleştirildi. Fiorentina evinde Napoli/Atalanta/Juve beraberlikleri, Frosinone/Torino/Como mağlubiyetleri; Cagliari son dört deplasman kayıp. xG kaynakları farklı tanımlar veriyor; aynı sağlayıcıda maç bazlı karşılaştır, şut sayısını pozisyon kalitesi sanma. Yerel taktik kaynakları kayıtlı HUMAN dışı keşif örneği, kanonik kanıt değil. Bazı tam metinler erişilemedi; pilot, validator/Software READY değil. Sonraki adım kullanıcıyla rapor niteliğini değerlendirip onaylı kaynak kapsamı ve metodoloji değişikliğini kararlaştırmak.

- Fiorentina–Cagliari pilotu sonrası kullanıcı açıkça skor görüşü istedi: sohbet tahmini 1-1, alternatif 2-1 Fiorentina; KG Var yönü, bitiricilik riski. Bu kalibre edilmemiş kişisel yorum, kanonik rapor değil. 7 Aralık maç kimliği Sky Sport/Sofascore ile teyit edildi; önceki taktik veriler yeniden denetlenmedi. Maç sonrası gerçek sonuçla karşılaştır, eski yorumu değiştirme.

## Süreklilik ve rol sınırı
- Yeni ANALYST sohbetinde bu dosyayı bir kez oku; yalnız kendi atanmış işini sürdür, yeni kullanıcı talebi öncelikli. Başka agentın aktif maçı/raporu üzerinde çalışma.
- Önemli her iş/mesaj bitmeden önce güncel notu kontrol et; karar, gerçek sonuç/rapor referansı, hata, engel, yarım kalan iş ve sonraki adımı kaydet. Tekrarları birleştir; eski notları temizle; hedef 40 satırdan az. GitHub main yazımını doğrula, başarısızlığı bildir.
- Kanonik v3.0.9 değişmedi: DATA freeze → 21 HUMAN (izinli olgular) → otonom sorular/karşı test → üç kalite kapısı ve fiilî validator PASS → bağımsız teslim. Resmî raporda bahis, puan, oran, consensus, NEWS/SXF/POLY girdisi yok; A null. Sohbet istisnaları ayrı, kanonik kanıt/rapora aktarılmaz. Yalnız sohbet notu yazma izni; başka rol/metodoloji/Software değişikliği yok.
