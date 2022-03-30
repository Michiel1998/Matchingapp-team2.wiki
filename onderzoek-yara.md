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
> ZG Nederland Zentica - CSS-postprocessors voor beginners: tips en bronnen. (z.d.). Zentica Global. Geraadpleegd op 30 maart 2022, van https://www.zentica-global.com/nl/zentica-blog/zie/css-postprocessors-voor-beginners-tips-en-bronnen-6073809e5e54a
>


## Wat zijn bekende preprocessors?

Er zijn vele verschillende soorten preprocessors, maar de bekendste zijn: Sass, {less}, Stylus en PostCSS (later meer over PostCSS)

### Sass

Sass is veruit de bekendste preprocessor. Sass (Syntactically Awesome Style Sheet) werd als eerste geïntroduceerd in 2006 en wordt daarom beschouwd als de pionier van CSS preprocessors. Sass wordt ook gebruikt in Bootrstrap 4, wat een van de meest gebruikte front-end frameworks in de wereld is en daarom ook bekend is in de IT wereld.

Sass heeft op dit moment twee aparte syntaxen: Sass en SCSS. In de vroege jaren van Sass was er alleen die eerste van de twee syntaxen. Maar, het team was bezorgd dat deze syntax iets te ver afweek van de normale CSS Syntax en hebben daarom een nieuwe syntax bedacht, genaamd SCSS (Sassy CSS) die in de derde versie van Sass kwam. Bestanden kunnen of een .sass of een .scss extensie hebben. 

Het grootste verschil tussen Sass en SCSS is dus de verschillende syntax: in SCSS wordt er gebruik gemaakt van `;` en `{}` in dezelfde manier als CSS. In Sass wordt er gebruik gemaakt van een `=` teken in plaats van een `:` om een waarde aan te geven. 

### {less}

### Stylus

### PostCSS (?)

## Wat zijn bekende postprocessors?

Er zijn vele verschillende soorten postprocessors, maar de bekendste zijn: Autoprefixer, Pixrem, Legaccsy, en PostCSS (huh? hier ook al? - ja, later meer over PostCSS)

### Autoprefixer

### Pixrem

### Legaccsy

### PostCSS

## Welke ga ik implementeren in ons project?

In ons project ga ik de preprocessor Sass implementeren en ga ik kijken of ik ook Autoprefixer kan implementeren als dat lukt.

## Waarom heb ik die uitgekozen?

## Hoe werkt [..]?

## Zijn er veelvoorkomende dingen waar mensen tegenaanlopen bij deze pre/postprocessor?

## Hoe is dit op te lossen?

## Hoe heb ik het werken met deze pre/postprocessor ervaren?

## Zal ik het vaker gebruiken?

## Laatste opmerkingen