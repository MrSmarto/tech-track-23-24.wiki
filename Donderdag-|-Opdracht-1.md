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