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
> Bron afbeelding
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

Zoals eerder beschreven heeft Sass twee soorten syntaxen die je kan gebruiken. Ik ga me bij dit stuk richten op de `.scss` versie van Sass, aangezien dit ook de versie is die ik uiteindelijk geïmplementeerd heb in ons project.

Je hebt verschillende manieren om Sass te kunnen gebruiken, zoals bijvoorbeeld via `npm` of via een extensie van je code editor (Visual Studio Code in mijn geval).

Je kan Sass installeren via je terminal met `npm`, via het command `npm install --save-dev sass` . In dit geval sla ik Sass op als Dev Dependency, aangezien je Sass alleen maar gebruikt in je Development fase, en daarna niet meer (het wordt namelijk omgezet in normale CSS als je klaar bent met je code).

Na het installeren van Sass, kan je óf een nieuw bestand aanmaken met de extensie `.scss`, of je kan al bestaande `.css` bestanden omzetten naar een `.scss` bestand. Je ziet dan vanzelf het icoontje van je bestand veranderen van CSS naar Sass.

Na het omzetten (of aanmaken) van je bestand, kan je aan de slag met het schrijven van Sass.

Met de `.scss` syntax van Sass kan je gewoon CSS code schrijven zoals je gewend bent, maar met een paar extra dingen. Je kan bijvoorbeeld je code in elkaar nesten. Zo ga je van bijvoorbeeld

```
body {
 background-color: #000;
}

body h1 {
 color: red;
 font-size: 1.4rem;
}

body p { 
 color: #fff;
 font-size: 0.8rem;
}

body p span {
 font-sizes: 0.75rem;
}
```

naar

```
body {
 background-color: #000;

 h1 {
  color: red;
  font-size: 1.4rem;
 }
 
 p {
  color: fff;
  font-size: 0.8rem;

  span {
   font-size: 0.75rem;
  }
 }
}
```

Het nesten maakt het schrijven van je code, erg overzichtelijk en neemt een stuk minder regels in (en dus een minder groot bestand om te lezen).

Nog een extra toevoeging van Sass is variabelen kunnen maken. Ja, er bestaat (nu) een soort gelijk iets in CSS met de custom properties, maar de Sass variabelen zijn er al een stuk langer. Er is ook nog een ander voordeel aan deze Sass variabelen, namelijk met het omzetten van Sass naar CSS, worden deze variabelen omgezet naar hun waarde in standaard CSS, terwijl in CSS Custom Properties, het altijd gelezen zal worden als de naam van de custom variabelen met de waarde die daar aan vast zit.

Ook kan je met Sass calculations maken, en kan je `if-else` statements gebruiken, werken met functions (met Mixins bijvoorbeeld, waar je als een soort function, één of meer variabelen meegeeft, en deze later kan hergebruiken in andere stukken van je code). 

Vaak worden CSS bestanden snel nogal erg lang en groot. Hierdoor duurt het langer om alles te vinden in je code, maar duurt het ook langer om deze code uiteindelijk te lezen / in te laden. Veel maken daarom al gebruik van aparte CSS stylesheets, met allemaal een klein stukje code er in die ze dan allemaal linken in hun header. Een nadeel hiervan is dat met meerdere stylesheets, er meerder HTTP Requests wordt uitgevoerd en zal het dus langer duren voordat de pagina geladen wordt. 

Sass heeft een oplossing voor dit probleem. Namelijk, Sass maakt gebruik van `modules`. Modules zijn een soort partials (dus in stukken gehakte Sass code), wat onzichtbaar gemaakt wordt tijdens het omzetten van je Sass bestanden naar je CSS bestand.

Met Modules kan je een Sass bestand een naam geven beginnend met een `_`, (bijvoorbeeld `_variabelen.scss`), en deze kan je dan vervolgens weer inladen ( met `@import` of `@use` & `@forward` ) in je "hoofd Sass" bestand (zonder _ ). In dit hoofdbestand kan je al jouw modules inladen, en tijdens het omzetten (compilen) van je Sass naar CSS, bekijkt hij _alleen_ het hoofdbestand (of eigenlijk ieder bestand zonder een _ voor de naam). Zo hoef je, ondanks dat je meerdere modules dus inlaad in dat bestand, maar één keer te compilen en wordt er zo maar één CSS bestand aan gemaakt met al jouw code, en hoeft je browser dus maar één HTTP request te doen voor alle styling.

Er zit wel een verschil in gebruik met `@import` en `@use` & `@forward`. Sass wilt langzamerhand van `@import` af, aangezien CSS deze term ook in gebruik heeft en dit nogal verwarrend kan zijn. Met het gebruik van `@use` & `@forward` zou dit opgelost zijn. 
Een van de verschillen tussen import en use + forward is het gebruiken van variabelen. Met import, kan je je variabelen "gewoon" declareren als $variabelen. Maar, met `@use` , moet je voor het $ teken, nog de naam van de module zetten waar die variabelen vandaan komt. 

Bijvoorbeeld: Je hebt een module genaamd `_styling`, waar je al jouw variabelen voor je styling (zeg bijv kleuren) in voegt. Vervolgens wil je die gebruiken in een andere module, waarbij je bovenaan zet `@use "<module>";` , en dan vervolgens waar je dan die variabelen wilt gebruiken zet je dan neer `background-color: styling.$kleur;`.

