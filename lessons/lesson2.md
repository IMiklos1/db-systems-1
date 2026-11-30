# 2. gyakorlat – Bináris rekordok és B-fa Pythonban

**Dátum:** 2026. szeptember 16.  
**Cél:** Pythonban megfigyelni a fájlpufferelést, fix hosszú rekordokat kezelni, majd B-fa indexet építeni és összehasonlítani a lineáris kereséssel. A végén egy kis lemezes modellben megmérjük a keresés laponkénti költségét.

**Futtatás:** Python 3.10+ szükséges, külső csomag nem. A blokkok Colab-cellákba vagy helyi `.py` fájlba másolhatók. A 3–4. rész a 2. rész `BFa` osztályát használja, ezért futtasd előbb annak a celláját, vagy másold a függő blokkokat az osztály után ugyanabba a fájlba. A fájlos példák külön gyakorlókönyvtárban futtatandók: fájlokat hoznak létre és némelyiket felülírják.

## 0. Diasori bemelegítés: fájl I/O, szerializáció, bájtminta

### Szöveg és pufferelés

Szöveges módban (`r`, `w`, `a`) az `open` kódolással alakít a `str` és a bájtok között. Az UTF-8-karakter több bájtos lehet, az újsor pedig a tárolt formában lehet LF (`\n`) vagy CRLF (`\r\n`). Így egy szöveges sor sorszáma nem mondja meg közvetlenül a bájtpozíciót. A `w` megnyitáskor csonkol, az `a` a végére ír. A `with` kilépéskor lezárja a fájlt.

**Feladat:** írj kicsi szöveget fájlba, olvasd vissza egy külön megnyitással, és figyeld meg a `flush` előtti és utáni állapotot. Az írópuffer több kisebb írást foghat össze. A `flush()` kiüríti a Python pufferét az operációs rendszer felé; ettől egy másik olvasó általában már látja az adatot, de az operációs rendszer gyorsítótára miatt ez nem bizonyítja, hogy az adat fizikailag lemezre került.

```python
utvonal = "puffer.txt"
szoveg = "Mérés: 42\n"

with open(utvonal, "w", encoding="utf-8", buffering=4096) as iro:
    iro.write(szoveg)
    with open(utvonal, "r", encoding="utf-8") as olvaso:
        elotte = olvaso.read()
    iro.flush()
    with open(utvonal, "r", encoding="utf-8") as olvaso:
        utana = olvaso.read()

print("Ürítés előtt:", repr(elotte))
print("Ürítés után: ", repr(utana))
assert utana == szoveg
```

Egy szokásos CPython-futtatásnál az első eredmény `''`, a második `'Mérés: 42\n'`. Az első eredmény a pufferbeállítástól is függ; a példa nem mér fizikai lemezműveletet.

### Összetett objektum bináris mentése

**Feladat:** szerializálj listát és szótárakat bináris fájlba, majd olvasd vissza és hasonlítsd az eredetihez. A `pickle` Python-objektumok egyben mentésére alkalmas, míg a `struct` előre rögzített méretű mezőket csomagol, így alkalmas ismert pozíciójú rekordokra. A `pickle` nem fix rekordformátum, és betöltéskor kódot is futtathat: **csak saját, megbízható fájlt tölts be vele**.

```python
import pickle

adatok = [{"kod": 7, "meresek": [8, 12]}, {"kod": 9, "meresek": [4]}]
with open("meresek.pkl", "wb") as fajl:
    pickle.dump(adatok, fajl)
with open("meresek.pkl", "rb") as fajl:
    masolat = pickle.load(fajl)
assert masolat == adatok
print(masolat)
```

### Bájtminta keresése szekvenciálisan

**Feladat:** generálj bináris fájlt, és keresd meg benne egy bájtminta első előfordulását. Olvass blokkonként, számold az olvasásokat, és gondolj arra, hogy egy minta két blokk határára eshet. A példa a megelőző olvasás utolsó `len(minta) - 1` bájtját viszi tovább; így egy új találat legalább egy új bájtot tartalmaz. Ez általános bájtkeresés, nem rekordazonosító-keresés: előbbi a rekordhatáron átnyúló mintát is elfogadja.

