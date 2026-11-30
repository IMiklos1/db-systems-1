# 7. gyakorlat – SQL DDL és DML: dolgozók és osztályok

**Dátum:** 2026. november 11.  
**Cél:** táblák és megszorítások létrehozása, mintarekordok beszúrása, hiányzó adatok pótlása, táblák összekapcsolása.

## 1. Szerkezet és kezdeti adatok

A DDL a szerkezetet (`CREATE TABLE`, `ALTER TABLE`), a DML az adatokat módosítja (`INSERT`, `UPDATE`, `DELETE`). A példa SQLite-hoz készült; az Oracle diasor eltérő típusjelöléseit nem kell átvenni.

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
| Szöveg, szám, időpont | Oracle-ben például `CHAR`/`VARCHAR2`, `NUMBER(p,s)`, `DATE`/`TIMESTAMP`; SQLite-ban a példák `TEXT`, `INTEGER` vagy `REAL` oszlopokat használnak. A SQLite ISO-dátumpéldái `TEXT` értékek. |
| `PRIMARY KEY`, `UNIQUE` | Az elsődleges kulcs azonosít; más üzleti egyediséget külön `UNIQUE` fejezhet ki. Összetett kulcsnál az oszlopok kombinációja azonosít. |
| `NOT NULL`, `CHECK`, `DEFAULT` | Kötelezőség, feltételes ellenőrzés és alapérték. A `CHECK (fizetes >= 0)` mellé `NOT NULL` is kell, ha a hiányzó fizetés nem megengedett. |
| `REFERENCES` | Csak létező szülőre mutasson az érték. `1:1` esetén az idegen kulcs mellé `UNIQUE`, `N:M` esetén kapcsolótábla szükséges. |
| Nézet és index | `CREATE VIEW ... AS SELECT ...` elment egy lekérdezésdefiníciót. A `CREATE INDEX ... ON ...` segítheti a keresést, de helyet és karbantartást igényel. |

Oracle-ben táblaváltoztatáskor léteznek `MODIFY`, `ADD CONSTRAINT`, `DROP CONSTRAINT`, `DROP PRIMARY KEY` és `COMMENT ON COLUMN` alakok; a kényszereket a `USER_CONSTRAINTS` katalógusnézetből lehet lekérdezni. A `DESC` az Oracle kliensének parancsa. SQLite-ban a `.schema` és `PRAGMA table_info(...)` használható a szerkezethez, a `PRAGMA foreign_key_list(...)` a hivatkozásokhoz. Már létező oszlop kényszerének megváltoztatása gyakran táblamásolást igényel. A `DROP TABLE` a szerkezetet és az adatokat is megszünteti; előbb ellenőrizd a függő idegen kulcsokat. Az Oracle-nél egy `DATE '2018-10-31'` literál vagy explicit `TO_DATE`-maszk függetlenebb a munkamenet implicit dátumformátumától.

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE dolgozo (
    dkod INTEGER PRIMARY KEY,
    nev TEXT NOT NULL,
    munkakor TEXT,
    szul_ido TEXT,
    fizetes INTEGER DEFAULT 300000
);

CREATE TABLE osztaly (
    okod INTEGER PRIMARY KEY,
    nev TEXT NOT NULL,
    varos TEXT NOT NULL
);

PRAGMA table_info('dolgozo');

INSERT INTO dolgozo VALUES
    (1, 'Dolgozó 1', 'elemző', '1998-07-20', 500000),
    (2, 'Dolgozó 2', 'elemző', NULL, 500000),
    (4, 'Dolgozó 4', 'informatikus', '2000-03-13', 600000),
    (5, 'Dolgozó 5', 'informatikus', '1988-07-30', 600000),
    (6, 'Dolgozó 6', 'értékesítő', '1990-02-25', NULL),
    (7, 'Dolgozó 7', 'értékesítő', '1975-05-02', 400000);
INSERT INTO dolgozo (dkod, nev) VALUES (3, 'Dolgozó 3');
INSERT INTO dolgozo (dkod, nev, munkakor, szul_ido)
VALUES (8, 'Dolgozó 8', 'adminisztrátor', '1984-06-19');

