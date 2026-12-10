---
author: Carsten Gips (HSBI)
title: "L-Fun: Benutzerdefinierte Funktionen"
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

# Funktionen: Von der Eingabe zum AST

:::::: columns
::: column
``` clojure
(def a : int 10)

(defn foo ((x:int)) : int
    (+ x x)
    (return (+ x a)))


(foo 1)
```
:::

:::: column
::: notes
Daraus ergibt sich nach dem Parsen dieser AST:
:::

    +-- VarDecl("a", int, IntLiteral(10))
    +-- FunDecl("foo", int)
    |   +-- Params
    |   |   +-- VarDecl("x", int)
    |   +-- BlockStmt
    |       +-- ExprStmt
    |       |   +-- AddExpr
    |       |       +-- VarExpr("x")
    |       |       +-- VarExpr("x")
    |       +-- ReturnStmt
    |           +-- AddExpr
    |               +-- VarExpr("x")
    |               +-- VarExpr("a")
    +-- ExprStmt
        +-- CallExpr
            +-- VarExpr("foo")
            +-- Args
                +-- IntLiteral(1)
::::
::::::

::: notes
Wir haben für Funktionen die Deklaration und den Aufruf gesehen. Diese müssen wir in
unsere Pipeline einbauen. Dabei gilt es einige Randbedingungen zu beachten:

-   Knoten im AST:
    -   Funktionsdeklaration (Statement) als
        `FunDecl(String name, Type type, List<VarDecl> params, BlockStmt body)` im
        AST
    -   `return` (Statement) als `ReturnStmt(Expr returnExpr)` im AST
    -   Funktionsaufruf (Expression) erscheint als
        `record CallExpr(Expr callee, List<Expr> args)` im AST

\smallskip

-   Randbedingungen und Designentscheidungen
    -   Parameterliste kann leer sein
    -   Funktionsparameter können Ausdrücke für Defaultwerte haben
    -   Funktionsaufruf mit weniger Argumenten als Parameter: Parameter von links
        binden, restliche Parameter mit Defaultwerten
    -   `return` darf nicht außerhalb von Funktionen auftreten
    -   Der Wert des Ausdrucks hinter `return` muss zum Funktionsrückgabetyp passen
    -   Mehrfachdefinition im selben Scope nicht erlaubt
    -   Hoisting für Funktionen
    -   Rekursive Funktionen müssen möglich sein: Environments dürfen nicht geteilt
        werden
    -   Funktionstyp: Funktionen können Funktionen (Closures) zurückliefern
    -   Closures brauchen Zugriff auf den Definitionskontext
    -   Aufruf über Funktionsvariablen: Defaultparameter wirkungslos
    -   Funktionsdefinition: speichert aktuellen Kontext
    -   Funktionsaufruf:
        -   Auswertung des *Callee* (erster Ausdruck im `CallExpr`) im aktuellen
            Kontext
        -   Auswertung der Argumente (Liste mit Ausdrücken im `CallExpr`) im
            aktuellen Kontext
        -   Parameter-Scope für Funktion anlegen, Parent: Definitions-Scope der
            Funktion
        -   Default-Parameter in Parameter-Scope auswerten
        -   Parameter und Argumente paarweise im Parameter-Scope binden
        -   Funktionskörper-Scope für Body anlegen, Parent: Parameter-Scope
        -   Körper der Funktion im Funktionskörper-Scope auswerten
    -   Native Funktionen wie `print()` sollen unterstützt werden -\> siehe [L-Fun:
        Eingebaute Funktionen (builtins)](03-builtins.md)

\smallskip

-   Interessant, aber hier nicht betrachtet:
    -   Keine benannten Argumente
    -   Prüfen, dass alle Kontrollflusswege durch eine nicht-`void`-Funktion ein
        passendes `return` haben
    -   Keine Vorwärtsdeklaration (stattdessen Hoisting, s.o.)
    -   Keine Tail-Call-Optimierung notwendig
    -   Environments dürfen veränderlich sein (auch die "gefangenen" Environments
        als Definitions-Scope)
