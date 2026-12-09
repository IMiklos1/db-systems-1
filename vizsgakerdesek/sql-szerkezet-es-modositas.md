# SQL – Táblaszerkezet, adatmódosítás és nézetek

[Vissza a kérdésgyűjteményhez](README.md) · Gyakorlat: [5.](../lessons/lesson5.md), [7.](../lessons/lesson7.md), [8.](../lessons/lesson8.md), [10.](../lessons/lesson10.md)

Az alábbi sorok önálló séma-változatok: az azonos nevű táblák oszlopai nem minden feladatban egyeznek. Oracle SQL-t használj. Módosítás vagy törlés előtt ellenőrizd lekérdezéssel az érintett sorokat.

## Szerkezet és integritás

1. Mutasd be a reláció, a sor és az oszlop fogalmát, majd példán az elsődleges és idegen kulcsot, az egyediséget, a kötelező mezőt és az értékellenőrzést. Írj olyan `CREATE TABLE` utasítást, amely ezeket használja, és adj példát egy elutasítandó beszúrásra.  
   **Forrás:** `20100114.jpg` 1.; `20101215A1.jpg` 4.; `20110606A1.jpg` 4.; `IMG_6998.jpg` 1.; `IMG_6997.jpg` 1.; `IMG_8353.JPG` 1.; `IMG_8354.JPG` 1.; `ab_tetelek.txt` 11–12.
2. Mutasd be az `INSERT`, `UPDATE` és `DELETE` használatát egy-egy célzott példán. Az `INSERT`-nél térj ki a lekérdezésből való betöltésre is.  
   **Forrás:** `20101215A1.jpg` 8.; `IMG_0182.JPG` és `IMG_0319.JPG` 2.; `ab_tetelek.txt` 16–18.

| Sémaváltozat | Feladatok | Forrás |
| --- | --- | --- |
| `CSAPAT(kod, nev, pont)`, `JATEKOS(kod, nev, csapat, poszt, kor)` | Hozd létre a `JATEKOS` táblát; másold az X-nél fiatalabbak rekordjait a meglévő, azonos oszlopú `RJATEKOS` táblába. Külön változat: add a `VAROS` oszlopot a csapathoz, és töröld az X nevű csapat játékosait. | `20071229.jpg` 4.; `20080125.jpg` 3.; `20080125M.doc`, `20080128M.doc`; `20080104.jpg`, `minta20080104.doc` 4. |
| `CSAPAT(kod, nev, letszam)`, `JATEKOS(kod, nev, csapat, poszt, kor, fizetes)` | Adj hozzá pontszámoszlopot a csapathoz. Emeld a K nevű csapat játékosainak fizetését 20%-kal. | `20100114.jpg` 5. |
| `VERSENYZO(vkod, nev, kor, csapat)`, `CSAPAT(id, nev, cim)` | Hozd létre a `VERSENYZO` táblát életkor-ellenőrzéssel. Állítsd a 3-as versenyző csapatát 8-asra; külön utasítással töröld a Holló csapat versenyzőit. | `20030507M.pdf` A/3. |
| `DOLGOZO(nev, kor, fiz, beoszt, fonok, osztaly)`, `OSZTALY(kod, nev, epulet)` | Hozd létre a dolgozótáblát fizetésre vonatkozó `CHECK`-kel, önhivatkozással és az osztályra mutató kulccsal. Vedd fel a `(2, Informatika, B/1)` osztályt; emeld az AA beosztásúak fizetését 5%-kal. | `20030507M.pdf` B/2. |
| `DOLGOZO(kod, nev, beosztas, fizetes, projekt)`, `PROJEKT(nev, varos)` | Adj létszámoszlopot a projekttáblához. A nevükben `KO`-t tartalmazók beosztását módosítsd `IRNOK`-ra. Hogyan kaphat új sor automatikusan növekvő dolgozókódot? A másik vizsgalapon hozd létre a dolgozótáblát és módosítsd az X városban dolgozók bérét; a fotón a százalék lemaradt, ezért használj választott paramétert. | `20080107.jpg`, `minta20080107.doc` 4.; `20100122.jpg` |
| `DOLGOZO(kod, nev, beosztas, fizetes, uzem, fonok)`, `UZEM(kod, varos, nev)` | Adj lakhelyoszlopot a dolgozótáblához; az X-nél kevesebbet keresőket helyezd át Y beosztásba. | `20080128.jpg` 3. |
| `TERMEK(kod, nev, gyarto, kategoria, egysegar, darab)`, `GYARTO(kod, nev, varos)` | Adj országoszlopot a gyártóhoz; töröld az X nevű gyártó termékeit. | `20100521.jpg` 3. |
| `RENDELES(kod, vevonev, termekkod, datum, darab)`, `TERMEK(kod, nev, egysegar, kategoria)` | Hozd létre a rendeléstáblát a termékkódra vonatkozó idegen kulccsal. | `20091230.jpg` 3.; `20091230M.jpg`, `20091230M.doc` |
| `TERMEK(tkod, nev, ear, kategoria, darabszam, gyarto)`, `PANASZ(pkod, termek, datum, vevo, szint)` | Hozd létre a panaszügyek tábláját. Csökkentsd 10%-kal azoknak a termékeknek az egységárát, amelyekre legalább öt panasz érkezett. Másik változat: `PANASZ(id, datum, termek, ugyfel, leiras)` táblához adj numerikus fontosságoszlopot. | `IMG_8353.JPG` 5.; `IMG_6997.jpg` 5.; `IMG_0320.JPG` 5. |
| `ZENESZAM(skod, cim, kategoria, ar, szerzo)`, `SZERZOK(kod, nev, kategoria, orszag)` | Csökkentsd az X kategóriájú zeneszámok árát 10%-kal. | `IMG_6998.jpg` 5. |
| `RENDEZVENY(rkod, cim, jegyar, datum, terem, rendezo, letszam)`, `RENDEZO(rkod, nev, beosztas)` | Hozd létre a rendezvénytáblát. Írj törlést az X dátum óta inaktív rendezőkre; magyarázd el, mi történik, ha régi rendezvények még hivatkoznak rájuk. | `IMG_0318.JPG` 5. |
| `KONFERENCIA(kkod, varos, ev, cim, ar)`, `RESZTVEVO(rkod, nev, orszag, konferencia)` | Adj országoszlopot a résztvevőtáblához. A nyomtatott séma már felsorolja ezt az oszlopot; a bővítést olyan kiinduló változatra írd, amelyből még hiányzik. | `IMG_8354.JPG` 5a. |

