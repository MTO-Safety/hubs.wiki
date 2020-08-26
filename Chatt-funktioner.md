Chatt funktioner

De olika chatt-funktionerna är de följande: 
* **/height <desired height>** - Ändra höjd av avatar.
* **/distancetoscreen <optional avatar name>** - Se avstånd från avatar till delad skärm i cm.
* **/spawnimage <image url>** Skapa en bild framför avatar.


## Varför det är implementerat:

### /height 
För att låta en användare utvärdera miljön med en inställd höjd. Detta bidrar till att en arbetsplats kan vara bättre anpassad till människor av varierande höjd.

### /distancetoscreen
Detta är implementerat för användas till utvärdering av miljö. Där man kan se ifall en användare är vid ett bra avstånd till skärmen.
### /spawnimage

För att låta en instruktör skapa en bild med arbetsuppgifter framför en användare eller sig själv. Det kan till exempel vara en checklista eller ett case som skall lösas.
## Hur det är implementerat:

### /height 

### /distancetoscreen

### /spawnimage

Koden är implementerad i [message-dispatch.js](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L149) och är uppdelad i olika if-satser beroende på vad användaren skriver in. För kollar den ifall användaren har skrivit något [i första argumentet](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L151), (i första argumentet skriver man URLn till bilden). Om användaren inte har skrivit in något så skickas ett felmeddelande i chatten som beskriver hur man använder kommandot.

Därefter kollar koden ifall man har skrivit in någon användare att placera bilden framför som det [andra argumentet](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L153). Om användaren existerar så hämtas den avataren med hjälp av funktionen [`getAvatarFromName()`](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L64), annars skickas ett felmeddelande att användaren inte finns. Om inget användarnamn skrivs in så hämtas avataren på den som [skrev kommandot](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L167).

När en avatar är hämtad så kommer bilden att placeras framför den med hjälp av funktionen [`attachObjToAvatar()`](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L72) som sätter positionen och rotationen på bilden.

## Hur det används:

### /height 

### /distancetoscreen

### /spawnimage

I chatten, skriv något av följande:
* `\spawnimage url name` för att placera en bild framför en användare.
  * `url` är en bildlänk.
  * `name` är namn på användare.
* `\spawnimage url` för att placera en bild framför dig själv.
  * `url` är en bildlänk.

## Framtida arbete:

### /spawnimage
* Fixa en check så att endast bild URL kan godkänns, tror en sådan funktion finns implementerad i `media-loader`.