INSERT INTO osztaly VALUES
    (10, 'Fejlesztés', 'Miskolc'),
    (20, 'Termelés', 'Miskolc'),
    (30, 'Értékesítés', 'Budapest'),
    (40, 'Kutatás', 'Eger');
```

A kihagyott `fizetes` oszlop a `DEFAULT` értéket kapja, az explicit `NULL` nem. Nézd meg a különbséget, mielőtt végrehajtod a frissítést.

```mermaid
erDiagram
    dolgozo {
        integer dkod PK
        text nev
        text munkakor
        text szul_ido
        integer fizetes "DEFAULT 300000"
    }
    osztaly {
        integer okod PK
        text nev
        text varos
    }
```

## 2. Módosítás és idegen kulcs

Az `ALTER TABLE` után az `osztaly` és a `dolgozo` között megjelenik a hivatkozás. A `telefonszam` és a projekttáblák kapcsolataival bővített sémát a 4. szakasz ábrája mutatja.

```sql
UPDATE dolgozo SET fizetes = 400000 WHERE fizetes IS NULL;
UPDATE dolgozo SET munkakor = 'adminisztrátor' WHERE munkakor IS NULL;
UPDATE dolgozo SET szul_ido = '1994-10-20' WHERE szul_ido IS NULL;

ALTER TABLE dolgozo ADD COLUMN okod INTEGER REFERENCES osztaly(okod);
UPDATE dolgozo SET okod = 10 WHERE dkod IN (1, 2);

UPDATE dolgozo SET okod = 20
WHERE dkod IN (
    SELECT dkod FROM dolgozo WHERE okod IS NULL ORDER BY dkod LIMIT 2
);
UPDATE dolgozo SET okod = 30
WHERE dkod IN (
    SELECT dkod FROM dolgozo WHERE okod IS NULL ORDER BY dkod LIMIT 2
);
UPDATE dolgozo SET okod = 40 WHERE okod IS NULL;
```

Az SQLite nem támogatja a forrásban szereplő külön `ALTER TABLE ... ADD FOREIGN KEY` alakot. Egy új, alapértelmezésben `NULL` oszlop viszont hozzáadható oszlopszintű `REFERENCES` megkötéssel. Az `ORDER BY` azért kell, hogy a „két legfelső” sor kiválasztása egyértelmű legyen.

## 3. Lekérdezések és többértékű attribútum

```sql
SELECT d.nev AS dolgozo, o.nev AS osztaly
FROM dolgozo AS d JOIN osztaly AS o USING (okod)
WHERE o.varos = 'Miskolc'
ORDER BY d.dkod;

CREATE TABLE telefonszam (
    dkod INTEGER NOT NULL REFERENCES dolgozo(dkod),
    szam TEXT NOT NULL,
    PRIMARY KEY (dkod, szam)
);

INSERT INTO telefonszam VALUES
    (1, '10-0106'), (1, '80-0100'),
    (2, '90-0202'), (2, '50-0206'),
    (3, '50-0303'), (4, '10-0406'),
    (5, '31-0503'), (5, '70-0500');

