# Krav

## Övning 1: Flexbox

- [x] Garaget är maximalt `800px` brett och centrerat på skärmen
- [x] Parkeringsplatserna ligger på rader bredvid varandra
- [x] Bilar som inte får plats spiller över till en ny rad (`flex-wrap`)
- [x] Jämnt avstånd mellan varje parkeringsruta
- [x] Bilen är centrerad i rutan, både vågrätt och lodrätt

## Övning 2: CSS Grid

- [x] Garaget består av exakt 3 kolumner och 3 rader
- [x] Sidokolumnerna är parkeringsplatser och mittkolumnen är en tom körbana
- [x] Bilarna är placerade med `grid-column` och `grid-row`
- [x] `.vip-limo` tar upp två rutor på höjden med `span`, utan att krascha in i körbanan

## Övning 3: Semantik, SEO, WCAG och ARIA

### Semantisk HTML5

- [x] `<header>` för sidans topp/titel
- [x] `<nav>` för menyn
- [x] `<main>` för garagets huvudinnehåll
- [x] `<section>` för att dela upp kartan och informationsdelen
- [x] `<footer>` för upphovsrätten

### SEO

- [x] Unik och beskrivande `<title>` med ordet "Parkeringsgarage" tidigt
- [x] `<meta name="description">` på ca 150 tecken som sammanfattar applikationen
- [x] Logisk rubrikhierarki (`<h1>` till `<h2>`, hoppa aldrig över en nivå)

### Tillgänglighet (WCAG och ARIA)

- [x] Parkeringsrutorna går att tabba till utan JavaScript
- [x] Tydlig fokusindikering i CSS när man använder Tab
- [x] `aria-label` på varje ruta som säger om den är upptagen eller ledig
- [x] `aria-hidden="true"` på bil-emojin

### Lighthouse (Desktop)

- [ ] 100 poäng i Accessibility
- [ ] 100 poäng i SEO