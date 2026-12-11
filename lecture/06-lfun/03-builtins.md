---
author: Carsten Gips (HSBI)
title: "L-Fun: Eingebaute Funktionen (builtins)"
---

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

# Eingebaute Funktionen

TODO anpassen: Beispiel zu `print`: `(print 42)`, Signatur `print : int -> void`

PROBLEM: Die Definition einer eingebauten Funktion steht **nicht im Quelltext** (und damit nicht im
AST). Der Aufruf erscheint als `CallExpr(VarExpr("print"), ...)` im AST.

Trotzdem muss sie

-   bei der statischen Analyse einen Namen und eine Signatur haben: Call -> Auflösen des Namens, Prüfen der Typen
-   zur Laufzeit eine ausführbare Implementierung besitzen: Call -> Binden der Parameter, Ausführen des Körpers


# Zwei Zeitpunkte, zwei Repräsentationen

-   Statische Analyse: künstlicher AST-Knoten `print : Int -> Void`
-   Laufzeit: ein nativer Funktionswert, der einen Integer ausgibt

Die Prelude stellt beide Repräsentationen bereit.

| Phase | Benötigte Information | Repräsentation |
|------------------------------|------------------------|-------------------------------|
| Namensauflösung und Typprüfung | Name und Signatur | Eintrag im globalen Scope |
| Ausführung | Name und Implementierung | Eintrag im globalen Environment |

Die Prelude wird vor der Analyse beziehungsweise vor der Ausführung in die
jeweiligen Strukturen (globaler Scope, globales Environment) eingetragen. Die
Einträge stammen aus derselben Definition, damit Signatur und Implementierung nicht
auseinanderlaufen.

# Einbindung in die Pipeline: Funktionsdeklaration und Funktionsaufruf

Funktionsdeklaration `FunDecl` und Funktionsaufruf `CallExpr`

-   Vor der Namensauflösung wird die Signatur im globalen Scope eingetragen.
-   Vor der Ausführung wird der native Funktionswert im globalen Environment
    eingetragen.
-   Ein Aufruf wird anschließend wie ein normaler Funktionsaufruf geprüft.
-   Zur Laufzeit unterscheidet der Interpreter zwischen benutzerdefinierten und
    nativen Funktionswerten.

Semantische Analyse:

-   `FunDecl`: Name plus AST-Knoten wird im Scope gebunden; Namen und Typen werden
    geprüft: Die Signatur wird geprüft, die Parameter werden für den Funktionskörper
    gebunden und der Funktionskörper wird analysiert.
-   `CallExpr`: Der Resolver löst den Namen auf: `FunDecl`-AST-Knoten gefunden. Der
    Typechecker prüft den Typ des Aufrufausdrucks sowie Anzahl und Typen der
    Argumente.

Runtime:

-   `FunDecl`: Eine Funktionsdeklaration erzeugt einen Funktionswert im Environment
    -\> Name plus `FunVal` wird im Environment definiert
-   `CallExpr`: Ein Aufruf wertet die aufrufbare Funktion und die Argumente aus und
    führt die passende Implementierung aus -\> Name wird im Environment gesucht,
    `FunVal` gefunden, Argumente werden evaluiert, Parameter werden als Namen plus
    Wert im Kind-Environment definiert, Statements im Funktionskörper werden
    ausgeführt

# Problem: Wir haben für Builtin-Funktionen keinen `FunDecl`-Knoten im AST!

-   Sema:
    -   Wir haben keinen `FunDecl`-Knoten im AST! =\> künstlichen AST-Knoten
        `FunDecl` erzeugen und im globalen Scope vorbelegen
    -   `CallExpr` funktioniert dann normal ohne extra Anpassungen (Nameresolver,
        Typechecker)
-   Runtime:
    -   Wir haben keinen `FunDecl`-Knoten im AST! Wir haben auch keine Liste mit
        Statements im Body und kein Closure-Environment wie in `FunVal`! =\>
        künstliches Value `NativeFunVal` mit Lambda-Ausdruck (für die eingebaute
        Funktion) erzeugen und im globalen Environment vorbelegen
    -   `CallExpr` funktioniert dann fast normal mit minimalen Anpassungen
        (Interpreter)

