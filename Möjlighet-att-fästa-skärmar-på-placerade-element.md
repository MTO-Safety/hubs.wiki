### Möjlighet att fästa skärmar på placerade element

### Varför det är implementerat:

För att kunna utföra simulerade scenarion med miljön så behöver man kunna använda de placerade skärmarna på skrivborden. Detta tillsammans med att [Mozilla Hubs](https://hubs.mozilla.com/) i dagsläget inte har något stöd för att smidigt positionera skärmdelningar gör att denna funktionalitet var behövde implementeras. Detta kan då användas till att till exempel fästa en skärm med spelet [Hallbergsfjärren](https://www.sjk.se/ovriga-produkter/) ska kunna placeras på skrivbordsskärmarna.

### Hur det är implementerat:

Implementationen är baserad på en [Gist av Utopiah (Fabien Benetou)](https://gist.github.com/Utopiah/f2b11a8026030b726ecc8c8c9430a9b4) och är implementerad i filen [floaty-object](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js). 

Vid ankomst till ett Hubs-rum så söker klienten efter objekt som har blivit döpta till `SnapObject` och placerar dessa i en lista över potentiella ställen att fästa en skärmdelning på. Detta görs vid [floaty-object : rad 29](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L29). 

När en användare sedan skapar en delad skärm eller ett annat objekt som kommer klienten kontrollera ifall detta objekt är tillräckligt nära ett `SnapObject` medans skärmen förflyttas. Funktioner för att hämta närmsta `SnapObject`, kontrollera ifall detta är inom räckhåll kan hittas vid [floaty-object : funktion getClostestSnapObject](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L59) och [floaty-object : funktion snapTargetWithinRange](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L91). 

Ifall det `SnapObject` som är närmst är inom räckhåll för den delade skärmen medans användaren håller i den så kommer `SnapObject`et markeras genom [floaty-object : funktion updateSnapTarget](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L73). Ifall inget `SnapObject` är inom räckhåll så avmarkeras det senaste vilket kan ses i [floaty-object : funktion clearSnapTarget](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L85). Dessa är funktioner som kallas vid behov ifrån den delade skärmens `tick` funktion.

Skärmens `tick` funktion kan ses i [floaty-object : funktion tick](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L103) och kallas på varenda system-tick. Det är denna funktionen som kollar igenom miljön ifall någon av de funktionerna som står ovan skall 


### Hur det används: 

### Framtida arbete: