# On-page SEO (title, H1/H2, vidinės nuorodos, kalbos) – SEO auditas 2026-12-15

Įvertinimas: **80/100**

Title/description/H1 lentelė: raw/crawl-summary.json ir lokalus parsinimas site/. Perrašymai: fixes/04-titles-and-descriptions.csv.

## Kas veikia gerai

- Unikalumas: 120 puslapių = 120 unikalių title, 120 unikalių description, 120 unikalių H1; 0 trūkstamų; kiekvienas puslapis turi lygiai 1 H1 (crawl + lokalus patikrinimas).
- Kalbos ir hreflang: <html lang> sutampa su kelio prefiksu 120/120 (30 LT, 30 PL, 30 RU, 30 EN); kiekvienas puslapis turi 4 hreflang + x-default, savarankišką canonical su „/“ gale (120/120); hreflang abipusiai ir sutampa su sitemap (0 skirtumų).
- Nuorodų grafas: 0 našlaičių, 0 nutrauktų vidinių nuorodų, 0 nukreipimų grandinių (crawl: 121 URL, visi 200); gylis nuo kalbos pradžios ≤2 paspaudimai (LT: 14 puslapių 1 lygyje, 51 – 2, 54 – 3 per kalbų perjungiklį).
- Title dažniausiai tinkamo ilgio: 91 iš 120 ≤60 simb.; 111 iš 120 description ≤155; 0 description <70.

## Radiniai

### 1. [Medium] 29 title >60 simbolių, 9 description >155

**Įrodymai:** Title >60: LT 10, PL 6, RU 6, EN 7 = 29 puslapių. Blogiausi – pradžios puslapiai: / 83, /ru 81, /en 80, /pl 75; /pristatymu-konferenciju-vedejas 72; /ru/sovety/vedushchij-vilnyusskij-rajon 71; /pl/poradnik/wodzirej-rejon-wilenski 75 (description 184). Description >155: 9 (aukščiausi 190 /en/guide/event-host-vilnius-district, 184, 174, 170). SERP’e tai nukirpta, svarbiausia (marka, vieta, kaina) gali dingti.

**Rekomendacija:** Pritaikyti fixes/04-titles-and-descriptions.csv (31 eilutė, visi new_title ≤60, new_description ≤155, tik faktai iš faktai.json). Pradžios puslapiams pirmenybė.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: python: max(len(title))<=60 ir max(len(desc))<=155 site/ HTML

### 2. [Low] Paslaugų puslapiai nenurodo vietos (Vilnius) – tik vestuvių

**Įrodymai:** LT paslaugų title: „Vestuvių vedėjas Vilniuje – …“ (taip), bet /imoniu-renginiu-vedejas, /jubiliejaus-vedejas, /krikstynu-vedejas, /isleistuviu-vedejas, /diktorius – be vietos („… – Peter Bravvo“). Paieškos „renginių vedėjas Vilniuje“ tipo ketinimas. Pastaba: Core Update rollout metu masinių title keitimų vengti – taikyti tik 04 CSV (ilgio taisymai) arba po rollout pabaigos + 14 d. (CLAUDE.md Core Update taisyklė).

**Rekomendacija:** Po rollout įvertinti „… Vilniuje“ pridėjimą 5 LT paslaugų puslapiuose (ir atitikmenis PL/RU/EN); tik jei telpa ≤60.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: title turi „Vilni“/„Wilno“/„Вильнюс“/„Vilnius“

### 3. [Medium] Paslaugų puslapiai nenuorodo į žinyno straipsnius; straipsniai gauna 1 kontekstinę nuorodą

**Įrodymai:** Paslaugų/apie/kontaktų (40 per visas kalbas) puslapių nuorodų į straipsnius: 0. Kiekvienas iš 72 straipsnių turi 4 įeinančias nuorodas = žinyno indeksas + 3 kalbų perjungiklio nuorodos, t. y. 1 kontekstinė nuoroda kalbai. Iš straipsnio išeina po 3 nuorodas į kitus straipsnius ir 12 į paslaugas. Pradžios puslapis į žinyną veda 1 nuoroda (antraštės meniu „Žinynas“). Žinynas yra pagrindinis AI/ilgų klausimų turinys, todėl vidinis svoris per mažas.

