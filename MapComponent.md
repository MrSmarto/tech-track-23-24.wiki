# Uitgebreide uitleg van MapComponent.svelte
MapComponent.svelte is een essentieel onderdeel van de +page.svelte pagina voor een interactieve choropleth kaart die zich richt op het visualiseren van de kaart met Leaflet. Dit component is verantwoordelijk voor de weergave en interactie van de kaart. Hieronder volgt een gedetailleerde analyse van MapComponent.svelte, met een focus op de integratie en interactie met functies gedefinieerd in +page.svelte.

## Component Structuur en Code

```javascript
<script>
    // Logica voor de Leaflet-kaart
</script>

<div id="map" style="height: 660px;"></div>
```

## Uitleg van de Script Tag
MapComponent.svelte lijkt in eerste instantie enkel te bestaan uit een container voor de kaart (div met id map). De daadwerkelijke logica voor het initialiseren en beheren van de kaart wordt vanuit de +page.svelte geïmporteerd en gebruikt.

## Gerelateerde Functies uit +page.svelte
In +page.svelte zijn er meerdere functies die in directe samenhang staan met MapComponent.svelte.

### initMap Functie

```javascript
  // Functie om de kaart te initialiseren met Leaflet
  function initMap(L) {
    console.log("initMap: MapComponent");

    // Initialiseren van de Leaflet-kaart
    map = L.map("map", {}).setView([52.1326, 5.2913], 7); // Coördinaten en zoomniveau voor de initiële kaartweergave

    // Voeg een standaard tileLayer toe
    L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
      maxZoom: 19,
      attribution: "© OpenStreetMap contributors",
    }).addTo(map);
  }
```

### Uitleg

Parameter: L - De Leaflet library.

Functionaliteit:
- Initialiseert de Leaflet-kaart in de container met id map.
- Stelt de view in en voegt een standaard tileLayer toe voor de basiskaart.

### loadGeoJsonLayer Functie

```javascript
  // Functie om de GeoJSON laag te laden met de bijbehorende stijl en interacties
  function loadGeoJsonLayer() {
    // Verwijder de huidige laag als deze bestaat om de nieuwe laag te kunnen laden
    if (currentLayer) {
      map.removeLayer(currentLayer);
      console.log("Huidige laag verwijderd");
    }

    // Bepaal het pad naar de GeoJSON data op basis van het geselecteerde jaar en laagtype
    const geojsonPath = `geojson/${currentLayerType}/${currentLayerType}_${selectedYear}.geojson`;
    console.log(`GeoJSON laden van ${geojsonPath}`);

    // Haal de GeoJSON data op en voeg deze toe aan de kaart
    fetch(geojsonPath)
      .then((response) => response.json())
      .then((geojsonData) => {
        console.log("GeoJSON data geladen");
        // Creëer een nieuwe GeoJSON laag en voeg deze toe aan de kaart
        currentLayer = L.geoJSON(geojsonData, {
          style: (feature) => {
            // Bepaal de stijl voor elk geojson feature
            let regionCode = feature.properties.statcode;
            const population = getPopulation(
              regionCode.trim(),
              selectedYear,
              selectedMonth
            );
            return {
              fillColor: getColor(population, currentLayerType),
              weight: 1,
              opacity: 1,
              color: "black",
              dashArray: "1",
              fillOpacity: 1,
            };
          },
          onEachFeature: (feature, layer) => {
            // Voeg interactie toe aan elk feature
            let regionCode = feature.properties.statcode;
            const population = getPopulation(
              regionCode.trim(),
              selectedYear,
              selectedMonth
            );
            const popupContent = `<strong>${
              currentLayerType === "gemeente" ? "Gemeente" : "Provincie"
            }:</strong> ${
              feature.properties.statnaam
            }<br><strong>Populatie:</strong> ${population}`;

            // Voeg mouseover en mouseout events toe om de highlight en popup functionaliteit te regelen
            layer.on("mouseover", function (e) {
              this.openPopup();
              this.setStyle({
                fillColor: "#007bff",
                weight: 2,
                color: "black",
                fillOpacity: 1,
              });
              highlightLegend(population);
            });

            layer.on("mouseout", function (e) {
              this.closePopup();
              this.setStyle({
                fillColor: getColor(population, currentLayerType),
                weight: 1,
                opacity: 1,
                color: "black",
                dashArray: "1",
                fillOpacity: 1,
              });
              highlightLegend(null);
            });

            // Bind een popup met informatie over de regio en de bevolking
            layer.bindPopup(popupContent);
          },
        }).addTo(map);
      });
  }
```

### Uitleg

Functionaliteit:
- Verwijdert de huidige laag indien aanwezig.
- Haalt GeoJSON data op voor de huidige kaartinstellingen (currentLayerType, selectedYear).
- Voegt een nieuwe GeoJSON laag toe aan de Leaflet kaart, inclusief styling en interactie.

## Integratie en Interactie
De integratie van MapComponent.svelte met +page.svelte is cruciaal voor de functionaliteit van de kaart.

1. Kaart Initialisatie: Wanneer +page.svelte geladen wordt, roept de onMount hook de initMap functie aan, die de Leaflet-kaart initialiseert binnen MapComponent.svelte.
2. Laag Toevoegen: De loadGeoJsonLayer functie, aangeroepen vanuit verschillende delen van +page.svelte, voegt de actuele GeoJSON laag toe aan de kaart. Dit gebeurt bijvoorbeeld na het wisselen van een laag of het selecteren van een ander jaar.

## Overige Overwegingen

### Gebruikerservaring
- Interactiviteit: De Leaflet-kaart binnen MapComponent.svelte biedt een interactieve ervaring, zoals zoomen en pannen, wat cruciaal is voor het verkennen van geografische data.
- Dynamische Weergave: De kaart past zich dynamisch aan bij veranderingen in laagtype of tijdselectie, wat zorgt voor een naadloze en responsieve gebruikerservaring.

## Technische Aspecten
- Scheiding van Zorgen: Door de kaartlogica in +page.svelte te houden en MapComponent.svelte als een presentatiecomponent te gebruiken, blijft de code overzichtelijk en onderhoudbaar.
- Efficiëntie: De logica om alleen de benodigde GeoJSON data te laden en de kaart bij te werken als er daadwerkelijk wijzigingen zijn, optimaliseert de prestaties en gebruikerservaring.


Samenvattend speelt MapComponent.svelte een fundamentele rol in de visualisatie van de choropleth kaart. De nauwe integratie met +page.svelte benadrukt het belang van een goed gestructureerde en modulaire aanpak in webapplicatieontwikkeling. Hierdoor kan MapComponent.svelte effectief reageren op staatwijzigingen en acties gedefinieerd in +page.svelte, wat resulteert in een dynamische en interactieve kaartervaring voor de gebruiker.