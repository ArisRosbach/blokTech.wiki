## De opdracht
De code die je schrijft moet worden uitgevoerd door computers, maar de code zelf wordt gelezen door mensen. Daarom is het belangrijk dat je code gemakkelijk te lezen. Ga terug naar je code en zorg ervoor dat deze makkelijker te begrijpen zijn voor “buitenstaanders” van je project. <br>
Refactor delen van je JavaSript code. Haal alle verdere code weg die je niet meer nodig hebt. Documenteer de verschillen.

## Mijn uitvoering
Zoals hierboven al werd uitgelegd is het van essentieel belang dat je code leesbaar is. De manier waarop ik dit wil doen is met duidelijke comments. Zo is deze vaak nog in steekwoorden geschreven zodat alleen ik het begrijp of ontbreekt het gewoon helemaal.
Daarnaast wil ik de code formatten met _Beautify_ en met ESLint wil ik alle kleine fouten eruit halen. Zoals constanten die ik niet gebruik en leestekens die ik ben vergeten.

### De eerste aanpassing
In de index.js vond je eerst de volgende constante:
```
const {utilsDB} = require('./utils/db')
```
Voor mij was dit duidelijk maar wanneer ik hem format met Beautify ziet die er al netter uit, daarnaast weet een buitenstaander niet wat dit doet.
```
// Hiermee haal ik het db.js bestand op.
const {
  utilsDB
} = require('./utils/db')
```
Op deze manier is dat duidelijker geworden.

### De tweede aanpassing
De volgende code wordt uitgevoerd wanneer je de applicatie laad:
```
app.get("/", async (req, res) => {

  // wat in array staat naar const
  const dieren = await utilsDB(client);

  // ophalen dieren database
  res.render("matches", {dieren: dieren});
});
```
Voor mij redelijk begrijpbaar maar de comments kunnen uitgebreider. Daarnaast ziet de code er netter uit wanneer ik deze format met _Beautify_.
```
// Wanneer applicatie wordt geladen wordt deze functie in werking gezet.
// async geeft aan dat dit een funcite is waarin dingen langer duren, zoals data uit een database halen.
app.get("/", async (req, res) => {

  // data uit de database wat in een array is gestopt wordt nu in de constante dieren gezet.
  const dieren = await utilsDB(client);

  // ophalen dieren database en deze weergeven op de localhost:8000.
  res.render("matches", {
    dieren: dieren
  });
});
```
Dat de code langer wordt maakt hierbij niet uit. De comments zorgen voor duidelijkere leesbaarheid en de code staat nu volgens de duidelijke standaard van _Beautify_.

### De derde aanpassing
Bij het document script.js heb ik de volgende constanten aangemaakt:
```
const form = document.querySelector('#matches section:first-of-type form');
const fieldset = document.querySelector('#matches section:first-of-type fieldset');
const buttonhond = document.getElementById('hond');
const buttonkat = document.getElementById('kat');
const buttonknaagdier = document.getElementById('knaagdier');
const buttonoverig = document.getElementById('overig');
const radiobuttons = document.getElementsByName('diersoort');
```
Dit ziet er gewoon prima uit. Maar als je kijkt naar de verdere code gebruik ik de constanten radiobuttons en fieldset niet. Daarnaast maak ik altijd gebruik van CamelCase en is dat in dit geval niet. 
```
const form = document.querySelector('#matches section:first-of-type form');

// Constanten voor elke radiobutton.
const buttonHond = document.getElementById('hond');
const buttonKat = document.getElementById('kat');
const buttonKnaagdier = document.getElementById('knaagdier');
const buttonOverig = document.getElementById('overig');
```
Op deze manier voeldoen de naamgevingen aan mijn coding standards. Daarnaast zijn de overbodige constanten weggehaald. En de extra comment zorgt voor meer duidelijkheid over de constanten. 

### ESLint
Wanneer ik de ESLint run op mijn index.js krijg ik veel kleine foutjes te zien. Hier zie je de eerste daarvan:
<p align="center">
  <img width="70%" src="https://github.com/ArisRosbach/blokTech/blob/main/images/errorESLint.PNG" />
</p> 
Zo gebruik ik weinig dubblequotes bij Strings. En ook heb ik een constante gemaakt met “multer” maar gebruik ik dat verder nergens. Ook ontbreken er heel wat ";" aan het einde van constanten en functions. <br>


Dit zie je vooral goed terug bij de eerste regels:
```
const camelCase = require('camelcase');
console.log(camelCase('ik-ben-aris_rosbach'));

const express = require('express')
const app = express()
const exphbs = require("express-handlebars");
const bodyParser = require('body-parser')
const multer = require('multer')
const PORT = process.env.PORT || 8000;
```
Wanneer ik dit aanpast ziet het er als volgt uit en zijn de fouten volgens de ESLint opgelost:
```
const camelCase = require("camelcase");
console.log(camelCase("ik-ben-aris_rosbach"));

const express = require("express");
const app = express();
const exphbs = require("express-handlebars");
const bodyParser = require("body-parser");
const PORT = process.env.PORT || 8000;
```

## Conclusie
Nu ik zo heb gewerkt met de ESLint merk ik dat ik daarmee kleine foutjes die ik zelf anders over het hoofd had gezien makkelijk kan opsporen en oplossen. <br>
Daarnaast zijn de comments in dit project nu veel duidelijker. Ik heb het dan ook aan klasgenoten laten zien en die gaven aan dat ook zij nu begrepen wat er in bepaalde functies en constanten gebeurd. 

## Bronnen
https://eslint.org/docs/user-guide/getting-started <br>
https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify
