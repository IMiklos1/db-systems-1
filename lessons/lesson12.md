# 12. gyakorlat – Java JDBC és SQLite

**Időtartam:** 90 perc. **Eszköz:** JDK 17 vagy újabb és az Xerial SQLite JDBC-meghajtó. A labornak saját adatbázisa van, a [11. gyakorlat](lesson11.md) futtatása nem feltétel. **Cél:** kapcsolódj JDBC-n keresztül, olvass és módosíts paraméterezett SQL-lel, és ellenőrizd a biztos visszagörgetést.

| Perc | Tevékenység |
| --- | --- |
| 0–12 | JDK, meghajtó és classpath beállítása |
| 12–30 | JDBC-architektúra, típusok és erőforrások |
| 30–55 | Vezetett labor: kapcsolódás, lekérdezés és tranzakció |
| 55–77 | Önálló JDBC-feladatok és negatív tesztek |
| 77–85 | Páros ellenőrzés és Python–Java összehasonlítás |
| 85–90 | Kilépőkérdések |

## 0–12 perc – Előkészítés

A `java -version` és a `javac -version` mutasson legalább 17-es JDK-t. Töltsd le a [3.51.3.0-s SQLite JDBC JAR-t](https://repo.maven.apache.org/maven2/org/xerial/sqlite-jdbc/3.51.3.0/sqlite-jdbc-3.51.3.0.jar) a saját gyakorlómappádba. A fájl neve legyen `sqlite-jdbc-3.51.3.0.jar`. Maven nem szükséges. A JAR a támogatott platformokhoz natív SQLite-könyvtárakat is tartalmaz.

A lenti forrást `FelvetelLabor.java` néven, UTF-8-ban mentsd. Futtatás Windows alatt:

```shell
javac -encoding UTF-8 -cp "sqlite-jdbc-3.51.3.0.jar" FelvetelLabor.java
java -cp ".;sqlite-jdbc-3.51.3.0.jar" FelvetelLabor lab12.sqlite3
```

Linuxon/macOS-en a classpath elválasztója kettőspont: `java -cp ".:sqlite-jdbc-3.51.3.0.jar" FelvetelLabor lab12.sqlite3`. A pont az osztályfájlt tartalmazó aktuális mappa. **Új adatbázisfájlnevet használj**; a program nem írja felül a meglévő táblákat. `No suitable driver` esetén ellenőrizd a JAR nevét, helyét és a `-cp` kapcsolót. Ha az első parancs hibát ad, javítsd a fordítási hibát a futtatás előtt.

## 12–30 perc – Mi a JDBC?

Az alkalmazás a `java.sql` felületeket használja, a meghajtó pedig az adott adatbázismotorhoz kapcsolja őket. Az Xerial esetében nincs külön szerver: a Java-meghajtó natív SQLite-ot hív. Egy kliens–szerver adatbázis meghajtója ehelyett hálózaton is kommunikálhat. A JDBC hordozható programozási felület, nem garantálja az SQL-dialektus hordozhatóságát.

```mermaid
flowchart LR
    A[Java-alkalmazás] --> J[JDBC java.sql]
    J --> X[Xerial SQLite JDBC]
    X --> S[Natív SQLite-motor]
    S --> F[(Adatbázisfájl)]
```

| Típus | Feladat |
| --- | --- |
| `DriverManager`, `DataSource` | Kapcsolat létrehozása. Itt a `DriverManager` kap egy `jdbc:sqlite:` URL-t; konfigurált alkalmazásokban gyakori a `javax.sql.DataSource`. |
| `Connection` | Adatbázis-kapcsolat, automatikus jóváhagyás, `commit()` és `rollback()`. |
| `Statement` | Rögzített SQL futtatása; itt séma és `PRAGMA`. |
| `PreparedStatement` | `?` helyőrzők megkötése `setInt`, `setString`, `setNull` stb. metódusokkal. Az első paraméter indexe **1**. |
| `ResultSet` | A mutató kezdetben az első sor előtt van. A `next()` léptet; `false` jelzi a végét. |
| `SQLException` | Meghajtó- vagy adatbázishiba. A hibakód és az SQLState meghajtófüggő diagnosztika lehet. |

Az `executeQuery()` eredményhalmazt ad; az `executeUpdate()` módosításnál érintett sorszámot ad vissza. A `try`-with-resources bezárja a kapcsolatot, utasítást és eredményhalmazt, de nem helyettesíti a tranzakció sikeres vagy hibás lezárását. A JDBC új kapcsolaton alapértelmezésben automatikus jóváhagyást használ; több összetartozó íráshoz ezt ki kell kapcsolni. A `?` értéket jelöl, nem táblanevet vagy SQL-szerkezetet.

## 30–55 perc – Vezetett labor

Az összetett kulcs kizárja az ismételt felvételt. Pontot még nem kötelező rögzíteni; ha van, 0 és 100 közötti. A két idegen kulcs biztosítja, hogy a felvételhez létező hallgató és kurzus tartozzon.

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

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.sql.Types;
import org.sqlite.SQLiteErrorCode;
import org.sqlite.SQLiteException;

public class FelvetelLabor {
    record Felvetel(int hallgatoId, int kurzusId, Integer pont) {}

    static void idegenKulcsok(Connection con) throws SQLException {
        try (Statement stmt = con.createStatement()) {
            stmt.execute("PRAGMA foreign_keys = ON");
            try (ResultSet rs = stmt.executeQuery("PRAGMA foreign_keys")) {
                if (!rs.next() || rs.getInt(1) != 1) {
                    throw new SQLException("Az idegen kulcsok nem aktivak.");
                }
            }
        }
    }

    static void letrehoz(Connection con) throws SQLException {
        try (Statement stmt = con.createStatement()) {
            stmt.executeUpdate("CREATE TABLE hallgato (id INTEGER PRIMARY KEY, nev TEXT NOT NULL)");
            stmt.executeUpdate("CREATE TABLE kurzus (id INTEGER PRIMARY KEY, cim TEXT NOT NULL)");
            stmt.executeUpdate("""
                CREATE TABLE felvetel (
                    hallgato_id INTEGER NOT NULL REFERENCES hallgato(id),
                    kurzus_id INTEGER NOT NULL REFERENCES kurzus(id),
                    pont INTEGER CHECK (pont BETWEEN 0 AND 100),
                    PRIMARY KEY (hallgato_id, kurzus_id)
                )
                """);
            stmt.executeUpdate("INSERT INTO hallgato VALUES (1, 'Anna'), (2, 'Béla'), (3, 'Cili')");
            stmt.executeUpdate("INSERT INTO kurzus VALUES (10, 'SQL'), (20, 'Modellezés'), (30, 'Projekt')");
        }
    }

    static void beszur(Connection con, Felvetel... felvetelek) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement(
                "INSERT INTO felvetel (hallgato_id, kurzus_id, pont) VALUES (?, ?, ?)")) {
            for (Felvetel f : felvetelek) {
                ps.setInt(1, f.hallgatoId());
                ps.setInt(2, f.kurzusId());
                if (f.pont() == null) {
                    ps.setNull(3, Types.INTEGER);
                } else {
                    ps.setInt(3, f.pont());
                }
                ps.executeUpdate();
            }
        }
    }

    static void nevsor(Connection con, int kurzusId) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement("""
                SELECT h.nev, f.pont
                FROM felvetel AS f JOIN hallgato AS h ON h.id = f.hallgato_id
                WHERE f.kurzus_id = ?
                ORDER BY h.id
                """)) {
            ps.setInt(1, kurzusId);
            try (ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {
                    int pont = rs.getInt("pont");
                    boolean hianyzik = rs.wasNull();
                    System.out.printf("%d | %s | %s%n", kurzusId, rs.getString("nev"),
                            hianyzik ? "NULL" : Integer.toString(pont));
                }
            }
        }
    }

    static void visszagorget(Connection con, SQLException hiba) throws SQLException {
        try {
            con.rollback();
        } catch (SQLException rollbackHiba) {
            hiba.addSuppressed(rollbackHiba);
            throw hiba;
        }
    }

    public static void main(String[] args) throws SQLException {
        if (args.length != 1 || args[0].isBlank() || args[0].equals(":memory:")) {
            throw new IllegalArgumentException("Hasznalat: FelvetelLabor uj-adatbazis.sqlite3");
        }
        String url = "jdbc:sqlite:" + args[0];
        try (Connection con = DriverManager.getConnection(url)) {
            idegenKulcsok(con);
            con.setAutoCommit(false);
            try {
                letrehoz(con);
                beszur(con, new Felvetel(1, 10, 70), new Felvetel(2, 10, null),
                        new Felvetel(1, 20, 90), new Felvetel(3, 10, 85));
                con.commit();
            } catch (SQLException hiba) {
                visszagorget(con, hiba);
                throw hiba;
            }

            boolean duplaFelvetel = false;
            try {
                beszur(con, new Felvetel(3, 20, 80), new Felvetel(1, 10, 100));
            } catch (SQLException hiba) {
                visszagorget(con, hiba);
                if (!(hiba instanceof SQLiteException sqliteHiba)
                        || sqliteHiba.getResultCode() != SQLiteErrorCode.SQLITE_CONSTRAINT_PRIMARYKEY) {
                    throw hiba;
                }
                duplaFelvetel = true;
                System.out.println("A dupla felvetel miatt a teljes csomag visszagordult.");
            }
            if (!duplaFelvetel) {
                con.rollback();
                throw new IllegalStateException("A dupla felvetel nem okozott hibat.");
            }
        }

        try (Connection con = DriverManager.getConnection(url)) {
            idegenKulcsok(con);
            nevsor(con, 10);
            nevsor(con, 20);
        }
    }
}
```

**Várt kimenet:**

```text
A dupla felvetel miatt a teljes csomag visszagordult.
10 | Anna | 70
10 | Béla | NULL
10 | Cili | 85
20 | Anna | 90
```

A `record` egy típusos adatcsomag; az `Integer` itt azért nem `int`, mert hiányzó értéket is tárolhat. A `getInt` SQL `NULL` esetén `0`-t ad, ezért közvetlenül utána hívjuk a `wasNull()`-t. A 20-as kurzuson Cili hiánya mutatja, hogy a **csomag első, érvényes sora is** visszagördült. A hibás kulcsot az Xerial hibakódja azonosítja; a váratlan `SQLException` továbbmegy, nem számít sikernek.

## 55–77 perc – Önálló feladatok

1. **Paraméterezett módosítás, 8 perc.** Készíts `pontotModosit` metódust. Használd a `SET pont = ? WHERE hallgato_id = ? AND kurzus_id = ?` feltételt; a program írja ki az érintett sorszámot, és a hívó hagyja jóvá a tranzakciót. Állítsd Béla pontját először `0`-ra, majd `null`-ra. A `10 | Béla | 0` és `10 | Béla | NULL` kimenet különbözzön. A `(2, 30)` párnál az eredmény `0` érintett sor.
2. **Idegenkulcs-hiba, 7 perc.** A visszagörgetési demonstrációban tartsd meg Cili érvényes első sorát, a második sort cseréld a `(99, 10, 60)` felvételre. Ellenőrizd az `SQLITE_CONSTRAINT_FOREIGNKEY` hibakódot és módosítsd a várt kódot, illetve a kiírást. Új adatbázisfájllal futtass: a 20-as kurzuson továbbra is csak Anna marad. Indokold meg, mi változna, ha az idegen kulcsok nem lennének bekapcsolva.
3. **Üres kurzus kezelése, 7 perc.** Listázd a 30-as kurzust is. Írj ki `Nincs felvétel` üzenetet, ha `rs.next()` már az első hívásnál hamis; közben a nem üres lekérdezés első sora se vesszen el.

<details>
<summary>Ellenőrzési segítség</summary>

- A pont a módosítás első paramétere; használd a beszúrásban látott `setNull(1, Types.INTEGER)` mintát. Az érintett sorszámot `executeUpdate()` adja.
- A `PRAGMA foreign_keys = ON` kapcsolatonként értendő. Új kapcsolatnál még `setAutoCommit(false)` előtt aktiváld. A puszta hibaüzenet nem igazolja a rollbacket: az eredményt új kapcsolatból kérdezd le.
- Az üres eredmény ágazhat `if (!rs.next())` alapján; a nem üres ágban a már elért első sort `do ... while (rs.next())` ciklussal is kiírhatod.

</details>

## 77–85 perc – Páros ellenőrzés

Felváltva adjatok egymásnak egy érvényes és egy érvénytelen felvételt. Az ellenőrző fél jósolja meg a kulcs-, tranzakció- és kimeneti hatást, majd a futtató igazolja azt. Vessétek össze a Java és a Python megoldást: hol történik a paraméterkötés, a kapcsolat bezárása és a visszagörgetés? A példa sémája és az üzleti szabály nem változik, az API és a tranzakció kezelése igen.

## 85–90 perc – Kilépőkérdések

1. Mi a különbség a `PreparedStatement` létrehozása és az SQL paramétereinek megadása között?
2. Miért nem elegendő a `getInt` a `NULL` és a `0` megkülönböztetéséhez?
3. Milyen kimenettel lepleznéd le, ha a két beszúrás véletlenül külön tranzakcióban futott?

**Internetes források:** [Java SE – JDBC csomagáttekintés](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/package-summary.html), [Connection](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Connection.html), [PreparedStatement](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/PreparedStatement.html), [ResultSet](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/ResultSet.html), [Xerial SQLite JDBC](https://github.com/xerial/sqlite-jdbc), [SQLite – idegen kulcsok](https://www.sqlite.org/foreignkeys.html).
