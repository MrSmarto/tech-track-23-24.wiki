# Analyse van OverlayControlsComponent.svelte
OverlayControlsComponent.svelte is een essentieel onderdeel van de +page.svelte pagina binnen een interactieve choropleth kaartapplicatie. Dit component biedt gebruikersinterface-elementen voor het aanpassen van de kaartweergave op basis van tijd (jaar of maand). Hieronder wordt dit component uitgebreid geanalyseerd, met specifieke aandacht voor de interactie met relevante functies uit +page.svelte.

## Structuur van OverlayControlsComponent.svelte

```javascript
<!-- OverlayControlsComponent.svelte -->
<script>
  export let toggleMode, adjustSliderValue, handleSliderChange;
  export let isYearMode, selectedYear, selectedMonth, monthNames;
</script>

<div class="overlay-controls">
  <div class="slider-controls">
    <button on:click={toggleMode} class={isYearMode ? "active" : "inactive"}
      >Jaar</button
    >
    <button on:click={toggleMode} class={isYearMode ? "inactive" : "active"}
      >Maand</button
    >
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
        : `Jaar: ${selectedYear} - ${monthNames[selectedMonth - 1]}`}
    </div>
  </div>
</div>
```

### Uitleg van de Script Tag

#### Exports:

- toggleMode, adjustSliderValue, handleSliderChange: Functies die worden aangeroepen bij interacties met de UI-elementen.
- isYearMode, selectedYear, selectedMonth, monthNames: Variabelen die de huidige status en configuratie van de tijdselectie weerspiegelen.

#### Functionaliteit:

- Het component bevat knoppen voor het wisselen tussen jaar- en maandmodus (toggleMode) en een slider voor het selecteren van een specifiek jaar of maand (adjustSliderValue en handleSliderChange).

## Gerelateerde Functies uit +page.svelte
In +page.svelte zijn er diverse functies die direct interageren met OverlayControlsComponent.svelte.

### toggleMode Functie

```javascript
function toggleMode() {
    isYearMode = !isYearMode;
    loadData(true); 
    loadGeoJsonLayer(); 
}
```

### Uitleg

#### Functionaliteit:
- Wisselt de modus tussen jaar- en maandweergave.
- Roept loadData en loadGeoJsonLayer aan om de kaart te herladen met de nieuwe modusinstellingen.

#### adjustSliderValue Functie

```javascript
git clone https://github.com/MrSmarto/tech-track-23-24.git
```
function adjustSliderValue(isIncrement) {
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
}

#### Uitleg
Parameter: isIncrement - Een boolean die aangeeft of de slider waarde moet worden verhoogd of verlaagd.

Functionaliteit:
- Past de selectedYear of selectedMonth aan op basis van de gebruikersinteractie.
- Roept loadGeoJsonLayer aan om de kaart te herladen met de nieuwe tijdsinstelling.

### handleSliderChange Functie

```javascript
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
```

Parameter: event - Het event object van de slider verandering.

#### Functionaliteit:
- Leest de nieuwe waarde van de slider uit event en past selectedYear of selectedMonth dienovereenkomstig aan.
- Roept loadGeoJsonLayer aan om de kaart opnieuw te tekenen met de nieuwe tijdswaarde.

### Integratie en Interactie
OverlayControlsComponent.svelte integreert naadloos in +page.svelte, waarbij het nauw samenwerkt met bovengenoemde functies om de gebruikersinteractie te faciliteren.

1. Modus Wisselen: Wanneer de gebruiker schakelt tussen jaar- en maandmodus via toggleMode, wordt de weergave van de kaart dienovereenkomstig bijgewerkt.
2. Slider Interactie: De slider in het component stelt de gebruiker in staat om een specifiek jaar of maand te kiezen, wat resulteert in een directe aanpassing van de kaartweergave via adjustSliderValue of handleSliderChange.

## Gebruikersinterface en Ervaring

- Visuele Elementen: De component bevat duidelijk gelabelde knoppen en een slider, waardoor gebruikers gemakkelijk de tijd kunnen aanpassen.
- Responsieve Feedback: De UI reageert direct op gebruikersinput, wat essentieel is voor een interactieve kaarttoepassing.

## Technische Aspecten en Efficiëntie

- Modulariteit: Door deze functionaliteit in een apart component te houden, blijft de code georganiseerd en onderhoudsvriendelijk.
- Datamanagement: De interacties in OverlayControlsComponent.svelte leiden tot efficiënt datamanagement in +page.svelte, aangezien de kaart alleen wordt herladen wanneer dat nodig is.


Samenvattend speelt OverlayControlsComponent.svelte een cruciale rol in het bieden van een dynamische en interactieve gebruikerservaring op de choropleth kaart. De naadloze integratie met functies in +page.svelte toont een doeltreffend gebruik van Svelte's reactiviteit en component-gebaseerde architectuur.