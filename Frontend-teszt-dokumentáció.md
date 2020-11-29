# Kijelentkezett állapotban

**Regisztráció tesztelése:** 
A kezdő oldalon a Don't have an account? Sign Up gombra kattintva meg kell jelennie a regisztrációs felületnek, ahol az email cím és jelszó megadásával tudunk regisztrálni. Sikeres regisztráció után visszakerülünk a kezdő oldalra.

**Bejelentkezés tesztelése:** 
Már regisztrált felhasználónk email címének és jelszavának megadásával a log in gombra kattinva bejelentkezünk. Belépés után az animációk oldalának kell megjelnnie. Bejelentkezés nélkül csak a regisztrációs oldalt tudjuk még elérni, ha a többi oldalt próbáljuk akkor hiba üzenetet kapunk vissza.

**Upload tesztelése:**
Belépés után a menüsoron a fájl kiválasztása gombra kattintva megjelenik a fájl kereső, ahol kitudjuk választania gépünkről a feltölteni kivánt animációt. A kiválasztott animációt a menüsoron az upload gombra kattintva feltöltjük. Feltöltés után az animációnak megkell jelennie az animációk listájában.

**Download tesztelése:**
Kiválasztott animáció Download gombjára kattintva az animáció fájlja megjelenik a lokális gépünkön.

**Log out tesztelése:** A log out gombra kattintva kijelentkezünk, a kezdő oldalnak kell megjelennie(log in) és többé már nem érjük el a store oldalait.

**Kommentelés tesztelése:** Egy animációnál a View gombra kattintva megjelenik az animáció oldala,a hol látszódnak a felhasználók eddigi kommentjei és a komment mező kitöltése után a saját kommentünk megjelenik a komemntek listájában.

## **Admin funkciók tesztelése:**

### Felhaszánló jogának állítása: 
Admin felhasználóként a menüsoron megjelenik még egy gomb a Users. Erre a gombra kattintva betöltödik a felhasználók listájának oldala, ahol a kiválasztott felhasználó sorában a change role oszlopban tudjuk megváltoztatni a felhasználó szerepkörét.

### Komment törlése: 
Admin felhasználóként az animációk komment oldalán megjelenik egy delete gomb az egyes kommentek mellett, a gombra kattintva az adott komment törlödik. 

### Animáció törlése: 
Admin felhasználóként az animációk oldalán midnen animációhoz megjelenik egy delete gomb, a gombra kattintva az adott animáció törlödik a listából. 


