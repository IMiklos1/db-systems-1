# 10. gyakorlat – Dekompozíció, denormalizálás és N1NF

**Időtartam:** 90 perc. **Eszköz:** Oracle APEX, SQL Workshop, elkülönített gyakorlóséma. A példák egymás után futnak. A végére tudd megindokolni a felbontást, ellenőrizd az adatok visszaállíthatóságát, és mérlegeld, mikor érdemes mégis egy számított vagy beágyazott adatot tárolni.

| Perc | Tevékenység |
| --- | --- |
| 0–10 | Bemelegítés: anomáliák és funkcionális függőségek |
| 10–30 | Elmélet: kulcslezárás, normálformák, veszteségmentesség |
| 30–55 | Vezetett SQL-labor: felbontás, ellenőrzés és hibás ellenpélda |
| 55–68 | Önálló tervezési feladat: 3NF vagy BCNF? |
| 68–83 | Denormalizált összesítő és beágyazott JSON-adat |
| 83–90 | Eredmények megbeszélése, kilépőkérdések |

## 0–10 perc – Bemelegítés

A `felvetel_nyers(hallgato_id, hallgato_nev, kurzus_id, kurzus_cim, oktato_id, oktato_nev, pont)` táblában egy sor egy hallgató egy kurzusfelvétele. Egy kurzusnak ebben a modellben egy oktatója van; a hallgató ugyanazt a kurzust egyszer veheti fel. A nevek nem egyediek.

Párban keressetek három hibalehetőséget: mi történik oktatói névváltoztatáskor, ha jelentkező nélkül szeretnénk kurzust rögzíteni, vagy ha töröljük egy kurzus utolsó felvételét? A három jelenség rendre **módosítási, beszúrási és törlési anomália**. Az üzleti szabályok számítanak: attól, hogy a mintaadatokban minden név különböző, még nem következik az egyediség.

## 10–30 perc – A felbontás indoklása

`X → Y` azt jelenti, hogy ha két megengedett sorban az `X` attribútumértékek azonosak, akkor az `Y` értékei is azonosak. A `X⁺` lezárásához indulj `X`-ből, majd ismételten add hozzá a jobb oldalt, ha a bal oldal már benne van. A **szuperkulcs** lezárása az egész sémát adja; a **jelölt kulcs** minimális szuperkulcs.

| Függőség | Indok |
| --- | --- |
| `hallgato_id → hallgato_nev` | Egy azonosítóhoz egy hallgatói név tartozik. |
| `kurzus_id → kurzus_cim, oktato_id` | A kurzus címe és oktatója a kurzustól függ. |
| `oktato_id → oktato_nev` | Az oktató neve nem a kurzus vagy a felvétel adata. |
| `(hallgato_id, kurzus_id) → pont` | A pont az adott felvételhez tartozik. |

A pár lezárása minden oszlopot megad. Egyik tagját sem lehet elhagyni: `hallgato_id⁺` nem tartalmazza a kurzust, `kurzus_id⁺` pedig nem tartalmazza a hallgatót. A `kurzus_id → oktato_nev` tranzitívan következik a második és harmadik sorból.

- **1NF:** az itt használt lapos modellben egy cellában egy, a tartomány szerinti érték áll, nem ismétlődő oszlopcsoport vagy külön kezelendő tételek listája.
- **2NF:** nincs olyan nem kulcsattribútum, amely valamely jelölt kulcs valódi részétől függ. A hallgatónév és a kurzuscím így külön táblába kerül.
- **3NF:** minden nem triviális `X → A` függőségnél vagy `X` szuperkulcs, vagy `A` valamely jelölt kulcs része. A kurzus táblából ezért kivesszük a tranzitívan függő oktatónevet.
- **BCNF:** minden nem triviális függőség bal oldala szuperkulcs. Szigorúbb feltétel, mint a 3NF.

