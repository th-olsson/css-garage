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

- [x] 100 poäng i Accessibility
- [x] 100 poäng i SEO

## Övning 4: Admin Dashboard (Tailwind)
 
### Nivå 1: Layout
 
- [x] Vänstermeny på desktop som döljs eller flyttas till toppen på mobil
- [x] Responsiv layout med `flex`/`grid` och brytpunkter som `md:w-1/4` och `md:flex-row`
- [x] `<nav>` för sidofältet, `<header>` för toppen och `<main>` för huvudinnehållet
 
### Nivå 1: Nyckeltal
 
- [x] Tre statistikkort bredvid varandra som staplas på mobil
- [x] Kort 1: totala intäkter idag
- [x] Kort 2: aktuell beläggning
- [x] Kort 3: felanmälda rutor med en röd badge
 
### Nivå 1: Tabell
 
- [x] Responsiv tabell med de 5 senaste bilarna som parkerat
- [x] Kolumner för registreringsnummer, tidpunkt (incheckad), rutans nummer och status
- [x] Grön badge för "Aktiv" och grå badge för "Avslutad"
 
### Nivå 1: Felanmälan
 
- [ ] Sektion som visar felanmälda rutor
- [ ] Röd knapp med texten "Markera som åtgärdad" eller "Åtgärda"
- [ ] Knappen öppnar en modal med frågan "Vill du markera denna ruta som reparerad?"
- [ ] Modalen har en Stäng-knapp och en Bekräfta-knapp
 
### Nivå 2: WCAG och tillgänglighet (extra)
 
- [ ] `aria-label` på alla ikoner och knappar som bara har en symbol
- [ ] Tangentbordsfokus flyttas till modalen när den öppnas
- [ ] Färgkontrasten på text, badges och bakgrund klarar WCAG (kontrollerat med Lighthouse)