# 10. gyakorlat – Normálformák: mikor bontsunk szét egy táblát?

**Időtartam:** 90 perc. **Eszköz:** Oracle APEX, SQL Workshop, elkülönített gyakorlóséma. A SQL-blokkokat sorrendben futtasd. A gyakorlat végére három kérdésre tudsz válaszolni: **Melyik adat melyik táblába való? Össze tudom-e rakni az eredeti adatokat? Mikor éri meg mégis külön eltárolni valamit, amit ki tudnék számolni?**

| Perc | Tevékenység |
| --- | --- |
| 0–10 | Bemelegítés: anomáliák és funkcionális függőségek |
| 10–30 | Egy táblából négy: 1NF, 2NF, 3NF lépésenként |
| 30–55 | Vezetett SQL-labor: felbontás, ellenőrzés és hibás ellenpélda |
| 55–68 | Vezetett mentoros példa: mit kér a BCNF a 3NF-en felül? |
| 68–83 | Denormalizált összesítő és beágyazott JSON-adat |
| 83–90 | Eredmények megbeszélése, kilépőkérdések |

## 0–10 perc – Mi a baj ezzel a táblával?

Képzeld el, hogy a kurzusfelvételeket egyetlen táblázatban kapod meg. **Egy sor egy hallgató egy kurzusfelvétele.** Ez a laborban használt `felvetel_nyers` tábla első három sora:

| Hallgatókód | Hallgató | Kurzuskód | Kurzus | Oktatókód | Oktató | Pont |
| ---: | --- | ---: | --- | ---: | --- | ---: |
| 1 | Anna | 10 | SQL | 7 | Nóra | 70 |
| 1 | Anna | 20 | Modellezés | 8 | Imre | 80 |
| 2 | Béla | 10 | SQL | 7 | Nóra | 90 |

Egy kurzusnak most pontosan egy oktatója van, és ugyanaz a hallgató ugyanazt a kurzust csak egyszer veheti fel.

**Próbáld meg papíron:** át kell írni Nóra nevét, fel kell venni egy új kurzust jelentkező nélkül, majd törölni kell egy másik kurzus utolsó felvételét. Hol akadnál el?

<details>
<summary>Mi történne?</summary>

- **Módosítási anomália:** ha csak az egyik sorban javítod Nóra nevét, a 7-es oktatónak kétféle neve lesz.
- **Beszúrási anomália:** a tábla felvételi sort vár; hallgató nélkül nincs hová beírni az új kurzust.
- **Törlési anomália:** ha az utolsó felvételt törlöd, vele együtt eltűnik a kurzus címe és az is, hogy ki tanítja.

</details>

## 10–30 perc – Normálformák lépésenként

### 1NF – Egy felvétel legyen egy sor

Anna két kurzust vett fel. Ahelyett, hogy egy cellába írnánk, hogy `SQL, Modellezés`, vagy újabb `kurzus1`, `kurzus2`, `kurzus3` oszlopokat nyitnánk, írjunk két sort. Így a harmadik felvételhez nem kell átírni a táblát, és mindegyikhez külön pontszám tartozhat. **A nyers táblánk már 1NF-ben van**, ettől még ismétlődhetnek benne az adatok.

### 2NF – Kell az egész kulcs ehhez az adathoz?

A pontszámhoz tudnod kell, **ki** és **melyik kurzuson** kapta. Anna kódja egyedül kevés (70 vagy 80 pont?), és az SQL kódja is kevés (Anna 70-et, Béla 90-et kapott). A `(hallgato_id, kurzus_id)` pár viszont azonosítja a felvétel sorát. Ez az **összetett kulcs**.

A hallgató nevéhez elég a hallgató kódja, a kurzus címéhez és oktatójának kódjához pedig elég a kurzus kódja. Ez a **funkcionális függőség**: `kurzus_id → kurzus_cim` azt mondja, hogy azonos kurzuskódhoz azonos címnek kell tartoznia, nem azt, hogy a cím alapján is biztosan megtaláljuk a kódot. A függőség a megengedett adatokra vonatkozó szabály, nem pusztán véletlen egyezés a mintában.

