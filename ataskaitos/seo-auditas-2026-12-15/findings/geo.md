# GEO / AI paieškos matomumas – peterbravvo.lt (2026-12-15)

**Balas: 58/100**

## Kas veikia
- robots.txt sąmoningai leidžia GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, PerplexityBot, Google-Extended, Bingbot
- llms.txt + llms-full.txt, Lighthouse pass
- Turinys pasiekiamas be JS (~704 žodžiai)
- FAQPage, Person, ProfessionalService, VideoObject JSON-LD; hreflang 4 kalbos
- Vaikų TV kanalas svetainėje ir llms.txt nepavadintas (tik „tarptautinis vaikų TV kanalas“)

## 1. AI crawler prieiga (robots.txt) – išmatuota
`raw/robots.txt` + `agentic_check.py` (2026-12-15): `User-agent: *` Allow /; atskiros Allow grupės GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, PerplexityBot, Google-Extended, Bingbot. Paieškos robotai nė viename lygyje neblokuoti. Sitemap nurodytas. Content-Signal eilutės nėra (neprivaloma).

## 2. llms.txt
`/llms.txt` 200, 34 643 B (lokaliai 39 704 B failas), `/llms-full.txt` 200 (~256 KB). Lighthouse taisyklės: **pass**. Formato pastabos: 19 eilučių (spaudos sąrašas, ~132–150 eil.) po nuorodos neturi `:` – nuorodos pastabos neskaitomos. Pirmoje eilutėje – vienas pastraipos aprašas su faktais (400+ renginių, 150+ vestuvių, TVP Wilno 2021–2023, kainos). Vaikų TV kanalas nepavadintas – gerai. Pastaba: failas didelis; kaip citavimo šaltinis svarbesnis HTML puslapių turinys.

## 3. Cituojamumas (iš HTML)
- Be JS matoma ~704 žodžiai pagrindiniame (agentic_check: server-rendered pass).
- Kainos puslapyje yra tiesioginiai atsakymai (`/zinynas/kiek-kainuoja-vestuviu-vedejas/`: nuo 1000 €, 200 €/val., avansas 300 €) + FAQPage JSON-LD (Question/Answer) – tinkama citavimui.
- Trūksta: nepriklausomų patvirtinimų puslapyje prie skaičių (400+/150+ yra tik paties teiginys); atsiliepimai pavieniai citatomis su nuoroda į Google, bet **nėra AggregateRating schemoje** (teisingai – nepateikti išgalvotų; 39 atsiliepimų GBP skaičius tekste).
- Schema: Person + ProfessionalService + WebSite + VideoObject×8 + FAQPage + BreadcrumbList; sameAs: IG×2, FB×2, YouTube×2, GBP share link. Nėra Wikidata/LinkedIn/paslaugos.lt sameAs.

