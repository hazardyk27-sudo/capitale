# CAPITALE — NEWS closed source directory
Status: CANONICAL closed allowlist for NEWS v2.1
Version: 2.1
Effective: 2026-11-24

The existing named editorial entries below are unchanged. Together with the explicitly approved BSD availability source below, they are the only allowed NEWS research sources. For each match scan all applicable entries for both clubs' domestic countries plus all international entries, deduplicating shared URLs. Use relevant local-language queries and source-restricted search. UEFA is an existing listed source. Do not discover or use unlisted sources, including previously suggested dynamic official/local/social channels. If a country is absent use the international list only. The owner alone can expand the list.

Entry access checks below are historical 2026-11-24 observations, not live article access guarantees. Try each applicable entry; if blocked or empty, record and move on. Do not bypass access restrictions or require new sources to compensate.

## Primary structured availability source — owner-approved 2026-12-12

- BSD (Bzzoiro Sports Data), international/all covered competitions: `https://sports.bzzoiro.com/api/v2/events/{event_id}/lineups/` (authorized existing server access; no credentials in reports). First check for both teams' player availability and lineups. Source observations only; verify independently against the listed editorial outlets. Live pre-match access verified on three fixtures on 2026-12-12; complete league coverage not established.

For every neutral fixture, first attempt the authorized BSD (Bzzoiro Sports Data) `GET /api/v2/events/{event_id}/lineups/` endpoint. Verify fixture/team identity and record event ID, retrieval time, provider `updated_at`, `lineup_status`, and both teams' `unavailable_players` (player ID/name, status, reason). Use the configured server credential without exposing it; respect quotas. BSD is the first structured availability source, not independent confirmation of its own claims. During the mandatory approved-outlet scan, seek current independent confirmation of each material BSD absence/return/rotation claim for the target fixture; preserve conflicts and source dates. If not corroborated, explicitly label BSD-only / unverified (UNKNOWN or DOUBTFUL as supported), never CONFIRMED_OUT solely from an injury-list entry. An empty list is not proof of full fitness; missing, stale, unmapped or inaccessible responses are coverage limitations. Predicted lineups are not confirmed starters. No future data, odds, other-role reports or new unlisted outlets. No infinite retries; actual attempt plus disclosed limitation is valid.

## Named source entries

