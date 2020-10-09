# Overview	

# Tervezés
## 1. Bevezetés
A feladat egy olyan online áruház alkalmazás készítése, melyben egyedi formátumú CIFF képekből álló CAFF formátumú animált képeket lehet vásárolni, és mely eleget tesz egy biztonságkritikus szoftver követelményeinek. Ennek biztosításához szükség van az alkalmazás tervezésének, fejlesztésének és tesztelési folyamatának a megtervezéséhez, melynek során a funkcionális követelményeken túl hangsúlyt kell fektetni a biztonsági követelményekre is. Ennek érdekében Threat, Risk, Vulnerability analízist hajtottunk végre, melynek során azonosítottuk a rendszert és annak környezetét, a biztonsági követelményeket (CIA + AAA), elvégeztük a veszélyek felmérését (threat assessment), és a védekezési mechanizmusok felírását. Ezt követően elkészítettük az architektúra tervét, megjelölve a használni kívánt technológiákat, valamint az alkalmazás biztonságának ellenőrzésére és javítására a tesztelési tervet.

A megvalósítás során használni kívánt technológiák:
- Kliens: HTML, CSS, JS
- Szerver: C#, ASP.NET Core
- Parser: C/C++

## 2. Követelmények
### 2.1. Funkcionális követelmények
A rendszer használatához előzetes regisztráció/bejelentkezés szükséges. Jogosultságok szempontjából megkülönböztetjük a felhasználókat és az adminisztrátor(oka)t.
Jogosultságok tekintetében a felhasználónak lehetősége nyílik fájl(ok) feltöltésére, letöltésére, keresésére, megjegyzés írására és törlésére, míg az adminisztrátor fájlokat, megjegyzéseket, és felhasználókat törölhet, az utóbbin módosíthat egyúttal.
A feltöltött fájlok feldolgozása és megjelenítése természetesen a rendszer alapvető feladatai közé tartoznak. A szerver oldali követelmények a CAFF formátumú fájlok feldolgozása, illetve ezen fájlokból előnézet generálása a webshopban való megjelenítéshez.
Az alábbi ábrán láthatóak az egyes aktorok a hozzájuk tartozó felhasználási szcenáriókkal:

TODOD: felhasználási szcenáriók diagram

### 2.2. Biztonsági követelmények és célok
Mivel a funkcionális követelményeket már megfogalmaztuk, a rendszer és a környezete az alábbi ábra szerint képzelhetjük el:

TODO: rendszer és környezete diagram

A rendszerünkkel csak felhasználók, és adminisztrátorok tudnak interakcióba lépni. Az ábrán látható szaggatott piros vonal azt jelzi, hogy a felhasználóink, és adminisztrátoraink interakcióit bizalmi szinten kezelni kell. 
A rendszer működtetéséhez szükség lesz a felhasználók adatainak, valamint az egyes képek adatainak tárolására. A tárolt adatok között a következő kapcsolatokat kell felépíteni: A felhasználókat össze kell tudnunk kötni az általuk írt megjegyzésekkel.
Az online áruház, mint szoftver, biztonsági követelményeit hat nagy kategóriába sorolhatjuk: CIA és AAA. Az egyes kategóriákhoz az alábbi követelményeket határoztuk meg.

Bizalmasság (confidentiality)
- Minden felhasználó csak a saját (regisztrációhoz szükséges) személyes adatait ismerheti.
- A felhasználó a fájlok adatai közül csak a feltöltő felhasználónevét ismeri, a képekről egyik felhasználó sem tudja, hogy melyik felhasználó töltötte le, csak a letöltések számát ismeri.
- A fájlokhoz írt megjegyzésnél csak a felhasználó felhasználóneve látszik.

Integritás (integrity)
- A felhasználók csak a saját személyes adataikat módosíthatják.
- A felhasználó törölheti saját megjegyzéseit.
- Csak adminisztrátor törölhet fájlokat és felhasználókat.

Elérhetőség (availability)
- A felhasználó a már feltöltött, de még nem törölt fájlok között bármikor kereshet, bármikor megnézheti a megjegyzéseket, és újakat adhat hozzá.
- A felhasználó bármikor letölthet egy fájlt.

Autentikáció (authentication)
- A felhasználó csak a regisztráció után tud bejelentkezni.
- A felhasználó csak bejelentkezés után tud fájlt fel- és letölteni, megjegyzést írni, illetve keresni.

