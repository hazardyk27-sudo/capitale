# Dec13 replay — possession <=40%
Same prior 2 independent rapid runs, <20s, >=35m longitudinal, >=1 box contact, v3 split, path bad<=2, no goals/restarts as feature endpoints, entire segment in lookback. 74 fixtures with actions,69 valid,108 halves; 28 coverage exclusions,12 incomplete score accounting. First trigger per team/half per 10/15min window, plus separate cooldown counts. Possession interpreted as current half to trigger. First half last numeric BSD event stats clock<=trigger and age<=90s, received_at<=action provider ts+1s. BSD possession cumulative across halves, not reset; second half estimate based on positive clock gaps<=8s between adjacent same-side controlled actions within V3 runs, valid coords/IDs, no restart as ending action, non-goal start; only completed intervals at trigger, require >=120 observed seconds and >=40% elapsed clock accounted. No extrapolation. Proxy compared with first-half BSD at 456 5min checkpoints: mean absolute error7.45 percentage points, 64 threshold disagreements (14.0%); second-half values provisional, cannot claim exact <=40%. Possession and feature decisions retrospective and V3 split support lookahead; no prospective validation. 
10m first65 any20 target7 any10=9 target10=4 target90–600=2 BSD35 proxy30. 15m first68 any21 target7 any10=10 target10=4 target90–600=2 BSD36 proxy32. Cooldown10m90 any25 target10, any10=12 target10=6 target90–600=4;15m87 any23 target8 any10=10 target10=4 target90–600=2. Goal labels target fast/counter/direct; other/unknown not target success. Success same half; near-instant separate. No production changes.

