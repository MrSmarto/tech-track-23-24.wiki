# Week 5: De Diepe Duik in Dataset Verwerking

## Inleiding
Tijdens week 5 stond mijn project in het teken van het omgaan met een bijzonder complexe dataset van het Centraal Bureau voor de Statistiek (CBS), beschikbaar via [opendata.cbs.nl](https://opendata.cbs.nl/statline/portal.html?_la=nl&_catalog=CBS&tableId=37230ned&_theme=261). De dataset, getiteld "Bevolkingsontwikkeling; regio per maand", bevatte een overweldigende hoeveelheid van meer dan 178.000 datapunten die de bevolkingsontwikkeling in Nederlandse gemeenten en provincies van 2002 tot 2022 in kaart brachten.

## Uitdagingen met de CBS Dataset
- **Grootte en Complexiteit**: Met 228.403 datapunten was de dataset niet alleen groot, maar ook complex vanwege de gedetailleerde informatie per gemeente en provincie.
- **Beperkingen API**: Het CBS stelt een limiet van 10.000 datapunten per API-aanroep, wat niet voldeed aan mijn behoeften voor het project.
- **Data Opschonen**: De grootste uitdaging was het opschonen en transformeren van deze data naar een bruikbaar formaat dat compatibel is met de geojson bestanden.

<img width="754" alt="Screenshot 2023-11-30 at 10 30 07" src="https://github.com/MrSmarto/tech-track-23-24/assets/118122875/143d0e6d-a757-4ac3-a5a9-7fc1ed391936">

<img width="797" alt="Screenshot 2023-11-30 at 10 32 32" src="https://github.com/MrSmarto/tech-track-23-24/assets/118122875/9318437e-c3b6-491f-bf64-2e82b112f91f">

<img width="340" alt="Screenshot 2023-11-30 at 10 27 10" src="https://github.com/MrSmarto/tech-track-23-24/assets/118122875/275df47f-ea7c-4972-a8ae-f59dea15aa49">



## De Aanpak voor Data Verwerking
1. **Directe Download**: In plaats van de API te gebruiken, koos ik ervoor om de data rechtstreeks van de CBS-website te downloaden.
2. **Bestandsformat**: De data werd oorspronkelijk gedownload in een format dat direct leek op de weergave in de grafieken op de CBS-site. Dit was echter niet compatibel met Leaflet/D3.
3. **Ontdekken van Alternatieve Downloadopties**: Na enig onderzoek vond ik dat er meerdere downloadopties beschikbaar waren op de CBS-website, waardoor ik de data in een meer compatibel format kon verkrijgen.

## De Uitdagingen van Dataformattering
- **Herstructureren**: Het omzetten van de gedownloade data naar een formaat dat effectief kon worden gebruikt in combinatie met de geojson-lagen was een tijdrovend proces.
- **Data Compatibiliteit**: Het koppelen van de statische CBS-data aan de dynamische geojson-bestanden vereiste nauwkeurige data mapping en compatibiliteitscontroles.
- **Trial and Error**: Dit proces omvatte veel trial-and-error, waarbij ik meerdere methoden moest testen om de data correct te koppelen.


## Technieken voor Data Integratie
1. **Datapunten Reduceren**: Een eerste stap was het verminderen van het aantal datapunten door alleen relevante data te selecteren die nodig waren voor de visualisatie.
2. **Data Normaliseren**: Vervolgens was het noodzakelijk om de data te normaliseren zodat deze consistent en bruikbaar was voor visualisatiedoeleinden.
3. **Koppelen met Geojson**: Het meest cruciale deel was het koppelen van de CBS-data met de geojson-lagen, wat uiteindelijk een complexe maar bevredigende taak bleek te zijn.

## Reflectie op het Data Verwerkingsproces
- **Leercurve**: Dit proces was een steile leercurve, waarbij ik veel inzicht kreeg in het werken met grote datasets en de complexiteit van data-integratie.
- **Flexibiliteit en Geduld**: Flexibiliteit en geduld waren cruciaal gedurende dit proces. Elke mislukking leidde tot nieuwe inzichten en benaderingen.
- **Belang van Juiste Dataformaat**: Deze fase benadrukte het belang van het hebben van data in het juiste formaat voor effectieve visualisatie en integratie.

## Conclusie
De ervaring met het werken met de CBS-dataset was zowel uitdagend als leerzaam. Het vereiste een grondige aanpak van data-analyse, -opruiming en -integratie. Dit proces heeft niet alleen mijn technische vaardigheden verbeterd, maar ook mijn vermogen om problemen op te lossen en creatief te denken in termen van dataverwerking en visualisatie. De succesvolle integratie van deze complexe dataset met de geojson-bestanden was een cruciale mijlpaal in de ontwikkeling van mijn interactieve choropleth kaart en een bewijs van mijn groei als ontwikkelaar en ontwerper.
