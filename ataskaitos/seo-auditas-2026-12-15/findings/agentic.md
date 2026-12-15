# Agentų pasirengimas – peterbravvo.lt (2026-12-15)

**Balas: 82/100**

## Kas veikia
- Visi 3 P0 pass (SSR, robots, AI grupės)
- llms.txt pass; 404 teisingi (ne catch-all)
- Semantiniai landmark'ai, vienas H1, lang atributai, aria-label video mygtukams
- Statinė svetainė – nėra JS priklausomybės turiniui

## Išmatuota (`agentic_check.py --json https://peterbravvo.lt/`, 2026-12-15)
Rezultatas: **6 pass / 0 fail / 4 info / 7 n/a iš 17 patikrų** (P0: 3/3 pass; P1: 3 pass, 2 info; P2–P3: info/n/a).
| Patikra | Būsena |
|---|---|
| server-rendered (704 žodžiai be JS) | pass |
| robots reachable, AI grupės | pass |
| llms.txt (Lighthouse) | pass (19 formato pastabų) |
| 404 elgsena (ne catch-all 200) | pass |
| Content-Signal | info – nėra |
| Markdown (Accept: text/markdown, .md, rel=alternate) | info – nėra |
| WebMCP (forma `mailto:` neanotuota) | info |
| /.well-known/: api-catalog, oauth-*, agent-card.json, ucp, ard.json | 404 – n/a (statinei vizitinei svetainei nereikalinga) |
`lighthouse_agentic.py` nepaleistas – trūksta Chromium → **nepatikrinta**.

## Prieinamumo semantika (iš HTML, ne išmatuota įrankiu)
Yra `<header>`, `<nav>`×2 (aria-label „Šventės", kalbos), `<main>`, `<footer>`, vienas `<h1>`, `lang` atributai (lt/pl/ru/en), „skip" nuoroda (`left:-9999px`; tikslas #f-lt-home – tai forma, ne turinys), video mygtukai su aria-label. Silpna: vestuvių puslapio hero `<img alt="">` (kitos galerijos nuotraukos turi alt); forma `action=mailto: method=post enctype=text/plain` – nepatikima be pašto kliento, WhatsApp alternatyva tik per JS (`data-wa`). Skaičius X/N prieinamumui neskelbiamas – nematuota.

## Radiniai

| # | Svarba | Radinys | Rekomendacija | Pastangos | Paviršius |
|---|---|---|---|---|---|
| 1 | medium | **Kontaktų forma – tik mailto/JS WhatsApp** – `<form action="mailto:bravvoband@gmail.com" method=post enctype=text/plain>`; WebMCP: 1 forma neanotuota; agentai be pašto kliento negali pateikti. | Palikti; pridėti matomą `tel:` ir `wa.me` nuorodas šalia formos (jei dar nėra visuose puslapiuose) ir `toolname`/`tooldescription` anotaciją – neprivaloma. | S | Codebase/CMS |
| 2 | low | **Hero nuotrauka su tuščiu alt** – `<img src=../foto/h/p33.webp alt="">` vestuvių puslapyje (LCP vaizdas). | Aprašyti alt: 'Renginių vedėjas Peter Bravvo' (kaip gale esančios galerijos). | S | Codebase/CMS |
| 3 | info | **Nėra Content-Signal ir markdown versijų** – Abu 'info', joks vartotojų agentas patvirtintai nenaudoja (įrankio pastaba). | Neprivaloma: `Content-Signal: search=yes, ai-input=yes, ai-train=no` – tik savininko sprendimas dėl mokymo; markdown – ne prioritetas. | S | Codebase/CMS |
| 4 | info | **Lighthouse agentic neišmatuotas** – Chromium nėra → nepatikrinta. | Paleisti ten, kur yra Chromium. | S | Hosting/DNS |

### Patikros (verify_check)
1. agentic_check → webmcp-form-annotations nebe 'info'; kontaktų puslapyje yra <a href="tel:+37060703318">
2. grep -c 'alt=""' site/vestuviu-vedejas/index.html = 0 (išskyrus dekoratyvines)
3. robots.txt turi Content-Signal eilutę (jei pasirinkta)
4. lighthouse_agentic.py grąžina rezultatą
