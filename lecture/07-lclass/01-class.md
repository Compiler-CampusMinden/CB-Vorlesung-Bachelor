---
author: Carsten Gips (HSBI)
title: "L-Class: Überblick, Syntax und AST"
---

::: tldr
TODO: anpassen

L-Fun erweitert Lispy um benutzerdefinierte Funktionen, Funktionsaufrufe und
`return`. Eine Funktionsdefinition mit `defn` legt einen Namen, Parameter mit Typen,
einen Rückgabetyp und einen Funktionskörper fest. Parameter bezeichnen lokale
Bindungen der Funktion; Argumente sind die beim Aufruf übergebenen Ausdrücke.
Funktionen können auch den Rückgabetyp `void` haben und am Ende ihres Körpers ohne
Rückgabewert enden.

Ein Funktionsaufruf ist ein Ausdruck: Sein erster Teilausdruck muss einen
Funktionswert ergeben, die übrigen ausgewerteten Teilausdrücke liefern die
Argumente. Deshalb können sowohl benannte Funktionen als auch zurückgegebene
Funktionen aufgerufen werden. Bei jedem Aufruf entstehen neue lokale Bindungen für
Parameter und Funktionskörper. Namen werden lexikalisch aufgelöst; eine Funktion
behält für spätere Aufrufe den Bezug zu ihrem Definitionskontext. So können lokale
Funktionen als Closures auf Werte aus einem umgebenden Aufruf zugreifen, auch
nachdem dieser Aufruf beendet ist.

Parameter können Defaultausdrücke besitzen; fehlende Argumente werden nur für
entsprechend belegte Parameter ersetzt. Durch Hoisting können Funktionen im
jeweiligen Scope auch vor ihrer textuellen Definition bekannt sein, etwa bei
wechselseitiger Rekursion. Eingebaute Funktionen wie `print()` werden in Java
implementiert, können in Lispy aber wie andere Funktionen aufgerufen werden.
Konkrete Syntax und AST erhalten dafür Regeln für Definition, Aufruf, Rückgabe und
Funktionstypen.
:::

# L-Class: Definition von Klassen

:::: notes
Mit L-Class erweitern wir unser Lispy um Klassen.

Klassen gruppieren Daten ("Felder" oder "Attribute" genannt) und Funktionen auf
diesen Daten ("Methoden" genannt). Felder und Methoden fasst man oft unter dem Namen
"Member" zusammen.

::: tip
## Designentscheidung: Alles "public"

In der Regel kommen noch Sichtbarkeiten hinzu, d.h. Member können beispielsweise
"private" (von außerhalb nicht zugreifbar) sein oder "public" (entsprechend
gekennzeichnete Member sind von außen zugreifbar).

Bei uns in Lispy (und in Mini-C++) wird **alles "public"** sein, weshalb wir in
Lispy auf eine entsprechende Auszeichnung verzichten. In Mini-C++ nutzen wir an
einigen Stellen das Keyword `public`, um kompatibel mit dem echten C++ zu bleiben.
In beiden Sprachen wird damit in der Toolchain einiges deutlich einfacher.
:::

Mit dem Keyword `defc` können wir Klassen definieren:
::::

``` clojure
(defc Point
    (def x : int)
    (defn m () : int (return 11)))
```

:::: notes
Über die Form `defc` definieren wir Klassen. Eine Klasse hat einen Namen und kann
mehrere Felder und Methoden kapseln (muss aber nicht). Felder werden syntaktisch in
Lispy über eine `VarDecl` **ohne Initialisierungsausdruck** modelliert. Für Methoden
verwenden wir in Lispy die bereits vorhandenen Funktionsdefinitionen `FunDecl` noch
einmal. Spezielle Sichtbarkeitsbezeichner gibt es in Lispy nicht, alles ist von
außen sichtbar und aufrufbar.

Feldnamen müssen eindeutig sein. Methoden können in Lispy nicht überladen werden,
d.h. die Funktionsnamen müssen ebenfalls eindeutig sein. Es wird zwischen Feldern
und Methoden unterschieden, dennoch darf derselbe Name nicht sowohl für ein Feld als
auch für eine Methode verwendet werden.

Im Beispiel ist `Point` eine Klasse mit einem Feld `x` (Integer) und einer Methode
`m()`, die keine Parameter hat und einen Integerwert zurückliefert.

::: important
## Designentscheidung: Eindeutige Membernamen

In Lispy müssen Member eindeutig am Namen erkannt werden können. Es darf also keine
doppelten Namen geben, d.h. insbesondere kein Überladen von Methoden, und es kann
kein Feld mit dem gleichen Namen wie eine Methode (und umgekehrt) geben.