**Veszteségmentesség:** az eredeti reláció vetületeinek természetes illesztése pontosan visszaadja az eredeti sorokat, hamis sorok nélkül. Bináris felbontásnál a közös oszlopoknak funkcionálisan meg kell határozniuk legalább az egyik rész összes oszlopát. Például a `kurzus_id` kulcs a kurzustáblában; az `oktato_id` kulcs az oktatótáblában. A tesztadat csak példa – az általános garanciát a függőség adja.

**Függőségmegőrzés:** a résztáblákra vetített függőségekből illesztés nélkül következnek az eredeti függőségek. A mostani négy üzleti függőség mind ellenőrizhető egy-egy táblában. Általánosan létezik veszteségmentes, függőségmegőrző 3NF-felbontás; egy BCNF-felbontás lehet veszteségmentes úgy is, hogy nem őriz meg minden függőséget.

```mermaid
erDiagram
    oktato ||..o{ kurzus : oktat
    hallgato ||--o{ felvetel : jelentkezik
    kurzus ||--o{ felvetel : szerepel
    oktato {
        integer id PK
        text nev
    }
    hallgato {
        integer id PK
        text nev
    }
    kurzus {
        integer id PK
        text cim
        integer oktato_id FK
    }
    felvetel {
        integer hallgato_id PK, FK
        integer kurzus_id PK, FK
        integer pont
    }
```

## 30–55 perc – SQL-labor: bontás és ellenőrzés

Az APEX-ben válaszd a **SQL Workshop → SQL Scripts** felületet a több utasításból álló blokkokhoz. A blokkokat sorrendben, ugyanabban a sémában futtasd, és az egyes ellenőrző lekérdezések eredményét külön nézd meg.

Először vizsgáld meg a forrást. Az eltérő név ugyanahhoz az azonosítóhoz nem „tisztítható meg” automatikusan `MIN(nev)`-vel: tisztázni kell, melyik a helyes. Állj meg, ha a három ellenőrzés bármelyike sort ad.

```sql
CREATE TABLE felvetel_nyers (
    hallgato_id INTEGER NOT NULL,
    hallgato_nev VARCHAR2(100 CHAR) NOT NULL,
    kurzus_id INTEGER NOT NULL,
    kurzus_cim VARCHAR2(100 CHAR) NOT NULL,
    oktato_id INTEGER NOT NULL,
    oktato_nev VARCHAR2(100 CHAR) NOT NULL,
    pont INTEGER NOT NULL CHECK (pont BETWEEN 0 AND 100),
    PRIMARY KEY (hallgato_id, kurzus_id)
);
INSERT ALL
    INTO felvetel_nyers VALUES (1, 'Anna', 10, 'SQL', 7, 'Nóra', 70)
    INTO felvetel_nyers VALUES (1, 'Anna', 20, 'Modellezés', 8, 'Imre', 80)
    INTO felvetel_nyers VALUES (2, 'Béla', 10, 'SQL', 7, 'Nóra', 90)
    INTO felvetel_nyers VALUES (3, 'Cili', 20, 'Modellezés', 8, 'Imre', 100)
    INTO felvetel_nyers VALUES (3, 'Cili', 10, 'SQL', 7, 'Nóra', 80)
SELECT 1 FROM dual;
COMMIT;

SELECT hallgato_id FROM felvetel_nyers GROUP BY hallgato_id
HAVING COUNT(DISTINCT hallgato_nev) > 1;
SELECT kurzus_id FROM felvetel_nyers GROUP BY kurzus_id
HAVING COUNT(DISTINCT kurzus_cim) > 1 OR COUNT(DISTINCT oktato_id) > 1;
SELECT oktato_id FROM felvetel_nyers GROUP BY oktato_id
HAVING COUNT(DISTINCT oktato_nev) > 1;
```

```mermaid
erDiagram
    felvetel_nyers {
        integer hallgato_id PK
        text hallgato_nev
        integer kurzus_id PK
        text kurzus_cim
        integer oktato_id
        text oktato_nev
        integer pont
    }
```

Készítsd el a szülőtáblákat, majd a felvételeket. A visszaállító nézet a régi lekérdezéseknek adhat átmeneti felületet anélkül, hogy újra eltárolnánk az ismétlődő neveket.

