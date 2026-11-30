# 4. gyakorlat – ER-diagram tervezési esettanulmányok

**Dátum:** 2026. október 7.  
**Cél:** önállóan modellezni egy oktatási platformot, egy üzlethálózatot és egy képmegosztót. Mindhárom esetben jelöld az azonosítókat, a kapcsolatvégek minimumát és maximumát, valamint a kapcsolat saját adatait.

## 1. Jelölések és tervezési minták

- **Erős egyed:** saját, az egyedtípuson belül egyedi azonosítója van. **Gyenge egyed:** létezéséhez és azonosításához is kell egy tulajdonos. Nem minden kötelezően kapcsolódó egyed gyenge: saját globális kulccsal erős maradhat.
- **Attribútum:** az egyszerűt nem bontjuk részekre; az összetettnek vannak részei (pl. cím), a többértékűből több is tartozhat egy példányhoz (pl. telefonszámok), a származtatottat más adatokból számítjuk. Klasszikus jelölésben az egyed téglalap, az attribútum ovális, a kulcs neve aláhúzott, a többértékű ovális dupla, a származtatott körvonala szaggatott.
- **Kapcsolat:** a rombusz a résztvevők viszonyát jelöli. Az `1:1`, `1:N`, `N:M` típus a maximumokról szól; a `0` vagy `1` minimum az opcionális vagy kötelező részvételről. Az **A → B** jelölés alatt itt azt olvasd: *egy A-hoz hány B tartozhat?*
- **Kapcsolati attribútum:** például két egyed párosához tartozó időpont vagy mennyiség. Relációs sémában egy `N:M` kapcsolathoz kapcsolótábla kell, mindkét oldal kulcsával és a viszony attribútumaival. Ha a pár megismételhető, külön eseménykulcs vagy sorszám is kell.
- **Rekurzív kapcsolat:** az egyedtípus önmagával áll kapcsolatban; a két végnek adj szerepnevet. A kategóriafa szülő–gyermek viszonya `1:N`, a felhasználók követési hálózata `N:M`.
- **Történeti adat:** egy múltbeli esemény értékét akkor rögzítjük, amikor az esemény megtörténik. A rendeléskori ár nem számítható vissza a termék mindenkori aktuális alapárából.

### Gyenge egyed és azonosító kapcsolat

Két külön épületben is lehet `104`-es terem. A `TeremSzám` ezért **részleges kulcs**: a saját épületén belül egyedi. A Chen-jelölés dupla téglalapot használ a gyenge egyedhez, dupla rombuszt az azonosító kapcsolathoz és szaggatott aláhúzást a részleges kulcshoz. A relációs `Terem` elsődleges kulcsa `(ÉpületID, TeremSzám)`; `ÉpületID` egyúttal külső kulcs (`FK`). Tulajdonos nélküli terem nem maradhat: törléskor a termeit is törölni kell, vagy meg kell akadályozni az épület törlését, amíg vannak hozzá tartozó termek.

```mermaid
flowchart LR
    E[Épület] ---|"termenként 1 épület"| A{Azonosító kapcsolat}
    A ---|"épületenként 0..N terem"| T["Terem (gyenge egyed)"]
    E --- ID(["ÉpületID (kulcs)"])
    T --- SZ(["TeremSzám (részleges kulcs)"])
```

```mermaid
erDiagram
    EPULET ||--o{ TEREM : azonosit
    EPULET {
        int epuletID PK
    }
    TEREM {
        int epuletID PK, FK
        int teremSzam PK
    }
```

## 2. Feladat – EduPortál

Tervezz online oktatási platformot a regisztráció és szerepkörök, a közös kurzuskészítés, a beiratkozás és az értékelés kezelésére. Ugyanaz a személy lehessen oktató és hallgató is. Egy kurzust egy vagy több oktató tarthat, például vendégelőadóval. A kurzus modulokból, a modul videóleckékből áll. Az értékelésekből jelenítsd meg a kurzus átlagpontszámát.

### Megoldás – egyedek és attribútumok

