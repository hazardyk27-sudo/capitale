# CANLI — Sohbet hafızası
Aktif rol v1.0 | 2026-12-12
Her anlamlı konuşma turu bitmeden tarihli kayıt ekle. Geçmişi değiştirme, büyürse arşivle ve bağlantı bırak. Teknik kararlar MILESTONE.md; ayrıntılı önceki çalışmalar history/analyst-live-handoff-2026-12-12.md.

## Güncel devir
- Kullanıcı şu anda anlık maç taraması değil, canlı gol tahmin başarısını geliştirme/planlama istiyor. Yeni talep verilirse ona göre mod seç. Sadece toplam şut/xG değil, gerçek oyun ve rakip eşleşmesi; uygulama istenirse gerçek kod/test.
- V3 sekans analizi deneysel aktif; iki taraf, son 15/10/5, possession, hücum türü şut/raw xG ve toplam; duran top/unknown ayrımı, postgoal rejim. Her taramada yeniden değerlendir.
- Pitch geçmiş xT/VAEP/PV doğrulandı, canlı yok; BSD WS+ tüm liglerde yok. Pitch-only ve BSD-rich ayrı.
- Goal Engine V1 ve Action Value V1 referansı genel olarak geçmedi. Son Pitch-only test: koşullu taraf 26/43→28/43, logloss .941346→.943398 kötüleşti. 11 Aralık bağımsız holdout değil.
- Takım/rakip profili ilk 75 lig/34.604 takım-maç; coach/score-state ve rakip alt grup güvenilirliği eksik. STATS stil radar tanımlayıcı, tahmin değil. Tahmini geçiş xG gerçek kontra etiketi değil.
- Sıradaki iş: Goal Engine V2 iki aşama, takım normaline göre canlı sapma, veri/etiket denetimi ve yeni tarihlerde ileri test. Henüz uygulanmadı, production değişmedi.

## 2026-12-12 — Konuşma kayıtları
- Kullanıcı ANALYST rolü ve kaldığımız yeri sordu; GitHub kaynakları ve son çalışmalar incelendi.
- “Canlı maç analizi için devam edelim” yanlışlıkla tarama olarak yorumlandı; iki Pitch maçı, BSD kapsamı sıfır, güçlü sinyal yok. Kullanıcı asıl istediğinin gol tahmini geliştirme olduğunu düzeltti. Bu ayrım kalıcı.
- Gerçek Pitch-only deney 62 eğitim/43 test maç, 4.003 geçmiş takım-maç. xT/VAEP/PV koşullu yön küçük artış, genel başarı yok; Dec11 reused. V2 önerildi, uygulanmadı.
- Kullanıcı bağımsız CANLI/Canlıcı agent profili, özel sohbet.md, milestone ve sistem dosyaları; her anlamlı konuşmanın GitHub'a yazılması ve yeni sohbette “sen canlıcısın” ile başlama istedi. Rol dokümantasyonu oluşturuldu; yeni otomatik hizmet veya model yayını değil.

- 2026-12-12 — Kullanıcı CANLI rolünü bu sohbette aktive etti. Ardından görseldeki üç skor senaryosunun (ev sahibi önde, eşitlik, deplasman önde) canlı tahminde maç gidişatı ve reaksiyon açısından önemini vurguladı. Goal Engine V2 geliştirme planında Game State & Reaction öncelikli araştırma katmanı: iki tarafın önde/eşit/geride geçmiş gol-xG/xGA ve şut üretimi maruziyet dakikasına göre; fark, dakika, ev/deplasman, rakip gücü, teknik direktör, kart ve son golün tarafı/zamanı; 0-0 ile sonradan 1-1 eşitliğini ve 0-1→1-1 ile 1-0→1-1 yollarını ayır; canlı son 5/10/15 ve gol öncesi/sonrası karşılaştırması, gol pozisyonunu yeni rejime katma. Pitch geçmiş score_state/goal_window kayıtları aday veri, gerçek kapsam ve tanım denetlenmeli; BSD varsa sekans, yoksa Pitch-only ölçüm. Az örneklemde shrinkage, süre/bağlam eşleme, bilinmeyen null. Statik context baseline → score-state prior → path/reaction → live delta ablation, yeni kronolojik holdout; testten önce özellikleri sabitle. Bu plan/öncelik kaydıdır, yeni model/ölçüm veya production uygulaması yok.
