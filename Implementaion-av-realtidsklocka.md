Implementaion av realtidsklocka

### Varför det är implementerat:
Som tågklarerare arbetar man tillsammans i ett kontrollrum där alla noteringar sker med en tidstämpel. På tågledningscetralerna finns det en digital klocka som visar `hh:mm:ss` med svart bakgrund och röd text, likt den som är implementerad i miljön. Denna klocka skapar även en verklighetsförankring och ger en mer immersiv upplevelse.

### Hur det är implementerat:

Klockan är främst uppdelad i två filer, [digital-clock.js](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/digital-clock.js) där all kod för implementationen finns och [digital-clock-lines.json](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/digital-clock-lines.json) som är ett uppslagsverk för alla punkter som streck dras emellan vid rendering.

Klockan olika delar är uppdelad i grupper för att underlätta positioneringen av siffrorna och själva klockan i sig.
```
+-- clockGroup
|   +-- secGroup
|   |   +-- secGroupLow
|   |   +-- secGroupHigh
|   +-- minGroup
|   |   +-- minGroupLow
|   |   +-- minGroupHigh
|   +-- hourGroup
|   |   +-- hourGroupLow
|   |   +-- hourGroupHigh
```
Postionen för timmar, minuter och sekunder sätts i respektive grupp, om man vill flytta hela klockan gör man det i `clockGroup`.

Själva klockan i sig fungerar som så att alla punker som streck ska dras igenom laddas in från filen `digital-clock-lines.json`, i den filen ligger alla siffror som matriser. Exempel på siffra 0:
```
      x     y     z 
p1  -1.0, -1.0,  0.0,
p2   1.0, -1.0,  0.0,
p3   1.0,  1.0,  0.0,

p4   1.0,  1.0,  0.0,
p5  -1.0,  1.0,  0.0,
p6  -1.0, -1.0,  0.0,

p7  -1.0, -1.0,  0.0,
p8  -1.0, -1.0,  0.0,
p9  -1.0, -1.0,  0.0,

p10 -1.0, -1.0,  0.0,
p11 -1.0, -1.0,  0.0,
p12 -1.0, -1.0,  0.0,

p13 -1.0, -1.0,  0.0,
p14 -1.0, -1.0,  0.0,
p15 -1.0, -1.0,  0.0,

p16 -1.0, -1.0,  0.0,
p17 -1.0, -1.0,  0.0,
p18 -1.0, -1.0,  0.0
```
Varje grupp av tre rader är en linje, threejs använder tre punkter per linje för att att rita. I detta fallet är de två första grupperna `p1-p6` de punkter som faktiskt ritar nollan, men eftersom att alla siffror måste ha lika många grupper så ritar vi då sista punkten på samma ställe för att fylla ut. Punkternas positioner är i ett högerorienterat ON-System i XY-planet.


I funktionen [tick()](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/digital-clock.js#L134) hämtas den aktuella tiden och värdet skickas till uppdateringsfunktionerna för respektive enhet. I t.ex. [updateSec(s)](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/digital-clock.js#L154) så uppdateras klockan genom att punkterna flyttas till sina nya positioner och på så sätt "ritas" en ny klocka. Detta gör så att man inte behöver skapa nya element vid varje uppdatering av klockan, utan det räcker med att flytta positionen för dom.

### Hur det används: 

För att flytta på klockan så ändra i konstanterna definerade [här](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/digital-clock.js#L5). Koden för att skapa klockan när rummet laddas in finns i [hubs.js](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/hub.js), koden importeras [här](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/hub.js#L159) och klockan skapas [här](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/scene-entry-manager.js#L135).

<p align ="center">
 <img src="https://github.com/MTO-Safety/hubs/blob/hubs-cloud/doc/clock-demo.gif" width=50%>
</p>

### Framtida arbete:

* Implementera så att klockan kan positioneras via ett element skapar i Spokes, för att underlätta positioneringen och göra det lättare att lägga till/ta bort klockan.
* Reducera antalet punkter som behövs för att rita siffrorna, det borde gå att rita alla siffror med 4 linjer istället för 6 som användes nu.
* Byt från [THREE.Line](https://threejs.org/docs/#api/en/objects/Line) till [THREE.MeshLine](https://github.com/spite/THREE.MeshLine) för att kunna ändra tjocklet osv på linjerna.
* Ta bort redundant kod.