Das erleichtert das Handling später deutlich ...

## Designentscheidung: Keine Initialisierung für Felder

In Lispy (und in Mini-C++) verzichten wir auf Initialisierungsausdrücke für Felder.

Dadurch ist die Initialisierung etwas umständlicher, wenn man andere Werte als die
Defaultwerte nutzen möchte: In Lispy muss man die `(object ...)`-Form (s.u.) bei der
Objekterzeugung nutzen. In Mini-C++ existiert Zuweisung und man kann die Felder nach
der Objekterzeugung einzeln nach Wunsch zuweisen.

Aber es erspart auch einiges Kopfzerbrechen, in welchem Scope ein
Initialisierungsausdruck nun ausgewertet werden muss. Vor allem später in L-Inherit,
wo wir auch Felder der Basisklasse über Vererbung berücksichtigen müssen.

## Designentscheidung: Felder nicht vom selben Klassentyp

In Lispy (und in Mini-C++) dürfen Felder nicht den Typ der Klasse haben, in der sie
definiert werden.

Wir haben nur den (impliziten) Defaultkonstruktor, der für jeden Typ den Defaultwert
berechnet. Wenn das für ein Feld mit dem Klassentyp passieren würde, würden wir in
eine Endlosschleife geraten:

``` clojure
(defc Point
    (def x : Point))
```

Wenn hier für `x` der Defaultwert berechnet wird, muss ein `Point` erzeugt werden.
Dazu muss dort ein `x` initialisiert werden, was einen `Point` braucht ...

Deshalb verbieten wir das in unserer Sprache. Der Typchecker muss das später prüfen
(dafür sparen wir uns das Hantieren mit der Rekursion).
:::
::::

# L-Class: Instanzen von Klassen erzeugen (Konstruktoraufruf)

::: notes
Klassen sind zunächst nur Strukturen mit Feldern und Methoden. Wir erzeugen Objekte
und nutzen die Klassenstruktur als "Schablone", d.h. ein Objekt hat die in der
Klasse angegebenen Felder und kennt die in der Klasse definierten Methoden.
:::

``` clojure
(defc Point
    (def x : int)
    (defn m () : int (return 11)))


(def p : Point)     ;; Variable vom Typ Point - Konstruktoraufruf
(. p x)             ;; Zugriff auf das Feld x
((. p m))           ;; Aufruf der Methode m()
```

:::::: notes
## Konstruktor: Defaultkonstruktor vom System (Interpreter)

Unsere Beispielklasse `Point` hat ein Feld `x` sowie eine Methode `m()`. Um eine
Instanz dieser Klasse zu erzeugen, reicht es, eine Variable mit diesem Typ
anzulegen: `p` ist eine Variable vom Typ `Point`. Dabei wird der **parameterlose
Defaultkonstruktor** aufgerufen - dieser wird **automatisch** von unserem
**Laufzeitsystem (Interpreter) bereitgestellt** und initialisiert jedes Feld mit dem
zum Typ passenden Defaultwert.

::: tip
So ähnlich funktioniert das im echten C++ auch:

``` cpp
Point p;
```

Dabei wird der Defaultkonstruktor für `Point` aufgerufen. Wenn `Point` selbst keinen
parameterlosen Konstruktor definiert, initialisiert C++ alle Felder. Bei
Klassentypen geschieht das über den Aufruf des Defaultkonstruktors der jeweiligen
Klasse, bei einfachen Typen ist der Wert für das Feld nicht spezifiziert.

Es gibt in C++ noch viele weitere Formen, Konstruktoren zu definieren und
aufzurufen. Zur Vereinfachung lassen wir es in Mini-C++ bei dieser einfachen
Variante.
:::

::: important
## Designentscheidung: Kein "new"

In Lispy gibt es kein `new` wie in Java oder anderen objektorientierten Sprachen.
Mit `(def p : Point)` wird eine neue Instanz von `Point` angelegt (mit
Defaultwerten). Für andere Initialisierungen haben wir in Lispy die
`(object ...)`-Form (s.u.).

In C++ gibt es zwar ein `new`, und das ruft auch den jeweiligen Konstruktor auf.
Aber es macht noch **mehr**: Es reserviert Speicher auf dem Heap (normalerweise
leben die Objekte/Variablen auf dem Stack) und legt das neue Objekt dort an. Es
kommt dann ein **Pointer** auf das Objekt zurück ... Wer von Java kommt: `new` ist
hier ein "*falscher Freund*"!
:::

## Zugriff auf Felder und Methoden

