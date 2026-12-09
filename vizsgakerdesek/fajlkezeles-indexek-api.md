# Fájlkezelés, indexek és adatbázis-API

[Vissza a kérdésgyűjteményhez](README.md) · Gyakorlat: [1.](../lessons/lesson1.md), [2.](../lessons/lesson2.md), [7.](../lessons/lesson7.md), [11.](../lessons/lesson11.md), [12.](../lessons/lesson12.md)

## C fájlkezelés

1. Egy C-program szöveges fájlt nyit, ír, visszaolvas és bezár. Milyen függvényeket használnál? Add meg a fontosabb paramétereket és azt is, miből veszed észre a hibát. Hasonlítsd össze az olvasó, felülíró és hozzáfűző megnyitást.  
   **Forrás:** `IMG_6997.jpg` 1.; `IMG_0320.JPG` 1.

## B-fa, indexelés, párhuzamosság

1. Rajzolj egy B-fa-csomópontot, és magyarázd el, mit tárol. Mutasd be a beszúrást olyan példán, amelyben csomópontot kell osztani. Mitől függ egy keresés költsége? Mi a fa előnye a soros bejáráshoz képest?  
   **Forrás:** `20101215A1.jpg` 1.; `20100521.jpg` 1.; `IMG_8354.JPG` 1.; `IMG_0182.JPG` és `IMG_0319.JPG` 1.; `ab_tetelek.txt` 3.
2. Mikor segít egy index egy rekord megtalálásában? Írd le, hogyan hozol létre és törölsz egy indexet SQL-ben, és milyen költséget okozhat a karbantartása.  
   **Forrás:** `20030507M.pdf` B/1.; `20100114.jpg` 3.; `IMG_0318.JPG` 1.
3. Két munkamenet ugyanazt az értéket olvassa, majd mindkettő a saját olvasása alapján frissít. Mutass olyan sorrendet, amelyben az egyik módosítás elveszik.  
   **Forrás:** `ab_tetelek.txt` 2. tétel gyakorlathoz kapcsolódó része.

## Adatbázisrétegek és SQL-API

1. Magyarázd el, milyen feladatot végez az adatbázismotor, és mi a kliens vagy meghajtó szerepe.  
   **Forrás:** `20100114.jpg` 1.; `ab_tetelek.txt` 2., 27. tétel kapcsolódó része.
2. Mutasd be az SQL-API-k használatát egy paraméteres lekérdezéssel: kapcsolat, paraméterátadás, végrehajtás, az eredménysorok feldolgozása és az erőforrások lezárása. Vesd össze a beágyazott SQLite megközelítését egy meghajtón keresztüli kapcsolattal.  
   **Forrás:** `20110606A2.jpg` B-kérdéssor; `IMG_6998.jpg` 4.; `IMG_8353.JPG` 3.
3. **Kitekintés — SQLite C API:** milyen lépésekben kérnéd le és dolgoznád fel a dolgozók nevét a natív C-felületen? A 11–12. gyakorlat ugyanezt az életciklust más felületeken tanítja; a natív C-függvények nem azonosak a Python- vagy JDBC-hívásokkal.  
   **Forrás:** `IMG_0318.JPG` 3.