| Jurisdiction | Search language | Source | Entry URL | Access check | Use / caveat |
| --- | --- | --- | --- | --- | --- |
| International | English | BBC Sport | https://www.bbc.co.uk/sport/football | READABLE | Broad football; England routing also uses this entry |
| International | English | Sky Sports | https://www.skysports.com/football | READABLE | Football news; England routing also uses this entry |
| International | English | ESPN | https://www.espn.com/soccer/ | LIMITED | JavaScript verification returned |
| International | English | Reuters | https://www.reuters.com/sports/soccer/ | READABLE | Major verified developments; trace wire attribution |
| International | English | The Guardian | https://www.theguardian.com/football | READABLE | Reporting, interviews and club issues |
| International | Multilingual | UEFA | https://www.uefa.com/ | READABLE | N1 for its own competitions, regulations, sanctions and statements |
| England | English | BBC Sport / Sky Sports | See international rows | READABLE | Premier League and Championship; discover local beat coverage |
| Italy | Italian | La Gazzetta dello Sport | https://www.gazzetta.it/Calcio/ | LIMITED | Search indexed; direct entry returned 403 |
| Italy | Italian | Corriere dello Sport | https://www.corrieredellosport.it/ | READABLE | News sections only; exclude betting |
| Italy | Italian | Tuttomercatoweb | https://www.tuttomercatoweb.com/ | READABLE | Serie A/B and club news; verify original reporting; exclude predictions |
| Spain | Spanish | Marca | https://www.marca.com/futbol.html | LIMITED | Robots restriction |
| Spain | Spanish | AS | https://as.com/futbol/ | READABLE | Football and club news |
| Spain | Spanish/Catalan | Mundo Deportivo | https://www.mundodeportivo.com/futbol | READABLE | Club news; seek original source |
| Germany | German | Kicker | https://www.kicker.de/ | LIMITED | JavaScript verification returned |
| Germany | German | Sport1 | https://www.sport1.de/ | READABLE | Bundesliga reporting |
| Germany | German | Sky Sport Deutschland | https://sport.sky.de/fussball | READABLE | Football and team developments |
| France | French | L'Équipe | https://www.lequipe.fr/Football/ | LIMITED | 403; partial paywall possible |
| France | French | RMC Sport | https://rmcsport.bfmtv.com/football/ | READABLE | Entry readable but cached snapshot stale; verify each fresh article |
| Netherlands | Dutch | Voetbal International | https://www.vi.nl/ | READABLE | Club news, some premium articles |
| Netherlands | Dutch | NOS | https://nos.nl/sport/voetbal | READABLE | Public broadcaster |
| Portugal | Portuguese | A Bola | https://www.abola.pt/ | LIMITED | Timeout |
| Portugal | Portuguese | Record | https://www.record.pt/ | READABLE | News, premium items excluded unless authorized |
| Portugal | Portuguese | O Jogo | https://www.ojogo.pt/ | LIMITED | 403 |
| Portugal | Portuguese | RTP Desporto | https://www.rtp.pt/noticias/desporto | READABLE | Public broadcaster, first and second division sections |
| Belgium | Dutch | Sporza | https://sporza.be/ | LIMITED | Entry restricted in current tool |
| Belgium | French | RTBF Sport | https://www.rtbf.be/sport | LIMITED | Robots restriction |
| Belgium | Dutch | VoetbalPrimeur België | https://www.voetbalprimeur.be/ | READABLE | Fallback; trace original claims |
| Belgium | French | Walfoot | https://www.walfoot.be/ | READABLE | Fallback, including lower divisions; exclude predictions |
| Greece | Greek | Sport24 | https://www.sport24.gr/football/ | READABLE | Super League and Super League 2 sections |
| Greece | Greek | Gazzetta.gr | https://www.gazzetta.gr/football | READABLE | Greek football and club reporting |
| Austria | German | ORF Sport | https://sport.orf.at/ | READABLE | Public broadcaster |
| Austria | German | LAOLA1 | https://www.laola1.at/de/ | READABLE | Football coverage; trace external reporting |
| Türkiye | Turkish | TRT Spor | https://www.trtspor.com.tr/ | LIMITED | 403 |
| Türkiye | Turkish | beIN Sports Türkiye | https://beinsports.com.tr/ | READABLE | Süper Lig and 1. Lig sections |
| Denmark | Danish | Bold | https://bold.dk/ | LIMITED | Entry could not be opened |
| Denmark | Danish | Tipsbladet | https://www.tipsbladet.dk/ | READABLE | Danish football; news sections only |
| Denmark | Danish | DR Sporten | https://www.dr.dk/sporten/fodbold | LIMITED | Entry could not be opened |
| Sweden | Swedish | Fotbollskanalen | https://www.fotbollskanalen.se/ | READABLE | Domestic football |
| Sweden | Swedish | Sportbladet | https://www.aftonbladet.se/sportbladet | READABLE | Sports coverage; some premium |
| Norway | Norwegian | TV 2 Sport | https://www.tv2.no/sport/ | LIMITED | Entry could not be opened |
| Norway | Norwegian | VG Fotball | https://www.vg.no/tag/fotball | READABLE | Domestic football; some premium |
| Norway | Norwegian | NRK Sport | https://www.nrk.no/sport/ | LIMITED | Entry restricted |
| Poland | Polish | Meczyki | https://www.meczyki.pl/ | READABLE | Football news; exclude predictions and gambling material |
| Poland | Polish | Sport.pl | https://www.sport.pl/pilka/0,0.html | READABLE | Football news |
| Scotland | English | BBC Scottish Football | https://www.bbc.co.uk/sport/football/scottish | LIMITED | Section restricted; use BBC general football and local alternatives |
| Scotland | English | STV Sport | https://news.stv.tv/section/sport | READABLE | Local Scottish news |
| Scotland | English | Daily Record | https://www.dailyrecord.co.uk/sport/football/ | LIMITED | Redirect inaccessible |
| Switzerland | German/French/Italian | SRF Fussball | https://www.srf.ch/sport/fussball | READABLE | German-language public broadcaster; seek regional languages as needed |
| Switzerland | German/French | Blick | https://www.blick.ch/sport/fussball | READABLE | Club news; some premium |
| Romania | Romanian | Digi Sport | https://www.digisport.ro/fotbal | READABLE | Supplementary country coverage |
| Romania | Romanian | GSP | https://www.gsp.ro/ | READABLE | Supplementary country coverage |
| Slovakia | Slovak | Šport.sk | https://sport.aktuality.sk/ | READABLE | Slovak football; first and second division sections |
| Slovakia | Slovak | Sportnet | https://sportnet.sme.sk/futbal/ | READABLE | Slovak football; some premium |

## Scan rule
First attempt BSD, then actually search each applicable outlet, open accessible relevant articles, cite direct article URLs and record a compact outcome per outlet. Follow relevant article updates only within this list. No external discovery, all-world scan, forced news count, JSON audit or validator. Missing access or no news is a valid completed attempt. Preserve the date/cutoff distinction and uncertainty. See methods/news_methodology.md.
