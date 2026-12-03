# Main Notes

## Tartalomjegyzék

1. [Verziókezelés és Git](#1-verziókezelés-és-git)
2. [C# alapok](#2-c-alapok)
3. [C# OOP](#3-c-oop)
4. [Szoftvertesztelés](#4-szoftvertesztelés)

---

# 1. Verziókezelés és Git

## 1.1 Alapok

**Fogalmak:** `commit`, `repository`, `staging`, `log`, `hash`

Kérdések, amelyekre a verziókezelés választ ad:

- Mi történik, ha elromlik valami a kódomban?
- Hogyan követem a módosításokat?
- Mi van, ha másokkal dolgozom együtt?

Megoldás: **Git / GitHub**

A verziókezelő rendszer (Version Control System) nyilvántartja a projekt változásait. Nem egyszerűen másolatot készít, hanem változási történetet.

Ennek segítségével:

- megállapítható, hogy ki és mikor módosított valamit
- a változatok összehasonlíthatók
- visszaállíthatók
- párhuzamos fejlesztési ágak hozhatók létre
- több fejlesztő munkája összeilleszthető

## 1.2 Verziókezelő rendszerek típusai

| Típus | Példa | Jellemzők |
|---|---|---|
| Lokális | RCS | Csak egy gépen működik |
| Központosított | SVN | Egy szerver, több kliens |
| Elosztott | Git | Minden kliens teljes másolatot tárol |

### Lokális verziókezelés

A verziók egyetlen számítógépen találhatók.

- **Előnye:** egyszerű, a forrás nem kerül ki
- **Hátránya:** géphiba ellen nem véd, nincs csapatmunka

### Központosított verziókezelés (pl. SVN)

A központi szerver tartalmazza a projekt verzióit, a fejlesztők ehhez kapcsolódnak.

### Elosztott verziókezelés (pl. Git)

Minden klón rendelkezhet a teljes commit-történettel, internet- vagy szerverkapcsolat nélkül is.

```text
Fejlesztő A             Fejlesztő B
[teljes repo]           [teljes repo]
```

## 1.3 A Git

- Linus Torvalds készítette (2005)
- A Linux kernel fejlesztéséhez
- Nyílt forráskódú
- Elosztott architektúra

### A Git és a GitHub nem ugyanaz

- **Git:** verziókezelő program, lokális
- **GitHub:** Gitet használó szolgáltatás

```text
Git     = a verziókezelés eszköze
GitHub  = online szolgáltatás a Git projektekhez
```

## 1.4 Git alapfogalmak

### Repository

A **repo** a Git által kezelt projekt (a verziók tára). A projekt könyvtárában létrejövő rejtett `.git` könyvtár tartalmazza többek között:

- a commitokat
- az ágak adatait
- a konfigurációt
- a repo történetét

A `.git` könyvtár törlése esetén a munkafájlok megmaradnak, de a Git története elveszik.

### Working Directory

A mappa, ahol dolgozol: azok a fájlok, amiket a projektmappában tartunk.

### Staging Area

Köztes terület (előkészített fájlok): azt tartalmazza, mely módosítások kerülnek a következő commitba.

### Commit

A commit tartalmazza:

- szerző
- dátum
- üzenet
- állapotadatok
- egyedi azonosító (hash)

### Egyszerűsített folyamat

```text
Working Directory
    |
    | git add <file>
    v
Staging Area
    |
    | git commit -m "commit message"
    v
Repository
```

## 1.5 Git a gyakorlatban

### Telepítés ellenőrzése és beállítás

```bash
git --version
git config --global user.name "xyz"
git config --global user.email "xyz"
git config --global --list
```

### Első repo létrehozása

```bash
mkdir git-gyakorlas
cd git-gyakorlas
git init
```

A `git init` után a könyvtár Git repo lesz: megjelenik a `.git` mappa, ez tartalmazza a repositoryt.

```bash
git status
```

### Első fájl

Hozzunk létre egy `README.md` fájlt:

```markdown
# Git gyakorlás

Ez az első Git repóm
```

```bash
git status
git log
```

A fájl még *untracked*, vagyis a Git látja, de nem követi. Még nincsenek commitok.

### Staging

```bash
git add README.md
```

### Első commit

```bash
git commit -m "Projekt inicializálása"
```

A `-m` után rövid, de beszédes leírás áll.

### Történet

```bash
git log
git log --oneline     # egyszerűsített megjelenítés
```

### Gyors összefoglaló (quicknote)

```bash
mkdir git-gyakorlas
cd git-gyakorlas
git init
git status
git add README.md
git commit -m "Projekt inicializálása"
git log --oneline
```

## 1.6 Fájlállapotok

| Állapot | Jelentés |
|---|---|
| **untracked** | A Git még nem követi |
| **tracked / unchanged** | Követett, de még nem módosult |
| **modified** | Módosult az utolsó commit óta |
| **staged** | A módosítás bekerült a következő commit előkészített tartalmába |

## 1.7 Fontos parancsok

### git status

A legfontosabb diagnosztikai parancs a fájlállapotokhoz. Érdemes a műveletek előtt használni, ha nem vagyunk biztosak a repo állapotában.

```bash
git status
```

### git diff

Alaphelyzetben a working directory és a staging area közötti különbséget mutatja.

```bash
git diff
```

### git log

A commit történet.

```bash
git log                                      # teljes nézet
git log --oneline                            # tömör nézet
git log --oneline --graph --decorate --all   # ágakkal később különösen hasznos
```

### A commit hash

```text
b3ff8990880f8f0a1aa089891a8918...
```

A rövidített változata, pl. `b3ff899`, csak az első karaktereket tartalmazza. A commit hash segítségével konkrét commitokra tudunk hivatkozni.

## 1.8 Mit jelent a jó commit?

> Egy logikailag összetartozó változtatást tartalmaz.

| Kevésbé jó | Jobb |
|---|---|
| "változások" | "README hozzáadása" |
| "kész" | "Bejelentkezési űrlap validációjának javítása" |

A cél, hogy később a commit történetből érthető legyen a fejlesztés menete.

## 1.9 README.md

A `README.md` a repo egyik legfontosabb dokumentációs fájlja. A GitHub, GitLab és Bitbucket (nagyobb felhőszolgáltatók) jellemzően automatikusan megjelenítik a repo főoldalán, a böngészőben.

### Tartalma

- Mi ez a projekt
- Mire használható
- Hogyan telepíthető
- Hogyan indítható
- Követelményei
- Hogyan lehet közreműködni
- Milyen licenc alatt használható

[Minta README.md](/Orai%20Munka/11.09/README.md)

## 1.10 Markdown

Az MD egy jelölőnyelv formázott szöveg írásához.

````markdown
# Főcím
## Második szint
### Harmadik szint

**félkövér**
*dőlt*
`inline kód`

- lista elem
- másik elem

1. első
2. második

[Git](https://git-scm.com/)

> idézet

- [ ] nincs kész
- [x] kész

kódblokk:

```php
<?php
echo "Hello";
?>
```

táblázat:

| Név | Szerep |
|---|---|
| Anna | Frontend |
| Béla | Backend |
````

---

# 2. C# alapok

## 2.1 Vezérlési szerkezetek

### Elágazások (szelekció)

- `if` / `else if` / `else`
- `switch`

### Ciklusok (iteráció)

- `for`
- `while`
- `do { } while ();`
- `foreach`
- `break`, `continue`

```csharp
int osszeg = 0;
for (int i = 1; i < 10; i++)
{
    if (i % 3 == 0)
    {
        continue;
    }
    if (i > 8)
    {
        break;
    }
    osszeg += i;
}
Console.WriteLine(osszeg);

string input;
do
{
    Console.WriteLine("Adj meg..");
    input = Console.ReadLine();
} while (!int.TryParse(input, out int number));

int[] array = { 1, 2, 3, 4 };
foreach (int item in array)
{
    Console.WriteLine(" - " + item);
}
```

## 2.2 List<T> alapjai

`List<T>` (névtér: `System.Collections.Generic`)

- A tömbbel ellentétben dinamikus méretű (futás közben változhat)
- A `T` helyére bármilyen típus kerülhet: `int`, `string`, saját osztály
- 0-tól indexelhető

### Deklarálás, létrehozás

```csharp
List<tipus> nev = new List<tipus>();
List<tipus> nev = new List<tipus>() { ertek1, ertek2, ertek3 };
List<tipus> nev = new List<tipus>(tomb);   // meglévő tömbből lista
```

### Elemek hozzáadása, eltávolítása

| Művelet | Leírás |
|---|---|
| `nev.Add(ertek)` | Elem hozzáadása |
| `nev.AddRange(gyujtemeny)` | Gyűjtemény (pl. tömb) elemeinek hozzáadása |
| `nev.Insert(index, ertek)` | Beszúrás adott helyre |
| `nev.Remove(ertek)` | Érték eltávolítása |
| `nev.RemoveAt(index)` | Adott indexű elem eltávolítása |
| `nev.Clear()` | Összes elem törlése |
| `nev.Count` | Elemek száma |

### Elérés, módosítás

`nev[index]`

### Keresés

| Művelet | Leírás |
|---|---|
| `nev.Contains(ertek)` | Tartalmazza-e (`bool`) |
| `nev.IndexOf(ertek)` | Az első előfordulás helye |
| `nev.Find(feltetel)` | Az első elem, ami megfelel a feltételként megadott függvénynek |
| `nev.Exists(feltetel)` | Van-e megfelelő elem |

### Rendezés

- `nev.Sort()`
- `nev.Reverse()`

### Bejárás

- `for` ciklussal
- `foreach` ciklussal

### List<T> vs. tömb

- A lista dinamikus, a tömb fix méretű
- A lista is referencia típus
- `ToArray()`: `List<T>`-ből tömb
- `ToList()`: tömbből `List<T>`

## 2.3 Kivételkezelés

### Kivétel (Exception)

- Futásidejű hiba, megszakítja a program menetét
- Ha nincs lekezelve, a program leáll és hibaüzenetet ír ki
- A kivételosztályok mind az `Exception` osztályból származnak (öröklődnek)

### try-catch

```csharp
try // ha minden jó, semmi különös nem történik
{
    // kód, ami hibázhat (kivételt dobhat, pl. int.Parse)
}
catch (Exception ex) // ha hiba van, ez az intézkedés
{
    // mi történjen hiba esetén
    // ex.Message   - a hiba szöveges leírása
    // ex.GetType() - a kivétel pontos típusa
}
finally // elhagyható
{
    // mindig lefut
}
```

- Egy `try` blokkhoz több `catch` is tartozhat, különböző kivételtípusokra
- A `catch` ágakat a specifikustól az általános felé kell sorba rakni
- A `finally` blokkot jellemzően erőforrások felszabadítására használjuk (fájl, adatbázis-kapcsolat lezárása)
- Akkor is lefut, ha a `try`/`catch`-ben `return` volt

### Gyakori kivételtípusok

| Kivétel | Mikor |
|---|---|
| `DivideByZeroException` | Nullával való osztás |
| `IndexOutOfRangeException` | Érvénytelen index (tömb; listánál `ArgumentOutOfRangeException`) |
| `NullReferenceException` | `null` objektumon próbálunk metódust hívni |
| `FormatException` | Pl. sikertelen string → szám átalakítás |
| `ArgumentException` / `ArgumentNullException` | Érvénytelen paraméter |
| `InvalidOperationException` | Az objektum jelenlegi állapotában nem végezhető el a művelet |

### Kivétel dobása (throw)

```csharp
throw new KivetelTipus("uzenet");
```

> Saját logikai hibáknál is használhatjuk, nem csak a rendszer dobhat kivételt automatikusan.

- `throw;` (típus nélkül, `catch` blokkon belül): továbbadja az eredeti kivételt

### Saját kivételtípus

```csharp
class SajatProgramException : Exception
{
    public SajatProgramException(string message) : base(message) {}
}

class SajatModulException : SajatProgramException
{
    public SajatModulException(string message) : base(message) {}
}
```

- Akkor érdemes ilyet készíteni, ha a program saját, jól elnevezett hibatípusokat szeretne megkülönböztetni

### A try-catch NEM helyettesíti az ellenőrzést

- Ha egy hiba előre látható, azt előre ellenőrizzük (pl. `if`-fel)
- Csak a valóban kivételes, előre nem tervezhető esetekre használjuk

---

# 3. C# OOP

## 3.1 Miért kell, ha eddig is működött minden?

```csharp
List<int> id;
List<string> leltarszam;
List<string> nev;
// ...

class Tanulo
{
    public int oktazon;
    public string nev;
    public string email;
}

List<Tanulo> tanulok;
```

> "Eddig külön kezeltétek az **adatot** (változók, tömbök) és a **viselkedést** (függvények).
> Egy `Termek` neve, ára és készlete tömbökben volt tárolva, a hozzá tartozó logika (pl. eladás) meg egy külön függvényben, aminek át kellett adni ezeket az adatokat paraméterként.
> Az OOP (objektumorientált programozás) ezt a kettőt **összecsomagolja egy egységbe**: ez az osztály."

## 3.2 Alapfogalmak

| Fogalom | Jelentés | Kód |
|---|---|---|
| **Osztály (class)** | "Sablon" vagy "terv", ami leírja, milyen adatokat és viselkedést tartalmaz egy objektum | `class Neve { ... }` |
| **Objektum / példány (object / instance)** | Az osztály alapján ténylegesen, a memóriában létrehozott példány, saját adatokkal és viselkedéssel | `Neve valtozonev = new Neve();` |
| **Mező / property** | Az osztály által tárolt adat (pl. név, ár) | `this.name = "teszt elek";` |
| **Konstruktor** | Speciális "függvény", ami példányosításkor (objektum létrehozásakor) fut le, és beállítja a kezdeti állapotot | `class Neve { public Neve() {} }` |
| **Metódus** | Az osztályhoz tartozó függvény, ami az adott objektum adatain dolgozik | |

### Analógia

> Az osztály olyan, mint egy sütiforma: ő maga nem süti, csak a *formát* adja meg. Az objektum a konkrét kisült süti, amit a formával csináltunk. Egy formával (osztállyal) sok sütit süthetünk, mind ugyanolyan alakú, de más lehet a tartalmuk (más adatokkal töltöttek).

## 3.3 A négy alappillér

### 1. Egységbezárás (encapsulation)

- Az adatokat és a rajtuk dolgozó logikát **egy egységbe zárjuk**, és kontrolláljuk, mihez fér hozzá a külvilág
- Gyakorlati eszköze a **láthatóság** (hozzáférés-szabályozás): egy adat lehet csak az osztályon belül elérhető (`private`) vagy kívülről is (`public`)
- **Cél:** az objektum maga *őrködjön* a saját adatai felett, ne lehessen kívülről érvénytelen állapotba hozni
- Gyakori minta: az adatokat **rejtve** tartjuk, és kontrollált **kapukon** keresztül érjük el

### 2. Öröklés (inheritance)

- Egy osztály **átveheti** egy másik osztály (az "ős") adatait és viselkedését, majd **kiegészítheti vagy specializálhatja** azokat
- **Cél:** a közös tulajdonságok egyszeri leírása, elkerülve az ismétlődő kódot. Ha 3 különböző dolognak (tanár, diák, vendég) van közös vonása (mindnek van neve), azt egy közös ősben írjuk meg egyszer
- **"Is-a" kapcsolat:** öröklést akkor érdemes használni, ha kijelenthető, hogy pl. a diák *egyfajta* személy. Ha ez nem igaz, nem öröklés kell
- Nyelvenként eltér, hány közvetlen őse lehet egy osztálynak (Java és C#: 1 ősosztály, de több interfész; C++: több ősosztály is). Fontos tervezési döntéseket kell hozni

### 3. Többalakúság (polymorphism)

- Szó szerint "sokféle alak": **ugyanarra a metódusra különböző objektumok különbözően reagálnak**, annak ellenére, hogy kívülről ugyanúgy hívjuk őket
- Tipikus eset: egy közös ősosztályból származó, különböző objektumok listáját bejárjuk, és mindegyiken meghívjuk ugyanazt a metódust
- Mind a saját, specifikus viselkedésével válaszol
- **Miért hasznos?** A hívó kódnak nem kell `if`/`switch`-csel eldöntenie, hogy "milyen fajta" objektummal áll szemben
- Egyszerűen meghívja a metódust, és a megfelelő viselkedés magától lefut. Ez rugalmasabbá, bővíthetőbbé teszi a kódot: a hívó kódot nem kell módosítani

### 4. Absztrakció

*(Az órai jegyzetben ez a rész még üres.)*

---

# 4. Szoftvertesztelés

A szoftvertesztelés a program vizsgálata abból a célból, hogy **hibákat találjunk** és **csökkentsük a kockázatot**, mielőtt a program a felhasználóhoz kerül. A tesztelés nem bizonyítja, hogy a program hibátlan, de növeli a bizalmat benne.

## 4.1 Miért tesztelünk?

- Hibák megtalálása, mielőtt a felhasználó találja meg őket
- A kockázat csökkentése (pénz, adat, egészség, hírnév)
- Annak ellenőrzése, hogy a program megfelel-e a követelményeknek (kapcsolódó fogalom: TDD, Test Driven Development, azaz tesztvezérelt fejlesztés)
- Információ a döntéshez: kiadható-e a program?
- A minőség és a bizalom növelése

Minél később derül ki egy hiba, annál drágább kijavítani. Egy specifikációban talált ellentmondás egy mondat átírása; ugyanez a hiba éles üzemben akár egy egész rendszer leállását okozhatja.

### Híres példák

| Eset | Mi történt | Tanulság |
|---|---|---|
| Ariane 5 rakéta (1996) | Egy 64 bites lebegőpontos értéket 16 bites egésszé alakítottak, ez túlcsordult. A rakéta kb. 40 mp-cel a start után megsemmisült. | A régi, "bevált" kódot nem tesztelték az új körülményekre. |
| Mars Climate Orbiter (1999) | Az egyik csapat angolszász (font), a másik SI (newton) mértékegységgel számolt. A szonda túl mélyre süllyedt a légkörben és elveszett. | Két külön-külön jó rész rosszul működött együtt: integrációs hiba. |

## 4.2 Hibalánc: tévedés, hiba, meghibásodás

A "hiba" szót három különböző dologra használjuk. A tesztelésben ezeket szétválasztjuk, mert egymásból következnek.

**tévedés (ember) → hiba (a kódban) → meghibásodás (futás közben)**

| Fogalom | Angolul | Mi ez? |
|---|---|---|
| Tévedés | error, mistake | Emberi cselekvés, ami rossz eredményt hoz |
| Hiba (programhiba) | bug, defect, fault | A tévedés nyoma a kódban vagy dokumentumban |
| Meghibásodás | failure | A program futás közben nem úgy viselkedik, ahogy kell |

Nem minden hibából lesz meghibásodás: ha senki nem ír be pontosan 70 pontot, sosem derül ki.

### Tesztelés ≠ hibakeresés (debugging)

- A **tesztelés** megmutatja, *hogy* van hiba
- A **hibakeresés** megkeresi, *hol* van a hiba
- A tesztelést gyakran más végzi, mint aki a kódot írta; a hibakeresést általában a fejlesztő

## 4.3 Verifikáció és validáció

| | Verifikáció | Validáció |
|---|---|---|
| Kérdés | Jól csináltuk meg? | A jó dolgot csináltuk meg? |
| Mihez mérünk? | A specifikációhoz, a tervhez | A felhasználó valódi igényeihez |

Egy program lehet hibátlan a specifikáció szerint (verifikáció rendben), és mégis használhatatlan, ha rossz volt a specifikáció (validáció nem).

## 4.4 A tesztelés 7 alapelve

| # | Alapelv | Mit jelent? | Példa |
|---|---|---|---|
| 1 | A tesztelés a hibák jelenlétét mutatja ki, nem a hiányukat | Azt tudja bizonyítani, hogy van hiba, azt nem, hogy nincs | "Mind a 10 tesztem átment" ≠ a program hibátlan |
| 2 | A teljes tesztelés lehetetlen | | |
| 3 | Korai tesztelés | | |
| 4 | Hibafürtök | | |
| 5 | Féregirtó-paradoxon | | |
| 6 | A tesztelés környezetfüggő | | |
| 7 | A hibamentesség téveszméje | | |

## 4.5 Tesztszintek, V-modell

A programot 4 szinten teszteljük, a legkisebb résztől a teljes rendszerig. A V-modell megmutatja, melyik tesztszint melyik tervezési lépéshez tartozik: minden tervezési szinthez tartozik egy tesztszint.

```text
TERVEZÉS                                                   TESZTELÉS

Követelmények  <------------------------------------>  Átvételi teszt
  Rendszerterv  <-------------------------------->  Rendszerteszt
    Architektúraterv  <---------------------->  Integrációs teszt
      Részletes terv  <------------------>  Komponens (unit) teszt
                            Kódolás
```

| Szint | Mit tesztel? | Ki végzi? | Példa: osztálynapló-alkalmazás |
|---|---|---|---|
| Komponens (unit) teszt | Egy függvényt, osztályt, a többitől elkülönítve | Fejlesztő | `GetGrade(70)` 4-et ad-e? |
| Integrációs teszt | A modulok együttműködését (hívások, adatbázis, API) | Fejlesztő, tesztelő | A beírt jegy tényleg bekerül az adatbázisba? |
| Rendszerteszt | A teljes rendszert a specifikáció szerint | Tesztelő | Tanár belép → jegyet ad → szülő látja |
| Átvételi teszt | Megfelel-e a megrendelő és a felhasználó igényeinek | Megrendelő, felhasználó | Az iskola kipróbálja és elfogadja a rendszert |

**Tesztpiramis:** a tesztek nagy része legyen gyors, olcsó unit teszt (a piramis alja), kevesebb integrációs, és még kevesebb lassú, teljes rendszerteszt (a csúcs).

## 4.6 Teszttípusok

A tesztszint azt mondja meg, mekkora darabot tesztelünk, a teszttípus azt, hogy mit vizsgálunk rajta. Bármelyik típus bármelyik szinten előfordulhat.

| Típus | Mit vizsgál? | Példa |
|---|---|---|
| Funkcionális tesztelés | Mit csinál a program (specifikált működés) | 85 pontra 5-öst ad-e? |
| Nem funkcionális tesztelés | Milyen jól csinálja (sebesség, terhelhetőség) | 1000 diák |
| Megerősítő teszt (újratesztelés) | A kijavított hiba valóban megszűnt-e | Javítás után 70 pontra már 4-es? |
| Regressziós teszt | A javítás vagy módosítás nem rontott-e el mást | A 69 és a 84 pontra továbbra is a megfelelő jegyet adja? |
| Smoke teszt | Gyors, felületes (egyáltalán elindul-e) | Elindul a program, elfogad egy pontszámot, kiír egy jegyet |

A regressziós teszteket minden módosítás után célszerű lefuttatni, ezért automatizálni szokták (pl. unit tesztekkel).

## 4.7 Statikus és dinamikus tesztelés

| | Statikus tesztelés | Dinamikus tesztelés |
|---|---|---|
| Mit jelent? | A programot nem futtatjuk, csak a kódot vagy a dokumentumot vizsgáljuk | A programot futtatjuk és figyeljük a viselkedését |
| Módszerek | Kódátnézés (code review), a specifikáció átolvasása, statikus kódelemzés | Tesztek végrehajtása kézzel vagy automatikusan |
| Mit talál meg? | A hibát (defect) közvetlenül | A meghibásodást (failure), amiből a hibára következtetünk |
| Példa | Kódátnézéskor feltűnik a `points > 70` | Beírjuk a 70-et és 3-as jegy jön ki |

## 4.8 Fekete doboz és fehér doboz tesztelés

A különbség: ismerjük-e a kódot.

| | Fekete doboz | Fehér doboz |
|---|---|---|
| Miből tervezünk? | A specifikációból | A kód szerkezetéből |
| Kérdés | Azt csinálja-e, amit a leírás mond? | Minden utasítás, minden ág lefutott-e legalább egyszer? |
| Technikák | Ekvivalencia-osztályok, határérték-elemzés, döntési tábla | Utasítás- és áglefedettség |
| Példa | Csak a specifikált határokat ismerjük, ezek alapján választunk bemenetet | Látjuk az `if`-eket, és a feltételekhez választjuk a bemenetet |

A **lefedettség** (test coverage) megmutatja, hogy a tesztek a kód hány %-át futtatták le. A 100%-os lefedettség nem jelenti, hogy nincs hiba: a `points > 70` sor lefut egy `77`-es értékkel végzett teszttel is, és az eredmény helyes lesz, de a `70`-es értéknél a program helytelen jegyet ad vissza.

## 4.9 Teszttervezési technikák

Mivel nem tudunk minden bemenetet kipróbálni, a cél: kevés teszttel sok hibát találni. A két legfontosabb fekete doboz technika az **ekvivalencia-osztályozás** és a **határérték-elemzés**.

### A példa specifikációja (jegykalkulátor)

> A program 0–100 közötti egész pontszámból jegyet ad. Érvénytelen pontszámnál hibát jelez.

| Pontszám | Jegy |
|---|---|
| 0–49 | 1 |
| 50–59 | 2 |
| 60–69 | 3 |
| 70–84 | 4 |
| 85–100 | 5 |

### Ekvivalencia-osztályozás

A bemenetet olyan csoportokra bontjuk, amelyeken belül a program elvárhatóan *ugyanúgy* viselkedik. Minden osztályból elég egy képviselő: ha a 77 jó, a 78 már nem kell.

| Osztály | Tartomány | Képviselő | Várt eredmény |
|---|---|---|---|
| Érvénytelen (alul) | < 0 | -5 | Hibaüzenet |
| 1-es | 0–49 | 22 | 1 |
| 2-es | 50–59 | 55 | 2 |
| 3-as | 60–69 | 65 | 3 |
| 4-es | 70–84 | 77 | 4 |
| 5-ös | 85–100 | 91 | 5 |
| Érvénytelen (felül) | > 100 | 150 | Hibaüzenet |

7 osztály, 7 teszteset: ez alapnak kevés, mert a hibák leginkább a határértékeken vannak (`>` vagy `>=`?).

A számon kívüli bemenetet (`abc`, üres, `12.25`) is érdemes érvénytelen osztályként felvenni.

### Határérték-elemzés

Minden osztályhatárnál teszteljük a határértéket és a mellette lévő értéket, a határ mindkét oldalán.

| Határ | Tesztelt értékek | Várt eredmény |
|---|---|---|
| Érvénytelen / 1 | -1, 0 | Hibaüzenet, 1 |
| 1 / 2 | 49, 50 | 1, 2 |
| 2 / 3 | 59, 60 | 2, 3 |
| 3 / 4 | 69, 70 | 3, 4 |
| 4 / 5 | 84, 85 | 4, 5 |
| 5 / Érvénytelen | 100, 101 | 5, Hibaüzenet |

6 határ, határonként 2 érték = 12 teszt. Ez a hibás kódban megtalálja azokat a hibákat, amiket az ekvivalencia-osztályozás nem.

```csharp
// Szándékosan hibás példakód
public static int GetGrade(int points)
{
    if (points < 0 || points >= 100)
        throw new ArgumentException(/* ... */);

    if (points > 85) return 5;
    if (points > 70) return 4; // defect: 70-re 3-at ad vissza
    if (points > 60) return 3;
    if (points > 50) return 2;

    return 1;
}
```

A gyakorlatban a két technikát együtt használjuk: az osztályok adják a határokat, a határértékek a teszteseteket.

### Döntési tábla

Ha a kimenet több feltétel kombinációjától függ, a feltételek minden kombinációját táblába írjuk. Minden szabály egy teszteset.

| Feltétel / szabály | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Diák? | IGEN | IGEN | NEM | NEM |
| Szerda? | IGEN | NEM | IGEN | NEM |
| **Mozijegy-kedvezmény** | 50% + 20% | 50% | 20% | nincs |

## 4.10 Teszteset

A teszteset egy pontosan leírt próba: melyik állapotból, melyik bemenettel, milyen eredményt várunk. Az összetartozó tesztesetek együtt a tesztkészletet alkotják.

| Mező | Tartalom | Példa |
|---|---|---|
| Azonosító | Egyedi szám vagy kód | TC-07 |
| Leírás | Mit ellenőriz | A 4-es jegy alsó határa |
| Előfeltétel | Milyen állapotban kell lennie a rendszernek | A program fut és pontszámot vár |
| Bemenet | A tesztadatok | 70 |
| Várt eredmény | A specifikáció szerinti kimenet | `Grade: 4` |
| Tényleges eredmény | Amit a program ténylegesen visszaadott | `Grade: 3` |
| Státusz | Sikeres / sikertelen | Sikertelen |

A várt eredményt **a futtatás előtt** írjuk le a specifikáció alapján! Ha csak utólag nézzük meg, mit adott a program, könnyen elfogadjuk a rossz eredményt.

## 4.11 Hibajelentés

Ha egy teszteset sikertelen, hibajelentést írunk, hogy a fejlesztő meg tudja ismételni és ki tudja javítani a hibát.

```text
Title: Grade 3 is returned for 70 points instead of 4
Steps: 1. Start the program  2. Enter 70
Expected: "Grade: 4"
Actual: "Grade: 3"
Severity: Major
Priority: High
Environment: GradeCalculator v1.0, Win.
```

A jó hibajelentés:

- **reprodukálható:** a lépések alapján bárki elő tudja idézni
- **egy hiba = egy jelentés**
- **tényszerű:** várt vs. tényleges eredmény (nem "a program rossz")
- **a címe önmagában is érthető**

## 4.12 Súlyosság és prioritás

| | Súlyosság (severity) | Prioritás (priority) |
|---|---|---|
| Kérdés | Mekkora a baj? | Mennyire sürgős? |
| Ki dönti el? | Jellemzően a tesztelő | Jellemzően a projektvezető |

A kettő független egymástól:

- **magas súlyosság, alacsony prioritás:** a program összeomlik egy ritkán használt funkcióban
- **alacsony súlyosság, magas prioritás:** el van írva a cég neve a kezdőlapon