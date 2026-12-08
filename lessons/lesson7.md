# 7. gyakorlat – SQL DDL és DML: dolgozók és osztályok

**Dátum:** 2026. november 11.  
**Cél:** táblák és megszorítások létrehozása, mintarekordok beszúrása, hiányzó adatok pótlása, táblák összekapcsolása.

## 1. Szerkezet és kezdeti adatok

A DDL a szerkezetet (`CREATE TABLE`, `ALTER TABLE`), a DML az adatokat módosítja (`INSERT`, `UPDATE`, `DELETE`). A példák Oracle Database 19c szintaxisát használják.

Az APEX-ben válaszd a **SQL Workshop → SQL Scripts** menüpontot, és a több utasítást tartalmazó SQL-blokkokat futtasd sorkövetően, szakaszonként. Egyetlen utasítást a **SQL Commands** felületen is futtathatsz. Olyan gyakorlósémát válassz, ahol az itt létrehozott objektumnevek még szabadok. A létrehozó és adatbetöltő blokkokat csak egyszer futtasd; ellenőrzéshez a `SELECT` utasításokat ismételd. Az Oracle DDL implicit véglegesítést okoz, ezért ne futtass DDL-t visszavonni kívánt módosítások közben.

| SQL-részterület | Szerep | Példák |
| --- | --- | --- |
| DDL | Adatbázis-objektumok szerkezete | `CREATE`, `ALTER`, `DROP` |
| DML | Sorok rögzítése és változtatása | `INSERT`, `UPDATE`, `DELETE` |
| DQL | Adatok lekérdezése | `SELECT` |
| DCL | Jogosultságok kezelése, ha a rendszer támogatja | `GRANT`, `REVOKE` |
| Tranzakcióvezérlés | Változtatások jóváhagyása vagy visszavonása | `COMMIT`, `ROLLBACK` |

Az SQL deklaratív: az eredményt vagy módosítást írjuk le, nem a bejárás lépéseit. A szabvány mellett rendszerenként eltérő funkciók alakultak ki. A kulcsszavak kis- és nagybetűi nem számítanak (az értékek és az idézett azonosítók más szabályokat követhetnek). Karakterlánchoz aposztróf kell: `'Miskolc'`. Az utasításokat pontosvessző választja el, a `--` egysoros megjegyzést indít. Egy `INSERT` megadhat teljes sort vagy név szerint kiválasztott oszlopokat, illetve `INSERT INTO ... SELECT ...` alakban egy lekérdezés eredményét.

| Fogalom | Jelentés és dialektus |
| --- | --- |
| Szöveg, szám, időpont | `CHAR`/`VARCHAR2`, `NUMBER(p,s)`, `DATE`/`TIMESTAMP`. Az Oracle `DATE` az időpontot másodperc pontossággal tárolja; a `DATE '2018-10-31'` literál éjfélt jelöl. |
| `PRIMARY KEY`, `UNIQUE` | Az elsődleges kulcs azonosít; más üzleti egyediséget külön `UNIQUE` fejezhet ki. Összetett kulcsnál az oszlopok kombinációja azonosít. |
| `NOT NULL`, `CHECK`, `DEFAULT` | Kötelezőség, feltételes ellenőrzés és alapérték. A `CHECK (fizetes >= 0)` mellé `NOT NULL` is kell, ha a hiányzó fizetés nem megengedett. |
| `REFERENCES` | Csak létező szülőre mutasson az érték. `1:1` esetén az idegen kulcs mellé `UNIQUE`, `N:M` esetén kapcsolótábla szükséges. |
| Nézet és index | `CREATE VIEW ... AS SELECT ...` elment egy lekérdezésdefiníciót. A `CREATE INDEX ... ON ...` segítheti a keresést, de helyet és karbantartást igényel. |

Táblaváltoztatáskor használható az `ALTER TABLE` utasítás `MODIFY`, `ADD CONSTRAINT`, `DROP CONSTRAINT` és `DROP PRIMARY KEY` alakja; oszlophoz a külön `COMMENT ON COLUMN` utasítással adható megjegyzés. A szerkezetet az APEX **Object Browser** felületén vagy a `USER_TAB_COLUMNS` és `USER_CONSTRAINTS` katalógusnézetekben ellenőrizheted. A `DROP TABLE` a szerkezetet és az adatokat is megszünteti; előbb ellenőrizd a függő idegen kulcsokat. Dátumhoz használj `DATE '2018-10-31'` literált vagy explicit `TO_DATE`-maszkot, hogy a bevitel ne függjön a munkamenet alapértelmezett dátumformátumától.

