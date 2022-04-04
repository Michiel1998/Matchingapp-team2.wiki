# Progress

## Week 1

### Gezamelijk

Tijdens de les zijn wij bezig geweest met het brainstormen over een eventueel concept, hebben we een gezamenlijke GitHub repository gemaakt en zijn we bezig geweest met het opzetten van onze benodigde tools (github, whatsapp groep, github projects, wiki aanmaken, etc).

We hebben besproken wat onze individuele features en concepten waren, en besproken wat eventueel handig kon zijn om verder aan te werken voor het team gedeelte van dit project.

In eerste instantie wilde we gaan voor het concept idee van Michiel, het matchen van mensen die een woning hebben, met eventuele huisgenoten, maar we zijn van dit idee afgestapt omdat we dan van twee kanten het moesten opzetten (van de woning-zoekende en de woning-hebbende) en dit uiteindelijk iets te complex leek voor ons.

### Danian

Vanaf dag één was het al duidelijk dat dit een grote uitdaging zou gaan worden. Nadat we maandag 21 maart ingedeeld werden in groepen voor ons gezamenlijke project zijn we direct van start gegaan met het verdelen van taken, om onze applicatie binnen twee weken van “leven” te voorzien. 

Tijdens de vrije uren, die we hebben tussen het project en het vak Backend Development, zijn we begonnen met het verdelen van de eerste taken en hebben we een aantal doelstellingen afgesproken voor deze week. Tijdens dit overleg zijn Michiel en ik ondertussen bezig geweest met het uitproberen van het Pushen naar een Forked Repository om vervolgens door middel van een Pull Request alles over te zetten naar onze gezamenlijke Repository. Nadat we hierin geslaagd waren heb ik zoals afgesproken het .Xd bestand met het ontwerp van mijn individuele opdracht met Laiba en Yara gedeeld zodat zij op basis daarvan schermen kunnen ontwerpen voor onze gezamenlijke opdracht. 

Op 24 maart was het Michiel gelukt de functionaliteit om een kroeg aan jouw favorieten toe te voegen werkend te krijgen en heeft hij dit met mijn code weten te combineren. Hierdoor is het niet alleen mogelijk om een account aan te maken en in te loggen met bestaande gegevens, maar kan je ook verschillende kroegen toevoegen aan jouw favorieten. 

Nu dat er een basis voor de techniek staat is het tijd om verder te werken aan het uiterlijk. 

Op 24 en 25 maart ben ik aan de slag gegaan met het stijlen van de HTML. Dit heb ik gedaan op basis van Laiba en Yara hun ontwerp voor onze applicatie. Zo eindigde we de eerste week met een mooi basis voor onze applicatie en gingen we de tweede week in met de doelstelling om de favorieten functionaliteit opnieuw werkend te krijgen, aangezien deze het niet meer deed na de stijling. 

### Laiba
Aan het begin van de week kwamen wij bij elkaar om te discussiëren, welke taken en wat we precies gaan doen. 
Ik kreeg de taak om samen met Yara de wiki bij te houden en aan stijling te werken. Michiel en Danian waren bezig met de backend van de applicatie. 
Ik heb samen met Yara de wiki helemaal vorm gegevens en ook geprobeerd alles in te vullen. Samen in de medialounge hebben wij ook een leuke design gemaakt voor de app. 
Naast de stijling moesten wij ook beginnen met onze onderzoek aan Backend. Ik had het onderwerp builders gekozen. Ik had eerder al Gulp gedownload, maar ik heb jammer genoeg niet veel kunnen doen met gulp. Ik wou met mijn onderzoek gulp files aanmaken en de css hiermee koppelen. Ik wou met Gulp losse css bestandjes naar een gehele css bestand maken. 
Dit was best wel moeilijk, ik zou voor dit verschillende soorten tutorials volgen. 
Ik ga dit de aankomende week helemaal afmaken.



### Michiel
Nadat we met ze vieren waren ingedeeld zijn we meteen gaan overleggen. Wat had wie al gedaan en met welk concept gingen we verder aan de slag. We vonden allemaal ons eigen concept erg leuk en interessant maar moesten ook kijken naar waar we al de meeste functionaliteiten voor hadden. Danian en ik hadden al een log in functie en ik was al een beetje bezig geweest met een like functie. In eerste instantie wilde we verder gaan met mijn huisgenoot zoek app. Alleen kwamen we er via Robert achter dat je dan vanuit twee verschillende gebruikers de app moest gaan maken. Dit was nog wel een vrij grote uitdaging voor 2 weken dus hebben we ons concept aangepast. We hebben een kroegen matching app bedacht, hierbij hoeft er maar vanuit 1 kant geliked te worden. Een kroeg hoeft jou namelijk niet terug te liken over het algemeen ;). Nadat het concept duidelijk was konden we aan de slag met het verdelen van de taken. We zijn gaan kijken naar ieders functionaliteiten en wat iedereen nog moest doen aan eventuele herkansingen. We kwamen er snel achter dat Danian een goeie log in basis had met het hosten van een sessie, dit is iets wat een must was voor backend. We hebben toen besloten zijn login en registeren functie als basis te nemen van onze website.

