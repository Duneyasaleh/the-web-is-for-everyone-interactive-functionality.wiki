## Bouwefase : 
Tijdens de bouwfase ligt mijn focus op de structuur van de mappen, hoe alles met elkaar samenhangt, hoe ik mijn code opschoon en hoe ik gegevens uit de api kan halen.

## GET
De volgende stap is het extraheren van de gegevens van bestaande plantjes uit de API's van de Buurtcampus.
Het is niet erg moeilijk of zo, omdat ik het in een vorig project wel op mijn code heb toegepast, in tegenstelling tot toen ik aparte routes maakte.

* https://github.com/Duneyasaleh/the-web-is-for-everyone-interactive-functionality/tree/main/routes
* https://github.com/Duneyasaleh/the-web-is-for-everyone-interactive-functionality/blob/2de6407cc7e615ad9c65cb8663169e0d338870b3/routes/stekjes.js#L35-L44

## POST
Toen probeerde ik een stekje toe te voegen in de API, wat een beetje moeilijk was omdat Suus het al had uitgelegd, maar toen stopte ze alles in één map (server.js) zonder een aparte router, was best verwarring, maar ik ben volhardend en geef niet snel op.
Ik ging verder met het Justus-voorbeeld, het was niet erg duidelijk, maar ik bleef zoeken en ook op internet kijken en vond uiteindelijk een hele reeks bugs, maar wel gesloten.

* https://github.com/Duneyasaleh/the-web-is-for-everyone-interactive-functionality/blob/2de6407cc7e615ad9c65cb8663169e0d338870b3/routes/stekjes.js#L15-L33

Waar ik echt vastzit, is het formulier (action="/stekjes") . Ik denk dat ik de router-URL daarin moet plaatsen, maar blijkbaar moet ik de naam gebruiken van het bestand waar de router-post is

* https://github.com/Duneyasaleh/the-web-is-for-everyone-interactive-functionality/blob/2de6407cc7e615ad9c65cb8663169e0d338870b3/views/stekje-aanmelden.ejs#L4-L26

Een andere issue is dat de volgorde van mijn server.js-bestand eerst moet zijn
```js
server.use(express.json())
server.use(express.urlencoded({ extended: true }))

```
en dan 
```js
server.use('/', indexRoute)
server.use('/stekjes', stekjesRoute)
```






