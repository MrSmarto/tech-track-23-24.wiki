# Week 5: Structurering van Code in +page.svelte

## Inleiding
In week 5 van mijn project, heb ik een aanzienlijke vooruitgang geboekt in de structurering van mijn code binnen het `+page.svelte` bestand. Dit bestand bevatte de essentiële JavaScript, CSS, en HTML code die nodig was voor de functionaliteit en visualisatie van mijn interactieve choropleth kaart.

## De Kern van het Bestand
Het `+page.svelte` bestand was de spil van mijn applicatie. Hierin initialiseerde ik de Leaflet-kaart, laadde ik bevolkingsdata, en creëerde ik interactiviteit.

### JavaScript: Kernfunctionaliteiten
- **Initialisatie**: De Leaflet-kaart werd geïnitialiseerd met een standaard tileLayer.
- **Data Handling**: Functies zoals `loadData` en `getPopulation` werden gebruikt om bevolkingsdata te laden en te verwerken.
- **Interactiviteit**: Functies als `switchLayer`, `handleSliderChange`, en `toggleMode` zorgden voor interactieve elementen zoals het wisselen tussen gemeente- en provincielagen en het aanpassen van de tijdlijn.

### CSS: Styling en Responsiviteit
- **Layout**: Elementen zoals de titelcontainer, legenda, en knoppen werden gepositioneerd en gestyled.
- **Responsiviteit**: De applicatie was responsief ontworpen met aandacht voor details zoals hover-effecten en transition animaties.
- **Overlay**: Een belangrijk element was de overlay, die informatie over het project weergaf en dynamisch zichtbaar werd gemaakt.

### HTML: Structuur en Markup
- De HTML structuur omvatte verschillende containers en knoppen die nodig waren voor de gebruikersinterface van de kaart.

## Uitdagingen en Oplossingen
Het integreren van alle functionaliteiten in één bestand was een complexe taak. Ik stond voor meerdere uitdagingen:

- **Code Organisatie**: Het was essentieel om de code goed te structureren voor onderhoud en leesbaarheid.
- **Reactieve Statements**: Svelte's reactieve statements werden gebruikt om de UI dynamisch te updaten gebaseerd op gebruikersinteracties.
- **Data en UI Synchronisatie**: Het synchroniseren van de data met de UI elementen, zoals de legenda en de kaartlagen, vereiste nauwkeurige logica en testing.

## Belangrijke Functionaliteiten Uitgelicht
- **Slider en Tijdsselectie**: Een cruciaal onderdeel was de slider die het mogelijk maakte om door verschillende jaren en maanden te navigeren.
- **Legenda**: De legenda was dynamisch gekoppeld aan de bevolkingsdata, en veranderde kleuren op basis van de geselecteerde demografische waarden.
- **Interactieve Kaart**: De kaart bood interactieve functies zoals zoomen, pannen, en het tonen van pop-ups met demografische informatie.

## Reflectie op het Ontwikkelingsproces
Het ontwikkelen van de +page.svelte was een leerrijk proces waarbij ik verschillende technologieën en methoden toepaste:

- **Samenwerking en Community Hulp**: De steun van communities zoals StackOverflow, Svelte en Leaflet was onmisbaar.
- **Trial-and-Error**: Het proces was veel trial-and-error, maar elke fout leidde tot nieuwe inzichten en oplossingen.
- **Documentatie en Best Practices**: Het naleven van goede codeerpraktijken en het grondig documenteren van mijn code hielpen me bij het navigeren door complexe problemen.

## Conclusie
Tegen het einde van week 5 had ik een solide basis gelegd in mijn `+page.svelte` bestand. Alle essentiële functionaliteiten waren geïmplementeerd en de applicatie was klaar voor verfijning en verdere ontwikkeling. Deze fase was cruciaal in het vormgeven van mijn interactieve choropleth kaart en legde de basis voor het succesvol afronden van mijn project.

