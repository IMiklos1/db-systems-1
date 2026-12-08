# 9. gyakorlat – SQL: külső illesztések és összetett lekérdezések

**Dátum:** 2026. november 25.  
**Kiindulás:** az előző gyakorlat a 136. diánál állt meg. Ez a jegyzet innen folytatja az E5 diasort, és az ellenőrző feladatokat is tartalmazza.

A példák Oracle Database 19c szintaxisát használják az APEX **SQL Workshop** felületén. Válaszd ugyanazt a gyakorlósémát, ahol [a 8. gyakorlat közös tábláit és mintaadatait](lesson8.md#1-mintaadatok-a-89-gyakorlathoz) betöltötted és véglegesítetted. Ha már megvannak (3 ember, 4 autó), ne futtasd újra a betöltést. A több utasításból álló blokkokat a **SQL Scripts** felületen futtasd, a visszavonásos próbákhoz viszont a **SQL Commands** tranzakciós módját használd.

## Belső, külső és önillesztés (137–146. dia)

A belső illesztés csak a párokat adja. A `LEFT JOIN` a bal oldali sorokat pár nélkül is megtartja; a hiányzó jobb oldali oszlopok `NULL` értéket kapnak. `RIGHT JOIN` esetén fordított a helyzet; `FULL OUTER JOIN` esetén mindkét oldal pár nélküli sorai megmaradnak. Önillesztéskor ugyanaz a tábla külön álnevekkel szerepel.

```sql
SELECT e.nev, a.rendszam
FROM ember e LEFT JOIN auto a ON a.tulaj_id = e.id
ORDER BY e.id, a.rendszam;

SELECT e.nev AS mentoralt, m.nev AS mentor
FROM ember e JOIN ember m ON e.mentor_id = m.id
ORDER BY e.id;
```

Ha minden embert meg akarsz tartani, de csak a kék autókat akarod hozzájuk illeszteni, az `a.szin = 'kék'` szűrést az `ON` feltételbe tedd. A `WHERE` ugyanezzel a feltétellel kidobná a pár nélküli embereket.

A `RIGHT JOIN` megfordított táblasorrendű `LEFT JOIN`-nal is kifejezhető. A `FULL OUTER JOIN` egyszerre mutatja a tulajdonos nélküli autókat és az autó nélküli embereket.

```sql
SELECT e.nev, a.rendszam
FROM ember e RIGHT JOIN auto a ON a.tulaj_id = e.id;
SELECT e.nev, a.rendszam
FROM ember e FULL OUTER JOIN auto a ON a.tulaj_id = e.id;
```

A jobb külső illesztés 4 sort ad: az `XYZ-444` tulajdonosnév nélkül jelenik meg. A teljes külső illesztés 5 sort ad: ezen felül Csilla is megjelenik autó nélkül. Az önillesztésben Béla és Csilla mentora egyaránt Anna.

## Félillesztés és anti-félillesztés (149–151. dia)

Az `EXISTS` csak azt vizsgálja, van-e legalább egy találat. Anna több autója ezért nem többszörözi meg Anna sorát. A `NOT EXISTS` a találat nélküli embereket adja, és az ismeretlen autótulajdonos (`NULL`) sem zavarja meg.

```sql
SELECT e.nev FROM ember e
WHERE EXISTS (SELECT 1 FROM auto a WHERE a.tulaj_id = e.id)
ORDER BY e.id;

SELECT e.nev FROM ember e
WHERE NOT EXISTS (SELECT 1 FROM auto a WHERE a.tulaj_id = e.id)
ORDER BY e.id;
```

## Halmazműveletek, al-lekérdezés és `CASE` (153–166. dia)

- `UNION`: mindkét eredmény sorai, ismétlések nélkül. `UNION ALL`: az ismétlések is maradnak.
- `INTERSECT`: mindkét eredményben megtalálható sorok.
- `MINUS`: az első eredmény azon különböző sorai, amelyek a másodikban nem szerepelnek.

```sql
SELECT tulaj_id FROM auto WHERE szin = 'kék' AND tulaj_id IS NOT NULL
UNION
SELECT tulaj_id FROM auto WHERE szin = 'piros' AND tulaj_id IS NOT NULL;

SELECT tulaj_id FROM auto WHERE szin = 'kék' AND tulaj_id IS NOT NULL
INTERSECT
SELECT tulaj_id FROM auto WHERE szin = 'piros' AND tulaj_id IS NOT NULL;

SELECT e.nev FROM ember e
MINUS
SELECT e.nev FROM ember e JOIN auto a ON a.tulaj_id = e.id;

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

A mintán az `UNION` és az `INTERSECT` is az 1-es tulajdonosazonosítót adja, a `MINUS` eredménye Csilla. Az átlagot adó al-lekérdezés skaláris. Ha az al-lekérdezés több értéket is adhat, egyetlen `=` helyett a feladattól függően `IN` vagy `EXISTS` kell.

### Mennyiségi feltételek és módosítás lekérdezés alapján

- Az `x < ANY (SELECT ...)` akkor igaz, ha `x` legalább egy értéknél kisebb; az `x < ALL (...)` akkor, ha az összesnél kisebb. Üres halmaznál az `ANY` hamis, az `ALL` igaz; a `NULL` ismeretlen eredményt okozhat. A minta csak ismert árakat hasonlít össze, ezért mindkét oldalon kizárja a `NULL`-t.
- `NOT IN` buktató: ha az al-lekérdezésben akár egy `NULL` van, a nem találat sem feltétlenül igaz. Szűrd ki a `NULL`-t a halmazból, vagy használj a kapcsolatra korrelált `NOT EXISTS`-t.
- `CASE` lehet feltételes (`CASE WHEN ár < ...`) vagy egyszerű (`CASE x WHEN ...`); az első megfelelő ág eredménye tér vissza. Ha nincs megfelelő ág és `ELSE` sincs, az eredmény `NULL`.
- `UPDATE` és `DELETE` feltétele is lehet al-lekérdezés. Az `IN` itt egy oszlopot vár: `GROUP BY ... HAVING COUNT(*) > 2` mellett a kiválasztási listában csak az azonosító maradjon. Egy tulajdonos törlése előtt kezeld a rá mutató autókat a választott idegenkulcs-szabálynak megfelelően.

```sql
SELECT a.rendszam FROM auto a
WHERE a.ar IS NOT NULL AND a.ar < ANY (
    SELECT p.ar FROM auto p WHERE p.szin = 'piros' AND p.ar IS NOT NULL
);
SELECT a.rendszam FROM auto a
WHERE a.ar IS NOT NULL AND a.ar < ALL (
    SELECT p.ar FROM auto p WHERE p.szin = 'piros' AND p.ar IS NOT NULL
);

SELECT tulaj_id FROM auto WHERE tulaj_id IS NOT NULL
GROUP BY tulaj_id HAVING COUNT(*) > 2;
```

Mindkét ár-összehasonlítás az `ABC-111` autót adja, mert egyetlen ismert árú piros autó van. A `HAVING` lekérdezés nem ad sort.

A következő utasításokat egyenként, sorrendben futtasd a **SQL Commands** felületen, ugyanabban a munkamenetben, kikapcsolt **Autocommit** mellett. Az `UPDATE` és a `ROLLBACK` közé ne kerüljön DDL vagy `COMMIT`. Ha nem elérhető a tranzakciós mód, hagyd ki a módosítási próbákat.

```sql
UPDATE auto SET ar = ar * 1.2
WHERE tulaj_id IN (SELECT id FROM ember WHERE varos = 'Eger');
SELECT rendszam, ar FROM auto ORDER BY rendszam;
ROLLBACK;
SELECT rendszam, ar FROM auto ORDER BY rendszam;
```

Anna két autójának ára átmenetileg `960` és `1440` lesz, majd visszaáll `800`-ra és `1200`-ra. Béla autója nem változik. Írj lekérdezést, amely `CASE`-szel `Van` vagy `Nincs` értéket ad arra, hogy szerepel-e miskolci tulajdonos. Egyetlen eredménysorhoz a külső `SELECT` forrása legyen `DUAL`; a mintán `Van` a válasz.

**Önálló módosítási próba:** a **SQL Commands** felületen, kikapcsolt **Autocommit** mellett adj Annának egy harmadik autót, majd keresd ki a legalább három autóval rendelkező tulajdonosokat a fenti `HAVING` lekérdezéssel. Jegyezd fel a kapott kódot (`1`), és ezzel szűrj a további utasításokban: a kapcsolatok bontása után a `HAVING` már nem találja Annát. Az autók megőrzéséhez állítsd a rá mutató `auto.tulaj_id` mezőket `NULL`-ra. Az `ember.mentor_id` önhivatkozást is oldd fel: Béla és Csilla rá mutató `mentor_id` mezőit állítsd `NULL`-ra. Ezután töröld Annát az azonosítója alapján. Ne hozz létre táblát és ne véglegesíts közben; ugyanabban a munkamenetben `ROLLBACK`-kal állítsd vissza a mintát, az új autót is visszavonva.

## Gyakorlás

1. Listázd az embereket a hozzájuk tartozó autók számával úgy, hogy a 0 autós ember is megjelenjen. Kísérletezz a `COUNT(*)` és a `COUNT(a.rendszam)` közötti különbséggel.
2. Keresd meg a kék autóval rendelkező tulajdonosokat `EXISTS`-szel és `JOIN`-nal is. Mi történik, ha Anna második autója is kék? A próbamódosítást vond vissza `ROLLBACK`-kal.
3. Az átlagár feletti autók rendszáma `XYZ-444` és `XYZ-333` növekvő ár szerint. Ellenőrizd, mi történik, ha az egyik ár `NULL` lesz, majd vond vissza a módosítást `ROLLBACK`-kal. Mindkét módosítási próbánál legyen kikapcsolva az **Autocommit**.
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
5. Az első minden sort, a második a szűrtek számát adja. A második lekérdezésben az idézőjel nélküli `az` oszlopnév, a `'az'` karakterlánc. Ha az oszlop számtípusú, a szöveges érték implicit számkonverziója hibát okozhat; az oszlop típusának megfelelő értékkel hasonlíts össze.
6. `ALTER TABLE`; DML: `INSERT`, `UPDATE`, `DELETE`; DQL: `SELECT`; DDL: `CREATE`, `DROP`, illetve Oracle-ben az `ALTER TABLE ... MODIFY` szerkezeti alakja; DCL: `GRANT`, `REVOKE`. A kakukktojás a `DBL`.
7. A kulcsszó betűmérete közömbös; a DDL szerkezeti utasítás; a szöveg aposztrófok közé kerül; a `*` másutt is szerepelhet (`SELECT *`, szorzás); projekcióhoz `SELECT` kell, halmazos eredményhez szükség esetén `DISTINCT`; `SELECT AVG(ar) FROM termek` a teljes lekérdezés; `DELETE FROM termek` a hordozható alak; `LEFT JOIN` külső illesztés; egyetlen implicit összesített csoportnál `HAVING` explicit `GROUP BY` nélkül is használható.

</details>

### Autós feladat

Hozz létre egy rendszám, típus, kor és szín mezőkből álló táblát, és szúrj be egy rekordot. Kérd le a kék autók rendszámait, az átlagkort, a pirosak számát, a `B`-t tartalmazó és a `B`-t nem tartalmazó rendszámokat. Töröld az Opeleket, majd listázd a 4–8 éves autók rendszámait.

A blokk külön gyakorlótáblát hoz létre; csak akkor futtasd, ha az `ELLENORZO_AUTO` név szabad. Nem módosítja a közös `AUTO` táblát. A DDL előtt zárd le az előző módosítási próbákat.

```mermaid
erDiagram
    ellenorzo_auto {
        varchar2 rendszam PK
        varchar2 tipus
        number kor
        varchar2 szin
    }
```

```sql
CREATE TABLE ellenorzo_auto (
    rendszam VARCHAR2(20 CHAR) PRIMARY KEY,
    tipus VARCHAR2(100 CHAR),
    kor NUMBER(3),
    szin VARCHAR2(30 CHAR)
);
INSERT INTO ellenorzo_auto VALUES ('ABC-101', 'Opel', 5, 'kék');
SELECT rendszam FROM ellenorzo_auto WHERE szin = 'kék';
SELECT AVG(kor) FROM ellenorzo_auto;
SELECT COUNT(*) FROM ellenorzo_auto WHERE szin = 'piros';
SELECT rendszam FROM ellenorzo_auto WHERE rendszam LIKE '%B%';
SELECT rendszam FROM ellenorzo_auto WHERE rendszam NOT LIKE '%B%';
DELETE FROM ellenorzo_auto WHERE tipus = 'Opel';
SELECT rendszam FROM ellenorzo_auto WHERE kor BETWEEN 4 AND 8;
COMMIT;
```

**Ellenőrzés:** a kék és a `B`-t tartalmazó rendszámok listáján `ABC-101` szerepel, az átlagkor `5`, a piros autók száma `0`. A `B` nélküli lista és a törlés utáni kor szerinti lista üres. Ha a táblát ebben a feladatban hoztad létre, a végén külön utasítással eldobhatod: `DROP TABLE ellenorzo_auto;`.

### Termék–raktár feladat

A termék kulcsa a termékkód; a készlettáblában a raktárhely és a termékkód azonosítja a sort. Keresd a női leírású termékeket, a 100-nál több darabot tároló raktárhelyeket, a bikinit készletező helyeket, az átlagárat, a bikini összes darabszámát és teljes készletértékét. Emeld 1000-rel a bőr kesztyűk árát, és töröld a nulla darabszámú készletsorokat. Itt a „100-nál több” egy raktárhely összes készletdarabjára vonatkozik. Ha egy konkrét készletsor több mint 100 darabja a feltétel, az `WHERE darab > 100`.

A blokkot egyszer futtasd, szabad `ELLENORZO_TERMEK` és `ELLENORZO_RAKTAR` objektumnevekkel. A véglegesített eredmény ezeken a külön gyakorlótáblákon ellenőrizhető.

```mermaid
erDiagram
    ellenorzo_termek ||--o{ ellenorzo_raktar : keszletez
    ellenorzo_termek {
        number tkod PK
        varchar2 nev
        number ar
        varchar2 leiras
    }
    ellenorzo_raktar {
        varchar2 hely PK
        number tkod PK, FK
        number darab
    }
```

```sql
CREATE TABLE ellenorzo_termek (
    tkod NUMBER(10) PRIMARY KEY,
    nev VARCHAR2(100 CHAR) NOT NULL,
    ar NUMBER(10) NOT NULL,
    leiras VARCHAR2(200 CHAR)
);
CREATE TABLE ellenorzo_raktar (
    hely VARCHAR2(20 CHAR) NOT NULL,
    tkod NUMBER(10) NOT NULL REFERENCES ellenorzo_termek(tkod),
    darab NUMBER(10) NOT NULL,
    PRIMARY KEY (hely, tkod)
);
INSERT INTO ellenorzo_termek VALUES (1, 'bikini', 6000, 'női fürdőruha');
INSERT INTO ellenorzo_termek VALUES (2, 'kesztyű', 3000, 'bőr');
INSERT INTO ellenorzo_termek VALUES (3, 'bikini', 7000, 'női, kék');
INSERT INTO ellenorzo_raktar VALUES ('A1', 1, 60);
INSERT INTO ellenorzo_raktar VALUES ('A1', 2, 45);
INSERT INTO ellenorzo_raktar VALUES ('B2', 1, 15);
INSERT INTO ellenorzo_raktar VALUES ('B2', 3, 10);
INSERT INTO ellenorzo_raktar VALUES ('C3', 2, 0);

SELECT nev FROM ellenorzo_termek WHERE leiras LIKE '%női%';
SELECT hely FROM ellenorzo_raktar GROUP BY hely HAVING SUM(darab) > 100;
SELECT DISTINCT r.hely FROM ellenorzo_raktar r JOIN ellenorzo_termek t ON t.tkod = r.tkod
WHERE t.nev = 'bikini' AND r.darab > 0;
SELECT AVG(ar) FROM ellenorzo_termek;
SELECT COALESCE(SUM(r.darab), 0) AS darab, COALESCE(SUM(r.darab * t.ar), 0) AS ertek
FROM ellenorzo_raktar r JOIN ellenorzo_termek t ON t.tkod = r.tkod
WHERE t.nev = 'bikini';
UPDATE ellenorzo_termek SET ar = ar + 1000 WHERE nev = 'kesztyű' AND leiras LIKE '%bőr%';
DELETE FROM ellenorzo_raktar WHERE darab = 0;
COMMIT;
```

**Ellenőrzés:** a 100 darab feletti raktárhely `A1`; 85 darab bikini van, megszorozva a megfelelő egységárakkal az összérték `520000`. A kesztyű új ára `4000`, a `C3` készletsor eltűnik.

**Eredeti tananyag:** `20_AB1Lev_E5_SQL.pdf` (BitMan, 137–177. dia) és `SQL_parancsok_66_diától.sql`. **További olvasás:** [Oracle 19c: illesztések](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Joins.html), [Oracle 19c: EXISTS](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/EXISTS-Condition.html), [Oracle 19c: halmazműveletek](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/The-UNION-ALL-INTERSECT-MINUS-Operators.html), [az eredeti diasor további tesztkérdései](https://users.iit.uni-miskolc.hu/~szucs/teszt/tesztoldal.htm) (nem szükséges a feladatokhoz).
