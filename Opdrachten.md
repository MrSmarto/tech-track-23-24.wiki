## Exercise 1: Normalizing an Array of Mixed Data Types

In deze oefening hebben we een array `data` met gemengde datatypes. Onze taak is om alle elementen te normaliseren naar getallen. Dit is een veelvoorkomende operatie wanneer we data uit verschillende bronnen halen en een consistente datatype nodig hebben om berekeningen of vergelijkingen uit te voeren.

De oplossing maakt gebruik van de `map()` methode, die een nieuwe array retourneert met de resultaten van het uitvoeren van een functie voor elk array-element.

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

In deze oefening krijgen we een array `data` met strings die inconsistent gebruik maken van hoofdletters. Het doel is om elke string te converteren naar lowercase met een hoofdletter als eerste karakter.

De functie `capitalizeStrings` maakt gebruik van de `map()` methode om over elk element van de array te itereren, en past string manipulatie toe om de gewenste format te bereiken.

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


