# Lighthouse Accessibility
WCAG (Web Content Accessibility Guidelines) zegt hoe je moet ontwerpen en coderen zodat iedereen een website kan gebruiken, ook zonder muis, zonder zicht, of met spraak- of toetsenbordbediening.
Ik heb [mijn eigen](https://jamievos991.github.io/all-human-accessible-website/web/) website voor de opdrachtgever onderzocht.

Accessibility: 78

<img width="360" alt="image" src="https://github.com/user-attachments/assets/d3ceda33-1e99-4c0c-88f9-55ab35bcbe9a" />

## Names and Labels

- When a button doesn't have an accessible name, screen readers announce it as "button", making it unusable for users who rely on screen  readers: in mijn code heb ik een `<button id="close"></button>` screen readers zien geen functie aan deze button hangen omdat het ook geen text heeft maar een svg icon. Wat ik zou moeten doen is een `<button id="close" aria-label="close"></button>` bijvoorbeeld moeten mee geven.

- Link text (and alternate text for images, when used as links) that is discernible, unique, and focusable improves the navigation experience for screen reader users: ik heb teveel anchor tags in me code die geen duidelijke verwijzing geven voor screen readers. Voor dit zou ik ook `aria-label` moeten gebruiken. Bijvoorbeeld: `<a href="Pages/LeesMeer.html" aria-label="Lees meer over het overlegplatform">`.]

## Tables and lists

- Lists do not contain only `<li>` elements and script supporting elements (`<script>` and `<template>`): In mijn code heb ik `<ul>` en `<ol>`'s staan die niet alleen `<li>`'s hebben. Ik heb bijvoorbeeld images staan. Dit is slecht voor screen readers en slechte HTML structuur. Ik moet er dus op letten dat ik alleen `<li>`'s gebruik.

- List items (`<li>`) are not contained within `<ul>, <ol>` or `<menu>` parent elements: Dit is eigenlijk het omgekeerde van het andere puntje. Ik heb `<li>` in mijn code staan, alleen staan die niet in een `<ul> <ol> of <menu>`.