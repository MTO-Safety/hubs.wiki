Chatt funktioner

De olika chatt-funktionerna är de följande: 
* `/height <desired height>` - Ändra höjd av avatar.
* `/distancetoscreen <optional avatar name>` - Se avstånd från avatar till delad skärm i cm.
* `/spawnimage <image url>` Skapa en bild framför avatar.


## Varför det är implementerat:

### /height 
För att låta en användare utvärdera miljön med en inställd höjd. Detta bidrar till att en arbetsplats kan vara bättre anpassad till människor av varierande höjd.

### /distancetoscreen
Detta är implementerat för användas till utvärdering av miljö. Där man kan se ifall en användare är vid ett bra avstånd till skärmen. (ISO 9241-303)
### /spawnimage
För att låta en instruktör skapa en bild med arbetsuppgifter framför en användare eller sig själv. Det kan till exempel vara en checklista eller ett case som skall lösas.

## Hur det är implementerat:
För att skapa ett chatt-kommando så behöver man göra följande: 
* Lägga till önskad funktionalitet i [message-dispatch : funktion dispatchCommand](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L35)
* Lägga till önskat kommandonamn i `commands` i filen [react-components/chat-command-help](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/react-components/chat-command-help.js#L16)
* Lägga till hjälp-text för användaren i filen [assets/translations.data.json](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/assets/translations.data.json#L266) (länk är till ett exempel).

### /height 
Höjden av en avatar ställs in genom att räkna ut förhållandet mellan hubs system med att sätta en *skala* på avataren mot höjden i cm, mer info [här](https://hubs.mozilla.com/docs/creators-advanced-avatar-customization.html). Denna uträkning görs i  [message-dispatch : funktion setAvatarToHeight](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L87) och kallas av kommandot som kan finnas [här](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L118). Användare kan skriva in en höjd mellan 1 och 2.5m som höjd. Här kan man även se att användare kan använda andra kommandon, dessa är `show` och `reset`. Funktionen `show` låter en användare veta sin nuvarande höjd i centimeter och `reset` återställer höjden till den ordinarie som sätts när en användare ansluter till rummet som är ca 1.6m.
### /distancetoscreen
Denna funktion kan hittas vid [message-dispatch : funktion distancetoscreen](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L183) och kan användas för att antingen hämta avståndet från sin egen avatar till sin egen delade skärm genom att endast skriva `/distancetoscreen`. Den kan även användas för att få avståndet mellan en annan avatar och dennes skärm genom att skriva `/distancetoscreen <avatar-namn>`. Ifall en användare inte skriver in ett avatar namn så identifieras skärmdelningen för denne avatar enligt [message-dispatch : rad 207](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L207). Om en användare istället vill veta avståndet för en annan användare så identifieras först avataren med det inmatade namnet och sedan dennes skärm enligt [message-dispatch : rad 189](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L189).

Sedan tas kamera-objektet för den valda avataren fram enligt [message-dispatch : rad 218](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L218) och avståndet mellan denna och den valda skärmdelningen beräknas sedan enligt [message-dispatch : 223](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L223).

### /spawnimage

Koden är implementerad i [message-dispatch.js](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L149) och är uppdelad i olika if-satser beroende på vad användaren skriver in. För kollar den ifall användaren har skrivit något [i första argumentet](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L151), (i första argumentet skriver man URLn till bilden). Om användaren inte har skrivit in något så skickas ett felmeddelande i chatten som beskriver hur man använder kommandot.

Därefter kollar koden ifall man har skrivit in någon användare att placera bilden framför som det [andra argumentet](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L153). Om användaren existerar så hämtas den avataren med hjälp av funktionen [`getAvatarFromName()`](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L64), annars skickas ett felmeddelande att användaren inte finns. Om inget användarnamn skrivs in så hämtas avataren på den som [skrev kommandot](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L167).

När en avatar är hämtad så kommer bilden att placeras framför den med hjälp av funktionen [`attachObjToAvatar()`](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L72) som sätter positionen och rotationen på bilden.

## Hur det används:

### /height 
I chatten, skriv något av följande:
* `\height value` för att ändra avatarhöjd.
  * `value` är ett värde i meter mellan 1 till 2.5m
* `\height reset` för att återställa avatarhöjd.
* `\height show` för att få reda på avatarhöjd.

### /distancetoscreen

I chatten, skriv något av följande:
* `\distancetoscreen` för att se avståndet mellan egen avatar och delad skärm.
* `\distancetoscreen name` för att se avståndet mellan annan avatar och delad skärm.
  * `name` är namn på användare.

### /spawnimage

I chatten, skriv något av följande:
* `\spawnimage url name` för att placera en bild framför en användare.
  * `url` är en bildlänk.
  * `name` är namn på användare.
* `\spawnimage url` för att placera en bild framför dig själv.
  * `url` är en bildlänk.

## Framtida arbete:
### /height 
Gör mer noggrann undersökning på hur noga höjden stämmer när den ställs in.
### /distancetoscreen
En  funktion för att kunna se synvinkelgrad vore något man kan ta fram ur denna funktionen. (ISO 9241-303)
### /spawnimage
* Fixa en check så att endast bild URL kan godkänns, tror en sådan funktion finns implementerad i `media-loader`.