:::

# Interpretation einer Funktionsdeklaration

::: notes
Für die Verarbeitung einer Funktionsdeklaration im Interpreter brauchen wir einen
neuen Wert, der die "Essenz von Funktion" ausdrückt: `FunVal`. Diesen Wert speichern
wir unter dem Funktionsnamen im aktuellen Environment, und beim Aufruf müssen wir
mit diesem Wert die Funktion ausführen können. Dazu brauchen wir die Liste der
Parameter (inkl. ihres ggf. vorhandenen Ausdruck für den Defaultwert) sowie die
Statements aus dem Funktionskörper. Außerdem brauchen wir das aktuelle Environment -
in der Funktion (und auch den Defaultausdrücken der Parameter) kann es ja Bezüge auf
die zum Definitionszeitpunkt sichtbaren Namen geben.

In Vorgriff auf die *builtin* Funktionen legen wir ein gemeinsames Interface
`Callable` an, welches ein `Value` ist.

Außerdem brauchen wir zur Laufzeit noch einen Wert für den neuen Typ `void`. Der Typ
hat an sich gar keine Werte (das ist gerade die Bedeutung von "*void*"), aber
irgendetwas müssen wir in unseren Environments speichern. Also definieren wir ein
Enum mit genau einem Wert `UNIT`, den wir immer für `void`-Werte in unseren
Environments einsetzen.
:::

``` java
public interface Callable extends Value {}
public record FunVal(List<VarDecl> params, BlockStmt body, Env closureEnv) implements Callable {}

public enum UnitVal implements Value { UNIT }
```

\bigskip
\pause

::: notes
Nach dieser Vorarbeit ist das Interpretieren der `FunDecl` überraschend einfach: Ein
`FunDecl`-AST-Knoten enthält die relevanten Daten wie Funktionsname, Parameterliste
und Funktionskörper. (Den Rückgabetyp brauchen wir aktuell nicht im Interpreter.)
Daraus erzeugen wir ein neues `FunVal` und halten dort auch die Referenz auf das
aktuelle Environment fest - das ist das Definitions-Environment dieser Funktion. Das
neue `FunVal` tragen wir unter dem Funktionsnamen im aktuellen Environment ein.
:::

``` java
@Override protected void exec(Stmt stmt) {
    switch (stmt) {
        case FunDecl(String name, Type type, List<VarDecl> params, BlockStmt body) ->
            env.define(name, new FunVal(params, body, env));

        default -> super.exec(stmt);
    }
}
```

::: notes
**Anmerkung**: Für Hoisting werden wir diesen `case` später noch einmal
überarbeiten.
:::

# Interpretation eines Funktionsaufrufs: Callee und Argumente

::: notes
Wir erkennen einen Funktionsaufruf im AST an einem `CallExpr`-Knoten.

Um den Aufruf zu interpretieren, müssen wir zuerst den *Callee* evaluieren, d.h. die
erste Expression im aktuellen Kontext auswerten. Dies sollten ein `Callable`
zurückliefern. Im Moment kennen wir nur `FunVal`, aber wir werden für native
Funktionen noch ein weiteres `Callable` definieren, das `NativeFunVal`.

Dann müssen wir alle Argumente im aktuellen Kontext auswerten und die Liste der
Werte festhalten.

Wenn wir die tatsächliche Funktion über das `FunVal` kennen und die Liste der
Argumentwerte haben, können wir `apply()` aufrufen. Hier passiert dann die
eigentliche Interpretation der Funktion.
:::

``` java
@Override protected Value eval(Expr expr) {
    return switch (expr) {
        case CallExpr(Expr callee, List<Expr> args) -> {
            var fn = eval(callee);
            List<Value> as = args.stream().map(this::eval).toList();

            yield switch (fn) {
                case FunVal f -> apply(f, as);
                case NativeFunVal nf -> nf.apply(as);
                default -> throw new RuntimeException("(internal error) expected function");
            };
        }

        default -> super.eval(expr);
    };
}
```

# Interpretation eines Funktionsaufrufs: apply()