```sql
CREATE TABLE hallgato (id INTEGER PRIMARY KEY, nev VARCHAR2(100 CHAR) NOT NULL);
CREATE TABLE oktato (id INTEGER PRIMARY KEY, nev VARCHAR2(100 CHAR) NOT NULL);
CREATE TABLE kurzus (
    id INTEGER PRIMARY KEY, cim VARCHAR2(100 CHAR) NOT NULL,
    oktato_id INTEGER NOT NULL REFERENCES oktato(id)
);
CREATE TABLE felvetel (
    hallgato_id INTEGER NOT NULL REFERENCES hallgato(id),
    kurzus_id INTEGER NOT NULL REFERENCES kurzus(id),
    pont INTEGER NOT NULL CHECK (pont BETWEEN 0 AND 100),
    PRIMARY KEY (hallgato_id, kurzus_id)
);
INSERT INTO hallgato SELECT DISTINCT hallgato_id, hallgato_nev FROM felvetel_nyers;
INSERT INTO oktato SELECT DISTINCT oktato_id, oktato_nev FROM felvetel_nyers;
INSERT INTO kurzus SELECT DISTINCT kurzus_id, kurzus_cim, oktato_id FROM felvetel_nyers;
INSERT INTO felvetel SELECT hallgato_id, kurzus_id, pont FROM felvetel_nyers;
COMMIT;

CREATE VIEW felvetel_visszaallitva AS
SELECT h.id AS hallgato_id, h.nev AS hallgato_nev, k.id AS kurzus_id,
       k.cim AS kurzus_cim, o.id AS oktato_id, o.nev AS oktato_nev, f.pont
FROM felvetel f
JOIN hallgato h ON h.id = f.hallgato_id
JOIN kurzus k ON k.id = f.kurzus_id
JOIN oktato o ON o.id = k.oktato_id;

SELECT * FROM felvetel_nyers MINUS SELECT * FROM felvetel_visszaallitva;
SELECT * FROM felvetel_visszaallitva MINUS SELECT * FROM felvetel_nyers;
```

**Ellenőrzés:** mindkét `MINUS` üres; a nézetben öt sor van. Egy sima sorszám-összehasonlítással nem vennéd észre, ha egy hiányzó sort egy hibás sor helyettesítene. A `MINUS` halmazművelet; itt az összetett kulcs kizárja a duplikált sorokat. Az idegen kulcsokat az Oracle beszúráskor ellenőrzi. Próbaként egyetlen PL/SQL-blokkban módosítsd egy oktató nevét, kérdezd le a nézetet, majd görgess vissza: egyetlen forrássor módosulna, de minden érintett felvételnél frissülne a megjelenítés.

**Hibás felbontás.** Két külön hallgató két külön kurzust vesz fel, de az oktatójuk azonos. Ha csak `(hallgato, oktato)` és `(kurzus, oktato)` marad, az illesztés nem tudja megkülönböztetni a valódi párokat.

```mermaid
flowchart LR
    H["hallgato_oktato<br/>hallgato, oktato"] ---|"illesztés csak oktato szerint"| K["kurzus_oktato<br/>kurzus, oktato"]
```

```sql
WITH eredeti(hallgato, kurzus, oktato) AS (
    SELECT 'Anna', 'SQL', 'Nóra' FROM dual
    UNION ALL
    SELECT 'Béla', 'Modellezés', 'Nóra' FROM dual
),
hallgato_oktato AS (SELECT DISTINCT hallgato, oktato FROM eredeti),
kurzus_oktato AS (SELECT DISTINCT kurzus, oktato FROM eredeti)
SELECT hallgato, kurzus, oktato
FROM hallgato_oktato JOIN kurzus_oktato USING (oktato)
MINUS
SELECT hallgato, kurzus, oktato FROM eredeti
ORDER BY hallgato;
```

**Várt két hamis sor:** Anna–Modellezés és Béla–SQL. Az `oktato` egyik vetületet sem határozza meg. A példa megmutatja, miért nem jó a hallgató–kurzus párt elhagyni.

