# Hoisting
Hoisting is een gedraging van Javascript waarbij de definities van variabelen en functies naar de top van hun bereik worden verplaatst. Omdat `var x = 100;` niet als eerst gedefinieerd is, wordt de eigenlijke definitie opgeheven, niet de initialisatie(`var x;`), en onthoudt javascript dus de `var x;`. Daardoor is de output `undefined`.
```
// Attempt to use a variable before declaring it
console.log(x);

// Variable assignment
var x = 100;
```
_Output_  
`undefined`

En als we `var` helemaal weghalen, en een code gebruiken als:
```
// Attempt to use a variable before declaring it
console.log(x);

// Variable assignment without var
x = 100;
```
_Output_  
`ReferenceError: x is not defined`