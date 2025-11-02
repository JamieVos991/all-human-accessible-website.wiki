# Lighthouse Accessibility
WCAG (Web Content Accessibility Guidelines) zegt hoe je moet ontwerpen en coderen zodat iedereen een website kan gebruiken, ook zonder muis, zonder zicht, of met spraak- of toetsenbordbediening.
Ik heb de website van mijn [werk](https://www.dekoningalkmaar.nl/) onderzocht, die kan nog wel wat hulp gebruiken.

Accessibility: 88

<img src="https://raw.githubusercontent.com/JamieVos991/all-human-accessible-website/main/web/assets/images/Uitslag.png" width="400" alt="Uitslag Lighthouse" />


## Contrast

- **Background and foreground colors do not have a sufficient contrast ratio:** Lage contrast letters is moeilijk tot onmogelijk voor de gebruiker om te lezen. Je zou de tekst gewoon wit kunnen maken zoals de andere tekst, met een underline, pointerevents, hover effecten, etc. 
- **Links rely on color to be distinguishable:** Ik vind het een apart dat _Reserveren_ wel met een border geschreven is, dat maakt de andere links veel uit zien als gewone tekst, dit moet beter onderscheiden worden van elkaar. Geef alle links een border of geen.  

Mensen met een slechte zicht, kleurenblind zijn of slechte monitoren kunnen dit nauwelijks tot niet lezen.

<img src="https://raw.githubusercontent.com/JamieVos991/all-human-accessible-website/main/web/assets/images/NavKoning.png" width="400" alt="Nav" />

<img src="https://raw.githubusercontent.com/JamieVos991/all-human-accessible-website/main/web/assets/images/ContrastKoning.png" width="400" alt="Footer" />


## Names and labels

- **`<frame`> or `<iframe>` elements do not have a title:** Als elementen zoals een <iframe> geen titel hebben, kunnen slechtziende mensen niet weten wat de inhoud is. Zij gebruiken [screenreaders](https://developer.mozilla.org/en-US/docs/Glossary/Screen_reader), maar zonder titel kan de screenreader niet goed aangeven wat het iframe bevat.

- **Heading elements are not in a sequentially-descending order:** Deze melding betekent dat de koppen (`<h1>`, `<h2>`, `<h3>`, enz.) op de  pagina niet in de juiste volgorde staan  en dat is een probleem voor toegankelijkheid en structuur. Als niveaus worden overgeslagen (zoals van `<h1>` direct naar `<h4>`), of ze door elkaar gebruikt, raken screenreaders en zoekmachines in de war.

- Er is geen `<h1>`. `<h2>`’s en `<h4>`’s gaan door elkaar heen zonder `<h3>`. De `<h1>` is het startpunt van je contentstructuur. Alle andere koppen (`<h2>`,` <h3>`, …) horen daar logisch onder te vallen.
Mogelijk is een skip naar reserveren of skip naar menu knop voor mensen handig. Zo hoeven gebruikers niet door alle menu items, sliders, headings, evt intro secties, heen. Dit verbetert de toegankelijkheid veel.