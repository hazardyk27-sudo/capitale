# 14 Aralık 2026 — Five-phrase clusters
Owner condition: Eyes lit up!, Could finish this one!, Tempo stepped up., Big chance brewing!, Loading up! combined >=3 uses within <=600 seconds, same team and period; repeats of same phrase allowed. Read-only BSD SQLite, fixtures kickoff Dec14 TSİ, all received records since start of day for those fixtures (including later receipts); 25 fixture catalog, 15 with eligible raw pairs, 20509 dedup action keys. Same event/side/xy, receive delta <=.25s, named actor and valid coordinates, normal action type, provider ts delay -2..20s. First eligible wording per period/side/minute/second/player/type, no repeated same key. Candidate windows start at each qualifying phrase, include up to 600s after it; greedy highest count, distinct phrase count, shortest actual span, remove overlapping actual first–last phrase spans per team/period. 44 selected clusters in14 fixtures; not all overlapping windows. Top10 distinct fixtures ranked by count, distinct phrase count, then major-league priority, ID and start; no outcome selection. Third timestamp refers to selected cluster, not necessarily first trigger of entire match. Score/goal verification and prospective evaluation not requested; no inference of predictive edge.
| Match/event | Team | Period | Start | Third | Last | Eyes | Finish | Tempo | Big | Loading | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|
|Hull–Tottenham/642951|Tottenham|2|73:16|76:16|80:07|2|1|0|1|3|7|
|Eldense–Andorra/214954|Eldense|2|74:11|76:27|82:17|1|1|3|0|1|6|
|Emmen–Helmond/656663|Emmen|1|37:10|40:14|46:09|1|2|2|0|1|6|
|Gaziantep–Beşiktaş/216077|Beşiktaş|1|32:31|37:28|41:43|1|0|4|0|1|6|
|Oțelul–Petrolul/214677|Petrolul|2|88:04|89:10|91:57|1|0|1|1|2|5|
|Volendam–Eindhoven/656662|Eindhoven|1|25:58|29:56|35:06|1|0|1|2|1|5|
|Espanyol–Celta/215673|Espanyol|1|43:02|45:04|45:48|0|0|2|1|2|5|
|Teplice–Sparta/605337|Sparta|2|72:18|77:44|80:46|1|0|3|0|1|5|
|Benfica–Braga/215592|Benfica|2|79:45|86:47|88:18|0|1|1|1|1|4|
|Juventus–Monza/210201|Juventus|2|61:06|62:36|67:17|2|1|0|1|0|4|

Exact events: format clock, phrase shorthand E/F/T/B/L, player, action frame ID (livedata frame ID = action+1 for these rows).
- Tottenham: 73:16 B Kudus 1111987;73:17 E Pedro Porro 1111991;76:16 L Solanke 1112768;76:28 F Tel 1112815;76:45 L Kudus 1112874;78:16 E Tel 1113091;80:07 L Tel 1113415.
- Eldense: 74:11 F Roberto López 1105645;74:12 T Fidel 1105653;76:27 E Roberto López 1106132;77:01 L Iker Recio 1106235;80:02 T Olabarrieta 1107001;82:17 T Ibarrondo 1107510.
- Emmen: 37:10 T Van Hove 1083010;37:19 E Quispel 1083020;40:14 T Quispel 1083696;40:24 F Cooper-Love 1083747;45:54 F Rhein 1085056;46:09 L Dede-Lhomme 1085105.
- Beşiktaş: 32:31 E Ouattara 1055007;36:46 T Vlahović 1056020;37:28 T Murillo 1056192;37:31 T Özcan 1056202;39:03 L S. Özcan 1056508;41:43 T Fakılı 1057100.
- Petrolul:88:04 B Papp 1079082;88:05 L Papp 1079159;89:10 T Țuțu 1079405;90:25 L Papp 1079779;91:57 E Țuțu 1080132.
- Eindhoven:25:58 E Essers 1080925;25:59 B Simons 1080929;29:56 B Simons 1081616;30:04 L de Jonge 1081645;35:06 T Besuijen 1082690.
- Espanyol:43:02 T Bryan Zaragoza 1101106;45:01 L Bryan Zaragoza 1101796;45:04 B Riedel 1101802;45:06 L Riedel 1101828;45:48 T Alejandro Santiago 1102076.
- Sparta:72:18 E Vitályos 1081357;73:15 T Karabec 1081511;77:44 T Vitályos 1082445;80:19 T Irving 1082962;80:46 L Guddal 1083028.
- Benfica:79:45 T Dahl 1115342;81:35 B Rafa 1115595;86:47 F Sudakov 1116063;88:18 L Rafa 1116170.
- Juventus:61:06 B Lucumí 1105330;62:31 F Cambiaso 1105597;62:36 E Conceição 1105625;67:17 E Alajbegović 1106710.
No model/service/DB changes.

## 2026-12-15 — Same-half outcome audit of displayed top 10
Read-only BSD raw action goal/temp_goal + event score transitions + period-specific pass scores. Target any goal credited to selected team strictly after third phrase, through actual end of same period, stoppage included. Tottenham76:16 fail; Eldense76:27 fail; Emmen40:14 fail (first own goal54:24 next half); Beşiktaş37:28 fail (first own goal73:01 next half); Petrolul89:10 fail; Eindhoven29:56 fail; Espanyol45:04 fail; Sparta77:44 success82:54 J. Braut Brunes, score0-2 to1-2 away perspective; Benfica86:47 success94:24 João Palhinha, 2-2 to3-2; Juventus62:36 fail (Gatti86:38 raw home actor own goal, score credits Monza). 2/10=20%, first half0/4, second half2/6. BSD-only outcome consistency, not independent video settlement. Selected highest-density examples, not all44 clusters or unbiased live rule evaluation. No model or production changes.
