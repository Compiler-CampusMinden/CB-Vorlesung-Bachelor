---
author: Carsten Gips (HSBI)
title: "L-Fun: Überblick, Syntax und AST"
---

::: tldr
TODO anpassen

L-If erweitert Lispy um boolesche Werte, Vergleiche, Verzweigungen und die Schleife
`times`.

Die Literale `true` und `false` sind Ausdrücke des Typs `bool`. Vergleichsausdrücke
wie `<`, `>`, `==` und `!=` liefern ebenfalls boolesche Werte.

Die Anweisungen `if` und `times` sind Statements und liefern selbst keinen Wert. Ein
`if` kann einen optionalen `else`-Zweig haben; im AST werden beide Zweige als
`BlockStmt` repräsentiert, wobei ein fehlender `else`-Zweig zu einem leeren Block
wird.

In der gezeigten Interpretersemantik gelten boolesche Werte direkt als wahr oder
falsch; Integerwerte gelten genau dann als falsch, wenn sie `0` sind (*Truthiness*).
`times` wertet zunächst die Anzahl der Durchläufe aus und bindet in jedem Durchlauf
eine neue Zählvariable vom Typ `int`. Jeder Durchlauf erhält ein eigenes lokales
Environment für den Schleifenrumpf. Die neuen Sprachkonstrukte erfordern passende
Erweiterungen der konkreten und abstrakten Syntax sowie der AST-Klassen.
AST-Builder, Nameresolver und Interpreter können von den Implementierungen der
vorherigen Sprachstufe erben und um die neuen Fälle ergänzt werden. Ausblick: In der
nächsten Einheit wird ein Typechecker als neuer Baustein zwischen Nameresolver und
Interpreter zusätzlich prüfen, ob Ausdrücke an den jeweiligen Stellen die erwarteten
Typen besitzen.
:::

# L-Fun: Funktionsdefinition, Rückgabe und Aufruf

::: notes
Mit L-Fun erweitern wir unser Lispy um Funktionen.

Wir unterscheiden zwei Arten von Funktionen: **Benutzerdefinierte Funktionen**
werden in Lispy formuliert und müssen entsprechend in unserer Interpreter-Pipeline
verarbeitet werden (Parsen, Prüfen, Interpretieren). Die **eingebauten Funktionen**
(auch manchmal "*native*" oder "*builtin*" Funktionen genannt) werden dagegen in der
Hostsprache des Interpreters (bei uns ist das Java) implementiert und stehen den
Usern von Lispy zur Verfügung und können dort wie benutzerdefinierte Funktionen
aufgerufen werden.

Mit dem Keyword `defn` können wir Funktionen definieren.
:::

``` clojure
(def a : int 10)

(defn foo ((x:int)) : int
    (+ x x)
    (return (+ x a)))

(foo 1)
```

:::: notes
Über die Form `defn` definieren wir Funktionen. Diese haben eine Liste mit
Parametern (ggf. leer) und einen Rückgabetyp, gefolgt von einer (nichtleeren) Menge
von Statements. Mit der `return`-Form können wir ein Ergebnis zurückliefern. Dabei
muss der Typ des Return-Ausdrucks zum Rückgabetyp der Funktion passen. Ein `return`
darf nur innerhalb einer Funktion vorkommen.

Für den Aufruf verwenden wir die in Lisp übliche Semantik: Das erste Symbol in einer
Liste wird als Funktion (oder Operator) interpretiert. D.h. `(foo 1)` ruft die
Funktion `foo` mit dem Argument `1` auf.

Funktionen können auch gar keine oder mehrere Parameter haben:

``` clojure
(defn bar () : int
    (return 42))

(defn foo ((x:int) (y:int)) : int
    (return (+ x y)))

(bar)
(foo 1 2)
```

Funktionen müssen auch nichts zurückliefern:

``` clojure
(defn wuppie ((x:int)) : void
    42)

(wuppie 1)
```

::: tip
## Parameter vs. Argumente

Die Begriffe "Parameter" und "Argument" werden häufig synonym verwendet.

Streng genommen bezeichnet ein Parameter eine lokale Variable im Kopf einer
Funktion: in `(defn foo ((x:int)) : int ...)` ist `x` ein **Parameter**. Beim Aufruf
werden dagegen Argumente übergeben: In `(foo 1)` ist der Ausdruck `1` ein
**Argument**.

