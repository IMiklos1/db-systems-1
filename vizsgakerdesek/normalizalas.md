# Függőségek, normalizálás és dekompozíció

[Vissza a kérdésgyűjteményhez](README.md) · Gyakorlat: [10. Normálformák: mikor bontsunk szét egy táblát?](../lessons/lesson10.md)

## Elmagyarázandó kérdések

1. Mutasd meg egy táblán, hogyan vezet a redundancia módosítási, beszúrási vagy törlési anomáliához. Mit változtatna ezen a normalizálás?  
   **Forrás:** `20080104.jpg` és `minta20080104.doc` 3.; `20080107.jpg` és `minta20080107.doc` 2.; `IMG_6997.jpg` 4.; `IMG_6998.jpg` 3.; `IMG_0320.JPG` 4.; `IMG_8353.JPG` 4.
2. Hasonlítsd össze az 1NF, 2NF, 3NF és BCNF feltételeit. Adj példát 3NF-es, de nem BCNF-es sémára; mutasd meg a problémás függőséget. Külön változat: adj 2NF-es, de nem BCNF-es példát, illetve indokold, hogy a BCNF miért vonja maga után a 2NF-et.  
   **Forrás:** `20030507M.pdf` A/2. és B/3.; `20100122.jpg`; `20091230.jpg` 4.; `20110606A1.jpg` 9.; `20100114.jpg` 4.; `20100521.jpg` 4.; `IMG_0318.JPG` 4.
3. Mit jelent a veszteségmentesség? Adj két táblára bontási feltételt (a forrásokban Heath tétele is szerepel), és mutass olyan rossz bontást, amelynek illesztése hamis sorokat hoz létre.  
   **Forrás:** `20030507M.pdf` A/4.; `20080104.jpg` és `minta20080104.doc` 3.; `20110606A1.jpg` 10.; `20101215A1.jpg` 9.; `IMG_6997.jpg` 4.; `IMG_8354.JPG` 4.; `ab_tetelek.txt` 24.
4. Mi a különbség a veszteségmentesség és a függőségmegőrzés között? Melyik tulajdonság hiányzik, ha a résztáblák külön-külön elfogadnak egy állapotot, de az összeillesztett eredmény megsérti az eredeti szabályt?  
   **Forrás:** `20030507M.pdf` B/4.; `20071229.jpg` 3.; `20080107.jpg` és `minta20080107.doc` 2.; `20080128.jpg` 4.; `20100122.jpg`; `20101215A1.jpg` 10.; `IMG_6998.jpg` 3.; `IMG_8353.JPG` 4. A régi lapok ezt a kérdéskört *független felbontásként* is tárgyalják; a név szerinti tétel és az atomiság külön elméleti kitekintés.
5. Mit jelent egy attribútumhalmaz lezárása, és hogyan találhatsz vele jelölt kulcsot? Az `F = {A → CD, D → E}` példán számold ki `A⁺` és `D⁺` értékét, majd adj meg egy további, ezekből levezethető függőséget.  
   **Forrás:** `20080125.jpg` 4.; `ab_tetelek.txt` 23. A vizsgalap a teljes függőséghalmaz lezárására kérdez rá; az attribútumlezárás itt ehhez kapcsolódó gyakorlólépés.

## Felbontás adott függőségekkel

Mindegyik példánál keresd meg a jelölt kulcsokat, jelöld meg a sértő függőségeket, majd bontsd fel a sémát BCNF-ig. Minden lépésnél indokold a veszteségmentességet. Ahol a forrás csak annyit mond, hogy „normalizáld”, a BCNF itt egységes gyakorlási cél.

| Forrás | Séma | Megadott függőségek |
| --- | --- | --- |
| `20030507M.pdf` A/2. | `R(A,B,C,D,E,H)` | `B → A`; `BD → E`; `BD → C`; `C → H` |
| `20030507M.pdf` B/3. | `R(A,B,C,D,E)` | `AB → E`; `A → D`; `AB → A`; `D → C` |
| `20080107.jpg`, `minta20080107.doc` 2. | `R(A,B,C,D,E)` | `B → D`; `EA → C`; `AB → AD`; `E → A` |
| `20080128.jpg` 4. | `R(A,B,D,E,X)` | `X → A`; `XB → B`; `XD → ED`; `E → B` |
| `20100521.jpg` 4. | `R(A,B,C,D,E)` | `AB → CD`; `A → E`; `E → B` |
| `IMG_6997.jpg` 4. | `R(A,B,C,D,E)` – az attribútumlista a függőségekből következik | `AB → AC`; `D → B`; `C → E` |
| `IMG_8354.JPG` 4. | `R(A,B,C,D,E)` | `A → B`; `B → BC`; `D → E` |
| `IMG_0182.JPG`, `IMG_0319.JPG` 4. | `R(A,B,C,D,E,F)` | `AB → C`; `D → B`; `C → E`; `A → F` |

**Forráshibás változat:** a `20100114.jpg` 4. feladata `R(A,B,C,D,E)` sémát, de `C → FC` függőséget ad meg az `A → C`, `E → B`, `AE → D` mellett. `F` nem része a nyomtatott sémának. Önálló gyakorláshoz választhatsz kimondott feltételezést (például `F` hozzáadása a sémához), de ez nem igazolt javítása az eredetinek.

## Kapcsolódó elméleti kitekintés

- Hogyan készítenél irreducibilis FD-magot? Magyarázd el a jobb oldalak bontását, a fölösleges bal oldali attribútumok és a levezethető függőségek elhagyását.  
  **Forrás:** `20030507M.pdf` A/4.; `20091230.jpg` 4.; `20110606A2.jpg` B-kérdéssor; `IMG_8354.JPG` 4.; `ab_tetelek.txt` 23.
- A ZIP-ben nem volt külön, egyértelműen denormalizálásként vagy N1NF-ként megnevezett feladat. A tárolt összesítés és a frissítés kérdéséhez a [nézetes és materializált nézetes feladat](sql-szerkezet-es-modositas.md#nézetek-és-jogosultságok) áll közel; a lecke saját példája ezért nem szerepel itt archív vizsgakérdésként.
