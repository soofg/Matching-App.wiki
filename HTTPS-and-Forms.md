# Chapter 18: HTTP and Forms
`eloquentjavascript.net/18_http.html`
de browser zoekt eerst het adres op van de server die is gekoppeld aan _eloquentjavascript.net_ en probeert een TCP-verbinding te openen op poort 80.
Poort 80 is de standaardpoort voor HTTP-verkeer.

De browser communiceert dan met de server, en de server weer met de browser en opent het aangevraagde 'document' door de gebruiker.
De aanvraag van de gebruiker noemen we een `request`.

Dit is deze request:

`GET /18_http.html HTTP/1.1`

het eerste stukje is de methode van de request. (ander voorbeeld is Delete, PUT om een bron te vervangen)
GET betekent dat we de gespecificeerde bron willen opvragen.

`18_http.html`
is het pad naar de bron waarop de request betrekking op heeft, dit kan bijvoorbeeld een bestand zijn op de server.

``HTTP/1.1``
de versie van het HTTP-protocol.

`HTTP / 1.1 200 OK`

De server antwoord hierop met hetzelfde HTTP-protocol gevolgd door een drie-cijferig nummer en de status.
Statuscodes die met het cijfer _2_ beginnen, geven aan dat het is gelukt.
Statuscodes die met het cijfer _4_ beginnen, dat er een probleem is met de request.
Statuscodes die met het cijfer _5_ beginnen, geven aan dat er een fout is gesignaleerd in verband met de server
(voorbeeld van een status-code is 404, die heeft aan dat er iets niet goed is gegaan met de request).

**Fetch**
Fetch is een interface waarmee je door middel van javascript HTTP-verzoeken kunt aanvragen.
Een fetch aanroepen retourneert een response in de browser die de status van de server aangeeft.

`fetch("example/data.txt").then(response => {`
  `console.log(response.status);`



