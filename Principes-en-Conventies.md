## Principes

### Progressive Enhancement
Zorg dat de pagina altijd functioneel blijft, bouw eerst een stabiele basis <br>
en werk vanuit daar verder naar mooie styling en vette interacties.

### Continue Testen
Tijdens het werken aan het project, blijf continue je kleinste aanpassingen testen <br>
om te kijken of alles nog werkt naar behoren. Mocht je lange tijd niet hebben getest <br>
is er kans dat er een probleem optreed waarvan je niet weet hoe dat is gebeurd.

### Code Comments
Plaats overal binnen je code comments om een korte beschrijving te geven over welk <br>
deel van de code het gaat. Dit maakt het makkelijker voor andere frontenders om de <br>
code te lezen.

## Conventies

### Code Inspringen
**DO** <br>
Code laten inspringen met 2 spaties.

**DON'T** <br>
Code laten inspringen met 1 spatie of met tabs.

### Layouts
Over de gehele pagina dient er gebruik gemaakt te worden van schuine vlakken als layout. <br>
De primaire functie van deze vlakken hoort te zijn om een nieuwe sectie van de pagina aan te duiden.

<img width="600" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/e2a14041-097e-45ba-9e9b-e491f4497ed5">

### Titels
Alle grote titels moeten een gradient-animatie bevatten met de kleuren van de huisstijl.

<img height="75" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/8a9445ca-4382-42e3-b635-1a4cb954e066"><br>
<img height="75" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/c382df35-182d-4302-9fd0-44aaf82b8494">


### Buttons
Alle buttons die roepen om een actie moeten dezelfde styling hebben. <br>
De styling bevat een "::before pseudo-class" die met een transition verschuift.

*Static* <br>
<img width="200" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/44b6b791-0310-40c8-b85d-1b5457340217">

*Hover* <br>
<img width="200" src="https://github.com/TygoWolven/Sprint9-Interactive-Functionality/assets/144010858/83a45abe-c8ac-474b-84c4-89c28e2d3206">

### CSS Nesting
Maak gebruik van CSS Nesting om structuur aan te brengen aan de CSS. Dit zorgt voor een beter overzicht.

_(Side Note: Vanaf volgende sprint wil ik dit gaan minderen vanwege de browser compatibility.)_

### Custom Properties
Maak gebruik van Custom Properties voor properties zoals kleur, transitions, borders en dergelijke. Door dit te doen is het heel makkelijk om in 1 keer op 1 plek bijvoorbeeld alle kleuren aan te passen.
