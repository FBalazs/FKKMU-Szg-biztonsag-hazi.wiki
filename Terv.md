# Követelmények

## Funkcionális követelmények

![](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra1.png)

**1. ábra:** Use-case diagram

* A webshopot kétféle ember használhatja: egyszerű felhasználók (vásárlók és feltöltők) és adminisztrátorok. Az adminisztrátorok szélesebb körű jogosultságokkal rendelkező felhasználók, akik az oldalt tudják üzemeltetni.
* A felhasználók tudnak regisztrálni.
* A felhasználók be tudnak lépni a rendszerbe és belépés után különböző műveleteket tudnak végezni:
  * Tudnak animációt feltölteni.
  * Tudnak animációt letölteni.
  * Tudnak keresni az animációk között.
  * Megjegyzést tudnak hozzáfűzni az animációkhoz.
* Egy felhasználó úgy tud adminisztrátorrá válni, ha az alkalmazás üzemeltetője megadja neki ezt a jogosultságot. (Regisztrációkor az adminisztrátor még felhasználó.)
* Az adminisztrátorok belépés után a felhasználók által végezhető műveleteken kívül képessek a következő műveletek végrehajtására:
  * Bármely animáció törlése.
  * Bármely megjegyzés törlése.

## Biztonsági követelmények és célok

Az online áruházat a vásárlók és az adminisztrátorok fogják használni, ezért velük kerülhet interakcióba a rendszer. Mivel a tőlük érkező kéréseket, a viselkedésüket nem tudjuk kontrollálni ezért a velük történő interakció bizalmi kérdéseket vett fel. Az 2. ábrán ezt piros szaggatott vonallal jeleztük. A rendszer működtetéséhez szükségünk lesz a webáruház felhasználóinak (adminok és a vásárlók) adatainak tárolására és a le és feltölthető animációk adataira. A tárolt adatok között a következők lesznek a kapcsolatok: a vásárlókat össze kell tudnunk kötni az animációkkal.

A webes áruház, mint szoftver, biztonsági követelményeit a következő kategóriákba sorolhatjuk:
* Bizalmasság:
  * A vásárlók személyes adatait csak ők maguk és az adminisztrátorok ismerhetik. Az adminisztrátoroknak azért kell biztosítani ezeket az információkat, mert például hivatalos dokumentumok összeállításához szükségük lehet rájuk.
  * A vásárlók csak az általuk kiválasztott animációkat tudják letölteni.
  * A vásárlók csak a saját nevükben tudjanak kommentelni.
  * Az adminisztrátorok minden vásárló adatát és kommentjét megismerhetik, hiszen szükségük lehet az adatokra hivatalos dokumentum elkészítéséhez és szükséges lehet egyes animációk vagy kommentek törlése is.
* Integritás:

![A webáruház és környezete](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra2.png)

**2. ábra:** A webáruház és környezete

  * A vásárlók csak a saját személyes adataikat módosíthatják.
  * A vásárlók le és feltölthetnek animációkat és kommentelhetnek a animációk alá.
  * Csak az adminisztrátorok jogosultak animációkat és kommenteket törölni.
* Elérhetőség:
  * A vásárlók bejelentkezés után bármikor le vagy feltölthetnek animációkat és kommentelhetnek a animációk alá.
  * Az adminisztrátorok bármikor törölhetnek kéretlen animációkat vagy kommenteket.
* Autentikáció:
  * A vásárlók csak belépés után tölthetnek fel vagy le fájlokat vagy kommentelhetnek az animációkhoz.
  * A felhasználóknak regisztrálniuk kell egy saját fiókot.
  * Az adminok belépés után tudnak animációkat és kommenteket törölni.
* Autorizáció:
  * A animációk és kommentek törlése szerepkörhöz kötött.
* Auditálás:
  * A felhasználók tevékenységét naplózni kell.

