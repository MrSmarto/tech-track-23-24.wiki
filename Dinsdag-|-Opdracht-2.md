# Dinsdag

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
