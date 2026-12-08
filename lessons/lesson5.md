# 5. gyakorlat – ER-diagramtól a relációs sémáig

**Dátum:** 2026. október 21. (az október 14-i alkalom helyett)  
**Cél:** a fogalmi modell szabályait táblákkal, kulcsokkal és megszorításokkal kifejezni. Az ER-diagram az üzleti fogalmakat és szabályokat írja le; a relációs séma azt mondja meg, milyen sorokban, oszlopokban és kulcsokkal tárolhatók ezek. Az SQL DDL a séma adatbázisban végrehajtható megvalósítása; a normalizálás azt vizsgálja, milyen függőségek és ismétlődések maradtak a sémában.

## Leképzési szabályok

| ER-elem | Relációs megoldás |
| --- | --- |
| Erős egyed | Külön tábla elsődleges kulccsal (`PK`). |
| Elemi attribútum, kulcsattribútum | Az elemi attribútum oszlop; a választott kulcs attribútumaiból lesz a `PK`. A többi jelölt kulcsot `UNIQUE` és szükség szerint `NOT NULL` őrzi. |
| Összetett attribútum | A komponensek külön oszlopok, például `iranyitoszam`, `varos`, `utca`, `hazszam`. Az összefogó mező kimarad. Ha a címet mindig egyetlen szövegként kezeljük, és részeire soha nem szűrünk, egyetlen `lakcim` oszlop is védhető. |
| Többértékű attribútum | Külön tábla, benne az egyedre mutató idegen kulcs (`FK`) és az érték; az érték tulajdonoson belüli egyediségét összetett `PK` biztosíthatja. Közös értékkészletnél szótártábla és kapcsolótábla használható. |
| Származtatott attribútum | Általában lekérdezésben számoljuk, nem tároljuk külön. |
| Gyenge egyed | A tulajdonos kulcsa `FK`, és a részkulccsal együtt a gyenge egyed `PK`-ja is. |
| `1:N` | Az `1` oldal kulcsa az `N` oldalra kerül `FK`-ként. Kötelező részvételnél `NOT NULL`. A kapcsolat saját mezői is erre az oldalra kerülhetnek: egy `N` oldali sorhoz legfeljebb egy kapcsolatpéldány tartozik. Fordított elhelyezésnél egy mezőbe több érték kellene, vagy ismétlődni kezdenének az `1` oldali adatok. |
| `1:1` | Külön tábla esetén `UNIQUE` idegen kulcs; ha az egyik oldal kötelező, célszerű ott tárolni `NOT NULL`-lal. Az `FK` lehet maga a `PK` is, például `MunkakoriLeiras(Dkod PK/FK, Szoveg)`. A két tábla összevonása is szóba jöhet, ha mindkét oldal kötelező és az életciklusuk azonos. |
| `N:M` | Külön kapcsolótábla mindkét idegen kulccsal és a kapcsolat mezőivel. A kulcspár legyen egyedi, ha páronként csak egy előfordulás megengedett. |
| Rekurzív kapcsolat | `1:N` esetén önmagára mutató idegen kulcs; `N:M` esetén két szerepnevű idegen kulcs a kapcsolótáblában. |

### Integritás és tervezési döntések

