# Turinys ir E-E-A-T – SEO auditas 2026-12-15

Įvertinimas: **76/100**

Šaltiniai: site/ (120 HTML, lokaliai), src/faktai.json, crawl-summary.json. Skaičiai – iš parsinimo skripto; kur nėra įrodymo – „nepatikrinta“.

## Kas veikia gerai

- Kainos nuoseklios: svetainėje (120 HTML) yra tik trys eurų sumos – 1000 €, 200 €, 300 € – ir visos sutampa su src/faktai.json (price_evening 1000, price_hour 200, deposit_eur 300). Jokių kitų € sumų: 0. „400+“ renginių (46 puslapiai) ir „150+“ vestuvių (42 puslapiai) be nė vieno nesutampančio varianto.
- Vaikų TV kanalo pavadinimo svetainėje nėra: grep site/ ir llms.txt/llms-full.txt = 0 atvejų; visur formuluotė „tarptautinis vaikų TV kanalas“. Pavadinimas yra tik aeo/rezultatai/2026-11-28.csv (AI atsakymų žurnalas, nepublikuojamas, bet repo viešas – žr. radinį 8).
- Tikri patirties signalai: pirmas renginys 2013 m., TVP Wilno 2021–2023, Digi Media nuo 2021, 18 spaudos/vaizdo šaltinių /apie puslapyje ir Person.subjectOf, 3 tikri Google atsiliepimai su vardais ir nuoroda į visus 39 atsiliepimus (nuoroda visuose 120 puslapių).
- Atsakymas pirma: straipsniuose po H1 eina 40–60 žodžių „lead“ su atsakymu (pvz. kainų straipsnyje kaina nuo 1000 €, 200 €/val., 300 € avansas); 72/72 Article turi abstract; FAQPage 108 puslapiuose, 0 klausimų, kurių nėra matomame tekste. Skyriai „Tinka, jei / netinka, jei“ – tinka ilgų klausimų atsakymams.
- Skaitomumas geras: vid. sakinio ilgis straipsniuose LT 10,4, PL 11,3, RU 11,1, EN 13,3 žodžio. content_quality.py (heuristikos angliškos, indikatyviai): /vestuviu-vedejas 94, /apie 93, /diktorius 89, kainų straipsnis 84; AI-šablonų ir „filler“ rodiklis 0.
- Draudžiamų žodžių („premium“, „exclusive“, „ekskliuzyvus“) 0; „geriausi/najlepsz/best“ pasitaiko tik bendruose patarimuose (7+3+7+9 puslapių), ne apie Piotrą. Gimimo metų/amžiaus nėra.

## Radiniai

### 1. [High] DJ ir technikos formuluotė prieštarauja faktams: „mano komanda / savo komanda“ vs „patikimi kolegos“

**Įrodymai:** src/faktai.json / savininko faktai: DJ ir įranga – kolegos, atskira sąskaita. Paslaugų puslapiai taip ir sako („DJ ir įrangą rekomenduoju iš patikimų kolegų“, 13+ atvejų), bet 10 puslapių sako kitaip: /zinynas/kiek-kainuoja-vestuviu-vedejas („DJ, garsas ir šviesa – su mano komanda“), /en/guide/how-much-does-a-wedding-host-cost („my team“), /zinynas/vedejas-su-dj („savo komanda“), /en/guide/wedding-host-with-dj („his own team“, meta description), /pl/poradnik/wodzirej-z-dj („własnym zespołem“, meta description), /ru/sovety/vedushchij-s-dj („со своей командой“) ir keturi žinyno indeksai (/zinynas, /en/guide, /pl/poradnik, /ru/sovety). Tai klaidina pirkėją (kas atsakingas už DJ) ir keičia kainos supratimą.

**Rekomendacija:** Vienodinti visose 4 kalbose: „DJ ir technika – patikimi kolegos, atskira sąskaita“. Pataisyti src/turinys.py ir src/zinynas/z-*.json (vedejas-su-dj, kainos straipsniai), perbuildinti. Dalį meta description pataiso fixes/04 CSV (3 eilutės).

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: grep -rniE 'su mano komanda|savo komand|own team|my team|własnym zespołem|своей командой' site/ = 0

### 2. [Medium] /apie ir „apie“ meta aprašai: „Bravvo Band nuo 2013“ prieštarauja turiniui „2012“

**Įrodymai:** Meta description /apie, /pl/o-mnie, /ru/obo-mne, /en/about sako „Bravvo Band nuo/od/с/since 2013“, o to paties puslapio tekste: „2012 m., po savo vestuvių, su draugu Janu įkūrėme grupę BRAVVO BAND“; faktai: grupė 2012–2013, pirmas renginys 2013. 2013 yra pirmo renginio metai, ne grupės įkūrimo.