Yara en Laiba zijn aan de slag gegaan met de wiki en het design van onze app in Adobe XD. Ze kwamen al erg snel met een gaaf design dat helemaal paste bij onze kroeg app. Ik heb de basis van Danian genomen en ben daar verder mee gegaan om de like functie te maken en toe te voegen. De like functie maken was nog erg lastig en ben ik wel even mee bezig geweest. Ik ben begonnen met het inladen van kroegen in Amsterdam dit heb ik gedaan middels een tool genaamd Phantom Buster met deze tool kan je gemakkelijk informatie van google af scrapen. Nadat ik alle informatie had heb ik deze informatie overgezet naar een json bestand. Vervolgens kon ik dit gaan inladen in de database. Om dit goed te kunnen laten zie aan de gebruiker heb ik gebruik gemaakt van Mongoose schema's hierdoor kan je eenvoudig data op een bepaalde manier inladen. Nadat ik dit voor elkaar had gekregen kon ik beginnen met de like functie. Hierbij moest ik een kroeg op kunnen slaan in de gelikte kroegen. Dit heb ik gedaan middels een extra tak in de databse die Liked-kroegen heet. Zodra je in discover op het hartje van een kroeg klikt wordt deze dus bij Liked-kroegen toegevoegd. Ik liep echter nog tegen een paar problemen aan namelijk een duplicate key error. Een kroeg werd toegevoegd maar als je de pagina herlaade werd hij nog een een keer toegevoegd en kwam hij er dus dubbel in en dit werkte niet. Na dat ik met en if statement had gezorgd dat een kroeg die er al in stond er niet nog een keer in kwam was het opgelost. 

### Yara
Na het indelen van de groepjes op maandag 21 Maart en even een kleine voorstel ronde, zijn we gelijk aan de slag gegaan met het brainstormen over een idee en hoe we dit zouden kunnen aanpakken. We wilde in eerste instantie gaan voor het concept van Michiel, een huisgenoot match app, en hadden hier al wat ideeën voor en schetsen van gemaakt. Maar, we kwamen er al snel achter (na feedback van Robert), dat dit concept lastiger zou zijn dan we dachten. Hierom zijn we niet verder gegaan aan dat concept, en hebben we verder gebrainstormd over wat we wél wilde doen. Toen kwam ik uiteindelijk op het idee van studenten matchen met een kroeg, en zijn Michiel en ik hier een beetje over en weer gaan sparren over wat we dan daarmee zouden kunnen doen. Dit was de opzet voor ons concept van Kroeg!.

Na de les van Project Tech, waar we dus dit idee al in ons hoofd hadden, zijn we met z'n vieren verder gaan werken aan de uitwerking. We hadden als basis de code van Danian gebruikt, en Michiel en Danian zijn hierop verder gegaan om alvast aan de slag te gaan met de code, zoals het toevoegen van de Like functie. 

Onder tussen ben ik bezig geweest met het opzetten van de Wiki, heb kopjes en subkopjes gemaakt, een sidebar en footer toegevoegd, en alvast pagina's aangemaakt en deze gelinkt aan de sidebar. Ook hebben we allemaal de repo die Michiel had aangemaakt geforkt, en deze gecloned naar onze laptops. 

Op 23 Maart ben ik aan de slag gegaan met styling research te doen, door rond te vragen aan mede studenten aan welke kleuren ze dachten als ze de woorden "Café/Kroeg" of "Studenten Café" hoorde. Hieruit kwam dat de meeste dachten aan warme kleuren, bruin, groen, rood of pasteltinten. Ik heb hierop een kleurenpalet gebaseerd, en gestuurd naar de rest om hun mening te horen. Ook heb ik online wat onderzoek gedaan naar de betekenis van kleuren, maar we hebben hier verder niet op verder gespeeld.

