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

# Im Interpreter eingebaute Funktionen

::: notes
Wir haben bereits eine im Interpreter eingebaute Funktion gesehen:
:::

```clojure
(print 42)
```

::: notes
Diese Funktion kann man in Lispy einfach so aufrufen, ohne sie vorher definieren
zu müssen.
:::

\bigksip

Signatur:  `print : int -> void`

\bigskip
\bigskip
\pause

**PROBLEM**:

- Die **Definition** einer eingebauten Funktion steht **nicht im Quelltext** (und damit **nicht** im  AST).
- Der Aufruf erscheint als `CallExpr(VarExpr("print"), ...)` im AST.

::: notes
Trotzdem muss sie

-   bei der **statischen Analyse** einen **Namen** und eine **Signatur** haben

    Wir sehen die Aufrufe als `CallExpr(VarExpr("print"), ...)` im AST. Der Nameresolver muss den Funktionsnamen auflösen (ist er sichtbar?), der Typechecker muss den Funktionstyp prüfen (passen die Parameter, passt der Rückgabetyp im Aufrufkontext?)

-   zur **Laufzeit** eine **ausführbare Implementierung** besitzen

    Wir sehen die Aufrufe als `CallExpr(VarExpr("print"), ...)` im AST. Der Interpreter muss den Funktionsnamen auflösen zu einer ausführbaren Funktion, die Parameter binden und den Funktionskörper evaluieren.
:::


# Modellierung von Builtins

::: notes
Für eingebaute Funktionen (auch "native Funktionen" oder "builtin Funktionen" oder kurz "Builtins" genannt) brauchen wir:
:::

- Name
- Liste mit Parametertypen
- Rückgabetyp
- Implementierung in Hostsprache (Lambda, Methodenreferenz, ...)

\bigskip

```java
public record BuiltinFunDef(String name,
                            Type returnType,
                            List<Type> params,
                            NativeFunVal impl) {}
```

\smallskip

```java
public interface NativeFunVal extends Callable {
    Value apply(List<Value> args);
}
```

::: notes
::: tip
## Exkurs für Interessierte

### Funktionales Interface

Das `NativeFunVal` ist ein **funktionales Interface**. Wir können also beispielsweise einen passenden Lambda-Ausdruck oder eine geeignete Methodenreferenz einsetzen an den Stellen, wo wir ein `NativeFunVal` erwarten.

Beispiel:

```java
// Definition des Lambda-Ausdrucks
NativeFunVal foo = (List<Value> argsList) -> {
                        argsList.forEach(IO::println);
                        return UNIT; // Rückgabewert, da apply() Value zurückgeben muss
                    };

// Erstellen einer Liste von Value-Objekten
List<Value> v = List.of(new IntVal(1), new IntVal(2), new IntVal(3));

// Aufruf der apply-Methode
Value result = foo.apply(v);
IO.println("Result: " + result);
```

### Eigenes Interface oder JDK-Interface?

Das `NativeFunVal` braucht eigentlich nicht unbedingt ein eigenes Interface. Wir könnten auch einfach
das bereits in Java vorhandene `Function<T, R>: R apply(T t)` einsetzen.

Durch unser selbst definiertes Interface können wir diesen Typ zu einem `Callable`, also einem `Value`, machen und die Integration in den Interpreter wird lesbarer.

Letztlich ist das eine Designentscheidung, die hier zugunsten des selbstdefinierten Typs gefallen ist.
:::
:::

# Beispiel: Implementierung der 'print()'-Funktion

::: notes
Damit kann man die obige `print()`-Funktion so darstellen:
:::

```java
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
```

# Semantische Analyse: Wir brauchen einen künstlichen AST-Knoten

::: notes
Für die Builtins finden wir nur die Funktionsaufrufe im AST.

Der Nameresolver muss für die `CallExpr` prüfen, ob der Callee (hier unsere eingebaute Funktion) in diesem Scope sichtbar ist.

Der Typechecker muss für die `CallExpr` prüfen:

- hat der Callee einen Funktionstyp
- haben die Argumentausdrücke die passenden Typen
- passt der deklarierte Rückgabetyp zum Aufrufkontext - welcher Typ wird an der Aufrufstelle erwartet