A követelmények ismeretében meghatározhatjuk a megvalósítandó biztonsági célokat. Ilyen cél például a biztonságos adattárolás, a naplózás, a szerepkör alapú hozzáférés-védelem, valamint a felhasználói fiókok menedzsmentje.

![A vásárlókhoz köthető use case-k](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra3.png)

**3. ábra:** A vásárlókhoz köthető use case-k

# Threat assessment

## Assetek megállapítása

A rendszer asseteinek meghatározásához egyesével, iteratívan elemezni kell az egyes use case-eket. A Threat, Risk, Vulnerability analízis során három különböző típusú assetet lehet megkülönböztetni:

* fizikai asset
* emberi asset
* logikai asset

A webes áruház felhasználói négyfajta különböző use case-ben jelennek meg: animáció feltöltés, animáció vásárlás (letöltés), animációk közti keresés és animációhoz megjegyzés létrehozása. A biztonsági követelmények kielégítéshez továbbá felmerül még két use case a felhasználóknál, ezek a: regisztráció és a bejelentkezés. A felhasználókkal kapcsolatos use case-ek a 3. ábrán vannak összefoglalva. Az ábra továbbá megjeleníti az egyes use case-ek közötti kapcsolatokat is: az animáció feltöltés, letöltés, keresés és megjegyzés hozzáfűzés tevékenységek elvégzése előtt a felhasználónak be kell jelentkeznie.

A use case-ek elemzése alapján meg lehet állapítani a megvalósításukhoz szükséges asseteket. A rendszer üzemeltetéséhez először szükség van fizikai assetekre. A szoftver futtatásához és az adatbázis tárolásához szükség van fizikai szerverekre (a szerverek száma a felhasználók számától függ). Továbbá szükség van távoli elérést biztosító hálózati eszközökre is. A use case-ek alapján egyfajta felhasználót lehet megkülönböztetni: a Vásárlót.

![A rendszer adatfolyam ábrája a vásárlói interakció elemzés után](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra4.png)

**4. ábra:** A rendszer adatfolyam ábrája a vásárlói interakció elemzés után

A logikai assetek meghatározásához számba kell venni a megvalósításukhoz szükséges adatfolyamot. A távoli elérés megvalósításához, a rendszer felületét böngészőben fogjuk megjeleníteni a felhasználók számára. A rendszer használata során számos művelet bejelentkezéshez kötött, a bejelentkezési funkcionalitást megvalósítását a webszerverre bízzuk. A webszervernek el kell érnie a felhasználói adatokat és kezelnie kell a vásárlók animációkat érintő kéréseiket. Ezen funkciók végrehajtásához két assetre van szükség: tárolni kell a felhasználók adatai, és az általuk megvett, feltöltött animációkat és a megjegyzéseket egy adatbázisban, továbbá szükség van egy animáció és felhasználókat kezelő komponensre. A webes áruház továbbá képes az egyes animációknál egy előnézet megjelenítéséhez. Az előnézet generálásához szükség van egy animációkat feldolgozó komponensre is. Az asseteket összefoglaló adatfolyam diagram a 4. ábrán látható.

Az adminisztrátorok rendelkeznek a felhasználók előbb említett use case-el, továbbá két másik use case tartozik hozzájuk: az egyes animációkhoz tartozó megjegyzéseket és animációkat törölni tudják. A biztonsági követelmények alapján az alap adminisztrátori funkciókat ki kell egészíteni: az adminisztrátoroknak tudniuk kell normál felhasználóból adminisztrátori szintre emelni és minden tevékenységüket megelőz a bejelentkezés. Az adminisztrátorhoz tartozó use case-ek a 5. ábrán vannak összefoglalva.

![Adminisztrátorhoz köthető use-case-ek](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra5.png)

**5. ábra:** Adminisztrátorhoz köthető use-case-ek