Op 24 Maart zijn Laiba en ik in de medialounge gaan zitten, en hebben we gewerkt aan het design van de app in Adobe XD. Laiba heeft toen de eerste schermen ontworpen, en hier ben ik op verder gegaan, waar ik opeens een inspiratieburst kreeg om zo maar te zeggen, en vele iteraties heb gemaakt op de schermen. Ik ben steeds verder gegaan door kleine dingen te veranderen (grote, positie, kleur, etc) en steeds kopieën gemaakt om de iteratie slagen goed duidelijk te maken.

Op 26 Maart wilde ik zelf de code gaan bekijken, maar het lukte niet om de server te starten - ik kreeg steeds de foutmelding `MongooseError: The 'uri' parameter to 'openUri()' must be a string, got "undefined"`. Dit kwam omdat met het clonen van de code naar mijn laptop, kwam natuurlijk de `.env` niet mee met de data voor de database connectie. Dit heb ik toen handmatig toegevoegd en toen lukte het gelukkig wel.

De hele week door ben ik ook bezig geweest met het bijwerken van de Wiki (samen met Laiba) en ons Project To Do gedeelte.

## Week 2

### Danian

Week twee ging van start met een probleem. We hadden weliswaar een applicatie met functionaliteiten zonder stijling of een applicatie met stijling zonder functionaliteiten. In het weekend hadden we afgesproken om gezamenlijk te kijken naar de foutmelding die ontstond zodra de gebruiker een kroeg probeert toe te voegen aan de lijst met favorieten. Aangezien Michiel de functionaliteit had uitgewerkt leek het mij verstandig om er met hem doorheen te gaan in de hoop dat hij iets ziet wat ik over het hoofd zie. Na het een en ander uitgeprobeerd te hebben zag ik dat er in mijn code een spatie stond tussen /discover/ en <%= bar._id %> terwijl deze spatie niet in Michiel zijn code stond. Ondanks dat het ons sterk leek dat een spatie ervoor zou kunnen zorgen dat heel de functionaliteit instort heb ik de spatie ertussenuit gehaald en de Code opnieuw gestart. Na het verwijderen van die spatie werkte de functionaliteit weer, althans dat dachten we. 

Er ontstond een nieuw probleem. Na het toevoegen van een kroeg aan je lijst met favorieten ververst de pagina, om er zo voor te zorgen dat de kroeg ook daadwerkelijk in je lijst met favorieten verschijnt. Na het verversen leek het alsof de gekoppelde stijling verdween. Na er met Sonja naar gekeken te hebben kwamen we erachter dat het kwam doordat we de verkeerde layout hadden aangegeven. 

Op 29 maart ben ik verder gegaan met het toevoegen van stijling aan de profiel en bijbehorende pagina’s en heb ik mij na het voortgangsgesprek bezig gehouden met een aantal schoonheidsfoutjes binnen het ontwerp. Zo heb ik efficiënt een Active State toegevoegd aan onze navigatie met de volgende regel <% if (title === 'discover') { %>class="active" <% } %> Hierdoor wordt de class “active” toegevoegd aan het Anchor Element zodra de titel gelijk is aan de pagina waar de gebruiker zich op bevindt. 

31 maart heb ik verder gekeken naar hoe je naast de naam van een cocktail ook de bijbehorende thumbnail kan weergeven, ben ik verdergegaan met het onderzoek naar passport en password hashing en heb ik mijn progressie gedocumenteerd. 

### Laiba
Het eindweek!!! 
Wij waren bijna al klaar met onze app. Wij gingen op dinsdag in een meeting met de student assistenten, wij kregen verschillende feedback van ze en die moesten we allemaal in onze app erin verwerken. (voor meer info zie wiki kopje feedback)

Na het ontvangen van de feedback van de student assistenten. Kreeg ik deze week de taak om aan de dislike functie te werken. 
Dit vond ik heel lastig, ik moest eerder alle vakken herkansen, waardoor ik mijn app ook niet af had. Ik moest een nieuwe functie maken waar ik totaal niet had aangewerkt. 
Het was heel erg moeilijk, ik kwam steeds issues tegen, die ik gelukkig met de docent samen kon oplossen. 
Uiteindelijk met dank aan de hulp van de docenten, heb ik mijn dislike functie af kunnen maken. 

Voor Gulp moest ik ook een hele andere richting, ik had de css bestanden al gekoppeld en die had ik bijna naar een gehele css bestand gezet. Jammer genoeg moest ik heel iets anders doen. Yara was bezig met het implementeren van SCSS en zij zei dat ze met SCCS ook een main bestand kan maken. Toen kreeg ik het advies dat ik met mijn gulp de SCCS van Yara moet schoonmaken.
Ik ging meer onderzoek hiernaar doen, ik heb uiteindelijk via npm een voorbeeld gevonden hoe je met gulp SCSS kan schoon maken. 
Die ben ik gaan volgen, ik heb een paar errors steeds gekregen waardoor ik het niet kon afmaken. 
Ik vond dit heel jammer, want ik deed echt mijn best om een werkend gulpfile te hebben. 

