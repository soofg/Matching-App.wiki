# Eloquent Javascript
## Chapter 4: Data Structures: Objects and Arrays
### Datastructuren
Datastructuren bestaan uit getallen, booleans en strings.
Het eerste wat je nodig hebt is een datastructuur.
Strings zijn data die achterelkaar wordt gezet (...,...,...,...,..)
Je kunt in strings dus veel data in een keer kwijt.
Maar dit is onhandig omdat je elke stukje data zelf eruit moet halen, om ze weer terug te lezen als een enkel data op zichzelf.
Arrays lossen dit probleem op. Arrays zijn reeksen van waarden in een lijst _[2, 3, 5, 7, 11];_
De eerste index van een array is nul, niet één. Dus het eerste element wordt opgehaald met listOfNumbers[0],in dit voorbeeld is dit dan 2.
Beschouw de index als het aantal items dat moet worden overgeslagen, gerekend vanaf het begin van de array.

**Properties**
`MyString.length` => length is de eigenschap (property) & Mystring is de waarde (value). _Null_ & _undefined_ zijn uitzonderingen en zijn dus geen waardes.

Twee manieren om toegang te krijgen op properties (eigenschappen) van een waarde (in dit geval value)
- `value[x]` haalt de eigenschap van x indirect kijkend in de string van data
- `value.x` geeft aan dat de eigenschap achter de punt (x dus) letterlijk de naam van de eigenschap is (haalt de eigenschap met de valuenaam "x" op)
  _bijv. Mystring.length, length is de letterlijke naam van de eigenschap en zegt iets over de waarde Mystring_

****Methoden****
Methodes zijn functies die in een string of array zitten (dit zijn geen variables). Methodes kunnen dus de eigenschappen van een object aanpassen.
bijv.
`let  doh  =  "Doh" ;`
`console . log ( typeof  doh . toUpperCase );`
`// → functie `
`console . log ( doh . toUpperCase ());`
`// → DOH`

In dit voorbeeld zorgt de `toUpperCase` ervoor dat de waarde Doh verandert in DOH (hoofdletters).

Met _`push`._ voeg je een waarde toe aan het einde van de array.
Met `pop `verwijder je een waarde aan het einde van de array.

******Objects******
Met objects kun je andere soorten informatie invullen dan alleen cijfers.

# Chapter 13: JavaScript And The Browser
**Een netwerkprotocol** beschrijft een stijl van communicatie over een netwerk. Er zijn protocollen voor het verzenden van **e-mail**, voor het ophalen van e-mail, voor het delen van bestanden, en zelfs voor het controleren van computers die toevallig zijn geïnfecteerd met kwaadaardige software.

Het Hypertext Transfer Protocol (HTTP) is bijvoorbeeld een protocol voor het ophalen van stukjes informatie, zoals webpagina's of afbeeldingen. 