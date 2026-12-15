# 13 December — 2 independent rapid attacks, 35m and CSA
Read-only canonical BSD replay:126 fixture catalog,74 with actions,128828 dedup event/period/clock/side/player/type keys;69 fixtures/108 covered and score-reconciled halves,28 halves excluded for coverage and12 for incomplete goal ledger. Pass coverage within120s endpoints and no gaps>180s. Original Attack V3 split/classify on canonical actions; 183 goals,23 fast,5 counter,14 direct,2 direct_candidate,53 unknown;26 goals followed earlier shot in same run (first-shot label may not equal goal mechanism). Goal score path checked against preceding/subsequent passes and HT/FT. No own-goal inference from actor mismatch alone. 
Feature: enumerate every contiguous own action-origin segment within v3 possession proxy run, provider timestamp 0<dt<20s, longitudinal net dx>=35m, no restart or goal, valid coordinate endpoints/player IDs, all intermediate coordinates valid, path bad<=2 (original path tolerance); zero-pass segment requires same-player endpoints and bad0. CSA observed controlled action endpoint x>=84.285714, y20.35–79.65. One count per independent v3 run, >=2 different runs entirely inside rolling window, >=1 CSA segment. Only segment endpoints up to trigger used; same-period. No xG/shots/relative superiority condition. Strict sensitivity path bad0. Original splitter may ignore unsupported opposing actions and uses lookahead for supported control, canonical revisions not received-time replay; no live causal validation. Rapid segments may be terminal bursts in set possessions, not necessarily true counter/fast attack. 2896 qualifying runs,747 with CSA,1715 with strict path.
First per team/half; results any goal or AttackV3 fast/counter/direct goal (candidate excluded) before half end or within next10/15m. Also duration cooldown repeated triggers. 
|Rule|First N|Any HT/FT|Mechanism HT/FT|Any next10|Mech next10|Any next15|Mech next15|
|---|---:|---:|---:|---:|---:|---:|---:|
|10m|194|88|32|31|8|45|10|
|15m|194|88|32|31|8|45|10|
|10m strict|151|65|26|27|11|39|12|
|15m strict|157|70|27|28|12|42|13|
|10m cooldown|538|195|73|97|29|125|38|
|15m cooldown|445|166|64|78|26|104|32|
|10m strict cooldown|278|97|37|50|15|66|19|
|15m strict cooldown|271|99|38|48|18|64|20|
Matched time grid (fixed 5m checkpoints minute15–35/60–80, both sides, full history and next10 regulation): all1080/184 any/45 mechanism; 10m rule510/105/31, complement570/79/14; 15m rule667/130/37, complement413/54/8. Overlap, no strength/score matching, no independent holdout. No production changes.