**Rekomendacija:** Meta aprašuose rašyti „Bravvo Band 2012–2013, pirmas renginys 2013“ arba „vedėjas nuo 2013“. 4 kalbos × 1 puslapis.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: grep -c 'nuo 2013\|od 2013\|since 2013\|с 2013' apie/index.html = 0

### 3. [Medium] Kliento pavadinimas „Znad Wilii“ svetainėje (nėra leistinų išimčių sąraše)

**Įrodymai:** Savininko taisyklė: klientų-firmų pavadinimų nerodyti; išimtys tik Digi Media, darželis „Kaštonas“, Antakalnio pradinė mokykla. „Znad Wilii“ (radijas) minimas 8 puslapiuose: /diktorius, /pl/lektor, /en/voice-over, /ru/diktor ir 4 žinyno straipsniuose apie įgarsinimą (src/zinynas/z-igarsinimas.json, src/turinys.py). Compensa (8 puslapiai) yra faktų sąraše prie koncertų, todėl čia nežymima. Ar yra Znad Wilii sutikimas – nepatikrinta.

**Rekomendacija:** Paklausti savininko (taip/ne). Jei ne – pakeisti į „lenkiškai kalbantis radijas“ ir perbuildinti.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: grep -rl 'Znad Wilii' site/ = 0 arba savininko „taip“

### 4. [Low] Išsilavinimas (KUL Liublinas, ekonomikos magistras) – nėra patvirtintų faktų sąraše

**Įrodymai:** /apie, /pl/o-mnie, /ru/obo-mne, /en/about (4 puslapiai) ir Person.alumniOf visuose 120 puslapių teigia: ekonomikos magistras, Liublino katalikiškasis universitetas (KUL). Šio fakto nėra src/faktai.json ir savininko faktų sąraše; spaudos šaltiniuose patvirtinimo nepatikrinau. Nepatikrinta.

**Rekomendacija:** Gauti savininko patvirtinimą; jei tiesa – įrašyti į faktai.json, kad faktas turėtų vieną šaltinį; jei ne – pašalinti iš teksto ir Person schemos.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: src/faktai.json turi 'education' arba teiginys pašalintas

### 5. [Medium] Straipsniuose nėra matomo autoriaus ir datos; Article datos – build data

**Įrodymai:** 72 straipsniai (18×4 kalbos): matomo „Autorius / Atnaujinta“ bloko 0. Schema: datePublished = dateModified = 2026-11-25 visiems 72 (src/build2.py:494 naudoja BUILD_DATE), t. y. kiekvieno build metu pasikeis, nors turinys ne. Google ir AI sistemos naudoja datą šviežumo vertinimui; netikra data silpnina E-E-A-T.

**Rekomendacija:** Laikyti tikrą publikavimo datą kiekvieno straipsnio JSON (z-*.json) ir rodyti matomai „Parašė Piotr Andrzejewski · atnaujinta <data>“; dateModified keisti tik keičiant tekstą.

Darbo apimtis: Vidutinis · Paviršius: Codebase/CMS · Patikra: 72 Article turi skirtingas datePublished ir matomą bylinę

### 6. [Medium] Plonesni puslapiai (<300 žodžių): balso paslaugos, rajono straipsniai, kontaktai

**Įrodymai:** Paslaugų puslapių (32) mediana 338 žodžiai, 8 puslapiai <300: /diktorius 206, /ru/diktor 215, /pl/lektor 217, /en/voice-over 229, /isleistuviu-vedejas 281, /ru/vedushchij-vypusknoj 293 ir kt. Straipsniai (72): 11 <300, trumpiausi – „Renginių vedėjas Vilniaus rajone“ 186 (LT) / 198 (RU) / 210 (PL) / 215 (EN) ir „Vedėjas su DJ“ ~220. Kontaktai 158–187 (normalu). Crawl: thin_pages_under_300w = 6 URL. Nors dalis žodžių yra bendras šablonas, unikalaus teksto čia dar mažiau.

**Rekomendacija:** Papildyti /diktorius (4 kalbos) 150–250 žodžių: kaip vyksta įrašas, terminai, pavyzdžiai, FAQ apie kainą; rajono straipsnį praplėsti renginių sąrašu (Rudamina, Nemenčinė, Kabiškės) su šaltiniais iš faktai.json press; nekurti naujų skaičių.

Darbo apimtis: Vidutinis · Paviršius: Codebase/CMS · Patikra: wc >=300 šiems 8+4 URL

