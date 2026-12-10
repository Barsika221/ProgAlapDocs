# CSS -- Alapvető tulajdonságok és szelektorok

## 1. Mi az a CSS?

A CSS (Cascading Style Sheets) egy stílusleíró nyelv, amellyel a
HTML-oldalak megjelenését formázhatjuk.

Segítségével beállíthatjuk például: - A szövegek és a háttér színét. - A
betűtípust és a betűméretet. - A szöveg igazítását. - Az elemek
szélességét és magasságát. - A margókat és a szegélyeket. - A képek
megjelenését.

A HTML a weboldal szerkezetét és tartalmát határozza meg, a CSS pedig a
megjelenését.

## 2. A CSS szabály felépítése

Egy CSS szabály három fontos részből áll: - **Szelektor:** megadja,
melyik HTML-elemet szeretnénk formázni. - **Tulajdonság:** megadja, mit
szeretnénk beállítani. - **Érték:** megadja a tulajdonság kívánt
értékét.

**Példa:**

``` css
p {
    color: blue;
    font-size: 16px;
}
```

-   `p`: szelektor, minden bekezdést kiválaszt.
-   `color`: tulajdonság, a szöveg színét állítja be.
-   `blue`: érték, a szöveg kék lesz.
-   `font-size`: a betűméretet állítja be.
-   `16px`: a betűméret értéke.

A tulajdonság és az érték közé kettőspont kerül, a deklaráció végére
pedig pontosvesszőt írunk.

## 3. CSS csatolása a HTML dokumentumhoz

A CSS-t külön fájlban is tárolhatjuk. Ezt külső stíluslapnak nevezzük.

Hozz létre egy `style.css` nevű fájlt a HTML fájl mellett.

A HTML dokumentum `head` részébe írd be:

``` html
<link rel="stylesheet" href="style.css">
```

A `href` attribútum adja meg a CSS fájl elérési útvonalát.

**Példa mappaszerkezet:**

``` text
Projekt/
│
├── index.html
└── style.css
```

## 4. Elem szerinti szelektor

Az elem szerinti szelektor egy adott HTML-elemtípus összes előfordulását
kiválasztja.

**Példa:**

``` css
p {
    color: blue;
}
```

A fenti szabály minden bekezdés szövegét kékre állítja.

További példák:

``` css
h1 {
    color: darkred;
}

h2 {
    color: darkblue;
}

body {
    background-color: lightgray;
}
```

## 5. Színek -- color és background-color

A `color` tulajdonság a szöveg színét állítja be.

A `background-color` tulajdonság az elem háttérszínét határozza meg.

**Példa:**

``` css
h1 {
    color: darkblue;
}

body {
    background-color: lightgray;
}
```

Színt névvel is megadhatunk, például: `red`, `blue`, `green`, `white`,
`black`, `lightgray`, `darkblue`, `darkred`.

Hexadecimális színkódot is használhatunk:

``` css
body {
    background-color: #eeeeee;
}

h1 {
    color: #1d4ed8;
}
```

## 6. Betűtípus és betűméret

A `font-family` tulajdonsággal a betűtípust, a `font-size`
tulajdonsággal pedig a betűméretet állíthatjuk be.

**Példa:**

``` css
body {
    font-family: Arial, sans-serif;
}

p {
    font-size: 16px;
}

h1 {
    font-size: 32px;
}
```

A `font-family` értékeként több betűtípust is megadhatunk. Ha az első
nem érhető el, a böngésző a következőt próbálja használni.

A `px` a pixel rövidítése, a méret megadására szolgáló egység.

## 7. Szöveg igazítása -- text-align

A `text-align` tulajdonsággal a szöveg vízszintes igazítását állíthatjuk
be.

  Érték       Jelentés
  ----------- --------------------
  `left`      Balra igazítás
  `right`     Jobbra igazítás
  `center`    Középre igazítás
  `justify`   Sorkizárt igazítás