Autorizáció (authorization)
- A fájlok, megjegyzések és felhasználók törlése az adminisztrátori szerepkörhöz kötött.

Auditálás (auditing)
- A felhasználók fel- és letöltéseit, illetve megjegyzéseit, a megjegyzések törlését naplózni kell.
- Az adminisztrátorok által végzett módosításokat és törléseket is naplózni kell.

A követelmények ismeretében meghatározhatjuk a megvalósítandó biztonsági célokat. Ilyen cél például a biztonságos adattárolás, a naplózás, a szerepkör alapú hozzáférés-védelem, valamint a felhasználói fiókok menedzsmentje.

### 2.3. Threat assessment
A threat assessment első lépéseként szükség van az alkalmazáshoz kapcsolódó assetek meghatározására. Ehhez az összes lehetséges aktoron végigmenve fell kell írni a hozzájuk tartozó use case-eket, és ezek alapján meghatározni a megvalósításhoz szükséges komponenseket és asseteket, melynek eredményeképp a rendszer adatfolyam diagramját kapjuk meg.

Második lépés a támadó modell kidolgozása, melynek során azonosítani kell az egyes assetekhez tartozó veszélyforrásokat, ehhez a STRIDE keretrendszert használtuk.

#### 2.3.1. Assetek megállapítása
Az assetek három típusra oszthatók:
- fizikai assetek
- emberi assetek
- logikai assetek

A különféle assetek megállapításához szükség van az alkalmazáshoz köthető use case-ek felírására.
Az egyszerű felhasználókhoz tartozó use case-ek az online áruházban lévő CAFF fájlok letöltése, keresése, a fájlokhoz megjegyzés írása és saját megjegyzéseinek törlésére, illetve az áruházba fájlok feltöltése. Ahhoz, hogy az alkalmazás biztonságos legyen, ezen szolgáltatások igénybevételét, ha a felhasználónak még nincs fiókja, akkor regisztráció, ha van, akkor bejelentkezés előzi meg. A felhasználóhoz tartozó use case diagram:

TODO: felhasználó use case diagram

Az adminisztrátori jogosultságokkal rendelkező felhasználó (adminisztrátor) feladata az oldal üzemeltetése és a rajta lévő tartalom monitorozása, így ő nem képes az egyszerű felhasználó által igénybe vehető szolgáltatásokat használni (fájl feltöltés, letöltés stb.), hanem feladata szükség esetén felhasználói fiókok, fájlok, megjegyzések törlése vagy felhasználói fiókok módosítása. Az adminisztrátorhoz tartozó use case diagram:

TODO: adminisztrátor use case diagram

Ezek alapján már meg lehet határozni a rendszerhez szükséges asseteket.
**Fizikai assetek** lesznek a webszerverek és fizikai gépek, melyeken az alkalmazás fog futni, és az alkalmazás online természete miatt hálózati eszközök is szükségesek.
Az **emberi assetek** közé a felhasználók és az adminisztrátor(ok) tartoznak.
A **logikai assetek** közé tartozik a böngésző, hiszen az áruház online módon fog működni, és mivel az alkalmazás szolgáltatásainak igénybevétele bejelentkezéshez kötött, szükség lesz egy regisztrációt, illetve bejelentkezést megvalósító komponensre is. A felhasználói fiókkal rendelkező felhasználók tárolására, illetve a webáruházban lévő fájlok és hozzájuk tartozó megjegyzések tárolására pedig külön adatbázisok kellenek. Az autentikációs komponensnek tudnia kell hozzáférni a felhasználói adatbázishoz egy külön felhasználó-kezelő komponensen keresztül, hogy azonosítani tudja, hogy az éppen belépni próbáló személy valóban rendelkezik-e felhasználói fiókkal, illetve regisztráció esetén hozzá tudja adni az új felhasználót az adatbázishoz. A képekhez kapcsolódó szolgáltatásokat (feltöltés, letöltés, törlés, megjegyzés írása) egy képkezelő komponens valósítja meg, melynek hozzáférése van a képekhez tartozó adatbázishoz, és kapcsolatban áll a felhasználó-kezelővel is, hiszen kapcsolatot kell létesíteni a felhasználók és az általuk letöltött, feltöltött fájlok és azokhoz írt megjegyzéseik között.
Az egyes asseteket, komponenseket, a köztük lévő interakciókat és a közöttük felmerülő biztonsági határokat az alábbi adatfolyam diagram szemlélteti:

TODO: adatfolyam diagram

#### 2.3.2. Támadó modell kidolgozása
Az alkalmazáshoz kapcsolódó különféle veszélyforrások feltárásához a STRIDE keretrendszert használtuk. Ezen modell 6 kategóriába sorolja a potenciális veszélyforrásokat, ezzel egy alapot adva a biztonsági rések megtalálásához. Ehhez különféle lehetséges támadási szcenáriókat, ún. abuse case-eket írtunk fel.

**Megszemélyesítés** (spoofing) veszélye akkor állhat fenn, ha valaki felhasználónak vagy adminisztrátornak adja ki magát:
- Felhasználói megszemélyesítés esetén jogosulatlanul tölthet le fájlokat más nevében, kéretlen fájlokat tölthet fel, nem kívánt megjegyzéseket írhat, és láthatja a megszemélyesített felhasználó személyes adatait.
- Adminisztrátori megszemélyesítéssel hozzáférése lesz az adatbázisokhoz, az azokban lévő összes felhasználó személyes adataihoz, az adatbázisok adatait módosítani, törölni tudja.

**Hamisítás**sal (tampering) elsősorban a belső adatfolyamok, komponensek és adatbázisok esetén kell számolni. Ekkor a támadók célja lehet az egyes komponensek viselkedésének vagy az adatbázisok tartalmának megváltoztatása, illetve az egyes komponensek közötti kommunikáció manipulációja, mindezekkel kárt okozva a rendszer egészében.

**Tevékenység letagadása** (repudiation) állhat fenn, ha egy felhasználó kéretlen fájlt tölt fel vagy megjegyzést ír, hogy aztán azt később törölve tagadni tudja ezen cselekedetek elvégzését. Ez kiküszöbölhető a különféle tevékenységek valamilyen szintű naplózásával és nyomon követhetőségének implementálásával.

**Információ szivárgás** (information disclosure) akkor állhat fenn, ha például egy bejelentkezett felhasználó hozzáférést kap titkos adatokhoz, például más felhasználó személyes adatait is látja, nem csak a felhasználónevét, vagy látja, hogy az egyes fájlokat kik töltötték le.

**Szolgáltatás-megtagadás** (denial of service) esetén a támadók valamilyen módon elérhetetlenné teszik a felhasználók számára az applikáció szolgáltatásainak igénybevételét, például a webszerver ellen indított támadással.

**Jogosultsági szint emelése** (elevation of privilege) során egy egyszerű felhasználó adminisztrátori jogosultsággal ruházza fel magát, így hozzáférést szerezve a rendszer komponenseihez és adatbázisaihoz.

### 2.4. Szükséges biztonsági funkcionalitások
A biztonsági követelmények felírásával és a lehetséges abuse case-ek feltárásával lehetőség nyílik az implementálni kívánt biztonsági funkcionalitások megállapításához.

Az applikáció használatához feltétel lesz egy autentikációs lépés, vagyis az egyes szolgáltatások csak regisztráció, illetve bejelentkezés után vehetők igénybe. A megvalósítandó alkalmazás webes természetéből adódóan ez egy jelszó alapú autentikáció lesz.

Az egyes felhasználók (egyszerű felhasználó és adminisztrátor) különféle szerepkörrel rendelkeznek, így egyes műveletek elvégzéséhez csak adminisztrátorok jogosultak (felhasználó és fájl törlése), illetve egy felhasználó csak saját maga által írt megjegyzést törölhet. Ezen műveletek elvégzése előtt tehát szükség van a jogosultsági szint ellenőrzésére szerep alapú autorizációs eljárás implementálásával.

Mivel mind az egyszerű felhasználók, mind az adminisztrátorok rendelkeznek bizonyos törlési jogokkal, ezen tevékenységeket naplózni kell az elszámoltathatóság biztosítása érdekében

A felhasználók személyes adatait és a bejelentkezéshez szükséges jelszót védeni kell, így ezek tárolása és átvitele titkosított módon kell történjen.

# Native Component		
 [Local test](Local-test)		

 [Remote test](Remote-test)		

 [Pooling tests](Pooling-tests)		

 [Sample rate](Sample-rate)		

# Testing and Implementation	
 [Server side test](Server-side-test)		

 [Client side test](Client-side-test)