# Gehele code
```javascript
<script>
  import { onMount } from "svelte";

  // Staat en variabelen voor de applicatie
  let map; // De kaartinstantie
  let currentLayer; // De huidige kaartlaag die de geografische data toont
  let currentLayerType = "gemeente"; // De huidige type laag, standaard 'gemeente'
  let selectedYear = 2002; // Het geselecteerde jaar voor data weergave
  let selectedMonth = 1; // De geselecteerde maand voor data weergave
  let isYearMode = true; // Vlag om te schakelen tussen jaar- en maandmodus
  let showOverlay = false;
  const layerTypes = ["gemeente", "provincie"]; // Beschikbare laagtypes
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
  ]; // Namen van de maanden
  let populationData = {}; // Object voor opgeslagen bevolkingsdata
  let lastLayerType = null; // Vorige laagtype, gebruikt om te controleren of update nodig is
  let lastMode = null; // Vorige modus (jaar of maand), gebruikt voor dezelfde check

  // Definities voor de bereiken van de legenda voor gemeenten en provincies
  let rangeValuesGemeente = [
    { value: 300000, label: "300,000 - 900,000+", color: "#800026" },
    { value: 100000, label: "100,000 - 299,999", color: "#BD0026" },
    { value: 40000, label: "40,000 - 99,999", color: "#E31A1C" },
    { value: 20000, label: "20,000 - 39,999", color: "#FC4E2A" },
    { value: 10000, label: "10,000 - 19,999", color: "#FD8D3C" },
    { value: 7500, label: "7,500 - 9,999", color: "#FEB24C" },
    { value: 5000, label: "5,000 - 7,499", color: "#FED976" },
    { value: 2500, label: "2,500 - 4,999", color: "#FFEDA0" },
    { value: 1000, label: "1,000 - 2,499", color: "#C7E9B4" },
    { value: 0, label: "0 - 999", color: "#E5F5E0" },
  ];

  // Definities voor de bereiken van de legenda voor gemeenten en provincies
  let rangeValuesProvincie = [
    { value: 3500000, label: "3,500,000+", color: "#800026" },
    { value: 3000000, label: "3,000,000 - 3,499,999", color: "#BD0026" },
    { value: 2500000, label: "2,500,000 - 2,999,999", color: "#E31A1C" },
    { value: 2000000, label: "2,000,000 - 2,499,999", color: "#FC4E2A" },
    { value: 1500000, label: "1,500,000 - 1,999,999", color: "#FD8D3C" },
    { value: 1000000, label: "1,000,000 - 1,499,999", color: "#FEB24C" },
    { value: 750000, label: "750,000 - 999,999", color: "#FED976" },
    { value: 500000, label: "500,000 - 749,999", color: "#FFEDA0" },
    { value: 250000, label: "250,000 - 499,999", color: "#C7E9B4" },
    { value: 0, label: "0 - 249,999", color: "#E5F5E0" },
  ];

  // Functie die uitgevoerd wordt zodra de component is gemount in de DOM
  // !!! BELANGRIJK DAT DE LEAFLET WORDT GEIMPOTEERD IN DE onMount IVM NIET COMPATIBEL MET DE SERVER-SIDE RENDERING !!!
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
    map = L.map("map", {
      // Voeg fullscreenControl toe aan de kaart
      fullscreenControl: true,
      fullscreenControlOptions: {
        position: "topleft", // Kies waar de fullscreen-knop verschijnt
      },
    }).setView([52.1326, 5.2913], 7);

    // Voeg een standaard tileLayer toe
    L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
      maxZoom: 19,
      attribution: "© OpenStreetMap contributors",
    }).addTo(map);
  }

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

  // Functie om de bevolking te halen voor een gegeven regio, jaar en maand
  function getPopulation(regionCode, year, month) {
    // Bepaal de periode string op basis van jaar of maand modus
    const period = isYearMode
      ? `${year}JJ00`
      : `${year}MM${String(month).padStart(2, "0")}`;
    let population = "Onbekend"; // Standaard waarde indien geen data gevonden

    // Loop door de bevolkingsdata om de juiste waarde te vinden
    for (let key in populationData) {
      let jsonRegionCode = populationData[key].RegioS.trim();

      // Vergelijk regiocode en periode om de bevolkingswaarde te vinden
      if (
        jsonRegionCode === regionCode &&
        populationData[key].Perioden === period
      ) {
        population = populationData[key].BevolkingAanHetBeginVanDePeriode_1;
        break; // Stop de loop zodra de waarde gevonden is
      }
    }

    // Log een bericht indien geen data gevonden
    if (population === "Onbekend") {
      console.log(`Geen data gevonden voor: ${regionCode}, Periode: ${period}`);
    }

    return population; // Geef de gevonden bevolkingswaarde terug
  }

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

  // Functie om de kleur te bepalen op basis van de bevolkingsgrootte en laagtype
  function getColor(population, layerType) {
    // Return de kleur afhankelijk van de populatie grootte en of het een gemeente of provincie is
    // Kleurenschaal voor provincies
    if (layerType === "provincie") {
      return population > 3500000
        ? "#800026"
        : population > 3000000
        ? "#BD0026"
        : population > 2500000
        ? "#E31A1C"
        : population > 2000000
        ? "#FC4E2A"
        : population > 1500000
        ? "#FD8D3C"
        : population > 1000000
        ? "#FEB24C"
        : population > 750000
        ? "#FED976"
        : population > 500000
        ? "#FFEDA0"
        : population > 250000
        ? "#C7E9B4"
        : "#E5F5E0";
    } else {
      // Return de kleur afhankelijk van de populatie grootte en of het een gemeente of provincie is
      // Kleurenschaal voor gemeenten
      return population > 1200000
        ? "#800026"
        : population > 1000000
        ? "#BD0026"
        : population > 800000
        ? "#E31A1C"
        : population > 600000
        ? "#FC4E2A"
        : population > 400000
        ? "#FD8D3C"
        : population > 200000
        ? "#FEB24C"
        : population > 100000
        ? "#FED976"
        : population > 50000
        ? "#FFEDA0"
        : population > 25000
        ? "#C7E9B4"
        : "#E5F5E0";
    }
  }

  // Functie om de legenda te highlighten gebaseerd op de huidige bevolking die wordt gehoverd
  function highlightLegend(population) {
    // Controleer of we de populatie als een getal hebben.
    population = Number(population);

    // Selecteer alle items in de legenda
    const legendItems = document.querySelectorAll(".legend .item");
    legendItems.forEach((item) => {
      // Verkrijg de waarde van de populatie voor dit legenda-item.
      const rangeValue = Number(item.dataset.value);
      const colorBox = item.querySelector(".legend-icon");

      // Controleer of de populatie binnen het bereik valt van dit item.
      if (population >= rangeValue) {
        colorBox.style.border = "2px solid black"; // Vervangt de transparante rand
        colorBox.style.borderRadius = "50%"; // Maakt de border cirkelvormig
      } else {
        colorBox.style.border = "2px solid transparent"; // Behoudt de transparante rand
      }
    });
  }

  // Functie om de kaartlaag te wisselen tussen gemeente en provincie
  function switchLayer(layerType) {
    // Stel het nieuwe laagtype in en laad de data opnieuw
    // ...wisselen tussen gemeente en provincie en herladen van de laag...
    currentLayerType = layerType;
    loadData(true); // Forceer het herladen van data
    loadGeoJsonLayer();
  }

  // Functie om de waarde van de slider te hanteren en de kaart opnieuw te laden
  function handleSliderChange(event) {
    // Logica voor het veranderen van de slider waarde
    if (isYearMode) {
      selectedYear = Math.min(Number(event.target.value), 2022); // Aangepast naar 2022
    } else {
      // Voor maanden, controleer of het geselecteerde jaar 2022 is
      if (selectedYear === 2022) {
        selectedMonth = Math.min(Number(event.target.value), 12); // Beperk tot december in 2022
      } else {
        selectedMonth = Number(event.target.value);
      }
    }
    loadGeoJsonLayer(); // Herlaad de laag met de nieuwe waarden
  }

  // Functie om de waarde van de slider te verhogen of te verlagen
  function adjustSliderValue(isIncrement) {
    // Logica voor jaar aanpassen
    if (isYearMode) {
      selectedYear = isIncrement
        ? Math.min(selectedYear + 1, 2022) // Aangepast naar 2022
        : Math.max(selectedYear - 1, 2002);
    }
    // Logica voor maand aanpassen
    else {
      // Aangepast voor de maand, alleen beperken tot 12 als het jaar 2022 is
      selectedMonth = isIncrement
        ? selectedYear === 2022
          ? Math.min(selectedMonth + 1, 12)
          : Math.min(selectedMonth + 1, 12)
        : Math.max(selectedMonth - 1, 1);
    }
    loadGeoJsonLayer(); // Herlaad de laag met de nieuwe waarden
  }

  // Functie om te schakelen tussen jaar en maand modus
  function toggleMode() {
    // Schakel tussen jaar en maand modus en laad de data opnieuw
    // ...schakelen tussen modi en herladen van data...
    isYearMode = !isYearMode;
    loadData(true); // Forceer het herladen van data
    loadGeoJsonLayer();
  }

  function toggleOverlay() {
    showOverlay = !showOverlay;
  }

  $: rangeValues =
    currentLayerType === "gemeente"
      ? rangeValuesGemeente
      : rangeValuesProvincie;

  // Dynamische klassenbindingen op basis van de huidige modus
  $: monthButtonClass = isYearMode ? "inactive" : "active";
  $: yearButtonClass = isYearMode ? "active" : "inactive-with-year";
</script>

<div class="your-main-container">
  <div class="overlay-controls">
    <div class="slider-controls">
      <button on:click={toggleMode} class={yearButtonClass}>Jaar</button>
      <button on:click={toggleMode} class={monthButtonClass}>Maand</button>
      <div class="slider-buttons">
        <button on:click={() => adjustSliderValue(false)}>&lt;</button>
        <input
          type="range"
          min={isYearMode ? "2002" : "1"}
          max={isYearMode ? "2022" : selectedYear === 2022 ? "12" : "12"}
          step="1"
          value={isYearMode ? selectedYear : selectedMonth}
          on:change={handleSliderChange}
          class="year-slider"
        />
        <button on:click={() => adjustSliderValue(true)}>&gt;</button>
      </div>
      <div class="year-month-display">
        {isYearMode
          ? `Jaar: ${selectedYear}`
          : `Jaar: ${selectedYear} -  ${monthNames[selectedMonth - 1]}`}
      </div>
    </div>
  </div>

  <div class="title-container">
    <div class="title">Nederlandse bevolkingsontwikkeling</div>
  </div>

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

  <div class="legend">
    <div class="subtitle">Populatie</div>
    <!-- Subtitel toegevoegd -->
    {#each rangeValues as range}
      <div class="item" data-value={range.value}>
        <i
          class="legend-icon"
          style="background: {range.color}; border-radius: 50%;"
        />
        <span class="label">{range.label}</span>
      </div>
    {/each}
  </div>

  <!-- Info knop -->
  <button class="info-button" on:click={toggleOverlay}>i</button>

  <!-- Overlay -->
  {#if showOverlay}
    <div class="overlay">
      <button class="close-button" on:click={toggleOverlay}>&times;</button>
      <div class="overlay-content">
        <h2 class="h2-overlay">Project Informatie</h2>
        <p>
          Welkom bij dit interactieve project dat de bevolkingsontwikkeling in
          Nederland visualiseert. Deze choropleth-kaart is ontworpen om
          gebruikers een intuïtieve en gedetailleerde kijk te bieden op
          demografische veranderingen per gemeente en provincie door de jaren
          heen.
        </p>
        <p>
          <strong>De kaart biedt verschillende interactieve functies:</strong>
        </p>
        <h3>1</h3>
        <p class="italic">
          Zoom in op specifieke regio's voor gedetailleerde demografische
          gegevens.
        </p>
        <br />
        <h3>2</h3>
        <p class="italic">
          Wissel tussen 'Gemeente' en 'Provincie' modus om verschillende
          geografische niveaus te verkennen.
        </p>
        <br />
        <h3>3</h3>
        <p class="italic">
          Gebruik de tijdschuifregelaar om veranderingen door de jaren heen te
          bekijken, beschikbaar in zowel jaar- als maandmodus.
        </p>
        <br />
        <h3>4</h3>
        <p class="italic">
          Bekijk de legenda voor een kleurenschaal die de bevolkingsdichtheid
          per gebied aangeeft.
        </p>
        <br />

        <h3>Kleurenschaal</h3>
        <p>
          De kleuren op de kaart variëren van lichtgroen (lage
          bevolkingsdichtheid) tot dieprood (hoge bevolkingsdichtheid), waardoor
          in één oogopslag duidelijk wordt welke gebieden de meeste inwoners
          hebben.
        </p>

        <h3>Technologie</h3>
        <p>
          Deze kaart is gebouwd met moderne webtechnologieën, waaronder Svelte
          voor de front-end en Leaflet voor de kaartfunctionaliteiten. De data
          is zorgvuldig verzameld en samengesteld uit betrouwbare bronnen,
          voornamelijk het Centraal Bureau voor de Statistiek (CBS).
        </p>

        <h3>Het doel</h3>
        <p>
          Het doel van dit project is om een gebruiksvriendelijk en visueel
          aantrekkelijk platform te bieden voor iedereen die geïnteresseerd is
          in de bevolkingsdynamiek van Nederland. Of je nu een student,
          onderzoeker, beleidsmaker of gewoon nieuwsgierig bent, deze kaart
          biedt waardevolle inzichten in de demografische ontwikkelingen van ons
          land.
        </p>

        <h3>Contact</h3>
        <p>
          Ik hoop dat je dit hulpmiddel nuttig vindt en ik nodig je uit om de
          verschillende functies te verkennen. Voor vragen of feedback kun je
          contact met mij opnemen via <span class="italic"
            >[https://github.com/MrSmarto]</span
          >.
        </p>
      </div>
    </div>
  {/if}

  <div id="map" style="height: 660px;" />
</div>

<style>
  /* Algemene stijl voor overlay-controls zoals slider en jaar/maand knoppen */
  .overlay-controls {
    position: absolute;
    display: flex;
    justify-content: center;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 1000; /* Zorgt dat het element bovenaan in de stapelvolgorde staat */
    background: white;
    padding: 10px;
    border-radius: 5px; /* Afgeronde hoeken */
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.3); /* Schaduweffect */
  }

  /* Stijl voor de groepering van slider-controls */
  .slider-controls {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px; /* Ruimte tussen elementen */
  }

  /* Stijl voor de individuele slider-buttons */
  .slider-buttons {
    display: flex;
    align-items: center;
  }

  /* Standaardstijl voor slider-buttons */
  .slider-buttons button {
    background-color: #ccc;
    border: none;
    cursor: pointer;
    padding: 5px 10px;
    transition: background-color 0.3s ease; /* Vloeiende overgang voor hover-effect */
  }

  /* Hover-effect voor slider-buttons */
  .slider-buttons button:hover {
    background-color: #007bff; /* Verandering van achtergrondkleur bij hover */
    color: white;
  }

  /* Stijl voor de weergave van jaar/maand */
  .year-month-display {
    margin: 0 10px;
  }

  /* Stijl voor de slider zelf */
  .year-slider {
    margin: 0 10px;
  }

  /* Stijl voor actieve en inactieve jaar/maand knoppen */
  .active,
  .inactive {
    padding: 5px 10px;
    border: none;
    cursor: pointer;
    transition: background-color 0.3s, color 0.3s;
  }

  /* Stijl voor actieve knoppen (jaar/maand) */
  .active {
    background-color: #007bff;
    color: white;
  }

  /* Stijl voor inactieve knoppen (jaar/maand) */
  .inactive {
    background-color: #ccc;
    color: black;
  }

  /* Hover-effect voor inactieve knoppen */
  .inactive:hover {
    background-color: #007bff;
    color: white;
  }

  /* Speciale stijl voor de jaar-knop wanneer maand-knop actief is */
  .inactive-with-year {
    background-color: #007bff;
    color: black;
  }

  /* Stijl voor de titelcontainer bovenaan de pagina */
  .title-container {
    position: absolute;
    top: 10px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 1000;
    width: 400px;
    text-align: center;
    margin-top: 10px;
  }

  /* Stijl voor de titeltekst */
  .title {
    background-color: white;
    font-weight: bold;
    height: 35px;
    line-height: 35px;
    border-radius: 5px;
    margin-bottom: 5px;
  }

  /* Stijl voor de knoppen om te schakelen tussen gemeente en provincie */
  .layer-switch-buttons {
    position: absolute;
    top: 55px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 1000;
    display: flex;
    justify-content: center;
  }

  /* Standaardstijl voor knoppen binnen layer-switch-buttons */
  .layer-switch-buttons button {
    background-color: #ccc;
    border: 1px solid #ccc;
    border-radius: 0px 0px 4px 4px;
    cursor: pointer;
    width: 150px;
    transition: background-color 0.3s ease;
  }

  /* Hover-effect voor niet-geselecteerde knoppen */
  .layer-switch-buttons button:not(.selected):hover {
    background-color: #007bff;
    color: white;
  }

  /* Stijl voor geselecteerde knop */
  .layer-switch-buttons button.selected {
    background-color: #007bff;
    color: white;
    border-color: #007bff;
  }

  /* Stijl voor de legenda */
  .legend {
    position: absolute;
    left: 17px;
    top: 42.5%;
    transform: translateY(-50%);
    background: white;
    padding: 10px;
    border-radius: 5px;
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.3);
    border: 2px solid rgba(0, 0, 0, 0.2);
    z-index: 1001;
    width: 200px;
  }

  /* Stijl voor de subtitel in de legenda */
  .legend .subtitle {
    text-align: left; /* Links uitlijnen */
    font-weight: bold;
    margin-bottom: 15px;
  }

  /* Stijl voor labels (aantallen) in de legenda */
  .legend .label {
    flex-grow: 1;
    text-align: left; /* Tekst links uitlijnen */
  }

  /* Stijl voor items in de legenda, verdeelt ruimte tussen tekst en iconen */
  .legend .item {
    display: flex;
    align-items: center;
    margin-bottom: 5px;
  }

  /* Stijl voor de iconen in de legenda */
  .legend .legend-icon {
    width: 18px;
    height: 18px;
    display: inline-block;
    margin-left: 8px; /* Ruimte naast de iconen */
    opacity: 0.7;
    border: 2px solid transparent; /* Voeg een transparante rand toe */
    border-radius: 50%; /* Behoud de cirkelvorm */
    order: 2; /* Plaatst de iconen aan de rechterkant */
  }

  /* Stijl voor de informatieknop */
  .info-button {
    border-radius: 5px;
    font-size: 20px;
    position: absolute;
    top: 85px;
    left: 17.5px;
    padding: 5px 13px;
    z-index: 1001;
    background-color: #fff;
    border: 2px solid rgba(0, 0, 0, 0.2);
  }

  /* Hover-effect voor de informatieknop */
  .info-button:hover {
    background-color: #f0f0f0;
  }

  /* Stijl voor de overlay */
  .overlay {
    position: absolute;
    top: 85px;
    left: 17.5px;
    width: 294px;
    height: 554px;
    background-color: white;
    border-radius: 10px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
    padding: 10px;
    z-index: 1005;
    overflow-y: auto; /* Zorgt voor scrollbaarheid bij veel inhoud */
    transition: opacity 0.5s, visibility 0.5s;
    opacity: 0;
    visibility: hidden;
  }

  /* Stijl voor de inhoud van de overlay */
  .overlay-content {
    text-align: center;
    padding-left: 20px; /* Voegt witruimte toe aan de linkerkant */
    padding-right: 20px; /* Voegt witruimte toe aan de rechterkant */
  }

  /* Stijl voor de sluitknop van de overlay */
  .close-button {
    position: absolute;
    top: 5px;
    right: 6px;
    border-radius: 5px;
    font-size: 20px;
    padding: 2px 9px;
    color: white;
    background-color: black;
    border: 2px solid rgba(0, 0, 0, 0.2);
    cursor: pointer;
  }

  .close-button:hover {
    background-color: #f0f0f0;
    color: black;
  }

  /* Zorgt ervoor dat de overlay zichtbaar wordt als showOverlay waar is */
  .your-main-container :global(.overlay) {
    opacity: 1;
    visibility: visible;
  }

  .h2-overlay {
    margin-top: -3px;
  }

  /* Stijl voor cursieve tekst */
  .italic {
    font-style: italic;
  }

  /* Stijl voor de kaartcontainer */
  #map {
    height: 100%;
    width: 100%;
  }

  /* Algemene stijl voor knoppen */
  button {
    padding: 5px 10px;
    border: none;
    cursor: pointer;
  }
</style>


```
