# VISION — Birleşik Gol Formülü v1
Tarih 15 Aralık 2026. Gol Araştırması kapsamındaki matematiksel metriklerin tek modelde birleştirilmiş uygulama sözleşmesi. Durum: taslak; henüz kodlanmış/eğitilmiş/doğrulanmış model değil. RULE, mevcut VISION, Goal Engine ve üretim korunur.
## 1. Hedef
A takımı için y_A(t)=1 iff doğrulanmış skor artışı t sonrasında mevcut devrenin bitimine kadar; aksi 0, eksik skor/sonuç null. Rakip golü hedefi kapatmaz. y_match=max(y_home,y_away). Devre sonu gerçek uzatmayı içerir. 5/10/15 dk özellik penceresi, tahmin sonu değil. Tetikten ilk takım golüne süre ayrıca saklanır; >=90s kullanılabilir isabet, erken gol normal isabet ama kullanılabilir değil. İlgili zaman yayın anından ölçülür. 90–600s eski deneyleri ayrı tut.
## 2. Ortak ölçüm
A ve B için W=5,10,15 dk, devre ve son golden sonra; actual exposure T_W (dk), eşit kapsamlı son5 ve önceki5. Kaynak BSD receipt-watermark, yalnızca t anında bilinen aksiyon ve revizyonlar. 105x68 varsayımı, CSA x>=84.285714 ve y20.35..79.65, final third x>=66.667. V3 sınıflandırıcı referans; shotless dalga için ayrı aday sınıfı, hayali şut yok. Pas alımı aynı takım başka oyuncu <=8s ve pas hedefiyle <=10m; gap<=8s strict, path.bad=0. Rakip kontrolü/duran oyun/gerçek restart/period sınırları ile dalga ayrılır, seken toplar tek parent wave. Gelecekten teyit kullanma. Denominator0=>null; missing/coverage ayrı.
## 3. Tek metrik sözlüğü
|Kod|Formül / ölçüm|
|---|---|
|U|Destekli bağımsız topa sahip olma zincirleri|
|Eop, Es, E0|Açık oyun kontrollü CSA girişli dalga, duran top CSA dalgası, tamamlanmış şutsuz açık oyun girişli dalga|
|F3|Son üçte birde kontrollü aksiyon bulunan dalga|
|D|Eop veya pozitif non-goal açık oyun xG bulunan bağımsız dalgaların birleşimi|
|PR|Eop/U|
|DWR|D/T_W|
|BXR|Eop/T_W|
|ST|E0/T_W|
|F3R|F3/U|
|HGR|x>=65 doğrulanmış yüksek kazanım/T_W|
|R, Rbox|Her parent wave bir kere: 0<dt<20s, dx>=35m, kesintisiz segment; Rbox bu segmentte kontrollü CSA|
|RFR, RBR, RRATE|R/U, Rbox/R, R/T_W|
|SPD, DX|Destekli hızlı segmentlerde median dx/dt ve median dx; segment seçimi deterministik, her wave bir örnek|
|I|Rakip clearance/blocked_pass/interception/tackle episode, aynı top 3s/5m içinde birleştirilir|
|K, K_B|I sonrası <=8s ve <=12m endpoint uyumu ile ilk doğrulanmış A/B kontrolü; bilinmeyen ayrı|
|Kc3,Kcb|K sonrası <=20s yeniden kontrollü final-third/CSA erişimi, rakip kontrolü yok|
|SBR|K/(K+K_B)|
|RE3, REB|Kc3/K, Kcb/K|
|CPR3, CPRB|Kc3/(K+K_B), Kcb/(K+K_B)|
|IR|I/T_W, tek başına tehlike değil|
|X,L|Rakibin kendi yarı sahasındaki doğrulanmış kazanımdan sonra <=15s iki bağlı pas, >=20m ileri kazanım ve x>=50 çıkışı X; bundan önce A'nın yeniden doğrulanmış kontrolü L; stop/unknown ayrı|
|TR, ER|L/(X+L), X/(X+L)|
|EXR, LFR|X/T_W, L/T_W|
|CR|Rakibin X sonrası hızlı/CSA dalgaları/T_W; aynı dalga bir kez; 20s araştırma bağlantı penceresi|
|AT(r)| (r_last5-r_prev5)/(r_last5+r_prev5+0.2), iki pencere eşit kapsama|
|FRESH|exp(-age_since_last_confirmed_danger_s/180), tam kapsam ve hiç tehdit yoksa 0; aksi null|
|ADV(r)| (r_A-r_B)/(r_A+r_B+0.2), yalnızca dakika başına aynı birimde oranlar|
|Q|non-goal xG toplamı, açık oyun ve restart ayrı; gol/penaltı kaynaklı şişme ayrı|
|CONC|max(q_i)/sum(q_i), q_i dalga xG|
|EDW|sum(q_i)^2/sum(q_i^2), Q=0 ise null|
|POST|Son herhangi takım golü sonrası DWR,BXR,RRATE,SBR,RE3,TR,Q,exposure; önceki rejim ayrı|
|TW|min(DWR_A,DWR_B), min(RRATE_A,RRATE_B), <=60s ardışık karşılıklı tehlikeli dalga geçişi/T_W|
|CTX|Kalan nominal devre süresi + bilinen uzatma, skor farkı, saha, kart, gol sonrası süre, varsa kickoff öncesi takım/rakip profil|
|POS|BSD kapsam etiketli possession (maç/devre); 2H gerçek devre değeri yoksa null, <=40% hard gate yok|
Pending intervention outcome: <=8s regain + <=20s reattack (mature after28s), exit outcome after15s. Unknown/pending/stoppage counts separately. CPR only confirmed A/B recoveries denominator; versioned alternate rate including stoppage if needed. No forced classification; actual tracking unavailable.
## 4. Model kanalları
Her kanal aynı özellik vektörünün ayrı grubu, bir değişken ana etkide yalnızca bir kez kullanılır. Etkileşimler açıkça ayrı. Mekanizmalar zorunlu AND değil; takım farklı yoldan gol üretebilir.
P organized: PR,BXR,DWR,ST,F3R,HGR,SBR,RE3,REB,CPR3,CPRB,IR,TR, EXR/CR (opponent risk), supported combination and wide-to-central entries per min.
T transition: RFR,RBR,RRATE,SPD,DX, explicit regain frequency, previous opponent established attack (>=3 attacking-half supported passes, >=2 final-third, span>=4s), counter/fast candidate rates.
V direct: own-half build >=3 linked passes then 2–15s >=25m terminal burst, <=5 passes, directness>=.43, strict path; long linked pass count per min, direct-to-CSA frequency. These V3-style thresholds are exploratory; preserve original shot labels.
S restart: distinct non-penalty restart dangerous waves/T, restart CSA/T, second-ball recovery/reentry, non-goal restart xG.
M dynamics: AT(DWR/BXR/RRATE/HGR/CPR3/EXR), FRESH, POST, ADV, TW; score/time interactions.
Q shot evidence: non-goal open/restart xG per minute, independent shot-wave count, CONC/EDW, missing xG ratio. POS/context historical optional, not gate.
## 5. Birleşik ana denklem
For team A, standardized inputs z from training only; missing flags appended. 
η_A = β0 + g(remaining) + β_ctx·z_ctx + β_P·z_P + β_T·z_T + β_V·z_V + β_S·z_S + β_M·z_M + β_Q·z_Q + γ·z_interaction.
P_A = sigmoid(η_A) = 1/(1+exp(-η_A)).
Example interactions defined on raw rates then standardized: BXR*RE3, RRATE*RBR, DWR*FRESH, IR*CPR3, opponent EXR*CR, POST_DWR*score_diff, remaining*DWR; pre-register and regularize. Avoid duplicated features or arbitrary additive uncalibrated 0–100 points. Signs/coefs learned, not imposed. L2 regularized logistic baseline with remaining time spline; nonlinear benchmark later. Train home/away shared team model with orientation/context. Separate match goal model same input groups for both sides + TW. Do not assume independence or add probabilities. Check joint coherence (max(P_A,P_B)<=P_match<=min(1,P_A+P_B)); if necessary train four mutually exclusive same-half outcomes none/A only/B only/both with softmax as coherent alternative, marginals derived. 
## 6. Decision/output
Data gate -> causal metrics -> channels -> probability vs context-only baseline -> explanation from additive logit group contributions -> threshold selected on validation -> WATCH/SIGNAL/PASS. Missing data != no threat. Quality gate INCOMPLETE separate. No fixed xG/shot/possession minimum. For probability change use same-time context baseline, not raw threshold alone. Record t_data, t_publish, score, half, both teams, metric values, coverage, probability, mechanism evidence, opposing risk, threshold version. Mechanism evidence contribution not calibrated mechanism-goal probability.
## 7. Training and verification
Implement isolated causal extractor first; synthetic receipt/goal/restart/rebound/unknown/boundary tests, compare to manually verified Attack V3 and Dec12 VISION cases. All covered team-minute snapshots, time-ordered match-group splits, no same match across folds; user-supplied successful examples are development only. Baseline time/score/home/prematch, ablation by channel, logloss/Brier/calibration, precision/recall/coverage at frozen thresholds, match bootstrap, first per team/half and per regime separately. Report lead distribution and actual >=90s success, never exclude early goals retroactively. Goal labels settled same-half including opponent scores before own goal. No prospective evidence or weights yet. No deployment without approval.
Source detailed metric contract: [v1](research-vision-mathematical-metrics-v1.md); [old VISION audit](research-vision-self-audit-2026-12-12.md); prior experiments indexed [GOL ARAŞTIRMASI](GOL_ARASTIRMASI.md).
