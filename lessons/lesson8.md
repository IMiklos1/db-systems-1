# 8. gyakorlat – SQL: szűrés, csoportosítás és belső illesztés

**Dátum:** 2026. november 18.  
**Tartomány:** az E5 diasor 66–136. diája. A gyakorlat az `UPDATE`-tel indul, és a belső illesztés `ON` feltételéig jut.

Az alábbi minták Oracle Database 19c szintaxisát használják az APEX **SQL Workshop** felületén. Az órai dolgozós feladatsorokhoz külön, önálló [SQL-munkafüzet](sql-munkafuzet.md) tartozik; annak betöltése itt nem előfeltétel.

| Feladat | Oracle SQL |
| --- | --- |
| Aktuális dátum és idő | `SYSDATE` a szerver órája szerint, `CURRENT_DATE` a munkamenet időzónája szerint; mindkettő `DATE` típusú. |
| Dátum megadása | `DATE '2018-03-15'` vagy szövegből `TO_DATE('2018.03.15', 'YYYY.MM.DD')`. |
| Függvénypróba saját tábla nélkül | `SELECT ABS(-15) FROM DUAL` |
| Hiányzó érték pótlása az eredményben | `NVL(x, 0)` vagy `COALESCE(x, 0)`; két ághoz `NVL2(x, 'van', 'nincs')` vagy `CASE`. |
| Halmazkülönbség | `MINUS` (a 9. gyakorlatban). |

## 1. Mintaadatok a 8–9. gyakorlathoz

A betöltő blokkot egyszer futtasd a **SQL Scripts** felületen, olyan gyakorlósémában, ahol nincs `EMBER` vagy `AUTO` nevű objektum. Ne használd fel és ne töröld a korábbi gyakorlat eltérő szerkezetű `auto` tábláját. A 9. gyakorlathoz ugyanazt a sémát válaszd, és őrizd meg az itt véglegesített mintaadatokat.

```mermaid
erDiagram
    ember |o..o{ ember : mentor
    ember |o..o{ auto : tulajdonos
    ember {
        number id PK
        varchar2 nev
        number szuletesi_ev
        number fizetes
        varchar2 varos
        number mentor_id FK
    }
    auto {
        varchar2 rendszam PK
        varchar2 tipus
        varchar2 szin
        number ar
        date uzembe_helyezes
        number tulaj_id FK
    }
```

```sql
CREATE TABLE ember (
    id NUMBER(10) PRIMARY KEY,
    nev VARCHAR2(100 CHAR) NOT NULL,
    szuletesi_ev NUMBER(4),
    fizetes NUMBER(10),
    varos VARCHAR2(100 CHAR),
    mentor_id NUMBER(10) REFERENCES ember(id)
);
CREATE TABLE auto (
    rendszam VARCHAR2(20 CHAR) PRIMARY KEY,
    tipus VARCHAR2(100 CHAR) NOT NULL,
    szin VARCHAR2(30 CHAR),
    ar NUMBER,
    uzembe_helyezes DATE,
    tulaj_id NUMBER(10) REFERENCES ember(id)
);
INSERT INTO ember VALUES (1, 'Anna', 1978, 600, 'Eger', NULL);
INSERT INTO ember VALUES (2, 'Béla', 1980, NULL, 'Miskolc', 1);
INSERT INTO ember VALUES (3, 'Csilla', 1992, 500, NULL, 1);
INSERT INTO auto VALUES ('ABC-111', 'Astra', 'kék', 800, DATE '2019-03-15', 1);
INSERT INTO auto VALUES ('ABC-222', 'Corsa', 'piros', 1200, DATE '2017-11-29', 1);
INSERT INTO auto VALUES ('XYZ-333', 'Leon', NULL, 2000, DATE '2020-06-15', 2);
INSERT INTO auto VALUES ('XYZ-444', 'Astra', 'kék', 1500, DATE '2021-12-06', NULL);
COMMIT;
```

**Ellenőrzés:** 3 ember és 4 autó legyen. Annát a rá hivatkozó mentoráltak előtt szúrjuk be.

## 2. DML, dátum és `NULL` (66–70. dia)

