# Screen reader test

Verbeteren van de algemene ondersteuning voor toetsenbordnavigatie legt een basis voor de volgende stap: het controleren van de pagina op correcte labels en semantiek, en op eventuele obstakels voor navigatie met een screenreader.

Wat me opvalt is dat de heading structuur goed is, hij gaat goed door de website heen en de screen reader zegt duidelijk wat alles is. Hier zijn nog wel een paar punten.

- Omdat de mobiele navigatie niet goed offscreen is, gaat hij daar ook nog door heen. Zoals geschreven in de andere test, zou ik `display: none` of `area-label-"hidden"` kunnen gebruiken. 
- In mijn footer heb ik uitklapbare links, daar gaat hij niet als button overheen. Ik zou deze focusable moet maken zodat de screen reader dit ook als buttons ziet. 
- Ik heb een image slider met ongeveer 20 fotos. Ik moet een betere beschrijving of de fotos doen. Het is nu alleen nog maar slider 1, slider 2, slider 3, etc. Ik zou eventueel ook een extra div kunnen maken die een beschrijving geeft. 

## Aria

ARIA helpt screenreaders begrijpen wat een element is en wat het doet, vooral bij interactieve of complexe UI’s waar HTML dat niet vanzelf vertelt. De carrousel is daar een voorbeeld van die hebben allemaal een aria-label. Aria-label is bedoeld om in woorden te beschrijven wat het element is of doet. Een label als "1 / 16" zegt een screenreader gebruiker niets die hoort alleen: “Knop, 1 slash 16”.

De role vertelt aan screenreaders en andere hulpmiddelen wat een element betekent of doet. HTML heeft van nature al veel betekenis (semantiek), maar zodra je custom dingen bouwt met <div> of <span>, verdwijnt die betekenis. De kinderen van de carrousel hebben een rol, met group. Maar de parent ervan niet. Dat zou aangepast kunnen worden.

Een goed teken is dat de off-screen elementen niet hinderen voor screen readers.




