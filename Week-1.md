# Analyseren
### User Stories
Als stichting of bewoner van Amsterdam West wil ik een initiatief kunnen plaatsen op de website.

> Als buurtbewoner van Amsterdam West wil ik mijzelf kunnen aanmelden bij een initiatief. Ook <br>
zou ik zelf een initiatief willen aanmaken, om zo te laten weten dat ik een dienst nodig heb.

# Ontwerpen
### Ontwerpideeën

#### Over een initiatief
Elk initiatief bevat een beschrijving. Deze beschrijving zal worden afgekapt op de overzichtspagina na een bepaald aantal 'characters', zodat er een kortere variant te zien is. Op de detailpagina zal deze wel volledig zichtbaar zijn zodat je het complete verhaal kunt lezen. Dit lijkt mij te realiseren met zowel CSS als met Javascript.

### Ontwerpschets
<img width="500" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/0bbd6c29-cd55-4c5e-ac9e-6326f43aa1c3">

### Wireflow Initiatief Aanmelden
Hier beginnen we met een Wireflow voor het aanmelden van een initiatief. Je begint op de pagina waar je kan klikken op "initiatief aanmelden". Zodra je op deze knop hebt geklikt kom je in een formulier terecht die je moet invullen. Na alles correct ingevuld te hebben kun je deze vervolgens versturen, je ziet dan een melding dat het geslaagd is! Hier krijg je nog de optie om je initiatief te bekijken.

<img width="500" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/2aa626f0-997c-4566-bbc4-e9e6b2cd61d5">

### Wireflow Initiatief Formulier
Binnen het aanmelden van een initiatief moet je een formulier invullen. Deze heb ik in de volgende Wireflow uitgewerkt. Het formulier heb ik opgebouwd in stappen, elke stap heeft zijn eigen naam en is gericht op een bepaald deel van het formulier. Stap 1 gaat om de gegevens van de gebruiker. Stap 2 gaat om het soort initiatief, of je iets zoekt of iets aanbied. Stap 3 gaat om de beschrijving van het initiatief, zodat mensen weten wat ze met je initiatief kunenn. Sommige vragen zullen "required" zijn voor het invullen van dit formulier, maar sommige vragen kunnen ook leeg gelaten worden.

<img src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/40c9f1f1-9a3f-4f88-bcf3-1880909bc7f2">

Bij Stap 4 kun je categorieën toevoegen aan je initiatief, zodat je initiatief makkelijker gevonden kan worden. Bij Stap 5 krijg je een overzicht om te kijken of je tevreden bent met alles dat je hebt ingevuld. Akkoord? Dan kun je het initiatief insturen. Zodra je het initiatief hebt ingestuurd kom je op een pagina waarin wordt verteld dat het geslaagd is, en krijg je de optie om je ingestuurde initiatief te bekijken!

<img src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/a4651b47-6021-454d-9018-8a813a670400">

Bij elke stap is ook een voortgangsbalkje te zien, zodat je weet hoe ver je bent binnen het aanmelden van je initiatief. Daarbij is ook de mogelijkheid naar de volgende stap te gaan, of een stap terug.

### UML Diagram
In dit Diagram is de structuur van mijn website te zien. Zo zie je elke pagina die ik wil aanmaken, en of er dynamische content in gebruikt gaat worden of niet. Ook zie je de routes die ik kan gaan gebruiken voor het opzetten van mijn 'server.js'.

<img width="500" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/5f2f202c-7dfa-4662-8fe1-47448bc1b36d">

# Bouwen
Nu zijn we aangekomen bij het bouwen. Ik ben best wel blij hoe de homepagina <br>
is geworden dus ga ik even laten zien hoe ik die heb gemaakt. Dit is het resultaat geworden.

<img width="700" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/db72f529-0ba0-484f-9b8c-2681d331d8b1">

Als je kijkt naar de homepagina zie je op de achtergrond allemaal lijnen, en de content is geplaats in een soort '3D gat'. Dit is wat mij de meeste moeite heeft gekost om te maken aan deze pagina. Dit is gemaakt met allemaal CSS, hiervoor heb ik gebruik gemaakt van een aantal 'divs'. Voor de 3D heb ik gebruik gemaakt van 'box-shadows' die ik in een Custom Property heb gezet. Door de juiste kleuren mee te geven aan deze 'shadow' lijkt het net 3D. Daarnaast hebben we de achtergrond met de strepen, hiervoor geef ik simpelweg een 'lineair-gradient' mee als background. Deze background laat ik zichzelf dan vaker herhalen waardoor je meerdere strepen op het scherm krijgt.

<img width="500" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/294ee537-af7e-4300-a779-d99462701fc7">
<img width="500" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/72fa29f6-af32-4848-9383-f07c40e50e41">
<img width="500" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/c3a567e5-bb90-489a-94a7-932dd0bcce9b">


# Testen

### Lighthouse Test
Ik ga voor deze leertaak even een 'Lighthouse' Test uitvoeren. <br>
Hier krijg je een globaal beeld over hoe je website functioneert. <br>
Dit zijn de resultaten uit de test:

<img width="500" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/d3256ae2-0379-428c-bd55-e7b0f90d0401">

Het is te zien dat de website op het onderdeel 'Accessibility' het <br>
slechtse heeft gescoord met 88%. Dit is dus wel interessant om te <br>
bekijken. 

<img width="500" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/5599e9d2-5240-47e9-a0c0-b6329a3166bf">
 

# Integreren

### Live Cyclic
Om deze website voor iedereen zichtbaar te krijgen maak ik gebruik van Cyclic. Hierop maak ik gratis een server aan waar ik mijn website op kan runnen. De link van de website is te vinden op de [overzichtspagina](https://github.com/TygoWolven/Sprint9-Interactive-Functionality) van deze repository.

# Code-Review

### Feedback van Suus
De EJS van het formulier ziet er netjes uit. Het lijkt erop alsof je hier veel tijd aan hebt besteedt. Verder heb je nog niet veel kunnen bouwen waardoor er een aantal dingen nog missen, denk hierbij aan de 'POST' action.