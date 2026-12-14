# BSD 70 hücum anlatımı — 140 ham aksiyon örneği

14 Aralık 2026 TSİ. Altı bitmiş maçta 11.500 ham action/livedata eşleşmesi; önce Atalanta–Genoa, gerekirse Gaziantep–Beşiktaş, diğerleri örnek kapsamına dahil. Her terim için farklı maç/period/clock/team/player/action_type anahtarıyla iki örnek. Aynı olay başka terimde tekrarlanabilir; ham revizyonlar final olay kabul edilmez. Pas hedefi tamamlanma/alıcı kanıtı değil. xG raw sürüm; koordinatlar takım yönlü. Kayıt ID'leri pilot.sqlite3 raw_frames.id. 70/70 iki örnek.

## attack

| İfade | Maç (BSD ID) | Devre/saat | Taraf / oyuncu (ID) | Aksiyon | Başlangıç → hedef | Ham xG | Action / livedata frame ID | Alım UTC / action ts |
|---|---|---|---|---|---|---|---|---|
| A break out. | Atalanta–Genoa (210197) | 1 / 03:17 | home C. De Ketelaere (465716) | pass | (70.8, 85.8) → (65.6, 74.9) | — | 1054657 / 1054658 | 1797269613.89 / 1797269611872 |
| A break out. | Atalanta–Genoa (210197) | 1 / 43:41 | away Junior Messias (432070) | miss | (78.1, 33) | 0.0215 | 1063622 / 1063623 | 1797272145.995 / 1797272035580 |
| Attacking move. | Atalanta–Genoa (210197) | 1 / 39:55 | home N. Zalewski (466147) | pass | (70.4, 91.5) → (71.6, 95.6) | — | 1061850 / 1061851 | 1797271811.702 / 1797271809276 |
| Attacking move. | Atalanta–Genoa (210197) | 2 / 54:51 | away M. Ellertsson (488006) | pass | (67.5, 73.9) → (78.4, 87.1) | — | 1070480 / 1070481 | 1797273774.932 / 1797273770342 |
| Attacking with intent. | Atalanta–Genoa (210197) | 1 / 31:59 | home Mario Pašalić (164570) | pass | (64.5, 34.7) → (65.9, 31.7) | — | 1059635 / 1059636 | 1797271334.506 / 1797271333580 |
| Attacking with intent. | Atalanta–Genoa (210197) | 1 / 37:55 | home N. Krstović (233723) | pass | (67.7, 90.3) → (63.5, 92.4) | — | 1061172 / 1061173 | 1797271690.661 / 1797271689812 |
| Brought forward. | Atalanta–Genoa (210197) | 1 / 14:05 | home N. Krstović (233723) | pass | (71.1, 34.7) → (73.4, 27.3) | — | 1057098 / 1057099 | 1797270260.324 / 1797270259655 |
| Brought forward. | Atalanta–Genoa (210197) | 1 / 31:52 | home C. De Ketelaere (465716) | pass | (81.8, 5.4) → (64.3, 9.2) | — | 1059612 / 1059613 | 1797271329.438 / 1797271326572 |
| Bursting forward. | Atalanta–Genoa (210197) | 1 / 07:58 | home N. Zalewski (466147) | pass | (64.1, 94.7) → (70.6, 94.0) | — | 1055809 / 1055810 | 1797269897.038 / 1797269892943 |
| Bursting forward. | Atalanta–Genoa (210197) | 1 / 22:37 | away M. Frendrup (445733) | pass | (65.2, 64.8) → (63.5, 75.1) | — | 1058576 / 1058577 | 1797270775.279 / 1797270771787 |
| Carried through midfield. | Atalanta–Genoa (210197) | 1 / 24:37 | home R. Bellanova (209330) | pass | (76.4, 19.7) → (84.9, 16.0) | — | 1058764 / 1058765 | 1797270893.793 / 1797270891965 |
| Carried through midfield. | Atalanta–Genoa (210197) | 1 / 30:13 | away M. Mitaj (474900) | ball_touch | (70.7, 93.3) | — | 1059293 / 1059294 | 1797271227.564 / 1797271227112 |
| Carried upfield. | Atalanta–Genoa (210197) | 1 / 02:04 | home N. Krstović (233723) | pass | (70, 50.3) → (82.9, 26.7) | — | 1054394 / 1054395 | 1797269542.133 / 1797269538784 |
| Carried upfield. | Atalanta–Genoa (210197) | 1 / 03:01 | home R. Bellanova (209330) | pass | (69.5, 5.3) → (70.9, 8.9) | — | 1054588 / 1054589 | 1797269598.356 / 1797269595912 |
| Driving at them. | Atalanta–Genoa (210197) | 1 / 02:54 | home F. Kessie (173181) | pass | (66.8, 57.1) → (63.8, 41.5) | — | 1054551 / 1054552 | 1797269590.53 / 1797269588336 |
| Driving at them. | Atalanta–Genoa (210197) | 1 / 03:14 | home N. Zalewski (466147) | pass | (69.7, 91.4) → (71.3, 84.7) | — | 1054641 / 1054642 | 1797269609.706 / 1797269608568 |
| Driving forward. | Atalanta–Genoa (210197) | 1 / 23:56 | away D. Sow (185524) | pass | (76, 12.3) → (88.4, 7.6) | — | 1058694 / 1058695 | 1797270851.84 / 1797270850442 |
| Driving forward. | Atalanta–Genoa (210197) | 1 / 28:13 | home E. Elmas (225807) | ball_recovery | (80.8, 46.8) | — | 1059078 / 1059079 | 1797271107.553 / 1797271107342 |
| Going again. | Atalanta–Genoa (210197) | 1 / 11:02 | away M. Ellertsson (488006) | pass | (71, 93.3) → (63.6, 85) | — | 1056434 / 1056435 | 1797270080.001 / 1797270076287 |
| Going again. | Atalanta–Genoa (210197) | 1 / 32:02 | home Mario Pašalić (164570) | pass | (64.2, 39.2) → (61.9, 66.1) | — | 1059643 / 1059644 | 1797271338.676 / 1797271336244 |
| Here they come. | Atalanta–Genoa (210197) | 1 / 10:59 | away M. Mitaj (474900) | pass | (70.4, 85.7) → (79.9, 95.1) | — | 1056421 / 1056422 | 1797270076.591 / 1797270073104 |
| Here they come. | Atalanta–Genoa (210197) | 1 / 31:37 | away H. Traoré (424044) | ball_touch | (68, 71.1) | — | 1059556 / 1059557 | 1797271311.75 / 1797271311127 |
| Looking to break. | Atalanta–Genoa (210197) | 1 / 12:13 | away H. Traoré (424044) | pass | (74.4, 92.3) → (83.6, 56.4) | — | 1056692 / 1056693 | 1797270149.017 / 1797270147583 |
| Looking to break. | Atalanta–Genoa (210197) | 1 / 16:48 | home D. Zappacosta (105700) | miss | (74.8, 59.1) | 0.0258 | 1057751 / 1057752 | 1797270427.906 / 1797270422846 |
| Making ground. | Atalanta–Genoa (210197) | 1 / 16:37 | home C. De Ketelaere (465716) | pass | (70.6, 16.5) → (74.0, 27.7) | — | 1057691 / 1057692 | 1797270414.329 / 1797270411958 |
| Making ground. | Atalanta–Genoa (210197) | 1 / 22:05 | home E. Elmas (225807) | challenge | (76.3, 4.7) | — | 1058499 / 1058500 | 1797270740.176 / 1797270739854 |
| Move launched. | Atalanta–Genoa (210197) | 1 / 24:05 | away H. Traoré (424044) | miss | (74.5, 67.2) | 0.0173 | 1058796 / 1058797 | 1797270913.046 / 1797270859258 |
| Move launched. | Atalanta–Genoa (210197) | 1 / 34:11 | home D. Zappacosta (105700) | pass | (70, 89.7) → (73.6, 74.7) | — | 1060109 / 1060110 | 1797271467.253 / 1797271465756 |
| Numbers committed forward. | Atalanta–Genoa (210197) | 1 / 03:06 | home F. Kessie (173181) | pass | (66, 19.2) → (54.8, 48.3) | — | 1054606 / 1054607 | 1797269603.174 / 1797269600487 |
| Numbers committed forward. | Atalanta–Genoa (210197) | 1 / 22:31 | away M. Ellertsson (488006) | pass | (82.1, 73.5) → (82.1, 73.5) | — | 1058548 / 1058549 | 1797270765.665 / 1797270765131 |
| On the attack. | Atalanta–Genoa (210197) | 1 / 16:48 | home D. Zappacosta (105700) | miss | (74.8, 59.1) | 0.0258 | 1057777 / 1057778 | 1797270432.707 / 1797270422846 |
| On the attack. | Atalanta–Genoa (210197) | 1 / 23:04 | away H. Traoré (424044) | pass | (72.4, 24) → (83.8, 8) | — | 1058612 / 1058613 | 1797270802.149 / 1797270798747 |
| On the charge. | Atalanta–Genoa (210197) | 1 / 14:01 | home R. Bellanova (209330) | aerial | (63.7, 7.9) | — | 1057074 / 1057075 | 1797270256.489 / 1797270255999 |
| On the charge. | Atalanta–Genoa (210197) | 1 / 17:23 | home N. Zalewski (466147) | tackle | (66.1, 86.5) | — | 1057861 / 1057862 | 1797270459.072 / 1797270457206 |
| On the front foot. | Atalanta–Genoa (210197) | 1 / 10:57 | away D. Sow (185524) | pass | (70.2, 63.6) → (70.4, 85.4) | — | 1056413 / 1056414 | 1797270073.277 / 1797270071264 |
| On the front foot. | Atalanta–Genoa (210197) | 2 / 46:59 | away M. Mitaj (474900) | pass | (79.5, 92.4) → (95.5, 88.3) | — | 1068244 / 1068245 | 1797273300.831 / 1797273298137 |
| On the move. | Atalanta–Genoa (210197) | 1 / 00:07 | home R. Bellanova (209330) | pass | (78.7, 6.6) → (100.7, 9.2) | — | 1054061 / 1054062 | 1797269425.517 / 1797269421304 |
| On the move. | Atalanta–Genoa (210197) | 1 / 11:57 | home C. De Ketelaere (465716) | pass | (63.7, 71.2) → (68.8, 87.4) | — | 1056634 / 1056635 | 1797270131.994 / 1797270131223 |
| On the offensive. | Atalanta–Genoa (210197) | 1 / 33:15 | home F. Kessie (173181) | pass | (65.4, 7.2) → (63.8, 3.5) | — | 1059874 / 1059875 | 1797271410.415 / 1797271409440 |
| On the offensive. | Atalanta–Genoa (210197) | 1 / 38:51 | home N. Krstović (233723) | pass | (73.5, 56.8) → (76.2, 57.0) | — | 1061467 / 1061468 | 1797271746.934 / 1797271745652 |
| Piling on pressure. | Atalanta–Genoa (210197) | 1 / 03:15 | home C. De Ketelaere (465716) | pass | (71.3, 84.7) → (68.6, 84.3) | — | 1054645 / 1054646 | 1797269611.103 / 1797269609464 |
| Piling on pressure. | Atalanta–Genoa (210197) | 1 / 42:40 | away K. Ehizibue (198081) | pass | (75.9, 8.2) → (67.8, 27.4) | — | 1062725 / 1062726 | 1797271976.813 / 1797271974115 |
| Play being stretched. | Atalanta–Genoa (210197) | 1 / 32:04 | home G. Scalvini (519394) | pass | (63.1, 67.9) → (72.9, 88.8) | — | 1059655 / 1059656 | 1797271344.282 / 1797271338300 |
| Play being stretched. | Atalanta–Genoa (210197) | 1 / 33:01 | home Mario Pašalić (164570) | pass | (63.4, 62) → (61.7, 58.3) | — | 1059830 / 1059831 | 1797271398.469 / 1797271395837 |
| Pouring forward. | Atalanta–Genoa (210197) | 1 / 32:00 | home F. Kessie (173181) | pass | (65.9, 31.7) → (62.2, 33.5) | — | 1059639 / 1059640 | 1797271335.683 / 1797271334252 |
| Pouring forward. | Atalanta–Genoa (210197) | 1 / 32:14 | home N. Zalewski (466147) | pass | (78.2, 93.5) → (71.8, 95.8) | — | 1059684 / 1059685 | 1797271350.273 / 1797271348760 |
| Probing the defence. | Atalanta–Genoa (210197) | 1 / 01:40 | home R. Bellanova (209330) | blocked_pass | (64.5, 8.5) | — | 1054274 / 1054275 | 1797269514.827 / 1797269514584 |
| Probing the defence. | Atalanta–Genoa (210197) | 1 / 02:52 | home N. Krstović (233723) | pass | (65, 69) → (63.7, 61.4) | — | 1054536 / 1054537 | 1797269588.572 / 1797269586736 |
| Pushing for an opening. | Atalanta–Genoa (210197) | 1 / 10:54 | away Junior Messias (432070) | pass | (71.4, 44.6) → (70.4, 55.1) | — | 1056411 / 1056412 | 1797270071.541 / 1797270068816 |
| Pushing for an opening. | Atalanta–Genoa (210197) | 1 / 14:38 | home N. Zalewski (466147) | pass | (73.6, 37.3) → (82.6, 27.9) | — | 1057224 / 1057225 | 1797270295.162 / 1797270292767 |
| Pushing the line. | Atalanta–Genoa (210197) | 1 / 12:53 | home N. Zalewski (466147) | pass | (64.5, 68.2) → (73.0, 71.5) | — | 1056813 / 1056814 | 1797270188.551 / 1797270187919 |
| Pushing the line. | Atalanta–Genoa (210197) | 1 / 16:40 | home N. Krstović (233723) | pass | (74, 27.7) → (81.9, 7.1) | — | 1057704 / 1057705 | 1797270416.718 / 1797270414780 |
| Running at them. | Atalanta–Genoa (210197) | 1 / 03:04 | home E. Elmas (225807) | pass | (70.5, 11.5) → (66.2, 14.7) | — | 1054596 / 1054597 | 1797269600.784 / 1797269598240 |
| Running at them. | Atalanta–Genoa (210197) | 1 / 03:22 | home C. De Ketelaere (465716) | pass | (66.7, 87.9) → (56.8, 77.7) | — | 1054679 / 1054680 | 1797269620.236 / 1797269616808 |
| Stepping it on. | Atalanta–Genoa (210197) | 1 / 23:00 | away Junior Messias (432070) | pass | (64.8, 3.1) → (74.5, 17.3) | — | 1058604 / 1058605 | 1797270796.526 / 1797270794123 |
| Stepping it on. | Atalanta–Genoa (210197) | 1 / 24:05 | away H. Traoré (424044) | miss | (74.5, 67.2) | 0.0173 | 1058788 / 1058789 | 1797270906.447 / 1797270859258 |
| Stretching the back line. | Atalanta–Genoa (210197) | 1 / 33:56 | home F. Kessie (173181) | pass | (64.4, 42.9) → (55.3, 34.8) | — | 1060052 / 1060053 | 1797271454.731 / 1797271450564 |
| Stretching the back line. | Atalanta–Genoa (210197) | 1 / 40:10 | home E. Elmas (225807) | pass | (69.1, 87) → (61.5, 88.7) | — | 1061943 / 1061944 | 1797271827.506 / 1797271824652 |
| Surge upfield. | Atalanta–Genoa (210197) | 1 / 44:46 | home C. De Ketelaere (465716) | pass | (73.4, 20.1) → (81.2, 37.9) | — | 1063409 / 1063410 | 1797272103.729 / 1797272100947 |
| Surge upfield. | Atalanta–Genoa (210197) | 2 / 63:04 | away S. El Shaarawy (58928) | pass | (78.4, 92.6) → (84.4, 81.4) | — | 1072489 / 1072490 | 1797274265.931 / 1797274263314 |
| Switch and run. | Atalanta–Genoa (210197) | 1 / 03:16 | home N. Zalewski (466147) | pass | (68.5, 77.6) → (70.2, 84.1) | — | 1054651 / 1054652 | 1797269612.109 / 1797269610767 |
| Switch and run. | Atalanta–Genoa (210197) | 1 / 43:25 | away D. Sow (185524) | pass | (73.4, 23.6) → (82.3, 8.9) | — | 1062973 / 1062974 | 1797272022.948 / 1797272019440 |
| Taking it on. | Atalanta–Genoa (210197) | 1 / 14:35 | home N. Krstović (233723) | pass | (64.4, 57.1) → (65.0, 39.1) | — | 1057216 / 1057217 | 1797270292.967 / 1797270289511 |
| Taking it on. | Atalanta–Genoa (210197) | 1 / 24:36 | home R. Bellanova (209330) | interception | (63.2, 17.1) | — | 1058757 / 1058758 | 1797270891.066 / 1797270890894 |
| Tempo stepped up. | Atalanta–Genoa (210197) | 2 / 70:43 | away M. Frendrup (445733) | pass | (77.3, 49.6) → (73.8, 51.9) | — | 1073820 / 1073821 | 1797274724.538 / 1797274721967 |
| Tempo stepped up. | Atalanta–Genoa (210197) | 2 / 70:47 | away M. Mitaj (474900) | pass | (76.4, 84.5) → (71.3, 80.8) | — | 1073825 / 1073826 | 1797274728.597 / 1797274725743 |
| Testing the press. | Atalanta–Genoa (210197) | 1 / 03:19 | home Mario Pašalić (164570) | pass | (66.3, 75.2) → (68.9, 85.0) | — | 1054669 / 1054670 | 1797269617.065 / 1797269613719 |
| Testing the press. | Atalanta–Genoa (210197) | 1 / 03:29 | home D. Zappacosta (105700) | pass | (67.3, 91.1) → (59.8, 80.3) | — | 1054704 / 1054705 | 1797269626.041 / 1797269623390 |
| Working forward. | Atalanta–Genoa (210197) | 1 / 24:25 | home N. Krstović (233723) | tackle | (65.9, 47.7) | — | 1058741 / 1058742 | 1797270884.413 / 1797270879757 |
| Working forward. | Atalanta–Genoa (210197) | 1 / 39:57 | home D. Zappacosta (105700) | pass | (69.8, 95.2) → (69.0, 81.7) | — | 1061870 / 1061871 | 1797271816.287 / 1797271811388 |