Jedes Objekt übernimmt die Struktur der Klasse. Es bekommt eine Liste mit Feldern,
die in der Klasse deklariert sind, und es kennt die Methoden, wie sie in der Klasse
deklariert sind.

Für den Zugriff nutzt man den `.`-Operator:

-   `(. p x)` greift auf das Feld `x` im Objekt `p` zu
-   `(. p m)` liefert die parameterlose Methode `m` aus der Klasse `Point` zurück
-   `((. p m))` ruft die parameterlose Methode `m` aus der Klasse `Point` auf dem
    Objekt `p` auf

Objekte haben also die in der Klasse definierte Struktur (Felder) und API
(Methoden). Gleichzeitig bilden sie eine Art Namensraum um die Felder und Methoden
herum. Jedes Objekt bekommt seinen eigenen Satz an Feldern, während die Methoden nur
einmal pro Klasse existieren müssen.

Über Objekte kann man also komplexere Zustände modellieren.

::: tip
In (Mini-) C++ wären das `p.x` bzw. `p.m()` (Feldzugriff bzw. Methodenaufruf).
`(. p m)` lässt sich nicht direkt nachbauen.
:::
::::::

# L-Class: Zugriff auf Member in Methoden und äußere Namen

::: notes
Klassen bilden ihren eigenen Namensraum mit eigenen Regeln für die Namensauflösung.
Dies wird insbesondere bei L-Inherit (Vererbung) eine wichtige Rolle spielen.

Deshalb werden **Member nicht lexikalisch** aufgelöst.
:::

``` clojure
(def y : int 9)

(defc Point
    (def x : int)
    (def y : int)
    (defn sum () : int
        (return (+ (. this x) y))))

(def p : Point)
((. p sum))
```

:::: notes
Für den Zugriff auf Member **innerhalb** von Methoden gibt es das Keyword `this`.
Damit wird das **eigene Objekt** referenziert, d.h. zum Zugriff auf ein Feld `x`
braucht man entsprechend `(. this x)`. Das funktioniert analog auch mit Methoden.
Den Zugriff über das spezielle Keyword `this` nennt man auch "qualifiziert".

Nicht qualifizierte Namen, etwa das `y` in der Methode `sum()`, wird normal
lexikalisch aufgelöst. Hier wird also **nicht** das Feld `y` gefunden, sondern nach
einem Namen `y` im umgebenden Scope gesucht.

Die Verwendung von `this` außerhalb von Methodenkörpern macht keinen Sinn und muss
vom Typechecker geprüft werden.

::: tip
## Designentscheidung: Memberzugriff immer qualifiziert

In Sprachen wie Java und C++ gibt es ebenfalls das `this`, mit unterschiedlicher
Syntax: Java hat `this.x`, in C++ wäre es `this->x`. Damit greift man wie in Lispy
und Mini-C++ auf die Member der Klasse zu.

Allerdings gibt es komplexere Auflöseregeln: Für unqualifizierte Namen in
Methodenkörpern wird oft zunächst lokal im Methodenkörper gesucht, dann in der
Klasse und erst dann im Definitionsscope der Klasse (und ggf. weiter aufwärts in der
Scope-Hierarchie).

Wir sparen in Lispy und Mini-C++ diese Unterscheidung und machen uns damit das
Tooling einfacher: In einer Methode bedeutet

-   `x`: Zugriff auf eine Variable `x`. Diese muss entweder lokal in der Methode
    oder im Scope, in dem die Klasse definiert wurde (und ggf. aufwärts in der
    Scope-Hierarchie), sichtbar sein. Kein Zugriff auf Feld gleichen Names (sofern
    existent).
-   `(m)`: Aufruf einer Funktion `m()`. Diese muss entweder lokal in der Methode
    oder im Scope, in dem die Klasse definiert wurde (und ggf. aufwärts in der
    Scope-Hierarchie), sichtbar sein. Kein Aufruf einer Methode gleichen Names
    (sofern existent).
-   `(. this x)`: Zugriff auf das Feld `x` der Klasse
-   `(. this m)` Zugriff auf die Methode `m()` der Klasse
-   `((. this m))` Aufruf der Methode `m()` der Klasse
:::
::::

# L-Class: Initialisieren von Objekten

::: notes
Der Defaultkonstruktor im Interpreter weist jedem Feld einen Defaultwert zu, der für
den jeweiligen Typ definiert wurde. Bei `int`-Feldern wäre dies beispielsweise der
Wert `0`. Das ist nicht besonders praktisch, weil Lispy keine Zuweisung kennt und
man entsprechend Objekte nach ihrer Konstruktion nicht mehr verändern kann.

Hier kommt die `(object ...)`-Form ins Spiel.
:::

``` clojure
(defc Point
    (def x : int)
    (def y : int)
    (defn sum () : int
        (return (+ (. this x) (. this y)))))

(def p : Point (object Point (x 10) (y 2)))
((. p sum))

(+
    (. (object Point (y 2))   y)
    (. (object Point (x 10))  y))
```

::: notes
In Lispy erzeugt die `(object ...)`-Form das angegebene Objekt und initialisiert die
angegebenen Felder mit den jeweiligen Ausdrücken. Es müssen nicht alle Felder
angegeben werden, die fehlenden Felder werden bei der Objekterzeugung mit ihrem
Defaultwert initialisiert. Die `(object ...)`-Form ist eine Expression und kann
damit an der Position des Initialisierungsausdrucks bei der Variablendefinition
verwendet werden, oder direkt in komplexeren Ausdrücken oder als Defaultwert für
Funktionsparameter.

Es gibt folgende Rahmenbedingungen:

-   Es muss mindestens eine Initialisierung (Name, Ausdruck) angegeben werden
-   Es darf keine mehrfachen Initialisierungen geben: `(object Point (y 2) (y 4))`
    wäre ein Fehler
-   Die verwendeten Namen müssen zu Feldern in der Klasse passen
-   Die Typen der Initialisierungsausdrücke müssen zu den Feldtypen passen
:::

# L-Class: Gebundene Methoden

::: notes
Eine Klasse definiert die Struktur: Welche Felder werden gruppiert, welche Methoden
gibt es? Ein Objekt vom Typ der Klasse bekommt eine Kopie der Felder, damit es
seinen eigenen Zustand verwalten kann (Klassen-Felder kennen Lispy und Mini-C++
nicht).

Die Methoden braucht man aber nicht pro Objekt kopieren, es reicht, wenn diese
einmal pro Klasse vorhanden sind. Beim Aufruf wird eine "bound method" (gebundene
Methode) erzeugt: Dazu legt man unterhalb des Closure-Scope der Methode einen neuen
Scope an und bindet dort `this` an das Objekt. Dann definiert man eine neue Funktion
mit Parameterliste und Body der ursprünglichen Methode und als Closure-Scope den
eben erzeugten `this`-Scope und liefert diese zurück ... Bei der Ausführung dieser
gebundenen Methode wird dann jeder Zugriff auf `this` in der Funktion auf das Objekt
umgelenkt.
:::

``` clojure
(defc Point
    (def x : int)
    (defn f () : int (return (. this x))))

(def p : Point (object Point (x 7)))
(def foo : (() -> int) (. p f))         ;; foo: bound method for f in p

(def q : Point (object Point (x 42)))
(def bar : (() -> int) (. q f))         ;; bar: bound method for f in q

(+ (foo) (bar))                         ;; (foo) == ((. p f)), (bar) == ((. q f))
```

:::: notes
Die Klasse `P` hat das Feld `x` und die Methode `f()`.

Bei der Erzeugung von `p` wird die Feldliste kopiert und in `p` das `x` mit dem Wert
`7` initialisiert. Analog für `q`, hier bekommt das lokale `x` den Wert `42`.

Die Objekte brauchen aber keine Kopie der Methoden! Es reicht, wenn sie ihre Klasse
kennen. Für den Methodenzugriff `(. p f)` schaut man in der Klasse von `p`, also
`P`, nach und sucht dort nach der Methode `f()`. Wir kennen seit L-Fun die
Interpretation von Funktionen - und Methoden sind zunächst nichts anderes als
einfache Funktionen. D.h. wir können die gefundene Methode dann im wesentlichen so
interpretieren, wie wir es in L-Fun gewohnt sind.

