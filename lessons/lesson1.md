# 1. gyakorlat – Fájlszintű perzisztencia

**Dátum:** 2026. szeptember 9.  
**Cél:** szöveges napló és fix hosszúságú bináris rekordok kezelése C-ben, majd szöveges napló és strukturált JSON-adatok kezelése Pythonban.

## Miért kezdünk fájlokkal?

A **perzisztens** adat a program leállása után is visszaolvasható. A memóriabeli tömb eltűnik, de a fájl megmarad. Egy egyszerű fájl viszont még nem adatbázis-kezelő rendszer: ha nincs index, az azonosító megkereséséhez sorra kell venni a rekordokat (*sequential scan*); egy hosszabb szöveges mező miatt eltolódhat az összes későbbi rekord; két párhuzamos író pedig felülírhatja egymás módosítását. Fix méretű rekorddal megoldható a helyben frissítés, de az indexelést, a párhuzamos hozzáférés védelmét és a hibából való helyreállítást ettől még nem kapjuk meg.

A **CRUD** műveletek: létrehozás (*Create*), olvasás (*Read*), módosítás (*Update*) és törlés (*Delete*). Most az első hármat próbáljuk ki. A hozzáfűzés például új rekordot hoz létre egy már létező fájlban; a rekord létrehozása nem feltétlenül jelenti a fájl újralétrehozását.

## C: streamek, módok és hibák

Az `<stdio.h>` függvényei egy `FILE *` streameken keresztül dolgoznak. Ez nem a fájlbeli bájtpozíció, hanem a megnyitott adatfolyam kezelője. `fopen` hibakor `NULL`-t ad (például hiányzó fájl vagy jogosultság miatt). `fclose` lezárja a streamet, és az írás pufferének ürítésekor észlelt hibát is jelezheti (`EOF`); a pufferezett írás sikere önmagában még nem garantálja az adat túlélését áramkimaradáskor.

| Mód | Hozzáférés | Ha már létezik | Ha nem létezik |
| --- | --- | --- | --- |
| `r` / `rb` | olvasás | megőrzi | hiba |
| `w` / `wb` | írás | megnyitáskor kiüríti | létrehozza |
| `a` / `ab` | írás | minden írás a végére kerül | létrehozza |
| `r+b` | bináris olvasás és írás | megőrzi és pozicionálható | hiba |

Szövegfájlban az újsor kijelölheti a rekordhatárt, de a sorok változó hosszúságúak. Az `fprintf` formázva ír (`%d` például egész számot alakít szöveggé), hibakor negatív az eredménye. Az `fgets` legfeljebb a puffer méreténél eggyel kevesebb karaktert olvas, a végére `'\0'`-t tesz, és ha eléri az újsort, azt is megtartja. Hosszú sor több olvasásra oszlik. A `NULL` lehet fájlvég vagy hiba; a kettőt `feof` és `ferror` különbözteti meg. Az `fscanf` mezőket olvas formátum szerint (például `fscanf(f, "%d", &ertek) == 1` egy egész sikeres beolvasása), de nem teljes sorokat; soralapú érvényesítéshez előbb gyakran jobb `fgets`-szel olvasni.

### Bemelegítés: írás és olvasás

Mentsd `program.c` néven. Ez a program mindig újraírja a `teszt.txt` fájlt. A várt kimenet: `A fajl tartalma: Meres: 42`.

```c
#include <stdio.h>

int main(void) {
    FILE *f = fopen("teszt.txt", "w");
    if (!f) {
        perror("teszt.txt");
        return 1;
    }

    int kiirva = fprintf(f, "Meres: %d\n", 42) >= 0;
    if (fclose(f) == EOF || !kiirva) {
        fputs("Irasi hiba.\n", stderr);
        return 1;
    }

    f = fopen("teszt.txt", "r");
    if (!f) {
        perror("teszt.txt");
        return 1;
    }
    char sor[64];
    int beolvasva = fgets(sor, sizeof sor, f) != NULL;
    if (fclose(f) == EOF || !beolvasva) {
        fputs("A sor nem olvashato.\n", stderr);
        return 1;
    }
    return printf("A fajl tartalma: %s", sor) < 0;
}
```

