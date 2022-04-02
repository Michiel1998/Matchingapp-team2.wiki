# Onderzoek Yara over pre-processors and post-processors

Voor het vak Back-End Development hebben wij onderzoek gedaan naar verschillende onderwerpen. Een van die onderwerpen was onderzoek te doen naar _Pre-Processors_ en _Post-Processors_ , zoals Sass en PostCSS. Ik heb voor dit onderwerp gekozen omdat ik veel gehoord heb over Sass, en ik benieuwd was wat het precies was, hoe het werkte, en of het inderdaad zo'n toffe manier is om CSS te schrijven als dat ik gehoord heb.

## Wat zijn Pre- en Postprocessors?

Pre- en postprocessors zijn beide uitbreidingen op het 'vanilla' CSS. Ze helpen met het sneller en overzichtelijker coderen en bieden extra functionaliteiten aan die pure CSS niet kan.

### Preprocessor

Preprocessors zijn programma's die hun eigen unieke syntax hebben (die wel lijkt op CSS) en waarbij je meer mee kan dan alleen pure CSS. Na het schrijven van deze code, wordt deze unieke syntax omgezet (compiled) naar normale CSS.

Met preprocessors kan je een aantal extra dingen doen, zoals het werken met variabelen, nesten van elementen, loops, if/else statements, berekeningen, en houdt je code overzichtelijker door met partials te werken.

Veel preprocessors hebben dezelfde functionaliteiten, maar hebben net wat andere syntax.

### Postprocessor

Postprocessors baseren zich op pure CSS, waar ze daarna wat extra's aan toevoegen. Na het maken van je CSS code, maakt een postprocessor gebruik van herhaling/automatisering om zo je code beter en sneller te maken. 

Bijvoorbeeld door het automatisch toevoegen van voorvoegsels, zodat je je nooit zorgen hoeft te maken of een bepaalde selector die je in je CSS code gebruikt wel op iedere browser werkt (dus ook oudere browsers * kuch * Internet Explorer * kuch * ) en dus een prefix nodig heeft of niet. 

### Belangrijkste verschillen

Het belangrijkste verschil tussen pre- en postprocessors kan je eigenlijk al merken aan de naam. Een preprocessors gebeuren _voordat_ je pure CSS hebt, en postprocessors gebeuren _nadat_ je je pure CSS hebt.

Eigenlijk is deze afbeelding een goed voorbeeld van wat ze precies zijn, niet CSS bestanden worden omgezet in een CSS bestand (preprocessor), en een CSS bestand wordt verder uitgebreid na het maken van je code (postprocessor)

