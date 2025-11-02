# Navigatie test

Voor gebruikers die geen muis kunnen of willen gebruiken, is toetsenbordnavigatie de belangrijkste manier om alles op het scherm te bereiken. Deze groep omvat onder andere mensen met motorische beperkingen, zoals een RSI of verlamming, maar ook gebruikers van screenreaders.

## Keyboard test

- Het eerste dat me opvalt op mobiel, is dat wanneer ik met Tab en Enter door het hamburger­menu navigeer, het de eerste vijf toetsen goed gaat. Daarna springt de focus volledig uit het menu, zelfs terwijl het menu nog openstaat. Ik zou het menu moeten locken, zodat de focus binnen het menu blijft zolang het geopend is behalve natuurlijk wanneer je op de sluitknop (het kruisje) drukt.

- Ik heb last van _offscreen content_ als ik met tab door mijn website navigeer, gaat die ook langs de hamburger menu die niet open staat. Als ik iets goed wil verbergen moet ik gebruik maken van `display: none` of `aria-hidden="true"`.

- In de footer, heb ik uitklapbare menutjes. Hier gaat de tab niet langs. Ik zou dit kunnen fixen door ze _Focusable_ te maken. Met de `tabIndex` zou dat kunnen. 