- **Entitásintegritás:** a `PK` sorazonosító, értéke (összetett kulcsnál a teljes oszloptuplája) egyedi, egyik komponense sem hiányozhat. Oracle-ben a `PRIMARY KEY` minden kulcsoszlopra biztosítja a `NOT NULL` szabályt, de nem generál automatikusan azonosítót.
- **Hivatkozási integritás:** az `FK` oszlopai illeszkedjenek a hivatkozott `PK` vagy más megfelelő egyedi kulcs oszlopaihoz. Minden megadott hivatkozás létező sort címez; az egyszerű `FK` lehet `NULL`, ha opcionális. `UNIQUE` nélkül ugyanaz a cél több sorból hivatkozható; a `UNIQUE` és `NOT NULL` külön szabály. Oracle-ben egyetlen `UNIQUE` oszlopban több `NULL` is előfordulhat. Az alább deklarált idegen kulcs alapértelmezés szerint aktív, külön bekapcsolás nem kell.
- **Részvétel:** a nem nullázható `FK` garantálja, hogy minden gyermeknek van szülője, de nem garantálja, hogy minden szülőnek van gyermeke. Ha ez utóbbi is kötelező, külön ellenőrzés kell. Ugyanez vonatkozik a kapcsolótábla oldalain elvárt minimumokra.
- **Függőség:** `Hozzatartozo(DolgozoID FK, Nev, Rokonsag; PK(DolgozoID, Nev))` esetén `Nev` csak a dolgozón belül azonosít. Az `ON DELETE CASCADE` akkor jó, ha a dolgozó törlésekor valóban törölni kell a függő rekordokat; más esetben a törlés tiltása is védhető.
- **Értékkészlet:** egyedi jellegű értékekhez jó a `Telefon(Dkod FK, Szam; PK(Dkod, Szam))`. Közös nyelvkészletnél legyen `Nyelv(Nykod PK, Nev UNIQUE)` és `Nyelvtudas(Dkod FK, Nykod FK; PK(Dkod, Nykod))`. Ha `(13,1)`, `(13,3)`, `(14,1)` a nyelvtudás és az `1` angol, a `3` kínai, akkor 13-as dolgozó mindkettőt, a 14-es csak az angolt tudja. A `Nyelv` egy helyen tartja a közös megnevezéseket; az FK kiszűri a nem létező kódot.
- **Kapcsolati attribútum:** `JegyetKap(Neptun FK, KurzusKod FK, Jegy; PK(Neptun, KurzusKod))` egy jegyet enged meg hallgató–kurzus páronként. Több próbálkozáshoz próbálkozás-azonosító kell, nem a `Jegy` oszlopot kell automatikusan a kulcsba tenni.

Önálló SQL-próba a kötelező `1:1` tárolt oldalára (Oracle Database 19c). Az APEX **SQL Workshop → SQL Scripts** felületén futtasd egyben, vagy az **SQL Commands** felületén utasításonként, a megadott sorrendben. Olyan gyakorlósémát használj, amelyben az `OKTATO` és a `TANSZEK` név még szabad.

```sql
CREATE TABLE oktato (
    id NUMBER(38, 0) PRIMARY KEY,
    nev VARCHAR2(100 CHAR) NOT NULL
);
CREATE TABLE tanszek (
    kod NUMBER(38, 0) PRIMARY KEY,
    vezeto_id NUMBER(38, 0) NOT NULL UNIQUE,
    kinevezes DATE NOT NULL,
    CONSTRAINT tanszek_vezeto_fk FOREIGN KEY (vezeto_id) REFERENCES oktato(id)
);
INSERT INTO oktato (id, nev) VALUES (1, 'Anna');
INSERT INTO oktato (id, nev) VALUES (2, 'Dénes');
INSERT INTO tanszek (kod, vezeto_id, kinevezes) VALUES (10, 1, DATE '2026-10-21');
COMMIT;
```

További tanszékhez az `1` vezető `UNIQUE`, a `NULL` `NOT NULL`, a nem létező `99` pedig FK-hibát adna. A 2-es oktatóhoz nem kell tanszéknek vezetőként tartoznia.

```mermaid
erDiagram
    oktato ||..o| tanszek : vezeti
    oktato {
        int id PK
        string nev
    }
    tanszek {
        int kod PK
        int vezeto_id FK, UK "NOT NULL"
        date kinevezes
    }
```

További relációs minták a fenti szabályokhoz:

```mermaid
erDiagram
    Dolgozo ||--o| MunkakoriLeiras : rendelkezik
    Dolgozo ||--o{ Hozzatartozo : azonosit
    Dolgozo ||--o{ Telefon : megad
    Dolgozo ||--o{ Nyelvtudas : beszel
    Nyelv ||--o{ Nyelvtudas : szerepel
    Hallgato ||--o{ JegyetKap : kap
    Kurzus ||--o{ JegyetKap : ertekel
    MunkakoriLeiras {
        int Dkod PK, FK
        string Szoveg
    }
    Hozzatartozo {
        int DolgozoID PK, FK
        string Nev PK
        string Rokonsag
    }
    Telefon {
        int Dkod PK, FK
        string Szam PK
    }
    Nyelv {
        int Nykod PK
        string Nev UK
    }
    Nyelvtudas {
        int Dkod PK, FK
        int Nykod PK, FK
    }
    JegyetKap {
        string Neptun PK, FK
        string KurzusKod PK, FK
        int Jegy
    }
```

