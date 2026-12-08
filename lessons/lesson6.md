# 6. gyakorlat – Relációs algebra és az első SQL-műveletek

**Dátum:** 2026. november 4.  
**Cél:** relációs műveletek értelmezése, kipróbálása egyszerű `AUTO` táblán, valamint a féléves tervezési feladat elindítása.

## Relációs algebra és SQL

Relációt háromféleképp is megadhatunk: `Autó(rsz, típus, szín)` sémával, névvel és mezőlistával ellátott diagrammal, vagy konkrét sorokat tartalmazó táblázattal. Az algebra matematikai lekérdező nyelv: egy művelet eredménye is reláció, ezért a műveletek összefűzhetők. A klasszikus algebra **sorhalmazokkal** dolgozik (nincs többszörözés és nincs sorrend). Az SQL alapból megtarthat ismétlődéseket, eredménysorrendet pedig csak `ORDER BY` garantál; `NULL` esetén az SQL feltétele ismeretlen is lehet, amit a `WHERE` nem enged át.

| Művelet | Jelentés | SQL |
| --- | --- | --- |
| Szelekció `σ_f(R)` | Csak a feltételt teljesítő sorok; a séma nem változik. | `WHERE feltétel` |
| Projekció `π_X(R)` | Csak az `X` attribútumok; a megegyező eredménysorok összeolvadnak. | `SELECT DISTINCT ...` |
| Kiterjesztés `ε_kif→név(R)` | Minden eredeti oszlop mellé új, soronként számított attribútum. Számított projekcióban csak a felsorolt oszlopok maradnak. | `SELECT R.*, kif AS név ...` |
| Aggregáció `γ_{összesítés}(R)` | Egy összesítő sor a bemenetről: `SUM`, `AVG`, `COUNT`, `MAX`, `MIN`. | `SELECT SUM(ar), COUNT(*) ...` |
| Csoportosítás `γ_{kulcs; összesítés}(R)` | Csoportkulcsonként egy összesítő sor. | `GROUP BY`; csoportszűréshez `HAVING`. |
| Átnevezés `ρ(R)` | A reláció vagy attribútum neve változik, az értékek nem. | Az oszlopalias előtt lehet `AS`; a táblaalias elé Oracle-ben nem kerül `AS` (`FROM auto a`). Névvel ellátott részlekérdezéshez `WITH`. |
| Szorzat `R × S` | Minden sorpár, `|R|·|S|` sor; névütközésnél minősíts vagy nevezz át. | `CROSS JOIN` |
| Théta-illesztés `R ⋈_f S` | `σ_f(R × S)`, tetszőleges feltétellel (az egyenlőség is megengedett). | `JOIN ... ON feltétel` |
| Equijoin | Egy vagy több megjelölt mező egyenlősége. `ON` mellett mindkét oszlop választható; `USING` az azonos nevű illesztőoszlopot egyszer adja. | `JOIN ... ON R.id = S.id` vagy `JOIN ... USING (id)` |
| Természetes illesztés `R ⋈ S` | Egyenlőség **minden** azonos nevű attribútumon; a közös oszlopok egyszer jelennek meg. | `NATURAL JOIN`; közös név nélkül a szorzattal egyezik meg. |
| Félillesztés `R ⋉_f S` | Csak `R` sorai, amelyeknek van párjuk `S`-ben; több találat sem többszöröz. | `WHERE EXISTS (...)` |
| Ellenillesztés `R ▷_f S` | Csak `R` sorai, amelyeknek nincs párjuk `S`-ben. Mindkét félműveletnek lehet jobb oldali változata is. | `WHERE NOT EXISTS (...)` |
| Külső illesztés `⟕`, `⟖`, `⟗` | Illeszkedő párok és rendre a bal, jobb vagy mindkét oldal pár nélküli sorai; a hiányzó mezők `NULL`-ok. | `LEFT OUTER JOIN`, `RIGHT OUTER JOIN`, `FULL OUTER JOIN`. |
| Unió `∪`, metszet `∩`, különbség `−` | Az egyikben vagy másikban; mindkettőben; illetve csak az elsőben található sorok. | `UNION`, `INTERSECT`, `MINUS`. |
| Osztás `R(X,Y) ÷ S(Y)` | Azok az `X` értékek, amelyek **minden** `S`-beli `Y` értékkel párt alkotnak `R`-ben. | Két egymásba ágyazott `NOT EXISTS`. |

