## HTTP methodes
HTTP staat voor Hyper Transfer Protocol. Het is ontworpen om het mogelijk te maken dat clients en servers met elkaar kunnen communiceren. <br>
GET, POST, PUT, PATCH en DELETE zijn de 5 meest voorkomende http methodes voor het ophalen van data uit een server en het verzenden van data naar een server. 

### GET
Het woord verraad het eigenlijk al een beetje. Met deze methode haal je data van de server op. Dit is een read-only methode. Dus het kan geen data uit de server wijzigen.

### POST
Met een post kun je data naar een server verzenden. De server maakt dan een nieuwe resource. Wanneer je nieuwe data verzend zal er automatisch een ID aan worden toegewezen om er zeker van te zijn dat de data uniek is. Kortom gebruik je deze methode als er nieuwe data wordt ingevoerd.

### PUT & PATCH
Deze twee methodes lijken heel erg op elkaar. Bijde kunnen namelijk een bestaande resource wijzigen. 
Het verschil is dat voor de PUT methode de request de volledig nieuwe versie bevat. Voor de PATCH methode de request alleen de specifieke wijziging hoeft te bevatten. Dus wanneer je met PUT werkt kun je alle gegevens van een resource wijzigen, en met een PATCH kun je alleen een specifiek gedeelte wijzigen.

### DELETE
Met deze methode kun je een specifieke resource verwijderen uit de server. 

## Bevinding
Er is echter een heel groot nadeel aan werken met PUT en DELETE. Het huidige HTML5 concept ondersteund deze methodes **niet**. <br>
Het kan zijn dat deze methodes nog worden geïmplementeerd maar dit lijkt echter geen haast te hebben. Vandaar dat je deze 2 methodes dan ook niet terug zult zien in mijn applicatie. Ondanks dat ik dus wel een delete functie heb gemaakt. Deze is gemaakt met de post methode

## Bronnen
https://medium.com/@9cv9official/what-are-get-post-put-patch-delete-a-walkthrough-with-javascripts-fetch-api-17be31755d28 <br>
https://www.w3schools.com/tags/ref_httpmethods.asp <br>
https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/DELETE <br>
https://stackoverflow.com/questions/5162960/should-put-and-delete-be-used-in-forms