### Michiel

Omdat ik alleen aan de back end had gewerkt was er geen css en zag de app er natuurlijk helemaal niet uit. Gelukkig hadden Yara en Laiba een mooi design gemaakt in Adobe XD. Hier kon Danian vervolgens mee aan de slag in html en css. Nadat Danian alle html en css had gedaan zag de app er al echt goed uit! We wilden alleen nog een aantal functies toevoegen. Ik had in mijn individuele opdracht een random cocktail generator API gebruikt die nu erg goed paste bij deze app. Deze ben ik in de les samen met Danian gaan toevoegen. Dit kregen we redelijk snel voor elkaar. Echter was deze API alleen voor tekst en was zonder plaatje gelukkig heeft Danian dit snel voor elkaar gekregen en was deze extra functionaliteit compleet.

Onze app begon al er behoorlijk af uit te zien alleen wilde we nog 1 functionaliteit toevoegen. Dit was het disliken. Een functionaliteit die er handig is om te hebben in dit soort apps. We hadden als team besloten dat Laiba deze funtionaliteit ging maken. Dit is ook erg lastig om te maken maar na wat hulp van de leraren kreeg ze dit erg goed voor elkaar. Nu had onze app alle functionliteiten die we nodig hadden en konden we gaan focussen om het verbeteren va onze code.

We hebben vrijdag met ze alle samen gewerkt om de app helemaal in orde te krijgen. Er ware nog een aantal dingen die niet helemaal goed gingen of verbeterd konden worden. We hebben hierbij gebruikt gemaakt van meerdere branches om elke verbetering in te maken. Als laatste pushen we naar de develop branch om te kijken of alles blijft werken. Als dit allemaal goed gaat konden we naar de main branch pushen. Daarna zijn Danian en ik begonnen met het live zetten van onze app op Heroku dit ging niet heel voorspoeding nog. Laiba kreeg door middel van hulp op school het voor elkaar om onze app live te zetten op Heroku. Dit was de laatste stap in ons process. Nu gaan we nog aan de slag om onze wiki te verbeteren en nog wat exta onderzoek doen. 

### Yara
Deze week ben ik begonnen met nog een extra scherm te maken (qua styling) voor het profiel scherm. Ook was ik de code even gaan bekijken en kwam er achter dat we nog wat dingen hadden staan van het individuele gedeelte van Danian en heb deze toen verwijderd. Ook heb ik op 28 Maart, de afbeelding van de twee bierpeulen op het zero state scherm, na gemaakt in Illustrator, zodat we onze eigen versie hadden van deze afbeelding en niet een afbeelding van iemand anders gebruikte. Deze illustratie is net even wat anders, en heb ook wat dingetjes weg gelaten zodat het wat beter bij onze app paste. 

Tijdens de les van 28 Maart bij Back-End, heb ik Michiel en Danian geholpen met wat foutmeldingen die ze kregen bij hun code, en heb ik mee geluisterd naar de feedback van Sonja, en mee gedacht over hoe we verder konden gaan met die foutmeldingen. Ook heb ik deze les een paar wireframes gemaakt voor onze definitieve Hi-Fi versie van de app.

Op 29, 30 en 31 Maart ben ik bezig geweest met mijn onderzoek naar Sass, en deze geïmplementeerd in de code. Ik ben hier lang mee bezig geweest, omdat ik een uitgebreid onderzoek wilde doen - ik wilde namelijk mijn onderzoek voor Back-End en Front-End combineren. 

Ik liep uiteindelijk wat vast met Sass, aangezien het me steeds niet lukte om mijn modules van Sass te importeren en te compilen naar één groot bestand. Op 1 april ben ik daarom nog naar Robert toegegaan, en die heeft meegekeken met me (al lukte het nog steeds niet, maar hij gaf me wel wat handige tips om klein te beginnen met een test bestand, en door mijn variabelen in een aparte module te zetten). In de pagina over mijn onderzoek naar [sass](https://github.com/Michiel1998/Matchingapp-team2/wiki/onderzoek-yara) heb ik een uitgebreider stuk geschreven over wat er precies fout ging en hoe ik dit heb opgelost. Uiteindelijk heb ik mijn Sass code gepusht naar een aparte branch (genaamd sass), maar aangezien we het toch nog wat spannend vonden om te mergen, hebben we deze als Pull Request open laten staan.