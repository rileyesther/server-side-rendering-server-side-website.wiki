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