**Futtatás:** helyben C-fordítóval dolgozz, például `gcc -std=c17 -Wall -Wextra program.c -o program`, majd Linuxon `./program`, Windowson PowerShellben `.\program.exe`. Colabban a C-kód elé ugyanabban a cellában írd be: `%%writefile program.c`. Egy külön cellában fordíts és futtass: `!gcc -std=c17 -Wall -Wextra program.c -o program && ./program`. Az alábbi C-programok önállóak: használj külön `.c` fájlneveket, és a parancsban cseréld a forrás- és programnevet. A fájlműveletek az aktuális munkakönyvtárban történnek; gyakorláshoz használj elkülönített könyvtárat. Colabban az adatfájl megmaradhat két programfutás között, de a futtatókörnyezet megszűnésekor elveszhet.

### 1. feladat: hallgatói napló (`feladat1.c`)

Fűzz egy hallgatónevet és a hozzátartozó Neptun-kódot egy sorban a `naplo.txt` végére `fopen` + `fprintf` használatával. Zárd le, nyisd meg olvasásra, majd `fgets` segítségével jelenítsd meg a **teljes** naplót. Valódi adatok helyett használj fiktív bejegyzéseket.

```c
#include <stdio.h>

int main(void) {
    FILE *f = fopen("naplo.txt", "a");
    if (!f) {
        perror("naplo.txt");
        return 1;
    }

    int saved = fprintf(f, "%s - %s\n", "Minta Dora", "QWE456") >= 0;
    if (fclose(f) == EOF || !saved) {
        fputs("Nem sikerult a naplo irasa.\n", stderr);
        return 1;
    }

    f = fopen("naplo.txt", "r");
    if (!f) {
        perror("naplo.txt");
        return 1;
    }

    char line[128];
    int ok = puts("A naplo tartalma:") != EOF;
    while (ok && fgets(line, sizeof line, f))
        ok = fputs(line, stdout) != EOF;
    ok = ok && !ferror(f);
    if (fclose(f) == EOF || !ok) {
        fputs("Nem sikerult a naplo olvasasa.\n", stderr);
        return 1;
    }
    return 0;
}
```

**Ellenőrzés:** üres munkakönyvtárban az első futás után egy sor, a második után két sor legyen; a fájl második megnyitása nem törölheti az előző sort. Az ismétlődést ebben a feladatban nem szűrjük.

## Bináris rekordok C-ben

A bináris mód bájtokat kezel szöveges átalakítások (például Windows-soremelés-konverzió) nélkül. Az `fwrite(forras, meret, darab, f)` és az `fread(cel, meret, darab, f)` az **egészben feldolgozott elemek számát** adja vissza. Ha egyetlen `Student` struktúrát (például `id`, `char nev[50]`, `float gpa`) mentünk, akkor a hívás alakja `fwrite(&hallgato, sizeof hallgato, 1, f)`, betöltéskor ugyanilyen típusú változó címét adjuk az `fread`-nek. Az eredmény mindkettőnél `1` legyen.

A nyers struktúra kiírása egyszerű és megspórolja a szöveges formázást, de az állomány nem olvasható közvetlenül egy szerkesztővel. A kisebb méret és gyorsabb feldolgozás nem garantált: egy pár karakteres név itt is a teljes mezőt foglalja. A `sizeof` tartalmazhat a fordító által beszúrt kitöltő bájtokat; a számábrázolás, bájtsorrend és igazítás platformonként eltérhet. Nyers struktúrában mutatót sem érdemes tárolni, mert a memória címe a következő futásban nem használható. Ezek a példák azonos adatelrendezésű C-programokat feltételeznek, nem hordozható fájlformátumot.

### 2. feladat: két rekord mentése és betöltése (`feladat2.c`)

Definiáld a `Termek` típust (`id`, fix szélességű `nev`, `ar`). Tölts fel egy kételemű tömböt, majd egyetlen `fwrite` hívással mentsd a `termekek.dat` fájlba. Másik, új tömbbe olvass vissza két rekordot, ellenőrizd a darabszámot, és írd ki mindhárom mezőt. Az ár itt egész forint, így elég az `int`; a két bináris programban pontosan ugyanaz a típus szerepeljen.