::: notes
Wir haben den Callee zu einer Funktion (einem `FunVal`) evaluiert und wir haben die
Liste mit den Werten für die Argumente.

Nun müssen wir die Parameter der Funktion als neue lokale Variablen in einem
Parameter-Scope an diese Werte binden, und danach die Statements im Funktionskörper
in einem weiteren Kind-Environment ausführen.

Im Funktionskörper kann Bezug auf Namen genommen werden, die zum Zeitpunkt der
Definition bekannt werden. Deshalb ist es wichtig, ein neues Environment als
Kind-Environment von diesem Definitions-Environment ("Closure Env") der Funktion
anzulegen und die restlichen Schritte darin auszuführen. Wir können nicht direkt das
Closure Env nutzen, weil wir dann dieses Environment mit den aktuellen Werten
verschmutzen würden und beim nächsten Aufruf dann diese Werte wieder vorfinden
würden. Deshalb legen wir ein neues Kind-Environment vom Closure Env an.

In diesem neuen Environment binden wir paarweise die Parameter an die übergebenen
Werte. Falls wir weniger Werte bekommen als Parameter vorhanden sind, füllen wir die
Liste der Werte noch mit den passenden Defaultwerten der (nicht belegten) Parameter
auf. Dass diese existieren, stellen wir im vorhergehenden Typechecker-Pass sicher.

Danach interpretieren wir den Funktionskörper. Dies ist ein `BlockStmt`, und wir
hatten in L-Var in `exec()` ungefähr diesen Code dafür:

``` java
    case BlockStmt(var s) -> {
        env = new Env(env);
        s.forEach(this::exec);
        env = env.parent();
    }
```

=\> Hier wird also vor der Ausführung des Funktionskörpers erneut ein Environment
angelegt, diesmal als Kind des aktuellen Parameter-Environments. Wir haben also die
Kette `closure env <- parameter env <- body env`. Das müssen wir im Nameresolver
analog implementieren, damit die Tiefeninformationen stimmen.

Zusammengefasst sieht der Code für das Ausführen einer benutzerdefinierten Funktion
ungefähr so aus:
:::

``` java
protected Value apply(FunVal fn, List<Value> args) {
    Env previous = env;
    env = new Env(fn.closureEnv());  // parameter scope

    // fill args list with default params (if needed)
    List<Value> as = Stream.concat( args.stream(), fn.params().stream().skip(args.size())
                        .map(VarDecl::init).map(Optional::orElseThrow).map(this::eval)
                     ).toList();

    // bind args to params in current env
    List<String> names = fn.params().stream().map(VarDecl::name).toList();
    for (int i = 0; i < names.size(); i++)  env.define(names.get(i), as.get(i));

    // evaluate body (second scope - function scope)
    exec(fn.body());

    env = previous;
    return UNIT;
}
```

::: notes
Der Body einer Funktion ist ein `BlockStmt` - die Auswertung ergibt keinen Wert, den
wir zurückliefern könnten. Das müssen wir im nächsten Schritt noch ändern.
:::

# Umgang mit Rückgabewerten

::: notes
Es gibt verschiedene Möglichkeiten, einen Rückgabewert aus einem Funktionsaufruf
zurückzugeben. In Lispy haben wir `return` über ein `ReturnStmt` modelliert, also
ein Statement, welches im Interpreter mit `exec()` ausgewertet wird und dabei keinen
Wert ergibt. Damit können wir nicht einfach den Rückgabewert der Auswertung nutzen
(es gibt keinen).

In Anlehnung an die Konzepte in [@Nystrom2021] werden wir Exceptions der Hostsprache
nutzen. Prinzipiell ist es nicht ratsam, Exceptions für Kontrollfluss zu
missbrauchen, aber in diesem Fall führt das zu einer überraschend einfachen Lösung
im Interpreter.

Schritt 1: Wir definieren eine neue Exception, die ein `Value` kapseln kann:
:::

``` java
public class ReturnSignal extends RuntimeException { public Value value; }
```

\bigskip

::: notes
Schritt 2: Beim Interpretieren eines `ReturnStmt` lösen wir diese Exception aus und
verpacken darin den berechneten Rückgabewert:
:::

``` java
@Override protected void exec(Stmt stmt) {
    switch (stmt) {
        case ReturnStmt(var e) -> throw new ReturnSignal(eval(e));
        default -> super.exec(stmt);
    }
}
```

\bigskip

::: notes
Schritt 3: Im `CallExpr` müssen wir diese Exception fangen:
:::

``` java
protected Value apply(FunVal fn, List<Value> args) {
    // ...
    try { exec(fn.body()); }
    catch (ReturnSignal ret) { return ret.value(); }
    finally { env = previous; }

    return UNIT;
}
```

::: notes
Wenn beim Ausführen des Funktionskörpers die neue `ReturnSignal` geworfen wurde,
dann fangen wir sie und geben den darin verpackten Wert als Ergebnis des
Funktionsaufrufs zurück. Wenn es kein Ergebnis gab (`void`-Funktionen ...), dann
liefern wir `UNIT` zurück als `void`-Wert.

In jedem Fall müssen wir das Environment auf das vor dem Funktionsaufruf geltende
zurücksetzen. Das kann man in Java prima mit dem `finally` erledigen.
:::

# Spiegeln im Nameresolver

::: notes
Im Nameresolver berechnen wir für Namen bei der Auflösung die Tiefe in der
Scope-Kette. Damit das später zur Tiefe in der Environment-Kette im Interpreter
passt, muss man hier das Vorgehen mit den Scopes spiegeln!
:::

``` java
@Override protected void resolve(Stmt stmt) {
    sema.symbols.put(stmt, scope);

    switch (stmt) {
        case FunDecl(var name, var type, var params, var body) -> {
            scope.bind(name, stmt);
            resolve(type);

            beginScope(); // first scope: parameter scope
            params.forEach(this::resolve);

            resolve(body); // produces second scope for body

            endScope();
        }
        default -> super.resolve(stmt);
    }
}
```

# Nameresolver: Umgang mit Return

::: notes
Der Nameresolver stellt zusätzlich sicher, dass `return` nicht außerhalb von
Funktionen auftritt.

Der Resolver muss sich dazu merken, ob er gerade eine Funktion verarbeitet. Dies
kann man mit einem kleinen Hilfsstack erreichen: Vor dem Verarbeiten des `FunDecl`
pusht man dieses Statement auf den Stack und holt es anschließend wieder herunter:
:::

``` java
    Deque<Stmt> funStack; // new field in NameResolverLfun
```

\smallskip

``` java
    // in resolve(Stmt stmt), case FunDecl:
    funStack.push(stmt); // for ReturnStmt
    resolve(body); // produces second scope for body
    funStack.pop();
```

\smallskip

``` java
    // in resolve(Stmt stmt):
    case ReturnStmt(Expr e) -> {
        if (funStack.isEmpty()) throw new RuntimeException("return outside function");
        resolve(e);
    }
```

# Hoisting

::: notes
Hoisting macht pro Scope die Funktionsdefinitionen vorab bekannt, bevor irgendwelche
Namen aufgelöst werden. Auf diese Weise kann man das Problem bei sich gegenseitig
aufrufenden Funktionen umgehen, dass mindestens ein Aufruf passiert (und geprüft
bzw. ausgeführt werden muss), bevor die Definition verarbeitet wurde.

Im Prinzip müssen wir dazu nur beim Betreten eines Scopes über alle Statements in
diesem Scope gehen, und für alle `FunDecl` das `scope.bind()` im Nameresolver bzw.
`env.define()` im Interpreter ausführen.

Wir haben in unserer Modellierung zwei solche Stellen: (a) in der Einstiegsmethode,
und (b) beim Verarbeiten des `BlockStmt`.

Für den `NameResolverLfun` könnte das so aussehen:
:::