**Példa:**

``` css
h1 {
    text-align: center;
}

p {
    text-align: justify;
}
```

## 8. Szélesség és magasság -- width, height

A `width` tulajdonság az elem szélességét, a `height` pedig a magasságát
állítja be.

**Példa:**

``` css
img {
    width: 300px;
    height: auto;
}
```

-   `width: 300px;` -- a kép szélessége 300 pixel lesz.
-   `height: auto;` -- a magasság automatikusan igazodik, így a kép
    képaránya megmarad.

Százalékos értéket is használhatunk:

``` css
div {
    width: 80%;
}
```

A `width: 80%` azt jelenti, hogy az elem a szülőelem szélességének 80
százalékát foglalja el.

## 9. Margók -- margin és padding

A HTML-elemek körül és belsejében is beállíthatunk térközt.

-   `margin`: külső margó, az elem körüli távolságot állítja be.
-   `padding`: belső margó, az elem tartalma és a szegélye közötti
    távolságot állítja be.

**Példa:**

``` css
div {
    margin: 20px;
    padding: 15px;
}
```

A fenti szabály 20 pixel külső és 15 pixel belső margót állít be.

**Középre igazított elem:**

``` css
div {
    width: 80%;
    margin: auto;
}
```

Az `auto` érték a rendelkezésre álló helyet automatikusan osztja el a
két oldalon, így a megadott szélességű blokk középre kerülhet.

## 10. Szegélyek és lekerekítés -- border, border-radius

A `border` tulajdonsággal szegélyt adhatunk egy HTML-elemnek.

``` css
div {
    border: 1px solid black;
}
```

A fenti szabály 1 pixel vastag, folytonos, fekete szegélyt állít be.

A `border-radius` tulajdonsággal lekerekíthetjük az elem sarkait.

``` css
img {
    border-radius: 10px;
}
```

A kép sarkai 10 pixeles lekerekítést kapnak.

## 11. Class -- osztály szerinti szelektor

A `class` segítségével több HTML-elemnek is ugyanazt az osztályt
adhatjuk, így ugyanazzal a CSS-szabállyal formázhatjuk őket.

**HTML:**

``` html
<p class="kiemelt">Ez egy kiemelt szöveg.</p>
<p>Ez egy normál szöveg.</p>
```

**CSS:**

``` css
.kiemelt {
    color: red;
}
```

A CSS-ben az osztály neve elé pontot (`.`) kell írni.

A fenti példában csak a `kiemelt` osztályú bekezdés szövege lesz piros.

## 12. ID -- azonosító szerinti szelektor

Az `id` segítségével egyedi azonosítót adhatunk egy HTML-elemnek.

**HTML:**

``` html
<div id="lablec">
    © 2026 – Minden jog fenntartva.
</div>
```

**CSS:**

``` css
#lablec {
    background-color: darkblue;
    color: white;
}
```

A CSS-ben az ID neve elé kettőskeresztet (`#`) kell írni.

**A class és az ID közötti különbség:**

  Attribútum   CSS-jelölés   Felhasználás
  ------------ ------------- -------------------------------------------------
  `class`      `.nev`        Több elem is használhatja ugyanazt az osztályt.
  `id`         `#nev`        Egyedi azonosító egy elemhez.

## 13. Egér fölötti állapot -- :hover

A `:hover` egy állapotszelektor. Akkor alkalmazza a megadott formázást,
amikor az egérmutató az elem fölé kerül.

**Példa:**

``` css
a:hover {
    color: red;
}
```

A hivatkozás színe pirosra változik, amikor az egérmutató fölé kerül.

## 14. Csoportos szelektor

Ha több HTML-elemet ugyanúgy szeretnénk formázni, a szelektorokat
vesszővel elválasztva csoportosíthatjuk.

**Példa:**

``` css
h1, h2, h3 {
    color: darkblue;
}
```

A fenti szabály mindhárom címsorszintre ugyanazt a szövegszínt állítja
be.