## dangerous_attack

| İfade | Maç (BSD ID) | Devre/saat | Taraf / oyuncu (ID) | Aksiyon | Başlangıç → hedef | Ham xG | Action / livedata frame ID | Alım UTC / action ts |
|---|---|---|---|---|---|---|---|---|
| Bearing down on goal! | Atalanta–Genoa (210197) | 1 / 10:27 | away M. Ellertsson (488006) | miss | (87.8, 55.1) | 0.0697 | 1056375 / 1056376 | 1797270061.675 / 1797270041824 |
| Bearing down on goal! | Atalanta–Genoa (210197) | 1 / 24:41 | home R. Bellanova (209330) | pass | (92.2, 22.9) → (96.2, 48.6) | — | 1058778 / 1058779 | 1797270897.802 / 1797270895709 |
| Big chance brewing! | Atalanta–Genoa (210197) | 2 / 66:23 | away M. Osmajić (449327) | miss | (88.2, 52.2) | 0.0663 | 1073221 / 1073222 | 1797274487.967 / 1797274461906 |
| Big chance brewing! | Atalanta–Genoa (210197) | 2 / 87:49 | home Éderson (463184) | pass | (96, 73) → (93, 69) | — | 1078036 / 1078037 | 1797275748.922 / 1797275748141 |
| Biting at the heels! | Atalanta–Genoa (210197) | 2 / 67:20 | away H. Traoré (424044) | pass | (93.6, 75.9) → (101.6, 34.2) | — | 1073321 / 1073322 | 1797274520.402 / 1797274519250 |
| Biting at the heels! | Gaziantep–Beşiktaş (216077) | 2 / 64:55 | away D. Vlahović (225479) | ball_touch | (89, 54.6) | — | 1066308 / 1066309 | 1797272790.948 / 1797272790575 |
| Burst through! | Gaziantep–Beşiktaş (216077) | 1 / 45:35 | away A. Murillo (204401) | aerial | (91.5, 55.4) | — | 1057952 / 1057953 | 1797270491.536 / 1797270490779 |
| Burst through! | Gaziantep–Beşiktaş (216077) | 2 / 61:19 | away M. Rashica (212723) | miss | (92, 45.4) | 0.081 | 1065579 / 1065580 | 1797272579.167 / 1797272575319 |
| Could break it open! | Atalanta–Genoa (210197) | 1 / 31:47 | home R. Bellanova (209330) | pass | (93.7, 3.5) → (87.9, 4.8) | — | 1059602 / 1059603 | 1797271326.86 / 1797271321796 |
| Could break it open! | Atalanta–Genoa (210197) | 1 / 37:05 | home E. Elmas (225807) | pass | (88.4, 5.6) → (88.5, 46.2) | — | 1060916 / 1060917 | 1797271643.532 / 1797271639628 |
| Could finish this one! | Atalanta–Genoa (210197) | 1 / 37:08 | home N. Krstović (233723) | miss | (88.6, 43) | 0.0469 | 1061916 / 1061917 | 1797271823.893 / 1797271642628 |
| Could finish this one! | Gaziantep–Beşiktaş (216077) | 1 / 14:47 | away O. Kökçü (247962) | ball_touch | (91.9, 92) | — | 1052400 / 1052401 | 1797268643.675 / 1797268643425 |
| Cranking the pressure! | Atalanta–Genoa (210197) | 1 / 10:27 | away M. Ellertsson (488006) | miss | (87.8, 55.1) | 0.0697 | 1056341 / 1056342 | 1797270053.955 / 1797270041824 |
| Cranking the pressure! | Atalanta–Genoa (210197) | 1 / 25:42 | away M. Osmajić (449327) | miss | (83.1, 30.4) | 0.0322 | 1059082 / 1059083 | 1797271109.368 / 1797270956297 |
| Danger now! | Atalanta–Genoa (210197) | 1 / 06:42 | away M. Osmajić (449327) | miss | (85.7, 35.2) | 0.2872 | 1055906 / 1055907 | 1797269921.886 / 1797269816980 |
| Danger now! | Atalanta–Genoa (210197) | 1 / 23:07 | away Junior Messias (432070) | pass | (87.2, 8.3) → (87.6, 12.2) | — | 1058614 / 1058615 | 1797270802.366 / 1797270801914 |
| Dangerous attack! | Atalanta–Genoa (210197) | 1 / 37:08 | home N. Krstović (233723) | miss | (88.6, 43) | 0.0469 | 1062061 / 1062062 | 1797271851.33 / 1797271642628 |
| Dangerous attack! | Atalanta–Genoa (210197) | 2 / 48:02 | home C. De Ketelaere (465716) | ball_touch | (88, 55.6) | — | 1068486 / 1068487 | 1797273361.867 / 1797273361344 |
| Dangerous territory! | Atalanta–Genoa (210197) | 1 / 03:44 | home R. Bellanova (209330) | challenge | (87.2, 5.9) | — | 1054751 / 1054752 | 1797269638.373 / 1797269638168 |
| Dangerous territory! | Atalanta–Genoa (210197) | 1 / 24:39 | home E. Elmas (225807) | ball_recovery | (84.9, 16) | — | 1058766 / 1058767 | 1797270894.001 / 1797270893541 |
| Defence carved open! | Atalanta–Genoa (210197) | 2 / 77:33 | home R. Bellanova (209330) | blocked_pass | (94.6, 13.2) | — | 1075182 / 1075183 | 1797275132.888 / 1797275132381 |
| Defence carved open! | Gaziantep–Beşiktaş (216077) | 1 / 17:54 | away V. Černý (181928) | blocked_pass | (84.6, 5.3) | — | 1052714 / 1052715 | 1797268831.042 / 1797268830465 |
| Defence pulled apart! | Atalanta–Genoa (210197) | 1 / 03:50 | home R. Bellanova (209330) | blocked_pass | (91.3, 5.3) | — | 1054773 / 1054774 | 1797269644.359 / 1797269644176 |
| Defence pulled apart! | Atalanta–Genoa (210197) | 1 / 24:30 | home N. Krstović (233723) | take_on | (87.8, 56.4) | — | 1058745 / 1058746 | 1797270885.612 / 1797270884770 |
| Defence scrambling! | Atalanta–Genoa (210197) | 1 / 26:50 | home N. Krstović (233723) | blocked_pass | (92.6, 85.5) | — | 1058963 / 1058964 | 1797271024.634 / 1797271024293 |
| Defence scrambling! | Atalanta–Genoa (210197) | 1 / 37:08 | home N. Krstović (233723) | miss | (88.5, 46.2) | 0.0779 | 1061411 / 1061412 | 1797271737.713 / 1797271642628 |
| Eyes lit up! | Atalanta–Genoa (210197) | 1 / 10:27 | away M. Ellertsson (488006) | miss | (87.5, 57.3) | 0.0635 | 1056612 / 1056613 | 1797270125.936 / 1797270041824 |
| Eyes lit up! | Atalanta–Genoa (210197) | 1 / 23:09 | away H. Traoré (424044) | pass | (86.7, 24.4) → (93.6, 27.4) | — | 1058620 / 1058621 | 1797270805.045 / 1797270803307 |
| Hard work for the back four! | Atalanta–Genoa (210197) | 1 / 23:57 | away M. Mitaj (474900) | pass | (87.1, 7.7) → (92.1, 49.1) | — | 1058702 / 1058703 | 1797270854.235 / 1797270851531 |
| Hard work for the back four! | Atalanta–Genoa (210197) | 1 / 36:57 | home D. Zappacosta (105700) | pass | (97.6, 70.5) → (88.0, 4.2) | — | 1060888 / 1060889 | 1797271637.886 / 1797271631940 |
| In behind the defence! | Atalanta–Genoa (210197) | 1 / 35:31 | away K. Ehizibue (198081) | pass | (87.8, 7.1) → (92.3, 34.6) | — | 1060445 / 1060446 | 1797271547.465 / 1797271545655 |
| In behind the defence! | Atalanta–Genoa (210197) | 2 / 51:06 | home N. Zalewski (466147) | pass | (99.5, 99.5) → (96.6, 47.4) | — | 1069486 / 1069487 | 1797273547.793 / 1797273544898 |
| Into the box! | Atalanta–Genoa (210197) | 1 / 25:42 | away M. Osmajić (449327) | miss | (83.1, 30.4) | 0.0322 | 1065134 / 1065135 | 1797272467.696 / 1797270956297 |
| Into the box! | Atalanta–Genoa (210197) | 2 / 70:36 | away S. El Shaarawy (58928) | pass | (95.7, 75.4) → (96.4, 51.6) | — | 1073799 / 1073800 | 1797274716.064 / 1797274715890 |
| Keeper in danger! | Atalanta–Genoa (210197) | 1 / 24:43 | home Mario Pašalić (164570) | aerial | (96.2, 48.6) | — | 1058780 / 1058781 | 1797270899.197 / 1797270897470 |
| Keeper in danger! | Atalanta–Genoa (210197) | 1 / 43:21 | away M. Mitaj (474900) | pass | (99.5, 0.5) → (95.5, 44) | — | 1062957 / 1062958 | 1797272017.67 / 1797272015250 |
| Keeper sweating! | Atalanta–Genoa (210197) | 1 / 06:42 | away M. Osmajić (449327) | miss | (85.7, 35.2) | 0.0428 | 1055531 / 1055532 | 1797269837.622 / 1797269816980 |
| Keeper sweating! | Atalanta–Genoa (210197) | 2 / 66:23 | away M. Osmajić (449327) | miss | (88.2, 52.2) | 0.0663 | 1073210 / 1073211 | 1797274484.158 / 1797274461906 |
| Loading up! | Atalanta–Genoa (210197) | 2 / 89:59 | away S. El Shaarawy (58928) | ball_touch | (87.2, 54.3) | — | 1078673 / 1078674 | 1797275878.655 / 1797275878214 |
| Loading up! | Gaziantep–Beşiktaş (216077) | 1 / 39:03 | away S. Özcan (204581) | pass | (84.3, 45.2) → (89.4, 69.4) | — | 1056508 / 1056509 | 1797270101.003 / 1797270099517 |
| Look out! | Atalanta–Genoa (210197) | 1 / 24:44 | home Mario Pašalić (164570) | miss | (95, 49.3) | 0.465 | 1058806 / 1058807 | 1797270918.728 / 1797270898109 |
| Look out! | Atalanta–Genoa (210197) | 1 / 37:12 | home Mario Pašalić (164570) | ball_touch | (89.3, 48.6) | — | 1060951 / 1060952 | 1797271646.526 / 1797271646176 |
| On the edge of something! | Atalanta–Genoa (210197) | 1 / 06:42 | away M. Osmajić (449327) | miss | (85.7, 35.2) | 0.2872 | 1055553 / 1055554 | 1797269842.418 / 1797269816980 |
| On the edge of something! | Atalanta–Genoa (210197) | 1 / 24:44 | home Mario Pašalić (164570) | miss | (95, 49.3) | 0.465 | 1058846 / 1058847 | 1797270952.961 / 1797270898109 |
| On top of the defence! | Atalanta–Genoa (210197) | 1 / 02:07 | home E. Elmas (225807) | pass | (89, 25.9) → (101.4, 82.9) | — | 1054408 / 1054409 | 1797269545.712 / 1797269541793 |
| On top of the defence! | Atalanta–Genoa (210197) | 1 / 16:43 | home F. Kessie (173181) | miss | (91.4, 41.1) | 0.0776 | 1058049 / 1058050 | 1797270528.881 / 1797270417296 |
| Piling in! | Atalanta–Genoa (210197) | 1 / 08:02 | home C. De Ketelaere (465716) | ball_touch | (89.8, 91.4) | — | 1055811 / 1055812 | 1797269897.433 / 1797269896815 |
| Piling in! | Atalanta–Genoa (210197) | 1 / 15:56 | home R. Bellanova (209330) | pass | (87.4, 24.4) → (87.1, 41.5) | — | 1057542 / 1057543 | 1797270372.679 / 1797270370894 |
| Ready to strike! | Atalanta–Genoa (210197) | 2 / 66:25 | away A. Marcandalli (624931) | aerial | (93.8, 54) | — | 1073154 / 1073155 | 1797274464.478 / 1797274464640 |
| Ready to strike! | Atalanta–Genoa (210197) | 2 / 71:51 | away J. Vásquez (431026) | miss | (93.5, 54.1) | 0.12 | 1074023 / 1074024 | 1797274857.592 / 1797274789871 |
| Real problems! | Atalanta–Genoa (210197) | 1 / 10:18 | away Junior Messias (432070) | aerial | (83.7, 30) | — | 1056276 / 1056277 | 1797270032.919 / 1797270032513 |
| Real problems! | Atalanta–Genoa (210197) | 1 / 14:40 | home E. Elmas (225807) | pass | (85.2, 28.6) → (82.5, 42.1) | — | 1057238 / 1057239 | 1797270298.379 / 1797270294966 |
| Real threat now! | Atalanta–Genoa (210197) | 2 / 87:11 | away J. Vásquez (431026) | miss | (88.9, 57.3) | 0.0628 | 1078742 / 1078743 | 1797275895.077 / 1797275709751 |
| Real threat now! | Gaziantep–Beşiktaş (216077) | 1 / 27:46 | away V. Černý (181928) | pass | (92.5, 30.6) → (89.1, 45.1) | — | 1054049 / 1054050 | 1797269423.194 / 1797269422800 |
| Sensing an opening! | Atalanta–Genoa (210197) | 1 / 23:54 | away A. Marcandalli (624931) | aerial | (92.4, 48.1) | — | 1058684 / 1058685 | 1797270849.029 / 1797270848220 |
| Sensing an opening! | Atalanta–Genoa (210197) | 1 / 24:44 | home Mario Pašalić (164570) | miss | (95, 49.3) | 0.5691 | 1058888 / 1058889 | 1797270972.582 / 1797270898109 |
| Serious threat! | Atalanta–Genoa (210197) | 1 / 10:15 | away M. Osmajić (449327) | pass | (93.8, 24.4) → (93.8, 24.4) | — | 1056262 / 1056263 | 1797270030.516 / 1797270029680 |
| Serious threat! | Atalanta–Genoa (210197) | 1 / 36:54 | home D. Zappacosta (105700) | pass | (93.2, 72.1) → (95.8, 55.2) | — | 1060849 / 1060850 | 1797271630.68 / 1797271629400 |
| Sniff of goal! | Atalanta–Genoa (210197) | 1 / 16:01 | home N. Krstović (233723) | miss | (88.5, 41.8) | 0.0785 | 1057666 / 1057667 | 1797270405.928 / 1797270375615 |
| Sniff of goal! | Atalanta–Genoa (210197) | 2 / 70:33 | away S. El Shaarawy (58928) | pass | (98.2, 72.4) → (98.2, 72.4) | — | 1073795 / 1073796 | 1797274713.026 / 1797274712447 |
| Swarming forward! | Atalanta–Genoa (210197) | 1 / 10:23 | away K. Ehizibue (198081) | pass | (90.4, 8) → (92.4, 47.8) | — | 1056296 / 1056297 | 1797270040.52 / 1797270037922 |
| Swarming forward! | Atalanta–Genoa (210197) | 1 / 16:42 | home E. Elmas (225807) | pass | (86.9, 5.7) → (91.2, 47.6) | — | 1057721 / 1057722 | 1797270419.681 / 1797270416526 |
| They are in! | Atalanta–Genoa (210197) | 1 / 23:10 | away Junior Messias (432070) | pass | (96.2, 28.8) → (96.2, 28.8) | — | 1058622 / 1058623 | 1797270805.415 / 1797270804762 |
| They are in! | Atalanta–Genoa (210197) | 1 / 42:47 | away K. Ehizibue (198081) | pass | (89.1, 17.9) → (92.9, 39.7) | — | 1062765 / 1062766 | 1797271982.43 / 1797271981187 |
| They smell blood! | Atalanta–Genoa (210197) | 1 / 16:43 | home F. Kessie (173181) | miss | (91.4, 41.1) | 0.0776 | 1057966 / 1057967 | 1797270498.152 / 1797270417296 |
| They smell blood! | Atalanta–Genoa (210197) | 1 / 24:03 | away M. Osmajić (449327) | pass | (85.3, 80.9) → (73.7, 68.8) | — | 1058706 / 1058707 | 1797270860.036 / 1797270857642 |
| Threat through the middle! | Atalanta–Genoa (210197) | 1 / 10:26 | away H. Traoré (424044) | aerial | (92, 47.9) | — | 1056300 / 1056301 | 1797270040.915 / 1797270040320 |
| Threat through the middle! | Atalanta–Genoa (210197) | 2 / 48:37 | home C. De Ketelaere (465716) | pass | (87.7, 74) → (85.2, 69.3) | — | 1068647 / 1068648 | 1797273398.701 / 1797273396810 |
| Trouble at the back! | Atalanta–Genoa (210197) | 1 / 16:01 | home N. Krstović (233723) | miss | (88.5, 41.8) | 0.0679 | 1057648 / 1057649 | 1797270400.72 / 1797270375615 |
| Trouble at the back! | Atalanta–Genoa (210197) | 1 / 16:43 | home F. Kessie (173181) | miss | (91.4, 41.1) | 0.0884 | 1057940 / 1057941 | 1797270491.152 / 1797270417296 |

## Timing and actors
Atalanta 1973 paired messages; median receive minus provider ts 2.149s; p90 9.928s, min -0.595s, max 2803.016s; includes delayed revisions and clock skew; not independent pitch-event latency. 1151/1151 raw pass rows have player name and q140/q141. No explicit pass recipient verified. 41 groups of same observed event key varied phrases in prior audit. No production changes.
