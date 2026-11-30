# 11. gyakorlat – SQLite-architektúra és SQL-API Pythonból

**Időtartam:** 90 perc. **Eszköz:** Python 3.12+ (a beépített `sqlite3` modullal). A gyakorlat önálló, nem igényli a 10. hét adatbázisát. **Cél:** értsd, hogyan jut el az SQL a tárolóig, használj paraméterezett lekérdezést, és igazold, hogy egy hibás műveletsor nem hagy félkész adatot.

| Perc | Tevékenység |
| --- | --- |
| 0–10 | Környezetellenőrzés és az adatút felrajzolása |
| 10–25 | Elmélet: SQLite-rétegek és SQL-API-k |
| 25–50 | Vezetett Python-labor: adatbázis, írás, lekérdezés és tranzakció |
| 50–70 | Önálló módosítások és negatív tesztek |
| 70–83 | A féléves feladat rövid technikai bemutatója |
| 83–90 | Eredmények ellenőrzése és kilépőkérdések |

## 0–25 perc – SQLite-rétegek és az API fogalma

```shell
python -c "import sqlite3; print(sqlite3.sqlite_version)"
```

Ez a Python folyamat által használt SQLite verzióját mutatja; a külön telepített `sqlite3` parancssori program újabb vagy régebbi is lehet. Az SQLite **beágyazott** motor: a könyvtár a program folyamatában fut, nincs külön hálózati adatbázis-szerver. A `:memory:` adatbázis megszűnik a kapcsolat lezárásakor; egy adatbázisútvonal tartós tárolást ad.

```mermaid
flowchart LR
    P[Python-program] --> D[sqlite3 / DB-API]
    D --> S[SQL-fordító és lekérdezéstervező]
    S --> V[Bájtkód és virtuális gép]
    V --> B[B-fák: táblák és indexek]
    B --> L[Pager: lapok és tranzakciók]
    L --> F[VFS: fájlműveletek és zárolás]
```

A fordító megtervezi a végrehajtást és bájtkódot állít elő; a virtuális gép utasításai eredménysort adhatnak vagy módosíthatnak. A B-fa és a lapkezelő tárolási kérdéseket old meg; a VFS az operációs rendszer fájl- és zárolási műveleteit absztrahálja. Íráskor a visszagörgetési napló vagy a WAL is szerepet kaphat, ezért egy aktívan használt adatbázisfájl kézi másolása nem automatikusan konzisztens mentés. SQLite egyszerre egy író tranzakciót enged.

| API-megközelítés | Példa | Mi történik? |
| --- | --- | --- |
| Motor natív API-ja | SQLite C API: `sqlite3_prepare_v2`, `sqlite3_step` | A program közvetlenül a motor könyvtári felületét hívja. |
| Nyelvi szabvány vagy gyártófüggetlen API | Python DB-API 2.0, Java JDBC, ODBC | Hasonló programozási felület, eltérő meghajtók. Az SQL-dialektus és a tranzakciós sajátosságok ettől még nem lesznek azonosak. |
| Magasabb szintű réteg | ORM | Objektumokat és relációkat képezhet egymásra, alatta továbbra is meghajtó és SQL működik. |

A `Connection` az adatbázishoz és a tranzakcióhoz kapcsolódik; a `Cursor` egy végrehajtás eredményét adja. Az `execute` egy utasítást futtat, az `executemany` ugyanazt a paraméterezett műveletet többször. A `fetchone()` `None`-t ad, ha nincs következő sor; a `fetchall()` minden hátralévő sort memóriába olvas. Nagy listánál iterálj vagy használj `fetchmany()`-t. Az `sqlite3.Row` név szerint is elérhetővé teszi az oszlopokat.

## 25–50 perc – Vezetett labor

Egy felvételhez egy hallgató és egy kurzus tartozik, a páros nem ismétlődhet. A pont még hiányozhat. A [12. gyakorlat](lesson12.md) ugyanezt a sémát használja külön adatbázisban.

```mermaid
erDiagram
    hallgato ||--o{ felvetel : jelentkezik
    kurzus ||--o{ felvetel : szerepel
    hallgato {
        integer id PK
        text nev
    }
    kurzus {
        integer id PK
        text cim
    }
    felvetel {
        integer hallgato_id PK, FK
        integer kurzus_id PK, FK
        integer pont "NULL lehet"
    }
```

