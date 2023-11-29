## Week 4: Diepgaand Onderzoek en Technische Uitdagingen

### Verdere Verkenning van GeoJSON en Coördinatensystemen

In week 4 heb ik uitgebreid onderzoek gedaan naar verschillende aspecten van geojson en choropleth kaarten. Ik ontdekte dat er meerdere soorten geojson-bestanden bestaan, zoals topojson, geojson en shapefiles. Een belangrijk inzicht was dat veel landen, waaronder Nederland, verschillende coördinatensystemen gebruiken voor hun geojson-bestanden. Dit bracht de uitdaging met zich mee dat niet alle coördinatensystemen compatibel zijn met D3.js, de bibliotheek die ik wilde gebruiken voor mijn project.

### Uitdagingen met Coördinatensystemen en Geojson-conversie

Een optie die ik overwoog, was het converteren van geojson-bestanden van het RD NEW-systeem (gebruikt in Nederland) naar het WG84-systeem, dat beter compatibel is met D3.js. Echter, deze conversie bleek complex en vereiste expertise in GIS-programma's of een grondige kennis van geojson en Python, waarover ik niet beschikte. 

### Zoeken naar de Juiste Geojson-bestanden

Een alternatieve benadering was het zoeken op het internet naar de juiste Nederlandse geojson-bestanden die overeenkwamen met de gemeente- en provinciekaarten van 2002 tot 2022. Dit proces was tijdrovend en uitdagend, aangezien ik moeite had om bronnen te vinden die consistent dezelfde structuur hadden voor een reeks van verschillende geojson-bestanden. Bovendien was het vinden van geojson-bestanden die compatibel waren met mijn CBS-dataset een grote uitdaging.

### Reflectie op de Uitdagingen

Deze week stond in het teken van het overwinnen van technische hindernissen en het verkrijgen van een dieper begrip van de complexiteit van geojson en coördinatensystemen. Het was een week van intensief onderzoek en trial-and-error, wat me waardevolle inzichten gaf in de technische aspecten van datavisualisatie. Ondanks de uitdagingen en tijdsinvestering, werd het duidelijk dat het kiezen van de juiste tools en bestanden essentieel is voor het succes van mijn project.
