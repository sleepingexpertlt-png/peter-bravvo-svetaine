# Search Experience (SXO) – peterbravvo.lt (2026-12-15)

**Balas: 50/100**

## Kas veikia
- Vestuvių puslapis struktūruotas: Ką gausite → atsiliepimai → kainos → procesas → DUK → forma
- Aiškios kainos 'nuo' ir avansas (ko dauguma katalogo vedėjų neturi)
- Keturių kalbų versijos kiekvienam intent'ui

## SERP puslapių tipų neatitikimas – „vestuvių vedėjas Vilnius" (iš 12-15 paieškos snippet'ų, ne tikros Google SERP)
Rezultatų tipai: (1) **katalogai / kategorijų puslapiai** paslaugos.lt (vedėjų sąrašai, miestų ir rajonų puslapiai, užklausų lentos) – dominuoja; (2) agregatoriai/planavimo platformos (planning.wedding, iapwo.org); (3) pavieniai vedėjų profiliai kataloguose (paslaugos.lt/…-hr119, er522, er143); (4) nesusiję turinio puslapiai. **Asmeninių vedėjų svetainių snippet'uose nėra** – taigi peterbravvo.lt (asmeninė svetainė, „paslaugos puslapis") konkuruoja ne tuo formatu: ieškotojas mato sąrašą su palyginimu. Išvada: pirmas žingsnis – būti kataloge (profilis), antras – kad asmeninis puslapis atsakytų į „palyginimo" intent (kaina, kalbos, laisva data).

## User stories
1. Pora Vilniuje, mišrios tautybės svečiai: „Noriu vedėjo, kuris vestų lietuviškai ir lenkiškai, kaina ir ar laisva mano data."
2. Lenkiškai kalbančios šeimos mama: „Szukam wodzireja na wesele w Wilnie, po polsku, ile to kosztuje."
3. Įmonės administratorė: „Reikia konferansjė kalėdiniam vakarėliui 80 žm., LT/EN, kaina už valandą."
4. Rusakalbis jubiliejaus šeimininkas: „Ведущий на юбилей, русский + литовский."
5. Renginių agentūra: „Partneris vedėjas, greitas pasiūlymas."

## Personų vertinimas (iš HTML turinio; ne vartotojų testas) 0–10
| Persona | Pagrindinis | Vestuvių (/vestuviu-vedejas/) |
|---|---|---|
| Pora (LT) | 7 – H1 „vedėjas", kalbos, 400+/150+, WhatsApp | 8 – „Ką gausite", atsiliepimai (citatos su vardais, Google nuoroda), kainos, procesas, DUK, forma |
| PL šeima | 7 (/pl/) | 7 – PL vestuvių puslapis yra; trūksta PL atsiliepimų kiekio? (yra PL citata) |
| Įmonė | 6 – nukreipia į /imoniu…, bet aiškaus 'agentūroms' bloko pagrindiniame neradau | – |
| Rusakalbis | 6 | – |
Slaptos spragos: nėra „laisvų datų" eilutės (11-26 auditas), nėra paketų (vedėjas+DJ), nėra video/nuotraukų su realių vestuvių šeimomis (auditas), „ką sako klientai" – tik 3 citatos, nėra agreguoto 39 atsiliepimų GBP matymo (neįrašyta schema – teisinga). Nėra „palyginimo su kitais vedėjais" bloko (SERP formatas to tikisi): pvz. „Kuo skiriuosi: 4 kalbos, TVP Wilno, kaina nuo 1000 € be DJ".

## Radiniai

| # | Svarba | Radinys | Rekomendacija | Pastangos | Paviršius |
|---|---|---|---|---|---|
| 1 | high | **SERP formatas – katalogai; asmeninė svetainė nepasirodo** – Visose 6 paieškose dominuoja paslaugos.lt kategorijos ir profiliai; asmeninių vedėjų svetainių snippet'uose nėra. | Sukurti paslaugos.lt (ir kitų katalogų) profilius – tekstai paruošti fixes/05; svetainę laikyti 'galutiniu patikinimu' (linkas iš profilio). | M | Off-Site Accounts |
| 2 | medium | **Trūksta 'laisvos datos' ir paketų blokų** – Auditas 11-26 #3,#5; vestuvių puslapyje kainų blokas tik 3 punktai (programa/konferansas/avansas). | Po rollout: 'Vedėjas'/'Vedėjas + DJ (partneris, atskira sąskaita)' paaiškinimas; faktas iš faktai.json: DJ/technika – kolegos, atskira sąskaita; neišgalvoti paketų kainų. | M | Codebase/CMS |
| 3 | low | **Palyginamasis intent neatsakytas** – SERP vartotojas lygina; puslapis neturi 'Kaip išsirinkti vedėją' vidinės nuorodos į gidą (nepatikrinta). | Vidinė nuoroda iš vestuvių puslapio į /zinynas/kiek-kainuoja… ir dvikalbių vestuvių gidą. | S | Codebase/CMS |

### Patikros (verify_check)
1. paslaugos.lt/…-profilis egzistuoja ir turi nuorodą į peterbravvo.lt
2. vestuvių puslapyje yra eilutė apie datas WhatsApp
3. vestuvių puslapis linkuoja į abu gidus
