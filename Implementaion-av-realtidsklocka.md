Implementaion av realtidsklocka

### Varför det är implementerat:
Som tågklarerare arbetar man tillsammans i ett kontrollrum där alla noteringar sker med en tidstämpel. På tågledningscetralerna finns det en digital klocka som visar `hh:mm:ss` med svart bakgrund och röd text, likt den som är implementerad i miljön. Denna klocka skapar även en verklighetsförankring och ger en mer immersiv upplevelse.

### Hur det är implementerat:

Klockan är främst uppdelad i två filer, [digital-clock.js](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/digital-clock.js) där all kod för implementationen finns och [digital-clock-lines.json](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/digital-clock-lines.json) som är ett uppslagsverk för alla punkter som streck dras emellan vid rendering.

Klockan olika delar är uppdelad i grupper för att underlätta positioneringen av siffrorna och själva klockan i sig.

+-- clockGroup
- secGroup
| |- secGroupLow
| |- secGroupHigh
|- minGroup
| |- minGroupLow
| |- minGroupHigh
|- hourGroup
| |- hourGroupLow
| |- hourGroupHigh

### Hur det används: 

### Framtida arbete:
