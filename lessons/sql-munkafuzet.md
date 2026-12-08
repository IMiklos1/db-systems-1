# SQL-munkafüzet – Dolgozók, osztályok, projektek és bérsávok

Ez az öt feladatsor az Oracle APEX **SQL Workshop** felületén végezhető el. Használj külön, üres gyakorlósémát: a táblanevek részben egyeznek a [7. gyakorlattal](lesson7.md), de a séma és az adatok nem. Több utasításhoz használd a **SQL Scripts**, egyetlen lekérdezéshez a **SQL Commands** felületet. A blokkokat sorrendben futtasd. A nevek fiktívek; ne adj meg személyes adatot.

## 1. Dolgozók: DML, dátumok, szűrés és összesítés

### Kiinduló adatok

```mermaid
erDiagram
    dolgozo {
        integer kod PK
        text nev
        text varos
        text beosztas
        date belepes
        integer fizetes
        text osztaly "kezdetben szöveges érték"
    }
    datumproba {
        text ertek "független próbatábla"
    }
```

```sql
CREATE TABLE dolgozo (
    kod INTEGER PRIMARY KEY,
    nev VARCHAR2(100 CHAR) NOT NULL,
    varos VARCHAR2(60 CHAR),
    beosztas VARCHAR2(60 CHAR),
    belepes DATE DEFAULT TRUNC(CURRENT_DATE),
    fizetes INTEGER CHECK (fizetes >= 0),
    osztaly VARCHAR2(60 CHAR)
);
INSERT ALL
    INTO dolgozo VALUES (1016, 'Adat Anna', 'Eger', 'Programozó', DATE '2010-09-01', 290000, 'Fejlesztés')
    INTO dolgozo VALUES (1026, 'Béta János', 'Eger', 'Tesztelő', DATE '2005-01-01', 270000, 'Fejlesztés')
    INTO dolgozo VALUES (1028, 'Cseh Márk', 'Miskolc', 'Programozó', DATE '2011-03-15', 250000, 'Fejlesztés')
    INTO dolgozo VALUES (1039, 'Delta Jenő', 'Budapest', 'Elnök', DATE '2005-01-01', 650000, 'Irányítás')
    INTO dolgozo VALUES (1099, 'Minta Virág', 'Eger', 'Tesztelő', DATE '2006-03-01', 280000, 'Fejlesztés')
    INTO dolgozo VALUES (1100, 'Farkas Elemér', 'Miskolc', 'Tesztelő', DATE '2010-03-30', 320000, 'Fejlesztés')
    INTO dolgozo VALUES (1113, 'Mérleg Teréz', 'Budapest', 'Elemző', DATE '2009-08-05', 250000, 'Fejlesztés')
    INTO dolgozo VALUES (1214, 'Gál Pál', 'Budapest', 'Eladó', DATE '2012-11-01', 270000, 'Terjesztés')
    INTO dolgozo VALUES (1118, 'Mintás Elek', 'Budapest', 'Tervező', DATE '2013-03-13', 350000, 'Fejlesztés')
    INTO dolgozo VALUES (1125, 'Körte Dóra', 'Miskolc', 'Programozó', DATE '2013-08-21', 340000, 'Fejlesztés')
    INTO dolgozo VALUES (1133, 'Jel Edit', 'Miskolc', 'Titkár', DATE '2015-10-10', 220000, 'Irányítás')
    INTO dolgozo VALUES (1140, 'Gomba Huba', 'Miskolc', 'Könyvelő', DATE '2010-05-19', 430000, 'Irányítás')
    INTO dolgozo VALUES (1142, 'Sári Béla', 'Miskolc', 'Programozó', DATE '2007-06-01', 290000, 'Fejlesztés')
    INTO dolgozo VALUES (1147, 'Réti Győző', 'Miskolc', 'Eladó', DATE '2014-02-20', 300000, 'Terjesztés')
    INTO dolgozo VALUES (1151, 'Szilva Tünde', 'Miskolc', 'Tervező', DATE '2013-03-13', 350000, 'Fejlesztés')
    INTO dolgozo VALUES (1166, 'Bor Virág', 'Eger', 'Eladó', DATE '2016-05-07', 220000, 'Terjesztés')
    INTO dolgozo VALUES (1169, 'Vadas Barna', NULL, 'Programozó', NULL, 250000, 'Fejlesztés')
SELECT 1 FROM dual;
INSERT INTO dolgozo (kod, nev) VALUES (1173, 'Minta Ilona');
COMMIT;
```

### Feladatok

1. Olvasd ki az aktuális dátumot. Próbáld ki a `2015.11.19`, `11.19.2015`, `19.11.2015`, `2015-11-19` és `11-19-2015` alakokat. Alakítsd át a szövegeket `TO_DATE`-tel, a megfelelő formátummaszk megadásával. A további feladatokban használj `DATE 'YYYY-MM-DD'` literált.
2. Listázd a tábla minden sorát; vegyél fel egy új, fiktív dolgozót. Minta Ilona adatait először egészítsd ki Miskolccal és `Elemző` beosztással, utána a Fejlesztés osztállyal és `300000` fizetéssel. Csak az ő rekordja változzon.
3. Listázd a miskolci neveket; külön a nem miskolciak nevét és városát. Listázd a Fejlesztés dolgozóit ábécésorrendben, majd az összes nevet és fizetést csökkenő fizetés szerint.
4. Keresd az `M`-mel kezdődő, illetve az `a`-ra vagy `z`-re végződő neveket. Keress kódot, amely `4`-est, illetve mindhárom `1`, `2`, `4` számjegyet tartalmazza (tetszőleges sorrendben). A vezetéknév itt az első szó: keresd a négybetűseket.
5. Keresd az `1030` és `1130` közötti kódokat, illetve a hiányzó városú sorokat. Listázd a 2013-ban és a 2010. január 1. és 2013. december 31. között belépőket. Számold ki a cégnél eltöltött teljes évek számát.
6. Sorold fel a különböző osztályneveket. Keresd a miskolci fejlesztéseseket, illetve a Fejlesztés vagy Terjesztés nem miskolci dolgozóit.
7. Számold meg a dolgozókat. Kérd le a teljes átlagfizetést, majd osztályonként a létszámot és átlagfizetést. Keresd az átlag felett keresőket. Próbáld meg közvetlenül egy `WHERE` feltételben meghívni az `AVG`-t, majd javítsd al-lekérdezéssel.
8. Keresd a legtöbbet kereső programozót vagy programozókat holtverseny esetén is. Keresd a programozói átlag felett kereső programozókat.
9. Sorold fel azokat az osztályokat, ahol legalább egymillió a teljes bér, illetve legalább három dolgozó van. Keresd meg a legtöbb dolgozónak otthont adó város vagy városok lakóit. Beosztásonként számold meg a különböző, ismert városokat.

### Mintamegoldások és ellenőrzés

```sql
CREATE TABLE datumproba (ertek VARCHAR2(10 CHAR), maszk VARCHAR2(12 CHAR));
INSERT ALL
    INTO datumproba VALUES ('2015.11.19', 'FXYYYY.MM.DD')
    INTO datumproba VALUES ('11.19.2015', 'FXMM.DD.YYYY')
    INTO datumproba VALUES ('19.11.2015', 'FXDD.MM.YYYY')
    INTO datumproba VALUES ('2015-11-19', 'FXYYYY-MM-DD')
    INTO datumproba VALUES ('11-19-2015', 'FXMM-DD-YYYY')
SELECT 1 FROM dual;
SELECT CURRENT_DATE, ertek, TO_CHAR(TO_DATE(ertek, maszk), 'YYYY-MM-DD') AS datum
FROM datumproba;

INSERT INTO dolgozo VALUES
    (1180, 'Teszt Elek', 'Miskolc', 'Programozó', DATE '2010-05-15', 900000, 'Fejlesztés');
UPDATE dolgozo SET varos = 'Miskolc', beosztas = 'Elemző' WHERE kod = 1173;
UPDATE dolgozo SET osztaly = 'Fejlesztés', fizetes = 300000 WHERE kod = 1173;
COMMIT;

SELECT nev, varos FROM dolgozo WHERE varos <> 'Miskolc';
SELECT kod, nev FROM dolgozo
WHERE TO_CHAR(kod) LIKE '%1%' AND TO_CHAR(kod) LIKE '%2%'
  AND TO_CHAR(kod) LIKE '%4%';
SELECT kod, nev FROM dolgozo WHERE instr(nev, ' ') = 5;
SELECT nev, belepes FROM dolgozo
WHERE belepes >= DATE '2010-01-01' AND belepes < DATE '2014-01-01';
SELECT nev, EXTRACT(YEAR FROM CURRENT_DATE) - EXTRACT(YEAR FROM belepes)
            - CASE WHEN TO_CHAR(CURRENT_DATE, 'MMDD') < TO_CHAR(belepes, 'MMDD')
                   THEN 1 ELSE 0 END AS teljes_evek
FROM dolgozo WHERE belepes IS NOT NULL;
SELECT nev, fizetes FROM dolgozo
WHERE beosztas = 'Programozó'
  AND fizetes = (SELECT MAX(fizetes) FROM dolgozo WHERE beosztas = 'Programozó');
SELECT osztaly, COUNT(*) AS letszam
FROM dolgozo GROUP BY osztaly HAVING COUNT(*) >= 3;
WITH varosok AS (
    SELECT varos, COUNT(*) AS db FROM dolgozo WHERE varos IS NOT NULL GROUP BY varos
)
SELECT nev FROM dolgozo
WHERE varos IN (SELECT varos FROM varosok WHERE db = (SELECT MAX(db) FROM varosok));
SELECT beosztas, COUNT(DISTINCT varos) FROM dolgozo GROUP BY beosztas;
```

A teljes mintában 19 dolgozó van; Minta Ilona kódja `1173`. A három megadott számjegyet tartalmazó kódok: `1142` és `1214`. `varos <> 'Miskolc'` nem sorolja be az ismeretlen lakóhelyet a „nem miskolci” csoportba, mert `NULL` esetén az összehasonlítás eredménye ismeretlen. Az évszámítás a munkamenet időzónája szerinti `CURRENT_DATE` értékhez viszonyít.

<details>
<summary>További megoldások az 1. feladatsorhoz</summary>

Az osztálytáblára való átállás előtt futtasd ezeket. A magyar névsorrendhez az `NLSSORT` rendezési kulcsát használjuk.

```sql
SELECT * FROM dolgozo ORDER BY kod;
SELECT nev FROM dolgozo WHERE varos = 'Miskolc';
SELECT nev FROM dolgozo WHERE osztaly = 'Fejlesztés'
ORDER BY NLSSORT(nev, 'NLS_SORT=HUNGARIAN');
SELECT nev, fizetes FROM dolgozo ORDER BY fizetes DESC NULLS LAST, kod;
SELECT nev FROM dolgozo WHERE nev LIKE 'M%';
SELECT nev FROM dolgozo WHERE nev LIKE '%a' OR nev LIKE '%z';
SELECT kod, nev FROM dolgozo WHERE TO_CHAR(kod) LIKE '%4%';
SELECT nev, kod FROM dolgozo WHERE kod BETWEEN 1030 AND 1130;
SELECT nev FROM dolgozo WHERE varos IS NULL;
SELECT nev, belepes FROM dolgozo
WHERE belepes >= DATE '2013-01-01' AND belepes < DATE '2014-01-01';
SELECT DISTINCT osztaly FROM dolgozo ORDER BY osztaly;
SELECT nev FROM dolgozo WHERE osztaly = 'Fejlesztés' AND varos = 'Miskolc';
SELECT nev FROM dolgozo
WHERE osztaly IN ('Fejlesztés', 'Terjesztés') AND varos <> 'Miskolc';
SELECT COUNT(*) AS letszam, AVG(fizetes) AS atlag FROM dolgozo;
SELECT osztaly, COUNT(*) AS letszam, AVG(fizetes) AS atlag FROM dolgozo GROUP BY osztaly;
SELECT nev, fizetes FROM dolgozo WHERE fizetes > (SELECT AVG(fizetes) FROM dolgozo);
SELECT nev, fizetes FROM dolgozo WHERE beosztas = 'Programozó'
  AND fizetes > (SELECT AVG(fizetes) FROM dolgozo WHERE beosztas = 'Programozó');
SELECT osztaly, SUM(fizetes) AS ber FROM dolgozo
GROUP BY osztaly HAVING SUM(fizetes) >= 1000000;
```

</details>

## 2. Osztályok: szöveges mezőből idegen kulcs

Először listázd az egyedi osztályneveket ábécérendben. Próbáld ki a `CREATE TABLE osztaly_proba AS SELECT DISTINCT osztaly AS onev FROM dolgozo` alakot. Az **Object Browser** megszorításai között ellenőrizd, hogy a másolatnak nincs elsődleges kulcsa. A tényleges táblára adj meg kulcsot és `UNIQUE` feltételt, majd cseréld a szöveges mezőt idegen kulcsra. Ezt a lépést csak egyszer futtasd, a projekttáblák létrehozása előtt. Az Oracle DDL implicit véglegesítést végez: az oszlop eldobása előtt külön ellenőrizd az adatokat.

```mermaid
erDiagram
    osztaly_proba {
        text onev "próbamásolat, deklarált kulcs nélkül"
    }
    osztaly |o..o{ dolgozo : foglalkoztat
    osztaly {
        integer okod PK
        text onev UK
    }
    dolgozo {
        integer kod PK
        text nev
        text varos
        text beosztas
        date belepes
        integer fizetes
        integer okod FK
    }
```

```sql
CREATE TABLE osztaly (
    okod INTEGER PRIMARY KEY,
    onev VARCHAR2(60 CHAR) NOT NULL UNIQUE
);
INSERT INTO osztaly (okod, onev)
SELECT ROW_NUMBER() OVER (ORDER BY onev), onev
FROM (SELECT DISTINCT osztaly AS onev FROM dolgozo WHERE osztaly IS NOT NULL);
COMMIT;

ALTER TABLE dolgozo ADD (okod INTEGER REFERENCES osztaly(okod));
UPDATE dolgozo d SET okod = (
    SELECT o.okod FROM osztaly o WHERE o.onev = d.osztaly
);
COMMIT;

SELECT COUNT(*) AS dolgozok FROM dolgozo;
SELECT d.kod FROM dolgozo d
LEFT JOIN osztaly o ON o.okod = d.okod
WHERE d.osztaly IS NOT NULL AND (o.onev IS NULL OR o.onev <> d.osztaly);
```

Ha 19 a dolgozók száma, és nincs hibás hozzárendelés, futtasd külön:

```sql
ALTER TABLE dolgozo DROP COLUMN osztaly;
SELECT o.onev, COUNT(d.kod) AS db, COUNT(DISTINCT d.beosztas) AS munkakorok
FROM osztaly o LEFT JOIN dolgozo d ON d.okod = o.okod
GROUP BY o.okod, o.onev ORDER BY o.onev;
```

**Feladat:** kérd le a Terjesztés dolgozóit, a Fejlesztés átlagfizetését, az osztályonkénti létszámot, valamint a különböző beosztások számát. A `LEFT JOIN` megőrzi az üres osztályokat; a `COUNT(d.kod)` ezekhez `0`-t ad. Az idegen kulcs megakadályozza, hogy nem létező osztálykódot rendelj egy dolgozóhoz.

<details>
<summary>Az osztályszűrés megoldásai</summary>

```sql
SELECT d.nev FROM dolgozo d JOIN osztaly o ON o.okod = d.okod
WHERE o.onev = 'Terjesztés' ORDER BY d.nev;
SELECT AVG(d.fizetes) FROM dolgozo d JOIN osztaly o ON o.okod = d.okod
WHERE o.onev = 'Fejlesztés';
```

</details>

## 3. Projektek: `N:M` és idősávok

Hozd létre és töltsd fel a projekteket, majd rendeld hozzá a dolgozókat kapcsolótáblával:

```mermaid
erDiagram
    osztaly |o..o{ dolgozo : foglalkoztat
    dolgozo ||--o{ resztvesz : vallal
    projekt ||--o{ resztvesz : fogad
    projekt {
        integer pkod PK
        text pnev
        date indult
        date lezarult
    }
    resztvesz {
        integer kod PK, FK
        integer pkod PK, FK
    }
```

```sql
CREATE TABLE projekt (
    pkod INTEGER PRIMARY KEY,
    pnev VARCHAR2(100 CHAR) NOT NULL,
    indult DATE NOT NULL,
    lezarult DATE,
    CHECK (lezarult >= indult)
);
CREATE TABLE resztvesz (
    kod INTEGER NOT NULL REFERENCES dolgozo(kod),
    pkod INTEGER NOT NULL REFERENCES projekt(pkod),
    PRIMARY KEY (kod, pkod)
);
INSERT ALL
    INTO projekt VALUES (1, 'Háttal a falnak', DATE '2016-03-15', DATE '2016-06-15')
    INTO projekt VALUES (2, 'Kék fűzfa', DATE '2017-09-01', DATE '2018-03-01')
    INTO projekt VALUES (3, 'Számító gépek', DATE '2018-10-21', NULL)
    INTO projekt VALUES (4, 'Na bumm!', DATE '2016-06-01', DATE '2019-06-30')
    INTO projekt VALUES (5, 'Új kezdet', DATE '2017-12-25', NULL)
SELECT 1 FROM dual;
INSERT ALL
    INTO resztvesz VALUES (1016, 1)
    INTO resztvesz VALUES (1026, 1)
    INTO resztvesz VALUES (1028, 1)
    INTO resztvesz VALUES (1039, 1)
    INTO resztvesz VALUES (1214, 1)
    INTO resztvesz VALUES (1125, 1)
    INTO resztvesz VALUES (1142, 2)
    INTO resztvesz VALUES (1118, 2)
    INTO resztvesz VALUES (1028, 2)
    INTO resztvesz VALUES (1016, 2)
    INTO resztvesz VALUES (1016, 3)
    INTO resztvesz VALUES (1026, 3)
    INTO resztvesz VALUES (1151, 3)
SELECT 1 FROM dual;
COMMIT;

SELECT pnev FROM projekt
WHERE indult < DATE '2019-01-01' AND (lezarult IS NULL OR lezarult >= DATE '2018-01-01')
ORDER BY pkod;
SELECT d.nev, COUNT(r.pkod) AS projektek
FROM dolgozo d LEFT JOIN resztvesz r ON r.kod = d.kod
GROUP BY d.kod, d.nev ORDER BY d.kod;
```

**Feladatok:** keresd a 2018-ban akár csak részben futó projekteket; a Számító gépek résztvevőit; dolgozónként a projektszámot előbb csak résztvevőkre, majd a 0 projektet vállalókra is; végül a Terjesztés dolgozóinak különböző projektjeit. A 2018-as listán a `2`, `3`, `4`, `5` kódú projektek jelenjenek meg.

<details>
<summary>További projektmegoldások</summary>

```sql
SELECT d.nev FROM dolgozo d
JOIN resztvesz r ON r.kod = d.kod JOIN projekt p ON p.pkod = r.pkod
WHERE p.pnev = 'Számító gépek' ORDER BY d.kod;

SELECT d.nev, COUNT(*) AS projektek
FROM dolgozo d JOIN resztvesz r ON r.kod = d.kod GROUP BY d.kod, d.nev;

SELECT DISTINCT p.pnev FROM projekt p JOIN resztvesz r ON r.pkod = p.pkod
JOIN dolgozo d ON d.kod = r.kod JOIN osztaly o ON o.okod = d.okod
WHERE o.onev = 'Terjesztés';
```

</details>

## 4. Összetett projektlekérdezések

1. Számold meg a programozókat projektenként, a 0 értékeket is megjelenítve.
2. Listázd azokat a projekteket, ahol nem dolgozott eladó; külön azokat, ahol egyáltalán nem dolgozott senki.
3. Keresd az öt vagy több résztvevős projekteket.
4. A 2017-es indulású projekteknél jelezd `Igen`/`Nem` értékkel, volt-e miskolci résztvevő.
5. Számold ki a lezárt projektek időtartamát napban. Döntsd el, hogy eltelt napokat számolsz-e, vagy a kezdő- és zárónapot is beleszámítod.

```sql
SELECT p.pnev, COUNT(CASE WHEN d.beosztas = 'Programozó' THEN 1 END) AS programozok
FROM projekt p
LEFT JOIN resztvesz r ON r.pkod = p.pkod
LEFT JOIN dolgozo d ON d.kod = r.kod
GROUP BY p.pkod, p.pnev ORDER BY p.pkod;

SELECT p.pnev FROM projekt p WHERE NOT EXISTS (
    SELECT 1 FROM resztvesz r JOIN dolgozo d ON d.kod = r.kod
    WHERE r.pkod = p.pkod AND d.beosztas = 'Eladó'
);
SELECT p.pnev, CASE WHEN EXISTS (
    SELECT 1 FROM resztvesz r JOIN dolgozo d ON d.kod = r.kod
    WHERE r.pkod = p.pkod AND d.varos = 'Miskolc'
) THEN 'Igen' ELSE 'Nem' END AS volt_miskolci
FROM projekt p WHERE indult >= DATE '2017-01-01' AND indult < DATE '2018-01-01'
ORDER BY p.pkod;

SELECT pnev, TRUNC(lezarult) - TRUNC(indult) AS eltelt_nap
FROM projekt WHERE lezarult IS NOT NULL ORDER BY pkod;
```

Az 5 vagy több résztvevős lista csak az 1-es projektet tartalmazza; a 4-es és 5-ös projektnek nincs résztvevője. A 2017-es eredmény: 2 → Igen, 5 → Nem. Ha a `LEFT JOIN` után `WHERE d.beosztas = ...` szerepel, eltűnnek azok a projektek, amelyeknél nincs találat; ezért számlálunk feltételesen.

<details>
<summary>A létszámszűrés megoldásai</summary>

```sql
SELECT p.pnev FROM projekt p
WHERE NOT EXISTS (SELECT 1 FROM resztvesz r WHERE r.pkod = p.pkod);
SELECT p.pnev FROM projekt p JOIN resztvesz r ON r.pkod = p.pkod
GROUP BY p.pkod, p.pnev HAVING COUNT(*) >= 5;
```

</details>

## 5. Bérsávok: nem egyenlőségi illesztés

```mermaid
flowchart LR
    D["dolgozo<br/>fizetes"]
    B["bersav<br/>kategoria (PK)<br/>also, felso"]
    D ---|"also ≤ fizetes ≤ felso (nem FK)"| B
```

```sql
CREATE TABLE bersav (
    kategoria CHAR(1) PRIMARY KEY,
    also INTEGER NOT NULL,
    felso INTEGER NOT NULL,
    CHECK (also <= felso)
);
INSERT ALL
    INTO bersav VALUES ('E', 0, 300000)
    INTO bersav VALUES ('D', 300001, 500000)
    INTO bersav VALUES ('C', 500001, 800000)
    INTO bersav VALUES ('B', 800001, 1200000)
    INTO bersav VALUES ('A', 1200001, 20000000)
SELECT 1 FROM dual;
COMMIT;
```

1. Listázd a dolgozók nevét, fizetését és bérsávját. Használj intervallumillesztést; próbáld ki `LEFT JOIN`-nal is, hogy az ismeretlen vagy sávon kívüli fizetés látszódjon.
2. Keresd a következő sáv küszöbétől egy forintra lévő dolgozókat. Ne sorolj ide olyat, aki a legfelső sáv tetején áll, és nincs következő sáv.
3. Számolj dolgozókat sávonként, külön ellenőrizd a nulla fős kategóriákat. Keresd a `D` sáv alsó határa alatt kereső programozókat.
4. Számítsd ki, mekkora emelés kell az elnöknek a B sávhoz. Írd ki a sávját emelés előtt és után; próbáld ki egy visszagörgethető tranzakcióban a `150001` forintos emelést.
5. Osztályonként számold meg az E sávba tartozókat. Listázd a B vagy C sávú dolgozóval rendelkező osztályokat ismétlés nélkül.

```sql
SELECT d.nev, d.fizetes, b.kategoria
FROM dolgozo d LEFT JOIN bersav b ON d.fizetes BETWEEN b.also AND b.felso;
SELECT d.nev, d.fizetes, b.kategoria
FROM dolgozo d JOIN bersav b ON d.fizetes = b.felso
WHERE EXISTS (SELECT 1 FROM bersav kov WHERE kov.also = b.felso + 1);
SELECT b.kategoria, COUNT(d.kod) AS db FROM bersav b
LEFT JOIN dolgozo d ON d.fizetes BETWEEN b.also AND b.felso
GROUP BY b.kategoria ORDER BY b.kategoria;
SELECT d.nev, GREATEST(0, b.also - d.fizetes) AS szukseges_emeles
FROM dolgozo d CROSS JOIN bersav b
WHERE d.beosztas = 'Elnök' AND b.kategoria = 'B';

DECLARE
    PROCEDURE elnok_bere IS
    BEGIN
        FOR sor IN (
            SELECT d.nev, d.fizetes, b.kategoria
            FROM dolgozo d JOIN bersav b ON d.fizetes BETWEEN b.also AND b.felso
            WHERE d.beosztas = 'Elnök'
        ) LOOP
            DBMS_OUTPUT.PUT_LINE(sor.nev || ': ' || sor.fizetes || ' (' || sor.kategoria || ')');
        END LOOP;
    END;
BEGIN
    SAVEPOINT berproba;
    elnok_bere;
    UPDATE dolgozo SET fizetes = fizetes + 150001 WHERE beosztas = 'Elnök';
    elnok_bere;
    ROLLBACK TO berproba;
END;
/
```

Az elnök `650000` fizetéssel C, `800001` fizetéssel B kategóriás. A `BETWEEN` mindkét határt beleérti; átfedő sávok duplikálnák a dolgozót. Az egy sávon belüli `CHECK` önmagában nem tiltja két különböző sor sávjainak átfedését.

<details>
<summary>További bérsávos megoldások</summary>

```sql
SELECT nev, fizetes FROM dolgozo
WHERE beosztas = 'Programozó' AND fizetes < (SELECT also FROM bersav WHERE kategoria = 'D');
SELECT o.onev, COUNT(b.kategoria) AS e_savos_dolgozok
FROM osztaly o LEFT JOIN dolgozo d ON d.okod = o.okod
LEFT JOIN bersav b ON d.fizetes BETWEEN b.also AND b.felso AND b.kategoria = 'E'
GROUP BY o.okod, o.onev ORDER BY o.onev;
SELECT DISTINCT o.onev FROM osztaly o JOIN dolgozo d ON d.okod = o.okod
JOIN bersav b ON d.fizetes BETWEEN b.also AND b.felso
WHERE b.kategoria IN ('B', 'C') ORDER BY o.onev;
```

</details>

**Eredeti tananyag:** a 2026. november 18-i `sql_commands.docx` öt dolgozós feladatsora (BitMan). **Kiegészítés:** [Oracle: `TO_DATE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/TO_DATE.html), [W3Schools: SQL GROUP BY](https://www.w3schools.com/sql/sql_groupby.asp).
