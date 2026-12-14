---
title: Penpot
created: 2026-12-14 11:08:37 +0100
last_modified: 2026-12-14 11:51:56 +0100
---
# Wat is Penpot?

Penpot is een gratis, open-source ontwerpapplicatie waarmee je websites, applicaties en digitale interfaces kunt ontwerpen en **interactieve** prototypes kunt maken.  
Penpot probeert de brug te slaan tussen **webdesign en webdevelopment**. Je kunt een website visueel ontwerpen en daarbij al rekening houden met de technische manier waarop je die later met HTML, CSS en JavaScript gaat bouwen.

Je kunt het vergelijken met Figma, maar Penpot onderscheidt zich door zijn open-source karakter en de sterke integratie met webstandaarden zoals HTML, CSS, SVG, Flexbox en CSS Grid.

Website: [penpot.app](https://penpot.app/)

## Wat kun je doen met Penpot?

1. Een website visueel ontwerpen **voordatII je begint te programmeren.
2. Wireframes maken om de **structuur** van een website te bepalen.
3. Een volledig design uitwerken met kleuren, typografie en afbeeldingen.
4. **Interactieve prototypes** maken waarin je door de website kunt klikken.
5. **Herbruikbare** componenten maken, zoals knoppen, navigatiebalken en kaarten.
6. **CSS-eigenschappen bekijken** van je ontwerp.
7. **Samenwerken** met andere ontwerpers en ontwikkelaars.

{% include callout.html type='Belangrijk' content='
Penpot bouwt **niet automatisch** een volledige, productieklare website. Het helpt je het ontwerp te maken en de technische vertaling naar HTML en CSS te vergemakkelijken.
' %}

## Wat is UI en UX design?

Penpot is een zogenaamde **UI/UX-design-tool**.

Deze twee begrippen hangen nauw met elkaar samen, maar betekenen niet hetzelfde.
- **UI (User Interface):** het visuele ontwerp van een website of applicatie. Denk aan kleuren, knoppen, typografie, navigatie, afbeeldingen en lay-out.
- **UX (User Experience):** de ervaring van iemand die een website of applicatie gebruikt. Denk aan gebruiksgemak, navigatie, interacties, toegankelijkheid en gebruikersstromen.

Met Penpot kun je beide aspecten uitwerken.

## Waarom Penpot gebruiken?

**Open source en vrijheid**

Penpot is open-source software. Je kunt de broncode bekijken, aanpassen en zelfs je eigen versie van de software hosten.

Dat betekent:
- Geen afhankelijkheid van één commerciële aanbieder.
- Je kunt je eigen server gebruiken.
- Meer controle over waar je ontwerpbestanden worden opgeslagen.
- Minder afhankelijkheid van veranderende abonnementen en licenties.

**Ontwerpen met echte CSS-logica**

Dit is misschien wel het interessantste verschil voor webdevelopment.  
Veel designprogramma's werken voornamelijk met visuele positionering. Je sleept elementen naar de juiste plaats en bepaalt hun afmetingen.  
Penpot probeert veel dichter bij de manier te werken waarop een browser een website opbouwt.

Je kunt gebruikmaken van:
- CSS Flexbox.
- CSS Grid.
- Padding en margins.
- Responsive layouts.
- Constraints.
- Herbruikbare componenten.

Je ontwerpt dus niet alleen hoe iets eruitziet, maar ook hoe de verschillende onderdelen zich tegenover elkaar gedragen.

**Interessant voor developers**

Penpot is niet uitsluitend ontworpen voor grafische ontwerpers. Ook ontwikkelaars krijgen een belangrijke plaats.
Je kunt een ontwerp openen in Inspect Mode en daar de bijbehorende CSS- en SVG-eigenschappen bekijken.  
Dat maakt de overgang van ontwerp naar programmeren inzichtelijker.  

# De interessantste features voor webtechnology

## Flex Layout

Flex Layout is gebaseerd op CSS **Flexbox**.  
Je kunt elementen in een container automatisch laten schikken en bepalen hoe ze zich tegenover elkaar gedragen.

## CSS Grid

CSS Grid laat je complexe layouts maken op basis van **rijen en kolommen**.

## Responsive design en constraints

Je bepaalt hoe elementen zich gedragen wanneer hun container groter of kleiner wordt.  
Zo kun je ontwerpen maken voor **verschillende schermgroottes** zonder iedere versie volledig opnieuw te moeten tekenen.

## Components

Een component is een **herbruikbaar ontwerpelement**.  
Stel dat je een knop ontwerpt. Je kunt die knop als component opslaan en vervolgens op tientallen plaatsen gebruiken.  
Wanneer je het oorspronkelijke component aanpast, kun je die wijzigingen ook doorvoeren in de andere instanties.

**Variants**

Variants laten je verschillende versies van hetzelfde component beheren.  
Zo hoef je niet voor iedere variant een volledig nieuw component te maken.

## Design Tokens

Design tokens zijn centrale waarden die je gebruikt om je ontwerp consistent te houden.

Bijvoorbeeld:
- Primaire kleur: `#315C72`
- Achtergrondkleur: `#F5F3EF`
- Kleine spacing: `8px`
- Grote spacing: `32px`
- Border radius: `6px`

Wanneer je de primaire kleur verandert, kun je die wijziging overal laten doorwerken waar de token gebruikt wordt.  
Dit is vergelijkbaar met het werken met CSS custom properties:

```css
:root {
    --color-primary: #315C72;
    --color-background: #F5F3EF;
    --spacing-small: 8px;
    --spacing-large: 32px;
    --border-radius: 6px;
}
```

## Interactive Prototyping

Met prototyping kun je verschillende schermen aan elkaar koppelen.

Je kunt bijvoorbeeld:
- Een knop laten navigeren naar een andere pagina.
- Een menu laten openen.
- Overlays gebruiken.
- Interacties en animaties toevoegen.
- Een gebruikersstroom simuleren.

Je kunt het resultaat presenteren alsof het een echte website of applicatie is.

## Inspect Mode

Je kunt een element selecteren en informatie bekijken zoals:
- Afmetingen.
- Positie.
- Kleuren.
- Typografie.
- Margins en padding.
- CSS-eigenschappen.
- SVG-code.

Je kunt dus rechtstreeks vanuit je ontwerp informatie halen die je nodig hebt tijdens het programmeren.

{% include callout.html type='Let op' content='
De gegenereerde code is een **hulpmiddel** en niet automatisch een volledige, goed gestructureerde website. Je moet nog altijd zelf nadenken over de HTML-structuur, semantiek, toegankelijkheid en de kwaliteit van je CSS.
' %}

## Vector editing en SVG

Penpot is sterk gebaseerd op SVG.  
Je kunt zelf vectorvormen tekenen, paden aanpassen, boolean operations uitvoeren en SVG-bestanden exporteren.
