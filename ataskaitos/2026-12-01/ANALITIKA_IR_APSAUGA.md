# Analitika, slapukai ir apsauga – peterbravvo.lt
Užduotis `task-bravo-analytics-security-001`. Parengta 2026-12-01.

**Trumpai:** 1 blokas (analitika + slapukų juosta) **parašytas ir ištestuotas**, bet dar **neveikia gyvai** – trūksta
vieno dalyko, kurį gali padaryti tik savininkas: GA4 matavimo ID. 2 blokas – saugumo antraštės **paruoštos kelti**.
3 ir 4 blokai – statinėje svetainėje neįmanomi taip, kaip aprašyta; žemiau parašyta, kas vietoj to.

⚠️ Šioje sesijoje **nebuvo prieigos prie gyvos peterbravvo.lt** (tinklo politika neleidžia šio domeno, DNS neatsiliepia).
Todėl viskas patikrinta tik vietoje (sugeneruota svetainė + naršyklė). Gyvai niekas nepakeista.

---

## 1 blokas – analitika ir slapukai

### Ką turi lamele.lt ir sleepingexpert.lt (patikrinta gyvai 2026-11-30/12-01)

| Svetainė | Kas stovi |
|---|---|
| lamele.lt | Google Analytics 4 (`G-1GJD5DF2VE`) + Google Ads (`AW-18604129322`), `anonymize_ip:true`; slapukų juosta – savas skriptas `/se-consent.js` |
| sleepingexpert.lt | Google Analytics 4 (`G-QP6YK0X3DC`) + Google Ads (`AW-17088521826`) + Microsoft Clarity; `ads_data_redaction` |

Taigi namų standartas = **GA4 + Google Consent Mode v2**. Tai ir padaryta.

**Kodėl neperkeltas tas pats `se-consent.js`:** jis 38 KB, parašytas WordPress/WooCommerce svetainėms, siunčia sutikimo
žurnalą į `/api/consent` (peterbravvo.lt serverio dalies neturi) ir turi tekstus tik LT, LV, EE – o čia reikia LT, PL, RU, EN.
Todėl parašyta ta pati logika, tik mažesnė ir pritaikyta statinei svetainei.

### Kas padaryta

- **GA4 su Consent Mode v2.** Numatytoji būsena – `denied` visoms kategorijoms, `ads_data_redaction` įjungtas.
  Kol lankytojas nepaspaudžia „Sutinku“, `googletagmanager.com` **net nekviečiamas** ir slapukų nėra.
- **Slapukų juosta keturiomis kalbomis** (LT / PL / RU / EN), du mygtukai: „Sutinku“ / „Tik būtinieji“.
  Juosta atrodo kaip svetainė (naudoja tas pačias spalvas), mygtukai ≥44 px aukščio (mobiliam).
- **Paisomas GPC / Do Not Track.** Jei naršyklė sako „nenoriu sekimo“, juosta net nerodoma, o pasirinkimas
  įrašomas kaip „tik būtinieji“.
- **Sutikimas įsimenamas** slapuke `pb_consent` (12 mėn., `SameSite=Lax`, `Secure`). Daugiau jokių savų slapukų nėra.
- **Sutikimą galima pakeisti:** kiekvieno puslapio apačioje – nuoroda „Slapukų nustatymai“, ji atidaro juostą iš naujo.
- **Naujas puslapis „Privatumas ir slapukai“ keturiomis kalbomis** (`/privatumas/`, `/pl/prywatnosc/`,
  `/ru/konfidencialnost/`, `/en/privacy/`): kas tvarko duomenis, kokie slapukai, kiek laiko saugomi, kaip atšaukti
  sutikimą, teisės ir VDAI. Be išgalvotų faktų; be įmonės kodo, adreso ar gimimo metų.

### Jungiklis: kol nėra ID – svetainė nepakitusi

Viskas kabo ant vieno lauko `src/faktai.json` → `"ga4_id"`.

- `"ga4_id": ""` (dabar) – **negeneruojama nieko**: nei skaitliuko, nei juostos, nei privatumo puslapių, nei nuorodos
  apačioje. Patikrinta: sugeneruota svetainė baitas į baitą sutampa su ta, kuri dabar gyva (120 puslapių, 0 skirtumų).
- `"ga4_id": "G-XXXXXXXXXX"` – atsiranda viskas (124 puslapiai).