Mentsd a kódot `lab11.py` néven, majd futtasd: `python lab11.py lab11.sqlite3`. **Új fájlnevet használj.** A program nem írja felül a meglévő táblákat. Ha újra demonstrálnád, válassz másik adatbázisnevet.

```python
import sqlite3
import sys
from contextlib import closing, contextmanager


@contextmanager
def kapcsolodas(utvonal):
    with closing(sqlite3.connect(utvonal, autocommit=True)) as con:
        con.execute("PRAGMA foreign_keys = ON")
        if con.execute("PRAGMA foreign_keys").fetchone()[0] != 1:
            raise RuntimeError("Nem sikerult bekapcsolni az idegen kulcsokat.")
        con.row_factory = sqlite3.Row
        con.autocommit = False
        yield con


def indit(con):
    with con:
        con.execute("CREATE TABLE hallgato (id INTEGER PRIMARY KEY, nev TEXT NOT NULL)")
        con.execute("CREATE TABLE kurzus (id INTEGER PRIMARY KEY, cim TEXT NOT NULL)")
        con.execute("""
            CREATE TABLE felvetel (
                hallgato_id INTEGER NOT NULL REFERENCES hallgato(id),
                kurzus_id INTEGER NOT NULL REFERENCES kurzus(id),
                pont INTEGER CHECK (pont BETWEEN 0 AND 100),
                PRIMARY KEY (hallgato_id, kurzus_id)
            )
        """)
        con.executemany("INSERT INTO hallgato VALUES (?, ?)",
                        [(1, "Anna"), (2, "Béla"), (3, "Cili")])
        con.executemany("INSERT INTO kurzus VALUES (?, ?)",
                        [(10, "SQL"), (20, "Modellezés"), (30, "Projekt")])
        con.executemany("INSERT INTO felvetel VALUES (?, ?, ?)",
                        [(1, 10, 70), (2, 10, None), (1, 20, 90)])


def rogzit(con, rekordok):
    with con:
        con.executemany(
            "INSERT INTO felvetel (hallgato_id, kurzus_id, pont) VALUES (?, ?, ?)",
            rekordok,
        )


def nevsor(con, kurzus_id):
    with closing(con.execute("""
        SELECT h.nev, f.pont
        FROM felvetel AS f JOIN hallgato AS h ON h.id = f.hallgato_id
        WHERE f.kurzus_id = ?
        ORDER BY h.id
    """, (kurzus_id,))) as cur:
        return [(sor["nev"], sor["pont"]) for sor in cur]


def main(utvonal):
    with kapcsolodas(utvonal) as con:
        indit(con)
        rogzit(con, [(3, 10, 85)])
        try:
            rogzit(con, [(3, 20, 80), (1, 10, 100)])
        except sqlite3.IntegrityError as exc:
            if exc.sqlite_errorcode != sqlite3.SQLITE_CONSTRAINT_PRIMARYKEY:
                raise
            print("A dupla felvetel miatt a teljes csomag visszagordult.")
        else:
            raise RuntimeError("A dupla felvetel nem okozott hibat.")

    with kapcsolodas(utvonal) as con:
        for kurzus_id in (10, 20, 30):
            print(kurzus_id, nevsor(con, kurzus_id))


if __name__ == "__main__":
    if len(sys.argv) != 2 or not sys.argv[1].strip() or sys.argv[1] == ":memory:":
        raise SystemExit("Hasznalat: python lab11.py uj-adatbazis.sqlite3")
    main(sys.argv[1])
```

**Mit figyelj meg?**

- `?` az érték helye. Egyetlen paraméterhez `(kurzus_id,)` kell, nem `(kurzus_id)`. A névvel jelölt `:id` megfelelő szótárral is működik. Táblanevet és oszlopnevet nem lehet értékparaméterként átadni.
- A `PRAGMA foreign_keys` kapcsolatonkénti beállítás, és aktív tranzakción belül nem kapcsolható át. Ezért indulunk `autocommit=True` értékkel, majd `False`-ra váltunk. Ebben a módban a Python nyitva tart egy tranzakciót; jó kilépéskor a `with con` jóváhagy, hiba esetén visszagörget, de **nem zár be**. A külső `closing` zárja be a kapcsolatot. A hibát a tranzakciós blokkon **kívül** kezeljük.
- A `(3, 20, 80)` önmagában érvényes, de a második beszúrás duplikáció. Újranyitás után `10` → Anna 70, Béla `None`, Cili 85; `20` → Anna 90; `30` → üres lista. Ha a két beszúrás külön tranzakcióban lenne, Cili hibásan megmaradna a 20-as kurzusnál a csomag egészére vonatkozó követelmény szerint.