**A 2NF-hez** tedd a hallgató nevét a `hallgato` táblába, a kurzus adatait egy kurzustáblába, és a `felvetel` táblában hagyd meg a két kódot és a pontot. A pont a teljes kulcstól függ, a név és a cím nem.

### 3NF – Nem egy másik adat mondja meg az értékét?

A köztes kurzustáblában így gondolkodunk: **kurzuskód → oktatókód → oktatónév**. Az SQL kurzushoz a 7-es oktató tartozik, és a 7-es oktatót hívják Nórának. Ha Nóra két kurzust tanít, a neve mindkét kurzusnál ismétlődne. Ezt nevezzük **tranzitív függőségnek**: a kurzus kódja egy másik adaton, az oktató kódján keresztül mondja meg a nevet. Tedd át az oktató nevét az `oktato` táblába; a `kurzus` táblában az oktatókód marad. Most a név egyszer javítható, a kurzusok pedig ugyanarra a rekordra hivatkoznak.

| Tábla | Egy sora mit mond? | Példasor |
| --- | --- | --- |
| `hallgato` | Az 1-es hallgatót Annának hívják. | `(1, Anna)` |
| `kurzus` | A 10-es kurzus címe SQL, a 7-es oktató tanítja. | `(10, SQL, 7)` |
| `oktato` | A 7-es oktatót Nórának hívják. | `(7, Nóra)` |
| `felvetel` | Az 1-es hallgató 70 pontot kapott a 10-es kurzuson. | `(1, 10, 70)` |

### Dekompozíció – Szétbontottuk. Vissza is tudjuk rakni?

A **dekompozíció** a tábla felbontása kisebb, közös oszlopokkal összekapcsolható táblákra. Anna SQL-pontszáma továbbra is ott van a `felvetel` sorában (`1, 10, 70`). Az `1` alapján visszakereshető Anna neve, a `10` alapján a kurzuscím és az oktató kódja, abból pedig Nóra neve.

- **Veszteségmentes?** Igen, ha a részekből pontosan az eredeti sorokat kapjuk vissza: nem hiányzik és nem keletkezik egyetlen felvétel sem. A példában a `kurzus_id` a kurzustáblában csak egy sorra mutat, ezért a felvételi sor nem sokszorozódik meg.
- **Megőrzi a függőségeket?** Igen, ha az eredeti szabályokat összeillesztés nélkül, a résztáblák szabályaiból is biztosítani tudjuk. Például az `oktato` kulcsa megakadályozza, hogy a 7-es oktatókódhoz két név tartozzon. A két kérdés nem ugyanaz; a mentoros példa megmutatja, miért.

<details>
<summary>Pontosabban: kulcsok, lezárás és a normálformák definíciói</summary>

- **Szuperkulcs:** olyan oszlophalmaz, amely az egész sort meghatározza. **Jelölt kulcs:** olyan szuperkulcs, amelyből egyetlen oszlop sem hagyható el. Az egyik jelölt kulcsot választjuk elsődleges kulcsnak.
- **Lezárás (`X⁺`):** indulj az `X` oszlopokból, és add hozzá mindazt, ami a függőségek alapján meghatározható. Például a kurzus kódjából eljutsz az oktató nevéig, de nem a hallgató nevéig, így a kurzuskód önmagában nem szuperkulcs a nyers táblában.
- **1NF:** ebben a modellben egy cellában egy, az oszlop értéktartományába tartozó érték szerepel, nem ismétlődő csoport vagy külön kezelendő tételek listája.
- **2NF:** a tábla 1NF-ben van, és egyetlen, jelölt kulcsban sem szereplő oszlop sem függ valamely jelölt kulcs puszta részétől.
- **3NF:** minden `X → A` függőségnél, ahol `A` nem része `X`-nek, vagy `X` szuperkulcs, vagy `A` szerepel legalább egy jelölt kulcsban. A kurzustáblás példa a gyakori esetet mutatja, amelyben nincs ilyen kivétel az oktatónévre.
- **BCNF (Boyce–Codd-normálforma):** ugyanilyen függőségnél `X`-nek szuperkulcsnak kell lennie. Nincs kivétel akkor sem, ha `A` jelölt kulcsban szerepel.
- **Két táblára bontás:** a felbontás pontosan akkor veszteségmentes a funkcionális függőségek alapján, ha a közös oszlopok valamelyik résztábla összes oszlopát meghatározzák. A minta visszaillesztése jó próba, de önmagában nem bizonyíték minden megengedett adatra.

