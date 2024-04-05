# Ontwerpen
Het leek mij een vet idee om mijn ontwerp even om te gooien. Om te gooien naar een stijl waarbij ik allemaal schuine vlakken gebruik. Ik heb in Figma een layout gemaakt die ik wil proberen te realiseren in mijn website. Binnen deze vlakken wil ik alle content gaan plaatsen die op de homepagina terecht moeten komen. Ik heb in de schets kort toegelicht wat ik waar wil hebben.

<img width="500" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/0e4da88e-e104-472b-a264-9dde7399133a">

# Interacties 
De eerste interactie gaat om het vinden van een initiatief. In het begin van de video zie je onderin het scherm een hint dat je moet scrollen. Hier kun je ook op klikken, zodra je dit doet kom je terecht op de pagina om een initiatief te zoeken. Je krijgt de keuze of je op zoek bent naar een 'Vraag' of een 'Aanbod'. Zodra je hebt geklikt op de keuze krijg je dan ook initiatieven te zien binnen je keuze. In de volgende video is te zien hoe deze interactie in werking gaat.

**DISCLAIMER:** _Wat je nu ziet op de video's is nog niet het eindresultaat van de pagina._

https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/2f55c913-a33e-4c52-a627-f9023a09c450

De volgende interactie gaat om het formulier om een initiatief aan te melden. In het begin van de video zie je alle categorieën, dit zijn 'checkboxes' met dezelfde styling. Bij een ':hover' krijgen deze categorieën de CSS-property 'scale: 1.05;' waardoor deze iets vergroten. Verder als je op de 'checkbox' klikt verandert deze naar een rode kleur van de Custom Property, zo is te zien dat je hem geselecteerd hebt. Na je selectie gemaakt te hebben wil je het formulier insturen, maar hey! Het formulier is nog niet compleet. Deze moet je eerst helemaal invullen voordat je hem mag insturen. In de volgende video is te zien hoe deze interactie in werking gaat.

**DISCLAIMER:** _Wat je nu ziet op de video's is nog niet het eindresultaat van de pagina._

https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/f06e9347-54ad-4875-96a6-90d56be18bca

De laatste interactie heeft te maken met de FAQ-pagina. Deze spreekt voor zich. Ik heb hier de 'detail' tag gebruikt in de HTML, ik denk dat het voor deze interactie een hele semantische functie is om te gebruiken. Verder heb ik met wat simpele CSS te FAQ aangekleed.

**DISCLAIMER:** _Wat je nu ziet op de video's is nog niet het eindresultaat van de pagina._

https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/45987efd-70a6-48e2-ac8c-0f009cc0ed87



# Testen
### Browser Test 
Voor deze test ga ik kijken of mijn website correct functioneert op meerdere browsers. Hierbij open ik mijn website en doorloop ik alle pagina's op zoek naar malfuncties. Hier onder is te zien of de browsers geslaagd zijn voor de test.
- Chrome [✅]
- Firefox [✅]
- Opera [✅]
- Edge [✅]

### Can I Use? test
In deze test gaan we een aantal HTML en CSS attributen testen. Dit doen wij in verschillende soorten en versies van browsers. Wij gebruiken hiervoor ook de website [Can I Use](https://caniuse.com/). Op deze website voer je je attribuut in, en dan krijg je automatisch de resultaten van de functionaliteit in elke browser.

Uit deze test gaan we 5 opvallende resultaten documenteren, om deze vervolgens te presenteren aan de klas.

#### HTML:
**type="file"** <br>
In HTML kun je de *type="file"* attribute gebruiken binnen een *input field*. Dit zorgt ervoor dat je een bestand kunt selecteren vanuit je apparaat. Uit de test komt dat dit vooral op mobiele apparaten niet erg goed ondersteund wordt door de meeste browsers. 
  
<img width="500" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/a42af0c0-8de3-4bd4-b3b0-ac91e08c2fd9">

#### CSS:
**has()** <br>
Met het *has()* attribuut kun je binnen CSS specifieker elementen selecteren. Hierdoor heb je minder classes en id's nodig. We merken dat deze selector op mobiele apparaten bij de wat minder bekende browsers niet werkt.

<img width="500" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/ae7545ce-3ca8-4f3e-a87c-5b5c9f0425e3">

**CSS Nesting** <br>
*CSS Nesting* is een manier om je CSS te structureren. Dit zorgt dus voor een beter overzicht, maar ook kun je specifieker elementen selecteren door deze te nesten binnen een element. Deze manier van structureren wordt nog niet erg goed ondersteund op verschillende mobiele browsers.

<img width="500" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/18d1a3d1-2f0d-43c5-a869-6fa77c119602">

**display: grid;** <br>
Een layout aanbrengen op een website wordt vaak gedaan met *grid*. Dit is vrij nieuwe, maar goede manier. Uit de test is dan ook te zien dat bij oudere versies van browsers de *grid* layout niet ondersteund werd. Maar dat het ondertussen overal wordt ondersteund op Opera Mini na. 

<img width="500" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/68451b5e-ae91-4e84-855f-ccd17d43895f">

**display: flex;** <br>
Naast *grid* heb je nog *flex*. Dit is ook een goede manier om een layout aan te brengen op je website. Het is interessant om te zien dat *flex* eigenlijk altijd al ondersteund is. Bij oudere versies was hiervoor wel een 'prefix' nodig zoals -webkit of -mos.

<img width="500" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/84a279c9-1c35-454c-bb56-9550daf3d988">

# Integreren
Om deze website voor iedereen zichtbaar te krijgen maak ik gebruik van Cyclic. Hierop maak ik gratis een server aan waar mijn website op kan runnen. De [link](https://gold-hatchling-hat.cyclic.app/) van de website is te vinden op de [overzichtspagina](https://github.com/TygoWolven/Sprint9-Interactive-Functionality) van deze repository.

# Sprint Review

### Feedback van de Opdrachtgever
De pagina ziet er over het algemeen een stuk beter uit als het vorige ontwerp, veel levendiger. Op de homepagina kom je langs de initiatieven, maar de inleiding hiervoor met de keuze 'Vraag' of 'Aanbod' staat vrij klein weergegeven. Mogelijk kan dit wat meer de aandacht trekken dan dat het nu doet. Als laatste kun je altijd nog meer spelen met kleuren in bijvoorbeeld de menubalk etc. voor wat meer contrast in de pagina. Iedergeval een grote verbetering op de vorige keer!