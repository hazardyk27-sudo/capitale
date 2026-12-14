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
## Owner video review — Arsenal–Bournemouth (2026-12-15)
UI state: 18 marked, 6 Doğru, 9 Yanlış, 3 Belirsiz (33.3%,50%,16.7%). These are labels, not independent events or population accuracy; written comments differ in nuance. Preserve both without converting partial matches into full success.

| Terim / BSD clock | UI | Owner video observation |
|---|---|---|
| In behind the defence 33:50 Madueke | Yanlış | Player correct; header in front of goal, not behind defence run. |
| Defence carved open 06:25 Hill | Belirsiz | Header from corner, good position. |
| Defence pulled apart 06:25 Hill | Belirsiz | Same incident as above. |
| Burst through 21:37 Adams | Doğru | Wide toward inside, passes inside; partially correct. |
| Defence scrambling 22:25 Rayan | Yanlış | Scramble but owner says player wrong; earlier players correct. |
| Sensing an opening 18:06 Tavernier | Doğru | Correct per owner. |
| Stretching the back line 02:25 Kluivert | Yanlış | Correct player, free kick. |
| Looking to play through the lines 03:13 Truffert | Yanlış | Unrelated. |
| Into the box 06:19 Kluivert | Doğru | Owner sees ball received in box and shot; raw paired action instead corner pass. |
| Big chance brewing 40:03 Madueke | Doğru | Owner sees chance about 30s later. |
| Bearing down on goal 25:48 Madueke | Yanlış | Wide-to-middle pass, interpretation not matching. |
| Threat through the middle 38:39 Odegaard | Yanlış | Near corner flag. |
| Could finish this one 21:38 Hill | Doğru | Opportunity for Evanilson rather than Hill, owner sees blocked shot. Repeated in user notes, count once. |
| Keeper in danger 16:23 White | Doğru | Keeper around 3–4 Arsenal players but no clear chance, partially correct. |
| Ready to strike 20:45 Rayan | Not marked | Owner considers same broader episode as Hill/Evanilson. |
| A break out 01:34 Hill | Belirsiz | No separate written observation. |
| Bursting forward 01:19 Tavernier | Not marked | Owner sees long pass around 00:40 rather than 01:19. |
| Looking to break 00:41 Scott | Yanlış | Owner considers same sequence. |
| Surge upfield 00:47 Evanilson | Yanlış | UI only. |
| Switch and run 00:22 Tzolis | Yanlış | UI only. |

Raw recheck: 17 written-note frame pairs inspected, all same event/side/coordinates; receipt gaps 0.123–0.328ms for printed pairs; exact IDs as above. Hill06:25 same ts1797170794420, x96.3 y49.6 xG .3476, raw802512/13 vs802684/85, revisions received 5.95 vs16.75s after ts, different commentary. Madueke33:50 aerial; Kluivert02:25 pass q5; 06:19 pass from99.5,99.5 q6 corner, Hill header06:25; Truffert03:13 pass55.3,85.7->41.1,61.8; Madueke40:03 pass83.7,7.9->73.8,23; no raw shot40:03–40:45 in inspected excerpt, video clock not aligned independently. Odegaard38:39 dispossessed94.5,9.7. Rayan22:25 raw aerial and22:26 raw miss, owner actor disagrees; unresolved, don't overrule. Rayan20:45 pass, Kluivert20:47 pass, Evanilson20:48 shot .1567, 20:49 corner, Tavernier21:28 corner, Antonio Silva21:33 shot variants, Scott21:36 post, Adams21:37 pass, Hill21:38 ball_touch; raw may revise, two linked phases not independent identical shot. Tavernier01:19 backward pass66.4,69->43,94.5; provider elapsed from period_start79.1s; Scott00:41 separate pass, elapsed41.5s, Hill00:36 long pass, sustained away possession. Video time discrepancies not resolved, no uniform offset assumption. White16:23 ball recovery84.5,12.7. 
Two-match all-pair strict repeat audit (key period/minute/second/ts/team/player/type/x/y/situation): Arsenal209675 1903 pairs zero unmatched, 1760 key groups,45 repeated/45 varied; Atletico215670 1816 pairs zero unmatched,1730 groups,26 repeated/25 varied. Total70 groups with different wording for identical observed event key, incl 19 dangerous_attack and8 attack. Revisions not exact full JSON equality, no independent event count or randomness proof. Strong evidence free text not reliable separate tactical label; user video confirms several literal mismatches. Proposed stop using wording as tactical feature, retain raw action/qualifier/coordinates plus sequence, validate actor/time against video. No code or model changes.
## 2026-12-15 — Coordinate/contact video validation (Arsenal–Bournemouth)
Owner requests marking on-pitch ball contact locations for video validation. Re-read all 25 Arsenal raw action IDs from existing checklist, 24 distinct observed action locations (Hill06:25 two revisions). Exact x/y and pass endpoint q140/141 below, normalized team attacking toward x100; y orientation for comparison not independently validated. Action start ≠ first ball reception; aerial ≠ proven control; pass endpoint ≠ confirmed recipient. Geometry-only preceding pass candidate: same team, different player, provider ts within preceding5s, endpoint distance <=4m (105x68 conversion), no full chain/turnover check, not independently confirmed. No production change.