(Wir werden noch sehen, dass beim Aufruf die Argumente ausgewertet und an die
Parameter gebunden werden.)
:::
::::

# L-Fun: Eingebaute (native) Funktionen

::: notes
Wir können unseren Usern im Interpreter vordefinierte Funktionen bereitstellen. In
Lispy gibt es beispielsweise die Möglichkeit, einen Integer über `print()` auf der
Konsole auszugeben:
:::

``` clojure
(print 42)      ;; print : int -> void
```

::: notes
Die Funktion `print : int -> void` ist eine im Interpreter eingebaute Funktion. Wir
können diese in Lispy direkt nutzen.
:::

# L-Fun: Funktionen und Scopes

::: notes
Funktionskörper bilden einen eigenen lokalen Scope:
:::

``` clojure
(def x : int 10)
(defn foo () : int
    (return (+ x 1)))           ;; global x

(foo)


(defn bar () : int
    (def x : int 100)
    (return (+ x 1)))           ;; local x (shadowing global x)

(bar)


(defn wuppie (x:int) : int      ;; parameter x (shadowing global x)
    (def x : int 100)
    (return (+ x 1)))           ;; local x (shadowing local x)

(wuppie 3)
```

:::: notes
Wie bereits in L-Var beim `let`-Statement kann man Funktionen als lokalen Scope
betrachten: Der Funktionskörper bildet einen neuen lokalen Scope, in dem die
Anweisungen der Funktion ausgeführt werden. Wir können also aus dem Funktionskörper
heraus die Variablen im umgebenden Scope "sehen" und auch mit neuen lokalen
Variablen verdecken.

Zwischen dem umgebenden Scope und dem Scope für den Funktionskörper verbirgt sich in
Lispy noch ein weiterer lokaler Scope, in dem die Parameter einer Funktion gebunden
werden. Wir haben also bei der Ausführung
`parent scope <- parameter scope <- function body scope`.

::: tip
## Scope vs. Environment (vs. Symboltabelle)

Ein *Scope* bezeichnet in Programmiersprachen einen **Sichtbarkeitsbereich**.

Wir unterscheiden zwischen der **statischen Analyse** (in der semantischen Analyse:
Nameresolver, Typechecker) und der **dynamischen Analyse** (in der Runtime:
Interpreter).

In der semantischen Analyse wollen wir Namen auflösen und Typen prüfen, und wir
laufen nur einmal über den Programmtext und interessieren uns nicht für Werte oder
Verzweigungen. Wir haben die Beziehung zwischen Namen und ihrer Definition und den
Sichtbarkeitsbereichen mit verschachtelten **Symboltabellen** modelliert und dazu
die Klasse `Scope` benutzt.

Im Interpreter gehen wir unter Umständen immer wieder über verschiedene Stellen im
Programmtext (etwa bei Schleifen), und wir führen bei einem `if`/`else` nur noch die
Zweige aus, die durch den Wert der Bedingung bezeichnet werden. Wir haben immer noch
das Konzept der Sichtbarkeitsbereiche (Scopes), aber wir interessieren uns hier für
die Werte, die einem Namen zugeordnet sind. Hierzu haben wir die verschachtelten
Scopes als **Environment** mit der Klasse `Env` modelliert.

Beide Strukturen werden streng synchron auf- und abgebaut. Allerdings legen wir in
der semantischen Analyse beispielsweise die Scopes für Parameter und Funktionskörper
nur einmal an pro Funktion, während das im Interpreter für jeden Aufruf neu
passiert.

Wir werden dem allgemeinen Sprachgebrauch folgen und hier die Begriffe "Scope" und
"Environment" synonym verwenden, so lange eindeutig ist, was gemeint ist (vgl. die
Diskussion in [L-Var: Environments](../04-lvar/03-environments.md)).
:::
::::

# L-Fun: Rekursive Funktion

::: notes
Funktionen können sich rekursiv aufrufen:
:::

``` clojure
(defn fact ((n : int)) : int
    (if (== n 0)
        (return 1)
        (else (return (* n (fact (- n 1)))))))

(fact 3)
```

:::: notes
Für jeden Aufruf werden die lokalen Scopes (Environments) für die Parameter und den
Funktionskörper neu angelegt, sie werden Kind-Scopes des jeweils aktuell gültigen
(Funktions-) Scopes. Erst bei Abschluss der Rekursion bauen sich diese Environments
wieder ab - entsprechend muss man hier auf eine wirksame Abbruchbedingung achten.

