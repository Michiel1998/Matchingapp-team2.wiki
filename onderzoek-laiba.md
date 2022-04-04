# Onderzoek van Laiba over Build tools / Bundlers

Voor het vak Back-end moeten wij onderzoek doen naar een topic. 
Ik heb voor de topic Bundlers gekozen. 
Ik weet zelf niet zo veel over bundlers, alleen een keer had ik gulp gedownload en verder heb ik niks ermee gedaan. 
Tijdens mijn onderzoek naar bundlers, ga ik naar populaire bundlers bekijken, ze proberen te installeren en ze daadwerkelijk te gebruiken. 

## Wat zijn bundlers?

"Build tools zijn programma's die het maken van uitvoerbare applicaties op basis van broncode automatiseren. Bouwen omvat het compileren, koppelen en verpakken van de code in een bruikbare of uitvoerbare vorm" (Techopedia, 2011).
Even makkelijk gezegd een bundler is een tool die je code bij elkaar zet of in mijn geval mijn code schoon maakt. Je kan veel verschillende taken uitvoeren met verschillende bundlers, elk bundler doet wel iets anders.

## Gekozen build tool

Ik heb naar verschillende build tools gezocht, via de website plutora (https://www.plutora.com/ci-cd-tools/software-build-tools) had ik een lijst gevonden waar de meest populaire build tools in staan. Hier zag ik Gulp staan.  "Gulp is a JavaScript task runnner that automates painful or time-consuming tasks in your development workflow, such as: bundling and minifying libraries and stylesheets, running unit tests, and running code analysis. Its purpose and features are very similar to those of Grunt." (Plutora)
Ik wist dat ik veel meer uit Gulp kon uithalen en heb uiteindelijk voor Gulp gekozen. 


## Installatie
Gulp heb ik geinstalleerd in mijn terminal met de volgende code:
`npm install --save-dev gulp`

Ik wil met Gulp mijn css /sass files schoon maken, hiervoor moest ik de extension Gulp clean css downloaden. Ik voerde deze code in mijn terminal in. 

`npm install gulp-clean-css --save-dev`

Eerst wou ik de css files compilen, voor dit had ik eerder al Gulp concat gedownload. Dit is een extension die bestanden compiled. 

`npm install --save-dev gulp-concat`


Na het installeren van gulp en de extensions, ging ik het testen door een gulpfile.js bestand aan te maken en deze code erin te zetten:
 
`function defaultTask(cb) {`
  `// place code for your default task here`
  `cb();`
`}`

`exports.default = defaultTask`

In mijn terminal typte ik in gulp en zag ik staan

<img width="500" alt="docs-gulp-command" src="https://user-images.githubusercontent.com/94360732/161508477-fe3ad5c5-271d-4f85-be59-0be56d890325.png">
(bron afbeelding gulpjs.com)

## Hoe werkt Gulp
Gulp werkt gewoon als javascript, je spreekt je variabele boven aan en daarna kan je verschillende tasks aanmaken. Met tasks geef je een opdracht om iets te doen. 

<img width="346" alt="Schermafbeelding 2022-04-04 om 11 16 30" src="https://user-images.githubusercontent.com/94360732/161513302-db8f63c6-563b-4d00-b774-d63266b6195b.png">

Verder wordt er ook pipe gebruikt. Pipe is "The readable.pipe() method attaches a Writable stream to the readable, causing it to switch automatically into flowing mode and push all of its data to the attached Writable. The flow of data will be automatically managed so that the destination Writable stream is not overwhelmed by a faster Readable stream." (Node.js, stream readable pipe destination options)
Makkelijk gezegd met pipe kan je meerdere tasks opgeven. 


## Experiment
Na het downloaden van gulp ging ik aan de slag met het schoonmaken van mijn scss files. 
Ik heb verschillende tutorials gevolgd, opgezocht en uiteindelijk mijn eigen code gemaakt. 
Ik heb de stappen van npmjs.com

<img width="575" alt="Schermafbeelding 2022-04-04 om 11 09 20" src="https://user-images.githubusercontent.com/94360732/161511973-d7ec5159-080b-452e-af6f-ca83827eafb6.png">

<img width="497" alt="Schermafbeelding 2022-04-04 om 11 09 43" src="https://user-images.githubusercontent.com/94360732/161512044-689a7687-55ea-4996-bc78-0c31d5f2c5a3.png">

Ik heb dus verschillende taken doorgegeven, bij regel 10 tot 16 wil ik mijn scss schoon maken. In mijn terminal zie ik minify staan, maar verder zie ik geen verandering aan de code, ik weet niet wat fout is gegaan


## Bron

https://www.techopedia.com/definition/16359/build-tool#:~:text=Build%20tools%20are%20programs%20that,a%20usable%20or%20executable%20form.

https://www.plutora.com/ci-cd-tools/software-build-tools

https://gulpjs.com/docs/en/getting-started/quick-start/

https://www.npmjs.com/package/gulp-concat

https://www.npmjs.com/package/gulp-clean-css

https://www.youtube.com/watch?v=imnjg2KEKdU

https://nodejs.org/api/stream.html#stream_readable_pipe_destination_options