```python
def elso_minta(utvonal, minta, blokkmeret):
    if not minta or blokkmeret < 1:
        raise ValueError("Nem üres minta és pozitív blokkméret kell.")
    maradek = b""
    beolvasott = olvasasok = 0
    with open(utvonal, "rb") as fajl:
        while blokk := fajl.read(blokkmeret):
            olvasasok += 1
            ablak = maradek + blokk
            index = ablak.find(minta)
            if index != -1:
                return beolvasott - len(maradek) + index, olvasasok
            megtart = len(minta) - 1
            maradek = ablak[-megtart:] if megtart else b""
            beolvasott += len(blokk)
    return None, olvasasok


utvonal = "minta.bin"
with open(utvonal, "wb") as fajl:
    fajl.write(b"\x01" * 7 + b"\x00DB" + b"\xff" * 9)

talalat = elso_minta(utvonal, b"\x00DB", 8)
assert talalat == (7, 2)
assert elso_minta(utvonal, b"XYZ", 8) == (None, 3)
print("Bájtpozíció és nem üres olvasások:", talalat)
```

Az első blokk 0–7. bájtjaiban kezdődik a minta, de a második blokk fejezi be. Az olvasásszám itt alkalmazásszintű `read()` hívásokat mér, nem eszközszintű I/O-t.

## 1. Notebookfeladat: fix hosszúságú bináris rekordok

**Feladat:** ments három rekordot a `rekordok.bin` végére (`ab`), keresd meg a 2-es azonosítót sorban (`rb`), majd ugyanazon a helyen módosítsd a pontszámát 95,5-re (`r+b`). A keresés adja vissza a teljes rekordot vagy `None`-t; a módosítás jelezze, talált-e rekordot. Az előző fájl törlése (`wb`) csak a reprodukálható **tesztadat-előkészítés** része.

Egy rekord 4 bájtos előjeles azonosító (`i`), 20 bájtos UTF-8 név (`20s`, nullákkal kitöltve) és 8 bájtos lebegőpontos pontszám (`d`). A `<` előtag little-endian bájtsorrendet és szabványos, kitöltés nélküli mezőelrendezést kér, így `Struct.size` (vagy `struct.calcsize`) pontosan `32`. Előtag nélkül a natív bájtsorrendre és igazításra hagyatkoznánk. 20 **bájt** nem feltétlenül 20 karakter, ezért a túl hosszú nevet inkább elutasítjuk, mintsem egy UTF-8 kódpontot kettévágjunk.

Bináris módban a `tell()` a bájtpozíciót adja, a `seek(eltolás)` a fájl elejétől pozicionál. Fejléc nélkül a nullától számozott `sorszám` rekord kezdete `sorszám * rekordméret`; ez **nem** `azonosító * rekordméret`, ha az azonosítók ritkák vagy rendezetlenek. A `read(n)` vége lehet `b""` (nincs több adat) vagy `n` bájtnál rövidebb, nem üres blokk (itt sérült, csonka rekord). Az olvasás után a pozíció a rekord végén áll, ezért írás előtt vissza kell ugrani.

