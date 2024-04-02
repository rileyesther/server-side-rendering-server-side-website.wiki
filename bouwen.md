# Het opzetten en starten van een server in Node.js met Express en EJS

Hey daar! Ik ben de laatste tijd bezig geweest met de basisprincipes van het maken van een webserver met behulp van Express en de EJS-template-engine. Laat me je stap voor stap door het proces leiden.

## Express: Vereenvoudiging van Webontwikkeling

Laten we beginnen met Express, een geweldige tool in Node.js die het bouwen van webapplicaties een fluitje van een cent maakt. Node.js, zoals je misschien weet, is een runtime-omgeving die server-side uitvoering van JavaScript mogelijk maakt. Express biedt functionaliteiten die het maken van servers in Node.js stroomlijnen.

## EJS-templates: Dynamische HTML-pagina's

EJS, afkorting voor Embedded JavaScript, is een template-engine voor JavaScript en Node.js. Hiermee kunt u dynamische HTML-pagina's maken. In plaats van statische HTML-inhoud, stelt EJS u in staat om dynamische elementen in uw pagina's in te voegen. Bijvoorbeeld, als u de naam van een gebruiker op uw website wilt weergeven, kunt u deze dynamisch invoegen met EJS, en deze wordt automatisch bijgewerkt als de naam verandert. EJS maakt gebruik van speciale tags binnen uw HTML-bestand, zoals `<%= ... %>`, voor variabele invoeging. Het doel is om dynamische inhoud te genereren.

## Het opzetten van de server

1. **Het importeren van het Express-pakket**

Als eerste moeten we het npm-pakket genaamd Express importeren om onze webserver te maken en routes te definiëren. Hieronder staat het codefragment om alle benodigde functionaliteiten in onze code op te nemen.

```javascript
// Startpunt van de server
// Importeer vereiste pakketten en definieer de server

// 1. Importeer het npm-pakket 'express' uit de node_modules-map
const express = require('express');
```

2. **Het maken van een Express-applicatie**

Vervolgens maken we een nieuwe Express-applicatie. Hier zullen we alles plaatsen wat nodig is om een website te bouwen.

```javascript
// 2. Maak een nieuwe Express-applicatie
// Deze app is een object met methoden om een server te maken en routes te definiëren
const app = express();
```

3. **Het instellen van de poort**

Laten we de poort instellen waarop de webserver zal luisteren. Het standaard poortnummer is 3000. De Express-applicatie moet luisteren naar inkomende verzoeken op de opgegeven poort, waardoor de server effectief wordt gestart.

```javascript
// 3. Stel een nieuwe server in op poort 3000
// De ('app') server luistert naar verzoeken op poort 3000
// Het reageert op verzoeken met de juiste route en stuurt een reactie terug naar de client
app.set('port', process.env.PORT || 3000)
app.listen(app.get('port'), function () {
  console.log(`Applicatie gestart op http://localhost:${app.get('port')}`)
})
```

## Het starten van de Express-server via de terminal

- `npm install`: Installeert alle pakketten die zijn gespecificeerd in uw package.json-bestand, inclusief Express.
- `npm start`: Start de server zoals gespecificeerd in het "start script" van uw package.json-bestand.

## Het configureren van de EJS-template-engine

We vertellen de server om EJS te gebruiken als de template-engine, waardoor we dynamische HTML-pagina's kunnen maken met variabele gebruik. Daarnaast specificeren we de map waarin EJS-bestanden zijn opgeslagen.

```javascript
// Vertel de server om de EJS-template-engine te gebruiken
app.set('view engine', 'ejs')

// De server zoekt naar EJS-bestanden in de 'views'-map
app.set('views', './views')
```

## Het serveren van statische bestanden

We instrueren de server om de 'public' map te gebruiken voor het serveren van statische bestanden zoals CSS, JavaScript en afbeeldingen, waardoor direct gebruik mogelijk is in HTML-pagina's.

```javascript
// Instrueer de server om de 'public' map te gebruiken voor statische bestanden
app.use(express.static('public'))
```

## Het renderen van Index.ejs (zonder gegevens)

We vertellen de server om de index.ejs-pagina weer te geven wanneer een gebruiker de hoofdpagina van onze website bezoekt (/).

```javascript
// Render de index.ejs pagina
// De server stuurt de index.ejs pagina terug naar de client
app.get('/', function (req, res) {
    res.render('index');
});
```

## Het ophalen van gegevens uit een API

### Het importeren van de fetchJson-functie

We importeren de fetchJson-functie uit het fetch-json.js-bestand in de 'helpers'-map. Deze functie wordt gebruikt om gegevens op te halen uit een API en deze om te zetten in een JSON-object voor gebruik in onze servercode.

```javascript
// Importeer de fetchJson-functie uit het fetch-json.js-bestand
// Deze functie haalt gegevens op uit een API en zet ze om in een JSON-object
const fetchJson = require('./helpers/fetch-json.js');
```

Zo, dat is alles! Het opzetten van een server in Node.js met Express en EJS is nu een fluitje van een cent. Als je vragen hebt, stel ze gerust! 🚀

## Bewaarde Huizen Webapplicatie

Nu wil ik graag vertellen over de Bewaarde Huizen webapplicatie die ik heb gebouwd. Laten we eens kijken naar wat ik heb gemaakt en hoe het werkt.

### Functionaliteiten

- Gebruikers kunnen door hun opgeslagen huizen bladeren.
- Gebruikers kunnen zoeken naar huizen op basis van verschillende criteria zoals plaats, buurt, adres, enz.
- Elke weergegeven woning bevat belangrijke informatie zoals adres, prijs, oppervlakte en aantal kamers.

### Hoe het werkt

De webapplicatie maakt gebruik van HTML, CSS en JavaScript voor de frontend en een Node.js backend. Hier volgt een korte uitleg van de belangrijkste onderdelen van de code:

### HTML Structuur

De HTML-structuur bevat de pagina-indeling en de elementen die worden gebruikt om huizen weer te geven. Bijvoorbeeld:

- De navigatiebalk bevat links naar verschillende secties van de applicatie.
- Het zoekgedeelte bevat invoervelden voor plaats, minimumprijs, maximumprijs en een zoekknop.

### Dynamische HTML-generatie met EJS

De applicatie maakt gebruik van EJS (Embedded JavaScript) om dynamisch HTML te genereren op basis van gegevens van de server. Bijvoorbeeld:

```html
<div class="house-grid">
    <% houses.forEach(function(house) { %>
        <article>
            <!-- Afbeelding van het huis -->
            <img class="house-image" src="https://fdnd-agency.directus.app/assets/<%= house.poster_image %>" alt="<%= house.street %>">
            <!-- Informatie over het huis -->
            <div class="house-info">
                <div class="house-heading">
                    <h2><%= house.street %></h2>
                    <h2><%= house.house_nr %></h2>
                </div>
                <div class="house-location">
                    <p><%= house.postal_code %></p>
                    <p><%= house.city %></p>
                </div>
                <p class="house-price">€<%= house.price %></p> 
                <div class="house-additional-information">
                    <!-- Meer informatie over het huis -->
                    <div>
                        <p><%= house.m2 %></p>
                        <img id="m2" src="/assets/fundam2.png" alt="fundam2">
                    </div>
                    <div>
                        <p><%= house.rooms %></p>
                        <img id="bed" src="/assets/fundabed.png" alt="fundabed">
                    </div>
                </div>
            </div>
        </article>
    <% }) %>
