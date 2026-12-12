---
author: Carsten Gips (HSBI)
no_beamer: true
title: "Blatt 07: L-Fun und C-Fun (Funktionen)"
---

# A7.1: L-Fun: Ablauf von Funktionen und Scopes/Closures (\*)

Betrachten Sie das folgende Lispy-Programm:

``` clojure
(defn makeAdder ((x : int)) : ((int) -> int)
    (defn addN ((n : int)) : int
        (return (+ n x)))
    (return addN))

(def addFive : ((int) -> int) (makeAdder 5))
(def addTen  : ((int) -> int) (makeAdder 10))

(+ (addFive 3) (addTen 3))
```

Erklären Sie die Abläufe im Nameresolver, Typechecker und Interpreter.

# A7.2: L-Fun: Definition von Builtin-Funktionen (\**)

Im Skript wurde modelliert, wie native Funktionen definiert und in die Lispy-Pipeline
eingebunden werden können. Für die `print : int -> void`-Funktion wurde dies konkret
demonstriert.

Überlegen Sie sich eine weitere Funktion mit mehreren Parametern und einem nicht-`void`-Rückgabetyp
und geben Sie die Definition mittels `BuiltinFunDef` dafür an. Würde Ihre Builtin-Funktion direkt mit dem
im Skript gezeigten Tooling funktionieren?


# A7.3: C-Fun: Funktionen (\*\*)

Wir erweitern C-If aus dem letzten Übungsblatt zu **C-Fun**. Unterstützt wird die nachfolgend im Waschzettel festgelegte Mini-C++-Teilmenge.

::: tip
Nutzen Sie Ihre bestehende **ANTLR-Pipeline** aus C-If als Ausgangspunkt. Erweitern
Sie die ANTLR-Grammatik, leiten Sie den AST-Builder und die übrigen Komponenten zu
den entsprechenden C-Fun-Bausteinen ab und ergänzen Sie die neuen Fälle.
:::

::: important
## Waschzettel: In (Mini-) C++ sieht es so aus ...

| Zweck                          | L-If (Lispy)                                              | C-If (Mini-C++)                                   |
|:-------------------------------|:----------------------------------------------------------|:--------------------------------------------------|
| Funktionsdefinition                 | `(defn foo ((x:int)) : int  (return (+ x a))`                                         |                                    |
| Funktionsaufruf                            | `(foo 1)`                                                    |                                         |
| Rückgabewerte                     | `(return (+ x a))` | |
| Funktionen und Scopes         | `definition scope <- parameter scope <- function body scope`                                                          |                                                   |
| Hoisting | für Funktionen, pro Scope                                       |                       |
| Defaultparameter  | `(defn f ((x:int 42) (y:int)) : int  (return (+ y x)))`                         |              |
| Closures                      | `(times 5 (i) sform+)`                                    |          |
| Rekursive Funktionen                              |                                                           |                                                   |
| Native Funktionen              | n.a.                                                      |           |

In C++ können Sie in den Blöcken der Verzweigung oder Schleifen auch mehrere
Statements ausführen (wie in Lispy auch). Die `for`-Schleife muss nur in der
gezeigten Syntax unterstützt werden: `for (vardecl ; condition ; update) { stmt+ }`,
wobei bei der Deklaration der Laufvariablen eine Initialisierung notwendig ist. Die
Laufvariable ist nur im Inneren der Schleife sichtbar.
:::

## Schritt 1: C-If ausprobieren

Wir wollen die neuen Features zunächst direkt in C++ ausprobieren.

Schreiben Sie ein C++-Programm `lif.cpp` mit dem üblichen `main()`-Block und
untersuchen Sie aktiv die neuen Features von Mini-C++. Ergänzen Sie an geeigneten
Stellen `std::cout`-Ausgaben, sodass die Werte sichtbar werden.

Übersetzen Sie es mit g++/clang und prüfen Sie, ob jeweils das Ergebnis Ihren
Erwartungen entspricht.

## Schritt 2: C-If-Grammatiken und AST ergänzen

1.  Ergänzen Sie die **konkrete Grammatik** um passende Regeln für die neuen
    Sprachkonstrukte. Orientieren Sie dabei am Vorgehen im Skript.

    Legen Sie Regeln sowohl für `for`- als auch `while`-Schleifen an.

    **Priorität und Assoziativität**: Wie ist der Vorrang der Vergleichsoperatoren
    in C++ gegenüber den bereits vorhandenen arithmetischen Operatoren? Wie werden
    beispielsweise `1 < 2 == 11 > 22` und `1 + 2 < 11 * 22` korrekt geklammert?

2.  Leiten Sie aus der konkreten Grammatik die notwendigen Ergänzungen Ihrer
    **ANTLR-Grammatik** ab. Berücksichtigen Sie dabei die Vorrangregeln für die
    Vergleichsoperatoren.

3.  Ergänzen Sie die **abstrakte Grammatik** und leiten Sie daraus die neuen
    Knotentypen für den AST ab.

    Legen Sie dabei **keinen** eigenen Knoten für `for`-Schleifen an!

4.  Leiten Sie den **AST-Builder** für C-If vom C-Var-AST-Builder ab und ergänzen
    Sie die neuen Regeln. Testen Sie Ihren Code.

    Führen Sie in der `visitXYZ()`-Methode für die `for`-Regel ein *Desugaring*
    durch und stellen Sie eine geparste `for`-Schleife im AST als `while`-Schleife
    dar. Achten Sie dabei insbesondere auf den Gültigkeitsbereich der in `for`
    deklarierten Variable!

## Schritt 3: Nameresolver ableiten und ergänzen

Leiten Sie den Nameresolver für C-If von `NameResolverCvar` ab und ergänzen Sie die
neuen Regeln. Testen Sie Ihren Code.

## Schritt 4: Typechecker erstellen

Schreiben Sie einen Typechecker `TypeCheckerCif` und binden Sie diesen in Ihre
C-If-Pipeline ein. In C++ gilt wie in Lispy "**Truthiness**" im booleschen Kontext.
Orientieren Sie sich am Vorgehen im Skript. Testen Sie Ihren Code.

## Schritt 5: Interpreter ableiten und ergänzen

Leiten Sie den Interpreter für C-If von `InterpreterCvar` ab und ergänzen Sie die
neuen Regeln. Testen Sie Ihren Code.





# A7.4: Vertiefung: Funktionen (\*\*\*)

Wir haben im Skript gesehen, dass Funktionen *first class citizens* sind und wie normale Variablen benutzt werden können. Insbesondere können wir Funktionen aus einer Funktion zurückgeben oder an Variablen binden. Nicht demonstriert wurde, wie man Funktionen
als Parameter von Funktionen übergeben kann.

Schreiben Sie ein kurzes Lispy-Programm in der Sprachstufe L-Fun, welches eine Funktion
als Parameter in eine andere Funktion übergibt. Erklären Sie die Syntax und Bedeutung
und den Ablauf in der Lispy-Pipeline für dieses Programm.

<!--
``` clojure
(defn foo ((x:int 42)) : int  (return (* 2 x)))
(defn bar ((x:((int) -> int)) (y:int)) : int  (return (x y)))

(bar foo 2)
```
-->