```python
from pathlib import Path
from struct import Struct

rekord = Struct("<i20sd")


def rekord_ment(utvonal, azonosito, nev, pont):
    nev_bajt = nev.encode("utf-8")
    if len(nev_bajt) > 20 or b"\0" in nev_bajt:
        raise ValueError("A név legfeljebb 20 UTF-8 bájt és nem tartalmazhat nullát.")
    with open(utvonal, "ab") as fajl:
        fajl.write(rekord.pack(azonosito, nev_bajt, pont))


def rekordot_olvas(fajl):
    adat = fajl.read(rekord.size)
    if not adat:
        return None
    if len(adat) != rekord.size:
        raise ValueError("Csonka rekord.")
    return rekord.unpack(adat)


def rekordot_keres(utvonal, keresett_id):
    with open(utvonal, "rb") as fajl:
        while (adat := rekordot_olvas(fajl)) is not None:
            azonosito, nev, pont = adat
            if azonosito == keresett_id:
                return {"id": azonosito, "nev": nev.rstrip(b"\0").decode("utf-8"),
                        "pontszam": pont}
    return None


def pontot_modosit(utvonal, keresett_id, uj_pont):
    with open(utvonal, "r+b") as fajl:
        while True:
            pozicio = fajl.tell()
            adat = rekordot_olvas(fajl)
            if adat is None:
                return False
            azonosito, nev, _ = adat
            if azonosito == keresett_id:
                fajl.seek(pozicio)
                fajl.write(rekord.pack(azonosito, nev, uj_pont))
                return True


utvonal = Path("rekordok.bin")
with utvonal.open("wb"):
    pass
for adat in [(61, "Kiss Ági", 85.5), (2, "Papp Béla", 92.0), (8, "Sipos Éva", 78.0)]:
    rekord_ment(utvonal, *adat)

elotte = utvonal.read_bytes()
print("Módosítás előtt:", rekordot_keres(utvonal, 2))
with utvonal.open("rb") as fajl:
    fajl.seek(rekord.size)  # A második fizikai rekordhoz ugrunk.
    assert rekordot_olvas(fajl)[0] == 2
siker = pontot_modosit(utvonal, 2, 95.5)
utana = utvonal.read_bytes()
assert siker and len(elotte) == len(utana) == 96
assert elotte[:32] == utana[:32] and elotte[64:] == utana[64:]
friss = rekordot_keres(utvonal, 2)
assert friss == {"id": 2, "nev": "Papp Béla", "pontszam": 95.5}
print("Módosítás után: ", friss)
assert rekordot_keres(utvonal, 99) is None
siker = pontot_modosit(utvonal, 99, 0)
assert not siker and utvonal.read_bytes() == utana
```

Ha ismerjük a fizikai pozíciót, egy `seek()` és egy `read()` elég a rekordhoz. Ha csak az azonosítót ismerjük, az index nélküli keresés akár az összes rekordot megvizsgálja, függetlenül attól, hogy a találat módosítható-e helyben. Adatbázisokban a **lap** (*page*) az I/O logikai egysége: egy fix méretű lap több rekordot vagy egy indexcsomópontot tartalmazhat. A pufferkezelő gyorsítótárában már jelen lévő laphoz nem feltétlenül kell új eszközolvasás.

## 2. Notebookfeladat: B-fa értékekkel

**Feladat:** objektumorientáltan valósíts meg csomópontot és fát; a rendezett kulcsok mellett a hozzájuk tartozó értékeket (`payload`) is tárold. A csomópont levél, ha nincsenek gyermekei. A fa a gyökér mellett a `t ≥ 2` **minimális fokszámot** tárolja. Valósíts meg keresést, beszúrást és telített csomópont felosztását. Egyedi kulcsokat használunk; ismételt kulcsot elutasítunk.

- Egy nem gyökér csomópontban `t-1…2t-1` kulcs van. Egy belső csomópontban `k` kulcshoz `k+1` gyermek tartozik, így egy nem gyökér belső csomópontnak `t…2t` gyermeke lehet. Az üres fa gyökere kulcs nélküli levél; a belső gyökérben legalább egy kulcs és két gyermek van.
- Az ágak kulcstartományokat választanak szét. Kereséskor balról az első `≥` kulcs helyét keressük: egyenlőségnél a vele párhuzamos értéket adjuk vissza; különben a megfelelő gyerekbe lépünk, vagy levélnél `None`-t adunk. Találat belső csomópontban is lehet.
- Beszúráskor nem szállunk le megtelt gyermekbe: a `2t-1` kulcsból a `t-1` indexű középsőt **értékével együtt** felvisszük a szülőbe. Balra és jobbra egyaránt `t-1` kulcs marad; belső csomópontnál a gyermekek is megoszlanak. A telített gyökérhez új gyökér kell; csak ekkor nő a fa magassága. Az összes levél mindig azonos mélységű.
- Rögzített fokszámnál a keresés és a beszúrás `O(log n)` idejű, a szokásos törlési algoritmus szintén (alulfoglalt csomópontnál átrendezéssel vagy egyesítéssel, itt nincs implementálva). Egy teljes rendezett bejárás `O(n)`, nem `O(log n)`. Nagy elágazási foknál kevés csomópontot érint egy keresés; ha egy csomópont elfér egy lapon, ez kevés lapolvasást is jelenthet.

