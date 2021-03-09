# Clean Code javascript
Tijdens het coderen zelf wilt de developer dat de code werkt en begrepen wordt door de computer. Maar uiteindelijk gaat het toch om de lezers, code kan snel onleesbaar zijn als je het bij de mentaliteit houdt dat het voor de computer niet uitmaakt of een variable naam nou 'ZZZ' of 'button' het zal werken. Maar zoals we bij design ook altijd denken de gebruiker. Een ander persoon die niet aan je project heeft meegewerkt moet jou code kunnen begrijpen.
Laten we nu overgaan naar een aantal voorbeelden.


### **Voorbeeld 1**
_Zorg ervoor dat je variable beschrijvend is_    
**Duidelijke Code 🧚**

`const button = document.querySelector('button');`


**Onduidelijke Code 🧚**

`const pen = document.querySelector('button');`

## **Voorbeeld 2**   
_Zorg ervoor dat je functie die uitgevoerd gaat worden duidelijk beschrijft, wat moet er gebeuren als de functie wordt geactiveerd?_  
**Duidelijke Code 🧚**

`function toonMenu2() {`  
`menulijst2.classList.toggle('toonMenu2');`  
`}`

**Onduidelijke Code 🧚**

`function eenmenu() {`  
`menulijst2.classList.toggle('eenmenu');`  
`}`

### **Voorbeeld 3**   
_Zorg ervoor dat je niet dubbelop gaat beschrijven, het is al duidelijk dat material informatie geeft over de variable kleding_  
**Duidelijke Code 🧚**

`const clothes = {  `  
  `id: "straplessdress"
  `merk: "H&M",  `
  `material: "polyester",  `
  `categories: "dress"  `
`};`


**Onduidelijke Code 🧚**

`const clothes = {  `  
  `id: "straplessdress"
  `KledingBeschrijvingMerk: "H&M",  `
  `KledingBeschrijvingMaterial: "polyester",  `
  `KledingCategories: "dress"  `
`};`

### **Voorbeeld 4**   
_Codeer in een taal! (deze fout maak ik vaak, dat ik wat engels gebruik maar ook nederlands door elkaar_  
**Duidelijke Code 🧚**

`const clothes = {  `  
  `id: "straplessdress"
  `brand: "H&M",  `
  `material: "polyester",  `
  `categories: "dress"  `
`};`


**Onduidelijke Code 🧚**

`const clothes = {  `  
  `id: "straplessdress"
  `KledingBeschrijvingMerk: "H&M",  `
  `KledingBeschrijvingMaterial: "polyester",  `
  `KledingCategories: "dress"  `
`};`


### **Voorbeeld 5**   
_Beschrijf altijd uitook al lijkt het logisch!_  
**Duidelijke Code 🧚**

 `.then((result) => {`  
      `console.log('We have a connection to db!');`  
 `})`  
  `.catch((error) => {`  
      `console.log(error);`  
`});`


**Onduidelijke Code 🧚**

 `.then((r) => {`  
      `console.log('We have a connection to db!');`  
 `})`  
  `.catch((err) => {`  
      `console.log(error);`  
`});`

### Bronnen  
[Clean Code Javascript](https://github.com/ryanmcdermott/clean-code-javascript#variables)
