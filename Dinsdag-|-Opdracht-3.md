# Dinsdag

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