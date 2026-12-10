---
author: Carsten Gips (HSBI)
title: "L-Fun: Benutzerdefinierte Funktionen"
---

TBD

<!--
::: tldr
TODO anpassen

Der Typechecker ist ein zentraler Bestandteil der semantischen Analyse und prüft die
Typkorrektheit eines Programms **vor der Ausführung**. Während die Syntaxanalyse
(Lexer/Parser) sicherstellt, dass ein Programm syntaktisch korrekt ist, überprüft
der Typechecker, ob es auch semantisch sinnvoll ist - etwa ob Variablen vor ihrer
Nutzung deklariert sind, ob Operationen auf den richtigen Typen angewendet werden
oder ob Bedingungen gültige Typen haben.

Dazu nutzt der Typechecker **Symboltabellen**, die vom Nameresolver vorbereitet
wurden, um Bezeichner an ihre Deklarationen zu binden. Diese Tabellen sind
hierarchisch organisiert, um verschachtelte Scopes (z.B. Blöcke oder Funktionen)
abzubilden. Der Typechecker traversiert den AST und prüft jeden Ausdruck und jedes
Statement auf Typkonsistenz, indem er Regeln wie "Addition erwartet zwei Integer"
oder "Vergleiche erwarten Integer" anwendet.

Ein zentrales Konzept ist die algorithmische Umsetzung von Typurteilen (z.B.
$\Gamma \vdash e : \tau$), die der Typechecker in Java als Funktion `check(Expr)`
implementiert. Dabei wird für jeden Ausdruck der Typ berechnet und im Sidetable
(`sema.types`) gespeichert, um ihn später im Interpreter zu nutzen. Besonders
wichtig ist die Entscheidung für "Truthiness" bei Bedingungen: Statt strikt `bool`
zu verlangen, akzeptiert der Typechecker jeden Typ und überlässt die Interpretation
dem Interpreter - ähnlich wie in C, wo `0` als `false` und alle anderen Werte als
`true` gelten.

Der Typechecker arbeitet als zusätzlicher AST-Pass zwischen Nameresolver und
Interpreter und stellt sicher, dass nur typkorrekte Programme weiterverarbeitet
werden. Er prüft nicht nur Ausdrücke (z.B. Literale, Variablen, arithmetische
Operationen), sondern auch Statements wie `if` oder `VarDecl`. Für letztere wird
etwa geprüft, ob der Initialisierungsausdruck zum deklarierten Typ passt. Fehler
werden sofort gemeldet, sodass der Interpreter keine Laufzeitfehler mehr verarbeiten
muss.
:::

# Funktionen: Von der Eingabe zum AST

TODO anpassen nur Erinnerung an Syntax und AST - wie passen beide zusammen?

# Interpretation einer Funktionsdeklaration

TODO anpassen Neues Value für die Runtime: `FunVal` Neuer Typ für `void`, Wert für
diesen Typ `UnitVal`

``` java
public interface Callable extends Value {}
public record FunVal(List<VarDecl> params, BlockStmt body, Env closureEnv) implements Callable {}

public enum UnitVal implements Value { UNIT }
```

# Interpretation eines Funktionsaufrufs

TODO anpassen eval(), exec(), apply() Environments, Argumente auswerten, binden,
Funktionskörper exec()'en Call-by-Value-Semantik Bei Seiteneffekten ist die
Reihenfolge beobachtbar!

# Umgang mit Rückgabewerten

TODO anpassen

# Spiegeln im Nameresolver

TODO anpassen Berechnete Tiefe für Namen muss passen! Auch wenn wir hier nur 1x
drübergehen, aber der Aufbau der Environments (hier Scopes) muss
identisch/spiegelbildlich zum Interpreter sein.

# Nameresolver: Forwärtsdeklarationen

TODO: Situation in C++ (Forwärtsdeklaration); Lösung: zweiter Pass über AST;
Umsetzung: anderthalb Passes (resolveLazyDecl)

# Nameresolver: Umgang mit Return

TODO: `return` darf nur innerhalb von Funktionen (und später in L-Class in Methoden)
auftreten. Syntaktische Prüfung schwierig, deshalb hier. Stack mit Funktionen ...

# Typechecker: Details zum Funktionsaufruf, Defaultparameter

TODO: Funktionsname ist eine Expr, die zu einer VarExpr auflösen muss. Der im
Nameresolver aufgelöste Decl-Knoten im AST muss ein FunDecl sein! Argumente und
Parameter typechecken, Umgang mit Defaultparametern