Damit dabei aber der Zugriff auf `this` im Methodenkörper klappt, müssen wir zur
Laufzeit wissen, was `this` bedeutet: Es bezieht sich ja auf unser Objekt `p` bei
`(. p f)` bzw. auf das Objekt `q` bei \`(. q f) ...

Dazu wird nach dem Finden der Methode in der Klasse `P` ein Kind-Scope von ihrem
Closure-Scope angelegt. Darin wird der Name `this` an das jeweilige aufrufende
Objekt gebunden. Diesen Kind-Scope nutzt man nun, um eine **neue** Funktion zu
definieren: Parameterliste und Liste der Statements im Body werden übernommen, als
Closure-Scope wird der Kind-Scope mit dem `this` benutzt. Diese Funktion liefert man
zurück und lässt dann die Maschinerie aus L-Fun ihren Job tun.

`(. p f)` erzeugt also eine Funktion, deren Closure-Scope ein `this` enthält,
welches auf `p` gebunden ist. Analog ist `(. q f)` eine **andere** Funktion, deren
Closure-Scope ein `this` enthält, welches auf `q` gebunden ist. Beide Funktionen
nennen wir deshalb "gebundene Methoden", und sie haben die gleiche Parameter- und
Statement-Listen der ursprünglichen Methode (als Kopie).

Wenn bei der Ausführung der gebundenen Methoden als normale Funktion das
`(. this x)` auftaucht, wird zunächst lokal im Body-Scope, dann im Parameter-Scope
und schließlich im neuen Scope darüber (dem `this`-Scope) nach `this` gesucht und
dort gefunden. Damit hat man das jeweilige aufrufende Objekt, und kann dort in
diesem Objekt das Feld `x` nachschlagen.

Damit kann man die gebundenen Methoden nahezu beliebig in Lispy herumreichen und zu
einer späteren Zeit aufrufen. (**In C++ geht das leider nicht.**) Beispielsweise
wurden oben zwei Variablen `foo` und `bar` definiert und als Werte wurden die
gebundenen Methoden zugewiesen. Damit kann man beide Variablen aufrufen und hat in
der Wirkung den bei `(foo)` den Methodenaufruf `(. p f)`und bei `(bar)` den Aufruf
von `(. q f)`.

::: tip
TODO: Diagramme anpassen: Environments zeigen mit Klassendefinition und Variablen,
Scopes der Methoden und gebundenen Methoden, Aufruf

    +-------------------------+
    | fact(3)                 |
    | Parameter: n = 3        |
    | wartet auf fact(2)      |
    +-------------------------+
                |
                v
    +-------------------------+
    | fact(2)                 |
    | Parameter: n = 2        |
    | wartet auf fact(1)      |
    +-------------------------+
                |
                v
    +-------------------------+
    | fact(1)                 |
    | Parameter: n = 1        |
    | wartet auf fact(0)      |
    +-------------------------+
                |
                v
    +-------------------------+
    | fact(0)                 |
    | Parameter: n = 0        |
    | liefert 1 zurück        |
    +-------------------------+

Die Aufrufe entstehen nacheinander. Sobald `fact(0)` zurückkehrt, werden die
vorherigen Aufrufe der Reihe nach fortgesetzt.

    fact(0)  ->  1
       |
       v
    fact(1)  ->  1 * 1
       |
       v
    fact(2)  ->  2 * 1
       |
       v
    fact(3)  ->  3 * 2 = 6

Bei den Environment-Referenzen haben wir eine lexikalische Verschachtelung:

                       +----------------------------------+
                       | Global Environment               |
                       | fact -> Funktionswert            |
                       +----------------------------------+
                          ^        ^        ^          ^
                          |        |        |          |
                         definiert in allen fact-Aufrufen
                          |        |        |           \
                   +------+        |        +-----+      +-----------+
                   |               |              |                  |
           +-------------+   +-------------+   +-------------+   +-------------+
           | fact(3)     |   | fact(2)     |   | fact(1)     |   | fact(0)     |
           | Param Scope |   | Param Scope |   | Param Scope |   | Param Scope |
           | n = 3       |   | n = 2       |   | n = 1       |   | n = 0       |
           +-------------+   +-------------+   +-------------+   +-------------+
                   ^               ^                 ^                 ^
                   |               |                 |                 |
             +-----------+    +-----------+    +-----------+     +-----------+
             | Body      |    | Body      |    | Body      |     | Body      |
             | Scope     |    | Scope     |    | Scope     |     | Scope     |
             +-----------+    +-----------+    +-----------+     +-----------+
:::
::::

# L-Class: Kombination von Funktionen und Klassen

::: notes
Damit lassen sich in Lispy "wilde" Sachen anstellen:
:::

``` clojure
(defc Point
    (def x : (() -> int))
    (defn f () : (() -> int) (return (. this x))))

(defn wuppie () : int
    (return 42))

(def p : Point (object Point (x wuppie)))

;; (. p x)      ;; wuppie
;; (. p f)      ;; bound method
;; ((. p f))    ;; wuppie
;; (((. p f)))  ;; 42


