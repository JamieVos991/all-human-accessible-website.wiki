# Screen reader test

Verbeteren van de algemene ondersteuning voor toetsenbordnavigatie legt een basis voor de volgende stap: het controleren van de pagina op correcte labels en semantiek, en op eventuele obstakels voor navigatie met een screenreader.

Wat me opvalt is dat de heading structuur goed is, hij gaat goed door de website heen en de screen reader zegt duidelijk wat alles is. Hier zijn nog wel een paar punten.

- Omdat de mobiele navigatie niet goed offscreen is, gaat hij daar ook nog door heen. Zoals geschreven in de andere test, zou ik `display: none` of `area-label-"hidden"` kunnen gebruiken. 
- In mijn footer heb ik uitklapbare links, daar gaat hij niet als button overheen. Ik zou deze focusable moet maken zodat de screen reader dit ook als buttons ziet. 

## Alt namen

- Ik heb een image slider met ongeveer 20 fotos. Ik moet een betere beschrijving of de fotos doen. Het is nu alleen nog maar slider 1, slider 2, slider 3, etc. Ik zou eventueel ook een extra div kunnen maken die een beschrijving geeft. 
- De SVG foto's hebben geen duidelijke alt naam. De screen reader zegt niet dat dit een menu bijvoorbeeld is. 
