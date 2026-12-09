# SQL – Lekérdezések adott sémákon

[Vissza a kérdésgyűjteményhez](README.md) · Gyakorlat: [8.](../lessons/lesson8.md), [9.](../lessons/lesson9.md), [SQL-munkafüzet](../lessons/sql-munkafuzet.md)

Az `X`, `Y` és `K` vizsgafeladattól függő érték. A táblanevek ismétlődnek, de a sémák különállók. Ahol a forrás nem rögzíti a holtverseny, a nulla találat vagy a `NULL` kezelését, mondd ki a megoldásod feltételezését.

## Szintaxis és értelmezés

1. Írd fel a `SELECT` fő részeit. Példán különítsd el a sorokat szűrő `WHERE` és a csoportokra vonatkozó `HAVING` szerepét. Hogyan változik az eredmény `NULL` esetén? Mutass `IS NULL` és `IS NOT NULL` feltételt.  
   **Forrás:** `ab_tetelek.txt` 20–21.; `20030507M.pdf` B/4.; `IMG_8353.JPG` 1.; `IMG_0320.JPG` 3.
2. Mutasd meg, mikor használható skalár összehasonlítás, `IN`, `EXISTS`, `ANY` vagy `ALL` egy al-lekérdezéssel. Milyen eltérést okozhat egy üres vagy `NULL`-t tartalmazó eredmény?  
   **Forrás:** `20030507M.pdf` B/1.; `20100521.jpg` 5.; `20110606A2.jpg`; `IMG_0182.JPG`, `IMG_0319.JPG` 3.; `IMG_0318.JPG` 2., 4.; `IMG_0320.JPG` 3.
3. Mutass `LIKE` mintát, illetve `CASE` kifejezést. **Kitekintés:** a régi lap reguláris mintát is kérdez; Oracle-ben ehhez a `REGEXP_LIKE` használatát nézd meg.  
   **Forrás:** `20101215A2.jpg` B/3.

## Csapatok és játékosok

`CSAPAT(kod, nev, pont)`, `JATEKOS(kod, nev, csapat, poszt, kor)`; a 2010-es változatban a `pont` helyett induláskor `letszam` szerepel, és van `fizetes` oszlop is.

1. Sorold fel az X poszton játszókat csapatnévvel, játékosnév szerint rendezve.
2. Add meg csapatonként az X poszton játszók számát (csapatkód és létszám). Keresd meg azokat a csapatokat, amelyekben háromnál kevesebb játékos fiatalabb az összes játékos átlagéletkoránál. Gondolj a nulla találatos csapatra is.
3. Listázd a csapatnevet és a csapat játékosainak átlagéletkorát, csökkenő átlag szerint. Számold meg csapatonként az összesített átlagnál idősebbeket. Keresd meg a legidősebb játékosokat.

**Forrás:** `20080104.jpg`, `minta20080104.doc` 4.; `20100114.jpg` 5.; `20071229.jpg` 4.; `20080125.jpg` 3. és a két Word-megoldás.

**Másik séma:** `VERSENYZO(vkod, nev, kor, csapat)`, `CSAPAT(id, nev, cim)`. Listázd a versenyző nevét a csapat nevével együtt, kor szerint. Számold ki a nem Holló csapatban játszók átlagéletkorát. Keresd meg, kik idősebbek **a saját csapatuk** átlagánál.  
**Forrás:** `20030507M.pdf` A/3.

## Dolgozók, projektek, üzemek

| Séma | Feladatok | Forrás |
| --- | --- | --- |
| `DOLGOZO(kod, nev, beosztas, fizetes, projekt)`, `PROJEKT(nev, varos)` | Számold meg az írnokok átlagánál többet keresőket. Listázd a dolgozó és projekt nevét dolgozónév szerint. Keresd az ötnél több dolgozót foglalkoztató projekteket; másik változatban csak az X beosztásúakat számold. | `20080107.jpg`, `minta20080107.doc` 4.; `20100122.jpg` |
| `DOLGOZO(kod, nev, beosztas, fizetes, uzem, fonok)`, `UZEM(kod, varos, nev)` | Add meg a beosztásonkénti bérösszeget és a legkevesebb dolgozót foglalkoztató várost. **Kitekintés:** listázd az X nevű dolgozó közvetlen és közvetett beosztottjait; a mélység ne legyen előre rögzítve. | `20080128.jpg` 3.; hierarchikus `SELECT`: `IMG_8354.JPG` 3.; `ab_tetelek.txt` 21. |
| `DOLGOZO(nev, kor, fiz, beoszt, fonok, osztaly)`, `OSZTALY(kod, nev, epulet)` | Listázd a 33 évnél idősebb dolgozókat osztálynévvel. Mely beosztásokban nagyobb az átlagfizetés 111111-nél? Mely osztályokon nincs `Bonyolito` beosztású dolgozó? | `20030507M.pdf` B/2. |