Az adminisztrátori use case-ek vizsgálata után az adatfolyam diagramot új assetekkel lehet kiegészíteni. Új emberi assetet kell felvenni a diagramra az adminisztrátor személyében. Továbbá új elem a megjegyzések és animációk törlése, felhasználó adminisztrátorrá tétele, ezekkel ki kell egészíteni a diagramot. A kiegészített diagram a 6. ábrán látható. Mivel nincsen további elemzendő use case, ez lesz a végső adatfolyam diagram.

![A rendszer adatfolyam ábrája az adminisztrátori interakció elemzés után](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra6.png)

**6. ábra:** A rendszer adatfolyam ábrája az adminisztrátori interakció elemzés után

## Támadó modell kidolgozása

Miután meghatároztuk a rendszer egyes asseteit, azután a támadó modell kidolgozásához számba kell venni az egyes assetek gyengeségeit és az azokat kihasználó veszélyeket. A STRIDE keretrendszer szerint a webes áruházat fenyegető veszélyeket az alábbi kategóriákba lehet sorolni:
* Megszemélyesítés
* Hamisítás
* Tevékenységek letagadása
* Információ szivárgás
* Szolgáltatás-megtagadás
* Jogosultsági szint emelés

Megszemélyesítéssel kapcsolatos veszélyforrás lehet bármelyik külső szereplő, akivel kapcsolatba lépünk. Lehetséges, hogy az egyes vásárlók adminisztrátornak adhatják ki magukat és adminisztrátorként próbálnak műveletet véghez vinni. Néhány példa erre:
* A vásárló megpróbálhat az egyes animációkhoz tartozó megjegyzéseket eltávolítani, pedig erre csak az adminisztrátornak lenne jogosultsága.
* A vásárló megpróbálhatja az egyes animációkat eltávolítani, pedig erre csak az adminisztrátornak lenne jogosultsága.

Hamisítással kapcsolatos veszélyekre kell felkészülni a belső folyamatok, adatfolyamok és adatbázis megvalósítása során. Amennyiben a támadók hozzáférnek a belső komponensek közötti adatfolyamhoz, megpróbálhatják megváltoztatni az egyes komponensek közötti üzeneteket. Ezen kívül  az implementációs gyengeségeket kihasználva megpróbálhatják megváltoztatni az egyes komponensek viselkedését.

Továbbá az adatbázis kompromittálása során megváltoztathatják az adatbázis tartalmát, például: megváltoztathatják az egyes felhasználók szerepköreit vagy az egyes animációkat megvásárolt állapotba állíthatják egy adott felhasználónál.

A felhasználók tevékenységeit a nyomonkövetőség miatt naplózuk és azokat az adatbázisba mentjük. A tevékenység letagadás szempontjából veszélyforrás lehet bármelyik külső felhasználó és az adatbázisban naplózott adatok. A külső felhasználók megpróbálhatnak módosítani az adatbázis napló tábláján SQL injection segítségével. Továbbá az adatbázis kompromittálása során megváltoztathatják az adatbázis napló tartalmát.

Az információ szivárgással kapcsolatos veszélyforrás lehet bármelyik külső szereplő, az adatfolyamok és az adattárak. A külső szereplők egy új megjegyzés hozzáadása során megpróbálhatják az adatbázis információt kinyerni SQL injection segítségével. SQL injection ellen a megjegyzések ellenőrzésével lehet védekezni. Ha a támadók hozzáférnek a komponensek közötti adatfolyamhoz, akkor megpróbálhatják lehallgatni az egyes kéréseket. Az adatbázis kompromittálása esetén, pedig a támadók hozzá férhetnek az összes tárolt adathoz.

A szolgáltatás-megtagadás a külső szereplők és a webszerver között lehetséges. A támadók egyidejű sok lekérdezéssel, vagy animáció feltöltéssel megpróbálhatják túlterhelni a rendszert.

A jogosultsági szint emeléssel kapcsolatos veszélyforrás lehet bármelyik külső szereplő. A külső szereplő adminisztrátort megszemélyesítve megpróbálhatja megemelni további vásárlók jogosultsági szintjét adminisztrátora.