## Nézetek és jogosultságok

1. Hogyan hozol létre és törölsz egy nézetet? Hasonlíts össze egy egyszerű, szűrt és egy csoportosító nézetet: mikor lehet a nézeten keresztül módosítani az alaptáblát?  
   **Forrás:** `IMG_6998.jpg` 3.; `IMG_8353.JPG` 3.; `IMG_8354.JPG` 3.; `IMG_0182.JPG`, `IMG_0319.JPG` 3.; `20101215A2.jpg` B/1.
2. Hasonlítsd össze az alaptáblát, a nézetet és a tárolt eredményű **materializált nézetet** (a régi lapon `SNAPSHOT`). Melyik tárol sorokat és melyik csak lekérdezés-definíciót? Mikor lehet elavult egy eltárolt összesítés, és mit kell eldöntened a frissítéséről? A régi vizsgalapok az ideiglenes táblát is kérdezik: ezt kezeld kitekintésként.  
   **Forrás:** `20030507M.pdf` A/1.; `20080107.jpg`, `minta20080107.doc` 1.; `20100122.jpg`; `20110606A1.jpg` 7.; `ab_tetelek.txt` 19.
3. **Kitekintés — jogosultság:** adj csak a szükséges sorokra és oszlopokra olvasási jogot, az alaptáblára ne. Három változat: az X csapat játékosainak neve és posztja; minden játékos neve; a termék neve és kategóriája. Negyedik változat: a dolgozó neve legyen olvasható, a fizetése ne. Hogyan vonnád vissza a jogot? Ezek tervezési feladatok; csak erre előkészített gyakorlói felhasználóval futtasd őket.  
   **Forrás:** `20071229.jpg` 4.; `20080125.jpg` 3.; `20080125M.doc`, `20080128M.doc`; `20091230.jpg` 3. és megoldásai; `20100114.jpg` 5.; `20110606A1.jpg` 8.; `IMG_0318.JPG` 3.; `IMG_6997.jpg` 3.
4. **Kitekintés — `MERGE`:** mutass példát arra, hogyan lehet egy forrás rekordjai alapján egyező célrekordot frissíteni, a hiányzót pedig beszúrni.  
   **Forrás:** `IMG_8353.JPG` 4.
