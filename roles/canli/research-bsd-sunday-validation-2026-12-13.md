# 13 Aralık 2026 — BSD 25 terim video doğrulama örnekleri

Arsenal–Bournemouth (209675), Atlético Madrid–Valencia (215670), tamamlanmış BSD fixtures. Her terim için iki maçtan birer örnek; tüm 25/25 terim her iki maçta mevcut. Aynı event, side, x/y ve <=0.25s receipt farkıyla önceki action/livedata eşleştirmesi; named player, period1/2, normal action types, valid coordinate, receipt minus provider ts -2..20s. İlk uygun örnekler; aynı aksiyon farklı terimde yeniden bulunabilir; saat maç saatidir. Kullanıcı bağımsız video doğrulaması henüz yapılmadı. Ham kaynak oyuncu isimleri aynen korunur. Atlético 47:51 ilk devre uzatmasıdır.

| İngilizce | Türkçe | BSD event | Maç saati | Takım | Oyuncu | Action ID | Livedata ID | Receipt-ts (s) | Owner sonucu |
|---|---|---|---|---|---|---|---|---|---|
| In behind the defence! | Savunmanın arkasına sarktı | 209675 | 33:50 | Arsenal | N. Madueke | 827431 | 827432 | 1.53 | — |
| In behind the defence! | Savunmanın arkasına sarktı | 215670 | 41:30 | Valencia | José Gayà | 788989 | 788990 | 3.69 | — |
| Defence carved open! | Savunma yarıldı | 209675 | 06:25 | Bournemouth | J. Hill | 802512 | 802513 | 5.95 | — |
| Defence carved open! | Savunma yarıldı | 215670 | 09:19 | Atlético Madrid | G. Simeone | 773827 | 773828 | 0.68 | — |
| Defence pulled apart! | Savunmanın düzeni dağıldı | 209675 | 06:25 | Bournemouth | J. Hill | 802684 | 802685 | 16.75 | — |
| Defence pulled apart! | Savunmanın düzeni dağıldı | 215670 | 23:10 | Valencia | U. Sadiq | 779616 | 779617 | 0.91 | — |
| Burst through! | Savunmayı yararak geçti | 209675 | 21:37 | Bournemouth | T. Adams | 817817 | 817818 | 1.26 | — |
| Burst through! | Savunmayı yararak geçti | 215670 | 41:00 | Valencia | U. Sadiq | 788580 | 788581 | 0.38 | — |
| Defence scrambling! | Savunma telaş içinde | 209675 | 22:25 | Bournemouth | Rayan | 818470 | 818471 | 1.31 | — |
| Defence scrambling! | Savunma telaş içinde | 215670 | 88:52 | Atlético Madrid | Alejandro Grimaldo | 842858 | 842859 | 0.92 | — |
| Sensing an opening! | Savunmada boşluk seziyor | 209675 | 18:06 | Bournemouth | M. Tavernier | 814532 | 814533 | 3.40 | — |
| Sensing an opening! | Savunmada boşluk seziyor | 215670 | 47:51 | Valencia | Arnau Martínez | 792883 | 792884 | 2.68 | — |
| Stretching the back line. | Savunma hattını genişletiyor | 209675 | 02:25 | Bournemouth | J. Kluivert | 799069 | 799070 | 4.84 | — |
| Stretching the back line. | Savunma hattını genişletiyor | 215670 | 25:12 | Atlético Madrid | Koke | 780342 | 780343 | 2.86 | — |
| Looking to play through the lines. | Hatlar arasından oynamaya çalışıyor | 209675 | 03:13 | Bournemouth | A. Truffert | 799794 | 799795 | 2.38 | — |
| Looking to play through the lines. | Hatlar arasından oynamaya çalışıyor | 215670 | 07:59 | Atlético Madrid | C. Romero | 773140 | 773141 | 1.80 | — |
| Into the box! | Ceza sahasına girdi | 209675 | 06:19 | Bournemouth | J. Kluivert | 802428 | 802429 | 5.76 | — |
| Into the box! | Ceza sahasına girdi | 215670 | 08:16 | Atlético Madrid | Pablo Barrios | 773267 | 773268 | 1.31 | — |
| Big chance brewing! | Büyük gol fırsatı oluşuyor | 209675 | 40:03 | Arsenal | N. Madueke | 833349 | 833350 | 1.17 | — |
| Big chance brewing! | Büyük gol fırsatı oluşuyor | 215670 | 13:40 | Valencia | José Gayà | 775957 | 775958 | 1.13 | — |
| Bearing down on goal! | Kaleye doğru tehlikeli ilerleyiş | 209675 | 25:48 | Arsenal | N. Madueke | 821129 | 821130 | 2.55 | — |
| Bearing down on goal! | Kaleye doğru tehlikeli ilerleyiş | 215670 | 72:29 | Atlético Madrid | Pablo Barrios | 828674 | 828675 | 2.58 | — |
| Threat through the middle! | Merkezden gelen tehdit | 209675 | 38:39 | Arsenal | M. Ødegaard | 832092 | 832093 | -0.25 | — |
| Threat through the middle! | Merkezden gelen tehdit | 215670 | 31:01 | Valencia | José Gayà | 782608 | 782609 | 0.50 | — |
| Could finish this one! | Pozisyonu gole çevirebilir | 209675 | 21:38 | Bournemouth | J. Hill | 817821 | 817822 | 0.61 | — |
| Could finish this one! | Pozisyonu gole çevirebilir | 215670 | 08:43 | Valencia | F. Ugrinic | 773536 | 773537 | 0.58 | — |
| Keeper in danger! | Kaleci tehlikeyle karşı karşıya | 209675 | 16:23 | Arsenal | B. White | 812687 | 812688 | 0.36 | — |
| Keeper in danger! | Kaleci tehlikeyle karşı karşıya | 215670 | 43:04 | Valencia | Javi Guerra | 789928 | 789929 | 3.03 | — |
| Ready to strike! | Vurmaya hazır | 209675 | 20:45 | Bournemouth | Rayan | 817034 | 817035 | 2.93 | — |
| Ready to strike! | Vurmaya hazır | 215670 | 08:17 | Atlético Madrid | J. David | 773269 | 773270 | 0.53 | — |
| A break out. | Hızlı çıkış | 209675 | 01:34 | Bournemouth | J. Hill | 798271 | 798272 | 2.09 | — |
| A break out. | Hızlı çıkış | 215670 | 02:05 | Atlético Madrid | Marcos Llorente | 769691 | 769692 | 1.87 | — |
| Bursting forward. | Patlayıcı şekilde ileri çıkış | 209675 | 01:19 | Bournemouth | M. Tavernier | 798083 | 798084 | 1.20 | — |
| Bursting forward. | Patlayıcı şekilde ileri çıkış | 215670 | 26:05 | Atlético Madrid | Pablo Barrios | 780658 | 780659 | 0.70 | — |
| Looking to break. | Hızlı çıkış arıyor | 209675 | 00:41 | Bournemouth | A. Scott | 797626 | 797627 | 5.74 | — |
| Looking to break. | Hızlı çıkış arıyor | 215670 | 02:15 | Atlético Madrid | Marcos Llorente | 769789 | 769790 | 2.16 | — |
| Surge upfield. | İleriye doğru hızlı akın | 209675 | 00:47 | Bournemouth | Evanilson | 797636 | 797637 | 1.75 | — |
| Surge upfield. | İleriye doğru hızlı akın | 215670 | 18:47 | Atlético Madrid | J. Cardoso | 778051 | 778052 | 2.30 | — |
| Switch and run. | Yön değiştirip koşu | 209675 | 00:22 | Arsenal | C. Tzolis | 797279 | 797280 | 0.53 | — |
| Switch and run. | Yön değiştirip koşu | 215670 | 26:06 | Atlético Madrid | G. Simeone | 780665 | 780666 | 0.32 | — |
| Cranking the pressure! | Baskıyı iyice artırıyor | 209675 | 03:03 | Bournemouth | J. Kluivert | 799627 | 799628 | 2.12 | — |
| Cranking the pressure! | Baskıyı iyice artırıyor | 215670 | 59:41 | Atlético Madrid | D. Hancko | 818466 | 818467 | 2.24 | — |
| Piling on pressure. | Baskıyı artırıyor | 209675 | 00:22 | Arsenal | C. Tzolis | 797291 | 797292 | 0.83 | — |
| Piling on pressure. | Baskıyı artırıyor | 215670 | 19:32 | Atlético Madrid | Lee Kang-In | 778335 | 778336 | 0.54 | — |
| Swarming forward! | Kalabalık şekilde hücuma çıkıyor | 209675 | 48:04 | Arsenal | N. Madueke | 850454 | 850455 | 2.37 | — |
| Swarming forward! | Kalabalık şekilde hücuma çıkıyor | 215670 | 40:58 | Valencia | U. Sadiq | 788561 | 788562 | 0.38 | — |
| Numbers committed forward. | Çok sayıda oyuncu ileri çıktı | 209675 | 39:28 | Bournemouth | Rayan | 832880 | 832881 | 2.45 | — |
| Numbers committed forward. | Çok sayıda oyuncu ileri çıktı | 215670 | 00:45 | Atlético Madrid | Lee Kang-In | 768838 | 768839 | 1.23 | — |
| Hard work for the back four! | Savunma dörtlüsü zorlanıyor | 209675 | 02:31 | Bournemouth | António Silva | 799205 | 799206 | 8.44 | — |
| Hard work for the back four! | Savunma dörtlüsü zorlanıyor | 215670 | 09:48 | Atlético Madrid | Koke | 774043 | 774044 | 1.56 | — |