| Egyed | Azonosító és további adatok |
|---|---|
| `Felhasználó` | `Email` (PK), regisztráció dátuma, összetett `Név(Vezetéknév, Keresztnév)`, jelszólenyomat. A dián „titkosított jelszó” szerepel; hitelesítéshez visszafejthető jelszó helyett sózott, jelszóhashelésre tervezett lenyomatot tárolunk. |
| `Oktató` | Örökölt `Email`, bemutatkozás, többértékű `Szakterület`. |
| `Hallgató` | Örökölt `Email`; a feladat nem ad külön hallgatói attribútumot. |
| `Kurzus` | `KurzusID` (PK), cím, leírás, ár, származtatott `Átlagpontszám`. |
| `Modul` | Helyi `ModulID` (részleges kulcs, pl. sorszám), modulcím (pl. „Bevezetés”); teljes azonosító: `(KurzusID, ModulID)`. |
| `Videólecke` | Cím, hossz másodpercben és a mintaábrán látható videó-URL. A forrás nem jelöl kulcsot; itt önálló `LeckeID`-t adunk hozzá (PK). |

Az `Oktató` és a `Hallgató` **IS-A**, átfedő altípusok: ugyanaz az e-mail mindkettőben szerepelhet, de az alapadatokat csak a `Felhasználó` tárolja. Kizáró altípusok esetén ez a kettős tagság tilos volna. Egy altípuspéldány pontosan egy felhasználó, egy felhasználóhoz pedig altípusonként `0..1` példány tartozhat. Ettől független kérdés, hogy kell-e minden fióknak legalább egy szerepkör. A feladat ezt nem dönti el: itt a szerep nélküli fiók megengedett (részleges specializáció). Teljes specializáció esetén legalább egy altípus kötelező, de az átfedés továbbra is megengedett. A `Modul` viszont **PART-OF** (a kurzus felől **HAS-A**): külön dolog, amelynek az azonosításához gazdája kulcsa szükséges, nem a `Kurzus` altípusa.

### Megoldás – a kapcsolatokat ábrázoló tábla

```mermaid
flowchart LR
    F["Felhasználó<br/>Email (kulcs), regisztráció dátuma, jelszólenyomat<br/>Név: vezetéknév és keresztnév"]
    O["Oktató<br/>Örökölt Email, bemutatkozás<br/>Szakterület (többértékű)"]
    H["Hallgató<br/>Örökölt Email"]
    K["Kurzus<br/>KurzusID (kulcs), cím, leírás, ár<br/>Átlagpontszám (származtatott)"]
    M["Modul<br/>ModulID (részleges kulcs), modulcím"]
    L["Videólecke<br/>LeckeID (kulcs), cím, hossz, videó-URL"]
    O -->|"IS-A: 1 felhasználó; fordítva 0..1"| F
    H -->|"IS-A: 1 felhasználó; fordítva 0..1"| F
    K -->|"1..N oktató"| O
    O -->|"0..N kurzus"| K
    K -->|"1..N modul; azonosító kapcsolat"| M
    M -->|"1 kurzus"| K
    M -->|"1..N videólecke"| L
    L -->|"1 modul"| M
    H ---|"0..N kurzus"| B{Beiratkozás}
    B ---|"0..N hallgató"| K
    B --- D([Dátum, előrehaladás])
    H ---|"0..N kurzus"| E{Értékelés}
    E ---|"0..N hallgató"| K
    E --- P([Pont, vélemény])
```

| Kapcsolat | Egyik irány | Másik irány | Kapcsolat adatai és korlátai |
|---|---|---|---|
| `Oktat` (`N:M`) | kurzus → oktató: `1..N` | oktató → kurzus: `0..N` | Egy kurzushoz legalább egy oktató kell; a mintaábra oktatónként is legalább egy kurzust jelöl, itt a még nem oktató oktatói profil is megengedett. |
| `KurzusModul` (azonosító `1:N`) | kurzus → modul: `1..N` | modul → kurzus: `1..1` | A modul kulcsába kerül a kurzus kulcsa; azonos helyi sorszám két külön kurzuson megengedett. |
| `ModulLecke` (`1:N`) | modul → videólecke: `1..N` | videólecke → modul: `1..1` | Az önálló leckekulcs miatt ez itt nem azonosító kapcsolat. A tartalmi minimumok közzétett kurzusra vonatkoznak; piszkozatoknál `0..N` is indokolt lehet. |
| `Beiratkozás` (`N:M`) | hallgató → kurzus: `0..N` | kurzus → hallgató: `0..N` | `BeiratkozásDátuma`, `ElőrehaladásSzázalék` (`0..100`). Egy aktuális beiratkozás esetén a pár a kulcs. |
| `Értékelés` (`N:M`) | hallgató → kurzus: `0..N` | kurzus → hallgató: `0..N` | `Pont` (egész `1..5`), opcionális szöveges `Vélemény`. Párkulcs: `(HallgatóEmail, KurzusID)`. A pár egyedisége nem azt jelenti, hogy a hallgató csak egyetlen kurzust értékelhet. |

