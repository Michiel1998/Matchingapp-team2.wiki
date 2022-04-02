# Het probleem

Amsterdam telt in totaal 3.800 horecabedrijven, waaronder 1.300 restaurants, 700 fastfoodketens, 900 cafe’s en meer dan 200 coffeeshops. Dat zijn er een heleboel, in onze applicatie hebben we weliswaar niet al deze 3.800 horecabedrijven verwerkt, maar wel een behoorlijk aantal. Van deze 3.800 horecabedrijven hebben wij er 100 in onze applicatie verwerkt. Na het inloggen worden er van deze 100 bedrijven een foto, de naam, de beoordeling, het adres en de openingstijden ingeladen. Dat is een heleboel informatie, een boel informatie die opgehaald en vervolgens weergegeven moet worden. En bij dat laatste gaat het af en toe mis, voornamelijk bij het ophalen van de afbeeldingen. Aan het begin viel het nog wel mee, maar hoe meer we toevoegde aan onze applicatie des te vaker we “🖼️” voorbij zagen komen, wat inhoudt dat de afbeelding niet geladen is. 

# Strategie

Met dit probleem in ons achterhoofd zijn we op zoek gegaan naar een bijpassende oplossing. Hoe geweldig zou het zijn als de afbeeldingen van de kroegen pas worden geladen, zodra ze nodig zijn of als er tijdelijk een afbeelding wordt weergegeven, als indicatie. 

# Oplossing

Na te hebben gezocht op dat wat het dichts in de buurt kwam van wat we probeerde te bereiken stuitte we op Lazy Loading Images. Op https://css-tricks.com/snippets/javascript/lazy-loading-images/ staat niet alleen uitgelegd wat het is en hoe het werkt, maar ook precies hoe je dit zou kunnen implementeren in je eigen project. Met deze informatie zijn we aan de gang gegaan en zijn we er uiteindelijk in geslaagd om de afbeeldingen pas in te laden zodra ze in de Viewport verschijnen, maar wordt er tijdens het laden ook een afbeelding weergegeven. Dit zorgt ervoor dat onze applicatie een stuk sneller is omdat niet alle afbeeldingen in 1 keer worden ingeladen.