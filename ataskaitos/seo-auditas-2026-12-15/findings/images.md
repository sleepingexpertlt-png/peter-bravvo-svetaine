# SEO auditas peterbravvo.lt 2026-12-15 - images (įvertis 72/100)

## Kas veikia

- Visi 480 <img> (121 HTML failų site/) turi alt atributą (0 trūkstamų), visi turi width ir height (0 be dimensijų) - CLS apsauga.
- 360 iš 480 su loading=lazy; 120 hero su fetchpriority=high ir decoding=async (tinkamai - LCP vaizdas nelazy).
- Formatai: 51 .webp + 36 .jpg (jpg - tik og:image, 1200x630). Galerijos webp ~34-38 KB; hero 100-107 KB (didžiausias hero foto/h/p41.webp 277 KB - Info: 1 failas).
- Bendras vaizdų aplankas: 87 failai, 5,4 MB; nuotraukų 1000x1500 hero ir 667-800 px galerija - nėra didžiulių nesuspaustų PNG.

## Radiniai

### 1. [Medium] Galerijų nuotraukos: 216 turinio vaizdų turi tik 4 unikalius alt (po vieną kalbai)

- Įrodymai: Turinio vaizdai (galerija): alt 'Renginių vedėjas Peter Bravvo' (54x), 'Wodzirej Peter Bravvo' (54x), 'Event host Peter Bravvo' (54x), 'Ведущий Peter Bravvo' (54x) = 216 vaizdų, 4 unikalūs alt. Tai yra TURINIO vaizdai (žmogaus nuotraukos), alt formaliai yra, bet neaprašo scenos; nėra trūkstamų alt atributų (0).
- Rekomendacija: Rašyti unikalų alt pagal nuotrauką ir kontekstą (pvz. 'Peter Bravvo veda vestuves Royal Silva salėje') - tik tikri faktai iš faktai.json. Po Core Update rollout.
- Pastangos: Medium | Paviršius: Codebase/CMS
- Patikra: Unikalių alt skaičius >> 4; crawl images_missing_alt=0 lieka.

### 2. [Low] Hero portretas (LCP vaizdas) turi alt=""

- Įrodymai: 120 hero vaizdų (foto/h/p19.webp, foto/h/p33.webp ir kt., 1000x1500, fetchpriority=high) turi alt="". Tai žmogaus portretas, svarbiausias puslapio vaizdas; tuščias alt reiškia, kad ekrano skaitytuvai ir Google Images jo nemato. Jei laikoma dekoratyviniu, tai sąmoninga, bet Google naudoja alt vaizdo prasmei.
- Rekomendacija: Duoti alt: 'Renginių vedėjas Peter Bravvo su mikrofonu' (4 kalbomis).
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: grep -c 'fetchpriority' site/index.html su alt nenuliniu.

### 3. [Info] Dekoratyviniai / UI vaizdai su alt="" - tinkama praktika (ne klaida)

- Įrodymai: 144 YouTube miniatiūros (i.ytimg.com/vi/*/hqdefault.jpg, 480x360, lazy) su alt="" - UI elementai atidaryti per mygtuką su aria-label; tai korektiška. Trūkstamų alt (be atributo) - 0 (crawl images_missing_alt=0, images_control_missing_alt=0).
- Rekomendacija: Veiksmų nereikia.
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: Nėra.

### 4. [Low] Nuotraukos be srcset; vienas hero 277 KB

- Įrodymai: site/foto/h/p41.webp = 277 024 B (didžiausias), kiti hero ~100-107 KB. <img> nenaudoja srcset/sizes (1000x1500 ir mobiliame). Mobiliame LCP vis tiek 0,8-1,1 s, todėl poveikis mažas.
- Rekomendacija: Perkoduoti p41.webp (kokybė ~75) ir pridėti srcset 500/1000 px.
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: du.sh site/foto/h/p41.webp < 120 KB.

### 5. [Low] Trečiųjų šalių miniatiūros (i.ytimg.com) pagrindiniame, desktop +80 KB

- Įrodymai: Desktop /: 4 miniatiūros 13-34 KB iš i.ytimg.com (iš viso ~80 KB), mobiliame (lazy, žemiau) neįkeliamos pradiniame rodinyje.
- Rekomendacija: Galima pakeisti vietiniais webp (160x120) arba palikti lazy.
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: Network panel: i.ytimg.com užklausų nėra pirmame ekrane.

### 6. [Medium] Nėra favicon / apple-touch-icon

- Įrodymai: Žr. technical: /favicon.ico 404.
- Rekomendacija: Pridėti ikoną.
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: favicon 200.