A mintaábra szerepkörönként külön rombuszt használ, de itt a 9. dia értelmezését követjük: az altípus és a felhasználó ugyanazt a személyt jelenti. Az ábra az értékelés kurzusvégén `0..1`-et mutat; a szövegben az „egy” a **hallgató–kurzus párra**, nem a hallgató összes értékelésére vonatkozik.

**Ellenőrzés:** egy felhasználó ugyanazzal az e-maillel oktathat és beiratkozhat. Az `1`-es modul két kurzusban is szerepelhet, de ugyanazon a kurzuson belül nem duplázható. Egy hallgató két külön kurzusnak adhat pontot, de azonos kurzusra nem rögzíthet két külön értékelést. Az átlag az adott kurzus pontjainak átlaga (pl. `3` és `5` esetén `4`); pont nélkül nincs átlag, nem `0`. Ha csak beiratkozott hallgató értékelhet, az `Értékelés` párjának szerepelnie kell a `Beiratkozás`-ban is; ezt a forrás nem írja elő.

## 3. Feladat – TechMart

Egy modellben kezeld a fizikai boltok készletét és a webes rendelések életciklusát. Egy termék kategóriába tartozik, és a kategóriáknak lehet szülőjük. Rajzolj külön összerendelést a bolti készlethez és a rendelési tételekhez. A rendelésben a későbbi árváltozás ellenére is az eredeti vételár maradjon meg.

### Megoldás – egyedek és attribútumok

| Egyed | Azonosító és további adatok |
|---|---|
| `Termék` | `Cikkszám` (PK), megnevezés, gyártó, aktuális alapár. |
| `Kategória` | Név; a forrás nem ad egyedi kulcsot, ezért hozzáadunk egy `KategóriaID`-t (PK). |
| `Bolt` | `Boltkód` (PK), `Cím(Város, Irányítószám, Utca, Házszám)` (összetett), nyitvatartás. |
| `Vásárló` | `Email` (PK), telefonszám. |
| `Rendelés` | `RendelésID` (PK), dátum, státusz (pl. feldolgozás alatt, kiszállítva). |

### Megoldás – a kapcsolatokat ábrázoló tábla

```mermaid
flowchart LR
    C["Kategória<br/>KategóriaID (kulcs), név"] -->|"szülő: 0..N gyermek; gyermek: 0..1 szülő"| C
    C -->|"0..N termék"| T["Termék<br/>Cikkszám (kulcs), megnevezés, gyártó, alapár"]
    T -->|"1 kategória"| C
    B["Bolt<br/>Boltkód (kulcs), nyitvatartás<br/>Cím: város, irányítószám, utca, házszám"] ---|"N:M"| K{Készlet}
    K --- T
    K --- DB([Készleten darab])
    V["Vásárló<br/>Email (kulcs), telefonszám"] -->|"0..N rendelés"| R["Rendelés<br/>RendelésID (kulcs), dátum, státusz"]
    R -->|"1 vásárló"| V
    R -->|"1..N tétel leadáskor"| RT[Rendelési tétel]
    RT -->|"1 rendelés"| R
    RT -->|"1 termék"| T
    T -->|"0..N tétel"| RT
    RT --- A([Darabszám, rendeléskori egységár])
```

