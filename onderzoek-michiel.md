# Onderzoek Michiel over Mongoose

Mongoose makes it easier to interface with your database. By offering additional interface features like MongoDB validation, schema's and constructing better documents. It's an abstraction layer on top of MongoDB.

Laten we beginnen met MongoDB. MongoDb is een database wat data opslaat als bijvoorbeeld documenten. Over het algemeen worden deze documenten
gestructureerd in een JSON bestand.

Mongoose creeert een enorme hoeveelheid aan extra functionaliteiten voor het creeeren en werken met schema's.
Mongoose heeft momenteel 8 schematypes die worden opgeslagen met MongoDB.
Dit zijn:
* String
* Number
* Date
* Buffer
* Boolean
* Mixed
* ObjectId
* Array

Elk data type staat je toe deze te specificieren:
* Een default value
* Een custom validatie functie
* Indicatie dat een veld required is
* Een get functie die je de data kan laten manipuleren voor je het object weer terug geeft
* Een set functie dat je de data kan laten manipuleren voor het wordt opgeslagen in de database
* Creeert indexen om data sneller op te kunnen halen

Verder zijn er nog wat verdere opties,
Bijvoorbeeld, een data string type dat je de volgende opties geeft:
* Overzetten naar lowercase 
* Overzetten naar uppercase 
* Data trimmen voordat je het opslaat
* Een limiet aan data dat kan worden opgeslagen gedureden het validatie process
* Een enum dat kan kijken of een lijst aan strings valid is. 

# Wat is Mongoose?
Mongoose is een Object Data Modeling (ODM)library voor MongoDB en Node.js. Wat Mongoose doet is het managen van data en schema validatie. Het wordt gebruikt om data en code te vertalen en zo te kunnen doorgeven. 
<img width="746" alt="Screenshot 2022-04-01 at 12 22 28" src="https://user-images.githubusercontent.com/47413780/161245337-1c5f6447-fb8c-4cde-8a74-6b7c9004d03d.png">

Hierboven is gevisualiseerd hoe het object mapping gaat tussen Node.js en MongoDB via Mongoose

## Validation
Net als andere frameworks maakt Mongoose gebruik van validatie voor je de data naar de database stuurt. 
Data validatie is belangrijk om er voor te zorgen dat "slechte" data niet in je applicatie terecht komt. 
Deze data validatie gaat automatisch wanneer data wordt aaangesproken(Verstuurd,opgeghaald, opgeslagen, verwijdert)
Deze validatie heb je niet als je geen mongoose gebruikt. De validators van Mongoose zijn makkelijk te configureren, een developer kan altijd extra opties aan properties meegeven die gevalideert moeten worden.  
Hier zijn een paar voorbeelden van validators in Mongoose:
<img width="560" alt="Screenshot 2022-04-02 at 16 47 04" src="https://user-images.githubusercontent.com/47413780/161388583-eebc974e-ee95-4857-86ac-8ab30ca22b06.png">
<img width="608" alt="Screenshot 2022-04-02 at 16 47 19" src="https://user-images.githubusercontent.com/47413780/161388595-48b6d3b3-d813-42c9-bd96-1804016d2e54.png">


### Schema 
Mongo zelf is schemaloos. Maar een Mongoose schema is een document data structuur. 
In mongoose, representateerd een schema de structuur van een bepaald document, of wel helemaal of alleen een deel ervan. Het is een manier om de properties en values te bedrukken. 

Schema's laten je niet lezen en schrijven vanuit MongoDB, daar worden models voor gebruikt. 
Dit is wat ze wel doen:
* Definiëren welke properties je document heeft zodat je dit op kan slaan in MongoDB
* Definiëren van custom validatie
* Het declareren van virtuals
* Het declareren van Get en Set
* definiëren van statics en methods

### Models 
Een model beschrijft een programmeer interface voor het communiceren met de database (read, insert, update, etc)
Een Mongoose model is gecompileerde versie van een schema dat direct de route geeft van een document in de MongoDB collectie.
Een voorbeeld van een model is een document. Mongoose models zijn verantwoordelijk voor querying, creating, updating, en het verwijderen van  documenten uit de MongoDB database.


### Conclusie 
Dus een schema beantwoord met "Hoe zal de data in deze collectie eruit zien?" en het model geeft dan antwoord met "Zijn er enkele records die deze query matchen" of "voeg toe aan deze database"

## Hoe ik gebruik heb gemaakt van Schema's
Zoals je kan zien zorgt Mongoose ervoor dat ik makkelijk en flexibel schemas kan maken met veel verschillende combibaties. Met deze combinaties kan je zien hoe de data wordt georganiseerd. 
<img width="974" alt="Screenshot 2022-04-01 at 12 47 30" src="https://user-images.githubusercontent.com/47413780/161249151-9ee70744-85bc-47e5-91a1-50e77b011161.png">
<img width="649" alt="Screenshot 2022-04-01 at 12 48 05" src="https://user-images.githubusercontent.com/47413780/161249218-739696e3-b51d-48e1-96cf-67bfce2397c2.png">
<img width="453" alt="Screenshot 2022-04-01 at 12 48 26" src="https://user-images.githubusercontent.com/47413780/161249270-fc3d2cf8-1e2a-4ba1-881f-c7279edc74fc.png">
<img width="500" alt="Screenshot 2022-04-01 at 12 48 38" src="https://user-images.githubusercontent.com/47413780/161249293-0d8ed11a-2394-46ad-89cd-5fd04e398ea0.png">

## Hoe was het werken met Mongoose?
Ik vond Mongoose erg prettig werken, het was ten eerste duidelijk hoe een schema er uit moest zien en het wat er makkelijk om iets aan te passen. Er was erg veel te vinden op het internet over hoe je Mongoose het beste kon gebruiken. In de toekomst zou ik Mongoose eventueel ook gebruiken. De ingebouwde validatie zorgt ook echt voor een verbetering van je applicatie. 

## Bronnen
Munro, J. (2017, 9 oktober). An Introduction to Mongoose for MongoDB and Node.js. Code Envato Tuts+. Geraadpleegd op 1 april 2022, van https://code.tutsplus.com/articles/an-introduction-to-mongoose-for-mongodb-and-nodejs--cms-29527


Mongoose v6.2.9: Models. (z.d.). Mongoosejs. Geraadpleegd op 1 april 2022, van https://mongoosejs.com/docs/models.html

Mongoose v6.2.9: Models. (z.d.). Mongoosejs. Geraadpleegd op 1 april 2022, van https://mongoosejs.com/docs/models.html


M001: MongoDB Basics | MongoDB University. (z.d.). MongoDB Uni. Geraadpleegd op 1 april 2022, van https://university.mongodb.com/courses/M001/about?_ga=2.258741066.1919176454.1649072313-2047245957.1644245360&_gac=1.180179158.1646664050.Cj0KCQiA95aRBhCsARIsAC2xvfxctZY7lWoAp52XeEkbBmkjn-wft05lplIX8SVhyw_gM2eZFLxpi70aAiYuEALw_wcB


M001: MongoDB Basics | MongoDB University. (z.d.). MongoDB Uni. Geraadpleegd op 1 april 2022, van https://university.mongodb.com/courses/M001/about?_ga=2.258741066.1919176454.1649072313-2047245957.1644245360&_gac=1.180179158.1646664050.Cj0KCQiA95aRBhCsARIsAC2xvfxctZY7lWoAp52XeEkbBmkjn-wft05lplIX8SVhyw_gM2eZFLxpi70aAiYuEALw_wcB