Az unióhoz, metszethez és különbséghez kompatibilis sémák kellenek; SQL-ben ugyanannyi oszlop megfelelő sorrendben és összeillő jelentéssel/típussal. Az osztásnál az osztó sémája a bemenet `Y` részének felel meg, nem kell a teljes osztandóéval egyeznie. Képlettel: `π_X(R) − π_X((π_X(R) × S) − R)` a megfelelő oszlopsorrenddel. Üres `S` esetén az eredmény `π_X(R)`. Az algebrai csoportok: redukálás (szelekció, projekció), kombinálás (szorzat, illesztés), halmazműveletek és egyéb műveletek (átnevezés, kiterjesztés, összesítés).

## Kidolgozott algebrai gyakorlatok

### Egy reláció (PDF 3–61)

```mermaid
flowchart LR
    S["Autó – szűrés<br/>rsz, típus, szín"]
    K["Autó – számított adat<br/>rsz, típus, lóerő"]
    A["Autó – összesítés<br/>rsz, típus, ár"]
    C["Car<br/>rendsz, tip, ár"]
    A -->|"átnevezés"| C
```

**Szűrés és vetítés.** `Autó(rsz,típus,szín)` sorai: `(r1,Fiat,zöld)`, `(r2,Opel,kék)`, `(r6,Mazda,piros)`, `(r4,Skoda,kék)`, `(r9,Lada,piros)`.

1. Kék vagy Mazda autók teljes sora: `σ_{szín='kék' ∨ típus='Mazda'}(Autó)` → `r2`, `r6`, `r4` teljes adata.
2. Típus és szín: `π_{típus,szín}(Autó)` → `(Fiat,zöld)`, `(Opel,kék)`, `(Mazda,piros)`, `(Skoda,kék)`, `(Lada,piros)`. Itt véletlenül nem csökken a sorszám: ha újabb kék Opel kerülne be, a pár akkor is egyszer szerepelne.
3. Az első feltételnek megfelelő rendszámok: `π_{rsz}(σ_{szín='kék' ∨ típus='Mazda'}(Autó))` → `{r2,r6,r4}`. Előbb szűrj, különben elveszíted a szűréshez szükséges oszlopokat.

**Számított adat.** `Autó(rsz,típus,lóerő)` sorai `(r1,Opel,110)`, `(r2,Merci,320)`, `(r5,Trabi,29)`. A gyakorló képlet `lóerő / 0.005` (nem adójogszabály).

4. Minden adat és az adó: `ε_{lóerő/0.005→adó}(Autó)` → az eredeti három sor az `adó = 22000, 64000, 5800` értékekkel.
5. Csak rendszám és adó: `π_{rsz,adó}(ε_{lóerő/0.005→adó}(Autó))` → `(r1,22000)`, `(r2,64000)`, `(r5,5800)`. SQL-ben `SELECT rsz, loero / 0.005 AS ado ...`.

**Összesítés és névcsere.** A három autó ára legyen rendre `4000`, `12000`, `35`.

6. Összár: `γ_{SUM(ár)}(Autó)` → **16035**. Autók száma: `γ_{COUNT(*)}(Autó)` → **3**. SQL-ben a `COUNT(*)` minden sort, a `COUNT(ár)` csak a nem `NULL` árakat számolja; `SUM` és `AVG` kihagyja a `NULL`-okat. Üres bemenetnél az SQL `COUNT` eredménye 0, `SUM`/`AVG` eredménye `NULL`.
7. Másik minta `Autó(rsz,típus,ár)`: `(r1,Opel,3200)`, `(r2,Fiat,3800)`, `(r3,Opel,2400)`, `(r4,Opel,4000)`, `(r5,Merci,8000)`, `(r6,Fiat,2200)`. `γ_{típus; AVG(ár)}(Autó)` → `(Opel,3200)`, `(Fiat,3000)`, `(Merci,8000)`.
8. A 7. minta első négy során legyen a tábla `Car`, oszlopai `rendsz,tip,ár`: `ρ_{Car(rendsz,tip,ár)}(Autó)` → ugyanaz a négy sor. Csak a rendszám új fejléccel: `ρ_{rendszám}(π_{rsz}(Autó))` → `{r1,r2,r3,r4}`. A 3500-nál drágábbak új relációja `ρ_{ExpCar}(σ_{ár>3500}(Autó))` → `(r2,Fiat,3800)`, `(r4,Opel,4000)`. Egy alias nem hoz létre tartós táblát.