</details>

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

**1. Ellenőrizd, hogy a kiinduló adatok betartják-e a szabályokat.** Például az utolsó lekérdezés azt keresi, van-e olyan oktatókód, amelyhez két különböző nevet írtak. Ha a három ellenőrzés bármelyike sort ad, állj meg és tisztázd, melyik adat a helyes.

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

**2. Töltsd fel a négy táblát, és rakd össze a régi nézetet.** A `DISTINCT` miatt Anna neve csak egyszer kerül a `hallgato` táblába, akkor is, ha két felvétele van. A nézet `JOIN`-okkal állítja elő a régi oszlopokat; nem tárolja el újra az ismétlődő neveket.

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

**3. Olvasd le az eredményt.** Az első `MINUS` a hiányzó sorokat keresi, a második a fölösleges vagy hibás sorokat. Mindkettő üres; a nézetben öt sor van. Önmagában az ötös darabszám nem elég: egy hiányzó és egy hamis sor kiolthatná egymást a számlálásban.

**Ellenpélda: nem mindegy, mit tartunk meg.** Képzeld el külön példaként, hogy Nóra két kurzust tanít: Anna csak az SQL-t, Béla csak a Modellezést veszi fel. Ha csak azt tartjuk meg, hogy kik járnak Nórához, és milyen kurzusokat tanít Nóra, már nem tudjuk, melyikük melyik kurzust vette fel. Írd fel, milyen párokat fog előállítani a `JOIN`, majd futtasd a lekérdezést: a `MINUS` csak a kitalált párokat hagyja meg.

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

## 55–68 perc – BCNF: elég a 3NF?

Ez külön példa a kurzus oktatójától: **egy hallgatónak kurzusonként egy mentora van**, és **egy mentor csak egy kurzushoz tartozik**. Egy kurzusnak lehet több mentora, és egy mentor segíthet több hallgatónak is.

| Hallgató | Kurzus | Mentor |
| --- | --- | --- |
| Anna | SQL | M1 |
| Béla | SQL | M1 |
| Anna | Modellezés | M2 |
| Cili | SQL | M3 |

**Mi azonosít egy sort?** A `(hallgato, kurzus)` párból tudjuk a mentort. A `(hallgato, mentor)` párból is megkapjuk az egész sort, mert minden mentorhoz egy kurzus tartozik. Mindkét pár **jelölt kulcs**. Az `M1` önmagában viszont nem azonosít egyetlen sort: Anna és Béla sorában is szerepel.

**Itt válik el a 3NF és a BCNF.** A `(hallgato, kurzus) → mentor` mindkettőben rendben van: a bal oldal kulcs. A `mentor → kurzus` miatt viszont az M1–SQL adat ismétlődik. A 3NF megengedi ezt a függőséget, mert a jobb oldali `kurzus` egy jelölt kulcs része. A BCNF szigorúbb: ha a bal oldal **egy olyan oszlopot határoz meg, amely nincs benne**, akkor az egész sort is meg kell tudnia határozni. Az M1 mentorból a kurzust tudjuk, de a hallgatót nem. Ezért a tábla 3NF-ben van, de BCNF-ben nincs.

**A bontás:** a `MentorKurzus(mentor, kurzus)` táblába egyszer írjuk be, melyik mentor melyik kurzushoz tartozik. A `HallgatoMentor(hallgato, mentor)` táblában marad, hogy ki kinek segít. A közös `mentor` a `MentorKurzus` kulcsa, ezért a bontás veszteségmentes.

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