| Kapcsolat | Egyik irány | Másik irány | Kapcsolat adatai és korlátai |
|---|---|---|---|
| `Alkategória` (`1:N`, rekurzív) | szülő → gyermek: `0..N` | gyermek → szülő: `0..1` | A gyökérnek nincs szülője. Nincs rögzített mélység, de önhivatkozás vagy hosszabb ciklus sem megengedett. |
| `Besorolás` (`1:N`) | kategória → termék: `0..N` | termék → kategória: `1..1` | Egy termékhez egy kategória; gyűjtőkategória közvetlen termék nélkül is megengedett. |
| `Készlet` (`N:M`) | bolt → termék: `0..N` | termék → bolt: `0..N` | `KészletenDarab` (nemnegatív egész); kulcs `(Boltkód, Cikkszám)`. A nulla darab ismert készletérték; a hiányzó párról nincs készletsor. |
| `Leadja` (`1:N`) | vásárló → rendelés: `0..N` | rendelés → vásárló: `1..1` | Itt minden rendeléshez van vevő; vendégrendelést a szöveg nem ír elő. |
| `RendelésiTétel` (`N:M` feloldása) | rendelés → termék: `1..N` leadott rendelésnél | termék → rendelés: `0..N` | `Darabszám` (pozitív egész) és `RendeléskoriEgységár`. Egy tétel pontosan egy rendeléshez és egy termékhez tartozik. |

A mintaábrán a készlet mindkét oldalán, valamint a kategória → termék irányban kötelező a részvétel. A fenti modell megengedi az üres bolt- vagy kategóriatörzset és a még sehol nem készletezett terméket. A mintaábra az alkategóriánál két többes véget és a rendeléshez opcionális vásárlót rajzol; itt a szövegben szereplő egyetlen szülő és a vásárló által leadott rendelés szabályát követjük. Üres piszkozatnál a rendelési tétel minimuma lehet nulla, de leadáskor legalább egy kell.

Ha egy rendelésben egy cikkszám csak egy sor lehet, a tétel kulcsa `(RendelésID, Cikkszám)`. Ha ugyanaz a termék különböző árakon több sorban is szerepelhet, legyen a kulcs `(RendelésID, Tételsorszám)`, a cikkszám pedig külső kulcs. A rendelés összege a tételek `Darabszám × RendeléskoriEgységár` értékeinek összege, nem az aktuális alapár alapján számolandó.

```mermaid
erDiagram
    RENDELES ||--|{ TETEL_PAR_KULCCSAL : tartalmaz
    TERMEK ||--o{ TETEL_PAR_KULCCSAL : szerepel
    RENDELES ||--|{ TETEL_SORSZAMMAL : tartalmaz
    TERMEK ||..o{ TETEL_SORSZAMMAL : szerepel
    TETEL_PAR_KULCCSAL {
        int rendelesID PK, FK
        string cikkszam PK, FK
        int darabszam
        decimal rendeleskoriEgysegar
    }
    TETEL_SORSZAMMAL {
        int rendelesID PK, FK
        int tetelSorszam PK
        string cikkszam FK
        int darabszam
        decimal rendeleskoriEgysegar
    }
```

A két tételtábla **alternatíva**, nem kell mindkettőt létrehozni.

**Ellenőrzés:** `Elektronika → Számítástechnika → Laptopok` megengedett; az Elektronika visszakötése a Laptopok alá ciklus és tiltott. Ugyanabból a cikkszámból az egyik boltban lehet 3 darab, a másikban 0. Ha korábban két darabot rendeltek darabonként 10 000 Ft-ért, a tétel értéke 20 000 Ft marad akkor is, ha az alapár 12 000 Ft-ra változik.

## 4. Feladat – SnapShare

Tervezz képmegosztót, ahol a felhasználók követhetik egymást, posztolhatnak, kedvelhetnek és kommentelhetnek. A címkék önállóan visszakereshetők, így egy szó alapján több poszt is megkereshető. Modellben és példákkal különítsd el az egyszeri párokat a megismételhető interakcióktól.

### Megoldás – egyedek és attribútumok

| Egyed | Azonosító és további adatok |
|---|---|
| `Felhasználó` | `Felhasználónév` (PK), regisztráció dátuma, rövid bemutatkozás, profilkép-URL. |
| `Poszt` | `PosztID` (PK), feltöltés időbélyege, kép-URL, opcionális képaláírás. |
| `Komment` | `KommentID` (PK), szöveg, időbélyeg. |
| `Hashtag` | `Címkeszó` (PK, pl. `#nyaralas`); külön egyed, így posztok kereshetők és a címkék használata elemezhető. |

### Megoldás – a kapcsolatokat ábrázoló tábla