Een ander verschil tussen import en use + forward is dat met import je dingen kan inladen en ergens anders heen kan sturen, maar met use en forward kan alleen use iets inladen, en vervolgens kan je met forward zeggen ik wil dit alleen ergens anders heen versturen (om bijvoorbeeld te compilen).

Als je klaar bent met het schrijven van je Sass code, kan je in je terminal met de command `sass --watch <input directory>:<output directory>` , met de input directory als de directory waar je hoofd sass bestand staat, en de output directory de map waar je je CSS wilt hebben staan (als je de output leeglaat, dan komt de omgezette code in dezelfde map te staan als je Sass).

## Hoe heb ik het werken met Sass ervaren?

Eigenlijk vond ik het erg prettig werken! Het is snel, duidelijk, en overzichtelijk doormiddel van het nesten en werken met de modules. Ik heb ook gewerkt met de variabelen, wat erg natuurlijk werkte voor mijn gevoel.

Het enige waar ik tegenaan liep, was de modules importeren naar één Sass bestand en deze vervolgens te willen omzetten naar een CSS bestand. Ik kreeg namelijk steeds twee soorten foutmeldingen en ik wist in eerste instantie niet waarom ik deze foutmeldingen kreeg.

Ik had namelijk een aantal modules aangemaakt, waaronder één module met al mijn algemene styling (variabelen, font geïmporteerd, en wat algemene styling voor de h1, h2, h3, p, etc. ).  Deze module wilde ik vervolgens gebruiken in mijn andere modules, en al die modules wilde ik vervolgens importeren in mijn hoofd Sass bestand.

De eerste foutmelding die ik continu kreeg was de volgende:

`public\css\sass\_general.scss 58:18 @import public\css\sass\main.scss 1:9 root stylesheet Error: Undefined variable.`

De undefined variabelen was `$font`, terwijl ik die 10 regels daarboven in dat bestand die variabelen declareerde.

Ik heb toen van alles geprobeerd om dit te verhelpen (ook hulp van Robert gehad hiermee), maar het lukte maar niet met het vinden van deze variabelen. Ik heb geprobeerd te wisselen met het gebruik van `@import` naar `@use` en `@forward` , maar dit werkte ook niet lekker. Met use en forward pakte steeds maar niet de variabelen die ik gedeclareerd had in een module genaamd `_algemeen.scss`, en met import kreeg ik steeds de foutmelding `Can't find stylesheet to import`, ofwel hij kon mijn hele bestand niet eens vinden.

Na veel onderzoek gedaan te hebben en het echt niet lukte, had ik dus de hulp van Robert ingeschakeld. Dit ging ook nog niet helemaal lekker, maar hij gaf mij wel de tip om wellicht eerst klein te beginnen (met een test bestand zeg maar), en dan vervolgens zo te kijken voor het moment waar het fout ging.

Dit was ik toen gaan doen, en kwam er achter dat het declareren en gebruiken van een variabelen in hetzelfde bestand gewoon kon, die kon hij gewoon importeren, maar zodra ik eerst een variabelen declareerde in een aparte module, deze in een andere module willen inladen en die vervolgens willen compilen, ging het fout.

Dus, ben ik klein begonnen met het wisselen tussen @use en @import, en kreeg op een gegeven moment een andere foutmelding die wel klopte. Hij gaf namelijk aan dat hij een variabelen niet kon vinden (wat klopte, want ik had de naam daarvan aangepast en was vergeten dit te veranderen in mijn bestanden), en langzamerhand begon het goed te gaan.

Wat ik heb gedaan om die stap verder te komen, op aanraden van Robert heb ik al mijn variabelen in een aparte module gezet in plaats van mijn algemene module (waar ik ze declareer en gebruik). Vervolgens besefte ik me, dat al mijn variabelen eerst custom properties waren voor CSS, en die custom properties moeten gedefinieerd worden in het `:root` element, maar de variabelen van Sass niet. Dus, ik heb al mijn variabelen declaraties uit de root gehaald en gewoon direct er in gezet. Vervolgens heb ik in al mijn bestanden waar ik die variabelen gebruik bovenaan `@import "variabelen";` gezet, en vervolgens in mijn hoofd Sass bestand ("main.scss"), al deze modules (inclusief mijn variabelen module) geïmporteerd met @import. 

Na deze stappen kreeg ik dus de juiste foutmeldingen te zien, omdat ik namen en waardes had veranderd, was ik ook vergeten om bij alle plekken waar ik de variabelen gebruikt heb, de `<module>.` weg te halen voor het $ teken. Toen dit eenmaal opgelost was deed hij het!

Ik denk dus dat het hem lag aan dat ik mijn variabelen gedeclareerd had in een `:root` element, in plaats van direct in de code, en wellicht dat het ook lag aan dat ik mijn variabelen in een apart bestand moest hebben.
 
## Zal ik het vaker gebruiken?

Zeker! Ik vind het erg prettig werken (ook al was het dus even zoeken naar hoe je precies één bestand maakt van aparte modules, maar naast de hoofdpijn van dat probleem oplossen, vond ik het erg prettig werken! Ik heb nog niet alles geprobeerd wat je met Sass kan, bijvoorbeeld Mixins of Extends of iets, maar ik ga daar later zeker nog meer onderzoek naar doen en wil dit ook gaan gebruiken in de toekomst.

Het werkt erg natuurlijk, zo voelt het tenminste, en ik kan Sass ook zeker aanraden om te gebruiken.