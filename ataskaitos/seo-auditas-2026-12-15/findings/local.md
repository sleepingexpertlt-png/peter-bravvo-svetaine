# Vietinis SEO (GBP, NAP, citacijos) – peterbravvo.lt (2026-12-15)

**Balas: 60/100**

## Kas veikia
- Service-area modelis teisingas: svetainėje ir schemoje nėra viešo adreso
- Telefonas/vardas vienodi svetainėje, JSON-LD, llms.txt
- GBP 5.0 (39 atsiliepimai, pagal užduotį/faktai.json)
- Citatos su vardu, tipu, metais, nuoroda į Google

## GBP signalai (iš užduoties; GBP tiesiogiai neatidarytas – nepatikrinta)
„Peter Bravvo – renginių vedėjas (LT/PL/RU)", 5.0, kategorija „Renginių planuotojas", **service-area business, viešo adreso nėra**. faktai.json: 39 Google atsiliepimai; GBP nuoroda https://share.google/77jYsaOlVgeGzMrQu. Pastaba: kategorija „Renginių planuotojas" yra platesnė nei „Renginių vedėjas" (galimas papildomas kategorijų pasirinkimas – nepatikrinta, ar GBP leidžia šios srities kategoriją).

## NAP
- Vardas: Peter Bravvo (svetainė) = GBP pavadinimas; alt. vardai schemoje.
- Telefonas +370 607 03318: svetainė, JSON-LD (`telephone`), llms.txt – vienodas; GBP/katalogai nepatikrinta.
- Adresas: **nėra viešai – tai teisinga** (draudimas: adresas nevieši); JSON-LD ProfessionalService be `address`, su `areaServed`: Vilnius (City) + Lithuania (Country). Įvykių schemoje Event adresai tik renginių vietoms (pvz. Rudamina, Vilniaus rajonas) – ne vedėjo.

## Vietinė schema (išmatuota)
ProfessionalService: telephone, email, priceRange „200–1000+ €", areaServed (Vilnius, Lithuania), knowsLanguage ×4, sameAs ×7 (įsk. GBP share). **Nėra** AggregateRating/Review schemoje (teisinga: neišgalvoti/neperkelti Google ratingo; 39 atsiliepimai tik tekste), nėra `address`, `geo`, openingHours (SAB – nereikalauja). Rekomendacija: papildyti `areaServed` Vilniaus rajonu / Latvija, Lenkija, Danija, Olandija pagal faktus (renginiai užsienyje – faktai.json).

## Citacijos (nepatikrinta atidarant; remiantis ataskaitomis ir snippet'ais)
| Šaltinis | Būsena |
|---|---|
| paslaugos.lt | profilio nėra (paieška nerado) |
| vestuvesplius.lt (111829) | egzistuoja; nuoroda 11-26 vedė į mozello |
| wilno.uwb.edu.pl | paminėjimas 'Peter Bravo' be nuorodos (2024-11-21, DR 73) |
| kurierwilenski.lt, wilnoteka, l24.lt, vrtic.lt, vrsa.lt, TVP Wilno | straipsniai/renginių puslapiai (faktai.json press), nuorodų į svetainę nepatikrinta |
| Wikidata | nėra |
Atsiliepimai: 39 GBP (5.0); svetainėje 3 citatos su vardu, tipu, metais ir nuoroda; Vestuvių puslapyje – be schema Review (OK).

## Radiniai

| # | Svarba | Radinys | Rekomendacija | Pastangos | Paviršius |
|---|---|---|---|---|---|
| 1 | high | **GBP svetainės laukas – senas duomuo: Instagram vietoj peterbravvo.lt** – AUDITAS.md 2026-11-26. Dabartinė būsena nepatikrinta (GBP neatidarytas). | Savininkas: GBP → Info → Svetainė = https://peterbravvo.lt (UTM nereikia). | S | Off-Site Accounts |
| 2 | high | **Katalogų citacijų minimum: paslaugos.lt nėra, vestuvesplius nuoroda sena** – paslaugos.lt – pagrindinis LT kanalas visose paieškose, profilio nėra. | Registracija paslaugos.lt (savininkas, tekstai fixes/05); vestuvesplius.lt skelbimo nuoroda → peterbravvo.lt. | M | Off-Site Accounts |
| 3 | medium | **UwB paminėjime 'Peter Bravo' be nuorodos** – BACKLINKAI.md #1 (DR 73). | Laiškas redaktoriui (tik savininkui leidus) dėl pataisos ir nuorodos – juodraštis fixes/05. | S | Off-Site Accounts |
| 4 | low | **Vietinė schema be užsienio areaServed** – JSON-LD areaServed: Vilnius, Lithuania; faktai.json: Latvija, Lenkija, Danija, Olandija. | Papildyti areaServed (build2.py), po rollout. | S | Codebase/CMS |
| 5 | info | **GBP/YouTube/katalogų duomenys šioje sesijoje neatidaryti** – Tinklo ribos (paslaugos.lt, wilno.uwb.edu.pl neleidžiami). | Savininkas per 10 min peržiūri NAP trijuose šaltiniuose pagal matricą geo.md §5. | S | Off-Site Accounts |

### Patikros (verify_check)
1. GBP puslapyje 'Svetainė' rodo peterbravvo.lt
2. paslaugos.lt profilis ir vestuvesplius nuoroda gyvi
3. UwB puslapyje 'Bravvo' ir <a href=peterbravvo.lt>
4. JSON-LD areaServed turi 'Latvia','Poland'
5. matricoje nebelieka 'nepatikrinta'
