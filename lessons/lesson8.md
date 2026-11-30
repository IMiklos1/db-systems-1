# 8. gyakorlat – SQL: szűrés, csoportosítás és belső illesztés

**Dátum:** 2026. november 18.  
**Tartomány:** az E5 diasor 66–136. diája. A gyakorlat az `UPDATE`-tel indul, és a belső illesztés `ON` feltételéig jut.

Az alábbi minták SQLite-ban futnak; az eredeti E5 diasor Oracle-szintaxisához képest fontos különbségeket külön jelezzük. Az órai dolgozós feladatsorokhoz külön, önálló [SQL-munkafüzet](sql-munkafuzet.md) tartozik.

| Feladat | Oracle a diasorban | SQLite a jegyzetben |
| --- | --- | --- |
| Aktuális dátum vagy idő | `SYSDATE` – dátum és idő | `CURRENT_DATE` – UTC-dátum; időhöz `CURRENT_TIMESTAMP` |
| Szövegből dátum | `TO_DATE('2018.03.15', 'YYYY.MM.DD')` | Használj ISO-szöveget: `'2018-03-15'`. A `date()` nem értelmez tetszőleges formátummaszkot. |
| Tábla nélküli függvénypróba | `SELECT ABS(-15) FROM DUAL` | `SELECT ABS(-15)` |
| Hiányzó érték pótlása az eredményben | `NVL(x, 0)`, két ághoz `NVL2(x, 'van', 'nincs')` | `COALESCE(x, 0)`, illetve `CASE WHEN x IS NOT NULL THEN 'van' ELSE 'nincs' END` |
| Halmazkülönbség | `MINUS` | `EXCEPT` |

## 1. Mintaadatok a 8–9. gyakorlathoz

```mermaid
erDiagram
    ember |o..o{ ember : mentor
    ember |o..o{ auto : tulajdonos
    ember {
        integer id PK
        text nev
        integer szuletesi_ev
        integer fizetes
        text varos
        integer mentor_id FK
    }
    auto {
        text rendszam PK
        text tipus
        text szin
        integer ar
        text uzembe_helyezes
        integer tulaj_id FK
    }
```

```sql
PRAGMA foreign_keys = ON;
CREATE TABLE ember (
    id INTEGER PRIMARY KEY,
    nev TEXT NOT NULL,
    szuletesi_ev INTEGER,
    fizetes INTEGER,
    varos TEXT,
    mentor_id INTEGER REFERENCES ember(id)
);
CREATE TABLE auto (
    rendszam TEXT PRIMARY KEY NOT NULL,
    tipus TEXT NOT NULL,
    szin TEXT,
    ar INTEGER,
    uzembe_helyezes TEXT,
    tulaj_id INTEGER REFERENCES ember(id)
);
INSERT INTO ember VALUES
    (1, 'Anna', 1978, 600, 'Eger', NULL),
    (2, 'Béla', 1980, NULL, 'Miskolc', 1),
    (3, 'Csilla', 1992, 500, NULL, 1);
INSERT INTO auto VALUES
    ('ABC-111', 'Astra', 'kék', 800, '2019-03-15', 1),
    ('ABC-222', 'Corsa', 'piros', 1200, '2017-11-29', 1),
    ('XYZ-333', 'Leon', NULL, 2000, '2020-06-15', 2),
    ('XYZ-444', 'Astra', 'kék', 1500, '2021-12-06', NULL);
```

Futtasd új gyakorló adatbázisban, ne a korábbi `auto` táblán. A 9. gyakorlathoz őrizd meg a mintaadatokat.

## 2. DML, dátum és `NULL` (66–70. dia)

Módosítás előtt ugyanazzal a `WHERE` feltétellel egy `SELECT`-tel nézd meg az érintett sorokat. Dátumszámításra Oracle-ben például `ADD_MONTHS(dátum, 1)`, SQLite-ban `date(dátum, '+1 month')` használható; hónapvégi esetekben eltérhet a két rendszer eredménye. `NULL`-ra `IS NULL` vagy `IS NOT NULL` feltételt használj, ne `= NULL`-t.

```sql
BEGIN;
UPDATE auto
SET uzembe_helyezes = date(uzembe_helyezes, '+1 month')
WHERE rendszam = 'ABC-111';
SELECT rendszam, uzembe_helyezes FROM auto WHERE rendszam = 'ABC-111';
ROLLBACK;
```

`DELETE` feltétel nélkül az összes sort törli; Oracle-ben a `TRUNCATE TABLE` szintén üríti a táblát, de DDL és nem görgethető vissza a fenti mintával. SQLite-ban nincs `TRUNCATE TABLE`.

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

`%` tetszőleges hosszúságú, `_` egyetlen karakterre illeszkedik. A `WHERE` a sorokat szűri, a `HAVING` a csoportokat. A `COUNT(*)` minden sort számol, a `COUNT(szin)` csak a nem `NULL` színeket. Az Oracle `NVL` egyszerű helyettesítéséhez használható a `COALESCE`, az `NVL2` két ágát SQLite-ban `CASE`-szel lehet kifejezni.

### Kifejezések és további feltételek

| Feladat | SQL-eszköz |
| --- | --- |
| Több alternatíva, intervallum, feltételek összefűzése | `IN`, mindkét végén zárt `BETWEEN`, `NOT`, `AND`, `OR`; vegyes feltételeknél használj zárójelet. |
| Szöveg módosítása és vizsgálata | `LOWER`, `UPPER`, `LENGTH`, `TRIM`, `REPLACE`, `SUBSTR`; szövegek összefűzése például `||`-lal. A SQLite beépített betűméret-kezelése nem minden Unicode-karakterre teljes. |
| Számtani és összesítő függvények | `ROUND`, `ABS`, `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`; a `COUNT(DISTINCT x)` különböző, ismert értékeket számol. |
| Az eredmény sorrendje | `ORDER BY oszlop ASC/DESC`; egyenlő értékekhez adj másodlagos kulcsot, ha stabil sorrend kell. |
| Összetett szűrés `NULL` mellett | Az összehasonlítás eredménye `TRUE`, `FALSE` vagy `UNKNOWN` lehet. A `WHERE` csak igaz eredményt enged át. `NOT (szin = 'kék')` ezért a hiányzó színt nem találja meg. |

Oracle-ben táblától független függvénypróbához a diasor `FROM DUAL` alakot használ; SQLite-ban elég a `SELECT ROUND(3.14159, 2), UPPER('abc');`. A `COALESCE(fizetes, 0)` megjelenítéskor ad nullát, az adatbázisban nem ír át semmit. Az `AVG(fizetes)` és az `AVG(COALESCE(fizetes, 0))` nem ugyanaz.

Az Oracle `INITCAP` szavanként formázza a kezdőbetűket, az `LTRIM` és `RTRIM` a megfelelő szélen vág, a `TO_CHAR`, `TO_DATE`, `TO_NUMBER` formáz vagy konvertál. SQLite-ban a `CAST`, `date` és `strftime` szolgálhat hasonló célra; a konverziós szabályok nem azonosak. A diasorbeli `SQRT` és `POWER` SQLite-ban csak matematikai függvényekkel fordított változatban érhető el.

Az utasítás szintaktikai sorrendje: `SELECT`, `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`. A bemeneti sorokat a `FROM` és az illesztés adja, a `WHERE` előszűr, utána történik a csoportképzés és a `HAVING` szűrés, majd az eredményoszlopok előállítása, a `DISTINCT` és a rendezés. Az aggregálatlan kiválasztott oszlopokat tedd a `GROUP BY`-ba, ha azok csoportonkénti értékére van szükség. `GROUP BY` nélkül is lehet egyetlen összesített csoport és azon `HAVING` (például `SELECT COUNT(*) FROM auto HAVING COUNT(*) > 0`).

`NULL` nem nulla és nem üres szöveg. A `NULL + 500` továbbra is `NULL`; a `DISTINCT` ugyanakkor egyetlen hiányzó értéket ad, a `GROUP BY` pedig egy közös csoportba teszi az adott kulcs hiányzó értékeit. A háromértékű logikában `NOT UNKNOWN = UNKNOWN`, `FALSE AND UNKNOWN = FALSE`, `TRUE OR UNKNOWN = TRUE`; a többi `UNKNOWN`-os `AND`/`OR` eset eredménye ismeretlen, kivéve az említett két eset szimmetrikus párját.

**Próba:** szűrj a születési évekre 1975 és 1980 között; számold meg típusonként az autókat; sorold az autókat csökkenő ár, egyezésnél rendszám szerint. Külön kérd le az ismert, de nem kék és az ismeretlen színeket.

## 4. Összekapcsolás kezdete (121–136. dia)

`CROSS JOIN` minden lehetséges párt előállít. A théta-illesztés tetszőleges illesztési feltételt használ, az egyenlőségi illesztés ennek speciális esete. A `USING (oszlop)` azonos nevű oszlopot feltételez; eltérő neveknél az `ON` egyértelmű megoldás.

```sql
SELECT a.rendszam, e.nev
FROM auto AS a INNER JOIN ember AS e ON a.tulaj_id = e.id
ORDER BY a.rendszam;
```

**Ellenőrzés:** a keresztszorzat 12, a belső illesztés 3 sort ad. A két autós `Astra` csoport átlagára `1150`. Miért marad ki Csilla és az `XYZ-444` a belső illesztésből? A [következő gyakorlat](lesson9.md) külső illesztésekkel folytatódik.

`NATURAL JOIN` automatikusan **minden** azonos nevű oszlop szerint illeszt, akár olyan oszlop szerint is, amelyet nem kapcsolókulcsnak szántunk. A fenti `auto` és `ember` sémában nincs közös oszlopnév, így itt `NATURAL JOIN` keresztszorzatot adna. Hasonlítsd össze a két eredményt.

**Eredeti tananyag:** `20_AB1Lev_E5_SQL.pdf` (BitMan, 66–136. dia), `SQL_parancsok_66_diától.sql`, az órai haladásjegyzetek. **További olvasás:** [W3Schools: SQL GROUP BY](https://www.w3schools.com/sql/sql_groupby.asp), [SQLite: SELECT](https://sqlite.org/lang_select.html), [Oracle: ADD_MONTHS](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ADD_MONTHS.html).
