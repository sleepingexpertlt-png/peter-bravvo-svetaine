# Sitemap – SEO auditas 2026-12-15

Įvertinimas: **88/100**

Palyginta: site/sitemap.xml (XML parsinimas), 120 sukurtų HTML, raw/crawl-summary.json (121 URL).

## Kas veikia gerai

- sitemap.xml: 120 <url>, 0 dublių, visi su „/“ gale; 120/120 sutampa su sukurtais HTML (site/): trūkstamų URL 0, perteklinių URL 0. 404.html neįtrauktas (teisingai).
- Crawl (121 URL) = 120 sitemap URL + /peter-bravvo.vcf (failas, ne puslapis); sitemap_urls_count=120, uncrawled_sitemap_urls=[] – pilnas sutapimas.
- Hreflang sitemap'e: kiekvienas URL turi 4 xhtml:link (lt, pl, ru, en), įskaitant save; 480 nuorodų = 120×4; abipusiai ir sutampa su <link rel=alternate> HTML (0 skirtumų).
- robots.txt nurodo Sitemap: https://peterbravvo.lt/sitemap.xml, leidžia Bingbot, GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot ir kt.; nėra Disallow.

## Radiniai

### 1. [Medium] Sitemap neturi <lastmod>

**Įrodymai:** 120/120 URL be lastmod (tags: loc 120, link 480; lastmod 0). Google naudoja lastmod, jei jis patikimas; AI paieškos robotai (OAI-SearchBot, PerplexityBot) taip pat. Žinyno 72 straipsniai ir 11 kalbos pradžių – naujiena/atnaujinimas nematomi.

**Rekomendacija:** Rašyti tikrą lastmod iš git (paskutinio turinio pakeitimo data), ne build datą (kitaip 120 URL kiekvieną kartą keisis). build2.py: sitemap() funkcija (eil. 1024).

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: grep -c '<lastmod>' site/sitemap.xml = 120 ir datos skiriasi

### 2. [Low] Sitemap hreflang neturi x-default, nors HTML turi

**Įrodymai:** HTML <link rel=alternate hreflang="x-default"> yra visuose 120 puslapių (src/build2.py:967, nukreipia į LT versiją), bet sitemap'e x-default nėra (120/120 be). Skirtumas nekenkia, bet signalai nesutampa.

**Rekomendacija:** Į sitemap pridėti <xhtml:link rel="alternate" hreflang="x-default" href=LT URL>.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: sitemap turi 5 xhtml:link kiekvienam URL

### 3. [Info] /peter-bravvo.vcf nuoroda 4 puslapiuose, bet ne sitemap

**Įrodymai:** Crawl rado /peter-bravvo.vcf (4 įeinančios) – failas, ne HTML; sitemap'e jo nereikia. Nenurodyta robots.txt – nekliudo.

**Rekomendacija:** Palikti.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: -

### 4. [Info] Core Update rollout: sitemap ir lastmod keisti atsargiai

**Įrodymai:** Google December 2026 Core Update vyksta/laukiama (CLAUDE.md): lastmod pridėjimas – techninis taisymas, ne turinio keitimas; saugu. Nekeisti URL struktūros.

**Rekomendacija:** Pridėti lastmod tik iš tikrų datų.

Darbo apimtis: Mažas · Paviršius: Codebase/CMS · Patikra: -
