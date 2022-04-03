




Voor het vak Backend Development is het de bedoeling dat we ons verdiepen in een onderwerp waar we meer over te weten willen komen. Aangezien het nieuw voor ons allen is, hebben we ter inspiratie een lijst met onderwerpen gekregen. Eén van de onderwerpen die er voor mij tussenuit sprong was het gebruik van Passport, de middleware voor node die uitgebreide ondersteuning biedt voor authenticatie, door middel van een gebruikersnaam of externe login methodes zoals Facebook, Google en Twitter. Voor mijn individuele opdracht heb ik met passport gewerkt, waardoor het mogelijk is om in te loggen met een emailadres en wachtwoord, maar heb ik niet de kans gekregen om onderzoek te doen naar de andere mogelijkheden binnen Passport. 

# Over authenticatie

Hebben we het over authenticatie, denken we vaak aan het inloggen met een gebruikersnaam en wachtwoord, terwijl authenticatie veel verder gaat dan enkel in kunnen inloggen met bestaande gegevens. Authenticatie is de benaming van het proces om vast te stellen of iemand of iets daadwerkelijk is wie het beweert te zijn. De technologie achter authenticatie controleert of de gebruiker zijn ingevoerde gegevens overeenkomen met de gegevens die opgeslagen staan in de database.

Er zijn verschillende soorten van authenticatie, het identificeren van een gebruiker aan de hand van een ID in combinatie met een wachtwoord, wordt gezien als Single Factor Authentication. In de loop der jaren hebben bedrijven de vorm van authenticatie versterkt. Bijvoorbeeld door tijdens het inloggen aanvullend te vragen om een unieke code in te vullen die de gebruiker op zijn mobiel ontvangt. Daarnaast zijn gezichtsherkenning en de vingerafdruk voorbeelden van deze versterkte authenticatie, ook wel Two Factor authentication genoemd.  (Build Node.js User Authentication - What is authentication?, 2019).

# Het belang van authenticatie

Authenticatie biedt organisaties de kans om hun netwerken te beveiligen door enkel geauthenticeerde gebruikers toegang te verlenen tot middelen als netwerken, databases, computer systemen en andere diensten. 


# Het verschil tussen authenticeren en authoriseren
De begrippen authenticeren en authoriseren worden regelmatig doorelkaar gehaald, terwijl deze ieder hun eigen betekenis hebben. Waar het bij authenticeren draait om het vaststellen van een geregistreerde gebruiker zijn identiteit, draait het bij authoriseren om het controleren van de rechten die een gebruiker heeft, waardoor het mogelijk is om verschillende rollen te hebben binnen een systeem.  Zo komt het authenticeren van een gebruiker altijd voor het authoriseren. Authentication - Why is authentication important in cybersecurity?, 2019).


# Authenticatie binnen Node

Zoeken we op “De beste authenticatie voor Node.js” bestaan de eerste zoekresultaten uit KeyCloack, Passport en Passport-0Auth2, waarbij Passport het hoogste aantal weekelijke downloads en Github sterren heeft. Echt hoeft dit niets betekenen, toch schijnt Passport het makkelijkst in gebruik te zijn en biedt het uitgebreide aanpassingsmogelijkheden. 

Daarnaast maakt passport het in tegenstelling tot Keycloack mogelijk voor de gebruiker om in te kunnen loggen met sociale media. Maar dit maakt Keycloack niet minder geschikt, afhankelijk van jouw doeleinded maak je een keuze uit de middleware voor jouw project. Waar Keycloak vooral database gericht is, is Passport ideaal voor authenticatie binnen applicaties. 



# Het toepassen van Passport.js

Nadat ik de basis van het veilig kunnen registreren op heb gezet door middel van Mongoose, BodyParser en Bcrypt ben ik aan de slag gegaan met het implementeren van Passport om ervoor te zorgen dat gebruikers ook daadwerkelijk kunnen inloggen met deze geregistreerde gegevens. 

![Schermafbeelding 2022-04-03 om 18 01 57](https://user-images.githubusercontent.com/94312410/161440084-a431a7da-1a6f-480d-87bb-6134f250ed58.png)

Allereerst ben ik aan de slag gegaan met het aanmaken van een passport.js bestand om hier de LocalStrategy op te zetten. Deze LocalStrategy ondersteunt ons bij de authenticatie van onze gebruikers door middel van een gebruikersnaam en bijbehorende wachtwoord. 

![Schermafbeelding 2022-04-03 om 18 04 33](https://user-images.githubusercontent.com/94312410/161440081-ce21348a-8cc9-49b5-8482-60e1332f0db4.png)

Vervolgens creëer ik een nieuwe LocalStrategy en geef ik aan dat de gegevens die gecontroleerd moet worden, het ingevoerde e-mailadres en wachtwoord moeten zijn. 

![Schermafbeelding 2022-04-03 om 18 52 31](https://user-images.githubusercontent.com/94312410/161440072-53129d5e-a5f0-4a4b-a2a4-36fc1d718063.png)

De volgende stap is om te controleren of er een e-mailadres overeenkomt met het ingevoerde e-mailadres. Als dit niet het geval is wordt er in de console aangegeven dat de ingevulde gegevens niet overeenkomen. Komen deze gegevens wel overeen worden de volgende regels code uitgevoerd.

￼

Ditzelfde doen we voor het wachtwoord. Aangezien ik gebruik heb gemaakt van Crypt wordt het ingevoerde wachtwoord met het versleutelde wachtwoord vergeleken. Komen deze wachtwoorden niet overeen gebeurd er simpelweg niets. Komen de gegevens overeen betekent dit het einde van de LocalStrategy en worden de volgende regels uitgevoerd. 
￼
![Schermafbeelding 2022-04-03 om 19 09 57](https://user-images.githubusercontent.com/94312410/161440062-cace8831-aa5e-4006-809d-db6717878611.png)

Binnen webapplicaties, worden de gegevens enkel tijdens het inloggen geauthenticeerd. Is deze authenticatie geslaagd wordt er een sessie gestart en onderhouden door middel van een cookie in de gebruiker zijn browser. Om dit proces in werking te stellen nadat het e-mailadres en het wachtwoord zijn gecontroleerd voeg ik vanuit de documentatie op passportjs.org de volgende code toe.

![Schermafbeelding 2022-04-03 om 19 13 07](https://user-images.githubusercontent.com/94312410/161440055-85642f75-8560-40e9-87df-15df7708c643.png)

Tot slot geven we aan wat er moet gebeuren zodra de gebruiker is geauthenticeerd. In dit geval zorg ik ervoor dat als het authenticeren geslaagd is, de gebruiker doorgestuurd wordt naar de pagina “Discover”. Slaagt het authenticeren niet, wordt de gebruiker doorgestuurd naar de pagina om in te kunnen loggen.

![Schermafbeelding 2022-04-03 om 19 19 52](https://user-images.githubusercontent.com/94312410/161440042-e9f04b9a-5a93-4367-9439-69f7d7b1b94b.png)
 