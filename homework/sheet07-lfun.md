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

Welchen Wert hat der letzte Ausdruck, und welche Umgebung wird jeweils von `addN`
eingefangen?

Erklären Sie die Abläufe im Nameresolver, Typechecker und Interpreter anhand der
Implementierungsskizze im Skript. Unterscheiden Sie ausdrücklich zwischen den
einmalig aufgebauten Symboltabellen (Resolver-Scopes) und den bei jedem
Funktionsaufruf neu erzeugten Interpreter-Environments.

# A7.2: L-Fun: Definition von Builtin-Funktionen (\*\*)

Im Skript wurde `print : int -> void` als native Funktion in die Lispy-Pipeline
eingebunden.

Entwerfen Sie eine Funktion mit **mindestens zwei Parametern** und einem
**nicht-`void`-Rückgabetyp**. Geben Sie ihre Definition mittels `BuiltinFunDef` an.

Funktioniert Ihr Builtin unmittelbar mit dem im Skript gezeigten Tooling?
Unterscheiden Sie dabei zwischen der **Typprüfung des Aufrufs** und der
**Java-Implementierung**, die die ausgewerteten `Value`-Objekte verarbeitet. Welche
Annahmen muss diese Implementierung über Anzahl und Typen der Argumente machen?

# A7.3: C-Fun: Funktionen in Mini-C++ (\*\*)

Wir erweitern C-If aus dem letzten Übungsblatt zu **C-Fun**. Ausgangspunkt ist Ihre
bestehende ANTLR-Pipeline aus C-If.

::: important
## Waschzettel: In (Mini-) C++ sieht es so aus ...

| Zweck                       | L-Fun (Lispy)                                                | C-Fun (Mini-C++)                                         |
|:----------------------------|:-------------------------------------------------------------|:---------------------------------------------------------|
| Funktionsdefinition         | `(defn foo ((x:int)) : int  ...)`                            | `int foo(int x) { ... }`                                 |
| Rückgabe mit Wert           | `(return (+ x 1))`                                           | `return x+1;`                                            |
| Aufruf als Ausdruck         | `(foo 1)`                                                    | `foo(1)`                                                 |
| Aufruf als Statement        | `(foo 1)`                                                    | `foo(1);`                                                |
| Aufruf über Ausdruck        | `((makeAdder 5) 3)`                                          | n.a.                                                     |
| Funktion ohne Rückgabewert  | `: void`                                                     | `void`                                                   |
| Funktionen und Scopes       | `definition scope <- parameter scope <- function body scope` | `global scope <- parameter scope <- function body scope` |
| Defaultparameter            | `(defn f ((x:int 42) (y:int)) : int  ...)`                   | n.a.                                                     |
| Hoisting                    | für Funktionen, pro Scope                                    | **für Funktionen, globaler Scope**                       |
| Funktionswerte und Closures | `(def a : ((int) -> int) foo)  (a 3)`                        | n.a.                                                     |
| Rekursive Funktionen        | `(defn bar (()) : void  (bar))`                              | `void bar() { bar(); }`                                  |
| Native Funktion (Ausgabe)   | `(print 42)`                                                 | `print_int(42);`                                         |

Für C-Fun gelten in Anlehnung an echtes C++ folgende Festlegungen; Abweichungen von
C++ sind unten erläutert:

-   **Funktionsdefinitionen** stehen ausschließlich auf **oberster Programmebene**.
-   Funktionen haben null oder mehr Parameter der bereits unterstützten Typen.
-   **Aufrufe** erfolgen ausschließlich über einen **Funktionsnamen**.
-   C-Fun unterstützt **weder Defaultargumente noch Closures oder Lambdas**.
-   C-Fun kennt **keine Funktionswerte** - Aufrufe können nicht über eine Variable
    mit Funktionswert und nicht über einen beliebigen Callee-Ausdruck erfolgen.
-   **Funktionsdefinitionen** werden auf **oberster Ebene gehoistet**. Deshalb sind
    gegenseitige Aufrufe ohne Vorwärtsdeklaration in C-Fun zulässig.
-   `return` mit Ausdruck ist in Funktionen mit Rückgabewert zulässig. Eine
    `void`-Funktion endet am Ende ihres Körpers.
-   `print_int : int -> void` steht als native Funktion zur Ausgabe von Integern auf
    der Konsole zur Verfügung.

**Abgrenzung zu echtem C++**:

C++ unterstützt Defaultargumente. Beim Aufruf können nur Argumente **am Ende der
Argumentliste** weggelassen werden, sofern für diese Defaults verfügbar sind.
C-Fun/Mini-C++ verzichtet zur Vereinfachung darauf.