## 55–68 perc – Önálló tervezés: 3NF vagy BCNF?

Adott `Mentoral(hallgato, kurzus, mentor)` és pontosan a következő üzleti függőségek: `(hallgato, kurzus) → mentor`, illetve `mentor → kurzus`. Egy mentor csak egy kurzushoz tartozik, de ugyanahhoz a kurzushoz több mentor tartozhat.

```mermaid
erDiagram
    Mentoral {
        code hallgato
        code kurzus
        code mentor
    }
```

1. Keresd meg a jelölt kulcsokat. Döntsd el, hogy a séma 3NF-ben és BCNF-ben van-e.
2. Bontsd fel a BCNF-et sértő függőség alapján. A közös attribútummal igazold a veszteségmentességet.
3. Adj olyan kicsi, a résztáblákban érvényes adatállapotot, amely összekapcsolva megsérti az eredeti `(hallgato, kurzus) → mentor` szabályt. Miért nem oldja meg önmagában egy `UNIQUE` a két új táblában?

<details>
<summary>Ellenőrző megoldás</summary>

A kulcsok `(hallgato, kurzus)` és `(hallgato, mentor)`. A `mentor → kurzus` jobb oldala kulcsattribútum, ezért 3NF-et nem sért, de `mentor` nem szuperkulcs, így BCNF-et sért. A BCNF-felbontás `MentorKurzus(mentor, kurzus)` és `HallgatoMentor(hallgato, mentor)`. A közös `mentor` meghatározza az első részt, tehát a felbontás veszteségmentes.

```mermaid
erDiagram
    MentorKurzus ||--o{ HallgatoMentor : mentor
    MentorKurzus {
        code mentor PK
        code kurzus
    }
    HallgatoMentor {
        code hallgato PK
        code mentor PK, FK
    }
```

`MentorKurzus`: `(M1, SQL)`, `(M2, SQL)`; `HallgatoMentor`: `(Anna, M1)`, `(Anna, M2)`. Mindkét táblában érvényesek a kulcsok, de Annának így két mentora lenne ugyanabban a kurzusban. A csak hallgatóra adott `UNIQUE` túl szigorú lenne: külön kurzusokhoz megengedett külön mentor. Megtartható a 3NF-séma, vagy külön, a két táblát együtt vizsgáló ellenőrzés tervezhető.

</details>

## 68–83 perc – Denormalizálás és N1NF

**Denormalizálás:** szándékosan tárolunk levezethető adatot, például egy költséges összesítés eredményét. Az előnye lehet olcsóbb olvasás; ára a több tárolás, frissítési munka és az eltérés veszélye. Először hasonlítsd össze a normál lekérdezést, nézetet és indexelést. Csak mért igénynél vezess be gyorsítótárat, és határozd meg, ki és mikor frissíti. A lenti két számláló lekérdezés azonnal megmutatja az eltérést; nem teljesítménymérés.

```mermaid
erDiagram
    kurzus ||--o| kurzus_osszesito : gyorsitar
    kurzus_osszesito {
        integer kurzus_id PK, FK
        integer letszam
    }
```

```sql
CREATE TABLE kurzus_osszesito (
    kurzus_id INTEGER PRIMARY KEY REFERENCES kurzus(id),
    letszam INTEGER NOT NULL CHECK (letszam >= 0)
);
INSERT INTO kurzus_osszesito
SELECT k.id, COUNT(f.hallgato_id)
FROM kurzus k LEFT JOIN felvetel f ON f.kurzus_id = k.id
GROUP BY k.id;
COMMIT;

DECLARE
    tarolt INTEGER;
    tenyleges INTEGER;
BEGIN
    SAVEPOINT proba;
    INSERT INTO felvetel VALUES (2, 20, 85);
    SELECT letszam INTO tarolt FROM kurzus_osszesito WHERE kurzus_id = 20;
    SELECT COUNT(*) INTO tenyleges FROM felvetel WHERE kurzus_id = 20;
    DBMS_OUTPUT.PUT_LINE('Tárolt: ' || tarolt || ', tényleges: ' || tenyleges);

    UPDATE kurzus_osszesito SET letszam = tenyleges WHERE kurzus_id = 20;
    SELECT letszam INTO tarolt FROM kurzus_osszesito WHERE kurzus_id = 20;
    DBMS_OUTPUT.PUT_LINE('Frissített: ' || tarolt);
    ROLLBACK TO proba;
END;
/
```