## 10_main all first triggers (194)
|Team|Half|Trigger|Score H-A|Rapid|CSA|Opp rapid|Subsequent goals (time/type)|Mechanism hit|
|---|---:|---|---|---:|---:|---:|---|---|
|Arsenal|1|35:22|1-1|2|1|2|—|N|
|Bournemouth|1|05:44|0-0|2|1|0|31:15 free_kick|N|
|Brighton & Hove Albion|1|03:28|0-0|2|1|1|17:18 set|N|
|Everton|1|28:08|1-0|3|1|1|—|N|
|Coventry City|2|54:19|0-3|3|1|2|—|N|
|Aston Villa|2|52:34|0-3|2|1|2|77:36 fast; 79:50 unknown; 88:06 direct_candidate|Y|
|Crystal Palace|1|14:31|0-0|2|1|2|34:36 combination|N|
|Manchester United|1|03:13|0-0|2|1|1|—|N|
|Crystal Palace|2|58:00|1-0|2|1|4|58:03 unknown|N|
|Manchester United|2|49:42|1-0|3|1|0|80:02 combination|N|
|Sunderland|1|37:00|1-0|4|1|0|—|N|
|Nottingham Forest|1|16:16|1-0|4|1|2|46:32 fast|Y|
|Inter|1|23:30|1-1|2|2|3|—|N|
|Torino|1|35:11|1-2|2|1|2|—|N|
|Inter|2|47:29|1-2|2|1|1|49:36 unknown; 88:06 set|N|
|Parma|1|05:17|0-0|2|2|2|37:19 direct|Y|
|SSC Napoli|1|13:47|0-0|7|1|3|—|N|
|AC Milan|1|11:12|0-0|3|1|4|—|N|
|SSC Napoli|2|80:18|1-1|3|1|2|—|N|
|AC Milan|2|64:26|1-1|3|1|1|—|N|
|Lorient|1|13:58|0-0|5|1|5|—|N|
|LOSC Lille|1|06:51|0-0|3|1|2|—|N|
|Lorient|2|70:02|0-0|4|1|4|83:29 set; 89:22 penalty|N|
|LOSC Lille|2|49:24|0-0|2|1|0|—|N|
|Olympique Lyonnais|1|07:13|0-0|3|1|0|26:42 corner|N|
|Olympique Lyonnais|2|51:25|1-2|2|1|1|—|N|
|Olympique de Marseille|2|54:40|1-2|2|1|2|—|N|
|Stade Rennais|1|16:44|0-0|6|1|3|24:26 set; 47:19 set|N|
|AS Monaco|1|07:17|0-0|2|1|2|28:20 fast|Y|
|Stade Rennais|2|60:34|2-1|3|1|2|72:32 direct; 77:05 corner|Y|
|AS Monaco|2|48:54|2-1|2|1|2|66:39 unknown|N|
|AFC Ajax|1|05:55|0-0|2|1|1|13:26 direct|Y|
|AFC Ajax|2|49:31|1-1|2|1|2|78:35 direct|Y|
|SC Cambuur|2|47:44|1-1|2|1|0|—|N|
|AZ Alkmaar|1|05:48|0-0|2|1|4|—|N|
|NEC Nijmegen|1|02:16|0-0|2|1|0|25:55 corner|N|
|AZ Alkmaar|2|48:45|0-1|3|1|2|—|N|
|NEC Nijmegen|2|48:05|0-1|2|2|2|—|N|
|FC Groningen|1|17:21|1-0|4|1|2|24:39 fast; 30:48 direct|Y|
|Feyenoord|1|05:35|1-0|2|1|1|39:37 fast; 46:12 corner|Y|
|FC Groningen|2|68:53|4-3|4|1|2|83:48 individual; 86:03 counter|Y|
|Feyenoord|2|45:50|3-2|2|1|0|46:46 unknown; 89:10 fast; 93:48 unknown|Y|
|PSV Eindhoven|1|14:46|0-0|7|1|0|25:36 set; 28:43 unknown|N|
|SC Telstar|1|38:22|2-0|3|1|3|—|N|
|PSV Eindhoven|2|53:10|2-0|3|1|2|81:09 combination; 92:57 penalty|N|
|SC Telstar|2|84:55|3-0|4|1|0|89:15 unknown|N|
|Willem II Tilburg|1|12:22|0-0|4|1|2|—|N|
|ADO Den Haag|1|02:14|0-0|2|1|0|—|N|
|Willem II Tilburg|2|50:53|0-0|3|1|2|—|N|
|ADO Den Haag|2|51:43|0-0|3|1|3|—|N|
|Heart of Midlothian|1|06:26|0-0|3|1|1|18:35 unknown; 42:39 corner|N|
|Motherwell|1|35:24|1-0|3|1|4|—|N|
|Heart of Midlothian|2|63:56|2-0|4|1|2|71:29 unknown|N|
|Motherwell|2|47:38|2-0|3|1|0|—|N|
|Wisła Kraków|1|22:01|1-0|3|1|0|—|N|
|Wisła Kraków|2|51:09|2-0|2|1|1|77:53 corner; 85:44 unknown; 89:45 penalty|N|
|Jagiellonia Białystok|1|12:15|1-0|5|1|0|26:48 unknown|N|
|Club Brugge KV|1|08:03|0-0|2|1|3|25:33 unknown; 34:02 set|N|
|KVC Westerlo|1|01:45|0-0|2|1|0|—|N|
|Club Brugge KV|2|51:13|2-0|3|1|1|—|N|
|KVC Westerlo|2|54:45|2-0|4|1|4|54:50 counter|Y|
|KAA Gent|1|10:56|0-0|4|1|4|—|N|
|Sint-Truidense VV|1|19:22|0-0|3|1|4|27:10 own_goal|N|
|KAA Gent|2|48:53|0-1|2|1|2|52:09 unknown; 58:12 unknown|N|
|Sint-Truidense VV|2|72:27|2-1|3|1|2|72:42 set|N|
|KV Mechelen|1|44:41|0-2|3|1|2|—|N|
|Royale Union Saint-Gilloise|1|22:38|0-0|3|1|3|31:36 set; 34:07 set|N|
|KV Mechelen|2|54:55|0-2|2|1|1|—|N|
|Royale Union Saint-Gilloise|2|55:19|0-2|2|1|2|72:49 penalty; 85:09 corner|N|
|RSC Anderlecht|1|07:11|0-0|2|1|1|—|N|
|RC Sporting Charleroi|1|13:22|0-0|7|1|3|—|N|
|1. FSV Mainz 05|1|15:14|1-1|3|1|3|—|N|
|SC Freiburg|1|18:03|1-1|4|1|4|34:06 direct|Y|
|1. FSV Mainz 05|2|79:26|1-3|5|1|3|—|N|
|SC Freiburg|2|63:24|1-2|5|1|1|78:14 unknown; 85:08 direct|Y|
|SV Werder Bremen|2|62:32|0-2|5|1|4|—|N|
|Bayer 04 Leverkusen|2|48:35|0-1|2|1|2|50:42 unknown; 87:34 corner|N|
|TSG Hoffenheim|2|50:20|1-1|2|1|2|64:26 combination; 84:51 fast|Y|
|FC Bayern München|2|49:47|1-1|2|1|1|—|N|
|Lincoln City|1|17:35|1-1|5|1|2|36:14 unknown|N|
|Norwich City|1|18:34|1-1|3|1|5|—|N|
|Norwich City|2|59:40|2-1|3|1|2|63:53 fast|Y|
|FC Rapid București|2|51:48|0-2|2|1|0|57:28 direct; 59:51 set|Y|
|FC Voluntari|1|41:49|0-0|4|1|4|—|N|
|FC Dinamo București|1|03:09|0-0|2|1|0|—|N|
|FC Voluntari|2|59:25|0-1|4|1|4|—|N|
|FC Dinamo București|2|49:26|0-1|2|1|1|89:18 fast|Y|
|Córdoba|1|45:10|1-0|3|1|1|—|N|
|Eibar|1|08:28|0-0|3|1|1|—|N|
|Sporting Gijón|1|28:16|0-0|2|1|4|—|N|
|Granada|1|01:29|0-0|2|1|0|—|N|
|Girona FC|1|11:43|0-0|4|1|1|—|N|
|Granada|2|56:38|0-0|3|1|4|—|N|
|Girona FC|2|51:11|0-0|3|1|0|—|N|
|Mallorca|1|32:38|1-0|4|1|3|—|N|
|Burgos Club de Fútbol|1|11:05|0-0|2|1|4|—|N|
|Real Valladolid|1|07:26|0-0|5|1|0|21:33 set; 41:45 set_candidate|N|
|Casa Pia|1|07:50|0-0|3|1|3|—|N|
|CD Nacional|1|08:17|0-0|4|1|3|44:57 unknown|N|
|Casa Pia|2|51:12|0-1|2|1|2|—|N|
|CD Nacional|2|54:00|0-1|3|1|3|—|N|
|FC Porto|1|09:36|0-0|4|1|1|38:19 fast|Y|
|CF Estrela Amadora|1|12:41|0-0|3|1|4|29:23 combination|N|
|FC Porto|2|51:25|2-1|3|1|2|84:52 direct|Y|
|CF Estrela Amadora|2|93:04|3-2|2|1|1|—|N|
|Moreirense|1|13:33|1-1|3|1|1|46:38 corner|N|
|FC Alverca|1|06:14|0-0|2|1|3|—|N|
|Atlético Madrid|1|14:16|0-0|2|1|2|17:35 unknown; 33:36 unknown|N|
|Valencia|1|23:06|1-0|3|1|4|28:27 counter; 43:09 unknown|Y|
|Atlético Madrid|2|54:58|2-2|5|1|2|—|N|
|Deportivo de A Coruña|1|08:27|0-0|2|1|5|18:10 individual|N|
|Athletic Club|1|13:21|0-0|6|1|3|—|N|
|Deportivo de A Coruña|2|56:20|1-0|2|2|4|—|N|
|Athletic Club|2|52:35|1-0|3|1|0|84:47 unknown|N|
|Real Madrid|1|06:46|0-0|2|1|1|22:31 penalty|N|
|Osasuna|1|12:12|0-0|2|1|2|—|N|
|Real Madrid|2|50:03|1-0|2|1|1|50:36 set; 68:09 set_candidate; 76:44 unknown; 86:24 unknown|N|
|Osasuna|2|52:42|2-0|2|1|3|—|N|
|Real Sociedad|1|10:23|0-0|3|1|3|35:49 set|N|
|Getafe|1|14:11|0-0|3|1|4|—|N|
|Göztepe|1|04:48|0-0|2|1|1|23:16 unknown|N|
|Konyaspor|1|34:44|1-0|3|1|2|—|N|
|Kocaelispor|1|44:09|2-1|3|1|2|—|N|
|Gençlerbirliği|1|12:12|1-0|2|1|2|30:01 penalty|N|
|Kocaelispor|2|62:42|2-1|4|1|3|—|N|
|Gençlerbirliği|2|55:17|2-1|5|1|2|—|N|
|Çaykur Rizespor|1|13:11|0-0|2|2|2|29:22 corner|N|
|Başakşehir FK|1|23:20|0-0|6|1|4|—|N|
|Çaykur Rizespor|2|55:35|1-0|2|2|6|59:10 fast|Y|
|Başakşehir FK|2|65:50|2-0|4|1|3|—|N|
|AEK Athens|1|05:23|0-0|2|1|0|17:04 set; 40:06 fast|Y|
|NPS Volos|1|39:41|1-0|2|1|3|—|N|
|APS Atromitos Athinon|1|12:00|0-0|2|1|3|13:23 corner|N|
|Olympiacos FC|1|04:30|0-0|3|1|0|19:38 direct|Y|
|APS Atromitos Athinon|2|52:27|1-1|2|1|1|—|N|
|Olympiacos FC|2|56:22|1-1|3|1|1|64:49 unknown|N|
|Panathinaikos FC|1|10:14|1-1|2|1|1|—|N|
|FC Lugano|1|04:37|0-0|2|1|3|—|N|
|FC Thun|1|10:07|0-0|5|1|4|—|N|
|FC Luzern|1|04:38|0-0|2|1|2|07:34 penalty|N|
|FC Luzern|2|46:07|1-0|2|1|0|46:09 combination; 48:28 set_candidate; 70:29 fast|Y|
|Servette FC|2|53:05|3-0|2|1|6|83:45 press_candidate; 87:28 counter|Y|
|Basel|1|09:51|1-0|6|1|6|31:05 set|N|
|FC Sion|2|65:13|2-1|2|1|3|90:36 direct|Y|
|Basel|2|49:34|2-1|2|1|1|89:21 set|N|
|SpVgg Greuther Fürth|1|14:15|0-1|4|1|5|—|N|
|VfL Wolfsburg|1|04:45|0-1|3|1|1|—|N|
|SpVgg Greuther Fürth|2|71:11|0-2|4|1|3|—|N|
|VfL Wolfsburg|2|60:35|0-1|4|1|4|64:47 press_candidate|N|
|VfL Bochum 1848|2|78:01|3-2|2|1|5|81:27 unknown|N|
|1. FC Heidenheim|2|59:10|2-1|5|1|2|69:07 fast|Y|
|VfL Osnabrück|1|14:39|0-0|3|1|3|—|N|
|FC St. Pauli|1|02:06|0-0|3|1|0|—|N|
|VfL Osnabrück|2|48:10|0-0|2|1|1|—|N|
|FC St. Pauli|2|78:50|0-0|2|1|2|—|N|
|SK Sturm Graz|1|06:24|1-1|2|1|1|—|N|
|Grazer AK 1902|2|63:05|1-2|4|1|4|—|N|
|SK Sturm Graz|2|48:30|1-1|3|1|1|56:57 unknown; 67:17 unknown|N|
|Red Bull Salzburg|1|01:35|0-0|2|1|0|42:18 corner|N|
|Wolfsberger AC|1|27:40|0-2|2|1|3|—|N|
|Red Bull Salzburg|2|53:28|1-2|5|1|2|64:29 corner|N|
|Wolfsberger AC|2|53:03|1-2|2|1|4|—|N|
|LASK|2|48:41|0-0|2|1|0|65:19 combination; 70:29 unknown; 89:07 corner; 94:05 fast|Y|
|FK Austria Wien|2|87:27|2-1|2|1|2|—|N|
|1. FC Slovácko|1|06:46|0-0|2|1|0|18:48 set; 33:22 unknown|N|
|1. FC Slovácko|2|52:05|1-2|5|1|0|—|N|
|FC Slovan Liberec|1|06:05|0-0|3|1|0|47:24 corner|N|
|FC Slovan Liberec|2|46:48|2-1|2|2|0|—|N|
|Cremonese|1|35:06|1-0|3|1|4|—|N|
|Carrarese|1|14:08|0-0|3|1|2|—|N|
|Modena|1|06:08|0-0|2|1|1|24:44 fast|Y|
|Catanzaro|1|13:13|0-0|2|1|6|—|N|
|Modena|2|52:38|1-0|2|1|4|—|N|
|Catanzaro|2|80:27|1-0|4|1|0|—|N|
|Südtirol|1|08:33|0-0|2|1|2|08:54 unknown|N|
|Hellas Verona|1|08:21|0-0|2|1|1|—|N|
|Südtirol|2|48:12|1-0|2|1|2|—|N|
|Hellas Verona|2|51:59|1-0|3|1|3|—|N|
|Virtus Entella|1|20:00|0-0|2|1|4|—|N|
|Arezzo|1|42:08|0-0|6|1|4|—|N|
|Virtus Entella|2|51:32|0-0|3|1|3|—|N|
|Arezzo|2|50:07|0-0|3|1|2|79:01 unknown|N|
|Boluspor|2|54:57|1-2|3|1|3|—|N|
|İstanbulspor|2|55:50|1-1|3|1|3|72:53 unknown|N|
|Sarıyer|1|27:15|0-1|3|1|6|—|N|
|Bursaspor|1|08:01|0-0|5|1|3|19:15 fast; 27:40 unknown|Y|
|Ümraniyespor|2|61:01|1-0|4|1|3|93:33 combination|N|
|Batman Petrolspor|2|51:37|0-0|2|1|4|—|N|
|Dukla Banská Bystrica|1|35:09|0-2|3|1|2|—|N|
|FC Košice|1|05:03|0-0|2|1|2|22:47 corner; 27:21 set; 46:59 combination|N|
|ŠK Slovan Bratislava|2|50:21|1-0|2|1|2|50:30 set_candidate; 83:24 direct|Y|
|DAC 1904|2|80:16|2-0|3|1|4|—|N|
|Rosario Central|1|14:27|0-0|4|1|3|—|N|
|River Plate|1|11:56|0-0|2|1|2|—|N|

