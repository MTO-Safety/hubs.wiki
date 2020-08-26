Chatt funktioner

De olika chatt-funktionerna är de följande: 
* `/height <desired height>` - Ändra höjd av avatar.
* `/distancetoscreen <optional avatar name>` - Se avstånd från avatar till delad skärm i cm.
* `/spawnimage <image url>` Skapa en bild framför avatar.


## Varför det är implementerat:

### /height 
För att låta en användare utvärdera miljön med en inställd höjd. Detta bidrar till att en arbetsplats kan vara bättre anpassad till människor av varierande höjd.

### /distancetoscreen
Detta är implementerat för användas till utvärdering av miljö. Där man kan se ifall en användare är vid ett bra avstånd till skärmen.
### /spawnimage
För att låta en instruktör skapa en bild med arbetsuppgifter framför en användare.

## Hur det är implementerat:
För att skapa ett chatt-kommando så behöver man göra följande: 
* Lägga till önskad funktionalitet i [message-dispatch : funktion dispatchCommand](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L35)
* Lägga till önskat kommandonamn i `commands` i filen [react-components/chat-command-help](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/react-components/chat-command-help.js#L16)
* Lägga till hjälp-text för användaren i filen [assets/translations.data.json](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/assets/translations.data.json#L266) (länk är till ett exempel).

### /height 
Höjden av en avatar ställs in genom att räkna ut förhållandet mellan hubs system med att sätta en *skala* på avataren mot höjden i cm, mer info [här](). Denna uträkning görs i  [message-dispatch : funktion setAvatarToHeight](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L87) och kallas av kommandot som kan finnas [här](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/message-dispatch.js#L118). Användare kan skriva in en höjd mellan 1 och 2.5m som höjd. Här kan man även se att användare kan använda andra kommandon, dessa är `show` och `reset`. Funktionen `show` låter en användare veta sin nuvarande höjd i centimeter och `reset` återställer höjden till den ordinarie som sätts när en användare ansluter till rummet som är ca 1.6m.
### /distancetoscreen

### /spawnimage

## Hur det används:

### /height 
En användare som vill ändra sin höjd till tex 1.8m skriver `/height 1.8`. Om användaren sedan vill säkerställa att hens höjd blev korrekt inställd kan hen skriva in `/height show`. Känner användaren sedan att hen vill återgå till ursprungshöjden så skriver hen `/height reset`.
### /distancetoscreen

### /spawnimage

## Framtida arbete:
