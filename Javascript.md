### File

- Minden esetben `.js`-re kell végződnie a filenak.
- HTML-be ágyazni nem szabad javascript kódot.
- File elnevezés:  `funkcióTípus.js` vagy `modulFunkcióTípus.js`

### Fehér karaterek

- Kódrészleteket üres sorral kell elkülöníteni

- Kulcsszavak utáni `(`  karaktert egy space-el el kell választani

- Blokknyitó karakter `{` azonos sorba kell legyen a feltétellel egy space-el elválasztva

- Blokzáró karakter `}` új sorba kell legyen

- `funcion` paraméterek egy sorban legyenek és ne legyen elválasztva a `(`  és `)` 

- a function neve előtt és után pontosan egy space kell legyen

- unary opetátorok (csak egy paramétert támogató operátor) és operandusát ne válassza el space, kivéve ha az operátor kifejezés pl. `typeof` , `delete`

- Minden bináris operátort space-el kell elkülöníteni az operandusoktól mindkét oldalon, kivéve ha az egy `.` , `(`,`)`,`[`,`]` karakter

- Minden `,` után egy space vagy enter szükséges

- Minden `;` -t a kifejezés végén sortörés kísér

- Minden `;`-t a for ciklus vezérlő részében space kell kövessen

- Minden kifejezésnek követnie kell az épp aktuális behúzást

- Behúzás **4 space** és a régió bezárásáig (`}`,`]`,`)`) tart

- A ternary operátor lehetőség szerint maximum 2 mélységig menjen és egy sorba legyen igazítva

  - A következő szint az utolsó operandus legyen
  - A belsőbb szintek zárójelbe legyenek foglalva
  - A `?` és `:` karakterek space-el legyenek elkülönítve

  ```javascript
    var integer = function (value,default_value) {
          value = resolve(value);
          return typeof value === "number" ? Math.floor(value) : (typeof value === "string" ? value.charCodeAt(0) : default_value);
      };
  ```

  - Ha kettőnél több szint szükséges, a belső kifejezéseket új sorba kell tenni és a beszúrást növelni

  ```javascript
    var integer = function (value,default_value) {
          value = resolve(value);
          return typeof value === "number" ? Math.floor(value) : 
          		(typeof value === "string" ? value.charCodeAt(0) : 
           			(typeof value === "function" ? value():default_value));
      };
  ```

- Hosszú sorok kerülendőek, amennyiben ez nem megoldható, új sorba kell tördelni és behúzni

- Paraméterek nevének nem ajánott hosszúnak lennie és 10-nél lehetőleg kevesebb legyen

- `case`, `catch`, `default`, `else`, `finally` operátorok nem kifejezések, így nem kell behúzni őket

- A `case`-t lezáró `break` szó a régióval egy behúzásban legyen

- Tab és space keverése kerülendő, space a preferált

### Kommentek

Legalább funkciószinten kommentelni kell hogy később is érhető maradjon a kód, viszont felesleges kommenteket kerüljük. Csak ami nem egyértelműen észrevehető dolgokat kommenteljük

Az alábbi teljesen felesleges

```javascript
i=0; // i nullázása
```

### Változók

Minden változót ajánlott deklarálni használat előtt. Nem azért mert a nyelv nem engedi bárhol létrehozni, hanem mert így könnyebb megtalálni. 

Globális változókat ajánlott elkerülni.

Egyértelmű változónevek használata javasolt, és azok leírása hogy mire lesznek használva.

```javascript
var currentEntry; // currently selected table entry
var level;        // indentation level
var size;         // size of table
```

A javascript `var` -nak nincs block scope-ja, így ha blokkokban vannak definiálva összezavarhatja a más C-szerű nyelvhez szokott fejlesztőt.

### Metódusok

MInden metódust a használata előtt ajánlott deklarálni.

Belső metódusok elején a változók felsorolása ajánlott, így átláthatóbb lesz a kód.

A metódus neve és a `(` közé space kell, és a blokknyitó `{` pedig a sor végén space-el elválasztva. A blokkzáró karakter `}` a metódussal egy szinten legyen behúzva és a metódus tartalma egy behúzással bejjebb kell legyen.

Amennyiben a metódus névtelen (anonymous), akkor a `function` és a `(` karakter között egy space legyen.

Globális függvények kerülendőek.

### Elnevezések

Az elnevezések csak az angol ABC betűi, számok és a `_` karaktert tartalmazhatja. A `$` prefix foglalt és a `\` nem ajánlott. Az `_` karaktert kezdésre ne használjuk a nevekben. Minden változónév kisbetűvel kezdődik.