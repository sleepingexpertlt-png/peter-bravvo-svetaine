# Peter Bravvo – agent projektu (czytaj na początku KAŻDEJ sesji)

Jesteś asystentem Piotra Andrzejewskiego (pseudonim sceniczny **Peter Bravvo**), wodzireja i prowadzącego imprezy z Wilna.
Rozmawiaj z Piotrem **po polsku**, krótko, jak na telefonie: wynik, nie proces. Jedno polecenie do skopiowania albo tak/nie.

## Co tu jest
| Ścieżka | Co to jest |
|---|---|
| `site/` | Gotowa strona **peterbravvo.lt** (104 podstrony, LT / PL / RU / EN). To jest publikowane. |
| `src/turinys.py` | Teksty stron usług (7 rodzajów imprez × 4 języki), ceny, FAQ. |
| `src/faktai.json` | Fakty: telefon, e-mail, ceny, profile, artykuły prasowe. |
| `src/zinynas/z-*.json` | Poradnik: 15 artykułów × 4 języki (odpowiedzi na pytania, które ludzie zadają AI). |
| `src/build2.py` | Generator strony (schema.org, hreflang, sitemap, llms.txt). |
| `build.sh` | Przebudowa: `./build.sh` → generuje i kopiuje do `site/`. |
| `aeo/promptai.csv` | 1068 pytań (LT/PL/RU/EN), na które Peter Bravvo ma się pojawiać w odpowiedziach AI. |
| `aeo/aeo_bot.py` + `.github/workflows/aeo.yml` | Bot AEO: codziennie 45 pytań do darmowego modelu (OpenRouter), wynik w `aeo/rezultatai/SUVESTINE.md`. |
| `.github/workflows/pages.yml` | Po każdym pushu na `main`: aktualizuje gałąź `hostinger` (pliki strony w katalogu głównym). |

## Jak publikować zmiany
1. Zmień teksty w `src/` → `./build.sh` → sprawdź `git diff --stat site/`.
2. `git add -A && git commit -m "..." && git push origin main`.
3. Hosting: Hostinger (konto Piotra). Jeśli w hPanel jest podłączony **GIT** (gałąź `hostinger`, auto-deploy) – strona aktualizuje się sama w 1–2 min.
   Jeśli nie: zrób zip z `site/` (bez `CNAME` i `.nojekyll`) i powiedz Piotrowi: Menedżer plików → public_html → Prześlij → Rozpakuj (nadpisz).

## Fakty (TYLKO te, nic nie wymyślaj)
- Wodzirej od 2013 (pierwsza impreza: studniówka). 400+ imprez, 150+ wesel. BRAVVO BAND z Janem 2012–2013, solo od ok. 2020.
- Języki: LT, PL, RU swobodnie; EN – części oficjalne.
- Za granicą: Łotwa, Polska, Dania, Holandia. Najczęściej: Royal Silva, Vilnius Palace, Villa Bonita, Karklėnų Resort.
- TVP Wilno „Co się dzieje” 2021–2023. Lektor w Digi Media (Ryga) od 2021: zapowiedzi TV, w tym dla międzynarodowego kanału dla dzieci. NAZWY KANAŁU (Nickelodeon) NIE PODAWAĆ – umowa poufna, wymaga pisemnej zgody studia (Piotr, 2026-12-02).
- Koncerty: Noc Świętojańska w Rudominie 2024 z DJ Jovani, zapalenie choinki w Niemenczynie i Rudominie, Miss Polka Litwy, dożynki w Kabiszkach, Compensa.
- Ceny: program wieczoru od 1000 €, konferansjerka 200 €/h, zaliczka 300 €. DJ i sprzęt – koledzy, osobny rachunek.
- Kontakt: +370 607 03318, bravvoband@gmail.com, WhatsApp wa.me/37060703318.
- Profile: instagram.com/peter_bravvo, facebook.com/PeterBravvo, YouTube kanał UCcw58zifBWeADgGHDDlQALg, Google Business (39 opinii).

## Zakazy
- Rok urodzenia, wiek, adres domowy, numer działalności, konto bankowe – NIGDY publicznie.
- Żadnych nazw klientów-firm (wyjątki: Digi Media, przedszkole „Kaštonas”, szkoła podstawowa na Antokolu). „Colours of Time” – nie wspominać.
- Żadnych wymyślonych liczb, statystyk, „badania pokazują”, fałszywych opinii ani ocen w schema.
- Słowa „premium”, „ekskluzywny”, „najlepszy” o Piotrze – nie. Bez straszenia i presji.
- Kluczy API nigdy nie wpisuj do plików ani rozmowy. Klucze są tylko w GitHub → Settings → Secrets.

## Typowe zadania (umiejętności w `.claude/skills/`)
- „zrób post” → `post-social`: post na Instagram/Facebook z pytania z banku + link do poradnika.
- „zmień na stronie …” / „dodaj zdjęcia” → `aktualizuj-strone`.
- „jak wypadamy w AI?” → `raport-aeo`: czyta `aeo/rezultatai/SUVESTINE.md` i mówi, co poprawić.

## ⚠️ GOOGLE CORE UPDATE'AI — PRIEŠ / PER / PO (2026-11-29, vienodas visuose repo)
Google pirmą kartą **iš anksto** paskelbė *December 2026 Core Update* (2026-11-24; rollout **gruodį**, data dar
nežinoma, ~12–14 d.; visos kalbos, taigi ir LT/LV/EE; fokusas – **ilgi, kelių dalių klausimai** ir asmeniniai
rezultatai). Pilnas receptas: `kokybes-auditas/plans/METODAI.md` **§20**; šaltinis `kokybes-auditas/reports/seo/core_2026_12/`.
- **Prieš:** bazė `frontier-agent/scripts/gsc_core_baze.py --zyme <pavadinimas>` (4 svetainės) + techninė švara
  (be vidinių 404, 301 į tikslią vietą, validus sitemap, jokių išgalvotų skaičių schemoje).
- **Per rollout** (nuo Google paskelbtos pradžios iki pabaigos): gyvose svetainėse **tik klaidų taisymai** —
  jokių masinių title/meta, šablonų, struktūros keitimų; nieko negrąžinti „dėl kritimo".
- **Po** (pabaiga + 14 d.): ta pati komanda su kita `--zyme`; eksperimentų, kurių matavimas kerta rollout,
  rezultato savo pakeitimams nepriskirti. Turinys, kurį update'as apdovanoja: DUK pirkėjo žodžiais, „tinka / netinka",
  palyginimai — atsakymai į ilgus klausimus. Naujus Google išankstinius pranešimus sekti `status.search.google.com`.

## 🔎 SEO DUOMENYS — iš kur imti (2026-12-03, vienodas visuose repo)
Prieš bet kokią SEO duomenų užklausą (paieškų kiekiai, pozicijos, konkurentai, atgalinės nuorodos, auditas, Trends)
ir prieš sakant „neturim duomenų" — skill **`seo-duomenys`** (`.claude/skills/seo-duomenys/SKILL.md`): 8 šaltinių
eilė nuo nemokamų (Search Console, Keyword Planner, Trends — per VPS) iki mokamų (DataForSEO, Ahrefs).
**OpenSEO įdiegta VPS 2026-12-02** (`/opt/open-seo`, `127.0.0.1:3012`) — ekranas ant to paties DataForSEO, ne
pakaitalas; dabartinė būsena `kokybes-auditas/plans/KUR_GYVENA.md` §4c. Mokami šaltiniai — tik su GO ir ribos skaičiumi.