### Két reláció: illesztések (PDF 62–139)

A címkézett élek itt **illesztési feltételek**, nem deklarált idegen kulcsok. A példák egymástól független sémákat használnak.

```mermaid
flowchart TB
    A["A: x"] ---|"x &lt; y vagy x = y"| B["B: y"]
    A1["Autó: rsz, típus, szín"] ---|"szorzat"| E1["Ember: név, kor"]
    A2["Autó: rsz, ár"] ---|"ár &lt; keret"| E2["Ember: név, keret"]
    A3["Autó: rsz, típus, kor, id"] ---|"id; NATURAL JOIN-nál id és kor"| E3["Ember: név, kor, id"]
    A4["Autó: rsz, id"] ---|"csak id közös"| E4["Ember: név, id"]
    D["Dolgozó: ID, Név, Osztály"] ---|"Osztály egyezik és Név = Vezető"| V["Vezető: Osztály, Vezető"]
    E5["Ember: név, id"] ---|"id = tulaj"| A5["Autó: rsz, tulaj"]
```

1. **Szorzat:** `{1,2,3} × {A,B,C}` kilenc sor: `(1,A),(1,B),(1,C),(2,A),(2,B),(2,C),(3,A),(3,B),(3,C)`. Az autós mintában az autók `(r1,Fiat,zöld)`, `(r2,Opel,kék)`, `(r5,Fiat,kék)`, az emberek `(Pali,36)` és `(Anna,29)`. Az `Autó × Ember` eredménye hat sor: mindhárom rendszám egyszer Pali, egyszer Anna adataival, az autó saját attribútumai végig megmaradnak. Nagy bemeneteken a szorzat gyorsan nagyra nő, ezért csak akkor kérd le, ha tényleg minden párosítás kell.
2. **Théta és egyenlőség:** `A(x)={1,2,3}`, `B(y)={0,2,3}`. `x<y` mellett `(1,2),(1,3),(2,3)`; `x=y` mellett `(2,2),(3,3)`. Autóvásárlás: az árak `r1:5000, r2:700, r5:2500`, a keretek `Béla:3000, Jenő:500, Pali:6000, Anna:1000`. `Autó ⋈_{ár<keret} Ember` → Béla: `r2,r5`; Jenő: nincs; Pali: `r1,r2,r5`; Anna: `r2`. A minta szigorú `<`-t kér, egyenlő összeg megengedéséhez `≤` kell.
3. **Equijoin és természetes illesztés közti eltérés.** `Autó(rsz,típus,kor,id)`: `(r1,Opel,11,3)`, `(r2,BMW,25,1)`, `(r5,Skoda,19,4)`. `Ember(név,kor,id)`: `(Béla,25,1)`, `(Jenő,25,2)`, `(Pali,33,3)`, `(Anna,19,4)`. Csak `id` szerint `r1–Pali`, `r2–Béla`, `r5–Anna` (az autó és az ember kora külön oszlop). `id` és `kor` szerint már csak `r2–Béla` és `r5–Anna`: ezt adja a természetes illesztés is. Az első equijoin diaváltozatban az autókorok `11,19,32`, az emberkorok Béla, Jenő, Pali, Anna sorrendjében `25,21,33,42`; az `id` szerinti három pár ugyanaz. A másik természetes illesztés példában csak az `id` közös: a két minta `kor` és `típus` oszlop nélkül szerepel, valamint az autókhoz jön `(r8,6)`. Ez a plusz autó pár híján kiesik, az eredmény ismét a három ID szerinti pár. Következtetés: a tulajdonost azonosítón, ne az attribútumnevek véletlen egyezésén illeszd.
4. **Félillesztés és ellenillesztés.** `Dolgozó(ID,Név,Osztály)` sorok: `(1,Zoli,Prog)`, `(2,Béla,Fejl)`, `(3,Edit,Terv)`, `(4,Géza,Prog)`, `(5,Judit,Fejl)`; `Vezető(Osztály,Vezető)`: `(Prog,Géza)`, `(Fejl,Béla)`. A feltétel **osztály és név** egyezése (`d.Osztály=v.Osztály AND d.Név=v.Vezető`). Félillesztéssel a 2. és 4. sor marad, ellenillesztéssel az 1., 3., 5. sor. Csak az osztályra illesztve Zoli és Judit is tévesen vezető lenne. Valódi sémában a vezető személyét inkább ID-val azonosítsd.
5. **Külső illesztés.** `A(x)={1,2,3}`, `B(y)={A,B,C}`; a megadott találatok `(1,A),(2,C)`. Bal eredményhez jön `(3,NULL)`, jobb eredményhez `(NULL,B)`, teljes eredményhez mindkettő. Tulajdonosi példa: `Ember(név,id)` = `(Béla,1),(Jenő,2),(Pali,3),(Anna,4)`, `Autó(rsz,tulaj)` = `(r1,3),(r2,1),(r5,4)`. `Ember ⟕_{id=tulaj} Autó` → `Béla–r2`, `Jenő–NULL`, `Pali–r1`, `Anna–r5`. Ha a pár nélkülieknek is maradniuk kell, a jobb oldali találatokra vonatkozó szűrést általában az `ON`-ba tedd, ne az utólagos `WHERE`-be.

