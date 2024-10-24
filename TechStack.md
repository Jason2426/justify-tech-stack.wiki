# Gekozen TechStack 🗼
Static Site Generator: Astro
Headless CMS: Directus
Hosting & Deployment platform: Vercel

## Astro 🧑‍🚀
### Wat is Astro ❔
Astro is een webframework voor het bouwen van contentgestuurde websites. Het is vooral bekend voor het introduceren van een nieuwe frontend-architectuur die de complexiteit van JavaScript vermindert in vergelijking met andere frameworks. Het biedt uitstekende performance en SEO-optimalisatie, wat het bijzonder geschikt maakt voor websites waar snelheid en zichtbaarheid belangrijk zijn.

## Voordelen ✅
Met Astro kun je websites bouwen die qua performance uitzonderlijk goed zijn door onder andere partial hydration. Dit betekent dat alleen de noodzakelijke JavaScript wordt geladen, waardoor pagina's sneller laden. Dit is vooral belangrijk voor SEO en gebruikerservaring.
Daarnaast is Astro schaalbaar en flexibel. Het ondersteunt componenten uit andere frameworks zoals React, Svelte, en Vue, wat betekent dat je voor specifieke delen van je website kunt kiezen voor het framework dat het beste past bij de taak. Dit maakt je project flexibel en toekomstbestendig.

Waarom is dit nuttig? Sommige frameworks zijn beter geschikt voor specifieke componenten. Bijvoorbeeld, React heeft een grote hoeveelheid volwassen libraries die nuttig kunnen zijn bij het maken van filter- of zoekfunctionaliteiten. Dankzij de compatibiliteit van Astro kun je deze voordelen benutten zonder de hele applicatie in React te bouwen.

Astro optimaliseert ook automatisch je JavaScript door alleen noodzakelijke code te laden. Dit vermindert onnodige belasting en verhoogt de performance. Je kunt zelfs prioriteit geven aan componenten, zodat ze later laden als dat nodig is, bijvoorbeeld alleen als ze in beeld komen (Progressive Enhancement).

## Key Features 🗝️

- Static Site Generation: Astro genereert statische sites die extreem snel laden, zelfs met veel content zoals vacatures. Dit is essentieel voor een goede gebruikerservaring en SEO.
- Partial Hydration: Alleen de JavaScript die nodig is voor interactieve elementen wordt geladen. Dit betekent snellere laadtijden voor pagina's zonder veel interactie.
- Dynamic and Static Content: Het biedt een goede balans tussen statische pagina's en dynamische secties die via server-side APIs worden geladen.

## Nadelen ❌
Hoewel Astro veel voordelen biedt, is het nog relatief nieuw en minder volwassen dan bijvoorbeeld React of Next.js. Dit betekent dat er minder kant-en-klare oplossingen, libraries, en tutorials beschikbaar zijn.

Het gebruik van meerdere frameworks kan voordelig zijn voor performance, maar kan ook complexiteit toevoegen aan je project. Verkeerde combinaties kunnen leiden tot inconsistentie en onderhoudsproblemen. Het is belangrijk om een duidelijke strategie en consistentie te waarborgen bij het mixen van frameworks. Met voldoende aandacht en planning kan dit echter een krachtig voordeel bieden.

Voor grote, interactieve applicaties (zoals chat-apps of real-time samenwerkingsplatforms) kan Astro meer planning vereisen. In sommige gevallen presteren frameworks zoals Next.js of SvelteKit beter door hun uitgebreide ondersteuning voor state-management en real-time functionaliteiten.

## Directus 🐇
Directus is een Open Source Headless CMS dat helpt om data toegankelijk en beheersbaar te maken. Een groot voordeel is dat het Open Source is, waardoor je volledige controle hebt over de broncode. Dit biedt flexibiliteit en aanpasbaarheid, wat vooral belangrijk is bij projecten met specifieke datamodellen.
Een ander voordeel is dat Directus uitgebreide documentatie biedt, wat de leercurve verlaagt voor developers. Het nadeel van een kleinere community betekent echter dat er minder kant-en-klare integraties beschikbaar zijn vergeleken met grotere platforms zoals Contentful.

## Vercel 🚀
Vercel is een populaire hosting- en deploymentoplossing die geoptimaliseerd is voor frameworks zoals Astro. Het biedt naadloze integratie met Git en eenvoudige automatische deployments, waardoor het een uitstekende keuze is voor moderne webprojecten die snelle iteratie en schaalbaarheid vereisen.

## Research eXperience 🔍

### User eXperience:
Astro focust zich op performance en SEO, wat belangrijk is voor gebruikers. Snel ladende pagina’s verbeteren de gebruikerservaring en zorgen voor hogere conversie en klanttevredenheid.
### Dev eXperience:
 Voor developers kan Astro in het begin complex lijken, vooral omdat het nog een nieuw framework is en de community kleiner is. Echter, de flexibiliteit van Astro om met meerdere frameworks te werken biedt sterke voordelen zodra je het onder de knie hebt. Het vereist wel aandacht voor het voorkomen van inconsistenties bij het mixen van frameworks.
Wanneer dit goed wordt aangepakt, biedt Astro uitstekende performance en SEO-voordelen, vooral voor contentgestuurde websites zoals vacatureplatforms.

### Content Management eXperience :
Voor de DDA-vacaturewebsite is Astro een goede keuze omdat de site voornamelijk dynamische content heeft zonder al te veel interactieve elementen. Dit stelt je in staat om te focussen op performance en SEO. Hoewel er filters zijn waarbij state-management nodig is, kan je voor die specifieke componenten frameworks zoals SvelteKit of React gebruiken, wat een naadloze integratie mogelijk maakt en de performance maximaliseert.