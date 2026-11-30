# 3. gyakorlat – Az ER-modell alapjai

**Dátum:** 2026. szeptember 30.  
**Cél:** üzleti követelményekből adatbázis-kezelőtől független fogalmi modellt készíteni, majd ellenőrizni, hogy a modell a megengedett és a tiltott eseteket is helyesen kezeli.

## 1. A követelménytől az adatbázisig

Az **ER-modell** (Entity–Relationship, egyed–kapcsolat modell) megmutatja, milyen dolgokról tartunk nyilván adatot, hogyan azonosítjuk őket, és milyen szabályok szerint kapcsolódnak. Nem MySQL- vagy Oracle-táblákat rajzolunk, hanem olyan fogalmi tervet, amelyet az üzleti oldal és a fejlesztő együtt tud ellenőrizni. Ha rögtön táblákat készítünk, a követelmények könnyen szétszóródnak a kódban. A jó fogalmi terv segít elkerülni a felesleges másolatokat és az eltérő értékekre frissített adatokból eredő hibákat; ezután lehet relációs sémát, majd SQL DDL-t készíteni.

**Példa a leképzésre:** egy valós áru adataiból először a `Termék` egyedtípust és annak tulajdonságait azonosítjuk. A relációs tervben ebből lehet `Termék(id, név, cikkszám, ár, leírás)`, ahol az `id` elsődleges kulcs, a cikkszám külön egyedi, a név és a cikkszám szöveg, az ár pedig pontos decimális érték. Csak a fizikai megvalósításban kerül sor az adatok formázására és az SQL-műveletekre (`INSERT`, `UPDATE`).

### Egyedek és attribútumok

Az **egyedpéldány** egy konkrét személy, tárgy, esemény vagy elvont dolog (például egy adott hallgató, könyv vagy számla). Az azonos módon leírt példányok egy **egyedtípust** alkotnak, például `Hallgató`. Az **attribútum** egy egyed vagy egy kapcsolat tulajdonsága. Az **elsődleges kulcs** (`PK`) az azonosításra kiválasztott egyedi attribútum vagy attribútumegyüttes: két külön példány nem kaphat azonos kulcsértéket.

| Mit jelölünk? | Hogyan olvassuk? | ER-jelölés |
|---|---|---|
| Egyedtípus | Például `Hallgató`. | Téglalap |
| Egyszerű attribútum | A modellben nem bontjuk tovább, pl. `SzületésiDátum`. | Ovális |
| Kulcsattribútum | Például a hallgató egyedi azonosítója. | Aláhúzott név az oválisban |
| Összetett attribútum | Egy értéknek több része van, pl. `Cím(Város, Utca, Házszám)`. | A fő oválishoz további oválisok csatlakoznak |
| Többértékű attribútum | Egy példányhoz több érték tartozhat, pl. több telefonszám. Egy személy születési dátuma ezzel szemben szokásosan egyetlen érték. | Dupla körvonalú ovális |
| Származtatott attribútum | Más adatokból adódik, pl. életkor a születési dátumból és a vonatkozási napból. Nem önálló forrásadat. | Szaggatott körvonalú ovális |
| Kapcsolat | Például `Felveszi` a `Hallgató` és a `Kurzus` között. | Rombusz |

### Kapcsolatok, számosság és részvétel

A **maximum** adja a kapcsolat típusát: `1:1` (például ember–útlevél, ha csak az aktív útlevelet modellezzük), `1:N` (anya–gyermek) vagy `N:M` (hallgató–kurzus). A **minimum** ettől független: `0` esetén opcionális, `1` esetén kötelező a részvétel. Így egy `1:1` kapcsolat nem feltétlenül kötelező mindkét oldalon.

Az ERDPlus kapcsolatvégén a kör a nulla minimumot, a belső vonás a kötelező minimumot jelzi; a külső vonás az egyes, a varjúláb a többes maximum jele. Az **A → B** szöveges jelölés a jegyzetben ezt jelenti: *egy A példányhoz hány B kapcsolódhat?* A rajzon ezt a **B** végén olvasod le.

| A 9. dia négy jelölési esete | A → B | B → A |
|---|---|---|
| Jelöletlen kapcsolatvégek | Nincs megadva | Nincs megadva |
| Csak a maximum van jelölve | legfeljebb több (`N`) | legfeljebb egy (`1`) |
| Opcionális részvétel mindkét irányban | `0..N` | `0..1` |
| Kötelező részvétel mindkét irányban | `1..N` | `1..1` |

A **kapcsolati attribútum** arra válaszol, hogy *ebben a konkrét összerendelésben* mi történt. Például a tantárgyfelvétel ideje és a kapott jegy nem a hallgató vagy a kurzus önálló jellemzője. A fogalmi rajzon a `Hallgató`–`Kurzus` `N:M` kapcsolat maradhat közvetlen; relációs leképzéskor `Tantárgyfelvétel(hallgatóID, kurzusID, időpont, jegy)` kapcsolótáblává válik. Mindkét azonosító külső kulcs: egy felvételhez pontosan egy hallgató és egy kurzus tartozik, mindkét fő egyedhez több felvétel tartozhat. A pár a kapcsolótábla összetett kulcsa, ha ugyanaz a hallgató ugyanazt a kurzust csak egyszer veheti fel; ismétlés esetén új megkülönböztető adat kell, például a félév.

```mermaid
flowchart LR
    H[Hallgató] ---|"kurzusonként 0..N hallgató"| R{Felveszi}
    R ---|"hallgatónként 0..N kurzus"| K[Kurzus]
    R --- I([Időpont])
    R --- J([Jegy])
```

```mermaid
erDiagram
    HALLGATO ||--o{ TANTARGYFELVETEL : felvesz
    KURZUS ||--o{ TANTARGYFELVETEL : szerepel
    HALLGATO {
        int hallgatoID PK
    }
    KURZUS {
        int kurzusID PK
    }
    TANTARGYFELVETEL {
        int hallgatoID PK, FK
        int kurzusID PK, FK
        datetime idopont
        int jegy
    }
```

### Három tervezési lépés

1. **Keresd a főneveket:** mely fogalmaknak vannak önállóan nyilvántartott példányai? Nem minden főnévből lesz egyed; a cím gyakran attribútum.
2. **Keresd az igéket:** nevezd el a kapcsolatokat. Mindkét irányban kérdezd meg, hogy nulla, pontosan egy vagy több példány megengedett-e. Ha ugyanaz az egyedtípus szerepel mindkét végén, nevezd meg a szerepeket.
3. **Oszd ki az attribútumokat és a kulcsokat:** a tulajdonság egyetlen példányhoz vagy az összerendeléshez tartozik? Melyik összetett, többértékű, illetve levezethető? Próbáld ki a tervet megengedett és tiltott példákkal, mielőtt táblát hoznál létre.

## 2. Rajzolás az ERDPlusban