## 1. ABC modell: összetett, többértékű és kapcsolati attribútumok

**Feladat.** `A` kulcsa `B`, elemi attribútuma `C`, összetett attribútuma `D(D1,D2,D3)`. `E` kulcsa `F`, elemi attribútumai `G,H`, többértékű attribútuma `I`. A kapcsolat `A (1) — A-E — (N) E`, az eltárolandó kapcsolati adat `J`, a számítható adat `K`. Írd fel a táblákat, és rajzold be a hivatkozásokat! Mely attribútumok maradnak ki, és miért?

```mermaid
erDiagram
    A ||..o{ E : tartalmaz
    E ||--o{ E_I : rendelkezik
    A {
        code B PK
        value C
        value D1
        value D2
        value D3
    }
    E {
        code F PK
        value G
        value H
        code B FK "NOT NULL"
        value J
    }
    E_I {
        code F PK, FK
        value I PK
    }
```

`D` helyét a három komponens veszi át, `K` értékét képlettel állítjuk elő (a képletet a feladat nem adja meg). `I` nem lista az `E` sorában. Ha az `I` értékeket több `E` közösen használhatja, az `E_I` helyett a másik bemutatott változat: `I_katalogus(Ikod PK, I_ertek UNIQUE)` és `E_I(F FK -> E.F, Ikod FK -> I_katalogus.Ikod; PK(F, Ikod))`.

A PDF végső ábrája `J`-t külön `A_E(F PK/FK -> E.F, B FK -> A.B, J)` táblába teszi, ezért abban a változatban `E(F PK,G,H)` marad. Ez is helyes: az `F` egyedisége őrzi az `1:N` szabályt; a `PK(B,F)` önmagában nem volna elég, mert ugyanaz az `F` két különböző `B` mellett is szerepelhetne. **A `J` jelenléte nem kényszerít ki külön táblát.** Opcionális kapcsolatnál külön táblával elkerülhetők a kapcsolat nélküli `E`-k üres kapcsolati mezői; kötelező `E` oldali részvételt viszont az összevont megoldásban egyszerűbb `B NOT NULL`-lal biztosítani.

```mermaid
erDiagram
    E ||--o{ E_I : rendelkezik
    I_katalogus ||--o{ E_I : erteket_ad
    E ||--o| A_E : hozzarendeles
    A ||..o{ A_E : kapcsolodik
    I_katalogus {
        code Ikod PK
        value I_ertek UK
    }
    E_I {
        code F PK, FK
        code Ikod PK, FK
    }
    A_E {
        code F PK, FK
        code B FK
        value J
    }
    E {
        code F PK
        value G
        value H
    }
    A {
        code B PK
        value C
        value D1
        value D2
        value D3
    }
```

Az ábra a két módosítást együtt mutatja; a szótártábla és a külön `A_E` egymástól függetlenül is választható. A `0..1` az `A_E` tábla kulcsaival önmagában kikényszeríthető felső határt mutatja; az `E` kötelező részvételéhez itt külön szabály kell.

### A séma megrajzolása

Rajzolj minden táblának egy dobozt a nevével és oszlopaival, jelöld a `PK`-t és az `FK`-t, és add meg a számosságot. A szerkesztési feladat csak a maximumokat adja meg:

```mermaid
flowchart LR
    A["A_tábla<br/>Kód (PK)<br/>Atul, Btul, Ctul"]
    B["B_tábla<br/>Kód (PK)<br/>Dtul, Etul<br/>Akód (FK)"]
    B -->|"N:1 · B.Akód → A.Kód"| A
```

Az összevont ABC-változatban ugyanígy `E.B` az `A.B`-re, az `E_I.F` pedig az `E.F`-re hivatkozik.

