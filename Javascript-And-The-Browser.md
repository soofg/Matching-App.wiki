# Chapter 13: JavaScript And The Browser
**Een netwerkprotocol** beschrijft een stijl van communicatie over een netwerk. Er zijn protocollen voor het verzenden van **e-mail**, voor het ophalen van e-mail, voor het delen van bestanden, en zelfs voor het controleren van computers die toevallig zijn geïnfecteerd met kwaadaardige software.

Het Hypertext Transfer Protocol (HTTP) is bijvoorbeeld een protocol voor het ophalen van stukjes informatie, zoals webpagina's of afbeeldingen. 
HTTP stopt bits in de juiste volgorde op de juiste bestemming.
Dit kan soms verkeerd gaan.
`GET /index.html HTTP/1.1`

Het Transmission Control Protocol (TCP) is een protocol dat dit probleem aanpakt. Alle met internet verbonden apparaten "spreken" het, en de meeste communicatie op internet is er bovenop gebouwd.

TCP werkt op de volgende manier,
de computer die de informatie moet ontvangen luistert als het ware,
Om te kunnen 'luisteren' worden er verschillende port nummers gebruikt.

Het World Wide Web bestaat uit protocollen en formaten die zorgen dat webpagina's in een browser te bezoeken zijn. Het "Web" in de naam _World Wide Web_ verwijst naar dergelijke pagina's gemakkelijk naar elkaar kunnen linken en zo een groot netwerk vormen waar gebruikers zich doorheen kunnen bewegen.

Elk document op het web heeft een _Uniform Resource Locator _(URL):
  `http://eloquentjavascript.net/13_browser.html`

 _|      |                      |               |_
 _protocol       server               path_

Apparaten die met het internet zijn verbonden krijgen een IP-address, dit nummer dat kan worden gebruikt om berichten naar het apparaar te sturen. `149.210.142.219 of 2001:4860:4860::8888` (IP-adres)