Módosítás előtt ugyanazzal a `WHERE` feltétellel egy `SELECT`-tel nézd meg az érintett sorokat. Az `ADD_MONTHS(dátum, 1)` egy hónapot ad hozzá; ha a kiinduló nap hónapvége, vagy a célhónapban nincs ilyen sorszámú nap, a célhónap utolsó napját adja. A hónapokat a munkamenet `NLS_CALENDAR` beállítása határozza meg; itt a Gergely-naptárat feltételezzük. `NULL`-ra `IS NULL` vagy `IS NOT NULL` feltételt használj, ne `= NULL`-t.

Ehhez a blokkhoz a **SQL Commands** tranzakciós módját használd: kapcsold ki az **Autocommit** opciót, majd az utasításokat egyenként, sorrendben, ugyanabban a munkamenetben futtasd. Ne legyen közöttük DDL vagy `COMMIT`. Ha nem elérhető a tranzakciós mód, hagyd ki a módosítási próbát.

```sql
SELECT rendszam, TO_CHAR(uzembe_helyezes, 'YYYY-MM-DD') AS uzembe_helyezes
FROM auto WHERE rendszam = 'ABC-111';
UPDATE auto
SET uzembe_helyezes = ADD_MONTHS(uzembe_helyezes, 1)
WHERE rendszam = 'ABC-111';
SELECT rendszam, TO_CHAR(uzembe_helyezes, 'YYYY-MM-DD') AS uzembe_helyezes
FROM auto WHERE rendszam = 'ABC-111';
ROLLBACK;
SELECT rendszam, TO_CHAR(uzembe_helyezes, 'YYYY-MM-DD') AS uzembe_helyezes
FROM auto WHERE rendszam = 'ABC-111';
```

**Ellenőrzés:** a dátum először `2019-03-15`, módosítás után `2019-04-15`, a `ROLLBACK` után újra `2019-03-15`. A `DELETE` feltétel nélkül az összes sort törli; a `TRUNCATE TABLE` szintén üríti a táblát, de DDL, így `ROLLBACK`-kal nem vonható vissza. Egyiket se futtasd a közös mintán.

## 3. Szűrés, függvények és összesítés (73–118. dia)

```sql
SELECT DISTINCT tipus FROM auto WHERE tipus IN ('Astra', 'Leon');
SELECT rendszam, substr(rendszam, 1, 3) AS elotag
FROM auto WHERE rendszam LIKE 'ABC-%' AND ar BETWEEN 700 AND 1300;

SELECT tipus, COUNT(*) AS db, COUNT(szin) AS ismert_szin, AVG(ar) AS atlagar
FROM auto
WHERE ar >= 800
GROUP BY tipus
HAVING COUNT(*) >= 2
ORDER BY db DESC, tipus;

SELECT nev, COALESCE(fizetes, 0) AS megjelenitett_fizetes
FROM ember ORDER BY id;
```

`%` tetszőleges hosszúságú, `_` egyetlen karakterre illeszkedik. A `WHERE` a sorokat szűri, a `HAVING` a csoportokat. A `COUNT(*)` minden sort számol, a `COUNT(szin)` csak a nem `NULL` színeket. Az `NVL` helyett több lehetséges értékből a `COALESCE` az első nem `NULL` értéket adja. Az `NVL2` két ága `CASE`-szel is kifejezhető.

### Kifejezések és további feltételek

| Feladat | SQL-eszköz |
| --- | --- |
| Több alternatíva, intervallum, feltételek összefűzése | `IN`, mindkét végén zárt `BETWEEN`, `NOT`, `AND`, `OR`; vegyes feltételeknél használj zárójelet. |
| Szöveg módosítása és vizsgálata | `LOWER`, `UPPER`, `LENGTH`, `TRIM`, `REPLACE`, `SUBSTR`; szövegek összefűzése például `||`-lal. |
| Számtani és összesítő függvények | `ROUND`, `ABS`, `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`; a `COUNT(DISTINCT x)` különböző, ismert értékeket számol. |
| Az eredmény sorrendje | `ORDER BY oszlop ASC/DESC`; egyenlő értékekhez adj másodlagos kulcsot, ha stabil sorrend kell. |
| Összetett szűrés `NULL` mellett | Az összehasonlítás eredménye `TRUE`, `FALSE` vagy `UNKNOWN` lehet. A `WHERE` csak igaz eredményt enged át. `NOT (szin = 'kék')` ezért a hiányzó színt nem találja meg. |

