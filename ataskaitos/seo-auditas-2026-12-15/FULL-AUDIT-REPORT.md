# peterbravvo.lt – pilnas SEO auditas (2026-12-15)

## Verdiktas
**SEO sveikata: 79,8 / 100.** Svetainė techniškai stipri (technika 88, greitis 90, sitemap 88), turinys ir schema geri (76 / 74), bet **paieška jos dar nerodo**: 0 iš 6 paieškų, net pagal vardą. Didžiausias svertis – ne svetainėje, o už jos: Search Console (patvirtinta 12-09, laukiama indeksavimo), paslaugos.lt profilis ir išorinės nuorodos.
Tipas: paslaugos teritorijoje (SAB) – renginių vedėjas, Vilnius, LT/PL/RU/EN.

## Aprėptis ir ribos
| | |
|---|---|
| Nuskaityta | 121 URL (120 HTML), sitemap 120, klaidų 0 |
| Naudota | crawl_site.py, render_page.py (raw HTML), agentic_check.py, content_quality.py, Node Playwright (lab), WebSearch, AEO botas |
| Nėra | GSC duomenų (patvirtinta tik 12-09), GA4 (ID tuščias), CrUX, DataForSEO, Lighthouse agentic, www.peterbravvo.lt (sandbox) |
| Apribojimas | Google Core Update rollout gruodį → gyvai tik klaidų taisymai |

## Balų lentelė
| Kategorija | Svoris | Balas | Taškai | Svarbiausia |
|---|---|---|---|---|
| Techninis SEO | 22 | 88 | 19,4 | sitemap 120/120, hreflang 120/120, 301 http→https; nėra favicon |
| Turinys | 23 | 76 | 17,5 | kainos sutampa; DJ „mano komanda“ vs „kolegos“ (10 psl.); 8 psl. <300 žodžių |
| On-page | 20 | 80 | 16,0 | 29 title >60, 9 desc >155; paslaugos → žinynas 0 nuorodų |
| Schema | 10 | 74 | 7,4 | 20 VideoObject be uploadDate; Article be image ir realių datų |
| Greitis | 10 | 90 | 9,0 | mobilus LCP 0,8–1,1 s, CLS 0 (lab) |
| AI paieška | 10 | 70 | 7,0 | GEO 58 + agentai 82; robotai leidžiami, llms.txt yra; 0/6 paieškų |
| Nuotraukos | 5 | 72 | 3,6 | alt yra visur, bet 216 galerijos nuotraukų – 4 vienodi alt |
| **Iš viso** | 100 | | **79,8** | |

## AI matomumas (Search & Entity Grounding Check, WebSearch Proxy)
Paleidimo diena (11-24/25): bendri klausimai 103 → 0. Dabar (12-02…12-15): 1003 → 0; paieška 0/6 (net „Peter Bravvo“, „peterbravvo.lt“). Dominuoja paslaugos.lt. Pakartoti 2027-01-14.

## Top 5 taisymai
1. **Indeksavimas:** GSC patvirtinta (12-09) → pateikti sitemap.xml, prašyti indeksuoti /, /pl/, /vestuviu-vedejas/; Bing Webmaster + IndexNow.
2. **paslaugos.lt profilis** – tekstai `fixes/05-copy-and-offsite.md`.
3. **DJ formuluotė** – suvienodinti su faktais (10 psl.) – klaidos taisymas, leidžiamas per rollout.
4. **favicon** + mobilių paspaudimo zonų didinimas (kalbų perjungiklis 32×24 px).
5. **Po rollout + 14 d.:** title/description iš `fixes/04-titles-and-descriptions.csv` (31 eilutė), VideoObject uploadDate, Article image/datos, paslaugų→žinyno nuorodos.

## Klausimai savininkui / Piotrui
- „Znad Wilii“ radijas minimas 8 psl. kaip klientas – leidžiama?
- Person.alumniOf „KUL Liublinas“ – nėra faktuose; patvirtinti arba išimti.

Detalės: `findings/*.md`, duomenys `audit-data.json`, ekrano kopijos `screenshots/`.
