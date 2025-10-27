# Screen reader test

Verbeteren van de algemene ondersteuning voor toetsenbordnavigatie legt een basis voor de volgende stap: het controleren van de pagina op correcte labels en semantiek, en op eventuele obstakels voor navigatie met een screenreader.

- Als ik door heading probeer heen te gaan zegt de screenreader: “Geen heading gevonden”, omdat er dus geen `<h1>` is. 

## Alt namen

- Veel Images hebben een aparte `alt` namen zoals bijvoorbeeld: “Heading 1 image de koning”, `alt` namen moeten specifieker. Ook is er een carrousel met ongeveer 16 foto’s, elke foto is een div met een background image, deze background images hebben geen alt dus heeft de screen reader geen idee wat het is. 

## Aria

- ARIA helpt screenreaders begrijpen wat een element is en wat het doet, vooral bij interactieve of complexe UI’s waar HTML dat niet vanzelf vertelt. De carrousel is daar een voorbeeld van die hebben allemaal een aria-label. Aria-label is bedoeld om in woorden te beschrijven wat het element is of doet. Een label als "1 / 16" zegt een screenreader gebruiker niets die hoort alleen: “Knop, 1 slash 16”.

- De role vertelt aan screenreaders en andere hulpmiddelen wat een element betekent of doet. HTML heeft van nature al veel betekenis (semantiek), maar zodra je custom dingen bouwt met `<div>` of `<span>`, verdwijnt die betekenis. De kinderen van de carrousel hebben een rol, met group. Maar de parent ervan niet. Dat zou aangepast kunnen worden. 

- Een goed teken is dat de off-screen elementen niet hinderen voor screen readers.

<br>

<img src="https://raw.githubusercontent.com/JamieVos991/all-human-accessible-website/main/web/assets/images/aria-label.png" width="400" alt="Aria labels" />


