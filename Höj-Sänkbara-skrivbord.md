## Höj/Sänkbara skrivbord
### Varför det är implementerat:
För att öka användbarheten av miljön för utbildning och utvärdering.

Möjliggöra utvärdering av operatörsbord med placering av skärmar med kostnadseffektiv hårdvara.

### Hur det är implementerat:
- **Skapandet av borden**

Den största delen av koden för denna funktionaliteten är implementerad i filen [adjustable_desk_spawner](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/adjustable_desk_spawner.js). Skrivbordet är uppdelat i ben och skiva, benen är placerade i förväg i Mozilla [Spoke](https://hubs.mozilla.com/spoke) tillsammans med en osynlig bordsskiva som krävs för att få till kollision mellan användare och bordet samt positionering. Den synliga bordsskivan är uppladdad till Spokes server och laddas in via en URL till Hubs. Detsamma gäller för skärm-bilderna som placeras korrekt på bordsskivan enligt [adjustable_desk_spawner : funktion spawnSnapScreens](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/adjustable_desk_spawner.js#L161). Placeringen av dessa är tyvärr hårdkodad för de olika skrivborden, [koordinater](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/adjustable_desk_spawner.js#L62). En bättre lösning vore ifall man tex placerar osynliga skärmhållare på det osynliga skrivbordet. Detta eller ifall man använder sig av någon ny lösning när hubs implementerar skärm-fästandet, [Feature Request för Hubs, ligger i pipeline för sprint 2 Q3 2020](https://github.com/mozilla/hubs/issues/1324).
Dessa skärm-bilder följer med skrivbordet när det höjs/sänks genom [floaty-object : rad 169](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/components/floaty-object.js#L169).


I [adjustable_desk_spawner : funktion spawnDesks](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/adjustable_desk_spawner.js#L23)  samt [adjustable_desk_spawner : funktion spawnOrFindDesks](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/adjustable_desk_spawner.js#L246) kan man se att det första som sker är att klienten söker efter objekt-grupper där `Desk_Group` är början på namnet. Dessa är grupper skapade i Spoke och ska innehålla den osynliga bordsskivan (vars namn ska börja med `Invisible_Desk`) och bordsbenen. Om något av dessa två namnen inte stämmer kommer inte den synliga bordsskivan skapas. Man kan även se i [adjustable_desk_spawner : rad 43](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/adjustable_desk_spawner.js#L43) att bordskivans `media-loader` komponent används som en transportör för information som behöver nätverkas. Detta så att andra deltagare ska veta ifall bord redan finns i miljön eller inte vid ankomst.
   

Det kontrolleras ifall skrivborden redan finns i miljön då en spelare ansluter pga att någon annan anslutit före genom [adjustable_desk : rad 259 till 282](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/adjustable_desk_spawner.js#L259). Isåfall så identifierar klienten borden och säkerställer att dessa bland annat inte går att flytta med Oculus kontroller, [adjustable_desk : rad 284 till 309](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/adjustable_desk_spawner.js#L284). Ifall denna kontroll inte görs i nuvarande läge så kommer skrivbord skapas varje gång en spelare ansluter. Detta beror på samma anledning som varför man inte kan skapa skrivborden helt i Spoke direkt. Det går inte att flytta objekt skapade i Spoke via Hubs. Alltså måste man skapa objekten i Hubs för att de ska kunna förflyttas (i detta fallet höjas/sänkas).
  
- **Höj/Sänkning av borden**

Koden som gör skrivborden höj/sänkbara finns i [character-controller-system : rad 375](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/character-controller-system.js#L375) samt [character-controller-system : rad 147](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/character-controller-system.js#L147). Ifall en Oculus Quest-kontroll används så kontrolleras ifall den *vänstra* handkontrollen är positionerad enligt bilden nedan. Ifall handkontrollen är positionerad i detta läge under 200 ticks samt ifall handkontrollen är inom skrivbordets tillåtna höjd så kommer det skrivbordet i Hubs nu att följa handkontrollen. Detta är till för att använda det med ett riktigt höj/sänkbart skrivbord och görs genom  [character-controller-system : rad 414](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/character-controller-system.js#L414). Detta avbryts enkelt genom att flytta handkontrollen i någon annan axel än `y-axeln`.
Oculus Quest användare kan även använda knapparna `b` eller `a` för att höja/sänka, detta görs i [userinput/bindings/oculus-touch-user : rad 730](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/userinput/bindings/oculus-touch-user.js#L730). Detta görs på samma sätt som knapparna för tangentbord läggs till vilket förklaras nedan.

<p align ="center">
 <img src="https://github.com/MTO-Safety/hubs/blob/hubs-cloud/doc/Handkontroll.jpg" width=50%>
</p>



Skrivbord kan även höjas/sänkas med tangentbordet. Detta utförs genom en AFRAME-request och kontrollerna är implementerade filerna 
  * [character-controller-system : rad 454](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/character-controller-system.js#L454) - Funktionalitet

  * [userinput/bindings/keyboard-mouse-user : rad 476](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/userinput/bindings/keyboard-mouse-user.js#L476) - Skapande av keybinding.

  * [userinput/paths : rad 133](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/userinput/paths.js#L133) - Koppling till http-request.
  * [userinput/bindings/xforms : rad 80](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/userinput/bindings/xforms.js#L80) - Skapande av värdesfunktion för key binding.
Innan ett skrivbord höjs eller sänks så kontrolleras det så att det inte lämnar sitt tillåtna höjdintervall. Detta höjdintervall är hämtat ifrån [detta datablad ifrån ABB](https://search.abb.com/library/Download.aspx?DocumentID=3BSE087013&LanguageCode=en&DocumentPartId=&Action=Launch). 


För att någon höjning/sänkning ska göras så måste även avataren vara inom 2 meter ifrån skrivbordets center. Ett exempel på hur detta kontrolleras kan ses här i [character-controller-system : rad 429](https://github.com/MTO-Safety/hubs/blob/hubs-cloud/src/systems/character-controller-system.js#L429)

### Hur det används: 
- **Skapandet av borden**

I en värld skapad i Spoke, importera de önskade bordsbenen i världen tillsammans med bordsskivan. Bordskivan ska vara osynlig då denna används för kollision samt för att positionera det skrivbordet senare. Skapa en grupp av dessa, positionera dom korrekt (de ska vara korrekt positionerade med varandra om båda har koordinaterna `x:0 y:0 z:0` och döp gruppen till något som börjar med `Desk_Group_` följt av skrivbordstypen samt ett id, tex `Desk_Group_EOW-c_0`. Ha så att koordinaterna för både bordsskivan och bordsbenen är `0 0 0` och ändra istället koordinaterna för gruppen för positionering. Dessutom så ska bordsskivan döpas till något som börjar på `Invisible_Desk_` följt av bordstypen samt ett id, tex `Invisible_Desk_EOW-c_0`. Bordsbenens namn spelar egentligen ingen roll men bör gärna döpas till något som börjar med som tex `Desk_Frame_EOW-c_0`. Efter detta så bör det skapas ett skrivbord när en användare går in i rummet i Hubs.

- **Höj/Sänkning av borden**

  * **Oculus Quest:** Gå fram till skrivbordet, placera **vänster** handkontroll på skrivbordet enligt bilden ovan för att få skrivbordet att följa ditt höj/sänkbara. Annars kan du använda knapparna `b` för att höja skrivbordet och `a` för att sänka det.
  * **Tangentbord:** Gå fram till skrivbord och tryck på `u` för att höja skrivbordet och på `n` för att sänka det.

### Framtida arbete

Enligt utvecklarna bör en mer koden för skapandet av skrivbord ses över och eventuellt skrivas om från grunden. Detta bör göras när Hubs har implementerat funktionaliteten för objekt som man kan fästa objekt på (skärmar). Detta då en mer dynamisk variant bör skapas för att förbättra möjligheten att lägga in fler skrivbord och undvika hårdkodning.

En undersökning bör dessutom göras för att lösa problemet med att Oculus Quest tror att golvet i verkliga världen rör sig när det virtuella skrivbordet följer det verkliga. 
Oculus version: 