## ISA (öröklődés) leképzése

1. **Ős és altípusok külön táblában:** `Szemely(ID PK,Nev)`, `Oktato(ID PK/FK -> Szemely.ID,Beosztas)`, `Hallgato(ID PK/FK -> Szemely.ID,Szak)`. Ugyanaz a személy mindkét altípusban állhat, vagy csak az ősben is. A teljes vagy kizáró specializációhoz további megszorítás kell; a közös adatokhoz esetenként `JOIN` szükséges.
2. **Csak az altípusok táblái:** `Oktato(ID PK,Nev,Beosztas)`, `Hallgato(ID PK,Nev,Szak)`. Akkor egyszerű, ha minden egyed pontosan egy altípusba tartozik; átfedésnél ismétlődik a név, részleges lefedésnél az altípus nélküli személy elveszik. A két tábla `PK`-ja önmagában nem biztosít globális ID-egyediséget.
3. **Egy közös tábla:** `Szemely(ID PK,Nev,Tipus,Beosztas,Szak)`. Kizáró altípusokhoz egy típusjelző, átfedéshez külön jelzők. Kevesebb `JOIN`, viszont több üres altípusmező; `CHECK` szabályokkal jelölhető, mely mezők tölthetők ki az egyes típusoknál.

```mermaid
flowchart TB
    subgraph A["1. Ős és altípusok"]
        S1["Szemely<br/>ID (PK), Nev"]
        O1["Oktato<br/>ID (PK, FK), Beosztas"] --> S1
        H1["Hallgato<br/>ID (PK, FK), Szak"] --> S1
    end
    subgraph B["2. Csak az altípusok"]
        O2["Oktato<br/>ID (PK), Nev, Beosztas"]
        H2["Hallgato<br/>ID (PK), Nev, Szak"]
    end
    subgraph C["3. Közös tábla"]
        S3["Szemely<br/>ID (PK), Nev, Tipus, Beosztas, Szak"]
    end
```

## 2. Eszközök: teljes átalakítás

**Feladat.** Egy épülethez több helyszín, egy helyszínhez több eszköz tartozhat. Dolgozó több eszközt használhat és egy eszközt többen is használhatnak; az eszközök és kategóriák között szintén `N:M` kapcsolat van. A dolgozó irodájának részei az épület és a szoba, kora számított; a kategóriához több dokumentum tartozhat. Az egyedek kódja és neve a megfelelő `D`, `E`, `H`, `Ep`, `K` előtaggal szerepel. Alakítsd át a modellt, számold meg a táblákat, és mondd meg, melyik kapcsolat bővíti az eszköz és a helyszín oszloplistáját.

```mermaid
flowchart LR
    D["Dolgozó<br/>Dkód, Dnév<br/>Iroda (épület és szoba), számított kor"] ---|"N:M · Használ"| E["Eszköz<br/>Ekód, Enév"]
    H["Helyszín<br/>Hkód, Hnév"] -->|"1:N (E-H)"| E
    B["Épület<br/>Epkód, Epnév"] -->|"1:N (H-E)"| H
    E ---|"N:M (E-K)"| K["Kategória<br/>Kkód, Knév, Doksi (többértékű)"]
```

```mermaid
erDiagram
    Epulet |o..o{ Helyszin : H_E
    Helyszin |o..o{ Eszkoz : E_H
    Dolgozo ||--o{ Hasznal : hasznal
    Eszkoz ||--o{ Hasznal : hasznalt
    Eszkoz ||--o{ E_K : besorolt
    Kategoria ||--o{ E_K : besorol
    Kategoria ||--o{ Dokumentumok : dokumental
    Dolgozo {
        code Dkod PK
        string Dnev
        string IrodaEpulet
        string Szoba
    }
    Epulet {
        code Epkod PK
        string Epnev
    }
    Helyszin {
        code Hkod PK
        string Hnev
        code Epkod FK
    }
    Eszkoz {
        code Ekod PK
        string Enev
        code Hkod FK
    }
    Kategoria {
        code Kkod PK
        string Knev
    }
    Dokumentumok {
        code Kkod PK, FK
        string Doksi PK
    }
    Hasznal {
        code Dkod PK, FK
        code Ekod PK, FK
    }
    E_K {
        code Ekod PK, FK
        code Kkod PK, FK
    }
```