Függvénypróbához használd az egysoros `DUAL` táblát: `SELECT ROUND(3.14159, 2), UPPER('abc') FROM DUAL;`. A `COALESCE(fizetes, 0)` megjelenítéskor ad 0-t a hiányzó fizetés helyett, az adatbázisban nem ír át semmit. Az `AVG(fizetes)` és az `AVG(COALESCE(fizetes, 0))` nem ugyanaz.

Az `INITCAP` szavanként formázza a kezdőbetűket, az `LTRIM` és `RTRIM` a megfelelő szélen vág, a `TO_CHAR`, `TO_DATE`, `TO_NUMBER` formáz vagy konvertál. A `SQRT` négyzetgyököt számol, a `POWER` hatványra emel.

Az utasítás szintaktikai sorrendje: `SELECT`, `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`. A bemeneti sorokat a `FROM` és az illesztés adja, a `WHERE` előszűr, utána történik a csoportképzés és a `HAVING` szűrés, majd az eredményoszlopok előállítása, a `DISTINCT` és a rendezés. Az aggregálatlan kiválasztott oszlopokat tedd a `GROUP BY`-ba, ha azok csoportonkénti értékére van szükség. `GROUP BY` nélkül is lehet egyetlen összesített csoport és azon `HAVING` (például `SELECT COUNT(*) FROM auto HAVING COUNT(*) > 0`).

`NULL` hiányzó érték, nem 0. Az Oracle az üres karakterláncot (`''`) is `NULL`-ként kezeli. A `NULL + 500` továbbra is `NULL`; a `DISTINCT` egyetlen oszlopban csak egyszer adja vissza a hiányzó értéket, a `GROUP BY` pedig egy közös csoportba teszi az adott kulcs hiányzó értékeit. A háromértékű logikában `NOT UNKNOWN = UNKNOWN`, `FALSE AND UNKNOWN = FALSE`, `TRUE OR UNKNOWN = TRUE`; a többi `UNKNOWN`-os `AND`/`OR` eset eredménye ismeretlen, kivéve az említett két eset szimmetrikus párját.

**Próba:** szűrj a születési évekre 1975 és 1980 között; számold meg típusonként az autókat; sorold az autókat csökkenő ár, egyezésnél rendszám szerint. Külön kérd le az ismert, de nem kék és az ismeretlen színeket.

## 4. Összekapcsolás kezdete (121–136. dia)

`CROSS JOIN` minden lehetséges párt előállít. A théta-illesztés tetszőleges illesztési feltételt használ, az egyenlőségi illesztés ennek speciális esete. A `USING (oszlop)` azonos nevű oszlopot feltételez; eltérő neveknél az `ON` egyértelmű megoldás.

```sql
SELECT a.rendszam, e.nev
FROM auto a INNER JOIN ember e ON a.tulaj_id = e.id
ORDER BY a.rendszam;
```

**Ellenőrzés:** a keresztszorzat 12, a belső illesztés 3 sort ad. A két autós `Astra` csoport átlagára `1150`. Miért marad ki Csilla és az `XYZ-444` a belső illesztésből? A [következő gyakorlat](lesson9.md) külső illesztésekkel folytatódik.

`NATURAL JOIN` automatikusan **minden** azonos nevű oszlop szerint illeszt, akár olyan oszlop szerint is, amelyet nem kapcsolókulcsnak szántunk. A fenti `auto` és `ember` sémában nincs közös oszlopnév, így itt `NATURAL JOIN` keresztszorzatot adna. Hasonlítsd össze a két eredményt.

**Eredeti tananyag:** `20_AB1Lev_E5_SQL.pdf` (BitMan, 66–136. dia), `SQL_parancsok_66_diától.sql`, az órai haladásjegyzetek. **További olvasás:** [Oracle 19c: SELECT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html), [Oracle 19c: ADD_MONTHS](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ADD_MONTHS.html), [APEX SQL Commands](https://docs.oracle.com/en/database/oracle/apex/24.2/aeutl/using-command-editor.html).
