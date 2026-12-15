# Structured data (JSON-LD) – SEO auditas 2026-12-15

Įvertinimas: **74/100**

Parsinta visų 120 HTML failų, Google rich results reikalavimai pagal patvirtintą Google dokumentaciją (VideoObject, Event, Article, FAQPage, BreadcrumbList). Rich Results Test gyvai – nepatikrinta (neprieinama iš sandbox).

## Kas veikia gerai

- Visi 120 puslapių turi validų JSON-LD (0 parsinimo klaidų); vienas @graph, nuoseklūs @id: #person, #service, #website, #video-portret, puslapio #webpage / #faq / #article.
- Tipai: Person 120, ProfessionalService 120, WebSite 120, BreadcrumbList 116 (trūksta tik 4 kalbų pradžios – normalu), FAQPage 108, WebPage 104, Article 72, VideoObject 236 (be dublių vienetų: 15 unikalių), Service 32, Event 48 (16 puslapių × 3), AboutPage/ContactPage/CollectionPage/ProfilePage po 4.
- Jokių išgalvotų skaičių: aggregateRating/review nėra (kaip reikalauja taisyklė); kainos tik „nuo 1000 €“ (Service.offers.priceSpecification.minPrice=1000) ir ProfessionalService.priceRange „200–1000+ €“ – sutampa su faktai.json. FAQPage klausimai 100 % matomi puslapyje (0 neatitikimų). Balsų paslaugos (/diktorius) neturi offers – kaina „pagal tekstą“, nieko neišgalvota.
- Person turi sameAs (6), contactPoint su telefonu/el. paštu, knowsLanguage, subjectOf su spaudos šaltiniais, jobTitle; namų adreso, gimimo metų, ID – nėra (taisyklės laikomasi).

## Radiniai

### 1. [Medium] VideoObject be uploadDate: 20 egzempliorių (2 vaizdo įrašai)

**Įrodymai:** Iš 236 VideoObject 20 neturi uploadDate (Google privalomas laukas): CO SIĘ DZIEJE odc. 52 (youtube znb1ARwL58M) – 16 puslapių; Joninės Rudaminoje 2024 (yxIZjIzUVbc) – 4 puslapiai (/, /pl, /ru, /en). Dar 116 egz. be contentUrl ir duration (14 papildomų YouTube klipų turi tik embedUrl; thumbnailUrl yra) – Google toleruoja embedUrl, bet duration/contentUrl rekomenduojami.

**Rekomendacija:** Įrašyti tikras YouTube publikavimo datas (YouTube Studio / watch puslapis; šiame audite nepatikrinta – tik skaitymas be YouTube užklausų) į src/faktai.json ir build2.py; duration pridėti iš YouTube arba praleisti.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: python: visi VideoObject turi uploadDate

### 2. [Medium] VideoObject #video-portret visuose 120 puslapių, įskaitant puslapius be to vaizdo įrašo

**Įrodymai:** Portret własny vaizdo įrašas (mDnUXkfjIyk) pateiktas JSON-LD kiekviename iš 120 puslapių; straipsnyje /zinynas/kiek-kainuoja-vestuviu-vedejas jo identifikatorius pasikartoja 5× tik schemoje (iframe=0, matomo įterpimo nėra), t. y. schema aprašo turinį, kurio puslapyje nematyti – tai prieštarauja Google video gairėms. Taip pat uploadDate = 2026-04-20 ir duration PT5M: nepatikrinta (data vėlesnė nei TVP straipsnio ir spaudos šaltinių laikas; ar tai tikra įkėlimo data – nežinoma).

**Rekomendacija:** Video schemą dėti tik ten, kur vaizdo įrašas matomas (pradžia, /apie, paslaugų puslapiai); uploadDate/duration patikrinti pagal YouTube.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: VideoObject.embedUrl yra puslapio HTML kaip iframe/nuoroda

### 3. [Medium] Article datePublished = dateModified = build data (2026-11-25), 72 straipsniai

**Įrodymai:** Visi 72 Article turi datePublished 2026-11-25 ir dateModified 2026-11-25 (src/build2.py:494 BUILD_DATE). Nėra Article.image (72/72) – Google rekomenduojamas laukas. author ir publisher abu = #person (leistina, bet publisher geriau Organization arba išjungti).

