## Eerste code review

Tijdens mijn eerste code review was mijn code nog vrij rommelig. Vooral het ophalen van data ging op meerdere punten mis. Tess heeft naar mijn code gekeken en kwam tot dezelfde conclusie. Een aantal code-standaarden had ik al goed staan, maar er ontbrak nog logica, structuur en vooral een werkend diagram om mee te testen. Daarnaast gaf ze aan dat ze mijn project in deze staat niet zou kunnen overnemen.

| Vragen      | Antwoorden |
| ----------- | ----------- |
| Is alle code geschreven in ES6, d3 en Svelte?     | Ja, alle code is geschreven in ES6, d3 en Svelte       |
| Respecteert de code onze conventies? (named functions of arrow functions, vormgeving in css, of, bij data dependency, in d3)  | Ja, arrow functions        |
| Wordt de code toegelicht door middel van comments?     | Ja, de code word grotendeels toegelicht       |
| Hoe is de kwaliteit van de naamgeving van variabelen en functies, is het duidelijk wat hun rol is in de code?     | De kwaliteit is goed, je kan zien waar de functies voor worden gebruikt       |
| Kan reviewer in de code vinden: Data fetching. Hoe de UI wordt opgebouwd. Hoe de charts worden opgebouwd?     | Data fetching en UI wel, chart kan ik nog niet vinden       |
| Zou de reviewer bereid zijn om de verantwoordelijkheid over dit project over te nemen in geval van nood?     | Nee       |
| Heeft reviewer tips over de code?     | Meer notities boven de functies zodat een "reviewer" meteen ziet wat het doet. Persoonlijk zou ik de style helemaal onderaan doen omdat dit de "laatste" stap is. Een werkende chart toevoegen, misschien eerst door ChatGPT laten maken puur om te zien hoe het eruit ziet. Kijken of je de problems kan oplossen       |


## Feedback / brainstorm samen met Laura

Omdat ik vastliep met de API ben ik samen met Laura gaan zitten om te kijken waar het precies misging. De API werkt nét anders dan hoe ik de data graag wilde ophalen, en dat zorgde voor een laadtijd van ruim 20 seconden. We hebben samen op papier gezet hoe de API technisch werkt en hoe mijn huidige aanpak eruitzag. Dat gaf meteen meer overzicht en inzicht in waar de bottleneck lag. We hebben daarnaast een aantal alternatieve oplossingen besproken.

Ik ging uiteindelijk zonder concrete oplossing naar huis, maar wel met veel meer duidelijkheid. Daardoor kon ik gerichter aan de slag. De belangrijkste aanpassing die ik daarna heb doorgevoerd, is dat ik niet langer per race een aparte API-call doe. In plaats daarvan haal ik alle race data in één keer op. Hierdoor gaat de laadtijd drastisch omlaag: van ±20 losse calls naar slechts één. Daarna filter ik in JavaScript alleen de data die ik nodig heb.

![Brainstrom met Laura](https://github.com/JurienWaijenberg/TechTrack/blob/main/src/lib/assets/wiki/Brainstorm-Laura.jpg?raw=true "Brainstrom met Laura")


## User test

De user test ging goed. Ik had een aantal vragen voorbereid waarbij het lijndiagram centraal stond, omdat daarin de meeste data en het concept goed zichtbaar zijn. Door met de muis over de lijnen te gaan krijg je de exacte punten per coureur te zien. Op die manier kun je het onderlinge verschil nauwkeurig bekijken. Daarnaast laat de vorm van de lijnen zelf goed zien hoe de verschillen gedurende het seizoen zijn veranderd en dus ook de comeback van Max.

![Teams met Tân](https://github.com/JurienWaijenberg/TechTrack/blob/main/src/lib/assets/wiki/teams-met-Tan.jpg?raw=true "Teams met Tân")


## Extra code review

Omdat mijn eerste code review niet goed was en er toen ook nog weinig code stond, heb ik Tân later gevraagd om opnieuw naar mijn project te kijken. Op dat moment was ik een stuk verder en stond ook het diagram al. Deze code review was veel positiever. De structuur klopte nu, de API-logica zat goed in elkaar en de code voldeed aan alle standaarden. Volgens Tân zou hij het project in nood kunnen overnemen, een stuk beter resultaat dan mijn vorige code review.

| Vragen      | Antwoorden |
| ----------- | ----------- |
| Is alle code geschreven in ES6, d3 en Svelte?     | Ja       |
| Respecteert de code onze conventies? (named functions of arrow functions, vormgeving in css, of, bij data dependency, in d3)  | Ja        |
| Wordt de code toegelicht door middel van comments?     | Ja       |
| Hoe is de kwaliteit van de naamgeving van variabelen en functies, is het duidelijk wat hun rol is in de code?     | Kan toch meer informatie geschreven worden over de componenten en de functies       |
| Kan reviewer in de code vinden: Data fetching. Hoe de UI wordt opgebouwd. Hoe de charts worden opgebouwd?     | Het structuur van de bestanden is logisch en sluit aan met wat er op het scherm gebeurd.       |
| Zou de reviewer bereid zijn om de verantwoordelijkheid over dit project over te nemen in geval van nood?     | Ja zeker.       |
| Heeft reviewer tips over de code?     | Geen tips       |