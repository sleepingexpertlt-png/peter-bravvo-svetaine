# Peter Bravvo: ar užduotys aktualios ir ką išspausti matomumui AI atsakymuose
Užduotis `task-bravo-geo-aktualumas-ir-citavimas-001`. Parengta 2026-12-22. Tik skaitymas – gyvoje svetainėje nieko nekeista.

## Trumpai

Svetainė techniškai tvarkinga: **120 iš 120 sitemap adresų gyvai atsako 200**, saugumo antraštės veikia, AI botai
įleisti, llms.txt atiduodamas. Problema ne svetainėje. Du dalykai nuleidžia viską:

1. **Matavimas matuoja ne tai.** „0 % citavimo" iš 2362 patikrų – tai matavimo artefaktas, ne verslo faktas.
2. **Gyvuoja antra Piotro svetainė** – `bravvoband.mozello.lt` – su tuo pačiu telefonu, ir ji nenurodo į peterbravvo.lt.

---

## A. Matavimas: kodėl „0 % citavimo" nieko nesako

`aeo/aeo_bot.py` dokumentacijoje (eil. 7–10) parašyta juodu ant balto, kurie tiekėjai ką gali:

| Tiekėjas | Paieška internete | Grąžina šaltinius | Įjungtas? |
|---|---|---|---|
| Perplexity Sonar | **taip** | taip | ne (nėra `PERPLEXITY_API_KEY`) |
| OpenRouter `:free` modeliai | **ne** („be paieškos") | ne | **taip – vienintelis** |
| Groq llama-3.3-70b | **ne** („ką modelis žino") | ne | ne |

Laukas `cituotas` skaitomas iš atsakymo laukų `citations` / `annotations` (`aeo_bot.py` eil. 94–99). **Modelis be
paieškos tų laukų negrąžina niekada.** Vadinasi, `cituotas` šiuo metu struktūriškai visada lygus 0 – nesvarbu, kaip
gerai svetainė padaryta.

Dabartinė suvestinė (2026-12-22): 2362 patikros, `openrouter:nvidia/nemotron-3.5-super-vl:free`,
paminėta 44 (1 %), cituota 0 (0 %). Lentelė „Dažniausiai cituojami šaltiniai" tuščia – dėl tos pačios priežasties.

**Išvada:** keturias savaites matuojame klausimą, į kurį šis įrankis atsakyti negali. „Paminėta 1 %" irgi silpnas
rodiklis – jis matuoja tik tai, ar modelis prisimena vardą iš mokymo duomenų; žmogui, kurio nauja svetainė gyvuoja
~1 mėnesį, tai pavėluotas signalas.

### Ko pabandyta nemokamai ir kodėl nepavyko
- **Gemini** per `generativelanguage.googleapis.com` (raktas prijungtas prie aplinkos): HTTP 401,
  `API_KEY_SERVICE_BLOCKED` – raktas apribotas kitai paslaugai. Netinka.
- **Perplexity** – rakto nėra.
- **DataForSEO** (`api.dataforseo.com`) prijungtas, bet **mokamas**. Reikia savininko žodžio su riba.

---

## B. Ar užduotys aktualios (13 užduočių registre)

| Užduotis | Būsena | Vertinimas | Įrodymas |
|---|---|---|---|
| `task-bravo-geo-aktualumas-ir-citavimas-001` | in_progress | aktuali – ši | – |
| `task-bravo-analytics-security-001` | approved / in_progress | **aktuali, užstrigusi** | PR #3 sulietas 15.12; `ga4_id` main'e tuščias; gyvai 0 `gtag` → nuo 01.12 iki 22.12 nesurinkta nė dienos statistikos |
| `task-bravo-identity-backlinks-video-001` | in_progress | **aktuali**, bet prioritetai keistini | 1 etapas (sameAs) padarytas 26.11 (commit 33aaa3d); 2 ir 4 etapai laukia savininko |
| `task-bravo-band-resume-001` | awaiting_approval | **pasenusi / dubliuoja** | jos turinys („kas padaryta / kas toliau") dabar dengiamas šios užduoties; liko vienintelis klausimas – ar veikia Piotro paštas. Siūlau uždaryti |
| kitos 9 | done | aktualumo klausimo nekyla | – |

**Trūkstamų duomenų nėra nė vienoje.** Visos trys atviros užduotys laukia ne informacijos, o savininko veiksmų.

---

## C. Ką išspausti – pagal poveikį

| # | Veiksmas | Kur | Tikėtinas efektas | Reikia GO? |
|---|---|---|---|---|
| 1 | **301 iš `bravvoband.mozello.lt` į `peterbravvo.lt`** | Mozello paskyra | Didžiausias. Dabar dvi gyvos svetainės tam pačiam žmogui – AI ir Google mato suskaldytą tapatybę | **TAIP** (Piotro Mozello paskyra) |
| 2 | **Pataisyti matavimą**: nedidelė savaitinė imtis per tiekėją SU paieška | `aeo/aeo_bot.py` | Be to visi kiti veiksmai matuojami aklai | **TAIP + riba** |
| 3 | **GA4 ID** | analytics.google.com | Įjungia lankomumo statistiką; kodas jau main'e, ištestuotas | **TAIP** (1 žingsnis) |
| 4 | **Google Business Profile: laukas „svetainė"** → peterbravvo.lt (dabar instagram.com/peter_bravvo) | GBP | Stipriausias vietinio citavimo signalas; nemokama, ~2 min. | **TAIP** |
| 5 | Vestuvės Plius skelbimas 111829: nuoroda → peterbravvo.lt | vestuvesplius.lt | Vidutinis: nuoroda `rel="nofollow"`, autoriteto neperduoda, bet pataiso „kuri jo svetainė" | **TAIP** (siųsti laišką) |
| 6 | GSC duomenų bazė (prisijungta nuo ~12.01) | Search Console | Pamatyti, ar Google apskritai indeksuoja 120 psl. | ne, bet reikia prieigos |
| 7 | Patikrinti 34 katalogus iš `BACKLINKAI.md` (dofollow, sąlygos) | – | Vidutinis; dabar tinklas leidžia – galiu padaryti pats | ne |

### 1 punktas – įrodymai
`https://bravvoband.mozello.lt` → **HTTP 200**, antraštė „bravvoband - Pradžia", 31 KB.
Jame yra tas pats telefonas **607 03318** ir vardas **Peter Bravvo**. `noindex` nėra, canonical rodo į save.
Nuorodos į peterbravvo.lt **nėra**. `www.bravvoband.mozello.lt` – sugedęs TLS sertifikatas (nepavyksta patikrinti).

Vestuvės Plius skelbime (111829) iki šiol: `Internete: https://www.bravvoband.mozello.lt` su `rel="nofollow"`,
plius `facebook.com/BravvoBAND` ir `instagram.com/bravvoband`. **peterbravvo.lt neminimas nė karto.**

---

## D. Techninė būsena (patikrinta gyvai 2026-12-22)

| Kas | Rezultatas |
|---|---|
| Sitemap adresai | **120 / 120 → HTTP 200**, vidinių 404 nėra |
| Saugumo antraštės | 5 iš 5 veikia (`nosniff`, `SAMEORIGIN`, `Referrer-Policy`, `Permissions-Policy`, HSTS) |
| robots.txt | 9 `Allow`, AI botai įleisti |
| llms.txt / llms-full.txt | abu 200 |
| Google Search Console | patvirtinimo žyma yra → prijungta (nauja nuo 01.12) |
| GA4 | **neveikia** – `ga4_id` tuščias |

CLAUDE.md §20 „prieš core update" techninės švaros sąlygos įvykdytos, išskyrus GSC bazės nuotrauką.

---

## Kam reikia savininko žodžio

1. **301 iš mozello į peterbravvo.lt** – ar darom?
2. **Mokamas matavimas.** DataForSEO `ai_optimization/.../llm_responses/live` ≈ **0,028 $ už klausimą**
   (matuota „Base 44" pokalbyje 12-22: 20 klausimų = 0,56 $). Siūlau **60 klausimų (po 15 kiekvienai kalbai)
   ≈ 1,70 $ už paleidimą**, kartą per savaitę ≈ **7 $ per mėnesį**. Reikia žodžio ir ribos.
3. **GA4 ID** – vis dar laukia nuo 01.12.