**Ellenőrzés.** 5 egyed + 2 kapcsolótábla + 1 attribútumtábla = **8 tábla**. Az `E-H` miatt `Eszköz` hárommezős, a `H-E` miatt `Helyszín` is hárommezős. A két `N:M` táblában és a `Dokumentumok` táblában két-két mező van; `Kategória` csak a kódot és nevet kapja. Az `Iroda` összefogó mező és a `Kor` kimarad. Az irodacím épületkomponense nem azonos automatikusan az `Épület` táblára mutató idegen kulccsal. A `Kor` képlete/alapadata nincs megadva; ha ténylegesen kell a kor, a születési dátumot fel kell venni. Az `E-H` és `H-E` tárolt oldali FK-ja akkor `NOT NULL`, ha az adott eszköz/helyszín számára kötelező a kapcsolat.

## 3. Projektek: aktuális adat vagy történet?

**Feladat.** Az osztályhoz több munkaterület tartozhat, egy munkaterület csak egy osztályhoz. A dolgozónak van azonosítója, összetett neve, születési ideje, lakcíme és számított kora; osztályon dolgozik, a brigád két szerepe a tag és a vezető. A projektnek kódja, neve, állapota, indulási és zárási dátuma van, és osztály irányítja. Dolgozók több projektben vehetnek részt, egy projektben többen dolgozhatnak. Az osztály vezetéséhez kezdőnap tartozik. Rajzold meg a sémát, majd döntsd el, hogyan őrzöd meg a korábbi vezetőket!

```mermaid
flowchart LR
    O["Osztály<br/>Kód, név, helyszín (többértékű)"]
    D["Dolgozó<br/>ID, név (összetett), születési idő<br/>Lakcím, kor (számított)"]
    P["Projekt<br/>Kód, név, állapot, indulás és zárás"]
    O -->|"1:N · dolgozik"| D
    O -->|"1:N · irányít"| P
    D ---|"N:M · részt vesz"| P
    D -->|"vezető → tag: 1:N"| D
    D --- V{Vezeti}
    V --- O
    V --- M([Mikortól])
```

```mermaid
erDiagram
    Osztaly ||..o{ Helyszin : rendelkezik
    Osztaly |o..o{ Dolgozo : foglalkoztat
    Dolgozo |o..o{ Dolgozo : brigadot_vezet
    Osztaly |o..o{ Projekt : iranyit
    Dolgozo ||--o{ Resztvesz : reszt_vesz
    Projekt ||--o{ Resztvesz : fogad
    Osztaly ||--o{ Vezeti : vezetesi_előzmeny
    Dolgozo ||..o{ Vezeti : vezeti
    Osztaly {
        code Kod PK
        string Nev
    }
    Helyszin {
        string Terulet PK
        code Okod FK "NOT NULL"
    }
    Dolgozo {
        int ID PK
        string Vnev
        string Knev
        date SzulI
        string Lakcim
        code Dolgozik FK
        int BrigVez FK
    }
    Projekt {
        code Kod PK
        string Nev
        string Allapot
        date Indul
        date Zarul
        code Iranyit FK
    }
    Resztvesz {
        int Dkod PK, FK
        code Pkod PK, FK
    }
    Vezeti {
        code Okod PK, FK
        date Mikortol PK
        int Dkod FK "NOT NULL"
    }
```

