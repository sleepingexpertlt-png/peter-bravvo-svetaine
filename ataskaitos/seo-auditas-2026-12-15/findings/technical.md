# SEO auditas peterbravvo.lt 2026-12-15 - technical (įvertis 88/100)

## Kas veikia

- robots.txt (200): Allow / visiems, AI robotai (GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended ir kt.) leidžiami, nurodytas Sitemap.
- sitemap.xml galioja (kind=urlset, valid=true): 120 URL, visi 120 nuskaityti, 0 neaplankytų, 0 našlaičių (raw/sitemap-discovery.json, raw/crawl-summary.json).
- Nuskaityta 121 puslapis, visi HTTP 200; 0 sugedusių vidinių nuorodų, 0 peradresavimo grandinių, 0 pasikartojančių title / description / H1.
- Kanoninis URL kiekviename iš 120 HTML puslapių yra savęs nuoroda su pasvirąja brūkšne; hreflang (lt/pl/ru/en + x-default) 120/120 puslapių, abipusiškumas patikrintas visiems (site/ kopija): 0 neatitikimų, 0 nukreipimų į neegzistuojantį puslapį.
- http:// -> https:// vienu 301 šuoliu (curl -sIL: 301, location https://peterbravvo.lt/); /vestuviu-vedejas -> /vestuviu-vedejas/ 301; vidinės nuorodos jau su pasvirąja brūkšne.
- Nėra noindex jokiame iš 120 puslapių; 404 puslapis turi noindex ir grąžina tikrą 404.
- Saugumo antraštės (2026-12-15 pakeitimas) gyvos: HSTS, X-Content-Type-Options nosniff, X-Frame-Options SAMEORIGIN, Referrer-Policy strict-origin-when-cross-origin, Permissions-Policy, CSP upgrade-insecure-requests - patikrinta /, /vestuviu-vedejas/, /pl/, /sitemap.xml, /llms.txt ir 404.
- Statinė svetainė: turinys (title, H1, schema) yra pačiame HTML, atvaizdavimo skirtumo tarp raw ir render nėra (raw/render.err tuščias). Schema tipai pagrindiniame: Event, Person, ProfessionalService, ProfilePage, VideoObject, WebSite.
- Yra llms.txt ir llms-full.txt.

## Radiniai

### 1. [Medium] Nėra favicon: /favicon.ico grąžina 404, <head> neturi rel=icon

- Įrodymai: curl -sI https://peterbravvo.lt/favicon.ico -> HTTP/2 404; grep '<link rel="...icon' site/index.html -> 0 rezultatų. Naršyklės kartoja užklausą kiekviename puslapyje, Google paieškos rezultatuose rodoma numatytoji piktograma.
- Rekomendacija: Sugeneruoti favicon.ico + 48x48 / 180x180 PNG (apple-touch-icon) ir pridėti <link rel=icon> į build2.py šabloną.
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: curl -sI https://peterbravvo.lt/favicon.ico grąžina 200 image/*; <link rel="icon"> yra index.html.

### 2. [Low] 29 iš 121 puslapių title ilgesnis nei 60 simbolių (didžiausias 83)

- Įrodymai: Crawl: title_len>60 - 29 puslapiai. Pagrindinis: 'Renginių vedėjas Peter Bravvo – vestuvės, įmonių ir šeimos šventės (LT, PL, RU, EN)' = 83 simb. Kiti ilgi: /en/guide/how-much-does-a-wedding-host-cost, /pristatymu-konferenciju-vedejas ir kt. Ilgi title SERP'e nukertami; ranka nepatikrinta, ar tai kenkia paspaudimams (GSC duomenų nėra).
- Rekomendacija: Trumpinti iki ~60 (pvz. 'Renginių vedėjas Peter Bravvo – vestuvės ir šventės'). SVARBU: gruodžio Core Update rollout metu masinių title keitimų neatlikti (CLAUDE.md) - atidėti iki pabaigos.
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: crawl-summary.json: skaičius pages[].title_len>60 sumažėja iki 0.

### 3. [Low] 7 puslapiai su meta description ilgesniu nei 160 simbolių (didžiausias 190)

