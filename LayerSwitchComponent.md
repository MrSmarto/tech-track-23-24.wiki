# Uitgebreide uitleg van LayerSwitchComponent.svelte

LayerSwitchComponent.svelte is een cruciaal component binnen de +page.svelte pagina van de interactieve choropleth kaart. Dit component stelt gebruikers in staat om te schakelen tussen verschillende kaartlagen, zoals 'gemeente' en 'provincie'. Hieronder volgt een gedetailleerde analyse van dit component, inclusief de relatie met functies uit de +page.svelte.

## Component Structuur en Code

### Basisopzet

```javascript
<script>
    export let layerTypes, switchLayer, currentLayerType;
</script>

<div class="layer-switch-buttons">
    {#each layerTypes as type}
        <button
            on:click={() => switchLayer(type)}
            class:selected={currentLayerType === type}
        >
            {type.charAt(0).toUpperCase() + type.slice(1)}
        </button>
    {/each}
</div>
```

## Uitleg van de Script Tag

### Exports:

- layerTypes: Een array van strings die de verschillende laagtypes vertegenwoordigt.
- switchLayer: Een functie die wordt aangeroepen wanneer de gebruiker van laag wisselt.
- currentLayerType: Een string die aangeeft welk laagtype momenteel actief is.

### Functionaliteit:

- De layerTypes array wordt doorgelopen met een Svelte {#each} block. Voor elk laagtype wordt een knop gecreëerd.
- Elke knop heeft een on:click event dat de switchLayer functie aanroept met het bijbehorende laagtype.
- De class:selected binding controleert of het currentLayerType overeenkomt met het type van de knop, waardoor de gebruiker visueel kan zien welke laag momenteel actief is.

## Gerelateerde Functies uit +page.svelte
In +page.svelte zijn er meerdere functies die direct verband houden met LayerSwitchComponent.svelte.

### switchLayer Functie

```javascript
function switchLayer(layerType) {
    console.log("switchLayer: LayerSwitchComponent");
    currentLayerType = layerType;
    loadData(true);
    loadGeoJsonLayer();
}
```

#### Uitleg
- Parameter: layerType - De laag die gekozen is door de gebruiker.

#### Functionaliteit:
- Stelt het currentLayerType in op de gekozen laag.
- Roept loadData(true) aan om de data opnieuw te laden met de nieuwe laaginstelling.
- Roept loadGeoJsonLayer() aan om de kaart opnieuw te tekenen met de nieuwe laag.


### loadData en loadGeoJsonLayer Functies

```javascript
  // Functie om de bevolkingsdata te laden op basis van het geselecteerde jaar of maand
  async function loadData(forceReload = false) {
    // Controleer of er een verandering in laagtype of modus is
    if (
      !forceReload &&
      lastLayerType === currentLayerType &&
      lastMode === isYearMode
    ) {
      return; // Geen nieuwe data nodig, vroeg terugkeren
    }

    // Bepaal welk data bestand te laden
    const fileYear = `Bevolkingsontwikkeling_${currentLayerType}_per_jaar.json`;
    const fileMonth = `Bevolkingsontwikkeling_${currentLayerType}_per_maand.json`;
    const basePath = "dataset-data/";
    const dataFile = isYearMode
      ? `${basePath}${fileYear}`
      : `${basePath}${fileMonth}`;

    // Fetch de data en update de staat
    const response = await fetch(dataFile);
    const jsonData = await response.json();
    populationData = jsonData.value;
    loadGeoJsonLayer(); // Laad de nieuwe laag met de nieuwe data

    // Update de laatst gebruikte laagtype en modus
    lastLayerType = currentLayerType;
    lastMode = isYearMode;
  }
```

#### Uitleg
- Parameter: forceReload - Een boolean die aangeeft of de data geforceerd herladen moet worden.

#### Functionaliteit:
- Controleert of de laagtype of modus is veranderd. Zo niet, dan wordt de functie vroegtijdig beëindigd.
- Bepaalt welk databestand geladen moet worden op basis van het currentLayerType en isYearMode.
- Haalt de benodigde data op en slaat deze op in populationData.
- Roept loadGeoJsonLayer() aan om de nieuwe data te verwerken.


### loadGeoJsonLayer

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

#### Functionaliteit:
- Verwijdert de huidige laag indien aanwezig.
- Laadt de GeoJSON data voor de nieuwe laag.
- Voegt een nieuwe L.geoJSON laag toe aan de Leaflet kaart.
- Past styling en interactie toe op de nieuwe laag.

### Integratie en Interactie
De LayerSwitchComponent.svelte integreert naadloos met de +page.svelte door gebruik te maken van Svelte's reactiviteit en export/import mechanismen. Wanneer een gebruiker een laagtype selecteert, triggert dit een reeks acties:

1. Laag Wisselen: De gebruiker klikt op een knop in LayerSwitchComponent.svelte, wat de switchLayer functie aanroept.
2. Data Herladen: switchLayer past currentLayerType aan en roept loadData aan om de data te herladen.
3. Kaart Bijwerken: loadData haalt nieuwe data op en loadGeoJsonLayer tekent de kaart opnieuw met de nieuwe data.

## Overige Overwegingen

### Gebruikerservaring
- Visuele Feedback: De class:selected binding in LayerSwitchComponent.svelte biedt directe visuele feedback aan de gebruiker, wat essentieel is voor een intuïtieve navigatie.
- Responsiviteit: De snelle reactie van de applicatie op laagwisselingen verbetert de algemene gebruikerservaring.

### Technische Aspecten

- Modulariteit: Door de logica van laagwisseling in een apart component te houden, blijft de codebase overzichtelijk en onderhoudbaar.
- Efficiëntie: De check in loadData om alleen data te herladen wanneer nodig, voorkomt onnodige dataverzoeken en verhoogt de prestaties.


Samenvattend, LayerSwitchComponent.svelte speelt een vitale rol in het mogelijk maken van dynamische interacties op de choropleth kaart. De integratie met functies in +page.svelte illustreert een effectieve combinatie van Svelte's reactiviteit, modulaire componentstructuur en efficiënte datamanagement.