```python
from bisect import bisect_left
from dataclasses import dataclass, field


@dataclass
class Csomopont:
    kulcsok: list[int] = field(default_factory=list)
    ertekek: list[str | int] = field(default_factory=list)
    gyerekek: list["Csomopont"] = field(default_factory=list)

    @property
    def level(self) -> bool:
        return not self.gyerekek


class BFa:
    def __init__(self, t: int):
        if t < 2:
            raise ValueError("A minimális fokszám legalább 2.")
        self.t = t
        self.gyoker = Csomopont()

    def keres(self, kulcs: int) -> str | int | None:
        csomopont = self.gyoker
        while True:
            i = bisect_left(csomopont.kulcsok, kulcs)
            if i < len(csomopont.kulcsok) and csomopont.kulcsok[i] == kulcs:
                return csomopont.ertekek[i]
            if csomopont.level:
                return None
            csomopont = csomopont.gyerekek[i]

    def _feloszt(self, szulo: Csomopont, i: int) -> None:
        bal = szulo.gyerekek[i]
        t = self.t
        jobb = Csomopont(bal.kulcsok[t:], bal.ertekek[t:], bal.gyerekek[t:])
        szulo.kulcsok.insert(i, bal.kulcsok[t - 1])
        szulo.ertekek.insert(i, bal.ertekek[t - 1])
        del bal.kulcsok[t - 1:]
        del bal.ertekek[t - 1:]
        del bal.gyerekek[t:]
        szulo.gyerekek.insert(i + 1, jobb)

    def beszur(self, kulcs: int, ertek: str | int) -> None:
        if self.keres(kulcs) is not None:
            raise ValueError(f"Már létező kulcs: {kulcs}")
        maximum = 2 * self.t - 1
        if len(self.gyoker.kulcsok) == maximum:
            self.gyoker = Csomopont(gyerekek=[self.gyoker])
            self._feloszt(self.gyoker, 0)
        csomopont = self.gyoker
        while not csomopont.level:
            i = bisect_left(csomopont.kulcsok, kulcs)
            if len(csomopont.gyerekek[i].kulcsok) == maximum:
                self._feloszt(csomopont, i)
                if kulcs > csomopont.kulcsok[i]:
                    i += 1
            csomopont = csomopont.gyerekek[i]
        i = bisect_left(csomopont.kulcsok, kulcs)
        csomopont.kulcsok.insert(i, kulcs)
        csomopont.ertekek.insert(i, ertek)


fa = BFa(t=2)
for kulcs, ertek in [(10, "Tervező"), (20, "Elemző"),
                     (5, "Tesztszervező"), (6, "Fejlesztő")]:
    fa.beszur(kulcs, ertek)
assert fa.gyoker.kulcsok == [10]
assert [gyerek.kulcsok for gyerek in fa.gyoker.gyerekek] == [[5, 6], [20]]
assert fa.keres(10) == "Tervező"  # Belső csomópontban található.
assert fa.keres(20) == "Elemző"
assert fa.keres(5) == "Tesztszervező"
assert fa.keres(99) is None
print(fa.keres(10), fa.keres(20), fa.keres(5), fa.keres(99))
```

Kézi ellenőrzés: az első három kulcs után a gyökér `[5, 10, 20]`. A `6` beszúrása előtt felezünk: a `10` értékével együtt felkerül az új gyökérbe, a `6` pedig a bal levélbe kerül. Keress 99-et kézzel is: a jobb levélhez jutunk, de ott csak 20 van. Az első példában az érték egy sztring; valódi index esetében értékként akár a rekord fájlbeli bájtpozícióját is tárolhatjuk.

## 3. Notebookfeladat: lineáris és B-fa keresés mérése

**Feladat:** generálj 200 000 egyedi `(kulcs, érték)` párt, keverd össze, majd a rendezetlen lista mellé építs `t=32` fokszámú B-fát. Keresd mindkettőben a lista utolsó elemét (sikeres lineáris keresés legrosszabb helye), továbbá hasonlíts össze korai találatot és hiányzó kulcsot is. A fa építésének idejét külön mérd; a keresési időket és a pozitív B-fa idő esetén a hányadost írd ki. Azonos keresési eredményeket várunk.