### Patikrinta naršyklėje (Chromium, vietinė kopija, test ID `G-TESTAS000`)

| Patikrinimas | Rezultatas |
|---|---|
| LT / PL / RU / EN prieš sutikimą | 0 kreipinių į Google, 0 slapukų, juosta matoma ✅ |
| „Sutinku“ | GA4 užsikrauna (`googletagmanager.com/gtag/js?id=…`), slapukas `pb_consent=v1-yes` ✅ |
| „Tik būtinieji“ | 0 kreipinių į Google, slapukas `pb_consent=v1-no` ✅ |
| GPC / Do Not Track įjungtas | juosta nerodoma, 0 sekimo ✅ |
| Antras apsilankymas po sutikimo | juostos nebėra, sekimas veikia ✅ |
| „Slapukų nustatymai“ apačioje | juosta atsidaro iš naujo ✅ |

Juostos nuotrauka: `ataskaitos/2026-12-01/slapuku-juosta-lt.png`.

### Ko reikia iš savininko (be to neveiks)

1. Google Analytics (analytics.google.com) → susikurti **naują GA4 paslaugą (property) peterbravvo.lt** ir nusikopijuoti
   matavimo ID, kuris atrodo `G-XXXXXXXXXX`.
   ⚠️ Negalima naudoti lamele.lt ar sleepingexpert.lt ID – sumaišytųsi tų svetainių statistika.
2. Įrašyti jį į `src/faktai.json` eilutėje `"ga4_id": ""` → `"ga4_id": "G-XXXXXXXXXX"`.
3. `./build.sh` → `git commit` → `git push` (arba paprašyti manęs – tai vienas pakeitimas).

> GA4 matavimo ID **nėra slaptas raktas** – jis matomas kiekvienos svetainės kode (pvz., lamele.lt ID matyti lentelėje
> aukščiau). Todėl jis gali gulėti repozitorijoje. Slapti dalykai (API raktai) ir toliau tik GitHub Secrets.

---

## 2 blokas – apsauga

**Savininko taisyklė, kurios laikytasi:** žmonių neblokuoti. Niekas, kas čia padaryta, negrąžina 403 ar 404 tikram
lankytojui. Robotams draudimas reiškiamas `robots.txt`, ne klaidos kodu.

### Padaryta ir paruošta kelti: saugumo antraštės (`site/.htaccess`)

| Antraštė | Ką duoda |
|---|---|
| `X-Content-Type-Options: nosniff` | naršyklė neatspėlioja failo tipo |
| `X-Frame-Options: SAMEORIGIN` | svetainės nepavyks įdėti į svetimą rėmelį (clickjacking) |
| `Referrer-Policy: strict-origin-when-cross-origin` | į svetimas svetaines nusiunčiamas tik domenas, ne visas adresas |
| `Permissions-Policy` | puslapis neprašo kameros, mikrofono, vietos, mokėjimų |
| `Strict-Transport-Security: max-age=15552000` | 180 d. tik per https |

Viskas apgaubta `<IfModule mod_headers.c>`, tad jei serveris šio modulio neturėtų, nieko neatsitiktų (ne 500).
**Nepatikrinta gyvai** – reikės patikrinti po įkėlimo (žr. „Kas liko“).

### Ko statinėje svetainėje padaryti NEĮMANOMA (ir kodėl)

peterbravvo.lt – statiniai HTML failai Hostinger'yje. Serverio pusėje nieko nesisuka: nėra PHP, nėra duomenų bazės,
nėra WordPress. Todėl:

- **Wordfence netinka** – tai WordPress įskiepis, o WordPress čia nėra.
- **Honeypot, kuris „užrašo“ botą,** reikalauja serverio, kuris tą įrašą priimtų. Statinis puslapis gali nebent
  pranešti per GA4, o botai dažniausiai nevykdo JavaScript – t. y. pagautų tik nedidelę dalį. Paruošta, bet
  **sąmoningai neįdėta** (žr. žemiau).
- **Rate-limit formoms** – formos, kuri siųstų duomenis, svetainėje nėra; kontaktas yra telefonas, el. paštas ir
  WhatsApp nuorodos. Riboti nėra ko.

### Kas lieka savininkui (Hostinger hPanel, ne iš kodo)