```sql
CREATE TABLE dolgozo (
    dkod NUMBER(10) PRIMARY KEY,
    nev VARCHAR2(100 CHAR) NOT NULL,
    munkakor VARCHAR2(100 CHAR),
    szul_ido DATE,
    fizetes NUMBER(10) DEFAULT 300000
);

CREATE TABLE osztaly (
    okod NUMBER(10) PRIMARY KEY,
    nev VARCHAR2(100 CHAR) NOT NULL,
    varos VARCHAR2(100 CHAR) NOT NULL
);

SELECT column_name, data_type, nullable
FROM user_tab_columns
WHERE table_name = 'DOLGOZO'
ORDER BY column_id;

INSERT INTO dolgozo VALUES (1, 'Dolgozó 1', 'elemző', DATE '1998-07-20', 500000);
INSERT INTO dolgozo VALUES (2, 'Dolgozó 2', 'elemző', NULL, 500000);
INSERT INTO dolgozo VALUES (4, 'Dolgozó 4', 'informatikus', DATE '2000-03-13', 600000);
INSERT INTO dolgozo VALUES (5, 'Dolgozó 5', 'informatikus', DATE '1988-07-30', 600000);
INSERT INTO dolgozo VALUES (6, 'Dolgozó 6', 'értékesítő', DATE '1990-02-25', NULL);
INSERT INTO dolgozo VALUES (7, 'Dolgozó 7', 'értékesítő', DATE '1975-05-02', 400000);
INSERT INTO dolgozo (dkod, nev) VALUES (3, 'Dolgozó 3');
INSERT INTO dolgozo (dkod, nev, munkakor, szul_ido)
VALUES (8, 'Dolgozó 8', 'adminisztrátor', DATE '1984-06-19');

INSERT INTO osztaly VALUES (10, 'Fejlesztés', 'Miskolc');
INSERT INTO osztaly VALUES (20, 'Termelés', 'Miskolc');
INSERT INTO osztaly VALUES (30, 'Értékesítés', 'Budapest');
INSERT INTO osztaly VALUES (40, 'Kutatás', 'Eger');
COMMIT;

SELECT dkod, fizetes FROM dolgozo WHERE dkod IN (3, 6, 8) ORDER BY dkod;
```

A kihagyott `fizetes` oszlop a `DEFAULT` értéket kapja (3 és 8: `300000`), az explicit `NULL` nem (6). Nézd meg a különbséget, mielőtt végrehajtod a frissítést.

```mermaid
erDiagram
    dolgozo {
        number dkod PK
        varchar2 nev
        varchar2 munkakor
        date szul_ido
        number fizetes "DEFAULT 300000"
    }
    osztaly {
        number okod PK
        varchar2 nev
        varchar2 varos
    }
```

## 2. Módosítás és idegen kulcs

Az `ALTER TABLE` után az `osztaly` és a `dolgozo` között megjelenik a hivatkozás. A `telefonszam` és a projekttáblák kapcsolataival bővített sémát a 4. szakasz ábrája mutatja.

```sql
UPDATE dolgozo SET fizetes = 400000 WHERE fizetes IS NULL;
UPDATE dolgozo SET munkakor = 'adminisztrátor' WHERE munkakor IS NULL;
UPDATE dolgozo SET szul_ido = DATE '1994-10-20' WHERE szul_ido IS NULL;
COMMIT;

ALTER TABLE dolgozo ADD (okod NUMBER(10));
ALTER TABLE dolgozo ADD CONSTRAINT dolgozo_osztaly_fk
    FOREIGN KEY (okod) REFERENCES osztaly(okod);
UPDATE dolgozo SET okod = 10 WHERE dkod IN (1, 2);

UPDATE dolgozo SET okod = 20
WHERE dkod IN (
    SELECT dkod FROM dolgozo WHERE okod IS NULL ORDER BY dkod FETCH FIRST 2 ROWS ONLY
);
UPDATE dolgozo SET okod = 30
WHERE dkod IN (
    SELECT dkod FROM dolgozo WHERE okod IS NULL ORDER BY dkod FETCH FIRST 2 ROWS ONLY
);
UPDATE dolgozo SET okod = 40 WHERE okod IS NULL;
COMMIT;
```

Az új `okod` kezdetben minden dolgozónál `NULL`, amit az idegen kulcs megenged. Az `ORDER BY dkod` teszi egyértelművé, hogy a `FETCH FIRST 2 ROWS ONLY` mindig a még be nem osztott két legkisebb kódú dolgozót választja. A végén a 10-es osztályhoz az 1–2., a 20-ashoz a 3–4., a 30-ashoz az 5–6., a 40-eshez a 7–8. dolgozó tartozik.

## 3. Lekérdezések és többértékű attribútum

