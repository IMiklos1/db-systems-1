# Adatbázisrendszerek I – Gyakorlati jegyzetek

A számozás az első kilenc leckénél az órai forráscsomagokat, a 10–12. leckénél az ütemterv heteit követi. A jegyzetek az eredeti csomagok nélkül használhatók. Ahol az egyik lecke a másik mintaadataira épül, ezt a lecke elején jelezzük.

Az ER-modellek és relációs sémák Mermaid-ábrái GitHubon és más Mermaidet támogató Markdown-nézetekben jelennek meg. A fogalmi ábrákon a felirat megmondja, hány célpéldány tartozhat egy forráspéldányhoz; a varjúlábas sémáknál a cél végén olvasd le a számosságot. `PK` = elsődleges kulcs, `FK` = idegen kulcs, `UK` = egyedi kulcs.

**Tárgy:** GEIAL322-B2 · **Félév:** 2026/2027 ősz. A gyűjtemény kilenc eredeti gyakorlatot és három, az ütemterv alapján készült, egyenként 90 perces kiegészítő gyakorlatot tartalmaz.

Az adatbázisos példák Oracle SQL-t használnak. Az APEX **SQL Workshop → SQL Commands** felületén egy utasítást, a **SQL Scripts** felületen több utasításból álló blokkot futtathatsz. Használj elkülönített gyakorlósémát: több gyakorlat azonos nevű, de eltérő szerkezetű táblákkal dolgozik. A 8–9. lecke viszont ugyanarra a sémára épül. Az első két lecke helyi fájlkezelést tanít; a 11–12. lecke Python- és Java-klienseit az APEX-en kívül kell futtatni, közvetlen Oracle-adatbáziskapcsolattal.

| Gyakorlat | Dátum (2026) | Téma |
| --- | --- | --- |
| [1.](lessons/lesson1.md) | szeptember 9. | Szöveges és bináris fájlok C-ben és Pythonban |
| [2.](lessons/lesson2.md) | szeptember 16. | Bináris rekordok és B-fa Pythonban |
| [3.](lessons/lesson3.md) | szeptember 30. | ER-alapok és ERDPlus |
| [4.](lessons/lesson4.md) | október 7. | ER-tervezési esettanulmányok |
| [5.](lessons/lesson5.md) | október 21. | ER-modell leképezése relációs sémára |
| [6.](lessons/lesson6.md) | november 4. | Relációs algebra, Oracle SQL és féléves feladat |
| [7.](lessons/lesson7.md) | november 11. | SQL DDL és DML: dolgozók és osztályok |
| [8.](lessons/lesson8.md) | november 18. | SQL-lekérdezések a 66–136. dia alapján |
| [9.](lessons/lesson9.md) | november 25. | Összekapcsolások, halmazműveletek és al-lekérdezések |
| [10.](lessons/lesson10.md) | ütemterv, 10. hét | Dekompozíció, denormalizálás és N1NF |
| [11.](lessons/lesson11.md) | ütemterv, 11. hét | SQLite-architektúra, Python DB-API és féléves bemutató |
| [12.](lessons/lesson12.md) | ütemterv, 12. hét | Java JDBC és SQLite |

**Kiegészítő gyakorlás:** [SQL-munkafüzet: dolgozók, osztályok, projektek és bérsávok](lessons/sql-munkafuzet.md) · [Oracle SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/)

**Vizsgafelkészülés:** [Témánként válogatott kérdések a gyakorlati anyaghoz](vizsgakerdesek/README.md)