**Próbáld ki fejben:** a fenti példa alapján M1 és M3 is az SQL kurzushoz tartozik. Felveheted-e Anna meglévő M1-es sora mellé az `(Anna, M3)` sort úgy, hogy egyik résztábla kulcsa se sérüljön?

<details>
<summary>Megoldás: mit veszítünk a bontással?</summary>

Igen, az `(Anna, M3)` új pár, tehát a `HallgatoMentor` kulcsa elfogadja. Összeillesztés után viszont Annának **két mentora lenne SQL-ből**, ami tilos. Ez nem mond ellent a veszteségmentességnek: egy már helyes eredeti táblát vissza tudunk állítani, de a két résztábla saját szabályai nem szűrnek ki minden új, hibás kombinációt. A csak hallgatóra adott `UNIQUE` túl szigorú lenne: Annának lehet külön mentora Modellezésből. Ilyenkor megtarthatjuk a 3NF-sémát, vagy a két táblát együtt vizsgáló külön ellenőrzést tervezhetünk.

</details>

## 68–83 perc – Denormalizálás és N1NF

### Denormalizálás – Megszámoljuk vagy előre eltároljuk?

A kurzuslista minden megnyitásakor kiírjuk, hányan járnak a Modellezésre. A biztos forrás a `felvetel` tábla: most két jelentkezés van benne a 20-as kurzushoz. Két megoldásunk van:

| Megoldás | Mit nyerünk? | Mi az ára? |
| --- | --- | --- |
| Minden megnyitáskor `COUNT(*)` | A számot közvetlenül a felvételekből kapjuk. | Minden megnyitáskor számolunk. |
| A kiszámolt számot külön tároljuk | Megnyitáskor elég kiolvasni az összesítőt. | Ha csak a felvételt írjuk be, a kijelzett szám elavul. |

A második megoldás a **denormalizálás** egyik példája: szándékosan tárolunk egy olyan adatot, amelyet már le tudnánk vezetni. Akkor érdemes megfontolni, ha méréssel igazoltuk, hogy az összesítés lassú, és eldöntöttük, ki, mikor és hogyan frissíti a tárolt számot.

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

**Mielőtt futtatod:** Béla felveszi a Modellezést. Mennyit mutat az összesítő, ha még nem frissítettük? Az APEX kimenetében először ezt látod: **tárolt 2, tényleges 3**. Frissítés után a tárolt szám is **3**. A `ROLLBACK TO proba` mindkét változtatást visszavonja. Ez nem sebességmérés: azt mutatja meg, hogyan csúszhat szét a két érték. Ha a számnak mindig pontosnak kell lennie, a törlésekről és a kurzusváltásokról sem feledkezhetünk meg.

### Kitekintés: beágyazott adatok (N1NF)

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

1. Anna pontszáma és Nóra neve melyik táblába került, és miért?
2. Miért megengedett a `mentor → kurzus` függőség 3NF-ben, és miért nem BCNF-ben? Melyik szabályt kell külön ellenőrizni a bontás után?
3. A kurzuslistán két fő látszik, a jelentkezéseknél viszont három. Melyikből indulnál ki, és mikor érné meg külön tárolni a létszámot?

**Internetes források és továbbolvasás:**

- [Adrienne Watt: Database Design – Normalization](https://opentextbc.ca/dbdesign01/chapter/chapter-12-normalization/) – nyílt tankönyv, iskolai példákkal az 1NF–3NF és a BCNF szemléltetésére.
- [UC Berkeley CS 186: FDs and Normalization](https://cs186berkeley.net/notes/note13/#fds-and-normalization) – a függőségek, kulcsok, lezárás és BCNF pontosabb tárgyalása.
- [IBM Db2: Database design with denormalization](https://www.ibm.com/docs/en/db2-for-zos/13.0.0?topic=design-database-denormalization) – mikor érheti meg a gyorsabb olvasásért az összetettebb frissítés?
- [National University of Singapore – beágyazott relációk](https://www.comp.nus.edu.sg/~lingtw/cs4221/nested.relation.pdf) · [Oracle – `JSON_TABLE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/adjsn/function-JSON_TABLE.html)