```mermaid
flowchart LR
    F["Felhasználó<br/>Felhasználónév (kulcs), regisztráció dátuma<br/>Bemutatkozás, profilkép-URL"] -->|"követő: 0..N követett"| K{Követés}
    K -->|"követett: 0..N követő"| F
    K --- KI([Követés kezdete])
    F -->|"0..N poszt"| P["Poszt<br/>PosztID (kulcs), időbélyeg, kép-URL, opcionális képaláírás"]
    P -->|"1 szerző"| F
    F ---|"N:M"| L{Kedvelés}
    L --- P
    L --- LI([Kedvelés ideje])
    F -->|"0..N komment"| C["Komment<br/>KommentID (kulcs), szöveg, időbélyeg"]
    C -->|"1 szerző"| F
    P -->|"0..N komment"| C
    C -->|"1 poszt"| P
    P ---|"N:M"| H["Hashtag<br/>Címkeszó (kulcs)"]
```

| Kapcsolat | Egyik irány | Másik irány | Kapcsolat adatai és korlátai |
|---|---|---|---|
| `Követés` (irányított, rekurzív `N:M`) | követő → követett: `0..N` | követett → követő: `0..N` | `KövetésKezdete` időbélyeg; az aktuális kapcsolat kulcsa a rendezett `(Követő, Követett)` pár. |
| `Közzétesz` (`1:N`) | felhasználó → poszt: `0..N` | poszt → szerző: `1..1` | A posztnak pontosan egy szerzője van. |
| `Kedvelés` (`N:M`) | felhasználó → poszt: `0..N` | poszt → felhasználó: `0..N` | `KedvelésIdeje` időbélyeg, ami időrendi megjelenítésre is használható. A `(Felhasználónév, PosztID)` pár egyedi; saját poszt is kedvelhető. |
| `Írja` (`1:N`) | felhasználó → komment: `0..N` | komment → szerző: `1..1` | Több külön kommentnek lehet azonos a szerzője. |
| `KommentAlatta` (`1:N`) | poszt → komment: `0..N` | komment → poszt: `1..1` | A szerző és poszt együtt sem azonosítja a kommentet; arra a `KommentID` szolgál. |
| `Címkézés` (`N:M`) | poszt → hashtag: `0..N` | hashtag → poszt: `0..N` | Egy `(PosztID, Címkeszó)` pár egy társítás, akkor is, ha a szövegben a címke többször szerepel. |

**Ellenőrzés:** Anna követheti Bélát anélkül, hogy Béla követné Annát; a két irány két külön pár. Egy időben ugyanazt az irányt csak egyszer rögzítjük. Ha a ki- és újrakövetések története is kell, külön eseményként modellezzük; az önkövetés tiltása külön szabály, nem a `N:M` jelölés következménye. Anna a saját posztját egyszer kedvelheti, de alá két külön kommentet is írhat. Egy címke több poszton megjelenhet, egy poszt pedig címke nélkül is érvényes.

## 5. Záróellenőrzés

1. **Ár:** az aktuális alapár nem pótolja a rendeléskor rögzített vételárat.
2. **Származtatás:** csak valóban levezethető értéket jelölj származtatottnak. Nagy adatmennyiségnél mérd a számítás költségét; ha gyorsítótárazod például az átlagot, gondoskodj arról, hogy az értékelések változásakor frissüljön.
3. **Hierarchia:** ne hozz létre minden kategóriaszinthez új egyedtípust. Egy szerepnevekkel ellátott rekurzív kapcsolat bővíthető, de önmagában nem tiltja a ciklust.
4. **Kulcs és részvétel:** teszteld az azonosító hatókörét (globális vagy gazdán belüli), a megengedett üres eseteket és azt, hogy ismétlődhet-e ugyanaz az egyedpár.

## Forrás és lefedettség

A `4. gyakorlat 2026.10.07.` mappából: **`Adatbázisrendszerek 1 - ER Diagram Tervezési Gyakorlat.pptx`**, 1–2. dia (alapok); 3–10. dia (EduPortál, szerepkörök, modul és az épület–terem példa, megoldásábrák); 11–14. dia (TechMart követelmények, megoldásábra és történetiség); 15–17. dia (SnapShare követelmények és szöveges megoldási minták; külön megoldásábra nincs); 18. dia (összegzés és tipikus hibák). A modelleket a fenti Mermaid-ábrák és táblák adják vissza; a díszítő hátterek nem részei a modellnek.