## 10m all first triggers
|Match|Team|Half|Trigger|Poss%|Source|Rapid|CSA|Opp rapid|Goals|Target|
|---|---|---:|---|---:|---|---:|---:|---:|---|---|
|Brighton & Hove Albion – Everton|Everton|1|28:08|40|BSD|3|1|1|—|N|
|Crystal Palace – Manchester United|Crystal Palace|2|58:00|25|proxy|2|1|4|58:03 unknown (3s)|N|
|Sunderland – Nottingham Forest|Sunderland|1|37:00|35|BSD|4|1|0|—|N|
|SSC Napoli – AC Milan|AC Milan|1|11:12|28|BSD|3|1|4|—|N|
|Lorient – LOSC Lille|Lorient|1|16:16|37|BSD|5|1|5|—|N|
|Lorient – LOSC Lille|LOSC Lille|2|60:02|39.4|proxy|3|1|2|—|N|
|Olympique Lyonnais – Olympique de Marseille|Olympique de Marseille|2|91:49|39.8|proxy|2|1|6|—|N|
|Stade Rennais – AS Monaco|AS Monaco|2|54:35|39.4|proxy|2|1|4|66:39 unknown (724s)|N|
|AFC Ajax – SC Cambuur|AFC Ajax|2|49:48|30.8|proxy|2|1|2|78:35 direct (1727s)|Y|
|AZ Alkmaar – NEC Nijmegen|NEC Nijmegen|2|50:11|21|proxy|2|2|4|—|N|
|FC Groningen – Feyenoord|FC Groningen|1|17:21|38|BSD|4|1|2|24:39 fast (438s); 30:48 direct (807s)|Y|
|FC Groningen – Feyenoord|FC Groningen|2|68:53|35.5|proxy|4|1|2|83:48 individual (895s); 86:03 counter (1030s)|Y|
|PSV Eindhoven – SC Telstar|SC Telstar|1|38:22|21|BSD|3|1|3|—|N|
|PSV Eindhoven – SC Telstar|SC Telstar|2|84:55|24.8|proxy|4|1|0|89:15 unknown (260s)|N|
|Willem II Tilburg – ADO Den Haag|ADO Den Haag|1|40:44|40|BSD|2|1|3|—|N|
|Willem II Tilburg – ADO Den Haag|ADO Den Haag|2|51:43|39.7|proxy|3|1|3|—|N|
|Heart of Midlothian – Motherwell|Heart of Midlothian|1|06:42|25|BSD|3|1|1|18:35 unknown (713s); 42:39 corner (2157s)|N|
|MKS Korona Kielce – Jagiellonia Białystok|Jagiellonia Białystok|1|13:07|39|BSD|5|1|0|26:48 unknown (821s)|N|
|Club Brugge KV – KVC Westerlo|KVC Westerlo|1|07:02|39|BSD|3|1|1|—|N|
|Club Brugge KV – KVC Westerlo|KVC Westerlo|2|54:45|31.3|proxy|4|1|4|54:50 counter (5s)|Y|
|KAA Gent – Sint-Truidense VV|KAA Gent|1|35:51|40|BSD|4|1|4|—|N|
|KV Mechelen – Royale Union Saint-Gilloise|KV Mechelen|1|44:41|39|BSD|3|1|2|—|N|
|KV Mechelen – Royale Union Saint-Gilloise|KV Mechelen|2|54:55|34.6|proxy|2|1|1|—|N|
|RSC Anderlecht – RC Sporting Charleroi|RSC Anderlecht|1|07:11|29|BSD|2|1|1|—|N|
|1. FSV Mainz 05 – SC Freiburg|1. FSV Mainz 05|1|15:14|33|BSD|3|1|3|—|N|
|SV Werder Bremen – Bayer 04 Leverkusen|SV Werder Bremen|2|91:17|36.6|proxy|2|1|3|—|N|
|TSG Hoffenheim – FC Bayern München|TSG Hoffenheim|2|84:27|40|proxy|4|2|5|84:51 fast (24s)|Y|
|TSG Hoffenheim – FC Bayern München|FC Bayern München|2|49:47|31.5|proxy|2|1|1|—|N|
|FC Voluntari – FC Dinamo București|FC Voluntari|1|41:49|38|BSD|4|1|4|—|N|
|FC Voluntari – FC Dinamo București|FC Voluntari|2|59:25|33.2|proxy|4|1|4|—|N|
|Granada – Girona FC|Girona FC|1|11:43|31|BSD|4|1|1|—|N|
|Granada – Girona FC|Granada|2|57:54|38.3|proxy|3|1|5|—|N|
|Mallorca – Burgos Club de Fútbol|Burgos Club de Fútbol|1|11:05|26|BSD|2|1|4|—|N|
|Casa Pia – CD Nacional|CD Nacional|1|08:17|32|BSD|4|1|3|44:57 unknown (2200s)|N|
|Casa Pia – CD Nacional|CD Nacional|2|65:45|38.4|proxy|3|2|4|—|N|
|FC Porto – CF Estrela Amadora|CF Estrela Amadora|1|12:41|26|BSD|3|1|4|29:23 combination (1002s)|N|
|Moreirense – Famalicão|Moreirense|1|13:33|24|BSD|3|1|1|46:38 corner (1985s)|N|
|Deportivo de A Coruña – Athletic Club|Deportivo de A Coruña|2|56:20|30.9|proxy|2|2|4|—|N|
|Real Madrid – Osasuna|Osasuna|1|12:12|20|BSD|2|1|2|—|N|
|Real Madrid – Osasuna|Osasuna|2|52:42|27.9|proxy|2|1|3|—|N|
|Real Sociedad – Getafe|Getafe|1|14:11|20|BSD|3|1|4|—|N|
|Kocaelispor – Gençlerbirliği|Kocaelispor|2|62:42|39.7|proxy|4|1|3|—|N|
|Çaykur Rizespor – Başakşehir FK|Çaykur Rizespor|2|66:37|37.2|proxy|3|1|4|—|N|
|AEK Athens – NPS Volos|NPS Volos|1|39:41|36|BSD|2|1|3|—|N|
|APS Atromitos Athinon – Olympiacos FC|APS Atromitos Athinon|1|12:00|22|BSD|2|1|3|13:23 corner (83s)|N|
|FC Lugano – FC Thun|FC Lugano|1|04:37|30|BSD|2|1|3|—|N|
|FC Luzern – Servette FC|FC Luzern|1|04:38|10|BSD|2|1|2|07:34 penalty (176s)|N|
|FC Luzern – Servette FC|FC Luzern|2|63:05|29.3|proxy|2|1|7|70:29 fast (444s)|Y|
|FC Sion – Basel|FC Sion|2|65:44|40|proxy|2|1|3|90:36 direct (1492s)|Y|
|SpVgg Greuther Fürth – VfL Wolfsburg|VfL Wolfsburg|1|04:45|30|BSD|3|1|1|—|N|
|SpVgg Greuther Fürth – VfL Wolfsburg|VfL Wolfsburg|2|60:35|28.1|proxy|4|1|4|64:47 press_candidate (252s)|N|
|VfL Osnabrück – FC St. Pauli|VfL Osnabrück|1|31:50|40|BSD|2|2|3|—|N|
|VfL Osnabrück – FC St. Pauli|FC St. Pauli|2|78:50|21|proxy|2|1|2|—|N|
|Red Bull Salzburg – Wolfsberger AC|Wolfsberger AC|1|27:40|12|BSD|2|1|3|—|N|
|Red Bull Salzburg – Wolfsberger AC|Wolfsberger AC|2|53:03|25.6|proxy|2|1|4|—|N|
|SK Sigma Olomouc – 1. FC Slovácko|1. FC Slovácko|1|08:22|38|BSD|2|2|0|18:48 set (626s); 33:22 unknown (1500s)|N|
|SK Slavia Praha – FC Slovan Liberec|FC Slovan Liberec|1|25:32|35|BSD|3|1|0|47:24 corner (1312s)|N|
|Cremonese – Carrarese|Cremonese|1|35:06|34|BSD|3|1|4|—|N|
|Modena – Catanzaro|Catanzaro|1|13:13|36|BSD|2|1|6|—|N|
|Modena – Catanzaro|Modena|2|52:38|38.2|proxy|2|1|4|—|N|
|Südtirol – Hellas Verona|Südtirol|2|56:32|39.7|proxy|2|1|5|—|N|
|Boluspor – İstanbulspor|Boluspor|2|54:57|15.7|proxy|3|1|3|—|N|
|Sarıyer – Bursaspor|Sarıyer|1|27:15|26|BSD|3|1|6|—|N|
|Ümraniyespor – Batman Petrolspor|Batman Petrolspor|2|51:37|15.3|proxy|2|1|4|—|N|
|Dukla Banská Bystrica – FC Košice|Dukla Banská Bystrica|1|35:09|37|BSD|3|1|2|—|N|