### Halmazműveletek és a „mindegyik” feltétel (PDF 140–167)

```mermaid
flowchart LR
    E1["Ember1: név, id"] ---|"unió"| E2["Ember2: név, id"]
    F["Futók: név, id"] ---|"metszet és különbség"| S["Síelők: név, id"]
    T["Sportol: név, sport"] -->|"osztás"| K["Kötelező: sport"]
```

- **Unió:** `Ember1={Béla/1,Jenő/2,Anna/3}`, `Ember2={Géza/4,Ödön/5,Zoli/6}`; `Ember1 ∪ Ember2` mind a hat `(név,id)` sort adja.
- **Metszet és különbség:** `Futók={Béla/1,Jenő/2,Anna/3}`, `Síelők={Géza/4,Jenő/2,Béla/1}`. A mindkettőt űzők `{Béla/1,Jenő/2}`; futó, de nem síelő `{Anna/3}`; a fordított különbség `{Géza/4}`.
- **Osztás:** `Sportol(név,sport)` adatai név szerint: Béla (`foci,bringa`), Géza (`bringa`), Jenő (`foci,bringa`), Zoli (`futás,foci`). Ha `Kötelező(sport)={foci,bringa}`, `Sportol ÷ Kötelező` → `{Béla,Jenő}`. Zolinak van plusz sportja, de nincs bringája; ettől még nem felel meg. Az SQL megoldás azoknál a neveknél igaz, amelyeknél **nincs olyan kötelező sport, amelyhez nincs megfelelő sportolói sor**.

Ez az önálló lekérdezés az APEX **SQL Workshop → SQL Commands** felületén futtatható; a mintaadatokat a `WITH` adja meg, nem kell táblát létrehozni.

```sql
WITH sportol (nev, sport) AS (
    SELECT 'Béla', 'foci'   FROM dual UNION ALL
    SELECT 'Béla', 'bringa' FROM dual UNION ALL
    SELECT 'Géza', 'bringa' FROM dual UNION ALL
    SELECT 'Jenő', 'foci'   FROM dual UNION ALL
    SELECT 'Jenő', 'bringa' FROM dual UNION ALL
    SELECT 'Zoli', 'futás'  FROM dual UNION ALL
    SELECT 'Zoli', 'foci'   FROM dual
), kotelezo (sport) AS (
    SELECT 'foci'   FROM dual UNION ALL
    SELECT 'bringa' FROM dual
)
SELECT DISTINCT c.nev
FROM sportol c
WHERE NOT EXISTS (
    SELECT 1 FROM kotelezo k
    WHERE NOT EXISTS (
        SELECT 1 FROM sportol s WHERE s.nev = c.nev AND s.sport = k.sport
    )
)
ORDER BY c.nev;
```

## Ellenőrző feladatok megoldással (PDF 169–177)

Az 1–8. kérdéshez használható séma: `Tulaj(TID, név, város)`, `Autó(rsz, típus, szín, ár, teljesítmény, TID)`. `J = Autó ⋈_{Autó.TID=Tulaj.TID} Tulaj`. A `→` egy átnevezett eredményattribútumot jelöl.

```mermaid
flowchart LR
    T["Tulaj<br/>TID, név, város"]
    A["Autó<br/>rsz, típus, szín, ár, teljesítmény, TID"]
    A ---|"Autó.TID = Tulaj.TID"| T
```