# Szükséges biztonsági funkcionalitások

A webáruház használatához szükséges a felhasználók autentikációját megvalósítani. Ezt weboldal révén jelszó alapú azonosítással fog megtörténni.

A felhasználók kétféle szerepkörbe tartozhatnak: Vásárlók és Adminisztrátorok. A különböző szerepekhez eltérő végrehajtható tevékenységek is tartoznak, ezért szükséges a végrehajtásuk előtt a felhasználó jogosultságát ellenőrizni. Az ellenőrzéshez szükséges egy autorizációs mechanizmus implementálása.

A felhasználók által végrehajtott tevékenységeket minden esetben szükséges naplózni, hogy biztosítva legyen a letagadhatatlanság.

A bejelentkezéshez használt jelszavakat a rendszernek titkosított (hash + salt) formában szükséges tárolni. A felhasználói jelszavaknak pedig az alábbi feltételeket kell teljesítenie:
* legalább 8 karakter hosszú
* legalább 1 kis és nagy betűt kell tartalmaznia
* legalább 1 számot szükséges tartalmaznia
* legalább évente szükséges a jelszót cserélni

# Architektúra tervek

![](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra7.png)

**7. ábra**

## A rendszer struktúrája

![](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra8.png)

**8. ábra**

## A rendszer viselkedése

![Regisztráció](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra9.png)

**9. ábra:** Regisztráció

![Bejelentkezés](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra10.png)

**10. ábra:** Bejelentkezés

![Feltöltés](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra11.png)

**11. ábra:** Feltöltés

![Letöltés](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra12.png)

**12. ábra:** Letöltés

![Keresés](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra13.png)

**13. ábra:** Keresés

![Kommentelés](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra14.png)

**14. ábra:** Kommentelés

![Fájl törlése](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra15.png)

**15. ábra:** Fájl törlése

