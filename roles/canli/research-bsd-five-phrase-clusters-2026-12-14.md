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

## 2026-12-15 — Expanded five-event condition
Owner adds box contact and pass into box to five phrase pool; threshold >=5 distinct eligible keys in trailing <=600s, same team/half. Implementation uses existing first eligible raw pair dedup, geometric box x>=84.285714, y20.35–79.65; box contact proxy pass/miss/attempt_saved/ball_recovery/ball_touch/take_on/post/goal start inside, aerial excluded (not guaranteed control); pass origin outside and q140/141 endpoint inside, includes restart delivery and not guaranteed recipient. Union counts each key once even when categories overlap. Literal box vocabulary found Into the box!41, Crowding the six-yard box.5, Loading the box.7, Bodies in the box.9, Box being loaded.4, Chance to load the box.1; not separately counted since previous semantics audit unreliable. Original ten fixed first–last intervals: Tottenham fifth76:16 total14 F7 C4 P5 fail; Eldense77:01 total13 F6 C4 P5 fail; Emmen38:55 total19 F6 C7 P9 fail; BJK36:42 total14 F6 C3 P7 fail; Petrolul90:03 total17 F5 C8 P8 fail; Eindhoven33:16 total8 F5 C2 P2 fail; Espanyol44:16 total10 F5 C4 P4 fail; Sparta73:47 total14 F5 C6 P5 hit82:54; Benfica84:03 total18 F4 C7 P10 hit94:24; Juventus62:31 total9 F4 C4 P4 fail. Counts overlap. Same 2/10. Full Dec14 25 fixtures catalog,15 eligible,20509 keys. Chronological rolling trigger with 10m cooldown yields145 triggers,46 score rises by half-end (31.7%); first per team/half54,23 score rises (42.6%), 1H8/27,2H15/27. Outcome based on trigger score vs final same-half score; HT via initial 2H pass or matching last 1H/first2H, FT last BSD event finished. No unknown outcome in query, exact earliest goal timestamp not reliable for every row (revision/own-goal actor, e.g. BJK earliest returned77:29 despite known73:01), use score-rise for totals only. No requirement for any original phrase in expanded union (some 0 F), early triggers and goal events count as contact, no guaranteed independent attack. Not comparable to original top10 or causal live validation: score/clock corrections and early remaining time, repeated trigger outcomes, no matched baseline. No production/model changes.

## 2026-12-15 — 15min / eight union actions / three shots / 0.30 xG
Owner raises thresholds to trailing <=900s same period/team, >=8 distinct union action keys (five phrases or geometric box action or outside-to-box pass target), >=3 non-goal shots with valid q321 and sum >=.30. Same first eligible action/livedata raw pairing, all Dec14 fixtures since day start receipt, 25 catalog/15 eligible/20509 dedup keys. Exclude goal action from union and shots; check matching goal-associated shot same actor <=3s <=1m (none excluded); merge same actor shot <=3s <=1m across shot types (7 excluded), conservative heuristic not full correction ledger, first eligible xG. Some player names null but player IDs required. Includes set pieces and unsuccessful pass targets; original phrase not mandatory. Event-clock replay (not receipt-time causal), same half, goal reset not required, score at trigger from raw action. 15min cooldown and first per team/half both 14 triggers across11 fixtures, 4 successes/10 failures; 1H2/6,2H2/8. Score-rise by actual same half end, BSD pass/event score verification, not independent settlement. Early and stoppage triggers allowed, no matched baseline; prior 5/10 condition used different shot treatment, not paired causal improvement.
| Team | Period | Window | Trigger | Union | F | C | P | Shots | xG | Score home-away | Outcome | Trigger action ID | Shot frame IDs |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|Atalanta|1|09:44–24:44|24:44|9|0|6|3|4|.3401|0-0|Y 27:05 Elmas|1058792|1057246,1057751,1058077,1058792|
|Sparta|1|22:06–37:06|37:06|10|1|3|7|6|.3145|1-0|N|1068911|1066343,1067183,1067478,1067748,1068474,1068911|
|Petrolul|2|75:25–90:25|90:25|24|4|8|14|7|.3727|1-0|N|1079715|1077104,1077362,1078655,1078953,1079116,1079159,1079715|
|Helmond|1|05:47–20:47|20:47|12|3|4|6|5|.3277|0-0|Y29:10 Van Den Eynden|1079541|1075555,1076196,1077587,1079377,1079541|
|Volendam|1|22:17–37:17|37:17|9|0|6|3|3|.5397|1-0|N|1083222|1080611,1081844,1083222|
|Sparta|2|65:48–80:48|80:48|24|5|12|9|5|.3641|2-0|Y82:54 Brunes|1083112|1080004,1080401,1081625,1081768,1083112|
|Zagłębie|2|80:09–95:09|95:09|10|2|4|5|6|.3971|3-1|N|1086460|1083635,1084797,1085631,1086194,1086329,1086460|
|Tottenham|1|10:15–25:15|25:15|12|0|7|5|4|.3120|2-0|N|1095693|1092587,1094445,1094621,1095693|
|Celta|1|00:00–14:29|14:29|9|2|4|3|3|.6700|0-0|N|1092727|1091159,1091320,1092727|
|Eldense|2|77:04–92:04|92:04|24|3|12|9|3|.3748|1-2|N|1109816|1107355,1108516,1109816|
|Juventus|2|58:02–73:02|73:02|13|3|5|7|3|.3466|1-0|N|1107913|1105386,1106851,1107913|
|Espanyol|2|56:49–71:49|71:49|8|2|4|3|4|.3064|1-0|N|1111593|1108495,1109597,1110795,1111593|
|Tottenham|2|69:37–84:37|84:37|25|7|8|12|3|.4218|2-0|N|1114080|1113138,1113542,1114080|
|Benfica|2|75:53–90:53|90:53|27|4|12|14|5|.3116|2-2|Y94:24 Palhinha|1116312|1115078,1115573,1116192,1116233,1116312|
F=original phrase, C=box action, P=box pass; overlap. Goal delays 2:21,8:23,2:06,3:31. All four hits within 10min, no predictive validation. No model/service/DB changes.