Für den Aufruf `(fact 3)` sieht die verschachtelte Kette der Aufrufkontexte am Ende
so aus:

    Global Environment: fac -> Function Definition
        |
        +-- call fac(3)
              |
              +-- Parameter Scope: n = 3
                    |
                    +-- Function Body Scope
                          |
                          +-- call fac(2)
                                |
                                +-- Parameter Scope: n = 2
                                      |
                                      +-- Function Body Scope
                                            |
                                            +-- call fac(1)
                                                  |
                                                  +-- Parameter Scope: n = 1
                                                        |
                                                        +-- Function Body Scope
                                                              |
                                                              +-- call fac(0)
                                                                    |
                                                                    +-- Parameter Scope: n = 0
                                                                          |
                                                                          +-- Function Body Scope

Dabei "sieht" jedes Environment nur das jeweilige Eltern-Environment, d.h. die
Verzeigerung der Kette geht nach oben.

Nach jedem Aufruf wird sein Funktionskörper-Scope und anschließend sein
Parameter-Scope abgebaut und der Kontrollfluss kehrt zum Aufrufer zurück:

    fac(0)  ->  1
       |
       v
    fac(1)  ->  1 * 1
       |
       v
    fac(2)  ->  2 * 1
       |
       v
    fac(3)  ->  3 * 2 = 6

::: tip
## Exkurs: Tail Recursion

In funktionalen Sprachen wird der rekursive Aufruf, der ganz am Ende steht, intern
im Compiler/Interpreter oft besonders behandelt: Hier muss in der Funktion nach der
Rückkehr aus der Rekursion ja nichts mehr gemacht werden. Damit kann man den Scope
(präziser: das Environment) direkt beim rekursiven Aufruf freigeben und nicht erst
bei der Rückkehr aus der Rekursion und bei Beendigung des aktuellen Aufrufs.
Außerdem kann man sich die Rückkehr zum aktuellen Aufruf sparen und "eine Stufe
höher" in der Aufrufkette zurückkehren. Dies nennt man auch **Tail Recursion** - der
rekursive Aufruf ist das letzte Statement in der Funktion.

Wir nutzen Java als Hostsprache, und die JVM als Laufzeitumgebung unterstützt dieses
Konzept nicht. Wir könnten es über passende Konstrukte in unserem Interpreter
modellieren, aber das würde den Rahmen für dieses Semester etwas sprengen.
:::
::::

# L-Fun: Beispiel While-Schleife mit rekursiven Funktionen

::: notes
Wir haben in Lispy keine Zuweisung. Entsprechend hatten wir auch keine klassischen
Schleifen modelliert, da diese eine modifizierbare Bedingung (beispielsweise eine
schreibbare Variable oder Nebeneffekte) brauchen, und wir hatten uns mit dem
`times`-Konzept beholfen. Dort hat der Interpreter einen angegebenen Namen pro
Durchlauf an den vom Interpreter verwalteten Zähler gebunden.

Mit rekursiven Funktionen können wir nun die Funktionalität einer `while`-Schleife
modellieren:
:::

``` clojure
(defn countdown ((n:int)) : int
    (if (< n 1)
        (print 42)
        (else
            (print n)
            (return (countdown (- n 1))))))

(countdown 5)


(defn sumto ((n:int) (acc:int)) : int
    (if (< n 1)
        (return acc)
        (else
            (return (sumto (- n 1) (+ acc n))))))

(sumto 5 0)
```

::: notes
## Einfacher rekursiver Aufruf

In `countdown()` rufen wir uns mit dem dekrementierten Argument neu auf, bis das
Argument den Wert 0 erreicht. Bei einem Aufruf mit dem Wert 5 entspricht das
ungefähr der folgenden `while`-Schleife in C++:

``` cpp
int i = 5;
while (i > 0) {
    print(i);
    i = i - 1;
}
print(42);
```

Die direkte `while`-Schleife sieht einfacher aus - die Funktion kann dagegen immer
wieder verwendet werden. Welche der beiden Versionen ist effizienter zur Laufzeit
gegeben unsere Modellierung des Interpreters? (vgl. Challenges)

## Aufruf mit Akkumulator