SELECT d.nev, t.szam
FROM dolgozo AS d JOIN telefonszam AS t USING (dkod)
ORDER BY d.dkod, t.szam;
```

**Ellenőrzés:** a miskolci lista 4 dolgozót adjon. A telefonos lista 8 soros legyen; az 1-es dolgozó kétszer szerepel. Próbálj 99-es osztálykódot megadni egy dolgozónak: bekapcsolt idegenkulcs-ellenőrzéssel hibát kell kapnod.

## 4. Projektek és a teljes órai feladatsor folytatása

```mermaid
erDiagram
    osztaly |o..o{ dolgozo : foglalkoztat
    dolgozo ||--o{ telefonszam : megad
    dolgozo ||--o{ dolgozik : reszt_vesz
    projekt ||--o{ dolgozik : fogad
    osztaly {
        integer okod PK
        text nev
        text varos
    }
    dolgozo {
        integer dkod PK
        text nev
        text munkakor
        text szul_ido
        integer fizetes
        integer okod FK "NULL megengedett"
    }
    telefonszam {
        integer dkod PK, FK
        text szam PK
    }
    projekt {
        integer pkod PK
        text nev
        text kezdet
        text veg
    }
    dolgozik {
        integer dkod PK, FK
        integer pkod PK, FK
    }
```

```sql
CREATE TABLE projekt (
    pkod INTEGER PRIMARY KEY,
    nev TEXT NOT NULL,
    kezdet TEXT NOT NULL,
    veg TEXT,
    CHECK (veg >= kezdet)
);
CREATE TABLE dolgozik (
    dkod INTEGER NOT NULL REFERENCES dolgozo(dkod),
    pkod INTEGER NOT NULL REFERENCES projekt(pkod),
    PRIMARY KEY (dkod, pkod)
);
INSERT INTO projekt VALUES
    (101, 'Háromértékű bit', '2010-07-01', '2015-12-31'),
    (102, 'Instant sör', '2020-03-01', NULL),
    (103, 'Nokiásdoboz', '2012-04-01', NULL),
    (104, 'Napelemes padlószőnyeg', '2019-09-19', '2022-09-19');
INSERT INTO dolgozik VALUES
    (1, 101), (1, 103), (2, 102), (2, 103), (4, 103), (5, 104),
    (5, 103), (6, 103), (7, 102), (7, 103), (7, 104);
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
FROM dolgozo AS d
JOIN osztaly AS o USING (okod)
JOIN dolgozik AS dp USING (dkod)
JOIN projekt AS p USING (pkod)
LEFT JOIN telefonszam AS t USING (dkod)
WHERE p.kezdet = '2012-04-01' AND o.nev = 'Termelés'
  AND t.szam IS NOT NULL;
```

A dátumos feladat eredménye a 4-es dolgozó `10-0406` száma. Az Instant sör feladatban a 2-es dolgozó felel meg. A telefon nélküli dolgozók: 6, 7 és 8; a körzet- és végződésfeltételt az 1-es, 2-es és 4-es teljesíti. A 7-es dolgozó a 102-es, 103-as és 104-es projektben szerepel. A Kutatásból csak a 7-esnek van projekttagsága.

</details>

## 5. DDL-próba: nézet, index, függőség

Futtasd a 7. gyakorlat adatain. A nézet elrejti a kapcsolás részleteit, de nem másolja át az eredmény sorait. Az index az osztálykód szerinti keresést és a szülőre mutató sorok megtalálását segítheti; az idegen kulcs ettől függetlenül ellenőrzi a hivatkozást.

```sql
CREATE VIEW miskolci_dolgozok AS
SELECT d.dkod, d.nev AS dolgozo, o.nev AS osztaly
FROM dolgozo AS d JOIN osztaly AS o USING (okod)
WHERE o.varos = 'Miskolc';
CREATE INDEX dolgozo_osztaly_idx ON dolgozo (okod);

SELECT * FROM miskolci_dolgozok ORDER BY dkod;
EXPLAIN QUERY PLAN SELECT * FROM dolgozo WHERE okod = 20;
PRAGMA foreign_key_list('dolgozo');
```

Vizsgáld meg külön gyakorló adatbázisban, mi történik, ha egy hivatkozott osztályt törölnél. Az alapértelmezett idegenkulcs-szabály nem törli automatikusan a dolgozókat. A `CASCADE` a sorokra vonatkozó referenciális művelet; Oracle-ben a `DROP TABLE ... CASCADE CONSTRAINTS` ezzel szemben a táblára mutató megkötéseket szünteti meg a tábla eldobásakor. A két műveletet ne keverd össze.

**Eredeti tananyag:** `20_AB1Lev_E5_SQL.pdf` (BitMan, E5, 1–65. dia), valamint az órai `sql_commands.docx` dolgozó–osztály–projekt feladatai. **További olvasás:** [SQLite: idegen kulcsok](https://www.sqlite.org/foreignkeys.html), [SQLite: ALTER TABLE](https://www.sqlite.org/lang_altertable.html), [W3Schools: SQL parancs-összefoglaló](https://www.w3schools.com/sql/sql_quickref.asp).