1. **hPanel → Saugumas / Security:** įjungti Hostinger ugniasienę ir „Bot protection“, jei yra pasirinkime.
   Tai serverio lygmuo – tik ten galima riboti skenerių srautą.
2. **hPanel → Statistika / Access logs:** ten matyti VISI kreipiniai, įskaitant botus, kurie nevykdo JavaScript.
   Tai vienintelė vieta, kur matomi robotai, kurių GA4 nemato.

### Kodėl honeypot neįdėtas dabar

Honeypot reiškia paslėptą nuorodą visuose 120 puslapių. `CLAUDE.md` §20 sako: per Google core update'o rollout'ą
gyvoje svetainėje daryti **tik klaidų taisymus**, jokių masinių šablono pakeitimų. *December 2026 Core Update*
paskelbtas, rollout – gruodį, tiksli data nežinoma, o `status.search.google.com` iš šios sesijos nepasiekiamas.
Paslėptos nuorodos visuose puslapiuose per rollout'ą – rizika be aiškios naudos (žr. aukščiau: pagautų tik JS botus).
Siūlymas: grįžti prie to po rollout'o pabaigos, jei savininkas vis tiek norės.

---

## 3 blokas – uždaras įėjimas į statistiką

Užduotyje prašyta: nevieša įėjimo puslapis + 2FA arba IP-whitelist + administravimo skydelis su statistika.

**Statinė svetainė tikro prisijungimo neturi ir negali turėti** – nėra serverio dalies, kuri tikrintų slaptažodį.
Bet koks „prisijungimas“ JavaScript'u būtų apgaulė: slaptažodis gulėtų puslapio kode.

**Kas iš tikrųjų atsako šį poreikį:**

- **Statistikos skydelis = analytics.google.com.** Jis jau yra uždaras: tik savininko Google paskyra, o Google
  paskyroje galima (ir vertėtų) įjungti 2FA. Trečios šalies skydelio statyti nereikia – jis būtų silpnesnis.
- **Jei vis tiek norisi nuorodų rinkinio savame domene:** Hostinger hPanel turi „Apsaugoti katalogą slaptažodžiu“
  (`.htpasswd`). Tada tas vienas katalogas prašo slaptažodžio (HTTP 401) – ir tik jis. Joks tikras lankytojas to
  adreso nelanko, tad savininko taisyklė nepažeidžiama. Tai daroma hPanel'yje, ne iš repozitorijos.

---

## 4 blokas – paštas

Užduotyje teisingai pasakyta, kad pašto nereikia įdėti į svetainę. Lieka: iš uždaros vietos nuoroda į webmail.

**Užstrigo:** reikia žinoti, kuris pašto serveris aptarnauja peterbravvo.lt (MX įrašai). Iš šios sesijos DNS
neatsiliepia ir domenas neprieinamas, tad **patikrinti negaliu ir spėlioti neketinu**.

Kas tai atsakytų: hPanel → El. paštas (ten matyti, ar paštas apskritai įjungtas šiam domenui) arba
hPanel → DNS → MX įrašai. Žinant tai, nuoroda į webmail yra vienos eilutės darbas.
Taip pat verta žinoti: `faktai.json` kontaktinis paštas yra `bravvoband@gmail.com` (Gmail), o ne @peterbravvo.lt –
gali būti, kad pašto prie domeno išvis nėra, ir tada šis blokas nereikalingas.

---

## Kas liko (po eilės)

| # | Kas | Kas daro |
|---|---|---|
| 1 | Sukurti GA4 paslaugą peterbravvo.lt, duoti `G-XXXXXXXXXX` | savininkas / Piotras |
| 2 | Įrašyti ID, perstatyti, kelti | agentas (1 pakeitimas) |
| 3 | Po įkėlimo patikrinti gyvai: `curl -I https://peterbravvo.lt/` → ar yra saugumo antraštės; ar juosta rodoma; ar prieš „Sutinku“ nėra GA kreipinių | agentas, kai bus tinklo prieiga |
| 4 | hPanel: ugniasienė / bot protection; access logs | savininkas |
| 5 | Google paskyros 2FA (statistikos skydelio apsauga) | savininkas |
| 6 | MX įrašai → webmail nuoroda, arba išvada „pašto prie domeno nėra“ | savininkas pasako, agentas padaro |
| 7 | Honeypot – spręsti po core update'o rollout'o | savininkas |
