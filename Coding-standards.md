## Coding standards
Goede software ontwikkelingsorganisaties willen dat hun programmeurs zich houden aan een goed gedefinieerde en standaard coderingsstijl, dit noem je de coding standards.  <br>
Haast elke bedrijf heeft zijn eigen standaarden en richtlijnen, dit is afhankelijk van wat past bij de organisatie zelf. Het is belangrijk dat de programmeurs zich dan aan deze standaarden houden. Zonder deze coding standards zal namelijk elke ontwikkelaar zijn eigen stijl bepalen. Dit is daardoor niet makkelijk meer te onderhouden als je samenwerkt en anderen naar je code laat kijken. 

## Voordelen
De voordelen van coding standards zijn dan ook: 
-	Eenvoudige team integraties
-	Verhoogde efficiëntie van de codekwaliteit
-	Makkelijk om code te onderhouden
-	Verminderd de complexiteit van de code
-	Verlaagt de ontwikkelingskosten binnen een bedrijf

## Mijn coding standards
### HTML comments
Zelf zie je in de code van deze repository vaak veel comments terug. <br>
In de HTML zal ik benoemen wanneer ik gebruik maak van een sectie en aangeven de hoeveelste dit is. Dit is makkelijk overzicht houden als je bezig bent met het stijlen in de CSS.

### CSS comments
In de CSS zie je ook veel comments om het overzichtelijker te maken. <br>
Ik maak in een soort hoofdstukken duidelijk wanneer ik bezig ben met een bepaald onderdeel. Dit kan zijn “Algemeen” maar ook definieer ik wanneer ik verder ga met de styling van een bepaalde hbs document. <br>
```
/* ***************************************************************** */
/* ***************************************************************** */
/* matches.hbs */
/* ***************************************************************** */
/* ***************************************************************** */
```
Daaronder zijn soms sub kopjes te vinden. Dit doe ik vooral bij de matches.hbs om aan te geven welke CSS hoort bij een bepaalde section. 
```
/* Section 1 ******************************************************* */
```

### Variabelen CSS
In het kopje “Algemeen” van mijn CSS maak ik gebruik van de :root. Hierin definieer ik elke kleur die ik gebruik zodat ik deze vervolgens kan aanroepen in een variabelen wanneer dit nodig is. Op deze manier kunnen er geen fouten worden gemaakt in de kleurcode en is alles hetzelfde. 
```
:root {
    --PawFinderGroen: #9ACD32;
    --PawFinderPink: #ed028f;
    --PawFinderAchtergron: #f8ffeb;
}
```

### Code opmaak
In het onderdeel [Text Editors](https://github.com/ArisRosbach/blokTech/wiki/text-editors) benoem ik dat ik van de VSCode extensie Beautify gebruik maak. Deze bevat een vastgelegde coding standard. Dus wanneer ik mijn code formatteer met Beautify zijn alle inspringingen gedaan volgens die standaarden. Dit geld voor zowel de HTML, CSS als de JavaScript bestanden.

### Naamgeving
Als laatste wil ik benoemen dat in de .js bestanden alle constanten een heldere naam hebben zodat ik weet wat ik er mee aanroep. <br>
Wanneer er methodes, functions, constanten of andere voor mij in eerste instantie onbekende dingen worden gebruikt zal dit worden toegelicht met een comment. Het liefst in 1 zin zodat dit direct duidelijk is en er niet een geheel boekwerk hoeft worden geschreven.
```
// Filteren asieldieren
  const filteredDieren = dieren.filter((dieren) => {
    // Stop het item alleen in de array wanneer onderstaande regel 'true' is.
    return dieren.diersoort == req.body.diersoort;
  });
```

## Bronnen
https://www.geeksforgeeks.org/coding-standards-and-guidelines/ <br>
https://medium.com/@psengayire/the-importance-of-coding-standards-and-conventions-in-the-software-development-team-how-they-can-5d252556a05 <br>
https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties <br>
https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify
