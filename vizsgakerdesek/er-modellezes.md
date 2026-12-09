# ER-modellezés és relációs séma

[Vissza a kérdésgyűjteményhez](README.md) · Gyakorlat: [3.](../lessons/lesson3.md), [4.](../lessons/lesson4.md), [5.](../lessons/lesson5.md)

## Fogalmi modellből táblák

1. Milyen lépéseken át jutsz el az összegyűjtött követelményektől a fogalmi modellen és a relációs sémán át a megvalósításig?  
   **Forrás:** `20110606A1.jpg` 1.; `ab_tetelek.txt` 4.
2. Mutasd be az ER-attribútumok fajtáit és jelölését. Mutass példát arra, mi lesz az egyszerű, összetett, többértékű, kulcs- és származtatott attribútumból a relációs modellben. A többértékű példánál add meg a létrejövő tábla kulcsait is.  
   **Forrás:** `20080104.jpg` és `minta20080104.doc` 1.; `20091230.jpg` 1.; `20110606A1.jpg` 2., 5.; `20101215A1.jpg` 2.; `IMG_6998.jpg` 2.; `IMG_0182.JPG` és `IMG_0319.JPG` 1.
3. Képezd le az 1:1, 1:N és N:M kapcsolattípust relációs sémára. A példáidban mutasd meg az idegen kulcs helyét, a kötelező részvétel kezelését és azt, hogyan tárolod az N:M kapcsolat saját attribútumát.  
   **Forrás:** `20101215A1.jpg` 5.; `20100122.jpg` EER-kérdése; `IMG_0320.JPG` 1.; `IMG_8354.JPG` 2.
4. **Kitekintés — UML:** hasonlítsd össze az EER kapcsolati jelöléseit az UML-osztálydiagram kapcsolatainak jelölésével. Mutass példát ugyanannak a számosságnak a kétféle megadására.  
   **Forrás:** `IMG_0318.JPG` 1.

## Adatbázis-tervezési feladatok

1. **Termék és alkatrész.** A `TERMEK(tkod, nev, ear, kategoria)` és `ALKATRESZ(akod, nev, ear)` táblához tervezz bővítést. Egy termékhez több alkatrész kellhet, egy alkatrész több termékben előfordulhat. Az egy termékhez szükséges darabszámot is rögzítsd. Add meg a kulcsokat és a mennyiségre vonatkozó megszorítást. A sémát az [alkatrészes SQL-feladatokban](sql-lekerdezesek.md#termék-és-alkatrész) használhatod.  
   **Forrás:** `IMG_0182.JPG` és `IMG_0319.JPG` 5.
2. **Egy panasz, több termék.** A `PANASZ(pkod, termek, datum, vevo, szint)` kezdetben egy termékre hivatkozik. Alakítsd át a sémát úgy, hogy több terméket is meg lehessen adni ugyanabban a panaszban, és a panasz szövege termékenként eltérhessen. Mi marad a panasz fejében, és mi kerül a kapcsolótáblába?  
   **Forrás:** `IMG_6997.jpg` 5.