Táblázatoknál is hasznos:

``` css
td, th {
    border: 1px solid black;
}
```

Ez minden `td` és `th` elemnek fekete szegélyt ad.

## 15. Táblázatok formázása

A HTML-táblázatok megjelenését CSS segítségével is formázhatjuk.

**HTML:**

``` html
<table>
    <tr>
        <th>Név</th>
        <th>Életkor</th>
    </tr>

    <tr>
        <td>Péter</td>
        <td>20</td>
    </tr>

    <tr>
        <td>Anna</td>
        <td>19</td>
    </tr>
</table>
```

**CSS:**

``` css
table {
    border: 1px solid black;
}

td, th {
    border: 1px solid black;
}
```

A fenti példában a táblázat és a cellák is szegélyt kapnak.

## 16. CSS megjegyzések

A CSS-ben megjegyzéseket is elhelyezhetünk. Ezeket a böngésző nem
jeleníti meg, és a formázás működését sem befolyásolják.

**Példa:**

``` css
/* Ez egy CSS megjegyzés */

body {
    background-color: lightgray;
}

/* A főcím formázása */
h1 {
    color: darkblue;
}
```

A megjegyzés a `/*` jellel kezdődik és a `*/` jellel végződik.

## 17. Összefoglaló -- CSS tulajdonságok

  Tulajdonság          Felhasználás
  -------------------- ---------------------
  `color`              Szöveg színe
  `background-color`   Háttérszín
  `font-family`        Betűtípus
  `font-size`          Betűméret
  `text-align`         Szöveg igazítása
  `width`              Szélesség
  `height`             Magasság
  `margin`             Külső margó
  `padding`            Belső margó
  `border`             Szegély
  `border-radius`      Sarkok lekerekítése

## 18. Összefoglaló -- CSS szelektorok

  Szelektor    Felhasználás
  ------------ -------------------------------------------------
  `p`          Minden bekezdés kiválasztása
  `h1`         Minden első szintű címsor kiválasztása
  `img`        Minden kép kiválasztása
  `.kiemelt`   Kiemelt osztályú elemek kiválasztása
  `#lablec`    A lablec azonosítójú elem kiválasztása
  `a:hover`    Hivatkozás kiválasztása egér fölötti állapotban
  `td, th`     Táblázatcellák és fejléccellák kiválasztása

## 19. Teljes példa -- HTML és CSS együtt

**index.html**

``` html
<!DOCTYPE html>
<html lang="hu">
<head>
    <meta charset="UTF-8">
    <title>Első weboldalam</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="tartalom">

        <h1>Üdvözöllek!</h1>

        <p>Ez az első saját weboldalam.</p>

        <p class="kiemelt">
            Ezt a szöveget kiemeltük.
        </p>

        <img src="kep.jpg" alt="Egy kép">

        <a href="https://www.google.com">
            Google
        </a>

        <div id="lablec">
            Készítette: Péter
        </div>

    </div>

</body>
</html>
```

**style.css**

``` css
body {
    background-color: lightgray;
    font-family: Arial, sans-serif;
}

.tartalom {
    background-color: white;
    padding: 20px;
    width: 80%;
}

h1 {
    color: darkblue;
    font-size: 32px;
    text-align: center;
}

p {
    font-size: 16px;
}

.kiemelt {
    color: red;
}

img {
    width: 300px;
    height: auto;
    border-radius: 10px;
}

#lablec {
    background-color: darkblue;
    color: white;
}

a:hover {
    color: red;
}
```

A példában látható, hogyan kapcsolódik össze a HTML dokumentum és a
külső CSS fájl.

------------------------------------------------------------------------

**Fontos:** A CSS szabályoknál mindig figyelj a kapcsos zárójelekre
(`{ }`), a kettőspontra (`:`) és a pontosvesszőre (`;`). Ezek hiánya
hibás megjelenést okozhat.
