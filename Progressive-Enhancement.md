## De opdracht
Doe onderzoek naar progressieve verbetering. Bedenk vervolgens het onderdeel dat je tijdens dit project wilt bouwen. Zoek hierbij inspiratie en bedenk wat er dan gebeurd als JavaScript is uitgeschakeld. Zal het dan netjes degraderen naar HTML & CSS?

## Wat is progressive enhancement
Eerst is het belangrijk om te begrijpen wat progressive enhancement is. <br>
In 2008 publiceerde Aaron Gustafson “Understanding Progressive Enhancement” bij A List Apart. Hij zette progressieve verbeteringen voorop in het denken van websontwikkelaars. Wat het eigenlijk inhoud is dat je problemen voorkomt in je ontwerp. Het helpt je ook met incompatibiliteiten met browsers de bestrijden. <br>
Soms ondersteunen browsers niet altijd alles wat je maar maakt en ontwerpt. Door progressive enhancement te gebruiken denk je eerst na hoe het zo minimaal mogelijk kan werken om het vervolgens verder te verbeteren en uit te breiden.

Een voorbeeld van PE in het dagelijkse leven is een roltrap. Wanneer die werkt is het ideaal, je hoeft niet meer te bewegen om naar boven te komen. Maar wanneer de roltrap niet meer werkt is die nog steeds functioneel. Het is dan gewoon een stilstaande trap.

### Voorbeelden
Met het idee om iets te maken en vervolgens verder te verbeteren of uit te bereiden in het achterhoofd, moet je dus ook op deze manier gaan ontwerpen. Een aantal voorbeelden hiervan zijn bijvoorbeeld webfonts. Je kan in de CSS benoemen welke font er moet worden gebruikt zodra de eerste keus niet wordt ondersteund. Dit kun je net zo vaak doen tot je bij een font komt die altijd wordt ondersteund door elk systeem. Zo kun je ook al voorwaarden stellen aan een formulier met html elementen en css. Om deze vervolgens verder uit te bereiden met JavaScript en error messages. <br>

## Mijn uitvoering
### Een foutmelding
Ik wil me als eerst gaan richten op een foutmelding binnen een formulier. Wanneer een gebruiker een formulier niet invult maar wel wilt versturen wil ik dit tegenhouden tot er wel iets is ingevuld of aangeklikt. 

Dit kun je voor elkaar krijgen met het HTML element _required_. Dit zet je in de input neer. Wanneer er dan op de submit button wordt geklikt zal er een standaard melding komen met dat je eerst een optie moet selecteren of een veld moet invullen. Vervolgens kun je in de css met _:valid_ en _:invalid_ deze errors nog extra vormgeven. <br>
HTML wordt haast overal door ondersteund dus zal elke gebruiker van de applicatie gebruik kunnen maken van het formulier en daar bijbehorende foutmeldingen ontvangen. <br> 
Zo ziet de applicatie eruit zonder ondersteuning van JavaScript:
<p align="center">
  <img width="70%" src="https://github.com/ArisRosbach/blokTech/blob/main/images/htmlError.png" />
</p>

Daarna kun je _required_ overschrijven met JavaScript. Dit doe je met behulp van _.removeAttribute_. Want wanneer JavaScript wel ondersteund wordt wil je de gebruikerservaring verbeteren met JavaScript. <br>
Met JavaScript kun je namelijk extra goed zo’n submit button tegenhouden en nagaan of er nog iets ontbreekt aan het formulier. Daarnaast kun je er extra vormgeving aan toevoegen met EventListeners en de bijbehorende classes in de CSS. 
 <br>
Wanneer JavaScript wel ondersteund wordt zal de gebruikerservaring nog progressiever verbeterd worden. <br>
Hieronder zie je de applicatie met JavaScript:
<p align="center">
  <img width="70%" src="https://github.com/ArisRosbach/blokTech/blob/main/images/javaScriptError.png" />
</p>

### Alternatieve fonts
Hiervoor benoemde ik ook dat het dus progressive enhancement is als je een font gebruikt en deze niet ondersteund wordt, je een back-up font kunt definiëren. Zelf heb ik dit ook toegepast. Zo maak ik gebruik van een font uit Google Fonts. Dit is het font genaamd [Inter](https://fonts.google.com/specimen/Inter). Deze kan echter niet ondersteund worden door elk device, daarom heb ik als back-up font Arial gekozen en anders sans-serif. Dit is omdat deze heel erg lijken op het font Inter en haast ondersteund worden door elk device wanneer Inter niet geladen kan worden.
<p align="center">
  <img width="70%" src="https://github.com/ArisRosbach/blokTech/blob/main/images/fontBackups.png" />
</p>

### Altijd kunnen scrollen
Als laatst wil ik benoemen dat ik ook alle asieldieren naast elkaar geplaatst. Zo kan een gebruiker hier doorheen scrollen. Nu komt hier verder geen JavaScript bij kijken, maar deze is wel haast progressive enhancement te noemen. Wanneer je op een mobiel de applicatie gebruikt kun je deze met je vinger bedienen. Wanneer je op een laptop bekijkt kan je met je muis de scrollbar bedienen maar daarnaast kun je ook door de dieren scrollen met je toetsenbord. Dus wanneer je niet werkt met een muis of touchpad kun je alsnog scrollen langs alle dieren waarmee je een match kunt krijgen.
<p align="center">
  <img width="70%" src="https://github.com/ArisRosbach/blokTech/blob/main/images/asieldierenApplicatie.png" />
</p>

## Bronnen
https://www.quirksmode.org/blog/archives/2021/02/progressive_enh_1.html <br>
https://archive.hankchizljaw.com/wrote/the-power-of-progressive-enhancement/ <br>
https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/ <br>
https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/required <br>
https://www.codeproject.com/Tips/757446/Removing-HTML-Required-Attribute-with-JavaScript <br>
https://fonts.google.com/specimen/Inter <br>
https://www.pluralsight.com/blog/creative-professional/meaning-behind-chosen-typeface 