</div>
```

Dit deel van de code genereert dynamisch HTML voor elk huisobject in de `houses` array.

### Client-side Interactie met JavaScript

De JavaScript-code, zoals te vinden in `/scripts/script.js`, handelt interacties af zoals het verwerken van zoekopdrachten en het bijwerken van de UI. Bijvoorbeeld:

```javascript
// JavaScript code voor het afhandelen van zoekopdrachten
document.querySelector('.search-button').addEventListener('click', function() {
    // Code voor het verwerken van zoekopdrachten
    // ...
});
```

Het opzetten van de server
In het server.js bestand wordt de basis gelegd voor het opzetten van de server en het afhandelen van inkomende verzoeken. Laten we eens kijken naar wat er precies gebeurt:

Data ophalen van een externe API
Een cruciaal onderdeel van de server is het ophalen van gegevens van een externe API. Dit wordt gedaan met behulp van de fetchJson functie die geïmporteerd wordt uit het fetch-json.js bestand. Deze functie haalt data op van de opgegeven API-URL en zet deze om naar een JSON-object. De URL van de API wordt opgeslagen in de constante variabele apiUrl.

javascript
Copy code
import fetchJson from './helpers/fetch-json.js';

const apiUrl = 'https://fdnd-agency.directus.app/items/f_houses';

app.get('/', function (req, res) {
    fetchJson(apiUrl).then((apiData) => {
        res.render('index', { houses: apiData.data });
    });
});
Rendering van de indexpagina met dynamische data
Wanneer een gebruiker de hoofdpagina van de webapplicatie bezoekt (de root URL /), wordt de indexpagina gerenderd. Hierbij wordt gebruik gemaakt van de EJS-template engine. De server haalt dynamische data op van de externe API en geeft deze door aan de indexpagina om te worden weergegeven.

```javascript
Copy code
app.set('view engine', 'ejs');
app.set('views', './views');

app.get('/', function (req, res) {
    fetchJson(apiUrl).then((apiData) => {
        res.render('index', { houses: apiData.data });
    });
});
```
De fetchJson functie retourneert een Promise, dus het gebruik van .then() maakt het mogelijk om te wachten tot de data is opgehaald voordat de indexpagina wordt gerenderd.

Client-side Interactie met JavaScript
Naast het opzetten van de server, wordt er ook JavaScript gebruikt voor het afhandelen van interacties aan de client-zijde. Deze interacties kunnen bijvoorbeeld zoekopdrachten zijn die de gebruiker invoert.

```javascript
Copy code
document.querySelector('.search-button').addEventListener('click', function () {
    // Code voor het verwerken van zoekopdrachten
    // ...
});
```
Dit stukje code laat zien hoe een eventlistener wordt toegevoegd aan een zoekknop, zodat er acties kunnen worden uitgevoerd wanneer de gebruiker op de knop klikt. Hierdoor wordt een naadloze ervaring gecreëerd voor de gebruiker, waarbij ze kunnen interacteren met de webapplicatie zonder de pagina te hoeven herladen.


## Voorbeeldgebruik

1. Open de webapplicatie in een webbrowser.
2. Navigeer naar de sectie "Bewaarde huizen".
3. Blader door de weergegeven huizen of gebruik de zoekbalk om specifieke huizen te vinden op basis van criteria zoals plaats, buurt, adres, enz.
4. Bekijk de details van een huis door erop te klikken.

## Conclusie

De Bewaarde Huizen webapplicatie biedt gebruikers een handige manier om hun favoriete huizen op te slaan en te bekijken. Met een intuïtieve interface en krachtige zoekmogelijkheden is het eenvoudig om de perfecte woning te vinden.