## 4. Search & Entity Grounding Check (WebSearch, 2026-12-15, standard režimas, JAV paieška)
| # | Užklausa | peterbravvo.lt / Peter Bravvo rezultatuose? | Kas dominuoja |
|---|---|---|---|
| 1 | vestuvių vedėjas Vilnius (LT) | **Ne** | paslaugos.lt (užklausų ir kategorijų puslapiai), lrvalstybe.lt „Švogeriai LT", planning.wedding, iapwo.org, nesusiję (tv3, vilnius-events) |
| 2 | wodzirej Wilno wesele (PL) | **Ne** | Wikipedia (Wesele – pjesė/filmai), Tygodnik Wileńszczyzny PDF, Rocznik SNPL, nesusiję Varšuvos/Wrocławio rezultatai |
| 3 | Peter Bravvo renginių vedėjas (prekės ženklas) | **Ne (net pagal vardą)** | paslaugos.lt kiti vedėjai (Haroldas, Edmundas Kartanas), Pete Lazer, airbnb, saxton.com.au |
| 4 | ведущий на свадьбу Вильнюс русский польский литовский (RU) | **Ne** | paslaugos.lt užklausos, myfin.by, nashaniva, barynya.com (JAV tamada) |
| 5 | wedding host Vilnius multilingual MC Polish Russian Lithuanian (EN) | **Ne** | paslaugos.lt kito vedėjo profilis (LT/RU/EN, PL 5/10), iapwo.org (Vilnius officiant), theknot/weddingwire (JAV) |
| 6 | kiek kainuoja vestuvių vedėjas Vilniuje 2026 (kaina) | **Ne** | paslaugos.lt (blogas „renginių vedėjų kainos Lietuvoje", Vilniaus užklausos), kainos nuo ~100–500 € iki 900 € |
Išvada: **0/6**; sutampa su 12-02 (0/6) ir AI_MATOMUMAS 12-15 pakartojimu. Įrankio ribos: WebSearch yra JAV orientuota ir ne Google SERP – tai ne vietos pozicijų matavimas; rezultatai nurodo, kuriuos domenus AI su paieška mato. **Pakartoti: 2027-01-14** (+30 d.), po GSC patvirtinimo ir paslaugos.lt profilio.

## 5. Off-Site Entity Consistency matrica
Šaltinių tiesioginis atidarymas šioje sesijoje neįmanomas (WebFetch: wilno.uwb.edu.pl, paslaugos.lt – hostai neleidžiami; vestuvesplius.lt skelbimo URL – 404 spėtu keliu). Todėl stulpeliai „nepatikrinta" = nepatikrinta, ne „netinka".
| Šaltinis | Vardas | Telefonas | Svetainė | Statusas |
|---|---|---|---|---|
| Svetainė (JSON-LD / HTML) | Peter Bravvo; alt: Piotr Andrzejewski, Piotras Andžejevskis, Peter Bravo, Bravvo Band | +370 607 03318 | peterbravvo.lt | išmatuota |
| GBP „Peter Bravvo – renginių vedėjas (LT/PL/RU)" | pagal užduotį: Peter Bravvo | nepatikrinta | **2026-11-26 audite = instagram.com/peter_bravvo, ne svetainė** (AUDITAS.md); dabartinė būsena nepatikrinta | pusiau (senas duomuo) |
| YouTube @bravvoband5082 / UCcw58… | Bravvo Band (kanalas) | nepatikrinta | nepatikrinta | nepatikrinta |
| vestuvesplius.lt skelbimas 111829 | nepatikrinta | nepatikrinta | 2026-11-26: ves į senąjį mozello (AUDITAS.md) | senas duomuo |
| wilno.uwb.edu.pl (paskaita 2024-11-21) | „Peter Bravo" (viena v) – BACKLINKAI.md | – | be nuorodos (nepatikrinta dabar) | rašyba skiriasi |
| rudaminoskultura.lt, vrtic.lt, kurierwilenski.lt | Piotr Andrzejewski (Kurier Wileński, faktai: faktai.json) / vardas renginio puslapyje nepatikrintas | nepatikrinta | nepatikrinta | nepatikrinta |
| paslaugos.lt | profilio **nėra** (paieška nerado) | – | – | nėra |
Pagrindinė rizika: trys rašybos (Bravvo / Bravo / Piotr Andrzejewski / Andžejevskis) be vieno sujungiančio šaltinio (Wikidata / LinkedIn / paslaugos.lt) → AI negali susieti.

## Radiniai

| # | Svarba | Radinys | Rekomendacija | Pastangos | Paviršius |
|---|---|---|---|---|---|
| 1 | high | **peterbravvo.lt nerandama nė vienoje iš 6 paieškų (net pagal vardą)** – WebSearch 2026-12-15: 0/6 (LT, PL, RU, EN, vardas, kaina). Tas pats kaip 12-02. Dominuoja paslaugos.lt. | GSC (domeno) patvirtinimas + sitemap pateikimas, Bing Webmaster + IndexNow, 3–5 išorinės nuorodos (paslaugos.lt, UwB, GBP svetainės laukas). Pakartoti 2027-01-14. | M | Off-Site Accounts |
| 2 | medium | **Nėra vieno sujungiančio entiteto šaltinio (Wikidata/LinkedIn/paslaugos.lt)** – JSON-LD sameAs turi tik IG/FB/YT/GBP. Vardų variantai (Bravvo/Bravo/Andrzejewski/Andžejevskis) išsklaidyti; UwB puslapyje 'Peter Bravo'. | Pridėti paslaugos.lt profilį ir (kai bus 2+ nepriklausomi šaltiniai) Wikidata; po to papildyti sameAs. UwB prašyti pataisyti į 'Bravvo' ir pridėti nuorodą. | M | Off-Site Accounts |
| 3 | high | **GBP ir vestuvesplius.lt nuorodos vedė ne į svetainę (2026-11-26 duomuo)** – AUDITAS.md: GBP svetainė = Instagram, skelbimas 111829 → senas mozello. Dabartinė būsena nepatikrinta šioje sesijoje. | Patikrinti ir pakeisti į https://peterbravvo.lt (savininkas, ~2 min). | S | Off-Site Accounts |
| 4 | low | **llms.txt: 19 spaudos nuorodų be ':' pastabų** – agentic_check format_note_counts notes-without-colon: 19 (eil. ~132–150). Lighthouse pass, bet pastabos neskaitomos. | Generatoriuje (src/build2.py) formatuoti `- [t](url): aprašas`. | S | Codebase/CMS |
| 5 | medium | **Kainų ir faktų teiginiai be nepriklausomo patvirtinimo puslapyje** – '400+ renginių, 150+ vestuvių' tik savaime; spaudos nuorodos yra llms.txt, bet ne prie teiginių vestuvių puslapyje. | Prie vestuvių puslapio pridėti 'Spaudoje' eilutę su 2–3 faktai.json press nuorodomis (TVP Wilno, Kurier Wileński). | S | Codebase/CMS |
| 6 | info | **Citavimui tinkamas kainų/DUK turinys jau yra – bet AI jo nemato dėl indeksavimo** – FAQPage ir /zinynas/kiek-kainuoja-vestuviu-vedejas/ turi tiesioginį atsakymą; bot'as 1003 klausimai → 0 paminėjimų (AI_MATOMUMAS). | Nieko nekeisti turinyje (Google Dec 2026 core update rollout – tik klaidų taisymai); spręsti indeksavimą/nuorodas. | S | Codebase/CMS |

### Patikros (verify_check)
1. site:peterbravvo.lt Google'e ir GSC 'URL inspection' = indexed; paieška 'Peter Bravvo' rodo domeną
2. JSON-LD sameAs turi ≥1 nepriklausomą katalogą/enciklopediją; UwB puslapis turi 'Bravvo' ir href į peterbravvo.lt
3. GBP profilyje 'Svetainė' = https://peterbravvo.lt; skelbimo nuoroda atsidaro į peterbravvo.lt
4. agentic_check.py --json → llms.format_note_counts tuščias
5. vestuviu-vedejas/index.html turi <a> į wilno.tvp.pl ir kurierwilenski.lt
6. Po indeksavimo: pakartoti 6 užklausas, žr. recheck +30 d.