Das Ergebnis von `countdown()` wird über den Rückgabewert der Funktion berechnet.
Wir nutzen das im obigen Beispiel nicht - aber wenn man mit dem Rückgabewert
tatsächlich noch etwas berechnen müsste, dann würde das **nach** dem rekursiven
Aufruf passieren. In Sprachen, die Tail Recursion unterstützen, wäre das schlecht:
Durch die Berechnung nach dem rekursiven Aufruf hätten wir eben keine Tail Recursion
mehr und müssten auf die Vorteile verzichten.

Man kann sich hier mit einem "Akkumulator" behelfen: Das Ergebnis der Berechnung auf
einer Rekursionsstufe wird als Argument in den rekursiven Aufruf mit übergeben.
Dieser Parameter wird oft als "Akkumulator" bezeichnet, weil hier das Ergebnis
akkumuliert wird. Dadurch ist der rekursive Aufruf wieder in einer *tail position* -
nach dem letzten Aufruf steht das Ergebnis fest und es ist nichts mehr zu berechnen:
`(return acc)`.

Dies wird in `sumto()` demonstriert. Das Ergebnis wird im zweiten Parameter
mitgeführt (`acc`) und initial mit 0 gestartet. In jedem Schritt der Rekursion wird
eine Berechnung durchgeführt und das Teilergebnis dem nächsten rekursiven Aufruf
übergeben (`(+ acc n)`). Im letzten Aufruf können wir deshalb das Gesamtergebnis
direkt zurückgeben mit `(return acc)`. Wenn wir Tail Recursion unterstützen würden,
könnten wir an der Stelle auf das Aufrollen der Rekursion und das schrittweise
Abbauen der Environments verzichten und direkt zum Aufrufer zurück springen.
:::

# L-Fun: Defaultparameter

::: notes
Die Parameter unserer Lispy-Funktionen können Defaultwerte haben. Dabei spielt die
Position der Parameter mit Defaultwert in der Parameterliste keine Rolle:
:::

``` clojure
(def x : int 1)
(defn f ((x:int) (y:int 42)) : int
    (return (+ y x)))

(f 2 3)         ;; 2 + 3
(f 2)           ;; 2 + 42
(f)             ;; error
```

::: notes
Beim Aufruf werden die Parameter von links her an die übergebenen Werte gebunden.
Wenn weniger Argumente übergeben werden als Parameter vorhanden sind, werden die
restlichen Parameter mit ihren Defaultwerten belegt. Wenn dabei ein Parameter keinen
Default hat, ist dies ein Fehler und muss vom Typechecker zurückgewiesen werden.

Benannte Argumente kennt Lispy nicht.
:::

# L-Fun: Hoisting (Pseudo Vorwärtsdeklaration)

::: notes
Gelegentlich hat man die Situation, dass eine Funktion aufgerufen werden muss, bevor
sie im Code definiert werden kann.

Im folgenden Beispiel wird dies an `foo()` und `bar()` demonstriert. Beide
Funktionen rufen sich gegenseitig auf, wodurch eine der beiden Funktionen erst nach
dem Aufruf definiert werden kann:
:::

``` clojure
(defn foo ((n : int)) : int
  (if (== n 0)
    (return 0)
    (else (return (bar (- n 1))))))

(defn bar ((n : int)) : int
  (if (== n 0)
    (return 1)
    (else (return (foo (- n 1))))))


(foo 4)         ;; (foo 3) -> (bar 2) -> (foo 1) -> (bar 0) -> 1
```

::: notes
Da sich die Funktionen gegenseitig aufrufen, gibt es ein Problem beim Auflösen der
Namen und auch beim Evaluieren der Aufrufe: In `foo()` ist `bar()` noch nicht
bekannt! Für dieses Henne-Ei-Problem gibt es mehrere Lösungsansätze, beispielsweise
über Vorwärtsdeklaration von Funktionen oder Hoisting.

## Exkurs: Forward Declaration (Vorwärtsdeklaration)

In Sprachen wie C begegnet man diesem Problem mit der **Forward Declaration**. Dabei
gibt man nur die Signatur der Funktion an und kann sie dann benutzen (aufrufen).
Irgendwann muss in dem Scope dann aber auch genau eine Definition der Funktion (also
mit Funktionskörper) kommen ... (siehe Übungsblatt).

``` cpp
int bar(int);               // forward declaration

int foo(int n) {
    if (n == 0) {
        return 0;
    } else {
        return bar(n-1);
    }
}

int bar(int n) {
    if (n == 0) {
        return 1;
    } else {
        return foo(n-1);
    }
}
```