# Wrap-Up

TODO anpassen

-   **Semantische Analyse**: Prüft **Typkonsistenz**, Scopes und Namensauflösung vor
    der Ausführung
    -   Typechecker als AST-Pass zwischen Nameresolver und Interpreter

\smallskip

-   **Typurteile** $\Gamma \vdash e : \tau$: [Algorithmisch umgesetzt in]{.notes}
    `check(Expr)` [- berechnet Typ oder wirft Fehler]{.notes}
-   **Truthiness**: Bedingungen müssen nicht `bool` sein; Interpretation zur
    Laufzeit

\smallskip

-   **Typregeln** für L-If:
    -   Arithmetik: Nur `int` erlaubt, Ergebnis `int`
    -   Vergleiche: Operanden `int`, Ergebnis `bool`
    -   Gleichheit: Operanden müssen gleichen Typ haben, Ergebnis `bool`
    -   `if`: Bedingung typisierbar (Truthiness), Zweige werden geprüft

::: readings
TODO anpassen

Zum Thema Typechecking in L-If kann man in [@Siek2023python] in Kapitel 5.2 "Type
Checking L-If Programs" nachlesen. Dabei behandelt @Siek2023python die Verbindung
zwischen Nameresolver und Typechecker technisch anders als wir, aber das
Grundprinzip der statischen Typprüfung ist ähnlich wie hier gezeigt.

Zur Vertiefung sei [@Parr2010] Kapitel 8 "Enforcing Static Typing Rules" empfohlen.
Hier wird gezeigt, wie man die Regeln für die Typprüfungen in Tabellen ablegt und
auch Coercion mit berücksichtigt.

Zum Thema Typen kann [@Pierce2002] empfohlen werden.
:::

::: outcomes
TODO anpassen

-   k2: Ich kann den Unterschied zwischen **Syntaxanalyse** und **semantischer
    Analyse** erklären und typische Aufgaben der semantischen Analyse (z.B.
    Typprüfung, Namensauflösung) benennen.
-   k2: Ich kann Typurteile ($\Gamma \vdash e : \tau$) erklären und in eigene Worte
    fassen, was sie über ein Programm aussagen.
-   k3: Ich kann für einen gegebenen Ausdruck in L-If den **erwarteten Typ**
    ableiten und prüfen, ob der Ausdruck typkorrekt ist (z.B. `(+ true 1)` als
    Fehler identifizieren).
-   k3: Ich kann einen einfachen **Typechecker für Ausdrücke** in Java
    implementieren, der Typregeln anwendet (z.B. `check(AddExpr)` prüft, ob beide
    Operanden `int` sind).
-   k3: Ich kann erklären, was **Truthiness** bedeutet, und an Beispielen
    demonstrieren, wie Bedingungen in L-If interpretiert werden (z.B. `(if 0 ...)`).
-   k4: Ich kann für ein gegebenes L-If-Programm `Fehler in der Typprüfung` finden
    (z.B. falsche Typen in Vergleichen oder arithmetischen Operationen) und
    korrigieren.
:::

::: challenges
TODO anpassen

**Typprüfung für fehlende Expressions und Statements**

Wir haben im Skript die Typprüfung nur für ausgewählte Expressions und Statements
gesehen.

Skizzieren Sie die fehlenden Prüfungen für `SubExpr`, `MulExpr`, `DivExpr`,
`BoolLiteral`, `LessThanExpr`, `GreaterThanExpr`, `EqualsExpr`, `NotEqualsExpr`
(alles `Expr`) sowie `VarDecl`, `AssignStmt` (nur Mini-C++), `TimesStmt`,
`WhileStmt` (nur Mini-C++) (alles `Stmt`).

**Truthiness in Bedingungen**

Diskutieren Sie in Kleingruppen, wie Bedingungen in L-If interpretiert werden
sollen. Soll der Typechecker strikt `bool` verlangen oder "Truthiness" wie in C
zulassen?

Fragen zur Diskussion:

-   Welche Vor- und Nachteile hat die strikt boolesche Bedingung?
-   Wie würde sich die Implementierung des Interpreters ändern, wenn der Typechecker
    nur `bool` zulassen würde?
-   Geben Sie Beispiele für Sprachen, die Truthiness nutzen (z.B. Python,
    JavaScript) und solche, die strikt boolesche Bedingungen verlangen (z.B. Java).

Ziel: Reflexion über Sprachdesign-Entscheidungen und deren Auswirkungen auf
Implementierung und User.
:::
-->