Az [ERDPlus](https://erdplus.com/) **Diagrams** nézetében válaszd a **New diagram** lehetőséget, adj nevet, jelöld be az **ER Diagram** típust (ne a **Relational Schema** típust), és kattints a **Create** gombra. Vedd fel az egyedeket, csatlakoztasd a kapcsolatokat, majd add meg az attribútumokat és a kapcsolatvégeket. Rekurzív kapcsolathoz jelöld ki az egyedet, és válaszd az **Add unary relationship** műveletet. Ilyenkor egyetlen téglalaphoz visszatérő két él lesz, nem két különböző egyedtípus. Az alapbeállítások helyett a feladat szövege alapján állítsd be a minimumokat és maximumokat.

## 3. Feladat – ABC modell

Rajzolj két egyedtípust, `A`-t és `E`-t. Egy `A`-hoz több `E` is tartozhat, egy `E` pontosan egy `A`-hoz tartozik. A megadott tulajdonságok: `A`-nál `B` (kulcs), `C`, `D` (részei `D1`, `D2`, `D3`); `E`-nél `F` (kulcs), `G`, `H`, `I` (többértékű). Az összerendelésnek van egy egyszerű `J` és egy számított `K` tulajdonsága.

**Megoldás:**

```mermaid
flowchart LR
    A[A] ---|"egy E-hez pontosan 1 A"| AE{A_E}
    AE ---|"egy A-hoz 0..N E"| E[E]
    A --- B(["B (kulcs)"])
    A --- C([C])
    A --- D(["D (összetett)"])
    D --- D1([D1])
    D --- D2([D2])
    D --- D3([D3])
    E --- F(["F (kulcs)"])
    E --- G([G])
    E --- H([H])
    E --- I(["I (többértékű)"])
    AE --- J([J])
    AE -.- K(["K (származtatott)"])
```

| Elem | Attribútumok és típusok |
|---|---|
| `A` | `B` (PK), `C` (egyszerű), `D(D1, D2, D3)` (összetett) |
| `E` | `F` (PK), `G`, `H` (egyszerűek), `I` (többértékű) |
| `A_E` (`A` ↔ `E`, `1:N`) | `J` (egyszerű), `K` (származtatott; a képlet nincs megadva) |

`A → E: 0..N`, `E → A: 1..1`. **Ellenőrzés:** egy `A` állhat önmagában; két `E` hivatkozhat ugyanarra az `A`-ra, de egy `E` nem tartozhat két `A`-hoz. Az `I` dupla ovális, nem `I1`, `I2`, … oszlopok sora; `J` és `K` a rombuszhoz csatlakozik, `K` szaggatott. A mintarajz az `A` végén csak az egyes maximumot jelöli, a `1..1` itt a szöveges követelményt teszi explicitté.

## 4. Feladat – Sárkánytűz Kalandor Céh

Egy szerepjátékban játékosok irányítják a kalandorokat. Tervezz modellt a felszerelésük nyilvántartására, a kezdők mentorálására, a céhházak vezetésére és a teljesített küldetésekre. Egy kezdőnek egyszerre pontosan egy veterán a mentora; egy veterán több kezdőt is vállalhat. Minden háznak egy vezetője van, és egy kalandor legfeljebb egy házat vezethet. Egy küldetést több kalandor teljesíthet, egy kalandor pedig több küldetést; a dátumot teljesítésenként kell rögzíteni. A küldetés fix aranyjutalmából számítsd ki a megjelenített XP-t.

**Megoldás – egyedek:**

| Egyed | Attribútumok |
|---|---|
| `Kalandor` | `KarakterID` (PK), `Név(Vezetéknév, Keresztnév)` (összetett), `Fegyver` (többértékű, pl. kard, íj, varázspálca) |
| `Céhház` | `Épületkód` (PK), `Helyszín` |
| `Küldetés` | `KüldetésID` (PK), `Aranyjutalom`, `XPJutalom` (származtatott: `10 × Aranyjutalom`) |

**Megoldás – kapcsolatok:**

```mermaid
flowchart LR
    K[Kalandor] --- ID(["KarakterID (kulcs)"])
    K --- Nev(["Név (összetett)"])
    Nev --- Vezetek([Vezetéknév])
    Nev --- Kereszt([Keresztnév])
    K --- F(["Fegyver (többértékű)"])
    K -->|"mentor: 0..N kezdő"| M{Mentorál}
    M -->|"kezdő: 1 mentor"| K
    K ---|"céhházanként 1 vezető"| V{Vezeti}
    V ---|"kalandoronként 0..1 céhház"| C[Céhház]
    C --- EK(["Épületkód (kulcs)"])
    C --- H([Helyszín])
    K ---|"küldetésenként 0..N kalandor"| T{Teljesítés}
    T ---|"kalandoronként 0..N küldetés"| Q[Küldetés]
    T --- DT([Teljesítés dátuma])
    Q --- QID(["KüldetésID (kulcs)"])
    Q --- A([Aranyjutalom])
    Q -.- XP(["XP-jutalom: 10 × aranyjutalom"])
```

| Kapcsolat | Egyik irány | Másik irány | Kapcsolati attribútum |
|---|---|---|---|
| `Mentorál` (`1:N`, rekurzív) | mentor → kezdő: `0..N` | kezdő → mentor: `1..1` | – |
| `Vezeti` (`1:1`) | kalandor → céhház: `0..1` | céhház → kalandor: `1..1` | – |
| `Teljesítés` (`N:M`) | kalandor → küldetés: `0..N` | küldetés → kalandor: `0..N` | `TeljesítésDátuma` |

A mentor és a kezdő ugyanannak a `Kalandor` egyedtípusnak a szerepei. A teljes kalandorhalmazban `0..1` mentor látszik, mert nem minden kalandor kezdő; a kezdőkre a pontosan egy mentor szabály külön érvényes. Céhháznál mindig a szöveges szabály szerint ellenőrizd a jelek irányát: a mintarajz `Vezeti` végpontjai a 9. dia jelölésével olvasva fel vannak cserélve. A `Teljesítés` minimumát a mintarajz nem adja meg; a nulla megengedi az új, még nem teljesített küldetést és az új kalandort. A feladat a felvételhez nem ír elő külön dátumot vagy státuszt; ha a megkezdett, de még nem teljesített küldetéseket is követni kellene, azt külön szabályként kell pontosítani.

**Ellenőrzés:** 50 aranyért 500 XP jelenik meg külön tárolt XP nélkül. Ugyanazt a küldetést két kalandor eltérő napokon teljesítheti. Egy ház vezető nélkül nem maradhat; a kalandornak nem kötelező házat vezetnie. Ha ugyanaz a kalandor egy küldetést többször is teljesíthet, a pár nem elég azonosítónak: külön `TeljesítésiEseményID` vagy a párhoz rendelt sorszám kell.

### Kiegészítő feladat – Hátasállatok

A feladat biztosan megadja, hogy a kalandorok hátasokat szerezhetnek (például lovat, farkast vagy sárkányt), valamint hogy a hátasnak globális azonosítója és beceneve van. A dia további követelmény előtt megszakad. Tervezd meg az ismert részt, majd írj le egy feltételezést a tulajdonlásról.

**Egy lehetséges megoldás:** `Hátasállat(HátasID [PK], Becenév)` erős egyed; opcionálisan `Faj` attribútum különbözteti meg a lovat és a sárkányt. Ha több hátasa lehet egy kalandornak, de egy hátasnak legfeljebb egy aktuális gazdája lehet, akkor a `Birtokol` kapcsolatban kalandor → hátas `0..N`, hátas → kalandor `0..1`. Ha gazdátlan hátast nem tartunk nyilván, ez utóbbi `1..1`. Azonos becenév megengedett, azonos `HátasID` nem. Ha a gazdacsere történetére is szükség van, a tulajdonlást kezdetet és véget tároló időszakként kell modellezni.

```mermaid
erDiagram
    KALANDOR |o..o{ HATASALLAT : birtokol
    HATASALLAT {
        int hatasID PK
        string becenev
        string faj "opcionális"
    }
```

## Forrás és lefedettség

A `3. gyakorlat 2026.09.30.` mappából: **`Adatbázisrendszerek 1_ Az ER modell alapjai.pptx`**, 1–12. dia (fogalmak, jelölések, tervezés és leképzés); 13–17. dia (ERDPlus, ABC feladat és mintaábra); 18–22. dia (céhfeladat, rekurzív kapcsolat, mintaábra és hátasok). A 18. dia díszes céhposztere tágabb világot illusztrál (céh, nem játékos karakter, helyszín, tárgy, szolgáltatás, teljesítmény); nem a 19. dia követelménye és nem a 21. dia megoldása. A 23. dia elköszönés, új tananyag nélkül.
