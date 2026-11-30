# 9. gyakorlat – SQL: külső illesztések és összetett lekérdezések

**Dátum:** 2026. november 25.  
**Kiindulás:** az előző gyakorlat a 136. diánál állt meg. Ez a jegyzet innen folytatja az E5 diasort, és az ellenőrző feladatokat is tartalmazza.

A futtatható példákhoz töltsd be [a 8. gyakorlat közös sémáját és mintaadatait](lesson8.md#1-mintaadatok-a-89-gyakorlathoz). A példák SQLite-ban futnak, az eredeti SQL-fájl Oracle-dialektusú.

## Belső, külső és önillesztés (137–146. dia)

A belső illesztés csak a párokat adja. A `LEFT JOIN` a bal oldali sorokat pár nélkül is megtartja; a hiányzó jobb oldali oszlopok `NULL` értéket kapnak. `RIGHT JOIN` esetén fordított a helyzet; `FULL OUTER JOIN` esetén mindkét oldal pár nélküli sorai megmaradnak. Önillesztéskor ugyanaz a tábla külön álnevekkel szerepel.

```sql
SELECT e.nev, a.rendszam
FROM ember AS e LEFT JOIN auto AS a ON a.tulaj_id = e.id
ORDER BY e.id, a.rendszam;

SELECT e.nev AS mentoralt, m.nev AS mentor
FROM ember AS e JOIN ember AS m ON e.mentor_id = m.id
ORDER BY e.id;
```

Ha minden embert meg akarsz tartani, de csak a kék autókat akarod hozzájuk illeszteni, az `a.szin = 'kék'` szűrést az `ON` feltételbe tedd. A `WHERE` ugyanezzel a feltétellel kidobná a pár nélküli embereket.

SQLite 3.39 vagy újabb verzióban az alábbi jobb és teljes külső illesztés is fut. Régebbi rendszeren a `RIGHT JOIN` megfordított táblasorrendű `LEFT JOIN`-nal helyettesíthető. A teljes külső illesztéshez ehhez még a másik oldal pár nélküli sorait kell hozzáfűzni `UNION ALL`-lal.

```sql
SELECT e.nev, a.rendszam
FROM ember AS e RIGHT JOIN auto AS a ON a.tulaj_id = e.id;
SELECT e.nev, a.rendszam
FROM ember AS e FULL OUTER JOIN auto AS a ON a.tulaj_id = e.id;
```

Az elsőben az `XYZ-444` tulajdonosnév nélkül jelenik meg. A másodikban ezen felül Csilla is megjelenik autó nélkül.

## Félillesztés és anti-félillesztés (149–151. dia)

Az `EXISTS` csak azt vizsgálja, van-e legalább egy találat. Anna több autója ezért nem többszörözi meg Anna sorát. A `NOT EXISTS` a találat nélküli embereket adja, és az ismeretlen autótulajdonos (`NULL`) sem zavarja meg.

```sql
SELECT e.nev FROM ember AS e
WHERE EXISTS (SELECT 1 FROM auto AS a WHERE a.tulaj_id = e.id)
ORDER BY e.id;

SELECT e.nev FROM ember AS e
WHERE NOT EXISTS (SELECT 1 FROM auto AS a WHERE a.tulaj_id = e.id)
ORDER BY e.id;
```

## Halmazműveletek, al-lekérdezés és `CASE` (153–166. dia)

- `UNION`: mindkét eredmény sorai, ismétlések nélkül. `UNION ALL`: az ismétlések is maradnak.
- `INTERSECT`: mindkét eredményben megtalálható sorok.
- `EXCEPT` (SQLite) / `MINUS` (a diasor Oracle-szintaxisa): az első eredményből hiánytalanul elhagyja a másodikban is szereplő sorokat.

```sql
SELECT tulaj_id FROM auto WHERE szin = 'kék' AND tulaj_id IS NOT NULL
UNION
SELECT tulaj_id FROM auto WHERE szin = 'piros' AND tulaj_id IS NOT NULL;

SELECT tulaj_id FROM auto WHERE szin = 'kék' AND tulaj_id IS NOT NULL
INTERSECT
SELECT tulaj_id FROM auto WHERE szin = 'piros' AND tulaj_id IS NOT NULL;

SELECT e.nev FROM ember AS e
EXCEPT
SELECT e.nev FROM ember AS e JOIN auto AS a ON a.tulaj_id = e.id;

SELECT rendszam, ar FROM auto
WHERE ar > (SELECT AVG(ar) FROM auto)
ORDER BY ar;

SELECT rendszam,
       CASE
           WHEN ar IS NULL THEN 'ismeretlen'
           WHEN ar < 1200 THEN 'kedvező'
           ELSE 'magasabb'
       END AS arkategoria
FROM auto ORDER BY rendszam;
```

Az átlagot adó al-lekérdezés skaláris. Ha az al-lekérdezés több értéket is adhat, egyetlen `=` helyett a feladattól függően `IN` vagy `EXISTS` kell.

### Mennyiségi feltételek és módosítás lekérdezés alapján

- Oracle-ben a `x < ANY (SELECT ...)` akkor igaz, ha legalább egy értéknél kisebb; a `x < ALL (...)` akkor, ha az összesnél kisebb. Üres halmaznál az `ANY` hamis, az `ALL` igaz; a `NULL` ismeretlen eredményt okozhat. SQLite-ban, ha a feladat kifejezetten az **ismert** árakat hasonlítja, a `WHERE`-hez `EXISTS`-szel keress legalább egy nagyobb ismert árat, illetve `NOT EXISTS`-szel ellenőrizd, hogy nincs kisebb vagy azonos ismert ár. Kezeld külön a vizsgált `NULL` árat.
- `NOT IN` buktató: ha az al-lekérdezésben akár egy `NULL` van, a nem találat sem feltétlenül igaz. Szűrd ki a `NULL`-t a halmazból, vagy használj a kapcsolatra korrelált `NOT EXISTS`-t.
- `CASE` lehet feltételes (`CASE WHEN ár < ...`) vagy egyszerű (`CASE x WHEN ...`); az első megfelelő ág eredménye tér vissza. Ha nincs megfelelő ág és `ELSE` sincs, az eredmény `NULL`.
- `UPDATE` és `DELETE` feltétele is lehet al-lekérdezés. Az `IN` itt egy oszlopot vár: `GROUP BY ... HAVING COUNT(*) > 2` mellett a kiválasztási listában csak az azonosító maradjon. Egy tulajdonos törlése előtt kezeld a rá mutató autókat a választott idegenkulcs-szabálynak megfelelően.

```sql
SELECT a.rendszam FROM auto AS a
WHERE a.ar IS NOT NULL AND EXISTS (
    SELECT 1 FROM auto AS p WHERE p.szin = 'piros' AND a.ar < p.ar
);
SELECT a.rendszam FROM auto AS a
WHERE a.ar IS NOT NULL AND NOT EXISTS (
    SELECT 1 FROM auto AS p WHERE p.szin = 'piros' AND a.ar >= p.ar
);

SELECT tulaj_id FROM auto WHERE tulaj_id IS NOT NULL
GROUP BY tulaj_id HAVING COUNT(*) > 2;

BEGIN;
UPDATE auto SET ar = ar * 1.2
WHERE tulaj_id IN (SELECT id FROM ember WHERE varos = 'Eger');
SELECT rendszam, ar FROM auto ORDER BY rendszam;
ROLLBACK;
```

Anna két autójának ára átmenetileg `960` és `1440` lesz, Béla autója nem változik. Próbáld ki az ellenkező irányt is: írj lekérdezést, amely `CASE`-szel `Van` vagy `Nincs` értéket ad arra, hogy szerepel-e miskolci tulajdonos.

**Önálló módosítási próba:** válassz legalább három autóval rendelkező tulajdonost. A mintaállapotban nincs ilyen, ezért próbából adhatsz Annának még egy autót. Tranzakcióban keresd ki az azonosítókat a fenti `HAVING` feltétellel; ha az autókat meg kell őrizni, előbb állítsd a megfelelő `tulaj_id` mezőket `NULL`-ra. Az azonosítókat előbb külön ideiglenes táblába mentsd, különben a kapcsolatok bontása után a szűrőd már nem találja őket. Ezután töröld a kijelölt embereket, és `ROLLBACK`-kal állítsd vissza a mintát.

## Gyakorlás

1. Listázd az embereket a hozzájuk tartozó autók számával úgy, hogy a 0 autós ember is megjelenjen. Kísérletezz a `COUNT(*)` és a `COUNT(a.rendszam)` közötti különbséggel.
2. Keresd meg a kék autóval rendelkező tulajdonosokat `EXISTS`-szel és `JOIN`-nal is. Mi történik, ha Anna második autója is kék?
3. Az átlagár feletti autók rendszáma `XYZ-444` és `XYZ-333` növekvő ár szerint. Ellenőrizd, mi történik, ha az egyik ár `NULL` lesz.
4. Írd át az autó nélküli emberek halmazkülönbségét azonosítókra, majd kérd vissza a neveket. Miért fontos ez, ha két embernek egyezik a neve?

## Az E5 diasor ellenőrző feladatai (168–177. dia)

### Szintaxis és fogalmak

1. Melyik SQL-utasítással hozol létre táblát, és melyikkel törlöd a táblát? Miért nem ugyanaz az utóbbi, mint a sorok törlése?
2. Érvényes a `INSERT INTO termek ('A0123', 'Sál', 1500, NULL)`? Javítsd. Az `UPDATE termek SET ar = ar * 1.1` önmagában szintaktikailag teljes? Mit érint?
3. Kell-e további kulcsszó a `SELECT nev, ar FROM termek ORDER BY nev` lekérdezéshez? Javítsd a `WHERE fizmod = 'bankkártya' OR 'utánvét'` alakot.
4. Hogyan keresed a hiányzó leírást? Mi a hiba az `ar > 200 AND < 500` kifejezésben? Hiányzik-e valami a `SELECT nev FROM termek WHERE ar > 1000` lekérdezésből?
5. Mi a különbség a `SELECT COUNT(*) FROM vasarlo` és a `SELECT COUNT(*) FROM vasarlo WHERE az = 'az'` között? Mit kell tudnod az `az` oszlopról?
6. Melyik főutasítás módosít táblaszerkezetet? Sorold be: `INSERT`, `SELECT`, `GRANT`, `CREATE`, `UPDATE`, `ALTER TABLE ... MODIFY`, `DROP`, `DELETE`, `REVOKE`. A `DDL`, `DQL`, `DML`, `DBL`, `DCL` közül melyik nem tartozik az itt használt kategóriák közé?
7. Vizsgáld meg külön: számít-e a kulcsszó betűmérete; módosít-e adatot a DDL; mivel idézzük a szöveget; csak `COUNT(*)`-ban fordulhat-e elő a `*`; mivel fejezhető ki a projekció; elég-e önmagában az `AVG(ar) FROM termek`; mi a hordozható teljes sortörlés; belső illesztés-e a `LEFT JOIN`; lehet-e `HAVING` explicit `GROUP BY` nélkül?

<details>
<summary>Válaszok</summary>

1. `CREATE TABLE`, `DROP TABLE`; a `DELETE FROM` megőrzi a sémát.
2. Kell a `VALUES`, esetleg explicit oszloplista: `INSERT INTO termek (kod, nev, ar, leiras) VALUES ('A0123', 'Sál', 1500, NULL);`. A feltétel nélküli `UPDATE` minden sort módosít.
3. A rendezett `SELECT` teljes. A másikban `fizmod IN ('bankkártya', 'utánvét')` vagy két teljes összehasonlítás kell.
4. `leiras IS NULL`; a második tagban is kell oszlopnév: `ar > 200 AND ar < 500`. Az 1000-nél drágább termékek lekérdezése teljes.
5. Mindkettő szintaktikailag érvényes megfelelő séma mellett. Az első minden sort, a második a szűrtek számát adja. Az első `az` oszlopnév, a második `'az'` karakterlánc.
6. `ALTER TABLE`; DML: `INSERT`, `UPDATE`, `DELETE`; DQL: `SELECT`; DDL: `CREATE`, `DROP`, illetve Oracle-ben az `ALTER TABLE ... MODIFY` szerkezeti alakja; DCL: `GRANT`, `REVOKE`. A kakukktojás a `DBL`.
7. A kulcsszó betűmérete közömbös; a DDL szerkezeti utasítás; a szöveg aposztrófok közé kerül; a `*` másutt is szerepelhet (`SELECT *`, szorzás); projekcióhoz `SELECT` kell, halmazos eredményhez szükség esetén `DISTINCT`; `SELECT AVG(ar) FROM termek` a teljes lekérdezés; `DELETE FROM termek` a hordozható alak; `LEFT JOIN` külső illesztés; egyetlen implicit összesített csoportnál `HAVING` explicit `GROUP BY` nélkül is használható.

</details>

### Autós feladat

Hozz létre egy rendszám, típus, kor és szín mezőkből álló táblát, és szúrj be egy rekordot. Kérd le a kék autók rendszámait, az átlagkort, a pirosak számát, a `B`-t tartalmazó és a `B`-t nem tartalmazó rendszámokat. Töröld az Opeleket, majd listázd a 4–8 éves autók rendszámait.

```mermaid
erDiagram
    ellenorzo_auto {
        text rendszam PK
        text tipus
        integer kor
        text szin
    }
```

```sql
CREATE TEMP TABLE ellenorzo_auto (
    rendszam TEXT PRIMARY KEY NOT NULL, tipus TEXT, kor INTEGER, szin TEXT
);
INSERT INTO ellenorzo_auto VALUES ('ABC-101', 'Opel', 5, 'kék');
SELECT rendszam FROM ellenorzo_auto WHERE szin = 'kék';
SELECT AVG(kor) FROM ellenorzo_auto;
SELECT COUNT(*) FROM ellenorzo_auto WHERE szin = 'piros';
SELECT rendszam FROM ellenorzo_auto WHERE rendszam LIKE '%B%';
SELECT rendszam FROM ellenorzo_auto WHERE rendszam NOT LIKE '%B%';
DELETE FROM ellenorzo_auto WHERE tipus = 'Opel';
SELECT rendszam FROM ellenorzo_auto WHERE kor BETWEEN 4 AND 8;
```

### Termék–raktár feladat

A termék kulcsa a termékkód; a készlettáblában a raktárhely és a termékkód azonosítja a sort. Keresd a női leírású termékeket, a 100-nál több darabot tároló raktárhelyeket, a bikinit készletező helyeket, az átlagárat, a bikini összes darabszámát és teljes készletértékét. Emeld 1000-rel a bőr kesztyűk árát, és töröld a nulla darabszámú készletsorokat. Itt a „100-nál több” egy raktárhely összes készletdarabjára vonatkozik. Ha egy konkrét készletsor több mint 100 darabja a feltétel, az `WHERE darab > 100`.

```mermaid
erDiagram
    ellenorzo_termek ||--o{ ellenorzo_raktar : keszletez
    ellenorzo_termek {
        integer tkod PK
        text nev
        integer ar
        text leiras
    }
    ellenorzo_raktar {
        text hely PK
        integer tkod PK, FK
        integer darab
    }
```

```sql
CREATE TABLE ellenorzo_termek (
    tkod INTEGER PRIMARY KEY, nev TEXT NOT NULL, ar INTEGER NOT NULL, leiras TEXT
);
CREATE TABLE ellenorzo_raktar (
    hely TEXT NOT NULL, tkod INTEGER NOT NULL REFERENCES ellenorzo_termek(tkod),
    darab INTEGER NOT NULL, PRIMARY KEY (hely, tkod)
);
INSERT INTO ellenorzo_termek VALUES (1, 'bikini', 6000, 'női fürdőruha'),
    (2, 'kesztyű', 3000, 'bőr'), (3, 'bikini', 7000, 'női, kék');
INSERT INTO ellenorzo_raktar VALUES ('A1', 1, 60), ('A1', 2, 45),
    ('B2', 1, 15), ('B2', 3, 10), ('C3', 2, 0);

SELECT nev FROM ellenorzo_termek WHERE leiras LIKE '%női%';
SELECT hely FROM ellenorzo_raktar GROUP BY hely HAVING SUM(darab) > 100;
SELECT DISTINCT r.hely FROM ellenorzo_raktar AS r JOIN ellenorzo_termek AS t USING (tkod)
WHERE t.nev = 'bikini' AND r.darab > 0;
SELECT AVG(ar) FROM ellenorzo_termek;
SELECT COALESCE(SUM(r.darab), 0) AS darab, COALESCE(SUM(r.darab * t.ar), 0) AS ertek
FROM ellenorzo_raktar AS r JOIN ellenorzo_termek AS t USING (tkod)
WHERE t.nev = 'bikini';
UPDATE ellenorzo_termek SET ar = ar + 1000 WHERE nev = 'kesztyű' AND leiras LIKE '%bőr%';
DELETE FROM ellenorzo_raktar WHERE darab = 0;
```

**Ellenőrzés:** a 100 darab feletti raktárhely `A1`; 85 darab bikini van, megszorozva a megfelelő egységárakkal az összérték `520000`. A kesztyű új ára `4000`, a `C3` készletsor eltűnik.

**Eredeti tananyag:** `20_AB1Lev_E5_SQL.pdf` (BitMan, 137–177. dia) és `SQL_parancsok_66_diától.sql`. **További olvasás:** [W3Schools: SQL JOIN](https://www.w3schools.com/sql/sql_join.asp), [W3Schools: SQL EXISTS](https://www.w3schools.com/sql/sql_exists.asp), [SQLite: összetett SELECT](https://sqlite.org/lang_select.html#compound_select_statements), [az eredeti diasor további tesztkérdései](https://users.iit.uni-miskolc.hu/~szucs/teszt/tesztoldal.htm) (nem szükséges a feladatokhoz).