Sowohl Nameresolver als auch Typechecker führen diese Prüfungen bei den nutzerdefinierten Funktionen anhand der Funktionsdefinition, also anhand des in den Scopes gebundenen `FunDecl`-AST-Knotens durch.

**Lösung**: Wir müssen für unsere Builtins eigentlich nur einen künstlichen AST-Knoten erzeugen und diesen im globalen Scope registieren.
:::

```java
// in BuiltinFunDef:
public FunDecl toFuncDecl() {
    List<VarDecl> p = params.stream().map(t -> new VarDecl("", t)).toList();
    BlockStmt b = new BlockStmt(List.of());
    return new FunDecl(name, type, p, b);
}
```

::: notes
Für die Prüfungen in Nameresolver und Typechecker brauchen wir den Namen der Funktion, den Rückgabetyp und die
Liste der Parameter als `List<VarDecl>`.

Den Namen können wir direkt aus unserer Definition übernehmen. Den Rückgabetyp ebenso.

Für die Liste der Parameter
erzeugen wir Dummy-Parameter ohne Namen und ohne Initialisierungsausdruck, aber mit dem in der Builtin-Definition vermerkten
Typen. Der Typechecker interessiert sich nicht für die Parameternamen, deshalb reicht das so.

Eine normale `FunDecl` hat dann noch die Liste der Statements im Funktionskörper, verpackt als `BlockStmt` im AST. Unsere eingebaute
Funktion hat *keine* Statements, sondern nur die Implementierung in der Hostsprache. Entsprechend erzeugen wir einfach ein `BlockStmt`
mit einer leeren Liste. Weder der Nameresolver noch der Typechecker interessiert sich dafür, deshalb reicht das so.
:::

\bigskip

::: notes
Dann brauchen wir nur noch eine Möglichkeit, diesen Dummy-`FunDecl`-Knoten in den globalen Scope zu binden. Die builtin-Funktion soll
ja überall sichtbar sein, also kommt nur der globale Scope in Betracht.

An dieser Stelle
kommt uns unser Sidetable zu Nutzen, der u.a. den globalen Scope festhält. Hier können wir unsere Builtin-Funktion registrieren,
**bevor** wir das `SemaInfo`-Objekt an den Nameresolver und Typechecker weiterreichen:
:::

```java
public SemaInfo bind(SemaInfo sema, BuiltinFunDef builtin) {
    FunDecl decl = builtin.toFuncDecl();
    sema.globalScope.bind(builtin.name(), decl);
}
```

::: notes
Das ist nur eine Skizze. Wir werden weiter unten das Binden im `SemaInfo` verallgemeinern.
:::


# Laufzeit: Wir brauchen ein künstliches Callable

::: notes
Für die Builtins finden wir nur die Funktionsaufrufe im AST.

Der Interpreter muss für eine `CallExpr` ausführen:

- Callee aus dem richtigen Environment holen -> damit haben wir ein `Callable` (bisher entweder `FunVal` oder gerade neu `NativeFunVal`)
- Argumentausdrücke im Aufrufkontext auswerten -> Liste der Argumentwerte
- Bei benutzerdefinierten Funktionen:
  - Parameter-Scope als Kind des Closure-Scopes anlegen
  - Parameter binden
  - Funktionskörper-Scope als Kind des Parameter-Scopes anlegen
  - Statements im Funktionskörper im Funktionskörper-Scope ausführen
  - Aufrufer-Scope wieder einsetzen und ggf. ein `return` ausführen

Unser Builtin hat aber keine richtigen Parameter, wir hatten nur die Typen (keine Parameternamen). Außerdem haben wir gar keine Statements, sondern eine in der Hostsprache geschriebene ausführbare Funktion über `NativeFunVal`!

**Idee**: Wir erzeugen ein künstliches `Callable`, welches aber einen anderen Typ hat als die normalen Funktionen: `NativeFunVal` statt `FunVal`. Und wir ändern unseren Aufrufmodus ein wenig, abhängig vom konkreten Typ des `Callable`.
:::


```java
// in BuiltinFunDef:
public Callable toCallable() {
    return impl();
}
```

::: notes
Zur Erinnerung: In `BuiltinFunDef` liegt im Feld `impl` bereits eine ausführbare Funktion mit der Signatur `Value apply(List<Value>)`:

