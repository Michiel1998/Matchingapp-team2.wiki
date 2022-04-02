Voor het vak Backend Development is het de bedoeling dat we ons verdiepen in een onderwerp waar we meer over te weten willen komen. Aangezien het nieuw voor ons allen is, hebben we ter inspiratie een lijst met onderwerpen gekregen. Eén van de onderwerpen die er voor mij tussenuit sprong was het gebruik van Passport, de middleware voor node die uitgebreide ondersteuning biedt voor authenticatie, door middel van een gebruikersnaam of externe login methodes zoals Facebook, Google en Twitter. Voor mijn individuele opdracht heb ik met passport gewerkt, waardoor het mogelijk is om in te loggen met een emailadres en wachtwoord, maar heb ik niet de kans gekregen om onderzoek te doen naar de andere mogelijkheden binnen Passport. 

# Over authenticatie

Hebben we het over authenticatie, denken we vaak aan het inloggen met een gebruikersnaam en wachtwoord, terwijl authenticatie veel verder gaat dan enkel in kunnen inloggen met bestaande gegevens. Authenticatie is de benaming van het proces om vast te stellen of iemand of iets daadwerkelijk is wie het beweert te zijn. De technologie achter authenticatie controleert of de gebruiker zijn ingevoerde gegevens overeenkomen met de gegevens die opgeslagen staan in de database.

Er zijn verschillende soorten van authenticatie, het identificeren van een gebruiker aan de hand van een ID in combinatie met een wachtwoord, wordt gezien als Single Factor Authentication. In de loop der jaren hebben bedrijven de vorm van authenticatie versterkt. Bijvoorbeeld door tijdens het inloggen aanvullend te vragen om een unieke code in te vullen die de gebruiker op zijn mobiel ontvangt. Daarnaast zijn gezichtsherkenning en de vingerafdruk voorbeelden van deze versterkte authenticatie, ook wel Two Factor authentication genoemd.  (Build Node.js User Authentication - What is authentication?, 2019).

# Het belang van authenticatie

Authenticatie biedt organisaties de kans om hun netwerken te beveiligen door enkel geauthenticeerde gebruikers toegang te verlenen tot middelen als netwerken, databases, computer systemen en andere diensten. 


# Het verschil tussen authenticeren en authoriseren
De begrippen authenticeren en authoriseren worden regelmatig doorelkaar gehaald, terwijl deze ieder hun eigen betekenis hebben. Waar het bij authenticeren draait om het vaststellen van een geregistreerde gebruiker zijn identiteit, draait het bij authoriseren om het controleren van de rechten die een gebruiker heeft, waardoor het mogelijk is om verschillende rollen te hebben binnen een systeem.  Zo komt het authenticeren van een gebruiker altijd voor het authoriseren. Authentication - Why is authentication important in cybersecurity?, 2019).


# Authenticatie binnen Node

Zoeken we op “De beste authenticatie voor Node.js” bestaan de eerste zoekresultaten uit KeyCloack, Passport en Passport-0Auth2, waarbij Passport het hoogste aantal weekelijke downloads en Github sterren heeft. Echt hoeft dit niets betekenen, toch schijnt Passport het makkelijkst in gebruik te zijn en biedt het uitgebreide aanpassingsmogelijkheden. Daarnaast maakt passport het in tegenstelling tot Keycloack mogelijk voor de gebruiker om in te kunnen logen met sociale media. Maar dit maakt Keycloack niet minder geschikt, afhankelijk van jouw doeleinded maak je een keuze uit de middleware voor jouw project. Waar Keycloak vooral database gericht is, is Passport ideaal voor authenticatie binnen applicaties. 



# Het toepassen van Passport.js