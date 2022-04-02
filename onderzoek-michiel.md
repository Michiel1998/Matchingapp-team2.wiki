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



## Schema 
Mongo zelf is schemaloos. Maar een Mongoose schema is een document data structuur. 
In mongoose, een schema representateerd de structuur van een bepaald document, of wel helemaal of alleen een deel ervan. Het is een manier om de properties en values te bedrukken.

## Models 
Een model beschrijft een programmeer interface voor het communiceren met de database (read, insert, update, etc)

## Conclusie 
Dus een schema beantwoord met "Hoe zal de data in deze collectie eruit zien?" en het model geeft dan antwoord met "Zijn er enkele records die deze query matchen" of "voeg toe aan deze database"

## Hoe ik gebruik heb gemaakt van Schema's
<img width="974" alt="Screenshot 2022-04-01 at 12 47 30" src="https://user-images.githubusercontent.com/47413780/161249151-9ee70744-85bc-47e5-91a1-50e77b011161.png">
<img width="649" alt="Screenshot 2022-04-01 at 12 48 05" src="https://user-images.githubusercontent.com/47413780/161249218-739696e3-b51d-48e1-96cf-67bfce2397c2.png">
<img width="453" alt="Screenshot 2022-04-01 at 12 48 26" src="https://user-images.githubusercontent.com/47413780/161249270-fc3d2cf8-1e2a-4ba1-881f-c7279edc74fc.png">
<img width="500" alt="Screenshot 2022-04-01 at 12 48 38" src="https://user-images.githubusercontent.com/47413780/161249293-0d8ed11a-2394-46ad-89cd-5fd04e398ea0.png">

## Bronnen
https://code.tutsplus.com/articles/an-introduction-to-mongoose-for-mongodb-and-nodejs--cms-29527
https://mongoosejs.com/docs/models.html
