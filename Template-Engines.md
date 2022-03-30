## De opdracht
Nu ik een server in gebruik heb is het de bedoeling om dynamische HTML naar de client te sturen met behulp van een Template engine. 
Hiervoor heb ik verschillende engines onderzocht en bekeken wat de verschillen zijn. Om vervolgens een keuze te maken welke ik wil gaan gebruiken en installeren.

## Template Engines
Zo heb ik gekeken naar [pug](https://pugjs.org/api/getting-started.html), [ejs](https://ejs.co/) en [hbs](https://handlebarsjs.com/). <br><br>
<p align="center">
  <img width="90%" src="https://github.com/ArisRosbach/blokTech/blob/main/images/bannerTemplateEngines.png" />
</p>

### Pug
Dit is een clean, whitespace gevoelige syntax voor het schrijven van HTML.
|Voordelen |Nadelen|
|----|-----|
|De syntax is clean en leesbaar	|Heeft een specifieke en eigen syntax|
|Je kan mixings gebruiken. Deze zijn makkelijk te lezen en maken |Voorbeelden van het internet kun je niet makkelijk kopiëren en plakken|
|Je kan templates hergebruiken in Scala, PHP, Ruby en Python |De documentatie die er is geschreven is moeilijk te begrijpen|
|Een van de snelste templating engines |Erg fout gevoelig

### EJS
EJS is de afkorting van embedded JavaScript template. 
|Voordelen |Nadelen|
|----|-----|
|Gebruikt dezelfde logica als JavaScript waardoor het makkelijk te leren is |Stukjes code kun je niet hergebruiken |
|EJS heeft een goede error handling waardoor fouten makkelijker op te lossen zijn |Je maakt gebruik van <% %> wat moeilijk te lezen is |
|Het is een van de snelste templating engines|	|

### Handlebars
Ook wel bekend als hbs. 
|Voordelen |Nadelen|
|----|-----|
|Het is makkelijk te lezen doordat je {{ }} gebruikt |Er is weinig text editor support voor hbs |
|Je kan makkelijk code van het internet kopiëren en plakken |Het is alleen HTML-code, in veel andere talen heb je er niet zo veel aan |
|Er is veel uitleg over te vinden op het internet |De documentatie die er is geschreven is niet erg uitgebreid |
|Je kunt bindings maken met variables binnen elk pad in je application |   |

## Mijn keus
Mijn voorkeur gaat uiteindelijk uit naar Handlebars. Vooral het feit dat je er veel over kan vinden op het internet vind ik erg belangrijk. Ik heb nog niet eerder gewerkt met templating engines dus wil er veel over kunnen vinden. Daarnaast vind ik de leesbaarheid erg belangrijk. Daardoor heb ik EJS uitgesloten. Ik wil mijn code overzichtelijk houden zodat ik makkelijk kan zien waar ik mee bezig ben.

Ik ben dus van plan om handlebars te installeren en gebruiken.

## Bronnen
https://pugjs.org/api/getting-started.html <br>
https://www.slant.co/options/185/~pug-jade-review <br> 
https://ejs.co/ <br> 
https://www.slant.co/options/184/~ejs-review <br> 
https://handlebarsjs.com/ <br> 
https://www.slant.co/options/181/~handlebars-js-review <br> 
https://github.com/pillarjs/hbs