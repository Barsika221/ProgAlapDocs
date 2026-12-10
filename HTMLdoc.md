# HTML – Alapvető elemek dokumentációja

## 1. Mi az a HTML?

A HTML (HyperText Markup Language) egy jelölőnyelv, amelyet weboldalak szerkezetének és tartalmának kialakítására használunk.

Segítségével meghatározhatjuk például:
- A weboldal címeit.
- A bekezdéseket.
- A képeket.
- A hivatkozásokat.
- A felsorolásokat.
- A táblázatokat.

A HTML különböző elemekből (tagekből) épül fel.

Egy HTML elem általános felépítése:

```html
<tag>Szöveg vagy tartalom</tag>
```

- Nyitó tag: `<tag>`
- Tartalom: `Szöveg vagy tartalom`
- Záró tag: `</tag>`

## 2. HTML dokumentum alapvető szerkezete

Minden HTML dokumentum egy meghatározott szerkezettel rendelkezik.

```html
<!DOCTYPE html>
<html lang="hu">
<head>
    <meta charset="UTF-8">
    <title>Első weboldalam</title>
</head>
<body>

    <h1>Üdvözöllek!</h1>
    <p>Ez az első weboldalam.</p>

</body>
</html>
```

**Az egyes elemek jelentése:**

| Elem | Feladat |
|---|---|
| `<!DOCTYPE html>` | Meghatározza, hogy HTML5 dokumentumról van szó. |
| `<html>` | A teljes HTML dokumentumot tartalmazza. |
| `<head>` | A dokumentum háttérinformációit tartalmazza. |
| `<meta charset="UTF-8">` | Beállítja a karakterkódolást. |
| `<title>` | A böngészőfülön megjelenő címet határozza meg. |
| `<body>` | A weboldal látható tartalmát tartalmazza. |

## 3. Címsorok – Heading

A címsorokat a `h1`–`h6` elemekkel hozzuk létre.

A `h1` a legfontosabb és általában a legnagyobb címsor, míg a `h6` a legkisebb szintű.

**Példa:**

```html
<h1>Főcím</h1>
<h2>Második szintű címsor</h2>
<h3>Harmadik szintű címsor</h3>
<h4>Negyedik szintű címsor</h4>
<h5>Ötödik szintű címsor</h5>
<h6>Hatodik szintű címsor</h6>
```

**Fontos:** A címsorokat a tartalom logikai felépítésére használjuk, nem csupán a szöveg méretének megváltoztatására.

## 4. Bekezdés – Paragraph

A `p` elem segítségével szöveges bekezdéseket hozhatunk létre.

**Példa:**

```html
<p>
    A HTML segítségével weboldalakat készíthetünk.
    Ez egy bekezdés.
</p>

<p>
    Ez pedig egy másik bekezdés.
</p>
```

Minden `p` elem egy külön bekezdést jelent.

**További hasznos elemek:**

| Elem | Feladat |
|---|---|
| `<br>` | Sortörést hoz létre. |
| `<hr>` | Vízszintes elválasztó vonalat hoz létre. |
| `<strong>` | Fontos szöveget jelöl, általában félkövéren jelenik meg. |
| `<em>` | Hangsúlyos szöveget jelöl, általában dőlt formában jelenik meg. |

**Példa:**

```html
<p>
    Ez egy <strong>fontos</strong> szöveg.
    <br>
    Ez egy új sorban jelenik meg.
</p>

<hr>

<p>
    Ez egy <em>hangsúlyos</em> szöveg.
</p>
```

## 5. Képek – Image

Képek beszúrására az `img` elemet használjuk.

**Példa:**

```html
<img src="kep.jpg" alt="Egy tájkép">
```

Az `img` egy önlezáró elem, ezért nincs külön záró tagje.

**Fontos attribútumok:**

| Attribútum | Feladat |
|---|---|
| `src` | A kép elérési útvonala. |
| `alt` | Alternatív szöveg, amely leírja a képet. |
| `width` | A kép szélessége. |
| `height` | A kép magassága. |

**Példa méretezéssel:**

```html
<img src="images/parlament.jpg"
     alt="Budapesti Parlament"
     width="300">
```

**Képek elérési útvonala:**

Ha a kép ugyanabban a mappában van, mint a HTML fájl:

```html
<img src="kep.jpg" alt="Kép">
```

Ha egy `images` nevű almappában található:

```html
<img src="images/kep.jpg" alt="Kép">
```

## 6. Hivatkozások – Link

A hivatkozások létrehozásához az `a` elemet használjuk.

**Példa:**

```html
<a href="https://www.google.com">
    Google megnyitása
</a>
```

**Fontos attribútumok:**

| Attribútum | Feladat |
|---|---|
| `href` | Meghatározza, hogy hova mutat a hivatkozás. |
| `target` | Meghatározza, hogyan nyíljon meg a hivatkozás. |

**Új böngészőlapon történő megnyitás:**

```html
<a href="https://www.google.com" target="_blank">
    Google megnyitása
</a>
```

A `target="_blank"` segítségével a hivatkozás új böngészőlapon nyílik meg.

## 7. Felsorolások – Lists

A HTML-ben két alapvető felsorolástípust használunk.

### 7.1. Rendezetlen lista – Unordered List

A `ul` elemmel pontozott felsorolást készíthetünk.

A listaelemeket az `li` elem segítségével hozzuk létre.

**Példa:**

```html
<h2>Hobbijaim</h2>

<ul>
    <li>Programozás</li>
    <li>Gaming</li>
    <li>Autók</li>
</ul>
```

### 7.2. Rendezett lista – Ordered List

Az `ol` elem segítségével számozott felsorolást készíthetünk.

**Példa:**

```html
<h2>A weboldal készítésének lépései</h2>

<ol>
    <li>HTML fájl létrehozása</li>
    <li>HTML tartalom elkészítése</li>
    <li>Weboldal tesztelése</li>
</ol>
```

**A két lista közötti különbség:**

| Elem | Megjelenés |
|---|---|
| `ul` | Pontozott lista |
| `ol` | Számozott lista |
| `li` | Listaelem |

## 8. Div – Általános konténer

A `div` egy általános blokk szintű HTML elem.

Segítségével több HTML elemet egy közös csoportba foglalhatunk.

**Példa:**

```html
<div>
    <h2>Bemutatkozás</h2>

    <p>
        Sziasztok! Péter vagyok.
        Informatikát tanulok.
    </p>

    <p>
        Érdekel a programozás.
    </p>
</div>
```

A `div` önmagában nem ad külön jelentést a tartalomnak, elsősorban csoportosításra használjuk.

## 9. Táblázatok – Tables

A HTML segítségével táblázatokat is készíthetünk.

A táblázatok sorokból és oszlopokból állnak.

**A legfontosabb táblázatelemek:**

| Elem | Feladat |
|---|---|
| `table` | Létrehozza a táblázatot. |
| `tr` | Létrehoz egy táblázatsort. |
| `th` | Fejléccellát hoz létre. |
| `td` | Adatcellát hoz létre. |

### 9.1. Egyszerű táblázat

```html
<table>
    <tr>
        <th>Név</th>
        <th>Életkor</th>
        <th>Város</th>
    </tr>

    <tr>
        <td>Péter</td>
        <td>20</td>
        <td>Budapest</td>
    </tr>

    <tr>
        <td>Anna</td>
        <td>19</td>
        <td>Szeged</td>
    </tr>
</table>
```

**A táblázat felépítése:**

- A `table` tartalmazza a teljes táblázatot.
- A `tr` egy új sort hoz létre.
- A `th` fejlécet tartalmazó cellát készít.
- A `td` normál adatcellát készít.

### 9.2. Táblázat sorainak és oszlopainak értelmezése

A fenti példában:

- 3 sor található.
- 3 oszlop található.
- Az első sor a fejléc.
- A második és harmadik sor az adatokat tartalmazza.

**Fontos:** Minden új sorhoz külön `tr` elemet kell létrehozni. A soron belüli minden cellát külön `td` vagy `th` elembe kell helyezni.

## 10. Összefoglaló – HTML elemek

| HTML elem | Felhasználás |
|---|---|
| `html` | Teljes HTML dokumentum |
| `head` | Dokumentum információi |
| `title` | Böngészőfül címe |
| `body` | Látható tartalom |
| `h1`–`h6` | Címsorok |
| `p` | Bekezdés |
| `br` | Sortörés |
| `hr` | Vízszintes elválasztó |
| `strong` | Fontos szöveg |
| `em` | Hangsúlyos szöveg |
| `img` | Kép |
| `a` | Hivatkozás |
| `ul` | Rendezetlen lista |
| `ol` | Rendezett lista |
| `li` | Listaelem |
| `div` | Általános konténer |
| `table` | Táblázat |
| `tr` | Táblázatsor |
| `th` | Táblázat fejléccellája |
| `td` | Táblázat adatcellája |

## 11. Hasznos tudnivalók

**1. A HTML tageket mindig helyesen zárjuk le!**

Helyes:

```html
<p>Ez egy bekezdés.</p>
```

Helytelen:

```html
<p>Ez egy bekezdés.
```

**2. Egyes HTML elemek önlezárók.**

Például:

```html
<img src="kep.jpg" alt="Kép">
<br>
<hr>
```

**3. Az attribútumok a HTML elemek tulajdonságait határozzák meg.**

Például az `href` a hivatkozás célját, az `src` a kép elérési útvonalát adja meg.

**4. A HTML elemek egymásba ágyazhatók.**

Például:

```html
<div>
    <h2>Bemutatkozás</h2>
    <p>Ez egy <strong>fontos</strong> bekezdés.</p>
</div>
```

Az elemeket mindig megfelelő sorrendben kell lezárni.