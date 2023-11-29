# Hoofdpagina `+page.svelte` 

De `+page.svelte` pagina is een kernonderdeel van een interactieve choropleth kaart die de bevolkingsontwikkeling in Nederland visualiseert. Deze analyse duikt diep in de details van deze pagina, waarbij de technische aspecten en de gebruikerservaring grondig worden uitgelicht.

## 1. Script Sectie Analyse

### Externe en Component Imports
Deze sectie behandelt de import van essentiële Svelte-functionaliteiten en aangepaste componenten. Belangrijke aspecten:

- Gebruik van `onMount` uit Svelte verzekert dat bepaalde functies worden uitgevoerd na de montage van de component.
- Import van diverse UI-componenten zoals `OverlayControlsComponent`, `TitleComponent`, en meer, draagt bij aan een modulaire en onderhoudbare codebasis.

```javascript
  // 1. Externe imports
  import { onMount } from "svelte";

  // 2. Component imports
  import OverlayControlsComponent from "../components/OverlayControlsComponent.svelte";
  import TitleComponent from "../components/TitleComponent.svelte";
  import LayerSwitchComponent from "../components/LayerSwitchComponent.svelte";
  import LegendComponent from "../components/LegendComponent.svelte";
  import OverlayComponent from "../components/OverlayComponent.svelte";
  import MapComponent from "../components/MapComponent.svelte";
```

### Toestandsvariabelen
Verschillende variabelen worden gedefinieerd om de staat van de applicatie te beheren. Dit omvat:

- Kaartbeheervariabelen zoals `map` en `currentLayer` die de interactie met de Leaflet-kaart regelen.
- Variabelen voor het beheer van tijdsgebonden data (`selectedYear`, `selectedMonth`) en laagtypes (`gemeente`, `provincie`).
- Configuratie van de legenda-bereiken voor verschillende laagtypes, wat bijdraagt aan de dynamische weergave van de kaart.

```javascript
  let map;
  let currentLayer;
  let currentLayerType = "gemeente";
  let selectedYear = 2002;
  let selectedMonth = 1;
  let isYearMode = true;
  let showOverlay = false;
  let populationData = {};
  let lastLayerType = null;
  let lastMode = null;
  const layerTypes = ["gemeente", "provincie"];
  const monthNames = [
    "Jan",
    "Feb",
    "Maart",
    "Apr",
    "Mei",
    "Juni",
    "Juli",
    "Aug",
    "Sep",
    "Okt",
    "Nov",
    "Dec",
  ];
```

### Reactieve Statements en Dynamische Klassenbindingen
De pagina maakt gebruik van Svelte's reactiviteit om UI-elementen bij te werken op basis van veranderende toestandsvariabelen. Dit leidt tot een responsieve gebruikerservaring waarbij de UI naadloos reageert op interacties van de gebruiker.

```javascript
  // 4. Reactieve statements en dynamische klassenbindingen
  $: monthButtonClass = isYearMode ? "inactive" : "active";
  $: yearButtonClass = isYearMode ? "active" : "inactive-with-year";
  $: rangeValues =
    currentLayerType === "gemeente"
      ? rangeValuesGemeente
      : rangeValuesProvincie;
```

### Lifecycle Hooks en Functies
De `onMount` hook initieert essentiële functies zoals de kaartinitialisatie en data-laden. Diverse andere functies zijn gedefinieerd voor kaartinitiatie, datahandling, stijlen, en interacties, zoals `initMap`, `loadData`, `getPopulation`, `loadGeoJsonLayer`, en meer. Dit zijn alle javascript functies waar ik meer over zal vertellen in de componenten pagina's.