- Įrodymai: Crawl: desc_len>160 - 7 puslapiai; trumpesnių nei 70 nėra.
- Rekomendacija: Sutrumpinti iki 150-160 simbolių (taip pat laukti po Core Update rollout).
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: pages[].desc_len>160 = 0.

### 4. [Low] Sitemap hreflang neturi x-default, nors puslapių HTML turi

- Įrodymai: sitemap.xml: grep -c x-default = 0; visų 120 puslapių <head> x-default yra (nukreipia į LT versiją). Signalai nesutampa tik formaliai; Google naudoja abu.
- Rekomendacija: Į sitemap <xhtml:link> pridėti hreflang="x-default" (build2.py).
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: grep -c x-default site/sitemap.xml = 120.

### 5. [Low] Silpnos HSTS ir CSP antraštės

- Įrodymai: HSTS max-age=15552000 (180 d.), be includeSubDomains/preload. CSP tik 'upgrade-insecure-requests' (nėra script-src/default-src, object-src, base-uri) - transport_check.py: hsts-weak, csp-weak. Tai informacinė nuolaida: svetainė statinė, bet naudoja YouTube nuotraukas ir Google Fonts, griežtas CSP reikalautų testavimo.
- Rekomendacija: Vėliau: HSTS 1 metai (31536000); CSP su default-src 'self' + leidžiami šaltiniai (fonts.googleapis.com, fonts.gstatic.com, i.ytimg.com, youtube-nocookie.com) - pirma Report-Only. Neblokuoti žmonių.
- Pastangos: Medium | Paviršius: Hosting/DNS
- Patikra: curl -sI | grep -i strict-transport / content-security-policy.

### 6. [Info] Slapukų juosta ir GA4 gyvoje svetainėje nėra įjungta gyvoje svetainėje (neaktyvi)

- Įrodymai: Gyvas HTML: 0 atitikmenų 'consent|cookie|slapuk'; /privatumas/ -> 404; Playwright: 0 position:fixed elementų visuose 6 patikrintuose rodiniuose. Priežastis repo: commit dd7077c - juosta generuojama tik kai src/faktai.json 'ga4_id' netuščias; šiuo metu tuščias (build baitas į baitą sutampa su gyvąja, 120 psl.). Todėl šiandienos 'juosta pridėta' realiai neveikia; saugumo antraštės (.htaccess) veikia.
- Rekomendacija: Tik informacija savininkui: juosta ir privatumo puslapis atsiras tik kai bus įrašytas GA4 matavimo ID. Prieš tai neskelbti kaip 'padaryta'. Įjungus - perpatikrinti CLS/LCP ir 124 puslapių sitemap.
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: curl -s https://peterbravvo.lt/ | grep -ci consent > 0 po ga4_id įrašymo.

### 7. [Info] www.peterbravvo.lt nepatikrintas

- Įrodymai: www.peterbravvo.lt nepasiekiamas iš sandbox tinklo: curl grąžina 000, transport_check.py - 'DNS resolution failed' / proxy 403 (agent-proxy: host neleistinas). Negalima teigti nei kad www peradresuojamas į apex, nei kad neveikia. Nepatikrinta.
- Rekomendacija: Patikrinti iš savininko kompiuterio: curl -sIL https://www.peterbravvo.lt/ ; jei DNS įrašo nėra - pridėti CNAME + 301 į apex.
- Pastangos: Low | Paviršius: Hosting/DNS
- Patikra: curl -sIL https://www.peterbravvo.lt/ -> 301 į https://peterbravvo.lt/.

### 8. [Low] 5 HTML puslapiai su <300 žodžių

- Įrodymai: Crawl thin_pages_under_300w: /diktorius (291), /en/contact (256), /kontaktai (219), /pl/kontakt (227), /ru/kontakty (229), /zinynas/renginiu-vedejas-vilniaus-rajone (280). Kontaktų puslapiams tai normalu; vilniaus-rajono vadovui verta papildyti. Dar viena 'nuskaityta' nuoroda /peter-bravvo.vcf (ne HTML, H1=0) - tai ne klaida.
- Rekomendacija: Papildyti /zinynas/renginiu-vedejas-vilniaus-rajone ir /diktorius ~100-200 žodžių DUK pirkėjo žodžiais (tik faktai iš faktai.json).
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: word_count>=300.