## 50–70 perc – Önálló feladatok

1. **Pont módosítása, 7 perc.** Írj `pontot_modosit(con, hallgato_id, kurzus_id, pont)` függvényt paraméterezett `UPDATE`-tel. A `rowcount` alapján kezeld a nem létező párt. `None` törölje a pont értékét, ne a felvételt. Állítsd be Béla pontját 75-re; `(2, 30)` esetén jelezd, hogy nincs módosítható sor.
2. **Két külön hiba, 6 perc.** Próbáld ki a `(99, 10, 40)` és a `(2, 20, 101)` beszúrást külön-külön. A 99-es kulcs nem létezik, a 101-es pont túllépi a megengedett értéket. Figyeld meg a `sqlite_errorname` értékét, és igazold, hogy egyik sor sem került be.
3. **Összesítés, 7 perc.** Kurzusonként jelenítsd meg a jelentkezők és a ponttal rendelkezők számát. Az üres kurzus is szerepeljen. Az eredeti állapotban a `10`, `20`, `30` kurzus eredménye rendre `(3, 2)`, `(1, 1)`, `(0, 0)`. Az 1. feladat sikeres módosítása után az első pár `(3, 3)`.

<details>
<summary>Ellenőrzési segítség</summary>

- Az `UPDATE felvetel SET pont = ? WHERE hallgato_id = ? AND kurzus_id = ?` után `rowcount == 0`, ha nincs találat; `with con:` blokkon kívül ellenőrizd a várt hibát.
- A két kényszersértés: `SQLITE_CONSTRAINT_FOREIGNKEY` és `SQLITE_CONSTRAINT_CHECK`. Utána a 20-as kurzuson továbbra is csak Anna van. Éles alkalmazásban a nem várt hibát engedd tovább vagy naplózd egyértelmű diagnosztikával.
- A `kurzus` legyen a `LEFT JOIN` bal oldala. A két számláló: `COUNT(f.hallgato_id)` és `COUNT(f.pont)`. `COUNT(*)` az üres kurzus pótsorát is beleszámolná.

</details>

## 70–83 perc – Féléves feladat: technikai bemutató

Ez órai bemutatóminta, nem új beadási feltétel. A saját projektetekhez induljatok a [6. gyakorlat féléves ER-tervéből](lesson6.md#féléves-feladat--er-terv). Párokban készüljetek, majd két csoport mutasson be egy működő adatkezelési útvonalat. **3 perc felkészülés, 2 × 4 perc bemutató, 2 perc visszajelzés.**

1. Mutasd a saját relációs sémád egy kapcsolatát. Nevezd meg a meghatározó üzleti szabályt, a kulcsot és egy szükséges kényszert.
2. Futtass egy paraméterezett lekérdezést és egy sikeres írást. Mutasd meg a ténylegesen újraolvasott eredményt.
3. Adj be egy olyan mintát, amely szabályt sért. Mondd el, hol keletkezik a hiba, és hogyan ellenőrizted, hogy az adatok konzisztensen maradtak.

Ha a saját adatbázis még nincs készen, a fenti kurzuspéldával gyakorold a bemutatót.

## 83–90 perc – Kilépőkérdések

1. Az SQL végrehajtásának melyik rétege választ indexet, melyik futtat bájtkódot, és melyik kezeli a lapokat?
2. Miért nem ugyanaz a `with con:` és a `with closing(con):`?
3. A két sorból az első érvényes, a második hibás. Hol legyen a hibakezelő, ha egyik sor sem maradhat az adatbázisban?

**Internetes források:** [SQLite – a motor architektúrája](https://www.sqlite.org/arch.html), [SQLite – tranzakciók](https://www.sqlite.org/lang_transaction.html), [SQLite – idegen kulcsok](https://www.sqlite.org/foreignkeys.html), [PEP 249 – Python Database API 2.0](https://peps.python.org/pep-0249/), [Python 3.12 – `sqlite3` dokumentáció](https://docs.python.org/3.12/library/sqlite3.html).
