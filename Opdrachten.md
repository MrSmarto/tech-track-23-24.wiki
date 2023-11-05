# Dinsdag

## Exercise 1: Normalizing an Array of Mixed Data Types

In deze oefening heb ik een array `data` met gemengde datatypes. mijn taak is om alle elementen te normaliseren naar getallen. Dit is een veelvoorkomend probleem wanneer ik bijvoorbeeld data uit verschillende bronnen moet halen en een consistente datatype nodig heb.

Ik maak gebruik van de `map()` methode, die een nieuwe array retour stuurt met de resultaten van het uitvoeren van een functie voor elk array-element.

Hier is de JavaScript-functie die deze taak uitvoert:

```javascript
const data = [
  1,
  2,
  "3",
  "4",
  5
];

function normalizeData(array) {
  return array.map(element => Number(element));
}

console.log(normalizeData(data));
```

## Exercise 2: Capitalizing Strings in an Array

In deze oefening krijg ik een array `data` met strings die inconsistent gebruik maken van hoofdletters. Het doel is om elke string te converteren naar lowercase met een hoofdletter als eerste karakter.

De functie `capitalizeStrings` maakt gebruik van de `map()` methode om over elk element van de array te kijken, en past dan ook string manipulatie toe om dit probleem te kunnen oplossen.

Hier is de JavaScript-functie voor deze bewerking:

```javascript
const data = [
  "robert",
  "vincent",
  "lAuRa",
  "Cas",
  "wIMER",
  "rOOs"
];

function capitalizeStrings(array) {
  return array.map(name =>
    name.charAt(0).toUpperCase() + name.slice(1).toLowerCase()
  );
}

console.log(capitalizeStrings(data));
```



## Exercise 3: Transforming and Normalizing an Array of Objects

In de derde oefening heb ik een array van objecten die een paar inconsistenties heeft in de datastructuur. Ik moet deze normaliseren, overbodige velden verwijderen en de data filteren.

De uitdaging hierbij is om meerdere transformaties uit te voeren: normaliseren van namen, converteren van leeftijden naar getallen, en filteren op leeftijd. Hieronder vind je mijn oplossing die deze problemen aanpakt.

```javascript
const data = [
  // ... originele data ...
];

function transformData(array) {
  return array
    .filter(person => Number(person.age) > 25)
    .map(person => ({
      name: person.name.charAt(0).toUpperCase() + person.name.slice(1).toLowerCase(),
      age: Number(person.age),
      residence: person.residence.charAt(0).toUpperCase() + person.residence.slice(1).toLowerCase()
    }));
}

console.log(transformData(data));
```

# Donderdag

## Thursday Exercise 1: Dynamic Table Creation

Deze oefening laat zien hoe je een HTML tabel dynamisch genereert met JavaScript, met een `genormaliseerde dataset`. Het doel is om de basisconcepten van DOM manipulatie in JavaScript te oefenen en een goede, flexibele manier te leren om data in een goede vorm te presenteren.

### HTML Structuur

Ik begin met de volgende eenvoudige HTML opmaak voor de tabel:

```html
<!-- Basis HTML-structuur voor de tabel -->
<table>
  <thead>
    <tr>
      <!-- Tabelkoppen worden hier ingevoegd -->
    </tr>
  </thead>
  <tbody>
    <!-- Tabelrijen worden hier ingevoegd -->
  </tbody>
</table>
```

### Data set

Ik werk met een volgende `genormaliseerde dataset`:

```javascript
const data = [
	{
		id: 1,
		name: 'Robert',
		kaas: true,
	},
	{
		id: 2,
		name: 'Vincent',
		kaas: false,
	},
	{
		id: 3,
		name: 'Laura',
		kaas: true,
	},
]
```

### JavaScript

Vervolgens maken we een JavaScript-functie `generateTable` die deze tabel zal vullen op basis van onze data array:

```javascript
// De genormaliseerde dataset
const data = [
  { id: 1, name: 'Robert', kaas: true },
  { id: 2, name: 'Vincent', kaas: false },
  { id: 3, name: 'Laura', kaas: true },
];

// Functie om de tabel te genereren
function generateTable() {
  // Selecteer de tabel en haar onderdelen
  const table = document.querySelector('table');
  const thead = table.querySelector('thead');
  const tbody = table.querySelector('tbody');

  // Genereer de tabelkoppen
  Object.keys(data[0]).forEach(key => {
    const th = document.createElement('th');
    th.textContent = key;
    thead.querySelector('tr').appendChild(th);
  });

  // Genereer de tabelrijen
  data.forEach(item => {
    const tr = document.createElement('tr');
    Object.values(item).forEach(value => {
      const td = document.createElement('td');
      td.textContent = value;
      tr.appendChild(td);
    });
    tbody.appendChild(tr);
  });
}

// Roep de functie aan om de tabel te genereren
generateTable();
```

## Thursday Exercise 2: Data Normalization and Table Generation

In deze oefening ga ik een stap verder dan de vorige door een `niet-genormaliseerde dataset` te gebruiken en deze bruikbaar te maken voor de  HTML-tabel. Ik ga JavaScript gebruiken om de data te normaliseren en vervolgens een tabel te genereren die schone gegevens laat zien.

### HTML Structuur

Ik begin met de volgende eenvoudige HTML opmaak voor de tabel:

```html
<!-- Basis HTML-structuur voor de tabel -->
<table>
  <thead>
    <tr>
      <!-- Tabelkoppen worden hier ingevoegd -->
    </tr>
  </thead>
  <tbody>
    <!-- Tabelrijen worden hier ingevoegd -->
  </tbody>
</table>
```

### Data set

Ik werk met de volgende `niet-genormaliseerde dataset`:

```javascript
const data = [
  {
    id: 1,
    name: 'ROBERT',
    kaas: false,
    coords: { lat: "52.3676", long: "4.9041" }
  },
  {
    id: "2",
    name: 'viNcent',
    kaas: "true",
    coords: { lat: "52.3676", long: "4.9041" }
  },
  {
    id: 3,
    name: 'laura',
    kaas: true,
    coords: { lat: "52.3676", long: "4.9041" }
  },
];
```

### Het process

* ID Conversie: Zet alle `id waarden` om naar getallen.
* Naam Normalisatie: Zorg ervoor dat alle `name strings` beginnen met een hoofdletter, gevolgd door kleine letters.
* Kaas Waarde: Converteer de `kaas waarde` naar een echte boolean.
* Coördinaten: Zet het `coords` object om naar een nette string die kan worden weergegeven.

### Javascript

Hier is de functie die ik ga gebruiken om de dataset te normaliseren en vervolgens in de tabel te genereren:

```javascript
// Functie om de data te normaliseren en een tabel te genereren
function generateTable(data) {
  // Selecteer de tabel en haar onderdelen
  const table = document.querySelector('table');
  const thead = table.querySelector('thead');
  const tbody = table.querySelector('tbody');

  // Normaliseer de dataset
  const normalizedData = data.map(item => ({
    id: parseInt(item.id, 10), // Zet de ID om naar een nummer
    name: item.name.charAt(0).toUpperCase() + item.name.slice(1).toLowerCase(), // Normaliseer de naam
    kaas: String(item.kaas).toLowerCase() === 'true', // Zet kaas om naar een boolean
    coords: `Lat: ${item.coords.lat}, Long: ${item.coords.long}` // Formatteer de coördinaten
  }));

  // Genereer de tabelkoppen
  Object.keys(normalizedData[0]).forEach(key => {
    const th = document.createElement('th');
    th.textContent = key;
    thead.querySelector('tr').appendChild(th);
  });

  // Genereer de tabelrijen
  normalizedData.forEach(item => {
    const tr = document.createElement('tr');
    Object.values(item).forEach(value => {
      const td = document.createElement('td');
      // Controleer of de waarde een boolean is en converteer deze naar een leesbare string
      td.textContent = typeof value === 'boolean' ? (value ? 'Ja' : 'Nee') : value;
      tr.appendChild(td);
    });
    tbody.appendChild(tr);
  });
}

// Roep de functie aan om de tabel te genereren
generateTable(data);

```