## 15_main all first triggers (194)
|Team|Half|Trigger|Score H-A|Rapid|CSA|Opp rapid|Subsequent goals (time/type)|Mechanism hit|
|---|---:|---|---|---:|---:|---:|---|---|
|Arsenal|1|27:05|1-0|3|1|2|—|N|
|Bournemouth|1|05:44|0-0|2|1|0|31:15 free_kick|N|
|Brighton & Hove Albion|1|03:28|0-0|2|1|1|17:18 set|N|
|Everton|1|28:08|1-0|3|1|3|—|N|
|Coventry City|2|54:19|0-3|3|1|2|—|N|
|Aston Villa|2|52:34|0-3|2|1|2|77:36 fast; 79:50 unknown; 88:06 direct_candidate|Y|
|Crystal Palace|1|14:31|0-0|3|1|4|34:36 combination|N|
|Manchester United|1|03:13|0-0|2|1|1|—|N|
|Crystal Palace|2|58:00|1-0|2|1|6|58:03 unknown|N|
|Manchester United|2|49:42|1-0|3|1|0|80:02 combination|N|
|Sunderland|1|37:00|1-0|5|1|0|—|N|
|Nottingham Forest|1|16:16|1-0|5|1|3|46:32 fast|Y|
|Inter|1|21:32|1-1|2|1|3|—|N|
|Torino|1|35:11|1-2|2|1|4|—|N|
|Inter|2|47:29|1-2|2|1|1|49:36 unknown; 88:06 set|N|
|Parma|1|05:17|0-0|2|2|2|37:19 direct|Y|
|SSC Napoli|1|13:47|0-0|8|1|4|—|N|
|AC Milan|1|11:12|0-0|3|1|5|—|N|
|SSC Napoli|2|59:31|1-1|3|1|4|—|N|
|AC Milan|2|64:26|1-1|4|1|1|—|N|
|Lorient|1|13:58|0-0|6|1|6|—|N|
|LOSC Lille|1|06:51|0-0|3|1|2|—|N|
|Lorient|2|70:02|0-0|5|1|5|83:29 set; 89:22 penalty|N|
|LOSC Lille|2|49:24|0-0|2|1|0|—|N|
|Olympique Lyonnais|1|07:13|0-0|3|1|0|26:42 corner|N|
|Olympique Lyonnais|2|51:25|1-2|2|1|1|—|N|
|Olympique de Marseille|2|54:40|1-2|2|1|2|—|N|
|Stade Rennais|1|16:44|0-0|7|1|3|24:26 set; 47:19 set|N|
|AS Monaco|1|07:17|0-0|2|1|2|28:20 fast|Y|
|Stade Rennais|2|60:34|2-1|6|1|3|72:32 direct; 77:05 corner|Y|
|AS Monaco|2|48:54|2-1|2|1|2|66:39 unknown|N|
|AFC Ajax|1|05:55|0-0|2|1|1|13:26 direct|Y|
|AFC Ajax|2|49:31|1-1|2|1|2|78:35 direct|Y|
|SC Cambuur|2|47:44|1-1|2|1|0|—|N|
|AZ Alkmaar|1|05:48|0-0|2|1|4|—|N|
|NEC Nijmegen|1|02:16|0-0|2|1|0|25:55 corner|N|
|AZ Alkmaar|2|48:45|0-1|3|1|2|—|N|
|NEC Nijmegen|2|48:05|0-1|2|2|2|—|N|
|FC Groningen|1|17:21|1-0|4|1|3|24:39 fast; 30:48 direct|Y|
|Feyenoord|1|05:35|1-0|2|1|1|39:37 fast; 46:12 corner|Y|
|FC Groningen|2|68:53|4-3|4|1|4|83:48 individual; 86:03 counter|Y|
|Feyenoord|2|45:50|3-2|2|1|0|46:46 unknown; 89:10 fast; 93:48 unknown|Y|
|PSV Eindhoven|1|14:46|0-0|8|1|3|25:36 set; 28:43 unknown|N|
|SC Telstar|1|38:22|2-0|4|1|7|—|N|
|PSV Eindhoven|2|53:10|2-0|3|1|2|81:09 combination; 92:57 penalty|N|
|SC Telstar|2|84:55|3-0|5|1|2|89:15 unknown|N|
|Willem II Tilburg|1|12:22|0-0|4|1|4|—|N|
|ADO Den Haag|1|02:14|0-0|2|1|0|—|N|
|Willem II Tilburg|2|50:53|0-0|3|1|2|—|N|
|ADO Den Haag|2|51:43|0-0|3|1|3|—|N|
|Heart of Midlothian|1|06:26|0-0|3|1|1|18:35 unknown; 42:39 corner|N|
|Motherwell|1|35:24|1-0|6|1|5|—|N|
|Heart of Midlothian|2|63:56|2-0|4|1|4|71:29 unknown|N|
|Motherwell|2|47:38|2-0|3|1|0|—|N|
|Wisła Kraków|1|22:01|1-0|5|1|0|—|N|
|Wisła Kraków|2|51:09|2-0|2|1|1|77:53 corner; 85:44 unknown; 89:45 penalty|N|
|Jagiellonia Białystok|1|12:15|1-0|6|1|0|26:48 unknown|N|
|Club Brugge KV|1|08:03|0-0|2|1|3|25:33 unknown; 34:02 set|N|
|KVC Westerlo|1|01:45|0-0|2|1|0|—|N|
|Club Brugge KV|2|51:13|2-0|3|1|1|—|N|
|KVC Westerlo|2|54:45|2-0|4|1|4|54:50 counter|Y|
|KAA Gent|1|10:56|0-0|5|1|4|—|N|
|Sint-Truidense VV|1|19:22|0-0|4|1|6|27:10 own_goal|N|
|KAA Gent|2|48:53|0-1|2|1|2|52:09 unknown; 58:12 unknown|N|
|Sint-Truidense VV|2|72:27|2-1|4|1|3|72:42 set|N|
|KV Mechelen|1|44:41|0-2|4|1|3|—|N|
|Royale Union Saint-Gilloise|1|22:38|0-0|5|1|4|31:36 set; 34:07 set|N|
|KV Mechelen|2|54:55|0-2|2|1|1|—|N|
|Royale Union Saint-Gilloise|2|55:19|0-2|2|1|2|72:49 penalty; 85:09 corner|N|
|RSC Anderlecht|1|07:11|0-0|2|1|1|—|N|
|RC Sporting Charleroi|1|13:22|0-0|7|1|3|—|N|
|1. FSV Mainz 05|1|15:14|1-1|3|1|5|—|N|
|SC Freiburg|1|18:03|1-1|5|1|4|34:06 direct|Y|
|1. FSV Mainz 05|2|79:26|1-3|6|1|3|—|N|
|SC Freiburg|2|63:24|1-2|7|1|5|78:14 unknown; 85:08 direct|Y|
|SV Werder Bremen|2|62:32|0-2|6|1|6|—|N|
|Bayer 04 Leverkusen|2|48:35|0-1|2|1|2|50:42 unknown; 87:34 corner|N|
|TSG Hoffenheim|2|50:20|1-1|2|1|2|64:26 combination; 84:51 fast|Y|
|FC Bayern München|2|49:47|1-1|2|1|1|—|N|
|Lincoln City|1|17:35|1-1|7|1|5|36:14 unknown|N|
|Norwich City|1|18:34|1-1|5|1|6|—|N|
|Norwich City|2|59:40|2-1|4|1|2|63:53 fast|Y|
|FC Rapid București|2|51:48|0-2|2|1|0|57:28 direct; 59:51 set|Y|
|FC Voluntari|1|41:49|0-0|4|1|6|—|N|
|FC Dinamo București|1|03:09|0-0|2|1|0|—|N|
|FC Voluntari|2|59:25|0-1|5|1|5|—|N|
|FC Dinamo București|2|49:26|0-1|2|1|1|89:18 fast|Y|
|Córdoba|1|45:10|1-0|3|1|1|—|N|
|Eibar|1|08:28|0-0|3|1|1|—|N|
|Sporting Gijón|1|28:16|0-0|3|1|6|—|N|
|Granada|1|01:29|0-0|2|1|0|—|N|
|Girona FC|1|11:43|0-0|5|1|3|—|N|
|Granada|2|56:38|0-0|3|1|5|—|N|
|Girona FC|2|51:11|0-0|3|1|0|—|N|
|Mallorca|1|32:38|1-0|5|1|3|—|N|
|Burgos Club de Fútbol|1|11:05|0-0|2|1|5|—|N|
|Real Valladolid|1|07:26|0-0|5|1|0|21:33 set; 41:45 set_candidate|N|
|Casa Pia|1|07:50|0-0|3|1|3|—|N|
|CD Nacional|1|08:17|0-0|4|1|3|44:57 unknown|N|
|Casa Pia|2|51:12|0-1|2|1|2|—|N|
|CD Nacional|2|54:00|0-1|3|1|3|—|N|
|FC Porto|1|09:36|0-0|4|1|1|38:19 fast|Y|
|CF Estrela Amadora|1|12:41|0-0|4|1|5|29:23 combination|N|
|FC Porto|2|51:25|2-1|3|1|2|84:52 direct|Y|
|CF Estrela Amadora|2|93:04|3-2|3|1|1|—|N|
|Moreirense|1|13:33|1-1|3|1|2|46:38 corner|N|
|FC Alverca|1|06:14|0-0|2|1|3|—|N|
|Atlético Madrid|1|14:16|0-0|2|1|3|17:35 unknown; 33:36 unknown|N|
|Valencia|1|23:06|1-0|4|1|5|28:27 counter; 43:09 unknown|Y|
|Atlético Madrid|2|54:58|2-2|5|1|2|—|N|
|Deportivo de A Coruña|1|08:27|0-0|2|1|5|18:10 individual|N|
|Athletic Club|1|13:21|0-0|8|1|3|—|N|
|Deportivo de A Coruña|2|56:20|1-0|2|2|5|—|N|
|Athletic Club|2|52:35|1-0|3|1|0|84:47 unknown|N|
|Real Madrid|1|06:46|0-0|2|1|1|22:31 penalty|N|
|Osasuna|1|12:12|0-0|2|1|3|—|N|
|Real Madrid|2|50:03|1-0|2|1|1|50:36 set; 68:09 set_candidate; 76:44 unknown; 86:24 unknown|N|
|Osasuna|2|52:42|2-0|2|1|3|—|N|
|Real Sociedad|1|10:23|0-0|3|1|3|35:49 set|N|
|Getafe|1|14:11|0-0|4|1|5|—|N|
|Göztepe|1|04:48|0-0|2|1|1|23:16 unknown|N|
|Konyaspor|1|34:44|1-0|4|1|3|—|N|
|Kocaelispor|1|44:09|2-1|4|1|2|—|N|
|Gençlerbirliği|1|12:12|1-0|3|1|2|30:01 penalty|N|
|Kocaelispor|2|62:42|2-1|5|1|5|—|N|
|Gençlerbirliği|2|55:17|2-1|5|1|2|—|N|
|Çaykur Rizespor|1|13:11|0-0|2|2|4|29:22 corner|N|
|Başakşehir FK|1|23:20|0-0|8|1|5|—|N|
|Çaykur Rizespor|2|55:35|1-0|2|2|6|59:10 fast|Y|
|Başakşehir FK|2|65:50|2-0|7|1|4|—|N|
|AEK Athens|1|05:23|0-0|2|1|0|17:04 set; 40:06 fast|Y|
|NPS Volos|1|39:41|1-0|2|1|4|—|N|
|APS Atromitos Athinon|1|12:00|0-0|2|1|4|13:23 corner|N|
|Olympiacos FC|1|04:30|0-0|3|1|0|19:38 direct|Y|
|APS Atromitos Athinon|2|52:27|1-1|2|1|1|—|N|
|Olympiacos FC|2|56:22|1-1|3|1|2|64:49 unknown|N|
|Panathinaikos FC|1|10:14|1-1|2|1|1|—|N|
|FC Lugano|1|04:37|0-0|2|1|3|—|N|
|FC Thun|1|10:07|0-0|5|1|4|—|N|
|FC Luzern|1|04:38|0-0|2|1|2|07:34 penalty|N|
|FC Luzern|2|46:07|1-0|2|1|0|46:09 combination; 48:28 set_candidate; 70:29 fast|Y|
|Servette FC|2|53:05|3-0|2|1|6|83:45 press_candidate; 87:28 counter|Y|
|Basel|1|09:51|1-0|6|1|6|31:05 set|N|
|FC Sion|2|65:13|2-1|3|1|4|90:36 direct|Y|
|Basel|2|49:34|2-1|2|1|1|89:21 set|N|
|SpVgg Greuther Fürth|1|14:15|0-1|5|1|7|—|N|
|VfL Wolfsburg|1|04:45|0-1|3|1|1|—|N|
|SpVgg Greuther Fürth|2|71:11|0-2|4|1|5|—|N|
|VfL Wolfsburg|2|60:35|0-1|4|1|6|64:47 press_candidate|N|
|VfL Bochum 1848|2|73:37|3-2|2|1|6|81:27 unknown|N|
|1. FC Heidenheim|2|59:10|2-1|8|1|2|69:07 fast|Y|
|VfL Osnabrück|1|14:39|0-0|3|1|6|—|N|
|FC St. Pauli|1|02:06|0-0|3|1|0|—|N|
|VfL Osnabrück|2|48:10|0-0|2|1|1|—|N|
|FC St. Pauli|2|73:46|0-0|3|1|7|—|N|
|SK Sturm Graz|1|06:24|1-1|2|1|1|—|N|
|Grazer AK 1902|2|63:05|1-2|5|1|6|—|N|
|SK Sturm Graz|2|48:30|1-1|3|1|1|56:57 unknown; 67:17 unknown|N|
|Red Bull Salzburg|1|01:35|0-0|2|1|0|42:18 corner|N|
|Wolfsberger AC|1|27:40|0-2|2|1|6|—|N|
|Red Bull Salzburg|2|53:28|1-2|5|1|2|64:29 corner|N|
|Wolfsberger AC|2|53:03|1-2|2|1|4|—|N|
|LASK|2|48:41|0-0|2|1|0|65:19 combination; 70:29 unknown; 89:07 corner; 94:05 fast|Y|
|FK Austria Wien|2|87:27|2-1|2|1|4|—|N|
|1. FC Slovácko|1|06:46|0-0|2|1|0|18:48 set; 33:22 unknown|N|
|1. FC Slovácko|2|52:05|1-2|5|1|0|—|N|
|FC Slovan Liberec|1|06:05|0-0|3|1|0|47:24 corner|N|
|FC Slovan Liberec|2|46:48|2-1|2|2|0|—|N|
|Cremonese|1|35:06|1-0|5|1|6|—|N|
|Carrarese|1|14:08|0-0|5|1|2|—|N|
|Modena|1|06:08|0-0|2|1|1|24:44 fast|Y|
|Catanzaro|1|13:13|0-0|3|1|6|—|N|
|Modena|2|52:38|1-0|2|1|4|—|N|
|Catanzaro|2|80:27|1-0|8|1|0|—|N|
|Südtirol|1|08:33|0-0|2|1|2|08:54 unknown|N|
|Hellas Verona|1|08:21|0-0|2|1|1|—|N|
|Südtirol|2|48:12|1-0|2|1|2|—|N|
|Hellas Verona|2|51:59|1-0|3|1|3|—|N|
|Virtus Entella|1|20:00|0-0|5|1|4|—|N|
|Arezzo|1|42:08|0-0|6|1|6|—|N|
|Virtus Entella|2|51:32|0-0|3|1|3|—|N|
|Arezzo|2|50:07|0-0|3|1|2|79:01 unknown|N|
|Boluspor|2|54:57|1-2|3|1|3|—|N|
|İstanbulspor|2|55:50|1-1|4|1|3|72:53 unknown|N|
|Sarıyer|1|27:15|0-1|3|1|9|—|N|
|Bursaspor|1|08:01|0-0|5|1|3|19:15 fast; 27:40 unknown|Y|
|Ümraniyespor|2|61:01|1-0|8|1|4|93:33 combination|N|
|Batman Petrolspor|2|51:37|0-0|2|1|4|—|N|
|Dukla Banská Bystrica|1|35:09|0-2|3|1|4|—|N|
|FC Košice|1|05:03|0-0|2|1|2|22:47 corner; 27:21 set; 46:59 combination|N|
|ŠK Slovan Bratislava|2|50:21|1-0|2|1|2|50:30 set_candidate; 83:24 direct|Y|
|DAC 1904|2|80:16|2-0|4|1|8|—|N|
|Rosario Central|1|14:27|0-0|5|1|3|—|N|
|River Plate|1|11:56|0-0|2|1|3|—|N|