## 15m all first triggers
|Match|Team|Half|Trigger|Poss%|Source|Rapid|CSA|Opp rapid|Goals|Target|
|---|---|---:|---|---:|---|---:|---:|---:|---|---|
|Brighton & Hove Albion – Everton|Everton|1|28:08|40|BSD|3|1|3|—|N|
|Crystal Palace – Manchester United|Crystal Palace|2|58:00|25|proxy|2|1|6|58:03 unknown (3s)|N|
|Sunderland – Nottingham Forest|Sunderland|1|37:00|35|BSD|5|1|0|—|N|
|SSC Napoli – AC Milan|AC Milan|1|11:12|28|BSD|3|1|5|—|N|
|Lorient – LOSC Lille|Lorient|1|16:16|37|BSD|7|1|6|—|N|
|Lorient – LOSC Lille|LOSC Lille|2|60:02|39.4|proxy|5|2|2|—|N|
|Olympique Lyonnais – Olympique de Marseille|Olympique Lyonnais|2|56:08|34.7|proxy|2|1|2|—|N|
|Olympique Lyonnais – Olympique de Marseille|Olympique de Marseille|2|91:49|39.8|proxy|3|2|8|—|N|
|Stade Rennais – AS Monaco|AS Monaco|2|54:35|39.4|proxy|2|1|4|66:39 unknown (724s)|N|
|AFC Ajax – SC Cambuur|AFC Ajax|2|49:48|30.8|proxy|2|1|2|78:35 direct (1727s)|Y|
|AZ Alkmaar – NEC Nijmegen|NEC Nijmegen|2|50:11|21|proxy|2|2|4|—|N|
|FC Groningen – Feyenoord|FC Groningen|1|17:21|38|BSD|4|1|3|24:39 fast (438s); 30:48 direct (807s)|Y|
|FC Groningen – Feyenoord|FC Groningen|2|68:53|35.5|proxy|4|1|4|83:48 individual (895s); 86:03 counter (1030s)|Y|
|PSV Eindhoven – SC Telstar|SC Telstar|1|38:22|21|BSD|4|1|7|—|N|
|PSV Eindhoven – SC Telstar|SC Telstar|2|84:55|24.8|proxy|5|1|2|89:15 unknown (260s)|N|
|Willem II Tilburg – ADO Den Haag|ADO Den Haag|1|37:46|39|BSD|3|2|7|—|N|
|Willem II Tilburg – ADO Den Haag|Willem II Tilburg|2|61:07|38.6|proxy|3|1|9|—|N|
|Willem II Tilburg – ADO Den Haag|ADO Den Haag|2|51:43|39.7|proxy|3|1|3|—|N|
|Heart of Midlothian – Motherwell|Heart of Midlothian|1|06:42|25|BSD|3|1|1|18:35 unknown (713s); 42:39 corner (2157s)|N|
|MKS Korona Kielce – Jagiellonia Białystok|Jagiellonia Białystok|1|13:07|39|BSD|6|1|0|26:48 unknown (821s)|N|
|Club Brugge KV – KVC Westerlo|KVC Westerlo|1|07:02|39|BSD|3|1|1|—|N|
|Club Brugge KV – KVC Westerlo|KVC Westerlo|2|54:45|31.3|proxy|4|1|4|54:50 counter (5s)|Y|
|KAA Gent – Sint-Truidense VV|KAA Gent|1|35:51|40|BSD|4|1|6|—|N|
|KV Mechelen – Royale Union Saint-Gilloise|KV Mechelen|1|44:41|39|BSD|4|1|3|—|N|
|KV Mechelen – Royale Union Saint-Gilloise|KV Mechelen|2|54:55|34.6|proxy|2|1|1|—|N|
|RSC Anderlecht – RC Sporting Charleroi|RSC Anderlecht|1|07:11|29|BSD|2|1|1|—|N|
|1. FSV Mainz 05 – SC Freiburg|1. FSV Mainz 05|1|15:14|33|BSD|3|1|5|—|N|
|SV Werder Bremen – Bayer 04 Leverkusen|SV Werder Bremen|2|84:13|39.8|proxy|2|2|5|—|N|
|TSG Hoffenheim – FC Bayern München|TSG Hoffenheim|2|84:27|40|proxy|5|2|6|84:51 fast (24s)|Y|
|TSG Hoffenheim – FC Bayern München|FC Bayern München|2|49:47|31.5|proxy|2|1|1|—|N|
|Lincoln City – Norwich City|Lincoln City|1|33:18|40|BSD|5|1|10|36:14 unknown (176s)|N|
|FC Voluntari – FC Dinamo București|FC Voluntari|1|41:49|38|BSD|4|1|6|—|N|
|FC Voluntari – FC Dinamo București|FC Voluntari|2|59:25|33.2|proxy|5|1|5|—|N|
|Granada – Girona FC|Girona FC|1|11:43|31|BSD|5|1|3|—|N|
|Granada – Girona FC|Granada|2|57:54|38.3|proxy|3|1|6|—|N|
|Mallorca – Burgos Club de Fútbol|Burgos Club de Fútbol|1|11:05|26|BSD|2|1|5|—|N|
|Casa Pia – CD Nacional|CD Nacional|1|08:17|32|BSD|4|1|3|44:57 unknown (2200s)|N|
|Casa Pia – CD Nacional|CD Nacional|2|65:45|38.4|proxy|4|3|6|—|N|
|FC Porto – CF Estrela Amadora|CF Estrela Amadora|1|12:41|26|BSD|4|1|5|29:23 combination (1002s)|N|
|Moreirense – Famalicão|Moreirense|1|13:33|24|BSD|3|1|2|46:38 corner (1985s)|N|
|Deportivo de A Coruña – Athletic Club|Deportivo de A Coruña|2|56:20|30.9|proxy|2|2|5|—|N|
|Real Madrid – Osasuna|Osasuna|1|12:12|20|BSD|2|1|3|—|N|
|Real Madrid – Osasuna|Osasuna|2|52:42|27.9|proxy|2|1|3|—|N|
|Real Sociedad – Getafe|Getafe|1|14:11|20|BSD|4|1|5|—|N|
|Kocaelispor – Gençlerbirliği|Kocaelispor|2|62:42|39.7|proxy|5|1|5|—|N|
|Çaykur Rizespor – Başakşehir FK|Çaykur Rizespor|2|66:37|37.2|proxy|4|2|6|—|N|
|AEK Athens – NPS Volos|NPS Volos|1|39:41|36|BSD|2|1|4|—|N|
|APS Atromitos Athinon – Olympiacos FC|APS Atromitos Athinon|1|12:00|22|BSD|2|1|4|13:23 corner (83s)|N|
|FC Lugano – FC Thun|FC Lugano|1|04:37|30|BSD|2|1|3|—|N|
|FC Luzern – Servette FC|FC Luzern|1|04:38|10|BSD|2|1|2|07:34 penalty (176s)|N|
|FC Luzern – Servette FC|FC Luzern|2|63:05|29.3|proxy|5|1|9|70:29 fast (444s)|Y|
|FC Sion – Basel|FC Sion|2|65:44|40|proxy|3|1|4|90:36 direct (1492s)|Y|
|SpVgg Greuther Fürth – VfL Wolfsburg|VfL Wolfsburg|1|04:45|30|BSD|3|1|1|—|N|
|SpVgg Greuther Fürth – VfL Wolfsburg|VfL Wolfsburg|2|60:35|28.1|proxy|4|1|6|64:47 press_candidate (252s)|N|
|VfL Osnabrück – FC St. Pauli|VfL Osnabrück|1|31:50|40|BSD|4|3|4|—|N|
|VfL Osnabrück – FC St. Pauli|FC St. Pauli|2|73:46|19.9|proxy|3|1|7|—|N|
|Red Bull Salzburg – Wolfsberger AC|Wolfsberger AC|1|27:40|12|BSD|2|1|6|—|N|
|Red Bull Salzburg – Wolfsberger AC|Wolfsberger AC|2|53:03|25.6|proxy|2|1|4|—|N|
|SK Sigma Olomouc – 1. FC Slovácko|1. FC Slovácko|1|08:22|38|BSD|2|2|0|18:48 set (626s); 33:22 unknown (1500s)|N|
|SK Slavia Praha – FC Slovan Liberec|FC Slovan Liberec|1|25:32|35|BSD|6|1|0|47:24 corner (1312s)|N|
|Cremonese – Carrarese|Cremonese|1|35:06|34|BSD|5|1|6|—|N|
|Modena – Catanzaro|Catanzaro|1|13:13|36|BSD|3|1|6|—|N|
|Modena – Catanzaro|Modena|2|52:38|38.2|proxy|2|1|4|—|N|
|Südtirol – Hellas Verona|Südtirol|2|56:32|39.7|proxy|3|1|6|—|N|
|Boluspor – İstanbulspor|Boluspor|2|54:57|15.7|proxy|3|1|3|—|N|
|Sarıyer – Bursaspor|Sarıyer|1|27:15|26|BSD|3|1|9|—|N|
|Ümraniyespor – Batman Petrolspor|Batman Petrolspor|2|51:37|15.3|proxy|2|1|4|—|N|
|Dukla Banská Bystrica – FC Košice|Dukla Banská Bystrica|1|35:09|37|BSD|3|1|4|—|N|