(def foo : (() -> (() -> int)) (. p f))
((foo))  ;; 42
```

::: notes
Felder können in Lispy auch einen Funktionstyp haben! `x` in `Point` ist vom Typ
einer parameterlosen Funktion, die einen Integer zurückliefert. Die Methode `f()` in
`Point` liefert eine solche Funktion zurück, indem es per `this` den Wert des Feldes
`x` zurückgibt.

Entsprechend kann man in Lispy bei der Objekterzeugung mit `object` auch eine
normale Funktion `wuppie()` als Initialisierung für das Feld `x` wählen.

Interessant sind jetzt die unterschiedlichen Zugriffe:

-   `(. p x)` greift auf das Feld `x` im Objekt `p` zu und liefert die Funktion
    `wuppie()` zurück.
-   `(. p f)` fragt die Methode `f()` auf dem Objekt `p` ab - `(. ...)` ist ja
    zunächst nur der Memberzugriff. Es kommt eine an `p` gebundene Methode zurück.
-   `((. p f))` ruft die Methode `f()` auf dem Objekt `p` auf und liefert über die
    gebundene Methode und `this` den Wert von Feld `x` im Objekt `p` zurück (also
    wieder die Funktion `wuppie()`)
-   `(((. p f)))` entspricht dem Funktionsaufruf von `wuppie()` und liefert die
    `42`.

Man sieht die gebundene Methode schön an der Signatur der Variablen `foo`: Sie ist
vom Typ `(() -> (() -> int))`. `foo` ist also eine parameterlose Funktion, die eine
ebenfalls parameterlose Funktion zurückliefert, die ihrerseits einen Integerwert
ergibt. Genau das ist `(. p f)`! Wir greifen über `(. ...)` auf das Member `f` in
`p` zu, finden die Methode `f()` in der Klasse `Point`, binden diese an `p` und
liefern die damit erzeugte neue Funktion ("gebundene Methode") zurück. Diese neue
Funktion ist `(. p f)`, also eine parameterlose Funktion, die beim Aufruf eine
parameterlose Funktion erzeugt (nämlich die in `x` für das Objekt `p` gespeicherte
Funktion zurückliefert), deren Ergebnis wiederum ein Intergerwert ist.
:::

# L-Class: Konkrete Syntax

::: notes
Wie immer ergänzen wir die bisherige konkrete Syntax mit den neuen Regeln:

``` ebnf
eform  ::= '(' '+' eform eform+ ')' | '(' '-' eform eform+ ')' | INT
INT    ::= [0-9]+
---
eform  ::= '(' '*' eform eform+ ')' | '(' '/' eform eform+ ')' | '(' '-' eform ')'
---
eform  ::= ID
sform  ::= eform
         | '(' 'def' ID ':' type eform? ')'
         | '(' 'let' '(' ltBdg* ')' sform+ ')'
ltBdg  ::= '(' ID ':' type eform? ')'
type   ::= 'int'
ID     ::= [a-zA-Z][a-zA-Z_0-9]*
---
eform  ::= 'true' | 'false'
eform  ::= '(' '<' eform eform ')' | '(' '>' eform eform ')' | '(' '==' eform eform ')' | '(' '!=' eform eform ')'
sform  ::= '(' 'if' eform sform+ elseb? ')' | '(' 'times' eform '(' ID ')'  sform+ ')'
elseb  ::= '(' 'else' sform+ ')'
type   ::= 'bool'
---
eform  ::= '(' eform eform* ')'
sform  ::= '(' 'defn' ID '(' param* ')' ':' type sform+ ')'
         | '(' 'return' eform ')'
param  ::= '(' ID ':' type eform? ')'
type   ::= 'void' | '(' '(' type* ')' '->' type ')'
---

eform  ::= '(' '.' 'this' ID ')' | '(' '.' eform ID ')'
         | '(' 'object' ID fdInit+ ')'
sform  ::= '(' 'defc' ID member* ')'
member ::= '(' 'def' ID ':' type ')' | '(' 'defn' ID '(' param* ')' ':' type sform+ ')'
fdInit ::= '(' ID eform ')'
type   ::= ID

lclass ::= sform* EOF
```
:::

::: slides
``` ebnf
...
---
eform  ::= '(' eform eform* ')'
sform  ::= '(' 'defn' ID '(' param* ')' ':' type sform+ ')'
         | '(' 'return' eform ')'
param  ::= '(' ID ':' type eform? ')'
type   ::= 'void' | '(' '(' type* ')' '->' type ')'
---

eform  ::= '(' '.' 'this' ID ')' | '(' '.' eform ID ')'
         | '(' 'object' ID fdInit+ ')'
sform  ::= '(' 'defc' ID member* ')'
member ::= '(' 'def' ID ':' type ')' | '(' 'defn' ID '(' param* ')' ':' type sform+ ')'
fdInit ::= '(' ID eform ')'
type   ::= ID

