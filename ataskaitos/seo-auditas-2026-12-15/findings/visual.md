# SEO auditas peterbravvo.lt 2026-12-15 - visual (įvertis 75/100)

## Kas veikia

- Ekrano kopijos: screenshots/{home,vestuviu,pl}-{desktop,mobile}-atf.png. Skaitomumas geras, tamsus fonas, didelis kontrastas, 390 px plotyje nėra horizontalaus slinkimo (scrollWidth=viewport visuose 6 rodiniuose).
- viewport meta nurodytas; kūno šriftas 16 px mobiliu / 17 px desktop; 0 elementų su <12 px tekstu.
- Pagrindiniai CTA mygtukai (Skambinti, WhatsApp, Užklausa datai) pakankamo dydžio, matomi viršutinėje dalyje mobiliame.

## Radiniai

### 1. [Medium] Nedideli paspaudimo taikiniai mobiliu: 30-31 iš 56-63 elementų <44 px

- Įrodymai: iPhone 13 emuliacija (390x664): / - 31 iš 63 taikinių mažesni nei 44 px. Svarbiausi: kalbų perjungiklis LT 32x24, PL 33x24, RU 36x24, EN 35x24 px; nuoroda 'Peter Bravvo' (logotipas) 139x18; 'Google' nuorodos 42x18 (x3); 'Pereiti prie turinio' 131x26; kategorijų nuorodos 36 px aukščio. Pagal WCAG 2.2 (2.5.8) minimumas 24x24 - kalbų perjungiklis ties riba, kitos nuorodos 18 px - žemiau. Duomenys: raw/visual.json.
- Rekomendacija: Padidinti kalbų perjungiklio ir logotipo nuorodos paspaudimo zoną iki min. 44x44 (padding), 'Google' nuorodoms - min-height 44 px.
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: visual.json: smallCount <10 mobiliu; kalbų perjungiklis >=44x44.

### 2. [Low] Daleles (balionai, konfeti) dengia tekstą ir kalbų perjungiklį

- Įrodymai: Ekrano kopijose home-desktop-atf.png ir home-mobile-atf.png: balionai ir konfeti kerta antraštę, pastraipą ir mobiliame - mėlynas balionas uždengia 'EN' kalbos perjungiklį (390 px). <canvas class=globe> turi pointer-events:none, tačiau canvas class=scene turi pointer-events:auto (z-index -2) - po turiniu, todėl paspaudimų neblokuoja. Tai dekoratyvinė animacija; skaitomumui įtaka maža, bet matoma vienkartinėse ekrano kopijose.
- Rekomendacija: Mobiliame sumažinti dalelių skaičių arba nepiešti virš antraštės zonos; prefers-reduced-motion palaikymas - nepatikrintas.
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: Vizualus patikrinimas: EN perjungiklis neuždengtas.

### 3. [Low] Dubliuotas tekstas 'atsiliepimų Google Google atsiliepimai'

- Įrodymai: home-desktop-atf.png: '39 atsiliepimų Google  Google atsiliepimai →' - 'Google' pasikartoja du kartus eilutėje.
- Rekomendacija: Sutrumpinti iki '39 atsiliepimai Google' + viena nuoroda.
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: Vizualiai ir H1 srities tekstas.

### 4. [Info] Slapukų juosta gyvoje svetainėje nerodoma - užstojimo patikrinti negalima

- Įrodymai: Playwright: 0 position:fixed elementų, gyvas HTML be 'consent'. Žr. technical findings (ga4_id tuščias). Užstojimo (obstruction) patikra nepatikrinta - juostos nėra.
- Rekomendacija: Po GA4 įjungimo pakartoti: patikrinti, kad juosta nedengia CTA ir nesukelia CLS.
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: Ekrano kopija po ga4_id įrašymo.

### 5. [Info] Tekstas ant tamsios hero nuotraukos: kontrastas nematuotas

- Įrodymai: Vizualiai antraštė ir pastraipa skaitomi, tačiau WCAG kontrasto santykis ant nuotraukos fono nesumatuotas (nepatikrinta).
- Rekomendacija: Patikrinti su axe/Lighthouse a11y.
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: Lighthouse accessibility >=90.
