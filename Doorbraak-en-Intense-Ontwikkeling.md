# Week 5: Doorbraak en Intense Ontwikkeling

## Inleiding
Week 5 was een keerpunt in mijn project. Na een lange periode van worstelen met data en technologieën, kwam eindelijk de broodnodige doorbraak. Dankzij een bron aangedragen door Vincent [BRON](https://cartomap.github.io/nl/), kreeg ik toegang tot de juiste geojson data voor mijn project. Deze week stond in het teken van het verbinden van de complexe data met de visuele kaartweergave, en het overwinnen van enorme technische uitdagingen.

## Het Vinden van de Juiste Geojson Data
- **Belangrijke Bron**: Vincent introduceerde een bron met alle benodigde geojson data. [BRON](https://cartomap.github.io/nl/)
- **Focus op Topojson en Geojson**: Met de juiste geografische data van Nederlandse gemeenten en provincies van 2002 tot 2022, kon ik eindelijk vooruitgang boeken.

## De Uitdagingen met CBS Data
- **Enorme Hoeveelheid Data**: Mijn dataset bevatte meer dan 228.000 datapunten, wat een enorme uitdaging vormde.
- **API Limitaties**: De API van het CBS bood toegang tot slechts 10.000 datapunten per fetch, wat onpraktisch was gezien mijn behoeften.
- **Data Downloaden**: Ik besloot de data direct te downloaden in een formaat dat compatibel was met Leaflet en D3 voor het maken van een choropleth kaart.

## Data Opschonen en Formateren
- **Data Compatibel Maken**: Het omzetten van CBS-data naar een format dat geschikt is voor Leaflet/D3 was een ingewikkeld proces.
- **Ontdekking van Downloadopties**: Door de dataset in de browser verder te openen, ontdekte ik meerdere downloadopties die me in staat stelden de data in het juiste format te verkrijgen.

## Verbinden van Geojson en CBS Data
- **Connectie Uitdagingen**: Ondanks de juiste geografische data en opgeschoonde CBS-data, bleef het een uitdaging om deze effectief te verbinden in mijn code.
- **Debuggen en Herstructureren**: Ik moest mijn aanpak meerdere keren herzien, vaak vanaf het begin hercoderend, om een werkende integratie te bereiken.

## Ontwikkeling van de Applicatie
- **Functionele Ontwikkeling**: Ik begon met het stap voor stap schrijven van functies in mijn `+page.svelte` document, waar alle JavaScript, CSS en HTML samenkwamen.
- **Integratie van Functies**: Naarmate meer functies werden geïntegreerd, groeide de complexiteit van het bestand aanzienlijk.
- **Meerdere Herstarts**: De complexiteit van het debuggen leidde ertoe dat ik meermaals van voren af aan begon, wat elke keer weer een leerzame ervaring was.

## Reflectie op de Week
Deze week was zonder twijfel een van de meest intense en leerzame periodes van het project. Het was een constante strijd tussen technische beperkingen, data uitdagingen en mijn eigen leerproces. De doorbraak met de geojson-data was een moment van grote opluchting en gaf mij de nodige motivatie om door te gaan. Het verbinden van de complexe CBS-data met de geojson-lagen was een enorme uitdaging, maar ook een die ik met voldoening heb overwonnen. De ontwikkeling van de applicatie was een proces van trial-and-error, waarbij ik veel heb geleerd over het structureren van code en het beheren van complexe datastructuren. De ervaringen van deze week hebben mij beter voorbereid op de toekomstige uitdagingen in data visualisatie en applicatieontwikkeling.

## Vooruitblik
Met de belangrijkste technische hindernissen uit de weg, keek ik uit naar de volgende fase: het verfijnen van de visualisatie en het voorbereiden op de uiteindelijke presentatie. De reis was tot dusver gevuld met ups en downs, maar de kennis en ervaring die ik had opgedaan, gaven mij het vertrouwen om het project naar een succesvolle afronding te leiden.