```python
from random import Random
from statistics import median
from time import perf_counter

elemszam = 200_000
adatok = [(i, f"adat-{i}") for i in range(elemszam)]
Random(19).shuffle(adatok)

kezdet = perf_counter()
index = BFa(t=32)
for kulcs, ertek in adatok:
    index.beszur(kulcs, ertek)
print(f"Index építése: {perf_counter() - kezdet:.6f} s")


def linearis(keresett):
    for kulcs, ertek in adatok:
        if kulcs == keresett:
            return ertek
    return None


def mer(keres, kulcs, elvart, ismetles=15):
    idok = []
    for _ in range(ismetles):
        kezdet = perf_counter()
        talalat = keres(kulcs)
        idok.append(perf_counter() - kezdet)
        assert talalat == elvart
    return median(idok)


for kulcs, elvart in [adatok[-1], adatok[0], (-1, None)]:
    lista_ido = mer(linearis, kulcs, elvart)
    fa_ido = mer(index.keres, kulcs, elvart)
    print(f"{kulcs:>6}: lista {lista_ido:.9f} s | B-fa {fa_ido:.9f} s")
    if fa_ido > 0:
        print(f"        lista/B-fa időarány: {lista_ido / fa_ido:.2f}×")
```

A medián mérsékli a kiugró futásidők hatását. Nincs elvárt gyorsulási szám: a lista első eleme azonnal megtalálható, utolsó eleménél vagy hiánynál viszont teljes pásztázás kell. A lista és ez a fa is memóriabeli; ezek az idők nem tartalmaznak lemezhozzáférést. Az index helyet foglal, felépítése és karbantartása költséggel jár; sok keresésnél a kezdeti többlet megtérülhet.

## 4. Diasori házi feladat: lapolvasások számlálása, 10 000 elem

**Beadandó:** Google Colab notebookban önállóan valósítsd meg a B-fa keresését Pythonban, és egészítsd ki méréssel: egy **10 000 elemű** adathalmazon számold, egy keresés hány szimulált lemezolvasást (`seek` műveletet) igényel. A diasor szerint a beadás az egyetemi rendszeren keresztül, a következő gyakorlatig esedékes. Az alábbi lapmodell önellenőrzésül szolgál: próbálj legalább gyökérben, más szinten és levélben található kulcsot, továbbá hiányzó kulcsot mérni. A 200 000 elemű, futásidőt mérő feladat ettől különbözik.

Lemezen a Python-objektumokra mutató referenciák helyett **bájtpozíciókat** tárolunk. A példa szélességi sorrendben számozza a csomópontokat; a `j`-edik csomópont helye `j * LAPMERET`, a gyökéré `0`. A lap elején a kulcsszám és a levéljelző áll, utánuk a `(kulcs, érték)` mezők és belső lapnál a gyerekek bájtpozíciói; a maradék helyet nullák töltik ki. Az érték most egy képzeletbeli, fix 32 bájtos rekordfájlba mutat. A keresés nem építi vissza az egész fát: mindig csak a kiválasztott lapra ugrik, és az egyes ugrásokat számolja.