**Rekomendacija:** Saugoti tikras datas straipsnio JSON; pridėti image (1200 px). Žr. content.md radinį „matomas autorius ir data“.

Darbo apimtis: Vidutinis · Paviršius: Codebase/CMS · Patikra: 72 Article turi skirtingas datePublished ir image

### 4. [Medium] Event: tik metų/mėnesio startDate, nėra endDate/eventStatus/image/description; performerIn #event-1..3 nuorodos be apibrėžimo 104 puslapiuose

**Įrodymai:** 3 Event (Joninės Rudaminoje 2024 startDate "2024-06", Kalėdų eglės įžiebimas Nemenčinėje 2019 startDate "2019", Miss Polka Litwy 2019 "2019"). Google Event rich result reikalauja pilnos startDate (YYYY-MM-DD) ir dalyvavimo formos; 48 Event trūksta endDate, eventStatus, image, description. Be to, Person.performerIn nurodo #event-1..3 visuose 120 puslapių, bet pačių Event mazgų yra tik 16 puslapių (/, /apie, 8 paslaugų) – 104 puslapiai turi nuorodą į neegzistuojantį @id. Tai praeities renginiai – rich result nesitikima, tai tik subjekto signalai.

**Rekomendacija:** Arba sumažinti iki Person.subjectOf (CreativeWork), arba pilnas Event su tikra data ir vieta; performerIn dėti tik ten, kur Event apibrėžtas.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: visi @id nuorodos išsprendžiamos viename @graph

### 5. [Low] Neišspręstos @id nuorodos: Article.isPartOf → žinyno indekso #webpage

**Įrodymai:** 72 straipsniai (/zinynas/*, /pl/poradnik/*, /ru/sovety/*, /en/guide/*) turi isPartOf: .../zinynas/#webpage (ir atitikmenys), bet to mazgo straipsnio puslapyje nėra (apibrėžtas tik indekso puslapyje). Tai leistina schema.org (nuorodos į kitą puslapį), Google nenaudoja; nepaklaidina.

**Rekomendacija:** Palikti arba pakeisti į {"@type":"CollectionPage","@id":…,"url":…} inline.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: -

### 6. [Low] ProfessionalService: nėra address / geo / openingHours / image; priceRange nestandartinis

**Įrodymai:** 120/120 ProfessionalService be address, geo, openingHours, image. Taip ir turi būti viešam adresui (namų adreso viešinti draudžiama); tai paslaugų (service-area) verslas, bet Google LocalBusiness rekomenduoja address – vietoj to naudoti tik areaServed (jau yra: Vilnius, Lithuania). priceRange „200–1000+ €“ – Google tikisi „€€“ arba skaitmenų intervalo; šis variantas prasmingas, bet nestandartinis. Pačios ProfessionalService.alternateName turi reklaminius šūkius („Svajonių vestuvių vedėjas“), kurie nėra vardai.

**Rekomendacija:** alternateName palikti tik tikrus vardus (Piotr Andrzejewski, Peter Bravo, Bravvo Band); šūkius į slogan/description. image – pridėti logotipą/nuotrauką. Neįrašinėti namų adreso.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: alternateName neturi šūkių

### 7. [Low] Person.knowsAbout – šūkiai, ne temos; jobTitle angliškai LT puslapiuose

**Įrodymai:** Person.knowsAbout turi 14 reikšmių, iš kurių 6 yra šūkiai („Svajonių vestuvių vedėjas“, „Vedėjas, kuris tampa draugu“, „Partneris renginių agentūroms“…). jobTitle visuose kalbų puslapiuose turi „TV presenter“, „Voice-over artist“ angliškai (LT/PL/RU puslapiuose). Tai silpnina subjekto (entity) aiškumą AI sistemoms.

**Rekomendacija:** knowsAbout = temos (vestuvių vedimas, įmonių renginiai, balso darbai, dvikalbis vedimas); jobTitle lokalizuoti kiekvienai kalbai.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: knowsAbout be šūkių

### 8. [Info] Service.offers nepilnas (be price)

**Įrodymai:** Service.offers: {priceCurrency:EUR, priceSpecification:{minPrice:1000}} – nėra price; Service nėra Google rich result tipas, todėl poveikio nėra; 4 balso paslaugų puslapiai offers neturi (kaina pagal tekstą – gerai).

**Rekomendacija:** Palikti. Jei norima Product snippet – netinka (paslauga, ne produktas).

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: -