lclass ::= sform* EOF
```
:::

::: notes
## Klassendefinition

Eine Klasse hat einen Namen und eine (ggf. leere) Liste mit Members (Felder und
Methoden). Die Definition erfolgt mit der `defc`-Form.

Felder haben in Lispy und Mini-C++ nur einen Namen und einen Typ, aber keinen
Initialisierungsausdruck.

Methoden sind in Lispy und Mini-C++ syntaktisch zunächst nur Funktionen, die in
einer Klasse definiert werden.

## Klassentyp

Der Name einer Klasse bildet einen neuen Typ, d.h. der Name einer Klasse darf an
Stellen auftauchen, wo ein Typ erwartet wird.

## Memberzugriffe

Der Zugriff auf Member erfolgt **innerhalb von Methoden** über `this`:
`'(' '.' 'this' ID ')'`. Dabei ist der angegebene Name das gewünschte Member (Feld,
Methode) der Klasse.

Für Variablen von einem Klassentyp, etwa `(def p : Point)` erfolgt der Zugriff auf
Member ebenfalls über die `(. ...)`-Form: `'(' '.' eform ID ')'`, also
beispielsweise `(. p x)`.

Beide Formen sind Expressions, liefern bei der Auswertung also einen Wert.

## Objektinitialisierung

In Lispy können mit der `(object ...)`-Form neue Objekte erzeugt werden. Dazu muss
der Klassenname angegeben werden und eine Folge von
Name-/Initialisierungsausdruck-Paaren. Auch diese Form ist eine Expression.
:::

# L-Class: Abstrakte Syntax

::: notes
Wir ergänzen für den AST wie gewohnt die abstrakte Syntax:

``` ebnf
Expr   = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
---
Expr   = MulExpr(Expr, Expr) | DivExpr(Expr, Expr)
---
Expr   = VarExpr(String)
Stmt   = ExprStmt(Expr) | VarDecl(String, Type, Expr?) | BlockStmt([Stmt])
Type   = IntType
---
Expr   = BoolLiteral(Bool) | LessThanExpr(Expr, Expr) | GreaterThanExpr(Expr, Expr) | EqualsExpr(Expr, Expr) | NotEqualsExpr(Expr, Expr)
Stmt   = IfStmt(Expr, BlockStmt, BlockStmt) | TimesStmt(Expr, String, BlockStmt)
Type   = BoolType
---
Expr   = CallExpr(Expr, [Expr])
Stmt   = ReturnStmt(Expr) | FunDecl(String, Type, [VarDecl], BlockStmt)
Type   = VoidType | FunType([Type], Type)
---

Expr   = MemberAccessExpr(Expr, String) | ThisExpr()
Expr   = ObjectExpr(ClassType, [(String, Expr)])  // L-Class only
Stmt   = ClassDecl(String, [VarDecl], [FunDecl])
Type   = ClassType(String)

Lclass = [Stmt]
```
:::

::: slides
``` ebnf
...
---
Expr   = CallExpr(Expr, [Expr])
Stmt   = ReturnStmt(Expr) | FunDecl(String, Type, [VarDecl], BlockStmt)
Type   = VoidType | FunType([Type], Type)
---

Expr   = MemberAccessExpr(Expr, String) | ThisExpr()
Expr   = ObjectExpr(ClassType, [(String, Expr)])  // L-Class only
Stmt   = ClassDecl(String, [VarDecl], [FunDecl])
Type   = ClassType(String)

