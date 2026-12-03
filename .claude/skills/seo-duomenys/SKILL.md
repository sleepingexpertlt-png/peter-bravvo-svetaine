---
name: seo-duomenys
description: Iš kur imti SEO duomenis — raktažodžių paieškų kiekius, pozicijas, konkurentus, atgalines nuorodas, svetainės auditą, Google Trends, AI matomumą — sleepingexpert.lt, lamele.lt / .lv / .ee, cookking.online ir Maršalo svetainėms. Naudok PRIEŠ bet kokią SEO duomenų užklausą ir PRIEŠ sakydamas „neturim duomenų": parodo šaltinių eilę nuo nemokamų iki mokamų, kur kas gyvena (VPS, OpenSEO, DataForSEO, Ahrefs, Search Console), kainas ir ribas. Trigeriai — „kiek ieško", „paieškų kiekis", „raktažodžiai", „pozicijos", „kas rankuoja", „konkurentai", „backlinks", „SEO auditas", „DataForSEO", „OpenSEO", „Ahrefs", „Google Trends".
---

# SEO duomenys — iš kur imti

Savininkas 2026-12-03: „padaryk, kad Claude žinotų, iš kur imti". Šis failas vienodas visuose repo.
Tiesos šaltinis — `kokybes-auditas`: `plans/RESURSAI.md` (eilė), `plans/KUR_GYVENA.md` §4c (OpenSEO),
`plans/METODAI.md` §24. Jei čia ir ten skiriasi — galioja `kokybes-auditas`.

## 1. Eilė: pirma nemokama, mokama — tik kai neužtenka

| # | Šaltinis | Ką duoda | Kur gyvena / kaip kviesti | Kaina |
|---|---|---|---|---|
| 1 | **Google Search Console** | MŪSŲ svetainių užklausos, paspaudimai, pozicijos | VPS `GoogleHub.gsc_client`, `config/google-credentials.json`; iš sesijos — zondas `frontier-agent/scripts/rc_probes/` | 0 € |
| 2 | **Google Ads Keyword Planner** | paieškų kiekiai, idėjos | VPS, `KeywordPlanIdeaService.generate_keyword_ideas` (tik skaitymas, paskyra 7015063449) | 0 € |
| 3 | **Google Trends** (`pytrends`) | sezoniškumas | VPS, lėtai (6–14 s tarp užklausų) | 0 € |
| 4 | **Google pasiūlymai** | kaip žmonės formuluoja | VPS, `suggestqueries.google.com` (iš debesies sesijos — 403) | 0 € |
| 5 | **DataForSEO** | paieškų kiekiai bet kuriai šaliai, Trends, SERP, konkurentai | VPS `src/agents/dataforseo_agent.py`; iš debesies sesijos — `api.dataforseo.com` (raktą įstato aplinkos tinklas, jo nerašyti) | ~0,005 $ / užklausa |
| 6 | **OpenSEO** | tas pats DataForSEO + ekranas: pozicijų sekimas, auditai, išsaugoti projektai, MCP | VPS `/opt/open-seo`, `127.0.0.1:3012` (žr. §3) | DataForSEO kaina, be antkainio |
| 7 | **Ahrefs MCP** | atgalinės nuorodos, DR, konkurentų puslapiai | `mcp__Ahrefs__*`; pirma `subscription-info-limits-and-usage` | plano limitai |
| 8 | **Hermès** | GSC paspaudimai + užsakymai vienoje vietoje | `hermes_business_metrics`, `hermes_status` | 0 € |

- Šalių kodai DataForSEO: LT `2440` (`lt`), LV `2428` (`lv`), EE `2233` (`et`). Patikrinti keliai (2026-12-02):
  `/v3/keywords_data/google_ads/search_volume/live`, `/v3/keywords_data/google_trends/explore/live` (be `item_types`).
- lamele užduotyse Ahrefs ir Windsor nenaudoti (savininko registro nurodymas, `RESURSAI.md`).

## 2. Taisyklės
- **Mokama (5, 6) — tik su savininko GO ir ribos skaičiumi** (pvz. „≤ 3 $"); ataskaitoje — faktinė kaina.
- Raktų niekada nerodyti ir nekopijuoti. VPS jie `config/secrets.env`; OpenSEO — `/opt/open-seo/deploy/standalone/.env`.
- Prieš „neturim / negalim gauti" — pereik lentelę; kas neprieinama iš sesijos, eina zondu per VPS.
- Skaičių iš video ar straipsnių nekartoti — tik iš šių šaltinių, su data.
- Raktažodis kiekvienai rinkai — tas, kurio TOJE rinkoje ieško, ne pažodinis vertimas (pvz. LT „akustinės
  plokštės" 2 400 / „akustiniai paneliai" 10; įrodymai `kokybes-auditas/reports/video/2026-12-02_architektura/IRODYMAI_LAMELE.md`).

## 3. OpenSEO (įdiegta 2026-12-02)
- `github.com/every-app/open-seo` (MIT), VPS `/opt/open-seo`, Compose projektas `openseo`, klausosi **tik
  `127.0.0.1:3012`**. Tai **ne DataForSEO pakaitalas** — jis pats ima duomenis iš DataForSEO tuo pačiu raktu.
- Būsena 2026-12-03: **paskyros nėra, viešo adreso nėra → per jį užklausti dar negalima**; užklausos eina
  tiesiai į DataForSEO (5). Prieš naudodamas patikrink dabartinę būseną `kokybes-auditas/plans/KUR_GYVENA.md` §4c.
- Pirmas lankytojas tampa administratoriumi → viešai neatverti, kol paskyra nesukurta. MCP — `/mcp`, jungiamasi
  OpenSEO paskyra arba API raktu iš Settings.

## 4. Ko nedaryti
- Nediegti antros kopijos, nepirkti jų talpinamos versijos (10 $/mėn. + 28 % antkainis).
- Nekeisti OpenSEO, nginx ar raktų VPS be savininko GO.