### 7. [Medium] Paslaugų puslapių šablonas: ~30–40 % bendro teksto, identiški H2

**Įrodymai:** 8 LT paslaugų puslapių 5-žodžių šinglų Jaccard tarp porų 0,12–0,41 (didžiausia: /krikstynu-vedejas ↔ /koncertu-svenciu-vedejas 0,41; /vestuviu ↔ /jubiliejaus 0,39; /isleistuviu ↔ /koncertu 0,40). Tai ne dublikatai, bet visi puslapiai turi tuos pačius H2 („Ką gausite“, „Kainos“, „Kaip vyksta“, „Dažni klausimai“) ir tuos pačius blokus (kainos, 4 žingsniai, kontaktų forma). Tie patys 3 Google atsiliepimai kartojasi pradžios ir vestuvių puslapiuose. Du puslapiai (/pristatymu-konferenciju-vedejas ir /imoniu-renginiu-vedejas) dalijasi 0,39 – turinio persidengimas tarp „įmonių“ ir „pristatymų“.

**Rekomendacija:** Kiekvienam puslapiui 150+ žodžių tik jam būdingo turinio: tipiniai klausimai, programos pavyzdys (be išgalvotų skaičių), tinka / netinka. H2 pervadinti su raktažodžiu („Kiek kainuoja vestuvių vedėjas“). Rodyti skirtingus atsiliepimus pagal renginio tipą (tik tikrus).

Darbo apimtis: Vidutinis · Paviršius: Codebase/CMS · Patikra: Jaccard tarp paslaugų porų <0,30

### 8. [Low] Terminas „konferansas“ vs „konferansjė“ nenuoseklus LT

**Įrodymai:** Paslaugų puslapiuose ir 13 puslapių – „Konferansas 200 €/val.“; /zinynas ir 4 straipsniuose (pvz. /zinynas/kiek-kainuoja-vestuviu-vedejas meta description) – „konferansjė 200 €/val.“. Kaina ta pati, terminas skiriasi.

**Rekomendacija:** Pasirinkti vieną terminą (pvz. „vedėjo darbas valandomis (konferansas)“) ir naudoti visur.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: grep -rc 'konferansjė' site/ = 0 (arba atvirkščiai)

### 9. [Low] Kitų kalbų atsiliepimai ir šaltinių pavadinimai EN/RU/PL puslapiuose be vertimo

**Įrodymai:** Atsiliepimai (LT/PL originalai) ir YouTube pavadinimai rodomi originalo kalba visose kalbų versijose; /en turi 42 LT ir 13 PL specifinių raidžių, /en/about 52+20 (spaudos antraštės). Ar originalo blokai pažymėti lang atributu – nepatikrinta. Tai normalu citatoms, bet AI/ paieškos sistemoms geriau su lang atributu.

**Rekomendacija:** Pridėti lang="lt|pl" ant citatų ir šaltinių nuorodų; prie EN/RU pridėti trumpą vertimo eilutę.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: citatų elementai turi lang atributą

### 10. [Low] AI atsakymų žurnale (viešame repo) minimas vaikų TV kanalo pavadinimas

**Įrodymai:** aeo/rezultatai/2026-11-28.csv turi žodį, kurį CLAUDE.md draudžia viešinti (sutartis konfidenciali). Svetainėje (site/) jo nėra, bet peter-bravvo-svetaine yra viešas repo.

**Rekomendacija:** Pašalinti / užmaskuoti eilutę CSV ir peržiūrėti aeo_bot.py, kad promptų/atsakymų žurnale pavadinimo nebūtų (git istorija lieka – jei sutartis griežta, svarstyti istorijos valymą).

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: grep -rli '[vaikų TV kanalas]' . (be .git) = 0

### 11. [Info] AI citavimo parengtis: papildomi patobulinimai

**Įrodymai:** Jau yra: lead su atsakymu, FAQ, abstract, llms.txt, AI robotai leidžiami robots.txt. Trūksta: matomo „Trumpai“ bloko paslaugų puslapiuose (40–60 žodžių atsakymas „Kiek kainuoja / kokiomis kalbomis / kaip rezervuoti“) ir lentelės „kaina – kas įeina“ kaip tikros HTML lentelės (nepatikrinta ar yra).

**Rekomendacija:** Pridėti „Trumpai“ bloką ir kainų lentelę 8 paslaugų puslapiuose × 4 kalbos; naudoti tik faktai.json skaičius.

Darbo apimtis: Vidutinis · Paviršius: Codebase/CMS · Patikra: paslaugų puslapiuose yra <table> arba <dl> su kaina
