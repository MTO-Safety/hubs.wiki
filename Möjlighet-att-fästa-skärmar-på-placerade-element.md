### Möjlighet att fästa skärmar på placerade element

### Varför det är implementerat:

För att kunna utföra simulerade scenarion med miljön så behöver man kunna använda de placerade skärmarna på skrivborden. Detta tillsammans med att [Mozilla Hubs](https://hubs.mozilla.com/) i dagsläget inte har något stöd för att smidigt positionera skärmdelningar gör att denna funktionalitet var behövde implementeras. Detta kan då användas till att till exempel fästa en skärm med spelet [Hallbergsfjärren](https://www.sjk.se/ovriga-produkter/) ska kunna placeras på skrivbordsskärmarna.

### Hur det är implementerat:

Implementationen är baserad på en [Gist av Utopiah (Fabien Benetou)](https://gist.github.com/Utopiah/f2b11a8026030b726ecc8c8c9430a9b4) och är implementerad i filen [floaty-object](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js). 

Vid ankomst till ett Hubs-rum så söker klienten efter objekt som har blivit döpta till `SnapObject` och placerar dessa i en lista över potentiella ställen att fästa en skärmdelning på. Detta görs vid [floaty-object : rad 29](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L29). 

När en användare sedan skapar en delad skärm eller ett annat objekt som kommer klienten kontrollera ifall detta objekt är tillräckligt nära ett `SnapObject` medans skärmen förflyttas. Funktioner för att hämta närmsta `SnapObject`, kontrollera ifall detta är inom räckhåll kan hittas vid [floaty-object : funktion getClostestSnapObject](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L59) och [floaty-object : funktion snapTargetWithinRange](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L91). 

Ifall det `SnapObject` som är närmst är inom räckhåll för den delade skärmen medans användaren håller i den så kommer `SnapObject`et markeras genom [floaty-object : funktion updateSnapTarget](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L73). Ifall inget `SnapObject` är inom räckhåll så avmarkeras det senaste vilket kan ses i [floaty-object : funktion clearSnapTarget](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L85). Dessa är funktioner som kallas vid behov ifrån den delade skärmens `tick` funktion.

Skärmens `tick` funktion kan ses i [floaty-object : funktion tick](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L103) och kallas på varenda system-tick. Det är denna funktionen som kollar igenom miljön ifall någon av de funktionerna som står ovan skall kallas på (där enda undantaget är i skärmens `remove` funktion som kallas när den delade skärmen tas bort av en användare, detta förklaras längre ner).
Kontrollen för ifall ett `SnapObjekt` är inom räckhåll kontrolleras var 15e tick (för att spara prestanda) och kan ses i [floaty-object : rad 111] (https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L111). Detta kontrolleras bara ifall en användare håller i skärmdelningen. 

När en användare släpper skärmdelningen så utförs koden i [floaty-object : rad 147](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L147). Ifall ett `SnapObject` då är inom räckhåll så kommer del delade skärmen att fästa sig vid denna med hjälp av funktionerna som visades ovan.

När en skärmdelning blir raderad av en användare så utförs koden vid [floaty-object : rad 276](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L276).

Om en skärmdelning är fäst på ett `SnapObject` som sitter på ett skrivbord så kommer den delade skärmen dessutom att följa med när skrivbordet höjs/sänks. Detta görs via [floaty-object : rad 174](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L174).



### Hur det används: 
För att skapa ett `SnapObject` så lägger man till en bild antingen i Spoke eller via klienten i Hubs. Ett exempel på att lägga till via klienten kan ses i [adjustable_desk_spawner : rad 161](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/adjustable_desk_spawner.js#L161). 
Det viktiga är att objektets namn är `SnapObject` för att klienten sedan ska kunna identifiera objektet.

För att fästa en delad skärm eller video på ett `SnapObject` så drar man helt enkelt den delade skärmen till ens önskade `SnapObject` och släpper. Detta visas i videon nedan.
<p align ="center">
 <img src="https://github.com/MTO-Safety/hubs/blob/hubs-cloud/doc/screen-snapping-demo.gif" width=75%>
</p>

### Framtida arbete:

Det framtida arbetet för denna funktionalitet beror på vad Hubs tar för riktning med sin implementation av denna funktionalitet. Detta diskuteras i [Feature Request för Hubs, ligger i pipeline för sprint 2 Q3 2020](https://github.com/mozilla/hubs/issues/1324). Förmodligen kommer dessa `Media-Frames` inte kunna förflyttas via klienten om de skapas i Spoke och behöver då skapas av klienten i sig. Det som kommer vara den stora skillnaden är att man borde skapa dessa `Media-Frames` istället för att skapa vanliga bilder med ett speciellt namn. Det vore mycket bättre att använda sig av Hubs inbyggda kollisioner som alltid beräknas av deras fysiksystem. 