```sql
SELECT d.nev AS dolgozo, o.nev AS osztaly
FROM dolgozo d JOIN osztaly o ON o.okod = d.okod
WHERE o.varos = 'Miskolc'
ORDER BY d.dkod;

CREATE TABLE telefonszam (
    dkod NUMBER(10) NOT NULL REFERENCES dolgozo(dkod),
    szam VARCHAR2(20 CHAR) NOT NULL,
    PRIMARY KEY (dkod, szam)
);

INSERT INTO telefonszam VALUES (1, '10-0106');
INSERT INTO telefonszam VALUES (1, '80-0100');
INSERT INTO telefonszam VALUES (2, '90-0202');
INSERT INTO telefonszam VALUES (2, '50-0206');
INSERT INTO telefonszam VALUES (3, '50-0303');
INSERT INTO telefonszam VALUES (4, '10-0406');
INSERT INTO telefonszam VALUES (5, '31-0503');
INSERT INTO telefonszam VALUES (5, '70-0500');
COMMIT;

SELECT d.nev, t.szam
FROM dolgozo d JOIN telefonszam t ON t.dkod = d.dkod
ORDER BY d.dkod, t.szam;
```

**Ellenőrzés:** a miskolci lista 4 dolgozót adjon. A telefonos lista 8 soros legyen; az 1-es dolgozó kétszer szerepel. Külön, a **SQL Commands** felületen próbáld ki: `UPDATE dolgozo SET okod = 99 WHERE dkod = 1;`. Az idegen kulcs miatt `ORA-02291` hibát kell kapnod; a sor változatlan marad.

## 4. Projektek és a teljes órai feladatsor folytatása

```mermaid
erDiagram
    osztaly |o..o{ dolgozo : foglalkoztat
    dolgozo ||--o{ telefonszam : megad
    dolgozo ||--o{ dolgozik : reszt_vesz
    projekt ||--o{ dolgozik : fogad
    osztaly {
        number okod PK
        varchar2 nev
        varchar2 varos
    }
    dolgozo {
        number dkod PK
        varchar2 nev
        varchar2 munkakor
        date szul_ido
        number fizetes
        number okod FK "NULL megengedett"
    }
    telefonszam {
        number dkod PK, FK
        varchar2 szam PK
    }
    projekt {
        number pkod PK
        varchar2 nev
        date kezdet
        date veg
    }
    dolgozik {
        number dkod PK, FK
        number pkod PK, FK
    }
```

```sql
CREATE TABLE projekt (
    pkod NUMBER(10) PRIMARY KEY,
    nev VARCHAR2(100 CHAR) NOT NULL,
    kezdet DATE NOT NULL,
    veg DATE,
    CHECK (veg >= kezdet)
);
CREATE TABLE dolgozik (
    dkod NUMBER(10) NOT NULL REFERENCES dolgozo(dkod),
    pkod NUMBER(10) NOT NULL REFERENCES projekt(pkod),
    PRIMARY KEY (dkod, pkod)
);
INSERT INTO projekt VALUES (101, 'Háromértékű bit', DATE '2010-07-01', DATE '2015-12-31');
INSERT INTO projekt VALUES (102, 'Instant sör', DATE '2020-03-01', NULL);
INSERT INTO projekt VALUES (103, 'Nokiásdoboz', DATE '2012-04-01', NULL);
INSERT INTO projekt VALUES (104, 'Napelemes padlószőnyeg', DATE '2019-09-19', DATE '2022-09-19');
INSERT INTO dolgozik VALUES (1, 101);
INSERT INTO dolgozik VALUES (1, 103);
INSERT INTO dolgozik VALUES (2, 102);
INSERT INTO dolgozik VALUES (2, 103);
INSERT INTO dolgozik VALUES (4, 103);
INSERT INTO dolgozik VALUES (5, 104);
INSERT INTO dolgozik VALUES (5, 103);
INSERT INTO dolgozik VALUES (6, 103);
INSERT INTO dolgozik VALUES (7, 102);
INSERT INTO dolgozik VALUES (7, 103);
INSERT INTO dolgozik VALUES (7, 104);
COMMIT;
```

Egy dolgozó több projektben is részt vehet, egy projektnek több résztvevője lehet. A két kulcs együtt azonosítja a tagságot; az ismételt tagságnak hibát kell adnia. Az órai feladatok sorrendjében:

1. Listázd az összes dolgozó–osztály párost, majd csak a Kutatás, végül csak a miskolci osztályok dolgozóit. A feltételek rendre elhagyhatók, `o.nev = 'Kutatás'`, illetve `o.varos = 'Miskolc'`.
2. Keresd a telefon nélkülieket: `NOT EXISTS` a `telefonszam` táblán. Keresd azokat is, akiknek 10-es vagy 50-es körzetű, 6-ra végződő száma van. A név ne ismétlődjön; a telefonszám feltétele `(szam LIKE '10-%6' OR szam LIKE '50-%6')`.
3. Listázd a Nokiásdoboz résztvevőit, majd fordítva: keresd a 7-es azonosítójú dolgozó projektjeit. Mindkét irányban a `dolgozik` táblán át kapcsolj.
4. Add meg a budapesti osztályon dolgozók nevét és telefonszámát. A város az `osztaly` mezője; a telefonnal rendelkezőket belső illesztéssel kapod.
5. Add meg a 2012. április 1-jén indult projekt termeléses résztvevőit és telefonszámaikat. Ehhez egyszerre szükséges a dátum és az osztály neve.
6. Keresd az Instant sör résztvevői közül a 90-es körzetű számmal rendelkezőket.
7. Listázd a Kutatás osztály dolgozóinak nevét és a hozzájuk tartozó projektneveket.

<details>
<summary>Ellenőrző megoldás a többtáblás feladatokra</summary>

```sql
SELECT d.dkod, d.nev, o.nev AS osztaly, o.varos,
       p.nev AS projekt, p.kezdet, t.szam
FROM dolgozo d
JOIN osztaly o ON o.okod = d.okod
JOIN dolgozik dp ON dp.dkod = d.dkod
JOIN projekt p ON p.pkod = dp.pkod
LEFT JOIN telefonszam t ON t.dkod = d.dkod
WHERE p.kezdet = DATE '2012-04-01' AND o.nev = 'Termelés'
  AND t.szam IS NOT NULL;
```

A dátumos feladat eredménye a 4-es dolgozó `10-0406` száma. Az Instant sör feladatban a 2-es dolgozó felel meg. A telefon nélküli dolgozók: 6, 7 és 8; a körzet- és végződésfeltételt az 1-es, 2-es és 4-es teljesíti. A 7-es dolgozó a 102-es, 103-as és 104-es projektben szerepel. A Kutatásból csak a 7-esnek van projekttagsága.

</details>

## 5. DDL-próba: nézet, index, függőség

Futtasd a 7. gyakorlat adatain. A nézet elrejti a kapcsolás részleteit, de nem másolja át az eredmény sorait. Az index az osztálykód szerinti keresést és a szülőre mutató sorok megtalálását segítheti; az idegen kulcs ettől függetlenül ellenőrzi a hivatkozást.

```sql
CREATE VIEW miskolci_dolgozok AS
SELECT d.dkod, d.nev AS dolgozo, o.nev AS osztaly
FROM dolgozo d JOIN osztaly o ON o.okod = d.okod
WHERE o.varos = 'Miskolc';
CREATE INDEX dolgozo_osztaly_idx ON dolgozo (okod);

SELECT * FROM miskolci_dolgozok ORDER BY dkod;

EXPLAIN PLAN SET STATEMENT_ID = 'L7_DOLGOZO_OSZTALY' FOR
SELECT * FROM dolgozo WHERE okod = 20;
SELECT plan_table_output
FROM TABLE(DBMS_XPLAN.DISPLAY('PLAN_TABLE', 'L7_DOLGOZO_OSZTALY', 'BASIC'));

SELECT fk.constraint_name, fc.column_name, pk.table_name AS szulo_tabla,
       fk.delete_rule, fk.status
FROM user_constraints fk
JOIN user_cons_columns fc ON fc.constraint_name = fk.constraint_name
JOIN user_constraints pk ON pk.constraint_name = fk.r_constraint_name
WHERE fk.table_name = 'DOLGOZO' AND fk.constraint_type = 'R';
```

Az `EXPLAIN PLAN` és a `DBMS_XPLAN.DISPLAY` lekérdezés ugyanabban a szkriptfutásban legyen. A terv becslés; ilyen kis táblán az optimalizáló az index ellenére is választhat teljes táblabeolvasást. A katalógusban a `DOLGOZO_OSZTALY_FK` megkötésnél `OSZTALY` a szülőtábla, a törlési szabály `NO ACTION`.

Külön próbáld ki a gyakorlósémában: `DELETE FROM osztaly WHERE okod = 10;`. A hivatkozó dolgozók miatt `ORA-02292` hibát kapsz, és az osztály megmarad. Az `ON DELETE CASCADE` a sorokra vonatkozó referenciális művelet; a `DROP TABLE ... CASCADE CONSTRAINTS` ezzel szemben a táblára mutató megkötéseket szünteti meg a tábla eldobásakor.

**Eredeti tananyag:** `20_AB1Lev_E5_SQL.pdf` (BitMan, E5, 1–65. dia), valamint az órai `sql_commands.docx` dolgozó–osztály–projekt feladatai. **További olvasás:** [Oracle 19c: megszorítások](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/constraint.html), [Oracle 19c: ALTER TABLE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-TABLE.html), [Oracle 19c: EXPLAIN PLAN](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/EXPLAIN-PLAN.html).