- **Osztály/helyszín:** a helyszín többértékű attribútum. `Terület` a megadott globális egyediséggel lehet `PK`; ugyanezt kifejezné `PK(Okód, Terület)` és külön `UNIQUE(Terület)`.
- **Dolgozó/projekt:** `Név` helyett `Vnév,Knév`, `Kor` helyett szükség esetén a `SzülI` alapján számított érték. A `Dolgozik` és az `Irányít` az `N` oldalon tárolt FK. `BrigVez` önhivatkozás: a vezető sorát ugyanabban a táblában kell keresni. A forrás mintája a vezetőt saját brigádja tagjának tekinti: például `15 -> 18`, `17 -> 18`, `18 -> 18`. Egy FK más köröket nem zár ki, és nem kényszeríti ki, hogy a cél vezető sorának önhivatkozása legyen.
- **Csak az aktuális osztályvezető:** a `Vezeti` tábla helyett `Osztály(Kód PK, Név, Vkód FK -> Dolgozó.ID, Mikortól)`. `Vkód NOT NULL`, ha minden osztálynak kötelező vezetővel rendelkeznie; `UNIQUE(Vkód)`, ha egy dolgozó legfeljebb egy osztályt vezethet. Opcionális vezetőnél a kód és kezdőnap együtt legyen üres vagy együtt kitöltött. Ha az osztály FK-ja kötelező és a vezető is kötelezően osztályhoz kötött dolgozó, a körkörös beszúrás halasztható ellenőrzést igényelhet. Ha a vezetőnek saját osztályán kell dolgoznia, azt az egyszerű FK nem ellenőrzi.
- **Vezetők története:** a fenti hat táblás változatban a `Vezeti` új kezdőnapon új sort kap. Például `(O1,2024-09-01,18)` és `(O1,2026-10-21,16)` esetén 2026. október 20-án a 18-as, október 21-én már a 16-os a vezető. A választott kulcs egy osztályhoz kezdőnaponként egy bejegyzést enged. A PDF archívumábrája oszlopokat mutat, de teljes időbeli szabályt nem ad; ha vezető nélküli időszak, munkaidőn belüli váltás vagy párhuzamos kinevezés is számít, ezekhez külön érvényességi modell kell.
- **Táblaszám:** történettel **6**, csak aktuális vezetővel **5**. A `Résztvesz` külön táblájában nincs kapcsolati adat a két kulcson túl; az `Irányít`, `Dolgozik` és `Brigád` nem kap külön táblát.

**Aktuális vezető változat:** az ábra csak a megváltozó kapcsolatot mutatja, az osztály opcionális vezetőjével és a dolgozónként legfeljebb egy vezetéssel. A többi tábla és kapcsolat változatlan.

```mermaid
erDiagram
    Dolgozo |o..o| Osztaly : vezeti
    Dolgozo {
        int ID PK
    }
    Osztaly {
        code Kod PK
        string Nev
        int Vkod FK, UK
        date Mikortol
    }
```

**Ellenőrzőlista.** Van minden táblának kulcsa? Megmaradt minden egyszerű, eltárolandó érték? Külön kerültek a többértékű attribútumok és az `N:M` kapcsolatok? Jó irányba mutat minden FK? A `UNIQUE` és a `NOT NULL` a helyes oldalon van? Visszarajzolva ugyanazt a számosságot kapod? Az egyszerűbb, kevesebb táblás megoldás csak akkor jobb, ha nem veszít információt vagy megszorítást.

**Féléves feladat.** Tervezz és rajzolj ER-modellt legalább négy egymáshoz kapcsolt egyeddel és a tanult ER-elemekkel. A gyakorlati minimum 4 egyedtábla + 1 többértékű attribútumtábla + 1 `N:M` kapcsolótábla, tehát **6**; szótártáblás változatnál már 7. A leadási feladat mintája a 6. gyakorlatban is szerepel.

**Források és lefedés** (1-től számozott PDF-oldalak; az animált építési lépések összevonva):

- `5_gyak_22_06_ER_Relacios_konverzio.pdf`: 2–20 szabályok és integritás, 21–37 ABC, 38–57 rajzolás, 58–152 Eszközök, 153–189 Projektek és ellenőrző ábra, 190 féléves feladat. A nyitó/záró, termékmegjelenítési és általános kérdésfeltevő oldalak nem adnak külön feladatot.
- `Az ER Diagramtól a Relációs Modellig – A leképzés szabályai.pptx`, 1–12. dia: fogalmi/logikai szint, speciális attribútumok, gyenge egyed, kapcsolatok, rekurzió, ISA és ellenőrzőlista. A `Prezi_prompt.docx` a diák szerkesztési terve, önálló diákfeladat nélkül.