Kurzus `20`: a `DBMS_OUTPUT`-ban a tárolt, tényleges és frissített érték rendre **2, 3, 3**. A `ROLLBACK TO proba` a felvételt és az összesítő frissítését is visszavonja. Gyakorlati döntés: kell-e azonnali frissesség, vagy az összesítés késhet? Az előbbihez a teljes írási útvonalat (beszúrás, törlés, kurzusváltás) kell lefedni.

**N1NF / NF² (nem első normálformájú, beágyazott modell):** egy attribútum értéke akár egy belső reláció is lehet. Például egy kurzussor tartalmazhat egy `Felvételek(hallgato_id, pont)` résztáblát. Az Oracle-ben a `JSON_TABLE` segítségével bonthatjuk sorokra az ezt szemléltető JSON-tömböt. A tömb **nem** formális NF²-reláció: rendezett, az ismétlődés megengedett, és nincs elemenkénti idegenkulcs-szabály.

```mermaid
flowchart LR
    K["Kurzus<br/>id, cím"] -->|"beágyazott attribútum"| F["Felvételek<br/>hallgato_id, pont"]
```

```sql
WITH kurzus_export(id, cim, felvetelek) AS (
    SELECT 10, 'SQL', '[{"hallgato_id":1,"pont":70},{"hallgato_id":2,"pont":90}]' FROM dual
    UNION ALL
    SELECT 20, 'Modellezés', '[]' FROM dual
)
SELECT k.id, k.cim, f.hallgato_id, f.pont
FROM kurzus_export k
LEFT JOIN JSON_TABLE(k.felvetelek, '$[*]' COLUMNS (
    hallgato_id NUMBER PATH '$.hallgato_id',
    pont NUMBER PATH '$.pont'
)) f ON 1 = 1
ORDER BY k.id, f.hallgato_id;
```

A `LEFT JOIN` az üres tömbű kurzust is kiírja, `NULL` hallgatóval és ponttal. Cseréld belső illesztésre, majd add meg ugyanazt a hallgatót kétszer a tömbben. Mi változik? **Döntési feladat:** írjatok egy érvet a normalizált törzsadat és egyet a JSON-os export mellett.

<details>
<summary>Ellenőrzési segítség</summary>

Belső illesztésnél a 20-as kurzus eltűnik. A megismételt tömbelem egy további találatot ad; a JSON-szerkezet nem érvényesíti a normalizált `felvetel` összetett kulcsát. A jelentkezések törzsadata maradjon a relációs táblákban, ha adatbázis-kényszerekkel akarjuk megvédeni; a beágyazott tömb kényelmes lehet egy kurzus adatainak továbbításához.

</details>

## 83–90 perc – Kilépőkérdések

1. Mi a különbség a veszteségmentesség és a függőségmegőrzés között? Magyarázd meg az egyik példával.
2. Miből látszik, hogy a tárolt létszám elavult? Mitől lesz a frissítése megbízható?
3. Hol tárolnád a kurzusfelvételeket, ha kell egyediség, idegen kulcs és gyakori keresés hallgató szerint? Mikor választanál inkább JSON-os megjelenítést?

**Internetes források:** [University of Virginia – 3NF, BCNF és a felbontás tulajdonságai](https://www.cs.virginia.edu/~up3f/cs4750/slides/4750meet10-11-3NF-BCNF.pdf), [National University of Singapore – beágyazott relációk](https://www.comp.nus.edu.sg/~lingtw/cs4221/nested.relation.pdf), [Oracle – `JSON_TABLE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/adjsn/function-JSON_TABLE.html).
