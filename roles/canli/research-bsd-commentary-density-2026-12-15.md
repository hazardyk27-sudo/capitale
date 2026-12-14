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

## 2026-12-15 — Goal vs non-goal sequence comparison and negative check
Owner identified Brugge, Real Madrid, Lorient as subsequent scorers among nine ranked examples. Read-only BSD raw actions confirmed score paths and same-half goals Brugge25:33 Vanaken, Real22:31 Mbappé, Lorient83:29 Mbamba; Bournemouth31:15 Hill reference. Getafe first goal53:28 next half, not a same-half hit. No goal within compared exposure windows. Same original pair filters (first eligible key), both sides inspected. Opponent clearances count is raw dedup action count; ratio not a success rate. Goal paths show some revised duplicate shot/goal records; no final xG claim.
| Team | Window | Score team:opp | DA | Opp clear | DA ratio clear/DA | Outside-to-box pass targets excluding direct q5/6 | Supported next action <=5s <=4m | Box actions | Central box actions | Opp passes |
|---|---|---|---|---|---|---|---|---|---|---|
| Brugge |08–23|0-0|38|9|.237|11|5|16|5|20|
| Real |06–21|0-0|27|4|.148|10|4|9|2|65|
| Lorient |64–79|0-0|32|8|.250|9|5|12|1|36|
| Lyon |75–90|1-2|34|16|.471|8|3|12|3|33|
| Getafe |27–42|0-1|34|13|.382|10|5|17|11|29|
| Augsburg |72–87|2-4|28|14|.500|8|5|6|3|24|
| PSG |66–81|2-0|28|5|.179|11|6|7|2|66|
| Leipzig |47–62|1-3|27|14|.519|10|1|16|7|27|
| Fiorentina |58–73|0-1|27|11|.407|11|4|10|3|30|
| Bournemouth reference |15–30|0-1|18|4|.222|3|0|10|7|67|
Box geometric x>=84.2857 and y20.35–79.65; central y35–65. Next action candidate uses same-side different player <=5s provider time and <=4m end distance, no intervening opponent control or out/foul/corner. Includes aerial/dispossessed hence not confirmed controlled receipt. Excluding direct set-piece pass does not exclude subsequent same restart chain. Counts are proxies, not independent waves. No universal separation by entry, shots, xG, central actions. Score 0-0 perfectly separates three selected hits (Bournemouth exception as trailing reference); clearance ratio <=.30 separates all except PSG (2-0 lead) in nine, post hoc only. Goal mechanism not universal: Real raw q9 penalty xG.7884; Lorient83:26 Kouassi cross to Aiyegun83:28 layoff to Mbamba83:29 shot xG.0716; Bournemouth31:12 Kluivert free kick to Hill31:15 xG.1677; Brugge Vanaken25:33 shot x76.7 y35.2 xG.0623, q26; no preceding raw actions in 45s inspected, origin unresolved. Raw score paths not external video.
Independent-fixture exploratory check (same Dec10–14 archive, excludes all 10 original fixtures): 249 loaded fixtures, 15min windows within regulation with >=18 DA and >=6 DA minutes, stable score in pass snapshots, >=20 scored pass records and start/end coverage <=60s, one highest DA/active-minute window per team/half selected before outcome. Must leave full10min regulation future; future >=10 scored passes, endpoints <=90s, monotonic score path. 94 windows from81 fixtures retained, 8 future coverage and1 reversal rejected. Outcome proxy = team's score rises in future pass snapshots, not independently settled goals. Post-hoc cutoff ratio<=.30 tested: low10/35 (28.57%), high16/59 (27.12%); all26/94 (27.66%). Draw low5/19 high7/32, trail low2/8 high6/19, lead low3/8 high3/8. Draw12/51 (23.53%), trail8/27 (29.63%), lead6/16 (37.5%). No substantial separation, small samples and overlapping same fixture dependence; not prospective/temporal validation. Reject clearance ratio and score alone as demonstrated discriminators. Further work examine pressure continuity and actual outcome of deliveries, matched score/time and future frozen test; no model/code/DB changes.

## 2026-12-15 — Phrase-level frequency and separate-fixture check
Owner asks most important phrases. Same nine selected 15min windows and Bournemouth reference, first eligible dedup key as above. Compare within category; discovery 3 scorers vs 6 non-scorers (97 vs178 DA,147 vs291 attack,99 vs212 possession), not independent population. Frequencies Brugge/Real/Lorient / six others pooled / Bournemouth ref: Eyes lit up! 2/3/3 /1 /0; Could finish this one! 3/2/2 /2 /1; Looking to play through the lines. 3/2/2 /4 /1; Tempo stepped up. 1/4/3 /8 /1; Big chance brewing! 1/1/2 /3 /0; Loading up! 3/1/1 /5 /0. Raw category-normalized shares discovery: Eyes 8.25% vs .56%; Could finish 7.22% vs1.12%; Lines 7.07% vs1.89%; Tempo5.44% vs2.75%; Big chance4.12% vs1.69%; Loading5.15% vs2.81%. No semantic proof.
Separate fixtures: same previous 94 windows/81 fixtures (26 subsequent score rises within 10min), all ten discovery/reference fixtures excluded. Threshold >=1 / >=2: present count/hit vs absent count/hit: Eyes42/7 vs52/19;11/2 vs83/24. Could finish47/17 vs47/9;11/4 vs83/22. Lines66/19 vs28/7;39/10 vs55/16. Tempo62/19 vs32/7;29/11 vs65/15. Big chance48/8 vs46/18;12/3 vs82/23. Loading36/12 vs58/14;13/8 vs81/18. Both Eyes and Could finish >=1 each19/4 vs75/22; >=2 each 0/94. Eyes discovery association reversed; no repeat of conjunction. Loading>=2 exploratory 8/13 (61.5%) vs18/81 (22.2%), small/post-hoc multiple comparisons, score/time/category composition unadjusted, no reliable proof. Could finish >=1 17/47 (36.2%) vs9/47 (19.1%), Tempo>=2 11/29 (37.9%) vs15/65 (23.1%), candidates only. Need frozen prospective test conditional on base category volume, score/time and repeated fixture clustering; no semantic/model changes, no predictive signal approved.