# SEO auditas peterbravvo.lt 2026-12-15 - performance (įvertis 90/100)

## Kas veikia

- Lab matavimai (Playwright, Chromium, be tinklo ribojimo; sandbox proxy) - mobilus iPhone 13, DSF 1: LCP 0,80-1,13 s, FCP 0,61-1,13 s, CLS 0 visuose 4 puslapiuose (/, /vestuviu-vedejas/, /pl/, /zinynas/).
- Dokumentas 16,6-18,4 KB (gzip), visas puslapis mobiliuoju 119-343 KB, 3-9 užklausos; nėra JS bibliotekų iš išorės.
- LCP elementas - hero nuotrauka (foto/h/p19.webp 100 KB, 1000x1500, fetchpriority=high, width/height nurodyti).
- Jokių CLS šuolių (mobilus 0; desktop 0-0,0115).

## Radiniai

### 1. [Info] Nėra lauko duomenų (CrUX/GSC)

- Įrodymai: Šis vertinimas - tik laboratorinis (vienas paleidimas, 3,5 s po load, sandbox tinklas). CrUX/GSC Core Web Vitals duomenys nepatikrinti: tikėtina, mažas srautas, tad ir CrUX gali nebūti.
- Rekomendacija: Patikrinti GSC -> Core Web Vitals ir PageSpeed; galimas skriptas crux_history.py.
- Pastangos: Low | Paviršius: Off-Site Accounts
- Patikra: GSC ataskaita 'Core Web Vitals' arba crux_history.py.

### 2. [Low] Render-blokuojantis Google Fonts CSS iš trečiosios pusės (3 šeimos)

- Įrodymai: Visuose puslapiuose <link rel=stylesheet href=fonts.googleapis.com/css2?family=Cormorant+Garamond...&Manrope...&Unbounded...&display=swap> (1,1 KB CSS, tačiau papildomas DNS/TLS į fonts.googleapis.com ir fonts.gstatic.com). Šriftų failų baitai NEPATIKRINTI: sandbox proxy nepraleido fonts.gstatic.com (resource timing rodo 0 woff). Mobiliame TTFB 442-862 ms (CDN hcdn).
- Rekomendacija: Savarankiškai talpinti (self-host) 3 šeimų woff2 su preload ir font-display:swap (jau yra), arba nukirpti nenaudojamus svorius (Unbounded 5 svorių). Privatumo pliusas ir GDPR.
- Pastangos: Medium | Paviršius: Codebase/CMS
- Patikra: Network: nėra užklausų į fonts.googleapis.com; šriftai iš peterbravvo.lt.

### 3. [Low] TTFB nestabilus: 246-863 ms

- Įrodymai: Mobilus: / 442 ms, /pl/ 858 ms, /zinynas/ 862 ms; desktop: / 863 ms, /vestuviu-vedejas/ 246 ms. Hostinger CDN (x-hcdn-cache-status: DYNAMIC - HTML nekešuojamas edge). Vienas paleidimas, todėl išvada preliminari.
- Rekomendacija: Jei kartosis: Hostinger CDN cache taisyklė statiniam HTML (Cache-Control: public, max-age=300).
- Pastangos: Low | Paviršius: Hosting/DNS
- Patikra: curl -sI | grep -i cache; x-hcdn-cache-status: HIT.

### 4. [Low] /vestuviu-vedejas/ įkelia 8 galerijos nuotraukas 343 KB (mobiliu)

- Įrodymai: Mobilus /vestuviu-vedejas/: 9 užklausos, 323 KB nuotraukų: 1 hero 107 KB + po ~34-38 KB galerijos nuotraukos (g/p32 38 KB, p29 37 KB, p23 37 KB...). Visos su loading=lazy; LCP 0,80 s - problema nedidelė.
- Rekomendacija: Palikti; galima pridėti srcset mažesniems ekranams.
- Pastangos: Low | Paviršius: Codebase/CMS
- Patikra: Total transfer < 300 KB mobiliu.