![afbeelding preprocessor - css - postprocessor](https://user-images.githubusercontent.com/27287809/160878136-d8ddd7c3-acfc-4467-be44-9d73a40c0c8a.png)

>
> Bron
>
> Baumgartner, S. (2018, 12 mei). Deconfusing Pre- and Post-processing - Stefan Baumgartner. Medium. Geraadpleegd op 30 maart 2022, van https://medium.com/@ddprrt/deconfusing-pre-and-post-processing-d68e3bd078a3
>

## Voorbeelden van preproceesors

Er zijn vele verschillende soorten preprocessors, onder andere: Sass, {less}, Stylus en PostCSS (later meer over PostCSS)

### Sass

Sass is veruit de bekendste preprocessor. Sass (Syntactically Awesome Style Sheet) werd als eerste geïntroduceerd in 2006 en wordt daarom beschouwd als de pionier van CSS preprocessors. Sass wordt ook gebruikt in Bootrstrap 4, wat een van de meest gebruikte front-end frameworks in de wereld is en daarom ook bekend is in de IT wereld.

Sass heeft op dit moment twee aparte syntaxen: Sass en SCSS. In de vroege jaren van Sass was er alleen die eerste van de twee syntaxen. Maar, het team was bezorgd dat deze syntax iets te ver afweek van de normale CSS Syntax en hebben daarom een nieuwe syntax bedacht, genaamd SCSS (Sassy CSS) die in de derde versie van Sass kwam. Bestanden kunnen of een .sass of een .scss extensie hebben. 

Het grootste verschil tussen Sass en SCSS is dus de verschillende syntax: in SCSS wordt er gebruik gemaakt van `;` en `{}` in dezelfde manier als CSS. In Sass wordt er gebruik gemaakt van een `=` teken in plaats van een `:` om een waarde aan te geven. 

### {less}

Less (Leaner Style Sheets) kwam in 2009 in beeld. Het werd beïnvloed door Sass, maar had zijn eigen invloed op het later geïntroduceerde SCSS-formaat (dit omdat Less oorspronkelijk gemaakt is met de bedoeling om zo veel mogelijk op pure CSS te lijken, in tegenstelling tot eerste syntax versie van Sass). Dit hield niet alleen in dat de learning curve om deze nieuwe taal te leren soepel was, maar je kon ook voorgeschreven CSS code in Less zetten en werd het als valide beschouwd.
Less zelf is geschreven in JavaScript, wat ook het opzetten makkelijker maakt. 

Less en Sass hebben veel functionaliteiten die op elkaar lijken. Ze kunnen allebei elementen nesten, importeren en kunnen alle twee gebruik maken van variabelen. Maar, in Less kan je ook variablen _hoisten_ en kan je een bepaalde componenten uit een kleur halen wat je niet met Sass zou kunnen (hue, saturation, luminocity & brightness). Aan de andere kant kan je met Sass `if` statements gebruiken en deze in selectors en property names zetten. De syntax van Sass heeft ook ternary operators en nesting collectors - en Less heeft dat niet.

Ook een nadeel van Less is dat het het @ teken gebruikt om variabelen te declareren (in Sass gebruik je $), dit kan nadeelig zijn omdat je in CSS je ook het @ teken kan gebruiken voor keyframes en media queries en kan dus verwarrend over komen als je de code leest.

### Stylus

In 2010 kwam er een andere CSS preprocessor op de markt genaamd Stylus. Stylus (ook al is het minder bekend en kleiner dan Sass of Less) is aantrekkelijke optie voor de personen die bekend zijn met Node.js. Dit, omdat Stylus geschreven is in Node.js en heeft ook handige built-in functions en mixins.

Wat Stylus in de eerste plaats onderscheidt, is de flexibiliteit: `:` , `;` en `,` zijn allemaal optioneel. Verder heb je geen `{}` nodig om codeblokken te definiëren: in plaats van symbolen gebruikt Stylus daarvoor het inspringen van je code. Voor variabelen kan je het `$` teken gebruiken net als in Sass, maar je kan het ook weg laten.

Hierdoor hoef je met Stylus minder code te schrijven. Maar, met deze flexibiliteit komt ook een nadeel. Omdat je geen duidelijke identifiers hebt, kan je code moeilijker te lezen en te begrijpen zijn (vooral in grotere projecten). 

### PostCSS (?)

PostCSS kwam uit in 2013. Je kan qua syntax pure CSS gebruiken, of de syntax van bijvoorbeeld Sass, Less of Stylus. PostCSS is eigenlijk geen CSS Preprocessor. Het kan gebruikt worden als een preprocessor, postprocessor, en eigenlijk gewoon een processor van verschillende kanten die je helpt je code te optimaliseren en op te schonen, en voert verschillende andere taken uit. PostCSS is eigenlijk een API met de opties van verschillende versterkende JavaScript plugins er in te gebruiken. Met deze plug-ins kan je je CSS processen en kan je je eigen custum tools maken.


## Voorbeelden van postprocessors

Er zijn vele verschillende soorten postprocessors, onder andere: Autoprefixer, Pixrem, en PostCSS (huh? hier ook al? - ja, hier ook dus)

### PostCSS

Zoals al eerder gezegd is (ondanks de naam) PostCSS niet een werkelijke postprocessor (of preprocessor) maar gewoon _een processor_. Deze processor is een versterking op CSS, die nog sterker gemaakt kan worden door de verschillende plug-ins die PostCSS ondersteund, zoals Autoprefixer.

### Autoprefixer

Autoprefixer is dus een plug-in voor PostCSS, maar is op zichzelf een postprocessor, aangezien deze iets (automatisch) toevoegt aan al bestaande CSS. Met Autoprefixer kan je je code normaal volgens W3C richtlijnen schrijven en voegt de postprocessor achteraf automatisch alle prefixes voor die code indien nodig. Zo hoef je nooit rekening te houden met of je code wel bruikbaar is op andere browsers of iets dergelijks, want de prefix van bijvoorbeeld `-webkit-` & `-ms-` worden toegevoegd. Ook houdt Autoprefixer rekening met oudere versies van browsers.

### Pixrem

Als je gebruik maakt van de `rem` waarde in je code, kan je problemen krijgen met compatibiliteit in oudere browsers. 
Met de plugin van Pixrem, kan je in je code gewoon werken met rem, en wordt het omgezet erbij gezet in `px` (het voegt dus een zogenaamde fallback toe aan je code). 

zoals: 

```
.wrapper {
  margin-top: 24px;
  margin-top: 1.5rem;
}
```

## Welke ga ik implementeren in ons project en waarom?

In ons project ga ik de preprocessor Sass implementeren, dit omdat zoals ik al eerder zei, Sass veruit de bekendste preprocessor is. Het heeft een fijne syntax (`.scss` dan, niet `.sass`), kan je mee nesten, maakt gebruik van variabelen, en maakt gebruik van calculations, if-else statements, en loops. Dit maakt Sass dus erg divers, en erg handig om mee te werken.

Ook maakt Sass gebruik van partials, ofwel aparte Sass bestanden met allemaal kleine stukjes code, die uiteindelijk omgezet worden (compiled) naar één groot CSS bestand. Dit zodat je niet voor elk apart Sass bestand een HTTP Requests hoeft uit te voeren (één voor ieder bestand), maar hoef je er maar eentje te doen - het omgezette CSS bestand. Dit zorgt ervoor dat de betreffende website veel sneller wordt geladen en daarom heeft Sass dus ook een grote (positieve) invloed op de performance van websites.

## Hoe werkt Sass?

## Hoe heb ik het werken met deze pre/postprocessor ervaren?

## Zal ik het vaker gebruiken?

## Laatste opmerkingen