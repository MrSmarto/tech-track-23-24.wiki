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