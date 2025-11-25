## Concepten die ik heb bedacht en getest

## MLB

API: https://mlb.okta.com/

API: https://www.balldontlie.io/

De MLB is een extreem datagedreven sport, wat het voor mij gelijk interessant maakte om te onderzoeken. Bij honkbal wordt letterlijk alles opgeslagen: elke pitch, inclusief snelheid, spin, locatie en wie hem heeft gegooid. Bij elke slag wordt bijgehouden waar de bal terechtkomt, welke speler de actie maakt en wat dat betekent voor de situatie in de wedstrijd.
Daarnaast worden spelers op al deze statistieken beoordeeld, waardoor er veel mogelijkheden zijn om interessante visualisaties te bouwen.

Toch heb ik uiteindelijk niet voor de MLB gekozen. De officiële MLB API vereist een bedrijfsaccount dat eerst moet worden goedgekeurd. De alternatieve API’s zoals balldontlie lijken in eerste instantie bruikbaar, maar geven in de gratis laag te weinig toegang tot de volledige dataset. Hierdoor werd het onmogelijk om echt goede visualisaties of analyses te maken zonder beperkingen.

![Balldontlie price](https://github.com/JurienWaijenberg/TechTrack/blob/main/src/lib/assets/wiki/balldontlie.jpg?raw=true "Balldontlie price")



## Formula 1

API: https://openf1.org/#introduction

Na de beperkingen bij de MLB ben ik gaan kijken naar een andere sport die ik zelf volg: de Formule 1. Ook dit is een sport waar ongelooflijk veel data beschikbaar is. Tijdens een race wordt per auto elke milliseconde data gelogd, zoals sector­tijden, snelheden, bandenstrategieën en track position. Daarnaast is dit seizoen extra interessant als onderwerp, omdat Max Verstappen juist richting het einde van het jaar bezig is met een opvallende comeback. Dat levert niet alleen veel data op, maar ook een duidelijk verhaal om mijn visualisaties omheen te bouwen.

Een ander voordeel is dat de OpenF1 API open-source is en vrij toegankelijk, zonder ingewikkelde toegangsrestricties. Hierdoor is het een stuk makkelijker om ermee te experimenteren en live-data te gebruiken.

![Open F1](https://github.com/JurienWaijenberg/TechTrack/blob/main/src/lib/assets/wiki/openf1.jpg?raw=true "Open F1")


## Gekozen concept

Uiteindelijk heb ik gekozen voor een visualisatieproject rondom de Formule 1. De combinatie van veel beschikbare data, een toegankelijke API en een actueel en spannend verhaal (de comeback van Max Verstappen) maakt dit concept het meest geschikt voor mijn eindopdracht.

Met de OpenF1 API kan ik automatisch alle races van dit seizoen ophalen en verwerken. Daardoor kan ik per race inzichtelijk maken hoe de onderlinge verschillen zich ontwikkelen en hoe Verstappen stap voor stap dichter bij de top komt. De data is rijk genoeg om een visualisatie te bouwen.

Kortom: dit concept biedt zowel technisch als inhoudelijk genoeg diepgang om een sterke, datagedreven visualisatie te maken die ook nog eens aansluit bij een sport die ik zelf volg.