```c
#include <stdio.h>

typedef struct {
    int id;
    char nev[50];
    int ar;
} Termek;

int main(void) {
    const Termek eredeti[] = {
        {1, "Monitor", 68000},
        {2, "Eger", 12000}
    };
    Termek masolat[2];
    FILE *f = fopen("termekek.dat", "wb");
    if (!f) {
        perror("termekek.dat");
        return 1;
    }
    size_t mentett = fwrite(eredeti, sizeof eredeti[0], 2, f);
    if (fclose(f) == EOF || mentett != 2) {
        fputs("A ket rekord mentese sikertelen.\n", stderr);
        return 1;
    }

    f = fopen("termekek.dat", "rb");
    if (!f) {
        perror("termekek.dat");
        return 1;
    }
    size_t beolvasott = fread(masolat, sizeof masolat[0], 2, f);
    if (fclose(f) == EOF || beolvasott != 2) {
        fputs("Nem olvashato ket teljes rekord.\n", stderr);
        return 1;
    }
    for (size_t i = 0; i < beolvasott; ++i)
        printf("%d | %.*s | %d Ft\n", masolat[i].id,
               (int)sizeof masolat[i].nev, masolat[i].nev, masolat[i].ar);
    printf("Meret: %zu bajt (%zu bajt rekordonkent)\n",
           sizeof eredeti, sizeof eredeti[0]);
    return 0;
}
```

**Ellenőrzés:** `1 | Monitor | 68000 Ft` és `2 | Eger | 12000 Ft` jelenjen meg; a fájl mérete legyen két rekordnyi. A jelentett bájtszámot hasonlítsd össze a fájl tényleges méretével, ne feltételezz minden gépen azonos struktúraméretet.

### 3. feladat: módosítás helyben (`feladat3.c`)

Futtasd előbb a 2. feladatot. Nyisd meg az elkészült fájlt `r+b` módban, `fread`-del keresd meg a 2-es azonosítójú egeret, és állítsd az árát **15 000 Ft**-ra. A `fseek(f, eltolás, honnan)` a fájlpozíciót módosítja: `SEEK_SET` a kezdet, `SEEK_CUR` az aktuális pozíció, `SEEK_END` a fájl vége. Egy teljes beolvasás után már a rekord végén állunk, ezért `SEEK_CUR`-hoz egy rekordnyi negatív eltolás kell. A `sizeof` előjel nélküli, ezért a negálás **előtt** alakítjuk `long` típusra. Az újrapozicionálás az olvasásról írásra váltáshoz is szükséges ebben az update streamben; `fseek` nullával jelzi a sikert.

```c
#include <stdio.h>

typedef struct {
    int id;
    char nev[50];
    int ar;
} Termek;

int main(void) {
    FILE *f = fopen("termekek.dat", "r+b");
    if (!f) {
        perror("termekek.dat (elobb futtasd a 2. feladatot)");
        return 1;
    }
    int eredmeny = 2;  /* Nem található. */
    Termek t;
    for (;;) {
        size_t bajt = fread(&t, 1, sizeof t, f);
        if (bajt != sizeof t) {
            if (ferror(f) || bajt != 0) {
                fputs("Olvasasi hiba vagy csonka rekord.\n", stderr);
                eredmeny = 1;
            }
            break;
        }
        if (t.id != 2)
            continue;
        t.ar = 15000;
        if (fseek(f, -(long)sizeof t, SEEK_CUR) != 0 ||
            fwrite(&t, sizeof t, 1, f) != 1) {
            fputs("A rekord felulirasa sikertelen.\n", stderr);
            eredmeny = 1;
        } else {
            eredmeny = 0;
        }
        break;
    }
    if (fclose(f) == EOF) {
        fputs("A fajl lezarasa sikertelen.\n", stderr);
        return 1;
    }
    if (eredmeny == 0)
        puts("A 2-es rekord uj ara: 15000 Ft");
    else if (eredmeny == 2)
        fputs("Nincs 2-es azonositoju rekord.\n", stderr);
    return eredmeny;
}
```

**Ellenőrzés:** az első rekord és a teljes fájlméret maradjon változatlan. Az ár ellenőrzéséhez a 2. programnak csak az olvasó részét használd egy külön programban (ne futtasd újra a `wb` szakaszt, mert visszaállítaná a kiinduló állapotot). Próbáld ki hiányzó fájllal is: ne hozzon létre új állományt. A megoldás egy rekordot ír felül, de az azonosító megkeresése index híján továbbra is lineáris. Nem garantál atomi módosítást, és párhuzamos írásra nem biztonságos.

## Python: ugyanaz a napló kétféle erőforrás-kezeléssel

Szöveges módban a `write` sztringet vár, a `read` sztringet ad; az `encoding="utf-8"` mindkét irányban rögzíti a kódolást. A teljes fájl egyszerre is olvasható `read()`-del, nagy fájl esetén a fájlobjektumon végigiterálva viszont soronként is feldolgozhatjuk. A kézi `close`-t `try/finally` biztosíthatja; a rövidebb `with` blokk ugyanezt automatikusan megteszi akkor is, ha kivétel történik. A példa külön fájlt használ, hogy a C-s napló kódolása ne keveredjen a Pythonéval.

