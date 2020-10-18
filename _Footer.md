# Tervezés
## 1. Bevezetés
A feladat egy olyan online áruház alkalmazás készítése, melyben egyedi formátumú CIFF képekből álló CAFF formátumú animált képeket lehet vásárolni, és mely eleget tesz egy biztonságkritikus szoftver követelményeinek. Ennek biztosításához szükség van az alkalmazás tervezésének, fejlesztésének és tesztelési folyamatának a megtervezéséhez, melynek során a funkcionális követelményeken túl hangsúlyt kell fektetni a biztonsági követelményekre is. Ennek érdekében Threat, Risk, Vulnerability analízist hajtottunk végre, melynek során azonosítottuk a rendszert és annak környezetét, a biztonsági követelményeket (CIA + AAA), elvégeztük a veszélyek felmérését (threat assessment), és a védekezési mechanizmusok felírását. Ezt követően elkészítettük az architektúra tervét, valamint az alkalmazás fukcionalitásának, biztonságának ellenőrzésére és javítására a tesztelési tervet.

A megvalósítás során használni kívánt technológiák:
- Kliens: HTML, CSS, JS
- Szerver: C#, ASP.NET Core
- Parser: C++
- Adatbázis: MS SQL

## 2. Követelmények
### 2.1. Funkcionális követelmények
A rendszer használatához előzetes regisztráció/bejelentkezés szükséges. Jogosultságok szempontjából megkülönböztetjük a felhasználókat és az adminisztrátor(oka)t. <br />
Jogosultságok tekintetében a felhasználónak lehetősége nyílik fájl(ok) feltöltésére, letöltésére, keresésére, megjegyzés írására és törlésére, míg az adminisztrátor fájlokat, megjegyzéseket, és felhasználókat törölhet, az utóbbin módosíthat egyúttal. <br />
A feltöltött fájlok feldolgozása és megjelenítése természetesen a rendszer alapvető feladatai közé tartoznak. A szerver oldali követelmények a CAFF formátumú fájlok feldolgozása, illetve ezen fájlokból előnézet generálása a webshopban való megjelenítéshez. <br />
Az alábbi ábrán láthatóak az egyes aktorok a hozzájuk tartozó felhasználási szcenáriókkal:

![Felhasználási szcenáriók](https://github.com/VancsodiMelinda/SzgbiztonsagHF/blob/master/Images/Felhaszn%C3%A1l%C3%A1si%20szcen%C3%A1ri%C3%B3k.png)

### 2.2. Biztonsági követelmények és célok
Mivel a funkcionális követelményeket már megfogalmaztuk, a rendszert és a környezetét az alábbi ábra szerint képzelhetjük el:

![Rendszer és környezete](https://github.com/VancsodiMelinda/SzgbiztonsagHF/blob/master/Images/2.2_block_diagram.png)

A rendszerünkkel csak felhasználók, és adminisztrátorok tudnak interakcióba lépni. Az ábrán látható szaggatott piros vonal azt jelzi, hogy a felhasználóink, és adminisztrátoraink interakcióit bizalmi szinten kezelni kell. <br />
A rendszer működtetéséhez szükség lesz a felhasználók adatainak, valamint az egyes képek adatainak tárolására. A tárolt adatok között a következő kapcsolatokat kell felépíteni: A felhasználókat össze kell tudnunk kötni az általuk írt megjegyzésekkel és letöltött képeikkel. <br />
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
- A fájlok, megjegyzések és felhasználók törlése az adminisztrátori szerepkörhöz kötött, illetve a felhasználók csak saját megjegyzéseiket tudják törölni.

Auditálás (auditing)
- A felhasználók fel- és letöltéseit, illetve megjegyzéseit, a megjegyzések törlését naplózni kell.
- Az adminisztrátorok által végzett módosításokat és törléseket is naplózni kell.

A követelmények ismeretében meghatározhatjuk a megvalósítandó biztonsági célokat. Ilyen cél például a biztonságos adattárolás, a naplózás, a szerepkör alapú hozzáférés-védelem, valamint a felhasználói fiókok menedzsmentje.

### 2.3. Threat assessment
A threat assessment első lépéseként szükség van az alkalmazáshoz kapcsolódó assetek meghatározására. Ehhez az összes lehetséges aktoron végigmenve fel kell írni a hozzájuk tartozó use case-eket, és ezek alapján meghatározni a megvalósításhoz szükséges komponenseket és asseteket, melynek eredményeképp a rendszer adatfolyam diagramját kapjuk meg. <br />
Második lépés a támadó modell kidolgozása, melynek során azonosítani kell az egyes assetekhez tartozó veszélyforrásokat, ehhez a STRIDE keretrendszert használtuk.

#### 2.3.1. Assetek megállapítása
Az assetek három típusra oszthatók:
- fizikai assetek
- emberi assetek
- logikai assetek

A különféle assetek megállapításához szükség van az alkalmazáshoz köthető use case-ek felírására. <br />
Az egyszerű felhasználókhoz tartozó use case-ek az online áruházban lévő CAFF fájlok letöltése, keresése, a fájlokhoz megjegyzés írása és saját megjegyzéseinek törlése, illetve az áruházba fájlok feltöltése. Ahhoz, hogy az alkalmazás biztonságos legyen, ezen szolgáltatások igénybevételét, ha a felhasználónak még nincs fiókja, akkor regisztráció, ha van, akkor bejelentkezés előzi meg. A felhasználóhoz tartozó use case diagram:

![Felhasználói use case diagram](https://github.com/VancsodiMelinda/SzgbiztonsagHF/blob/master/Images/Use%20case%20diagram%20felhaszn%C3%A1l%C3%B3.png)

Az adminisztrátori jogosultságokkal rendelkező felhasználó (adminisztrátor) feladata az oldal üzemeltetése és a rajta lévő tartalom monitorozása, így ő nem képes az egyszerű felhasználó által igénybe vehető szolgáltatások többségét használni (fájl feltöltés, letöltés stb.), hanem feladata szükség esetén felhasználói fiókok, fájlok, megjegyzések törlése vagy felhasználói fiókok módosítása. Az adminisztrátorhoz tartozó use case diagram:

![Adminisztrátori use case diagram](https://github.com/VancsodiMelinda/SzgbiztonsagHF/blob/master/Images/Use%20case%20diagram%20adminisztr%C3%A1tor.png)

Ezek alapján már meg lehet határozni a rendszerhez szükséges asseteket.

**Fizikai assetek** lesznek a webszerverek és fizikai gépek, melyeken az alkalmazás fog futni, és az alkalmazás online természete miatt hálózati eszközök is szükségesek.

Az **emberi assetek** közé a felhasználók és az adminisztrátor(ok) tartoznak.

A **logikai assetek** közé tartozik a böngésző, hiszen az áruház online módon fog működni, és mivel az alkalmazás szolgáltatásainak igénybevétele bejelentkezéshez kötött, szükség lesz egy regisztrációt, illetve bejelentkezést megvalósító komponensre is. A felhasználói fiókkal rendelkező felhasználók tárolására, illetve a webáruházban lévő fájlok és hozzájuk tartozó megjegyzések tárolására pedig külön adatbázisok kellenek. Az autentikációs komponensnek tudnia kell hozzáférni a felhasználói adatbázishoz egy külön felhasználó-kezelő komponensen keresztül, hogy azonosítani tudja, hogy az éppen belépni próbáló személy valóban rendelkezik-e felhasználói fiókkal, illetve regisztráció esetén hozzá tudja adni az új felhasználót az adatbázishoz. A képekhez kapcsolódó szolgáltatásokat (feltöltés, letöltés, törlés, megjegyzés írása) egy képkezelő komponens valósítja meg, melynek hozzáférése van a képekhez tartozó adatbázishoz, és kapcsolatban áll a felhasználó-kezelővel is, hiszen kapcsolatot kell létesíteni a felhasználók és az általuk letöltött, feltöltött fájlok és azokhoz írt megjegyzéseik között.

Az egyes asseteket, komponenseket, a köztük lévő interakciókat és a közöttük felmerülő biztonsági határokat az alábbi adatfolyam diagram szemlélteti:

![Adatfolyam diagram](https://github.com/VancsodiMelinda/SzgbiztonsagHF/blob/master/Images/Adatfolyam%20diagram.png)

#### 2.3.2. Támadó modell kidolgozása
Az alkalmazáshoz kapcsolódó különféle veszélyforrások feltárásához a STRIDE keretrendszert használtuk. Ezen modell 6 kategóriába sorolja a potenciális veszélyforrásokat, ezzel egy alapot adva a biztonsági rések megtalálásához. Ehhez különféle lehetséges támadási szcenáriókat, ún. abuse case-eket írtunk fel.

**Megszemélyesítés** (spoofing) veszélye akkor állhat fenn, ha valaki felhasználónak vagy adminisztrátornak adja ki magát:
- Felhasználói megszemélyesítés esetén jogosulatlanul tölthet le fájlokat más nevében, kéretlen fájlokat tölthet fel, nem kívánt megjegyzéseket írhat, és láthatja a megszemélyesített felhasználó személyes adatait.
- Adminisztrátori megszemélyesítéssel hozzáférése lesz az adatbázisokhoz, az azokban lévő összes felhasználó személyes adataihoz, az adatbázisok adatait módosítani, törölni tudja.

**Hamisítás**sal (tampering) elsősorban a belső adatfolyamok, komponensek és adatbázisok esetén kell számolni. Ekkor a támadók célja lehet az egyes komponensek viselkedésének vagy az adatbázisok tartalmának megváltoztatása, illetve az egyes komponensek közötti kommunikáció manipulációja, mindezekkel kárt okozva a rendszer egészében.

**Tevékenység letagadása** (repudiation) állhat fenn, ha egy felhasználó kéretlen fájlt tölt fel vagy megjegyzést ír, hogy aztán azt később törölve tagadni tudja ezen cselekedetek elvégzését. Ez kiküszöbölhető a különféle tevékenységek valamilyen szintű naplózásával és nyomon követhetőségének implementálásával.

**Információ szivárgás** (information disclosure) akkor állhat fenn, ha egy bejelentkezett felhasználó hozzáférést kap titkos adatokhoz, például más felhasználó személyes adatait is látja, nem csak a felhasználónevét, vagy látja, hogy az egyes fájlokat kik töltötték le.

**Szolgáltatás-megtagadás** (denial of service) esetén a támadók valamilyen módon elérhetetlenné teszik a felhasználók számára az applikáció szolgáltatásainak igénybevételét, például a webszerver ellen indított támadással.

**Jogosultsági szint emelése** (elevation of privilege) során egy egyszerű felhasználó adminisztrátori jogosultsággal ruházza fel magát, így hozzáférést szerezve a rendszer komponenseihez és adatbázisaihoz.

### 2.4. Szükséges biztonsági funkcionalitások
A biztonsági követelmények felírásával és a lehetséges abuse case-ek feltárásával lehetőség nyílik az implementálni kívánt biztonsági funkcionalitások megállapításához.

Az applikáció használatához feltétel lesz egy autentikációs lépés, vagyis az egyes szolgáltatások csak regisztráció, illetve bejelentkezés után vehetők igénybe. A megvalósítandó alkalmazás webes természetéből adódóan ez egy jelszó alapú autentikáció lesz.

Az egyes felhasználók (egyszerű felhasználó és adminisztrátor) különféle szerepkörrel rendelkeznek, így egyes műveletek elvégzéséhez csak adminisztrátorok jogosultak (felhasználó és fájl törlése), illetve egy felhasználó csak saját maga által írt megjegyzést törölhet. Ezen műveletek elvégzése előtt tehát szükség van a jogosultsági szint ellenőrzésére szerep alapú autorizációs eljárás implementálásával.

Mivel mind az egyszerű felhasználók, mind az adminisztrátorok rendelkeznek bizonyos törlési, illetve módosítási jogokkal, ezen tevékenységeket naplózni kell az elszámoltathatóság biztosítása érdekében.

A felhasználók személyes adatait és a bejelentkezéshez szükséges jelszót védeni kell, így ezek tárolása és átvitele titkosított módon kell történjen.

## 3. Architektúra tervek
A követelmények meghatározása után a következő lépés az online áruház megtervezése. A tervek megfelelő vizualizálására komponensdiagramot és szekvenciadiagramot választottunk. Az komponens diagrammal a rendszer struktúráját, a szekvencia diagrammal pedig a viselkedését mutatjuk be.

### 3.1. A rendszer architektúrája

![Az online áruház komponens diagramja](https://github.com/VancsodiMelinda/SzgbiztonsagHF/blob/master/Images/Komponens.png)

A rendszer több komponensből áll, amiket a fenti ábra szemléltet. A rendszer összesen tizenegy interfészt nyújt a felhasználók számára:
* Felhasználói fiók létrehozása: Ezen az interfészen keresztül tudják a felhasználók regisztrálni magukat (új felhasználói fiók létrehozása).
* Bejelentkezés: A felhasználók és az adminisztrátorok ezen az interfészen keresztül tudnak bejelentkezni a rendszerbe.
* Felhasználói adat módosítása: A felhasználók ezen az interfészen keresztül tudják módosítani személyes adataikat és jelszavukat.
* Felhasználói adat lekérdezése: Az adminisztrátorok ezen az interfészen keresztül tudják lekérni egy-egy felhasználó adatait.
* Felhasználói fiók törlése: Az adminisztrátorok ezen az interfészen keresztül tudnak felhasználókat törölni a rendszerből.
* Fájl feltöltése: Ezen az interfészen keresztül tudnak a felhasználók fájlokat feltölteni a rendszerbe.
* Fájl letöltése: Ezen az interfészen keresztül tudnak a felhasználók fájlokat letölteni a rendszerből.
* Fájl keresése: Ez az interfész szolgál a fájlok keresésének lehetővé tételére.
* Fájl törlése: Az adminisztrátorok ezen az interfészen keresztül tudnak fájlt törölni.
* Megjegyzés írása: Ezen az interfészen keresztül tudnak a felhasználók megjegyzést írni a fájlokhoz.
* Megjegyzés törlése: Ezen az interfészen keresztül tudják a felhasználók saját megjegyzéseiket törölni, illetve az adminisztrátorok mások megjegyzéseit is.

A felhasználói és a személyes adatok a felhasználói adatbázisban tároljuk. Az adatok kezeléséhez egy különálló logikai komponenst fogunk megvalósítani. A fájlok kezelése és tárolása ugyanilyen séma szerint lesz megvalósítva. A fájlok kezeléséért felelős komponensnek szerepkörhöz kötötten kell döntenie az egyes tevékenységek engedélyezéséről vagy tiltásáról. ehhez ismernie kell, hogy a kérést indító felhasználó, vagy adminisztrátor-e, azaz ismernie kell a felhasználói szerepköröket.
Mindkét logikai egység naplózza a végrehajtott tevékenységeket.

![Biztonsági követelményekkel ellátott komponens diagram](https://github.com/VancsodiMelinda/SzgbiztonsagHF/blob/master/Images/KomponensUMLsec.png)

A rendszer komponens diagramján az UMLsec segítségével jeleníthetünk meg biztonsági követelményeket, ahogy a fenti ábrán látható.
A rendszer szempontjából kritikus fontosságú erőforrások a két adatbázis és a napló, ezért ezeket **<<critical>>** sztereotípiával láttuk el. A **Felhasználói adatbázis** és a **Fájl adatbázis** eseteben tagged value-kal jeleztük a kritikus fontosságú aspektusokat. Az adatbázisokat és naplókat felhasználó komponensek dependenciákon keresztül mutatják függésüket az erőforrásoktól. A dependenciákon szintén sztereotípiákkal jelezzük a felhasználás során biztosítandó biztonsági követelményeket. A felhasználók számára elérhető interfészeken tagged value-k mutatják, hogy az azt megvalósító komponenseknek a rendszer milyen aspektusait kell megvédeniük.

### 3.2. A rendszer viselkedése
Az átláthatóság kedvéért minden use-case-hez külön szekvencia diagramot készítettünk. A két szekvenciadiagram a felhasználói és az adminisztrátori tevékenység menetét szemlélteti. <br />
A felhasználói folyamatokat az alábbi szekvenciadiagram illusztrálja:

![Felhasználó szekvenciadiagram](https://github.com/VancsodiMelinda/SzgbiztonsagHF/blob/master/Images/3.2_felhasznalo_szekvencia.png)

A felhasználó bejelentkezési adatait megadva a felhasználói adatkezelő megvizsgálja azokat. Amennyiben már beregisztrált felhasználóhoz tartoznak, felhasználóként megtörténik a bejelentkezés. Ezek után a usernek lehetősége van fájlokat keresni (6: Fájlok keresése), megjegyzést írni hozzájuk (8: Megjegyzés írása egy fájlhoz), törölni korábbi megjegyzéseit (10: Megjegyzés törlése). Ezen kívül fájlokat tölthet fel (14: Fájl feltöltése) és le (13: Fájl letöltése). <br />
Az adminisztrátori folyamatokat ez a szekvenciadiagram szemlélteti:

![Adminisztrátor szekvencia diagram](https://github.com/VancsodiMelinda/SzgbiztonsagHF/blob/master/Images/3.2_admin_szekvencia.png)

Sikeres bejelentkezés után a Felhasználói-adatkezelő ellenőrzi, hogy a user szerepköre adminisztrátor-e. Amennyiben igen, lehetősége nyílik az adminisztrátori szerepkörhöz tartozó funkciók használatára (felhasználók módosítása, törlése; fájlok és megjegyzések törlése).

## 4. Tesztelési terv
### 4.1. Natív komponens
A natív komponenst C/C++ nyelven fogjuk elkészíteni a Visual Studio IDE segítségével és ennek több beépített komponensét is felhasználjuk majd.

A **C++ Core Guidelines** egy olyan szabályrendszer/best practice halmaz, amik telepítés nélkül megtalálhatóak a VS újabb verzióiban. Ezen szabályrendszernek próbálunk majd megfelelni, remélve, hogy ezáltal minőségibb kódot kapunk majd.

A Visual Studio rendelkezik egy beépített **Code Analyzer**-rel, amit a forráskód statikus elemzésére fogunk használni. Azonban mivel ez nem elsősorban egy security tool, tervezzük használni a **Flawfinder** nevű python alkalmazást, ami direkt security issue-k felfedezésére készült. A célunk az, hogy vagy minden, a tool-ok által jelentett issue-t kijavítsunk, vagy false pozitív találatok esetén meg tudjuk indokolni, hogy a mi esetünkben miért nem áll fenn a probléma.

Dinamikus analízisre a **valgrind**-ot szeretnénk használni, viszont mivel az nem támogatja a Windows platformot, valószínűleg csak Wine segítségével leszünk képesek tesztelni vele a natív komponenst. Elképzelhető viszont, hogy más, Windows-specifikus tool-okat is felhasználunk majd.

Fuzzolásra természetesen az **AFL**-t fogjuk használni, iteratívan: addig fogjuk újra fuzzolni az alkalmazást az általa talált hibák javítása után, amíg nem sikerül elérnünk azt, hogy értelmes időn belül ne találjon újabb hibát.

A funkcionális követelmények biztosítására **unit tesztek**et fogunk írni.

### 4.2. Szerver-kliens tesztelés
A tesztelés magába foglalja a funkcionális és biztonsági követelmények sikeres megvalósításának a validációját.

A tesztelési folyamat során a funkcionális működés ellenőrzésével kezdve, a szerver és kliens komponenst már előre elkészített input sorozatokkal teszteljük, hogy meggyőződjünk azok elvárt működésének a helyességéről.

A koncepció a következő:
- A kliens és szerver komponensek állapotainak modellezése.
A modellezéshez gráfokat használunk úgy, hogy az egyes csomópontok a komponensek lehetséges állapotait tükrözik (szervernél lehetséges állapot például a feldolgozás) és az élek a lehetséges inputok, melyek segítségével az egyik csomópontból a másikba jutunk. 
- Input sorozatokat készítünk úgy, hogy elérjük a teljes lefedettséget (vagyis minden élt és csomópontot érintünk). A minimális cél a független utak egy maximális halmazának a lefedettségének az elérése.
- Teljes lefedettség elérése esetén az eredményeket dokumentáljuk.

A biztonsági követelmények tesztelését a **Security Code Scan** statikus kódelemző segítségével tervezzük megoldani:
- Első lépés a kódelemző Visual Studio környezetbe történő implementálása.
- A kódelemzés eredménye alapján a lehetséges hibák javításának megkísérlése, dokumentálás.
Az ezen pontban felsorolt utasítások a kódelemző hibamentes állapotáig történő ismétlése.
- Dokumentáljuk a sikeres validáció tényét.


# Natív komponens		
 [Local test](Local-test)		

 [Remote test](Remote-test)		

 [Pooling tests](Pooling-tests)		

 [Sample rate](Sample-rate)		

# Implementáció és tesztelés	
 [Server side test](Server-side-test)		

 [Client side test](Client-side-test)
Kliens oldal drótváza: https://www.fluidui.com/editor/live/preview/cF9CVXNYU0VFazJOc2tVNDdnU0RuUkpXaW1zVndONjVhNQ==