| # | Kérdés saját megfogalmazásban | Algebrai megoldás |
| --- | --- | --- |
| 1 | Piros autók rendszáma. | `π_{rsz}(σ_{szín='piros'}(Autó))` — szűrés és vetítés. |
| 2 | Miskolci tulajdonosok teljes adatai. | `σ_{város='Miskolc'}(Tulaj)` — csak szűrés. |
| 3 | Miskolci tulajdonosnevek autóik rendszámával. | `π_{név,rsz}(σ_{város='Miskolc'}(J))` — illesztés, szűrés és vetítés. |
| 4 | Opel autók rendszáma. | `π_{rsz}(σ_{típus='Opel'}(Autó))`. |
| 5 | Opel autók átlagára. | `γ_{AVG(ár)}(σ_{típus='Opel'}(Autó))` — szűrés és összesítés. |
| 6 | Autók száma városonként. | `γ_{város; COUNT(rsz)→db}(J)` — illesztés és csoportos összesítés. Autó nélküli tulajdonosi városokhoz bal külső illesztés kell a `Tulaj` oldaláról, továbbra is `COUNT(rsz)`-szel. |
| 7 | Rendszám és a teljesítmény 150-szerese mint adó. | `π_{rsz,adó}(ε_{150·teljesítmény→adó}(Autó))`. |
| 8 | Ugyanennek az adónak az összege városonként. | `γ_{város; SUM(adó)}(ε_{150·teljesítmény→adó}(J))` — illesztés, kiterjesztés és csoportos összesítés. |

Önálló próba az 1–8. kérdéshez: `Tulaj` sorai `(1,Ada,Miskolc),(2,Botond,Eger),(3,Cili,Ózd)`, az `Autó` sorai `(R1,Opel,piros,1000,100,1),(R2,Opel,kék,2000,80,1),(R3,Fiat,piros,3000,70,2)`. Várt eredmény: 1. `R1,R3`; 2. Ada teljes sora; 3. `(Ada,R1),(Ada,R2)`; 4. `R1,R2`; 5. `1500`; 6. `(Miskolc,2),(Eger,1)` (külső illesztéssel `(Ózd,0)` is); 7. `(R1,15000),(R2,12000),(R3,10500)`; 8. `(Miskolc,27000),(Eger,10500)`.

**9. Raktár.** `Termék(Tkód, Név, Ár, Leírás)`, `Raktár(RaktHely,Tkkód,Darab)`. Legyen `K = Raktár ⋈_{Tkkód=Tkód} Termék`. Egy raktársor egy termék készletét jelenti egy helyen. A pozitív `Darab` szűrés azt az értelmezést követi, hogy a nulla készlet nem jelent jelenlétet.

```mermaid
erDiagram
    Termek ||--o{ Raktar : keszletez
    Termek {
        code Tkod PK
        string Nev
        decimal Ar
        string Leiras
    }
    Raktar {
        string RaktHely PK
        code Tkkod PK, FK
        int Darab
    }
```

| Rész | Kérdés | Megoldás |
| --- | --- | --- |
| A | Mely termékek leírásában áll a *női* szó? | `σ_{szó(Leírás,'női')}(Termék)`. A `szó` szótokent keres, nem tetszőleges részszöveget; `LIKE '%női%'` csak közelítés. |
| B | Hol több mint száz az összes készletdarab? | `π_{RaktHely}(σ_{db>100}(γ_{RaktHely; SUM(Darab)→db}(Raktár)))`. Ha inkább egyetlen terméktételre vonatkozna a küszöb, `π_{RaktHely}(σ_{Darab>100}(Raktár))` kellene. |
| C | Hol van bikini nevű termék készleten? | `π_{RaktHely}(σ_{Név='bikini' ∧ Darab>0}(K))`. |
| D | Mennyi az átlagos termékár? | `γ_{AVG(Ár)}(Termék)` — termékfajtánként egyenlő súly, nem készlettel súlyozva. |
| E | Hány darab bikini van? | `γ_{SUM(Darab)}(σ_{Név='bikini'}(K))`. |
| F | Mennyi a bikinik összes értéke? | `γ_{SUM(érték)}(ε_{Darab·Ár→érték}(σ_{Név='bikini'}(K)))`. |
| G | Hányféle 1000 Ft feletti termék van? | `γ_{COUNT(*)}(σ_{Ár>1000}(Termék))`; a `Tkód` kulcs miatt minden fajta egyszer szerepel. Ha csak a készleten lévő fajták kellenek: előbb `π_{Tkód}(σ_{Ár>1000 ∧ Darab>0}(K))`, utána `COUNT(*)`. |
| H | Hány darab 1000 Ft feletti termék van készleten? | `γ_{SUM(Darab)}(σ_{Ár>1000}(K))`. |
| I | Hol haladja meg az összes készletérték a 100 000 Ft-ot? | `π_{RaktHely}(σ_{össz>100000}(γ_{RaktHely; SUM(érték)→össz}(ε_{Darab·Ár→érték}(K))))`. |