```python
from bisect import bisect_left
from random import Random
from struct import Struct

LAPMERET = 1024
FEJLEC = Struct("<HB")
PAR = Struct("<IQ")
MUTATO = Struct("<Q")


def lapokra_ment(fa, utvonal):
    max_kulcs = 2 * fa.t - 1
    if FEJLEC.size + max_kulcs * PAR.size + (max_kulcs + 1) * MUTATO.size > LAPMERET:
        raise ValueError("A választott fokszámmal egy csomópont nem fér a lapra.")
    csomopontok = [fa.gyoker]
    with open(utvonal, "wb") as fajl:
        for csomopont in csomopontok:
            elso_gyerek = len(csomopontok)
            csomopontok.extend(csomopont.gyerekek)
            lap = bytearray(FEJLEC.pack(len(csomopont.kulcsok), csomopont.level))
            for kulcs, ertek in zip(csomopont.kulcsok, csomopont.ertekek):
                lap.extend(PAR.pack(kulcs, ertek))
            for i in range(len(csomopont.gyerekek)):
                lap.extend(MUTATO.pack((elso_gyerek + i) * LAPMERET))
            fajl.write(lap.ljust(LAPMERET, b"\0"))
    return len(csomopontok)


def lapos_kereses(utvonal, kulcs):
    pozicio = olvasasok = 0
    with open(utvonal, "rb") as fajl:
        while True:
            fajl.seek(pozicio)
            lap = fajl.read(LAPMERET)
            olvasasok += 1
            if len(lap) != LAPMERET:
                raise ValueError("Hiányzó vagy csonka lap.")
            darab, level = FEJLEC.unpack_from(lap)
            parok_vege = FEJLEC.size + darab * PAR.size
            parok = list(PAR.iter_unpack(lap[FEJLEC.size:parok_vege]))
            i = bisect_left([k for k, _ in parok], kulcs)
            if i < darab and parok[i][0] == kulcs:
                return parok[i][1], olvasasok
            if level:
                return None, olvasasok
            pozicio, = MUTATO.unpack_from(lap, parok_vege + i * MUTATO.size)


kulcsok = list(range(10_000))
Random(42).shuffle(kulcsok)
lapos_fa = BFa(t=16)
for kulcs in kulcsok:
    lapos_fa.beszur(kulcs, kulcs * 32)

utvonal = "index_lapok.bin"
lapszam = lapokra_ment(lapos_fa, utvonal)
with open(utvonal, "rb") as fajl:
    assert fajl.seek(0, 2) == lapszam * LAPMERET

gyokerkulcs = lapos_fa.gyoker.kulcsok[0]
belso_kulcs = lapos_fa.gyoker.gyerekek[0].kulcsok[0]
for kulcs in (gyokerkulcs, belso_kulcs, 0, 9_999, 10_000):
    ertek, olvasasok = lapos_kereses(utvonal, kulcs)
    assert ertek == lapos_fa.keres(kulcs)
    print(f"Kulcs: {kulcs:>5} | rekordpozíció: {str(ertek):>6} | lapok: {olvasasok}")
assert lapos_kereses(utvonal, gyokerkulcs) == (gyokerkulcs * 32, 1)
assert lapos_kereses(utvonal, belso_kulcs) == (belso_kulcs * 32, 2)
```

Egy gyökérben lévő találathoz pontosan egy lap elég. Egy hiány megállapításához levélig kell eljutni, ami ugyanannyi lap, mint egy levélben megtalált kulcsnál. Egy `seek` itt egy logikai lapelérésnek felel meg, nem feltétlenül fizikai eszközolvasásnak. A modell csak egyszeri mentést és keresést mutat: nem támogat lemezes beszúrást, és saját, érvényes lapfájlt feltételez.

## Párhuzamos hozzáférés és zárolás

Az **elveszett frissítés** példája: két folyamat ugyanazt a `100` pontot olvassa; az egyik `+10`, a másik `+5` eredményét írja vissza. Ha a `105` az utolsó írás, elveszik a `+10`, pedig `115` lenne helyes. Nem elég csak a `write()` hívást lezárni: a teljes olvasás–módosítás–írás műveletet kell védeni. **Piszkos olvasás** esetén egy tranzakció olyan módosítást lát, amelyet még nem véglegesítettek, és később akár vissza is vonhatnak.

Az **osztott** (shared) zár több egyidejű olvasót enged, a megfelelő erőforrásra tett **kizárólagos** (exclusive) zár viszont az egyező szabályt követő többi olvasót vagy írót kizárja. Egy kis modellben `threading.Lock` használható szálak között, illetve közösen használt `multiprocessing.Lock` együttműködő folyamatok között. Egy szálzár önmagában nem véd más folyamatok hozzáférése ellen.

Egy B-fa felosztása több csomópontot is érinthet: az új jobb testvér létrejön, és a szülőben is változik a kulcs- és gyermeklista. Az egész fára tett egyetlen zár egyszerű, de feltartja a független ágak műveleteit is. Finomabb megoldás a *latch crabbing* vagy *lock coupling*: lefelé haladva a gyerekhez védelmet szerzünk, mielőtt a szülő védelmét elengedjük. Beszúráskor például a felsőbb szintek korán felszabadíthatók, ha a további művelet nem terjeszthet feléjük felosztást. A rövid ideig tartott *latch* a belső adatszerkezet épségét védi, nem helyettesíti a tranzakciók logikai zárolását.

**Tananyagforrások:** `Python_fájlkezelés_B-fa.ipynb`, `Adatbázisrendszerek 1. - B-fa Struktúra és Fájlkezelés Pythonban.pptx`.
