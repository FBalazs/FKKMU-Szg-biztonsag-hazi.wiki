# Kijelentkezett állapotban
| Művelet  | Elvárt eredmény | Kapott eredmény | Megjegyzés |
| ------------- | ------------- | ------------- | ------------- |
| Regisztráció helytelen jelszóval (nem felel meg a követelményeknek)  | 400 Bad request   | 400 Bad request   | "The password should be at least 6 long and contain capital letters, a number and a special character." hibaüzenet |
| Regisztráció helyes jelszóval  | 200 Ok   | 200 Ok   | Sikeresen regisztráltunk |
| Belépés helytelen adatokkal  | 400 Bad request  | 400 Bad request  | "Username or password is incorrect" vagy "Username or password is empty" hibaüzenet |
| Belépés helyes adatokkal  | 200 Ok   | 200 Ok   | Megkapjuk a token-t |
| Minden animáció lekérése  | 401 Unauthorized  | 401 Unauthorized  | - |
| Animáció letöltése  | 401 Unauthorized  | 401 Unauthorized  | - |
| Animáció feltöltése  | 401 Unauthorized  | 401 Unauthorized  | - |
| Animáció törlése  | 401 Unauthorized  | 401 Unauthorized  | - |
| Minden komment lekérése  | 401 Unauthorized  | 401 Unauthorized  | - |
| Komment feltöltése  | 401 Unauthorized  | 401 Unauthorized  | - |
| Komment törlése  | 401 Unauthorized  | 401 Unauthorized  | - |
| Felhasználók lekérése  | 401 Unauthorized  | 401 Unauthorized  | - |
| Felhasználó lekérése  | 401 Unauthorized  | 401 Unauthorized  | - |
| Felhasználó jogosultság módosítás  | 401 Unauthorized  | 401 Unauthorized  | - |
| Felhasználó jelszó módosítás  | 401 Unauthorized  | 401 Unauthorized  | - |

# Vásárlóként bejelentkezve
| Művelet  | Elvárt eredmény | Kapott eredmény | Megjegyzés |
| ------------- | ------------- | ------------- | ------------- |
| Minden animáció lekérése  | 200 Ok   | 200 Ok   | .webp fájlok elérési útvonalát megkapjuk |
| Animáció letöltése  | 200 Ok   | 200 Ok   | Animációt megkapjuk |
| Animáció feltöltése  | 200 Ok   | 200 Ok   | Animáció feltöltődött |
| Animáció törlése  | 403 Forbidden  | 403 Forbidden  | - |
| Minden komment lekérése  | 200 Ok   | 200 Ok   | Az adott animációhoz tartozó minden kommentet megkapunk |
| Komment feltöltése  | 200 Ok   | 200 Ok   | Komment feltöltődött |
| Komment törlése  | 403 Forbidden  | 403 Forbidden  | - |
| Felhasználók lekérése  | 403 Forbidden  | 403 Forbidden  | - |
| Felhasználó lekérése  | 403 Forbidden  | 403 Forbidden  | - |
| Felhasználó jogosultság módosítás  | 403 Forbidden  | 403 Forbidden  | - |
| Felhasználó jelszó módosítás  | 204 No Content   | 204 No Content   | Jelszó módosítása megtörtént |

# Adminisztrátorként bejelentkezve
| Művelet  | Elvárt eredmény | Kapott eredmény | Megjegyzés |
| ------------- | ------------- | ------------- | ------------- |
| Minden animáció lekérése  | 200 Ok   | 200 Ok   | .webp fájlok elérési útvonalát megkapjuk |
| Animáció letöltése  | 200 Ok   | 200 Ok   | Animációt megkapjuk |
| Animáció feltöltése  | 200 Ok   | 200 Ok   | Animáció feltöltődött |
| Animáció törlése  | 200 Ok   | 200 Ok   | Animáció törlése került |
| Minden komment lekérése  | 200 Ok   | 200 Ok   | Az adott animációhoz tartozó minden kommentet megkapunk |
| Komment feltöltése  | 200 Ok   | 200 Ok   | Komment feltöltődött |
| Komment törlése  | 200 Ok   | 200 Ok   | Komment törlése került |
| Felhasználók lekérése  | 200 Ok   | 200 Ok   | Az összes felhasználót megkapjuk |
| Felhasználó lekérése  | 200 Ok   | 200 Ok   | A felhasználót megkapjuk |
| Felhasználó jogosultság módosítás  | 204 No Content   | 204 No Content   | Jogosultság módosítása megtörtént |
| Felhasználó jelszó módosítás  | 204 No Content   | 204 No Content   | Jelszó módosítása megtörtént |