```python
utvonal = "naplo_python.txt"

naplo = open(utvonal, "a", encoding="utf-8")
try:
    naplo.write("Minta Áron - RST789\n")
    naplo.write("Minta Éva - UVW321\n")
finally:
    naplo.close()

naplo = open(utvonal, "r", encoding="utf-8")
try:
    korabbi = naplo.read()
finally:
    naplo.close()

with open(utvonal, "a", encoding="utf-8") as naplo:
    naplo.write("Minta Luca - KLM234\n")

with open(utvonal, "r", encoding="utf-8") as naplo:
    assert naplo.read() == korabbi + "Minta Luca - KLM234\n"

with open(utvonal, "r", encoding="utf-8") as naplo:
    for sor in naplo:
        print(sor.rstrip("\n"))
```

**Próba:** friss fájlban három sor jelenjen meg, második futáskor hat. A C-s feladat megismétléséhez nevezd el a fájlt `naplo.txt`-nek egy külön könyvtárban.

## Python: strukturált szöveg és módosítás JSON-ban

A **szerializáció** az adatszerkezet fájlba írható ábrázolássá alakítása. A `json.dump` egy listából és szótárakból olvasható dokumentumot készít; a `json.load` új Python-objektumot épít belőle. A JSON szerkezete nem azonos a Python memóriaképével. Egy dokumentum végéhez nem lehet egyszerűen újabb teljes JSON-dokumentumot fűzni és ugyanúgy `json.load`-dal betölteni.

**Feladat:** ments két terméket a `termekek.json` fájlba, töltsd vissza új változóba és jelenítsd meg a nevüket és árukat. Keresd meg sorban a 2-es azonosítót, írd át az árat 15 000 Ft-ra, majd csak találat esetén mentsd vissza a **teljes dokumentumot**. Jelezd a hiányzó azonosítót is.

```python
import json
from pathlib import Path

utvonal = Path("termekek.json")


def ment(termekek):
    with utvonal.open("w", encoding="utf-8") as fajl:
        json.dump(termekek, fajl, ensure_ascii=False, indent=2)
        fajl.write("\n")


def betolt():
    with utvonal.open("r", encoding="utf-8") as fajl:
        return json.load(fajl)


def arat_frissit(azonosito, uj_ar):
    termekek = betolt()
    for termek in termekek:
        if termek["id"] == azonosito:
            termek["ar"] = uj_ar
            ment(termekek)
            return True
    return False


eredeti = [
    {"id": 1, "nev": "Monitor", "ar": 68000},
    {"id": 2, "nev": "Egér", "ar": 12000},
]
ment(eredeti)
betoltott = betolt()
assert betoltott == eredeti
for termek in betoltott:
    print(f'{termek["nev"]}: {termek["ar"]} Ft')

siker = arat_frissit(2, 15000)
assert siker
assert betolt() == [eredeti[0], {**eredeti[1], "ar": 15000}]
print("Az egér új ára:", betolt()[1]["ar"])
mentes_utan = utvonal.read_bytes()
siker = arat_frissit(99, 5000)
assert not siker and utvonal.read_bytes() == mentes_utan
print("Nincs 99-es azonosítójú termék.")
```

**Önellenőrzés:** miért kell újraírni a JSON-dokumentumot, ha egy 999 Ft-os értéket 15 000-re cserélnél? A szöveges ábrázolás hossza változik, és az érték bájtpozícióját sem ismerjük előre. A teljes fájl beolvasása és újraírása egyszerű, de nagy fájlnál költséges; ráadásul a `w` azonnal kiüríti a korábbi fájlt. A fenti gyakorlat nem helyettesíti a tranzakciót vagy a biztonságos állománycserét.

**Tananyagforrások:** `C_fajlkezeles.pptx`, `C_feladat.pptx`, `C_data_manipulation.ipynb`, `Python_fájlkezelés.ipynb`. A `C_feladat.pptx` más kezdőárakkal, `float` árral és 9 999-es célárral szemlélteti ugyanezt a felülírást; az itt futtatható feladatpár a notebook egész forintos, 15 000 Ft-os változatát követi. A formátumokat ne keverd ugyanabban az adatfájlban.