Próbaadatok: `Termék`: `(11,bikini,2000,női fürdőruha)`, `(12,sapka,800,uniszex)`, `(13,kabát,4000,téli)`. `Raktár`: `(A,11,30),(A,12,75),(B,11,10),(B,13,5)`. Ellenőrzés A–I sorrendben: `{11}`, `{A}`, `{A,B}`, `6800/3 Ft`, `40`, `80 000 Ft`, `2`, `45`, `{A}` (A értéke `120 000`, B értéke `40 000`). Ha üres készletnél SQL-ben 0 a kívánt összeg, `COALESCE(SUM(...),0)` használható.

## AUTO: futtatható Oracle SQL-gyakorlat

Az alábbi blokk Oracle Database 19c-kompatibilis. Az APEX **SQL Workshop → SQL Scripts** felületén futtasd egyben, vagy az **SQL Commands** felületén utasításonként, a megadott sorrendben. Olyan gyakorlósémát használj, amelyben az `AUTO` név még szabad.

Az `uzhelyD` típusa `DATE`; a `DATE '2018-10-05'` literál nem függ a munkamenet dátumformátumától, de a megjelenített dátumformátum eltérhet. A `klima` értéke `1`, `0` vagy kezdetben ismeretlen (`NULL`). Az azonosító az elsődleges kulcs; a rendszám ismétlődhet.

```mermaid
erDiagram
    auto {
        integer auto_id PK
        varchar2 rendszam
        varchar2 marka
        varchar2 tipus
        date uzhelyD
        number klima "0, 1 vagy NULL"
        integer ar
        varchar2 kategoria "ALTER TABLE után"
    }
```

```sql
CREATE TABLE auto (
    auto_id NUMBER(38, 0) PRIMARY KEY,
    rendszam VARCHAR2(20 CHAR) NOT NULL,
    marka VARCHAR2(50 CHAR) NOT NULL,
    tipus VARCHAR2(50 CHAR) NOT NULL,
    uzhelyD DATE,
    klima NUMBER CHECK (klima IN (0, 1)),
    ar NUMBER(38, 0)
);

INSERT ALL
    INTO auto (auto_id, rendszam, marka, tipus, uzhelyD, klima, ar)
        VALUES (1, 'ABC-321', 'Opel', 'Astra', DATE '2019-03-15', 1, 500)
    INTO auto (auto_id, rendszam, marka, tipus, uzhelyD, klima, ar)
        VALUES (2, 'BCD-582', 'Opel', 'Corsa', DATE '2017-11-29', NULL, 800)
    INTO auto (auto_id, rendszam, marka, tipus, uzhelyD, klima, ar)
        VALUES (3, 'CGT-616', 'Opel', 'Corsa', DATE '2007-11-13', 0, 850)
    INTO auto (auto_id, rendszam, marka, tipus, uzhelyD, klima, ar)
        VALUES (5, 'CGT-616', 'Opel', 'Corsa', DATE '2014-07-11', 1, 1000)
    INTO auto (auto_id, rendszam, marka, tipus, uzhelyD, klima, ar)
        VALUES (6, 'NFA-236', 'Seat', 'Leon', DATE '2020-06-15', 0, 2000)
    INTO auto (auto_id, rendszam, marka, tipus, uzhelyD, klima, ar)
        VALUES (7, 'RTH-114', 'Opel', 'Astra', DATE '2021-12-06', 1, 1500)
SELECT 1 FROM dual;
INSERT INTO auto (auto_id, rendszam, marka, tipus)
VALUES (4, 'BER-616', 'Opel', 'Corsa');

SELECT * FROM auto ORDER BY auto_id;

UPDATE auto SET klima = 1 WHERE auto_id = 2;
UPDATE auto SET uzhelyD = DATE '2018-10-05' WHERE rendszam = 'BCD-582';
UPDATE auto SET marka = 'Renault', tipus = 'Megane' WHERE auto_id = 2;
UPDATE auto SET klima = 0 WHERE klima IS NULL;
UPDATE auto SET uzhelyD = DATE '2022-04-01' WHERE rendszam = 'BER-616';
UPDATE auto SET ar = 1000 WHERE rendszam LIKE 'B%6';

SELECT marka, tipus FROM auto ORDER BY auto_id;
SELECT rendszam FROM auto WHERE klima = 1 ORDER BY auto_id;
SELECT rendszam, ar FROM auto WHERE ar > 500 ORDER BY auto_id;
SELECT * FROM auto WHERE marka = 'Opel' ORDER BY auto_id;
SELECT rendszam FROM auto WHERE rendszam LIKE 'B%' ORDER BY auto_id;
SELECT rendszam FROM auto WHERE EXTRACT(MONTH FROM uzhelyD) = 11 ORDER BY auto_id;
SELECT * FROM auto WHERE marka <> 'Opel' ORDER BY auto_id;
SELECT rendszam FROM auto WHERE ar BETWEEN 600 AND 1200 ORDER BY auto_id;

ALTER TABLE auto ADD (kategoria VARCHAR2(20 CHAR));
UPDATE auto SET kategoria = 'közép' WHERE auto_id <= 3;
UPDATE auto SET kategoria = 'alsó' WHERE auto_id > 3;
SELECT * FROM auto ORDER BY auto_id;
COMMIT;
```