Lclass = [Stmt]
```
:::

::: notes
## Klassendefinition

Für die Klassendefinition erzeugen wir uns ein `ClassDecl`-Statement. Dieses kennt
den Namen der Klasse.

Die Felder modellieren wir im AST als Liste von `VarDecl`, letztlich sind Felder nur
Variablen in einer Klasse. Der Parser prüft über die Grammatik, dass es keine
Initialisierungsausdrücke gab.

Die Methoden bilden wir im AST als Liste von Funktionen ab.

## Klassentyp

Der Name einer Klasse bildet einen neuen Typ. Der Parser "weiss", wo in der Eingabe
ein Typ erwartet wird. Wenn dies ein Name (`ID`) ist, kann der Parser jetzt den
`ClassType`-Knoten im AST einbauen und den Namen festhalten. Für die bisher
verwendeten eingebauten Typen wie `int` ändert sich dadurch nichts.

## Memberzugriffe

Wir definieren `this` als eigene Expression, die `ThisExpr`. Damit können wir dann
den Memberzugriff uniform als `MemberAccessExpr(Expr, String)` definieren. Die
`Expr` ist ein Ausdruck, der dann `this` oder `p` ergeben könnte (also das Objekt),
und der String ist der Membername.

Damit können wir auf Felder zugreifen: `(. p x)` ist
`MemberAccessExpr(VarExpr("p"), "x")`, `(. this x)` wäre im AST eine
`MemberAccessExpr(ThisExpr, "x")`.

Der Zugriff auf Methoden ist prinzipiell damit ebenfalls abgebildet. Bei der
Auswertung der `MemberAccessExpr` kommt dann etwas zurück, was **aufgerufen** werden
kann. In der Regel hat deshalb man für einen Aufruf einer parameterlosen Methode wie
`((. p f))` den Knoten `CallExpr(MemberAccessExpr(VarExpr("p"), "f"), ())` im AST.

## Objektinitialisierung

Für die `(object ...)`-Form definieren wir die neue `ObjectExpr`. Diese speichert
den angegebenen Klassentyp sowie eine Liste mit Name-/Ausdruck-Paaren für die
Feldinitialisierung.
:::

# L-Class: Erweiterung der Pipeline für L-Class

-   ANTLR-Grammatik ergänzen
-   `class LispyAstBuilderLclass extends LispyAstBuilderLfun` plus neue AST-Klassen
-   `class NameResolverLclass extends NameResolverLfun`
-   `class TypeCheckerLclass extends TypeCheckerLfun`
-   `class InterpreterLclass extends InterpreterLfun`

# Wrap-up

TODO: anpassen

-   `defn`: Funktion mit Parametern, Rückgabetyp und Body
-   `return` beendet Funktionsaufruf, liefert Wert zurück
-   Aufruf: `(f a)` [-\> `f` ist ein Ausdruck, dessen Wert eine Funktion sein muss;
    `a` ist das übergebene Argument]{.notes}

::: readings
In [@Nystrom2021] kann man in Kapitel 12 "Classes" nachlesen. Wir werden allerdings
einige Stellen etwas anders handhaben als im Buch.
:::

::: outcomes
TODO: anpassen

-   k2: Ich kann Parameter und Argumente sowie Funktionsdefinition und
    Funktionsaufruf voneinander unterscheiden.
-   k2: Ich kann erklären, warum eine Closure auf den lexikalischen
    Definitionskontext ihrer Funktion verweist.
-   k2: Ich kann erläutern, wie Hoisting wechselseitige Funktionsaufrufe ermöglicht.
-   k3: Ich kann Funktionsdefinitionen, Rückgaben und Aufrufe in Lispy den passenden
    AST-Knoten zuordnen.
-   k3: Ich kann für kurze Funktionsaufrufe die Bindung von Argumenten und
    Defaultparametern bestimmen.
-   k4: Ich kann bei einem Beispiel mit verschachtelten Funktionen zwischen
    Aufrufreihenfolge und lexikalischer Sichtbarkeit unterscheiden.
:::

::: challenges
TODO: anpassen

**Aufruf oder Definition?**

Gegeben sei:

``` clojure
(defn twice ((x:int)) : int
    (return (+ x x)))

(def f : ((int) -> int) twice)
(f 3)
```

1.  Welche Formen sind Statements, welche sind Expressions?
2.  Skizzieren Sie die AST-Knoten für die Definition von `twice`, die Definition von
    `f` und den Aufruf `(f 3)`.
3.  Warum enthält `CallExpr` als *Callee* einen Ausdruck und nicht nur einen
    Funktionsnamen?

**Defaultparameter: Welche Aufrufe passen?**

Betrachten Sie:

``` clojure
(defn combine ((x:int 10) (y:int)) : int
    (return (+ x y)))
```

Beurteilen Sie `(combine 2 3)`, `(combine 2)` und `(combine)`. Ordnen Sie bei jedem
Aufruf vorhandene Argumente von links nach rechts den Parametern zu und markieren
Sie anschließend fehlende Werte.

**Funktionswert und Closure lesen**

Gegeben sei:

``` clojure
(defn makeAdder ((n:int)) : ((int) -> int)
    (defn add ((x:int)) : int
        (return (+ n x)))
    (return add))

(def addFive : ((int) -> int) (makeAdder 5))
(addFive 3)
((makeAdder 5) 3)
```

1.  Welche Ausdrücke ergeben einen Integer, welche einen Funktionswert?
2.  Woher stammen beim Aufruf von `addFive` die Werte für `n` und `x`?
3.  Zeichnen Sie die AST-Struktur des letzten Ausdrucks: Welche `CallExpr` ist
    *Callee* der äußeren `CallExpr`?

**Schleife vs. rekursive Funktion**

Im Skript wurde gezeigt, wie man mit einer rekursiven Funktion die Funktionalität
einer `while`-Schleife modellieren kann.

Diskutieren Sie: Welche der beiden Varianten hat welche Auswirkungen auf unsere
Pipeline?
:::