```java
public record BuiltinFunDef(String name, Type returnType, List<Type> params, NativeFunVal impl) {}
public interface NativeFunVal extends Callable { Value apply(List<Value> args); }
```

Die Arbeit ist hier also einfach - wir müssen einfach nur das Feld `impl` zurückgeben.
:::

\bigskip

::: notes
Dann brauchen wir nur noch eine Möglichkeit, diesen `NativeFunVal`-Wert im globalen Environment zu definieren. Da wir den künstlichen `FunDecl`-Knoten im globalen Scope eingebunden hatten, hat der Nameresolver für alle Aufrufe die Tiefe hoch zum globalen Scope berechnet. Das muss jetzt in unseren Environments entsprechen passen - deshalb definieren wir den `NativeFunVal`-Wert direkt im globalen Environment. Auch hier können wir das Feld im Sidetable nutzen, **bevor** wir das `SemaInfo`-Objekt an den Interpreter weiterreichen:
:::

```java
public SemaInfo define(SemaInfo sema, BuiltinFunDef builtin) {
    Callable value = builtin.toCallable();
    sema.globalEnv.define(builtin.name(), value);
}
```

::: notes
Das ist nur eine Skizze. Wir werden weiter unten das Definieren im `SemaInfo` verallgemeinern.
:::


# Interpreter: Anpassen des Funktionsaufrufs

::: notes
Wir haben jetzt zwei verschiedene `Callable`: `FunVal` und `NativeFunVal`, d.h. der Callee kann aktuell zu einem der beiden Typen auflösen. Für `FunVal` haben wir bereits eine Behandlung in `apply()` definiert, für `NativeFunVal` müssen wir das noch ergänzen:
:::

```java
// InterpreterLfun, in Value eval(Expr expr):
    case CallExpr(Expr callee, List<Expr> args) -> {
        Value fn = eval(callee);

        List<Value> as = args.stream().map(this::eval).toList();

        yield switch (fn) {
            case FunVal f -> apply(f, as);
            case NativeFunVal nf -> nf.apply(as); // NEU
            default -> throw new RuntimeException("function expected");
        };
    }
```

\bigskip

::: notes
Den Fall `case NativeFunVal nf -> nf.apply(as);` hatten wir bereits in [L-Fun: Benutzerdefinierte Funktionen](02-functions.md) gesehen, aber erstmal ignoriert. Jetzt nutzen wir diesen Zweig.

Das `NativeFunVal nf` hat ja die Signatur `Value apply(List<Value>)`. Wir rufen hier also einfach nur die in `nf` gespeicherte
Implementierung über `apply()` auf und übergeben die Liste der bereits ausgewerteten Argumente.

Da die Implementierung in der Hostsprache erfolgt (Lambda-Ausdruck, Methodenreferenz, ...) und direkt auf den übergebenen
Werten in der Java-VM läuft, brauchen wir im Interpreter keine Environments auf- und abbauen und Parameter binden und Statements (wir haben gar keine) ausführen ...

::: tip
## Designentscheidung

Im [@Nystrom2021] wird das etwas anders gemacht: Dort wird ein
gemeinsames Interface für benutzerdefinierte Funktionen und Builtins mit einer `apply()`-Methode
definiert. Der Interpreter macht selbst keine aktive
Fallunterscheidung. Diese passiert in den implementierenden Klassen für das
`FunVal`. Allerdings müssen diese dann auch die Environments auf- und abbauen und die
Parameter binden - d.h. hier muss der **Interpreter als Argument** mitgegeben werden und
**Kernfunktionalität des Interpreters** (Felder: aktuelles Environment `env`, Methoden
`exec()`, `eval()`, ...) müssen **von außen sichtbar** sein. Das erscheint aus SWE-Sicht
irgendwie nicht besonders attraktiv.

Deshalb hier der Weg andersherum: Der Interpreter
unterscheidet, ob benutzerdefinierte Funktion oder Builtin.
Benutzerdefinierte Funktionen werden vom Interpreter ausgeführt. Native Funktionen
führen ihre Implementierung selbst aus.

So muss der Interpreter nicht als Argument an jede native Funktion weitergereicht
werden. Dafür unterscheidet der Interpreter beim Aufruf explizit die beiden
Funktionsarten.
:::