**Rekomendacija:** Kiekviename paslaugų puslapyje bloką „Skaitykite daugiau“ su 3–4 susijusiais straipsniais (vestuvių → kiek kainuoja, kaip išsirinkti, tradicijos, vedėjas su DJ); straipsniuose po 3→5–6 susijusių nuorodų. Tai nauji tekstai nekeičia struktūros.

Darbo apimtis: Vidutinis · Paviršius: Codebase/CMS · Patikra: paslaugų puslapiai turi ≥3 nuorodas į straipsnius; straipsniai ≥4 įeinančios kontekstinės

### 4. [Low] Nuorodų „anchor“ tekstai: ilgi sujungti arba bendri

**Įrodymai:** Pradžios kortelių nuorodos yra vienas anchor su pavadinimu + aprašu + „→“ (pvz. „Pristatymai ir konferencijos Kai įmonė pristato produktą konferencijoje, parodoje…“ ~150 simb.). Bendri: „YouTube: Bravvo BAND →“ (40×), „Google“ (3 atsiliepimų nuorodos viename puslapyje, visi tekstas „Google“), „Daugiau apie šią šventę: Vestuvės →“ (10×/kalbą), „Sekite Piotrą“ (30×/kalbą), „Parašykite – atsakau tą pačią arba kitą dieną“ kaip H2 ir nuoroda. Aprašomų anchor nėra.

**Rekomendacija:** Anchor = paslaugos pavadinimas („Vestuvių vedėjas“), aprašas – už nuorodos teksto; atsiliepimų nuorodoms „Atsiliepimas: <vardas>, <renginys>“.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: anchor tekstų ilgis ≤60 ir be pasikartojančių „Google“

### 5. [Low] Šablono H2 yra CTA, ne temos antraštės

**Įrodymai:** Visuose 120 puslapių paskutiniai du H2: „Parašykite – atsakau tą pačią arba kitą dieną“ ir „Sekite Piotrą“ (ir atitikmenys PL/RU/EN). Tokie H2 neturi raktažodžių ir sunaikina antraščių konspektą (AI ekstraktoriai, ekrano skaitytuvai). Straipsniuose H2 skaičius 6–10 (gerai); paslaugų puslapiuose 7–9 iš kurių 4 identiški.

**Rekomendacija:** CTA ir socialinius blokus iš H2 pakeisti į <p class="h"> arba H3; paslaugų H2 su raktažodžiu.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: H2 sąrašas be „Sekite Piotrą“/„Parašykite…“

### 6. [Low] Hero paveikslėlis straipsniuose be alt

**Įrodymai:** Pvz. /zinynas/kiek-kainuoja-vestuviu-vedejas: <img src="../../foto/h/p33.webp" alt="" width="1000"> (alt tuščias; crawl images_missing_alt=0 nes tuščias laikomas dekoratyviu). Dekoratyvus tinka, bet Person schema pati naudoja tą pačią nuotrauką su caption „Renginių vedėjas Peter Bravvo“. Nepatikrinta ar visi straipsniai taip.

**Rekomendacija:** Jei nuotrauka reikšminga – alt „Peter Bravvo veda vestuves“ (be raktažodžių kimšimo); jei dekoratyvi – palikti.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: img alt netuščias ten, kur nuotrauka turinio dalis

### 7. [Info] Aprašomųjų puslapių (kontaktai) plonas turinys – normalu, bet be vietos duomenų

**Įrodymai:** /kontaktai 158, /pl/kontakt 161, /ru/kontakty 164, /en/contact 187 žodžiai. Be fizinio adreso (taip ir turi būti pagal taisykles – namų adreso viešinti negalima).

**Rekomendacija:** Palikti kaip yra; pridėti „Dirbu Vilniuje ir visoje Lietuvoje, vykstu į Latviją, Lenkiją…“ (faktas iš faktai.json/apie).

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: -