In C++ werden Closures über spezielle Sprachmittel wie Lambdas oder Funktionsobjekte
realisiert. Zur Vereinfachung lassen wir dieses Feature in C-Fun/Mini-C++ weg.

Eine `void`-Funktion endet durch Erreichen des Körperendes; `return;` (ohne
Ausdruck) wird in C-Fun nicht unterstützt.

**Wichtig**: **In echtem C++ gibt es *kein* Hoisting!** C++ unterscheidet zwischen
Deklaration und Definition. Eine Funktion muss vor ihrer Verwendung mindestens
deklariert sein; ihre Definition darf später folgen. Dafür kann man eine
"Vorwärtsdeklaration" (*forward declaration*) verwenden. Beispiel mit der
Vorwärtsdeklarierung der Funktion `bar()`, die vor ihrer Definition durch `foo()`
aufgerufen wird:

``` cpp
int bar(int);               // forward declaration for bar()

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

Damit unsere Mini-C++-Toolchain nicht zu komplex wird, werden wir **abweichend** vom
echten C++ **Hoisting für Funktionen im globalen Scope** benutzen. Damit entfällt in
Mini-C++ der Bedarf für Vorwärtsdeklarationen - gleichzeitig ist nicht mehr jedes
Programm in Mini-C++ kompatibel mit dem echten C++.

Unser Mini-C++ bekommt eine native Funktion `print_int : int -> void` analog zum
Beispiel im Skript.
:::

## Schritt 1: C-Fun ausprobieren

Wir wollen die neuen Features zunächst direkt in C++ ausprobieren.

Schreiben Sie ein C++-Programm `cfun.cpp` mit dem üblichen `main()`-Block und
untersuchen Sie aktiv die neuen Features von Mini-C++. Ergänzen Sie an geeigneten
Stellen `std::cout`-Ausgaben, sodass die Werte sichtbar werden.

Übersetzen Sie es mit g++/clang und prüfen Sie, ob jeweils das Ergebnis Ihren
Erwartungen entspricht.

## Schritt 2: C-Fun-Grammatiken und AST ergänzen

1.  Ergänzen Sie die **konkrete Grammatik** um passende Regeln für die neuen
    Sprachkonstrukte. Orientieren Sie sich dabei am Vorgehen im Skript.

2.  Leiten Sie aus der konkreten Grammatik die notwendigen Ergänzungen Ihrer
    **ANTLR-Grammatik** ab.

3.  Ergänzen Sie die **abstrakte Grammatik** und leiten Sie daraus die neuen
    Knotentypen für den AST ab.

4.  Leiten Sie den **AST-Builder** für C-Fun vom C-If-AST-Builder ab und ergänzen
    Sie die neuen Regeln. Testen Sie Ihren Code.

## Schritt 3: Nameresolver ableiten und ergänzen

Leiten Sie den Nameresolver für C-Fun von `NameResolverCif` ab und ergänzen Sie die
neuen Regeln. Testen Sie Ihren Code.

## Schritt 4: Typechecker ableiten und ergänzen

Leiten Sie den Typechecker für C-Fun von `TypeCheckerCif` ab und ergänzen Sie die
neuen Regeln. Testen Sie Ihren Code.

## Schritt 5: Interpreter ableiten und ergänzen

Leiten Sie den Interpreter für C-Fun von `InterpreterCif` ab und ergänzen Sie die
neuen Regeln. Testen Sie Ihren Code.

# A7.4: Vertiefung: Funktionen als Argumente (\*\*\*)

In L-Fun sind Funktionen Werte. Im Skript wurde gezeigt, wie man Funktionen an
Variablen bindet und aus einer Funktion zurückgibt. Untersuchen Sie nun, wie eine
Funktion **als Argument** an eine andere Funktion übergeben wird.

1.  Schreiben Sie ein kurzes L-Fun-Programm mit einer Funktion `applyTwice()`, die
    eine Funktion vom Typ `((int) -> int)` und einen Integer entgegennimmt. Sie soll
    die übergebene Funktion zweimal hintereinander anwenden und das Ergebnis
    zurückgeben.
2.  Übergeben Sie `applyTwice()` einmal eine benannte Funktion und einmal eine
    Closure. Geben Sie für beide Aufrufe das erwartete Ergebnis an.
3.  Skizzieren Sie für diese Aufrufe den relevanten AST, die Typprüfung des
    Funktionsparameters und die Environment-Kette beim Ausführen.
4.  Erläutern Sie, warum der Typechecker in unserer Lispy-Implementierung beim
    Aufruf über den Parameter keine Defaultparameter der übergebenen Funktion nutzen
    kann.

<!--
``` clojure
(defn foo ((x:int 42)) : int  (return (* 2 x)))
(defn bar ((x:((int) -> int)) (y:int)) : int  (return (x y)))

(bar foo 2)
```
-->