:::



# Zwei Zeitpunkte, zwei Repräsentationen

-   Statische Analyse: künstlicher AST-Knoten `print : int -> void`
-   Laufzeit: ein nativer Funktionswert, der einen Integer ausgibt

::: notes
Über ein "Prelude" stellen wir beide Repräsentationen bereit.

| Phase                     | Benötigte Information    | Repräsentation | Eintrag              |
|---------------------------|--------------------------|----------------|----------------------|
| Nameresolver, Typechecker | Name und Signatur        | `FunDecl`      | globaler Scope       |
| Interpreter               | Name und Implementierung | `NativeFunVal` | globales Environment |

Das Prelude wird vor der Analyse beziehungsweise vor der Ausführung in die
jeweiligen Strukturen (globaler Scope, globales Environment) eingetragen. Die
Einträge stammen aus derselben Definition `BuiltinFunDef`, damit Signatur und Implementierung nicht
auseinanderlaufen.
:::

```java
public class SemaInfo {
    // === Side Table ===
    public Map<Stmt, Scope> symbols = new IdentityHashMap<>();
    public Map<Expr, Resolution> decls = new IdentityHashMap<>();

    public Map<Expr, Type> types = new IdentityHashMap<>();

    public Scope globalScope = new Scope();
    public Env globalEnv = new Env();

    // === Prelude ===
    public SemaInfo preloadFun(BuiltinFunDef... functions) {
        for (BuiltinFunDef function : functions) {
            FunDecl decl = function.toFuncDecl();
            Callable value = function.toCallable();

            globalScope.bind(function.name(), decl);
            globalEnv.define(function.name(), value);
        }
        return this;
    }
}
```


# Einbindung in die Pipeline: Funktionsdeklaration und Funktionsaufruf

::: notes

## Semantische Analyse:

-   `FunDecl`:
    - Name plus AST-Knoten wird im Scope gebunden;
    - Namen und Typen werden
    geprüft: Die Signatur wird geprüft, die Parameter werden für den Funktionskörper
    gebunden und der Funktionskörper wird analysiert.
-   `CallExpr`:
    - Der Nameresolver löst den Namen auf: `FunDecl`-AST-Knoten gefunden plus Tiefeninformation.
    - Der
    Typechecker prüft den Typ des Aufrufausdrucks sowie Anzahl und Typen der
    Argumente.

## Runtime:

-   `FunDecl`: Eine Funktionsdeklaration erzeugt einen Funktionswert im Environment
    -\> Name plus `FunVal` wird im Environment definiert.
-   `CallExpr`: Ein Aufruf wertet die aufrufbare Funktion und die Argumente aus und
    führt die passende Implementierung aus -\> Name wird im Environment gesucht,
    `FunVal` gefunden, Argumente werden evaluiert, Parameter werden als Namen plus
    Wert im Kind-Environment definiert, Statements im Funktionskörper werden
    ausgeführt.

## Builtin-Funktionen: Funktionsdeklaration `FunDecl` und Funktionsaufruf `CallExpr`

- Semantische Analyse:
  -   Vor der Namensauflösung wird die Signatur als künstliches `FunDecl` im globalen Scope eingetragen.
  -   Ein Funktionsaufruf wird anschließend wie ein normaler Funktionsaufruf geprüft.
- Runtime:
  -   Vor der Ausführung wird der native Funktionswert als `NativeFunVal` im globalen Environment
    eingetragen.
  -   Zur Laufzeit unterscheidet der Interpreter zwischen benutzerdefinierten und
    nativen Funktionswerten.

:::

```java
    var input = CharStreams.fromString(source);
    var lexer = new LispyLexer(input);
    var tokens = new CommonTokenStream(lexer);
    var parser = new LispyParser(tokens);
    var tree = parser.lfun();

    var astBuilder = new LispyAstBuilderLfun();
    var ast = astBuilder.visitLfun(tree);

    SemaInfo sema = new SemaInfo().preloadFun(PRINT);

    new NameResolverLfun().resolve(ast, sema);
    new TypeCheckerLfun().check(ast, sema);

    var value = new InterpreterLfun().interpret(ast, sema);
```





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