## Termék, rendelés és gyártó

| Séma | Feladatok | Forrás |
| --- | --- | --- |
| `RENDELES(kod, vevonev, termekkod, datum, darab)`, `TERMEK(kod, nev, egysegar, kategoria)` | Add meg a rendelt összdarabszámot termékkódonként. Keresd az átlagegységárnál drágább termékek nevét; külön keresd azokat a termékeket, amelyek átlagos rendelési darabszáma X alatti. | `20091230.jpg` 3.; `20091230M.doc`, `20091230M.jpg` |
| `TERMEK(kod, nev, gyarto, kategoria, egysegar, darab)`, `GYARTO(kod, nev, varos)` | Listázd az X városban gyártott termékek nevét és külön az átlagegységárnál drágább termékeket gyártónévvel. Keresd meg azokat a gyártókat, amelyek termékeinek átlagos darabszáma X alatti. | `20100521.jpg` 3. |

## Termék és alkatrész

`TERMEK(tkod, nev, ear, kategoria)`, `ALKATRESZ(akod, nev, ear)` és a [tervezési feladatban](er-modellezes.md#adatbázis-tervezési-feladatok) kialakított kapcsolótábla.

1. Hány különböző kategóriában van X-nél drágább termék? Mely kategóriákban van X-nél több termék?
2. Mely termékekbe épül be X nevű alkatrész?
3. Add meg termékenként a termék egységára és a beépített alkatrészek összköltsége közötti különbséget. Vedd figyelembe az alkatrész darabszámát.

**Forrás:** `IMG_0182.JPG` és `IMG_0319.JPG` 5.

## Panaszok

- `TERMEK(tkod, nev, ear, kategoria, darabszam, gyarto)`, `PANASZ(pkod, termek, datum, vevo, szint)`: listázd a panaszokat terméknévvel, számold meg a panaszokat gyártónként, majd keresd meg, mely kategóriában a legkisebb a panaszok száma.  
  **Forrás:** `IMG_6997.jpg` 5.; `IMG_8353.JPG` 5.
- `TERMEK(tkod, nev, reszleg, kategoria)`, `PANASZ(id, datum, termek, ugyfel, leiras)`: listázd az elmúlt hét nap panaszainak ügyfeleit, majd ügyfelenként a panaszok számát. Mely termékekre nem érkezett panasz? Mely kategóriában van a legkevesebb panasz?  
  **Forrás:** `IMG_0320.JPG` 5.

## Zeneszámok, rendezvények és konferenciák

| Séma | Feladatok | Forrás |
| --- | --- | --- |
| `ZENESZAM(skod, cim, kategoria, ar, szerzo)`, `SZERZOK(kod, nev, kategoria, orszag)` | Listázd az X országbeli szerzők dalcímeit. Számold meg az átlagárnál drágább számokat. Mely szerzők írtak tíznél több X kategóriájú dalt? Ki szerezte a legtöbb dalt? | `IMG_6998.jpg` 5. |
| `RENDEZVENY(rkod, cim, jegyar, datum, terem, rendezo, letszam)`, `RENDEZO(rkod, nev, beosztas)` | Listázd a következő öt nap rendezvényeinek címét csökkenő jegyár szerint. Add meg a rendezők nevét és rendezvényeik számát. Keresd meg a legdrágább rendezvény rendezőjét. | `IMG_0318.JPG` 5. |
| `KONFERENCIA(kkod, varos, ev, cim, ar)`, `RESZTVEVO(rkod, nev, orszag, konferencia)` | Hány különböző név szerepel a résztvevőknél? Mely országokból jöttek az X című konferenciára? Add meg a résztvevő nevét és összes részvételi díját; ehhez mondd ki, mi azonosítja ugyanazt a személyt több konferencián. Keresd meg a legkevesebb résztvevős konferencia címét. | `IMG_8354.JPG` 5b–e. |