## Exkurs: Hoisting

In Sprachen wie Javascript werden die Funktionsdefinition virtuell nach oben in
ihrem jeweiligen Block/Scope gezogen.

Man macht einen zusätzlichen Pass über den AST und baut die Scopes auf/ab und
behandelt zunächst nur alle Funktionsdefinition und bindet ihre Namen an die
Definition im aktuellen Scope. Dabei kann man bereits Fehler wie Mehrfachdefinition
von Funktionen im selben Scope finden. Im zweiten Pass macht man dann das übliche
Nameresolving und im dritten Pass das Typechecking - dadurch sind dann die
Funktionsnamen bereits bekannt und wir können bei Funktionsaufrufen prüfen, ob diese
sichtbar sind und korrekt verwendet werden: Anzahl und Typen der Parameter
vs. übergebene Argumente, Typ des Return-Ausdrucks vs. Funktionsrückgabetyp, keine
Zuweisung an Funktionen, ...

**Wichtig**: Wenn man das macht, dann muss man das auch für den Interpreter so
implementieren. Auch hier muss ja beim Aufruf die Definition der Funktion vorhanden
sein, weil man sonst ja gar nicht weiß, was man da ausführen/evaluieren soll.

In **Lispy** werden wir **Hoisting für Funktionen** (und später in L-Class für
Methoden) anwenden.
:::

# L-Fun: Closures

::: notes
In Lispy können wir Funktionen auch in lokalen Scopes und insbesondere auch
innerhalb anderer Funktionen definieren. Wir können diese "internen" Funktionen auch
zurückgeben und später aufrufen:
:::

``` clojure
(defn makeAdder ((n:int)) : ((int) -> int)
    (defn add ((x:int)) : int
        (return (+ n x)))
    (return add))

(def addFive : ((int) -> int) (makeAdder 5))

(addFive 3)

(makeAdder 5)
((makeAdder 5) 3)
```

:::: notes
Dabei "schließen" die lokalen Funktionen wie `add()` den lokalen Kontext beim
Erzeugen "in sich ein": Das `n` in `add()` hängt direkt vom konkreten Aufruf von
`makeAdder()` ab und muss in `add()` "gefangen" werden. Das nennt man auch
**Closure**.

Wenn man die zurückgelieferte Funktion `add()` später aufruft, kann man immer noch
auf den lokalen Kontext zum Zeitpunkt der Erzeugung zugreifen, auch wenn dieser
Kontext eigentlich längst nicht mehr existieren sollte, da die äußere Funktion
`makeAdder()` bereits beendet ist.

Hier kommt uns die Modellierung unserer Environments zugute: Wir hatten auf den
einfachen Stack verzichtet und die Environments als verschachtelte Struktur mit
einem internen Verweis auf das umgebende Environment modelliert. Dadurch können wir
die Environments geeignet speichern und später noch einmal verwenden und auch das
frühere Eltern-Environment abfragen. Bei einem Stack hätten wir diese
Elternbeziehung nach dem Entfernen vom Stack nicht mehr ...

Da Lispy statisch typisiert ist, brauchen wir noch eine Möglichkeit, den Typ einer
Funktion anzugeben. Beispielsweise ist `add()` eine Funktion `int -> int`, d.h. sie
bildet einen Integer auf einen Integer ab. Die Funktion `makeAdder()` liefert eine
solche Funktion zurück, was in ihrer Signatur als `((int) -> int)` ausgedrückt wird.
Entsprechend hat auch die Variable `addFive` diesen Typ - wir initialisieren sie mit
dem Ergebnis eines `makeAdder()`-Aufrufs ...

::: tip
## Exkurs: Closure vs. Closure

Wer genau hinschaut, stellt fest, dass die Lispy-Closures recht großzügig sind. Sie
schließen immer den **gesamten** lokalen Kontext mit ein - auch Namen, die erst
später in diesem Kontext hinzugefügt werden (oder geändert würden, wenn wir eine
Zuweisung hätten), würden mit eingeschlossen.

Man kann das Konzept der Closure auch strikter fassen und nur die Elemente und deren
Zustand zum Zeitpunkt der Erzeugung der Closure einschließen. Dies wird
beispielsweise über "persistent Environments" realisiert. In [@Nystrom2021] (Kapitel
11 "Resolving and Binding") findet sich eine sehr anschauliche Diskussion zu diesem
Thema.
:::
::::

