# Donderdag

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