**Ellenőrzés az utasítások sorrendjében.** Kezdetben hét sor van; a 4. sorban nincs ár, dátum és klíma, a 2. sor klímája is hiányzik. A frissítések után:

| Próba | Eredmény az `auto_id` sorrendjében |
| --- | --- |
| Márka és típus | Opel/Astra, Renault/Megane, Opel/Corsa, Opel/Corsa, Opel/Corsa, Seat/Leon, Opel/Astra |
| Klímás (`klima = 1`) | `ABC-321`, `BCD-582`, `CGT-616`, `RTH-114` |
| Ár > 500 | `BCD-582/800`, `CGT-616/850`, `BER-616/1000`, `CGT-616/1000`, `NFA-236/2000`, `RTH-114/1500` |
| Opel | 1, 3, 4, 5, 7 azonosítójú sorok |
| `B`-vel indul | `BCD-582`, `BER-616`; csak a második illik a `B%6` mintára |
| Novemberi dátum | `CGT-616` (3. sor); a 2. sor novemberi dátuma októberire változott |
| Nem Opel | 2 (Renault), 6 (Seat) |
| Ár 600–1200, a szélekkel együtt | `BCD-582`, `CGT-616`, `BER-616`, `CGT-616` |
| Új kategória | 1–3: `közép`; 4–7: `alsó` |

**További próba.** Az utolsó árszűrésben `SELECT DISTINCT rendszam FROM auto WHERE ar BETWEEN 600 AND 1200 ORDER BY rendszam;` csak egyszer adja a `CGT-616`-ot. Az `IS NULL` hiányt tesztel (`= NULL` nem), a `LIKE` mintában a `%` nulla vagy több karaktert jelent. A novemberi szűrés az `EXTRACT` függvénnyel a dátum hónapját vizsgálja, nem a megjelenített szöveget. Egy nem egyedi rendszámra kiadott `UPDATE` egynél több sort írhat át; célzott módosításhoz használd az `auto_id`-t.

Az oszlopokat és a megszorításokat a **SQL Workshop → Object Browser** felületén, az `AUTO` táblát kiválasztva nézheted meg. Ha végleg befejezted a gyakorlatot, és az `AUTO` a saját gyakorlótáblád, külön futtathatod a `DROP TABLE auto;` utasítást: ez a táblát adataival együtt eltávolítja. Az Oracle DDL-utasításai (`CREATE`, `ALTER`, `DROP`) implicit véglegesítést okoznak, így például az `ALTER TABLE` előtti módosításokat nem lehet utólag `ROLLBACK`-kal visszavonni.

## Féléves feladat – ER-terv

A féléves munka első része egy ER-modell megtervezése és megrajzolása: legyen **legalább négy egymáshoz kapcsolt egyed**, és jelenjenek meg a tanult ER-elemek. Számold meg a belőle várható táblákat: négy egyed, egy többértékű attribútum és egy `N:M` kapcsolat már **hat** táblát ad. Ha a többértékű adathoz közös szótár is kell, hét táblával számolj.

