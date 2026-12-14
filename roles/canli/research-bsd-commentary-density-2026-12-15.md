# BSD commentary density exploratory study — 2026-12-15
Owner hypothesis: individual free text can be inaccurate but clustered dangerous_attack may indicate real pressure (Bournemouth 1H video observation). Read-only BSD pilot SQLite, fixture kickoff Dec10–14 TSİ, receive cutoff Dec15 00:00 TSİ, finished status, 384 catalog fixtures, 259 with eligible action/livedata. Pair same event/side/x,y and receive difference <=.25s, period1/2, named actor, normal action types, coords (0,100], provider ts delay -2..20s. 360296 eligible pairs, first eligible per (event,period,side,minute,second,player_id,action_type) =352169 keys. This reduces revisions, not exact independent events/attacks. First eligible raw xG for shots dedup by minute/sec/player, includes goal if present; not final revised xG/score. Rolling windows integer minute, half-open [start,end), regulation only. Rank by dangerous_attack count then number of distinct minutes with DA then attack count, one best window per fixture in displayed rankings. Exploratory comparison threshold >=80% of reference peak DA and active minute >=max(3,reference-2); not calibrated forecast or goal condition. Selected25 text count across categories tracked separately; no claim of text predictive advantage.
Reference Bournemouth 1H: total DA27 attack99, 15–25 DA16 attack36 selected12 active6 shot4 raw xG.442; 13–23 DA16 attack32 selected13 active6 shot5 xG.468; 15–30 DA18 attack50 selected16 active8 shot4 xG.442. 10min candidates1703 windows198 fixtures, 15min2612 windows211 fixtures, overlapping not independent.
## 15 minute ranked examples
| Date | Match | Side | Window | DA | Attack | Selected25 | Active minutes | Shots | Raw xG |
|---|---|---|---|---|---|---|---|---|---|
|13.12|Brugge–Westerlo|Brugge|08–23|38|50|32|11|1|.099|
|12.12|Hertha–Darmstadt|Hertha|74–89|36|63|37|12|1|.071|
|12.12|Sampdoria–Vicenza|Sampdoria|64–79|34|46|29|12|2|.108|
|13.12|Lyon–Marseille|Lyon|75–90|34|56|28|11|6|.611|
|10.12|Getafe–Inter Escaldes|Getafe|27–42|34|27|20|9|6|.466|
|13.12|Lorient–Lille|Lorient|64–79|32|51|26|11|6|.262|
|12.12|La Louvière–Antwerp|Antwerp|71–86|32|26|19|9|3|.164|
|12.12|Sivas–Karagümrük|Sivas|45–60|31|62|23|12|2|.059|
|10.12|Egnatia–Kauno|Egnatia|66–81|31|29|20|8|2|.160|
|12.12|Estoril–Santa Clara|Santa Clara|75–90|30|36|27|12|6|.243|
|10.12|Iberia–Crvena zvezda|Crvena zvezda|02–17|30|65|32|9|3|.148|
|12.12|Erzurum–Kasımpaşa|Erzurum|68–83|29|47|21|10|2|.300|
|12.12|Dortmund–Augsburg|Augsburg|72–87|28|40|21|10|7|.212|
|12.12|PSG–Paris FC|PSG|66–81|28|70|30|8|2|.102|
|11.12|Auxerre–Toulouse|Toulouse|25–40|28|43|28|8|4|.259|
|13.12|Parma–Fiorentina|Fiorentina|58–73|27|43|22|11|3|.118|
|13.12|Real Madrid–Osasuna|Real Madrid|06–21|27|46|20|10|5|.198|
|12.12|Köln–Leipzig|Leipzig|47–62|27|55|33|9|8|.661|
|13.12|Deportivo–Athletic|Athletic|54–69|25|70|27|10|3|.277|
|12.12|Fulham–Brentford|Fulham|70–85|25|43|21|9|1|.018|

10 min highlights: Brugge08–18 DA29 A34 S24 shots1 xG.099; Lyon78–88 DA25 A34 S21 shots5 .580; Lorient62–72 DA25 A35 S21 shots5 .214; PSG67–77 DA23 A41 S17 shots2 .102; Augsburg74–84 DA23 A24 S13 shots5 .177; Betis16–26 DA22 A54 S17 shots2 .161; Fulham80–90 DA21 A37 S20 shots6 .435; Leipzig47–57 DA21 A34 S23 shots6 .486. No outcome filtering. Selected high density examples with low shot volume deliberately retained as contrasts. No model changes. Future work owner video verification and prospective goal outcome comparison vs time/score/shot baseline.