Lösung:

-   Repräsentation der relevanten Eigenschaften für Builtins über `BuiltinFunDef`
-   Die Prelude macht print für die statische Analyse bekannt (künstliches
    `FunDecl`)
-   Die Prelude stellt zur Laufzeit einen passenden aufrufbaren Wert bereit
    (`NativeFunVal`)

Die beiden Einträge sind also **Projektionen derselben eingebauten
Funktionsdefinition** auf zwei Phasen.

# Repräsentation im Interpreter

``` java
public interface Callable extends Value {}

public record FunVal(List<VarDecl> params, BlockStmt body, Env closureEnv) implements Callable {}

public interface NativeFunVal extends Callable {
  Value apply(List<Value> args);
}
```

# Repräsentation eingebauter Funktionen: `BuiltinFunDef`

``` java
public record BuiltinFunDef(String name, Type type, List<Type> params, NativeFunVal impl) {

  public FunDecl toFuncDecl() {
    List<VarDecl> p = params.stream().map(t -> new VarDecl("", t)).toList();
    BlockStmt b = new BlockStmt(List.of());
    return new FunDecl(name, type, p, b);
  }

  public Callable toCallable() {
    return impl();
  }
}
```

# Vordefinieren der builtin Funktion in Scope/Environment: `Prelude`

``` java
public record Prelude(List<BuiltinFunDef> functions) {

  public SemaInfo bind(SemaInfo sema) {
    for (BuiltinFunDef function : functions) {
      FunDecl decl = function.toFuncDecl();
      Callable value = function.toCallable();

      sema.globalScope.bind(function.name(), decl);
      sema.globalEnv.define(function.name(), value);
    }

    return sema;
  }
}
```

# Beispiel für `print`

``` java
public class Builtins {

    public static BuiltinFunDef PRINT =
        new BuiltinFunDef(
            "print",
            BuiltinType.VOID,
            List.of(BuiltinType.INT),
            args -> {
                int x = asInt(args.getFirst());
                IO.println(x);
                return UNIT;
            });
}

Prelude prelude = Prelude.of(Builtins.PRINT);
SemaInfo sema = new SemaInfo().preload(prelude);
```

# Interpreter: Unterscheiden zwischen benutzerdefiniert und builtin Funktion

``` java
      case CallExpr(var callee, var args) -> {
        var fn = eval(callee);

        // call-by-value semantics
        List<Value> as = args.stream().map(this::eval).map(this::copyValue).toList();

        yield switch (fn) {
          case FunVal f -> apply(f, as);
          case NativeFunVal nf -> nf.apply(as);
          default -> throw error("(internal error) expected function, found " + fn);
        };
      }
```

::: tip
## Designentscheidung

TODO: Hinweis: Im [@Nystrom2021] wird das leicht anders gemacht: Dort wird ein
gemeinsames Interface definiert, und der Interpreter macht selbst keine aktive
Fallunterscheidung. Diese passiert in den implementierenden Klassen für das
`FunVal`. Allerdings müssen diese dann auch die Environments aufbauen und die
Parameter binden - d.h. hier muss der Interpreter als Argument mitgegeben werden und
Kernfunktionalität des Interpreters (Felder: aktuelles Environment `env`, Methoden
`exec()`, `eval()`, ...) müssen von außen sichtbar sein. Das ist aus SWE-Sicht
irgendwie nicht so toll. Deshalb hier der Weg andersherum: Der Interpreter
unterscheidet, ob benutzerdefinierte Funktion oder Builtin.

Benutzerdefinierte Funktionen werden vom Interpreter ausgeführt. Native Funktionen
führen ihre Implementierung selbst aus.

So muss der Interpreter nicht als Argument an jede native Funktion weitergereicht
werden. Dafür unterscheidet der Interpreter beim Aufruf explizit die beiden
Funktionsarten.
:::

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