``` java
// NameResolverLfun
@Override public SemaInfo resolve(List<Stmt> stmts, SemaInfo semaInfo) {
    funStack = new ArrayDeque<>();

    hoistFunctions(stmts, semaInfo.globalScope); // pseudo forward declarations
    return super.resolve(stmts, semaInfo);
}
```

\smallskip

``` java
    // resolve(Stmt stmt):
    case BlockStmt(var s) -> {
        beginScope();
        hoistFunctions(s, scope); // pseudo forward declarations
        s.forEach(this::resolve);
        endScope();
    }
```

\smallskip

``` java
protected void hoistFunctions(List<Stmt> stmts, Scope scope) {
    for (Stmt s : stmts) if (s instanceof FunDecl f) scope.bind(f.name(), s);
}
```

::: notes
Im `InterpreterLfun` gehen wir ähnlich vor, nur definieren wir hier das `FunVal` im
aktuellen Environment:

``` java
public class InterpreterLfun extends InterpreterLif {
    /** entry point */
    public Value interpret(List<Stmt> stmts, SemaInfo semaInfo) {
        hoistFunctions(stmts, semaInfo.globalEnv); // pseudo forward declarations
        return super.interpret(stmts, semaInfo);
    }

    @Override
    protected void exec(Stmt stmt) {
        switch (stmt) {
            case FunDecl _ -> {
                // env.define(name, new FunVal(params, body, env)) already done via hoistFunctions()
            }

            case BlockStmt(var s) -> {
                env = new Env(env);
                hoistFunctions(s, env); // pseudo forward declarations
                s.forEach(this::exec);
                env = env.parent();
            }

            // ...

            default -> super.exec(stmt);
        }
    }

    protected void hoistFunctions(List<Stmt> stmts, Env env) {
        for (Stmt s : stmts)
            if (s instanceof FunDecl(var name, var type, var params, var body))
                env.define(name, new FunVal(params, body, env));
    }

    // ...
}
```
:::

# Typechecker: Details zum Funktionsaufruf, Defaultparameter

::: notes
Im Typechecker müssen wir `check(Stmt)` um neue Fälle für `FunDecl` und `ReturnStmt`
ergänzen. Für das `ReturnStmt` können wir ähnlich wie im Nameresolver den Trick mit
dem Stack für `FunDecl` einsetzen, um an den Rückgabetyp der aktuellen Funktion zu
kommen und diesen mit dem Typ des Ausdruck im `ReturnStmt` vergleichen zu können.
:::

``` java
    // Type check(Expr expr)
    case CallExpr(Expr callee, List<Expr> args) -> {
        Type calleeType = check(callee);
        if (!(calleeType instanceof FunType(var params, var ft)))
            throw new RuntimeException("call: function expected,");

        if (callee instanceof VarExpr v && sema.decls.get(v).decl() instanceof FunDecl f)
            checkArgsWithDefaults(args, f.params()); // use default params if needed
        else checkFullArguments(args, params); // no default params in closures

        yield ft;
    }
```

::: notes
Wir lösen als erstes den Callee auf. Da wir in einem Funktionsaufruf sind, muss das
einen Funktionstyp (`FunType`) liefern. Anderenfalls würden wir versuchen,
beispielsweise eine Integer-Variable wie eine Funktion aufzurufen.

Wenn der Callee eine `VarExpr` ist und wir im Sidetable vom Nameresolver her dazu
eine `FunDecl` gespeichert haben, dann rufen wir die Funktion direkt auf:
`(foo 3 4)`, d.h. hier können wir bei Bedarf Defaultparameter nutzen.

Anderenfalls rufen wir vermutlich gerade eine Closure auf (von der kennen wir nur
die `FunType`). Hier kennen wir nur den `FunType` und nicht die `FunDecl` (die war
irgendwo in einem lokalen Kind-Scope, den wir hier nicht sehen). In diesem Fall
fehlen uns die Informationen zu Defaultparametern, weshalb die Argumenteliste exakt
so lang sein muss die die Parameterliste. Zusätzlich müssen die Typen paarweise
kompatibel sein.
:::

\smallskip