```javascript
 // 5. Lifecycle hooks en functies
  // Functie die uitgevoerd wordt zodra de component is gemount in de DOM
  // !!! BELANGRIJK DAT DE LEAFLET WORDT GEIMPOTEERD IN DE onMount IVM NIET COMPATABEL MET DE SERVER-SIDE RENDERING !!!
  onMount(async () => {
    if (typeof window !== "undefined") {
      // Dynamisch importeren van Leaflet en de bijbehorende CSS
      const leaflet = await import("leaflet");
      const L = leaflet.default;
      await import("leaflet/dist/leaflet.css");

      // Initialisatie van de Leaflet-kaart
      initMap(L);
      loadData(true); // Eerste keer data laden
    }
  });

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

## 2. HTML Componenten
De pagina bevat verschillende Svelte-componenten die elk een specifiek onderdeel van de gebruikersinterface beheren:

### [OverlayControlsComponent]()
Beheert de interactieve sliders voor het selecteren van jaar en maand, waardoor gebruikers de kaartdata dynamisch kunnen verkennen.

```javascript
<OverlayControlsComponent
  {toggleMode}
  {adjustSliderValue}
  {handleSliderChange}
  {isYearMode}
  {selectedYear}
  {selectedMonth}
  {monthNames}
/>
```

### [TitleComponent]()
Toont de titel van de pagina, biedt een heldere en directe beschrijving van de inhoud van de kaart.

```javascript
<TitleComponent />
```

### [LayerSwitchComponent]()
Stelt gebruikers in staat te schakelen tussen verschillende geografische lagen (gemeente en provincie), wat zorgt voor flexibele data-exploratie.

```javascript
<LayerSwitchComponent {layerTypes} {switchLayer} {currentLayerType} />
```

### [LegendComponent]()
Toont een legenda die aangepast wordt op basis van de geselecteerde kaartlaag en de bijbehorende bevolkingsgegevens.

```javascript
<LegendComponent {rangeValues} />
```

### [OverlayComponent]()
Beheert een informatieve overlay die extra context en details over het project biedt.

```javascript
<OverlayComponent {showOverlay} {toggleOverlay} />
```

### [MapComponent]()
Integreert de interactieve Leaflet-kaart in de gebruikersinterface.

```javascript
<MapComponent />
```

### Extra UI Elementen
Een informatieve knop die gebruikt wordt om de overlay te tonen en te verbergen, wat bijdraagt aan een schone en niet-overbelaste interface.

```javascript
<button class="info-button" on:click={toggleOverlay}>i</button>
```

## 3. Styling
De styling wordt beheerd via een globaal CSS-bestand [`Global.css`](), wat zorgt voor een consistente look-and-feel door de hele applicatie.

```javascript
  @import "../styles/Global.css";
```

## 4. Component-specifieke Scripts
Elk component heeft zijn eigen script dat specifieke logica en functionaliteit bevat, zoals het wisselen van lagen, het weergeven van de legenda, en het beheren van de overlay.

### [LayerSwitchComponent.svelte]()
Bevat de logica voor het schakelen tussen verschillende kaartlagen.

### [LegendComponent.svelte]()
Beheert de dynamische weergave van de legenda, afhankelijk van de geselecteerde laag en bevolkingsgegevens.

### [OverlayComponent.svelte]()
Regelt de weergave en het beheer van de informatieve overlay, inclusief de zichtbaarheid en de inhoud ervan.

### [OverlayControlsComponent.svelte]()
Bevat de logica voor het beheren van de slider controls, waaronder de interactie tussen jaar- en maandmodus.

## 5. Technische en Functionele Overwegingen
De pagina maakt gebruik van moderne webtechnologieën zoals Svelte voor de front-end en Leaflet voor kaartfunctionaliteiten. Belangrijke overwegingen:

- Dynamische data-fetching en weergave zorgen voor een actuele en relevante gebruikerservaring.
- Responsive en interactieve UI-elementen verbeteren de gebruikersinteractie en -betrokkenheid.
- De gedetailleerde kaart biedt functionaliteiten zoals zoom, pan, en informatieve popups.

## 6. Algemene Beoordeling
De `+page.svelte` pagina is een uitstekend voorbeeld van een complexe, maar gebruikersvriendelijke webapplicatie. De pagina biedt:

- Een interactieve visualisatie van demografische data.
- Een gebruiksvriendelijke interface met diverse interactieve elementen.
- Een sterke technische structuur met een duidelijke scheiding van zorgen.