Saját indulóminta: bontsd fel a hallgató nevét, vedd fel a születési dátumot a számított életkorhoz, telefonszámait jelöld többértékűnek, a kurzusfelvételhez pedig rendelj felvételi dátumot.

```mermaid
flowchart LR
    E[Épület] -->|"1:N"| T[Terem]
    T -->|"1:N"| K[Kurzus]
    K ---|"N:M"| F{Felvétel}
    F --- H[Hallgató]
    F --- D([Felvétel dátuma])
    H --- N(["Név (vezeték- és keresztnév)"])
    H --- S([Születési dátum])
    H -.- A(["Életkor (származtatott)"])
    H --- P(["Telefon (többértékű)"])
```

Az ellenőrző relációs séma:

```mermaid
erDiagram
    Epulet ||..o{ Terem : tartalmaz
    Terem ||..o{ Kurzus : helyet_ad
    Hallgato ||--o{ Telefon : megad
    Hallgato ||--o{ Felvetel : felvesz
    Kurzus ||--o{ Felvetel : szerepel
    Epulet {
        int EpID PK
        string Nev
    }
    Terem {
        int TeremID PK
        string Nev
        int EpID FK
    }
    Kurzus {
        int KurzusID PK
        string Cim
        int TeremID FK
    }
    Hallgato {
        int HallgID PK
        string Vezeteknev
        string Keresztnev
        date SzuletesiDatum
    }
    Telefon {
        int HallgID PK, FK
        string Szam PK
    }
    Felvetel {
        int KurzusID PK, FK
        int HallgID PK, FK
        date Datum
    }
```

A minta tovább bővíthető a többi tanult elemmel. Például legyen a kurzushoz azonosító kapcsolatban tartozó gyenge `Alkalom(KurzusID FK, Sorszám, Időpont; PK(KurzusID,Sorszám))`, teremhez opcionális `Vezérlő(VezérlőID PK, TeremID FK UNIQUE NOT NULL)` (`1:1`), az előfeltétel pedig két külön szereppel `Előfeltétel(KurzusID FK, ElőfeltételID FK; PK(KurzusID,ElőfeltételID))` (rekurzív `N:M`, az önél tiltásához `CHECK`). A `Hallgató` altípusa lehet `Ösztöndíjas(HallgID PK/FK, HaviÖsszeg)` (`ISA`, részleges specializáció). Így tíz tábla keletkezik. A saját ábrádon ellenőrizd a tanult jelöléseket, a szerepeket és a kötelezőséget is. A forráskép nem közöl határidőt, leadási csatornát vagy elemenkénti pontozást.

```mermaid
erDiagram
    Kurzus ||--o{ Alkalom : azonosit
    Terem ||..o| Vezerlo : hozzarendel
    Kurzus ||--o{ Elofeltetel : eloir
    Kurzus ||--o{ Elofeltetel : elofeltetelkent_szerepel
    Hallgato ||--o| Osztondijas : specializalodik
    Alkalom {
        int KurzusID PK, FK
        int Sorszam PK
        datetime Idopont
    }
    Vezerlo {
        int VezerloID PK
        int TeremID FK, UK "NOT NULL"
    }
    Elofeltetel {
        int KurzusID PK, FK
        int ElofeltetelID PK, FK
    }
    Osztondijas {
        int HallgID PK, FK
        decimal HaviOsszeg
    }
```

**Források és lefedés** (1-től számozott PDF-oldalak, egybefogott diasorozatok):

- `20_AB1Lev_E4_RelaciosAlgebra.pdf`: 2–3 alapok és jelölés, 4–61 egyoperandusú műveletek, 62–139 illesztések, 140–167 halmazműveletek/osztás és csoportosítás, 168–177 ellenőrző kérdések. A nyitó- és záródia nem ad külön feladatot.
- `sql_commands_11_04.docx`: az `AUTO` adatállomány, módosítások, lekérdezések és sémaparancsok, Oracle Database 19c és APEX SQL Workshop használatához igazítva.
- `feleves_feladat_1_resz.png`: a féléves ER-terv első része és táblaszáma; megegyezik az 5. gyakorlat PDF-jének 190. oldalán szereplő feladattal.
- `Névtelen dokumentum.docx`: Oracle APEX munkaterület-igénylő űrlap képe, külön adatbázisfeladat nélkül. Személyes adatai nem részei a jegyzetnek.
