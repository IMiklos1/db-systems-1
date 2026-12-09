# Relációs algebra és SQL-megfelelők

[Vissza a kérdésgyűjteményhez](README.md) · Gyakorlat: [6.](../lessons/lesson6.md), [8.](../lessons/lesson8.md), [9.](../lessons/lesson9.md)

## Műveletek

1. Mutasd be az egyoperandusú műveleteket: jelölés, bemenet és eredmény. A szelekcióra és a projekcióra adj SQL-példát. Mikor kell a projekció halmazjellegéhez `DISTINCT`?  
   **Forrás:** `20071229.jpg` 1.; `20100114.jpg` 2.; `IMG_0320.JPG` 2.; `ab_tetelek.txt` 13.
2. Vezesd le a feltételes illesztést Descartes-szorzatból és szelekcióból. Hasonlítsd össze a belső, külső és félillesztést, és írd fel az SQL-megfelelőiket. Mutass pár nélkül maradó sort is.  
   **Forrás:** `20080104.jpg` 2.; `20100122.jpg`; `20101215A1.jpg` 6–7.; `20110606A1.jpg` 6.; `IMG_6998.jpg` 2.; `IMG_6997.jpg` 2.; `IMG_8353.JPG` 2.; `IMG_8354.JPG` 2.; `IMG_0320.JPG` 2.; `IMG_0318.JPG` 2.; `IMG_0182.JPG` és `IMG_0319.JPG` 2.
3. Hasonlítsd össze az uniót, metszetet és különbséget. Mikor alkalmazhatók a bemeneti relációkra? Mutasd be a metszetet SQL-ben is.  
   **Forrás:** `ab_tetelek.txt` 14.; `IMG_0320.JPG` 2.
4. Add meg a csoportképzés és az osztás jelölését és jelentését. Egy kis saját példán mutasd be, hogyan olvasod ki az osztással, hogy kik teljesítenek **minden** előírt feltételt, és hogyan fejezhető ki ugyanez SQL-ben.  
   **Forrás:** `20080107.jpg` és `minta20080107.doc` 3.; `20080125.jpg` 2.; `IMG_6998.jpg` 2.; `IMG_6997.jpg` 2.; `IMG_8353.JPG` 2.; `ab_tetelek.txt` 14.

## Adott sémára írt kifejezések

| Téma és séma | Feladatok | Forrás |
| --- | --- | --- |
| `KONYV(cim, isbn, kiado, ar, ev, kategoria)`, `KIADO(kod, varos, nev)` | Add meg az X kategóriában könyvet kiadó cégek nevét; külön keresd meg a legdrágább könyv kiadóját. | `20080125.jpg` 2.; `20080125M.doc`, `20080128M.doc` megoldásrésze |
| `KONYV(kod, cim, ar, kategoria, kiado, szerzo)`, `SZERZO(kod, nev, kor, varos)` | Számold meg az X nevű szerző könyveit; add meg azokat a szerzőket, akiknek nincs X kategóriájú könyvük. | `20080128.jpg` 2. |
| `RENDELES(kod, vevonev, termekkod, datum, darab)`, `TERMEK(kod, nev, egysegar, kategoria)` | Számold ki a rendelt összdarabszámot termékkódonként; keresd az átlagegységárnál drágább termékek nevét. | `20091230.jpg` 2–3.; `20091230M.jpg` |
| `TERMEK(kod, nev, gyarto, kategoria, egysegar, darab)`, `GYARTO(kod, nev, varos)` | Keresd meg az X városban gyártott termékek nevét, valamint az átlagos egységárnál drágább termékek és gyártóik nevét. | `20100521.jpg` 3., 5. |

A hálós adatmodellre és relációs kalkulusra vonatkozó részek nem tartoznak ebbe a gyakorlati válogatásba.