# L-Fun Konkrete Syntax

::: notes
Wie immer ergänzen wir die bisherige konkrete Syntax mit den neuen Regeln:

``` ebnf
eform ::= '(' '+' eform eform+ ')' | '(' '-' eform eform+ ')' | INT
INT   ::= [0-9]+
---
eform ::= '(' '*' eform eform+ ')' | '(' '/' eform eform+ ')' | '(' '-' eform ')'
---
eform ::= ID
sform ::= eform
        | '(' 'def' ID ':' type eform? ')'
        | '(' 'let' '(' ltBdg* ')' sform+ ')'
ltBdg ::= '(' ID ':' type eform? ')'
type  ::= 'int'
ID    ::= [a-zA-Z][a-zA-Z_0-9]*
---
eform ::= 'true' | 'false'
eform ::= '(' '<' eform eform ')' | '(' '>' eform eform ')' | '(' '==' eform eform ')' | '(' '!=' eform eform ')'
sform ::= '(' 'if' eform sform+ elseb? ')' | '(' 'times' eform '(' ID ')'  sform+ ')'
elseb ::= '(' 'else' sform+ ')'
type  ::= 'bool'
---

eform ::= '(' eform eform* ')'
sform ::= '(' 'defn' ID '(' param* ')' ':' type sform+ ')'
        | '(' 'return' eform ')'
param ::= '(' ID ':' type eform? ')'
type  ::= 'void' | '(' '(' type* ')' '->' type ')'

lfun  ::= sform* EOF
```
:::

::: slides
``` ebnf
...
eform ::= 'true' | 'false'
eform ::= '(' '<' eform eform ')' | '(' '>' eform eform ')'
        | '(' '==' eform eform ')' | '(' '!=' eform eform ')'
sform ::= '(' 'if' eform sform+ elseb? ')'
        | '(' 'times' eform '(' ID ')'  sform+ ')'
elseb ::= '(' 'else' sform+ ')'
type  ::= 'bool'
---

eform ::= '(' eform eform* ')'
sform ::= '(' 'defn' ID '(' param* ')' ':' type sform+ ')'
        | '(' 'return' eform ')'
param ::= '(' ID ':' type eform? ')'
type  ::= 'void' | '(' '(' type* ')' '->' type ')'

lfun  ::= sform* EOF
```
:::

::: notes
## Funktionsdefinition

Eine Funktion hat einen Namen, eine (ggf. leere) Parameterliste, einen Rückgabetyp
und einen nichtleeren Funktionskörper (Liste von Statements).

Die Parameter haben jeweils einen Namen und einen Typ und optional einen
Defaultwert.

Es steht ein `return` zur Verfügung, um aus einer Funktion einen Wert zurückgeben zu
können. Diese `return`-Form darf nur innerhalb von Funktionen stehen - außerhalb von
Funktionen ergibt sie keinen Sinn. Es ist mit CFG syntaktisch aber schwierig zu
prüfen, ob ein `return` innerhalb einer Funktion auftaucht. Wir werden diese Prüfung
deshalb späteren Bausteinen, konkret dem Nameresolver überlassen. Der Typ des
Ausdrucks muss zusätzlich dem deklarierten Rückgabetyp der Funktion entsprechen.
Diese Prüfung wird im Typechecker durchgeführt.

Die Funktionsdefinition ist ein Statement, die Ausführung der Definition ändert den
Zustand in den Interpreter-Environments und ergibt keinen Wert.

## Funktionsaufrufe

Ein Funktionsaufruf ist ein Ausdruck, den der Interpreter auswerten kann. Dabei wird
ein Wert vom deklarierten Rückgabetyp erzeugt und zurückgegeben. In Lisp-Tradition
wird das erste Symbol oder der erste Ausdruck in einer Liste als Funktionsaufruf
betrachtet. Oft nutzen wir dabei direkt den Funktionsnamen, etwa in `(foo 1 2 3)`.
Das wäre dann eine `ID` in der konkreten Syntax bzw. eine `VarExpr` in der
abstrakten Syntax. Für den Aufruf von Closures kann an der ersten Position aber auch
ein allgemeiner Ausdruck stehen, der sich nur zu einer Funktion evaluieren lassen
muss: `((makeAdder 5) 3)` - hier ist `(makeAdder 5)` ein Ausdruck, der zu einer
Funktion evaluiert. In L-Class werden wir analog den Zugriff auf Member einer Klasse
modellieren. Deshalb formulieren wir einen Funktionsaufruf als
`'(' eform eform* ')'` und prüfen im Nameresolver und Typechecker, was genau diese
erste `eform` ist.

## Funktionstyp

Funktionen müssen nichts zurückgeben. Das wird über den neuen eingebauten Typ `void`
ausgedrückt.

Damit wir Funktionen zurückgeben können und an Variablen binden können, müssen wir
die Signatur der Funktion als Typ formulieren können. Dies wird über die
syntaktische Struktur `'(' '(' type* ')' '->' type ')'` gemacht, die gut lesbar ist.
In Klammern werden die Typen der Funktionsparameter angegeben, ein leeres
Klammerpaar repräsentiert eine Funktion ohne Parameter. Der Rückgabetyp folgt hinter
dem `->`.
:::

# L-Fun: Abstrakte Syntax

::: notes
Wir berücksichtigen die neue Expression für den Funktionsaufruf sowie die neuen
Statements für die Funktionsdefinition und das `return` über zusätzliche neue Regeln
in unserer abstrakten Syntax:
:::

``` ebnf
Expr  = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
---
Expr  = MulExpr(Expr, Expr) | DivExpr(Expr, Expr)
---
Expr  = VarExpr(String)
Stmt  = ExprStmt(Expr) | VarDecl(String, Type, Expr?) | BlockStmt([Stmt])
Type  = IntType
---
Expr  = BoolLiteral(Bool) | LessThanExpr(Expr, Expr) | GreaterThanExpr(Expr, Expr)
      | EqualsExpr(Expr, Expr) | NotEqualsExpr(Expr, Expr)
Stmt  = IfStmt(Expr, BlockStmt([Stmt], BlockStmt([Stmt])
      | TimesStmt(Expr, String, BlockStmt([Stmt])
Type  = BoolType
---

Expr  = CallExpr(Expr, [Expr])
Stmt  = ReturnStmt(Expr) | FunDecl(String, Type, [VarDecl], BlockStmt([Stmt]))
Type  = VoidType | FunType([Type], Type)

Lfun  = [Stmt]
```

::: notes
## Funktionsdefinition

Die `FunDecl` bildet die Regel aus der konkreten Syntax ab.

Die Parameter haben jeweils einen Namen und einen Typ und optional einen
Defaultwert. Das erinnert von der Form her nicht zufällig an die Definition von
Variablen in der `def`-Form bzw. an das Binden lokaler Variablen in der `let`-Form.
Wir werden noch sehen, dass Funktionsparameter in einem neuen lokalen Scope gebunden
werden. Deshalb behandeln wir die Parameter wie (lokale) Variablen und nutzen
`VarDecl` für die Modellierung der Parameter.

Der Körper der Funktion bildet einen neuen lokalen Scope, in dem die Statements der
Funktion ausgeführt werden sollen. Damit wir das uniform behandeln und uns
Sonderfälle ersparen können, nutzen wir hier das bereits bekannte
`BlockStmt([Stmt])` mit einer Liste von Statements.

## Funktionsaufrufe

Die `CallExpr` entspricht direkt der Regel in der konkreten Syntax. Wir haben einen
"Callee", also einen Ausdruck, der ausgewertet eine Funktion ergeben muss.
Zusätzlich haben wir eine Liste mit Ausdrücken, deren Werte an die jeweiligen
Funktionsparameter gebunden werden müssen. Diese Liste kann leer sein. Benannte
Argumente kennt Lispy nicht.

## Funktionstyp

Wir ergänzen einen `VoidType`, den wir intern über die Möglichkeiten der Hostsprache
(Java) realisieren. Für den Funktionstyp kapseln wir die Liste der Typen der
Funktionsparameter (kann leer sein) und den Rückgabetyp der Funktion.
:::

# L-Fun: Erweiterung der Pipeline für L-Fun

-   `class LispyAstBuilderLfun extends LispyAstBuilderLif`
-   `class NameResolverLfun extends NameResolverLif`
-   `class TypeCheckerLfun extends TypeCheckerLif`
-   `class InterpreterLfun extends InterpreterLif`

\bigskip