``` java
    // Type check(Expr expr)
    case VarExpr e -> {
        Stmt decl = sema.decls.get(e).decl();
        yield switch (decl) {
            case FunDecl f -> funType(f);
            default -> super.check(e);  // normal variables
        };
    }
```

:::: notes
Wir hatten im `TypeCheckerLif` die `VarExpr` geprüft - dort musste im Sidetable zu
dem `VarExpr`-Knoten eine `VarDecl` gespeichert sein, aus der wir den Typ der
Variablen ablesen konnten.

Der Callee von Funktionsaufrufen kann eine `VarExpr` sein: `(foo ...)` - hier wäre
`foo` eine `VarExpr("foo")`. Wenn wir diesen Knoten im Sidetable auflösen und die
zugehörige `FunDecl` bekommen, können wir diese in als `FunType` neu verpackt
zurückliefern. Anderenfalls delegieren wir wie üblich weiter an die Superklasse.

Jetzt brauchen wir nur noch einige kleine Hilfsmethoden, um das Prüfen der Argumente
vs. Parameter zu erledigen:

``` java
protected FunType funType(FunDecl f) {
    List<Type> params = f.params().stream().map(VarDecl::type).toList();
    return new FunType(params, f.type());
}

protected void checkArgsWithDefaults(List<Expr> args, List<VarDecl> params) {
    // #args > #params is an error
    if (args.size() > params.size()) throw new RuntimeException("arguments in funcall exceed params in fundecl");

    // remaining params must have init expression (default value)
    boolean missingInit = params.stream().skip(args.size()).map(VarDecl::init).anyMatch(Optional::isEmpty);
    if (missingInit) throw new RuntimeException("found at least one remaining param w/o init expression");

    // check matching types: args vs. params (from left side of params)
    List<Type> argTypes = args.stream().map(this::check).toList();
    List<Type> paramTypes = params.stream().limit(args.size()).map(VarDecl::type).toList();
    for (int i = 0; i < argTypes.size(); i++)
        checkTypes(argTypes.get(i), paramTypes.get(i));

}

protected void checkFullArguments(List<Expr> args, List<Type> params) {
    // #args != #params is an error
    if (args.size() != params.size()) throw new RuntimeException("call to closure: need as many args as params");

    // check matching types: args vs. params
    List<Type> argTypes = args.stream().map(this::check).toList();
    List<Type> paramTypes = params.stream().map(this::check).toList();
    for (int i = 0; i < argTypes.size(); i++)
        checkTypes(argTypes.get(i), paramTypes.get(i));
}
```

::: tip
Die Operation `skip(n)` in einem Stream überspringt die ersten `n` Elemente. Die
weiteren Operationen arbeiten dann nur auf den verbleibenden Elementen (bzw. werden
nicht ausgeführt, falls der Stream wird beim skippen leer geworden ist).

Die Operation `limit(n)` betrachtet umgekehrt nur die ersten `n` Elemente im Stream.

In `checkFullArguments()` prüfen wir zunächst, ob die Längen der Parameterliste und
der Argumenteliste gleich sind. Falls ja, prüfen wir paarweise den Typ eines
Parameters und eines Arguments. Diese Funktion wird beim Prüfen von Closures
genutzt, weil hier an der Aufrufstelle nur das `FunType` bekannt ist und
Informationen über mögliche Defaultparameter fehlen.

In `checkArgsWithDefaults()` haben wir den Fall, dass wir bei Bedarf Defaultwerte
nutzen können. Wir schließen zunächst aus, dass wir mehr Argumente als
Funktionsparameter haben. Weniger Argumente als Funktionsparameter sind ok, so lange
wir für die restlichen Parameter Defaults haben. Wir skippen entsprechend soviele
Parameter, wie wir Argumente bekommen haben, und prüfen für die restlichen
Parameter, ob der Initialisierungsausdruck gesetzt ist. Falls das passt, müssen wir
nun nur noch die vorhanden Argumente mit den dazugehörigen Parametern paarweise
prüfen (deshalb das `limit()` auf die Anzahl der Argumente).
:::
::::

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