| Action ID(s) | Clock | Side | Player | Action | Start x,y | Pass endpoint | Prior pass candidate (clock, player, target, distance, dt) |
|---|---|---|---|---|---|---|---|
|827431|33:50|home|N. Madueke|aerial|95.1,45.1|—|33:48 C. Tzolis,95.1,45.1,0m,2.45s|
|802512/802684|06:25|away|J. Hill|miss|96.3,49.6|—|none within5s; known Kluivert06:19 corner target95.9,49.9|
|817817|21:37|away|T. Adams|pass|90.6,44.5|91.3,48.5|—|
|818470|22:25|away|Rayan|aerial|95.7,44.6|—|22:23 A. Scott,93.4,47.2,2.99m,2.51s; owner actor disagreement unresolved|
|814532|18:06|away|M. Tavernier|pass|98.7,92.4|90.9,97.2|—|
|799069|02:25|away|J. Kluivert|pass free kick|71.7,17.9|88.5,43.7|—|
|799794|03:13|away|A. Truffert|pass|55.3,85.7|41.1,61.8|—|
|802428|06:19|away|J. Kluivert|pass corner|99.5,99.5|95.9,49.9|—|
|833349|40:03|home|N. Madueke|pass|83.7,7.9|73.8,23|40:00 D. Rice,83.7,7.9,0m,3.61s|
|821129|25:48|home|N. Madueke|pass|83.1,6|75.4,32.9|25:45 M. Odegaard,82.1,6.6,1.13m,2.46s|
|832092|38:39|home|M. Odegaard|dispossessed|94.5,9.7|—|38:37 B. White,94.5,10.3,0.41m,2.73s (start y outside pitch)|
|817821|21:38|away|J. Hill|ball_touch|91.5,52.2|—|21:37 T. Adams,91.3,48.5,2.52m,1.02s; concurrent goalmouth action|
|812687|16:23|home|B. White|ball_recovery|84.5,12.7|—|—|
|817034|20:45|away|Rayan|pass|83.2,11.6|93.3,10.7|—|
|798271|01:34|away|J. Hill|pass|64.4,23.7|74.4,7.1|—|
|798083|01:19|away|M. Tavernier|pass|66.4,69|43,94.5|01:15 Antonio Silva,67.1,64.6,3.08m,3.33s|
|797626|00:41|away|A. Scott|pass|65.9,32.2|74,10.9|00:39 Evanilson,64.9,32.7,1.10m,1.71s|
|797636|00:47|away|Evanilson|pass|78.9,5.9|82.4,4.6|—|
|797279|00:22|home|C. Tzolis|ball_recovery|65,48|—|—|
|799627|03:03|away|J. Kluivert|pass corner|99.5,99.5|89.5,55.5|—|
|797291|00:22|home|C. Tzolis|pass|65,48.8|67.3,38.2|—|
|850454|48:04|home|N. Madueke|pass|88.1,12.4|86.2,21.7|—|
|832880|39:28|away|Rayan|aerial|72.9,29.2|—|39:23 D. Petrovic,70.4,28.9,2.63m,4.67s|
|799205|02:31|away|Antonio Silva|miss|88.8,43.7|—|—|

Owner will judge coordinate and actor separately. Do not derive calibrated reliability from selected examples or infer exact video timing.
## Owner coordinate review outcome — 2026-12-15
Owner checked first nine of 24 displayed Arsenal–Bournemouth action locations; UI records 9/9 correct location and 9/9 correct actor, no incorrect/uncertain selections. Clocks 33:50 Madueke,06:25 Hill,21:37 Adams,22:25 Rayan,18:06 Tavernier,02:25 Kluivert,03:13 Truffert,06:19 Kluivert,40:03 Madueke. Owner says remaining review unnecessary, all match exactly; stop here per instruction. Remaining 15 individually unmarked, not 24/24 validated. Mirror=true and attacking right in final UI; not proof of universal Y convention. Earlier Rayan actor concern now marked correct by owner in coordinate review; preserve prior observation, no independent adjudication. Small selected visual sample supports raw action position and actor; not proof of exact initial receipt or complete tracking or universal accuracy. Next research proposal: qualifiers and pass-to-next-action sequences, validate against video. No model/DB/service changes.