-   Ergänzen von:
    -   Funktionsdeklaration `FunDecl`
    -   Return `ReturnStmt`
    -   Funktionsaufruf `CallExpr`

::: notes
Das Aufbauen des AST-Builder ist diesmal einfach und bleibt als Fingerübung. Auf die
Ergänzungen im Nameresolver, Typechecker und Interpreter gehen wir in der
Folgelektion [L-Fun: Benutzerdefinierte Funktionen](02-functions.md) näher ein. Die
für native Funktionen notwendigen Änderungen schauen wir uns in der Lektion [L-Fun:
Eingebaute Funktionen (builtins)](03-builtins.md) genauer an.
:::

# Wrap-up

TODO anpassen

-   **Expression**:
    -   `true` und `false` sind Literale vom Typ `bool`
    -   Vergleiche liefern boolesche Werte; die Typregeln legen zulässige Operanden
        fest

\smallskip

-   **Statements**:
    -   `if` und `times` sind Statements
    -   Fehlender `else`-Zweig: im AST als leeres `BlockStmt`
    -   `times` bindet pro Durchlauf neue `int`-Zählvariable in lokalem Environment

\smallskip

-   **AST-Builder, Nameresolver, Interpreter: ableiten und ergänzen**

\bigskip

-   **Ausblick**: Typechecker prüft Typregeln (Bedingungen, Vergleiche,
    Schleifenzähler)

::: readings
TODO anpassen

In [@Nystrom2021] kann man in Kapitel 9 "Control Flow" nachlesen. Auch die
Darstellungen in [@Siek2023python] in Kapitel 5 "Booleans and Conditionals" und
Kapitel 6 "Loops and Dataflow Analysis" sind sehr hilfreich.
:::

::: outcomes
TODO anpassen

-   k2: Ich kann erklären, wie boolesche Literale und Vergleichsausdrücke die
    konkrete und abstrakte Syntax von Lispy erweitern.
-   k2: Ich kann erläutern, warum `if` und `times` als Statements modelliert werden
    und wie ihre Zweige beziehungsweise Rümpfe im AST repräsentiert sind.
-   k2: Ich kann beschreiben, wie `times` mit einer lokalen Zählvariablen und einem
    eigenen Scope pro Durchlauf interpretiert wird.
-   k3: Ich kann Lispy-L-If-Ausdrücke und -Statements in passende AST-Knoten
    übersetzen.
-   k3: Ich kann die neuen Fälle eines AST-Builders, Nameresolvers oder Interpreters
    anhand der vorhandenen L-Var-Implementierung ergänzen.
-   k4: Ich kann eine gegebene Typregel für Vergleiche oder Bedingungen auf kurze
    Lispy-Ausdrücke anwenden und Typfehler begründen.
:::

::: challenges
TODO anpassen

**Von der Syntax zum AST**

Gegeben sei:

``` clojure
(if (== (+ 1 2) 3)
    (times 2 (i)
      i)
    (else
      42))
```

1.  Markieren Sie im Programm alle Expressions und Statements.
2.  Skizzieren Sie einen Parse-Tree-Ausschnitt für den Vergleichsausdruck und das
    `if`-Statement.
3.  Zeichnen Sie den zugehörigen AST-Ausschnitt. Welche Knoten entstehen für die
    Bedingung, die beiden Zweige und die Schleife?

**Optionaler Zweig, einheitlicher AST**

Betrachten Sie:

``` clojure
(if true
    1)
```

1.  Wie sieht der AST für das `if`-Statement aus, wenn der `else`-Zweig fehlt?
2.  Welche Vorteile hat es, den fehlenden Zweig als leeren `BlockStmt` darzustellen?
3.  Welche Alternative könnte die AST-API verwenden, und welche Sonderbehandlungen
    wären dann in späteren Compilerpässen nötig?

**Schleifenrumpf und Scope**

Gegeben sei:

``` clojure
(def x : int 7)

(times 3 (i)
  (+ i x))
```

1.  Skizzieren Sie die AST-Struktur des `times`-Statements.
2.  Zeichnen Sie den Scope-Baum und ordnen Sie `i` und `x` ihren jeweiligen
    Deklarationen zu.
3.  Erklären Sie, warum `x` im Schleifenrumpf sichtbar ist und weshalb die
    Zählvariable `i` nicht außerhalb des Schleifen-Scopes verfügbar sein sollte.
:::
