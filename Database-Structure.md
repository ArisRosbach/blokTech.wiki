## De opdracht
Ga aan de slag met data modelling. Bedenk hoe je de gegevens gaat opslaan. Elk stukje data heeft een type nodig. Denk aan numbers, strings en booleans. 
Teken vervolgens de structuur van je database. 

## Wat is een database?
Eerst even duidelijk maken wat een database is en doet. <br>
Een database is een digitale plek waar gegevens (met andere woorden: data) gestructureerd en georganiseerd kunnen worden opgeslagen. Zo kun je het ook weer snel opvragen vanuit de database. <br>
Je moet het zien als een soort archieflade. De database is de gehele archiefraden, elke tabel staat voor een lade en elk dossier is je data. 
Een database zal je gegevens permanent opslaan. Het slaat de gegevens die je bijvoorbeeld in een formulier ontvangt op, in plaats van dat het op je lokale server komt te staan. 

## Mijn database structuur
Binnen mijn feature gaat het erom dat een gebruiker kan filteren tussen al bestaande asieldieren. Hierdoor is het voor mijn project zaak om al deze dieren met hun gegevens op te slaan in een database. Hierbij maak ik vooral gebruik van Strings. <br>
Een naam is een stukje tekst, net als een ras en diersoort. Deze data zal ik dus sowieso opslaan als een string. <br>
Daarnaast heb ik een locatie. Deze kun je opslaan met decimalen voor de coördinaten. Maar als ik daar wat dingen over lees is dat voor mij nog erg ingewikkeld en eigenlijk niet van belang. Pas als ik ook wil gaan filteren op afstanden van asiel locaties kan dit relevant worden. Voor nu houd ik deze data ook nog even op een String, zodat ik het duidelijk kan weergeven op de pagina wanneer ik deze uit de database ophaal. <br>
Ook heeft elk dier een eigen afbeelding. Nu zijn er manieren om afbeeldingen volledig op te slaan in databases maar dat is voor mij nog te ingewikkeld. Daarnaast neemt het ook erg veel ruimte in en kan het zijn dat de opslag geld gaat kosten in MongoDB. (Dit ligt er natuurlijk wel aan hoeveel afbeeldingen ik zou opslaan en in welke grootte.) <br>
Nu heb ik een manier gevonden waarop een image wel werkt. Ik kan de path naar zo’n image opslaan als een string en deze vervolgens inladen in de src. Op deze manier staan de images nog lokaal maar sla ik de data wel op in een database waardoor ik voor elk dier hun eigen afbeelding kan ophalen.

Dit alles komt er als volgt uit te zien als je gaat kijken naar de database structuur:
<p align="center">
  <img width="70%" src="https://github.com/ArisRosbach/blokTech/blob/main/images/databaseStructure.png" />
</p>

## Bronnen
https://webtalis.nl/woordenlijst/database/ <br>
https://www.tableau.com/learn/articles/location-data-types <br>
https://dba.stackexchange.com/questions/107089/decimal-or-point-data-type-for-storing-geo-location-data-in-mysql <br>
https://stackoverflow.com/questions/3748/storing-images-in-db-yea-or-nay <br>
https://www.lucidchart.com/pages/database-diagram/database-design 