![Komment törlése](https://github.com/FBalazs/FKKMU-Szg-biztonsag-hazi/blob/master/wiki/abrak/abra16.png)

**16. ábra:** Komment törlése

# Tesztelési terv (követelmények ellenőrzése)

## Frontend

A webáruház grafikus felületének tesztelésekor a webalkalmazások és a funkcionalítások használhatóságát fogjuk tesztelni. A cél az általános funkciók letesztelése, hogy a megjelenítendő felület hibátlan és egységes legyen a következő frissítésekkor is. A frontend tesztelését mi kézzel különböző szenáriók végrehajtásával szeretnénk megoldani. Ezek a szenáriók a következők:

**Regisztráció tesztelése:** Regisztrációkor arra kell figyelni, hogy minden kötelező mező ki legyen töltve a megfelelő értékekkel, pl: Név megadásakor ne lehessen számokat megadni. A regisztráció leadása után le kell ellenőrizni, hogy a felhasználó és az adatai bekerültek-e az adatbázisba, ezt egy sql lekérdezéssel tudjuk megtenni.

**Bejelentkezés tesztelése:** A regisztrált felhasználó a felhasználó nevét és jelszavát megadva be tud jelentkezni az oldalra és bejelentkezés után látja az áruház szolgáltatásait.

**Animáció feltöltésének tesztelése:** A feltöltés gombra kattintva a felhasználónak tudnia kell egy animációt kiválasztania saját gépéről és azt feltöltenie az áruházba. Ezt akkor sikerült, ha megjelenik az áruházban a feltöltésre kiválasztott animáció.

**Animáció letöltésének tesztelése:** A felhasználó által kiválasztott animációk a letöltés gombra kattintva automatikusan letöltésre kerülnek a felhasználó gépére. A teszt akkor sikeres, ha a felhasználó gépén megtalálhatóak a letöltésre kiválasztott képek.

**Kommentelés tesztelése:** A felhasználó az animációkhoz kommenteket tud írni, ez akkor sikerült, ha az animáció alatt megjelenik a felhasználó által írt komment a saját nevével együtt.

**Animáció/komment törlésének tesztelése:** A felhasználóknak két csoportja lesz az egyik a vásárló, a másik az adminisztrátor. Törölni csak az adminisztrátor jogosultsággal rendelkező felhasználók fognak tudni. Ezt úgy ellenőrizzük, hogy bejelentkezünk egyszer sima vásárlóként és egyszer adminisztrátorként és megnézzük tudunk-e törölni kommentet és animációt, ha csak adminisztrátorként tudtunk, akkor sikeres volt a teszt.

## REST api

A webáruház request-eket küld a backend felé a REST API-n keresztül. Ezen kérések helyességét, biztonságosságát a Postman nevű alkalmazás segítségével fogjuk ellenőrizni. A request-response csak json formátumú lehet, más nem engedélyezett.

Először az API minden implementált request-jét meghívjuk a szükséges paraméterekkel a kódnak megfelelően. Ellenőrizzük, hogy minden kérésre az elvárt response-t kapjuk és a válasz szigorúan csak a kért információt tartalmazza, nem többet nem kevesebbet.

Ezt a folyamatot megismételjük helytelen paraméterekkel is, ekkor a megfelelő hibaüzenetet tartalmazó response-t (pl. Bad Request) kell kapni minden esetben. Elvárjuk, hogy a webáruháznak választ kell kapnia minden sikeres és sikertelen kérés esetén is.

## Backend

A webáruház szerveroldali komponenseit a CAFF-t feldolgozó natív komponensen kívül .NET Core segítségével tervezzük megvalósítani. A biztonsági követelményeknek való megfelelés és a gyakori biztonsági rések és kódolási hibák elkerülése végett az alkalmazás teszteléséhez a Security Code Scan eszközt tervezzük használni. A Security Code Scan egy statikus kód analízis eszköz, aminek a segítségével fordítás időben észlelni lehet a gyakori biztonsági és kódolási hibákat. A Security Code Scan eszközt a Visual Studio fejlesztőkörnyezetben bővítményként telepíthető.

A webáruház egyik legnagyobb veszély forrása a külső szereplők. Az animációkhoz történő megjegyzés hozzáadása, pedig egy biztonsági rést kínál a felhasználóknak SQL injection támadás végrehajtására. A támadás elkerülése érdekében célszerű a bevitt adatokat ellenőrizni. Ezen kívül az SQL injection támadások elkerülése szempontjából fontos, hogy a backenden hogyan voltak megvalósítva az adatbázis lekérdezések. Szerencsére paraméterezett lekérdezésekkel könnyen elkerülhetők az SQL injection támadások, de a kódban akadhatnak másképpen megfogalmazott lekérdezések is. A rosszul megfogalmazott lekérdezések felderítésére a Security Code Scan kód analízis eszközt tervezzük használni.

A biztonsági követelmények szerint továbbá naplózni kell a felhasználói tevékenységeket a nyomon követhetőség céljából. A naplózás és annak az adatbázisba való elmentés a backend feladata. Naplózni kell a felhasználók műveleteit, mint az animáció feltöltése, azok között történő keresést, a megjegyzések hozzáadást és az adminisztrátor által történő megjegyzések és animációk törlését, valamint a felhasználók adminisztrátori szerepkörbe való emelését.

## Natív komponens (CAFF parser)

### Fuzzolás

A natív komponens CAFF fájlokat fogad bemenetként, melyek könnyen lehetnek invalid formátumúak. A natív komponenst így szükséges tesztelni ilyen rossz formátumú, vagy rosszindulatú CAFF fájlok ellen. Ehhez az afl nevű fuzzing eszközt fogjuk használni.

### Memóriakezelés

A memóriakezelési hibák felderítésére a valgrind eszközt fogjuk használni, a fuzzolásből szerzett hibásan kezelt bemenetekkel paraméterezve.