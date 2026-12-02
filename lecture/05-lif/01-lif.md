---
author: Carsten Gips (HSBI)
title: "L-If: Überblick, Syntax und AST"
---

::: tldr
TODO

In L-Var erweitern wir Lispy um Variablen und führen damit erstmals **Zustand** in
unsere Programme ein.

Neben den bereits aus L-Int und L-Expr bekannten **Ausdrücken** (*Expressions*), die
einen Wert liefern, führen wir nun **Anweisungen** (*Statements*) ein, die
typischerweise keinen Wert, aber einen Seiteneffekt haben.

L-Var kennt Variablen und Scopes: Variablen haben einen Namen, einen Typ und einen
Wert und müssen in Lispy bei der Definition mit `def` initialisiert werden. Mit
`let` können wir neue lokale Variablen einführen und damit **lokale Scopes**
aufspannen. Scopes bestimmen, welche Namen an welcher Programmposition sichtbar
sind; äußere Variablen sind in inneren Scopes sichtbar, umgekehrt aber nicht.

Die konkrete Syntax von L-Var ergänzt L-Int/L-Expr um Variablennamen, `def`-, `let`-
und Block-Formen sowie einen einfachen Typ `int`. In der abstrakten Syntax
unterscheiden wir jetzt zwischen `Expr` und `Stmt` und führen neue AST-Knoten wie
`VarExpr`, `ExprStmt`, `VarDecl` und `BlockStmt` ein. Unsere ANTLR-Grammatik für
Lispy wird modular erweitert, ohne die bisherigen Regeln zu zerstören, sodass alte
Tools (z.B. der AST-Builder für L-Expr) weiter funktionieren. Ein spezialisierter
AST-Builder für L-Var (`LispyAstBuilderLvar`) leitet vom L-Expr-Builder ab und
erzeugt aus den neuen Parse-Bäumen die erweiterten AST-Klassen. Diese AST-Struktur
bildet die Grundlage, um in den nächsten Schritten Namensauflösung mit Scopes und
einen Interpreter mit Environments und Statements zu implementieren.
:::

# L-If: Boolesche Werte und Vergleiche

::: notes
Bisher kennen wir in Lispy nur einfache arithmetische Ausdrücke, und seit L-Var auch Variablen und Scopes. Mit L-If kommen nun weitere nützliche
Features hinzu: Wir führen boolesche Werte (`true`, `false`) ein und können Ausdrücke vergleichen.
Zusätzlich führen wie Kontrollstrukturen `if`/`else` und Schleifen mit `times` ein.
:::

```clojure
(def x : int 10)

(< 4 (+ 2 x))       ;; true
(== 4 (+ 2 x))      ;; false
(== 10 x)           ;; true

(def y : bool true)
y                   ;; true

(== y true)         ;; true
(< y true)          ;; error (Type Checker)
(== y x)            ;; error (Type Checker)
```

# L-If: Kontrollstrukturen und Schleifen

::: notes
Da wir nun boolesche Werte haben, können wir auch Verzweigungen wie `if`/`else` einbauen:
:::

```clojure
(if (< 1 x) 1 (else 2))     ;; 1


(def x : int 10)

(if x 1 (else 2))           ;; 1
(if 0 1 (else 2))           ;; 2
```

::: notes
Die Form ist `(if cond ifbranch (else elsebranch))`. Dabei ist der `else`-Zweig optional.

Die Bedingung `cond` kann ein boolescher Ausdruck sein. Aber auch andere Werte (wir kennen im Moment nur Integer und Booleans) können "*truthy*" ausgewertet werden: In C wird der Wert `0` in einem booleschen Kontext als "falsch" und alle anderen Integerwerte als "wahr" behandelt.
:::

\bigskip

::: notes
Auch Schleifen sind mit `times` möglich:
:::

```clojure
(times 3 (i) (print i))     ;; 0 1 2
```

::: notes
Der Ausdruck hinter `times` gibt an, wie oft die Schleife durchlaufen werden soll. Danach folgt ein Variablenname, über den man
in den nachfolgenden Statements der Schleife auf den Zählindex zugreifen kann. Für den Variablennamen wird kein Typ angegeben, intern
wird dieser auf `int` festgesetzt und geprüft.

::: tip
Im Beispiel wurde zur Demonstration die im Lispy-Interpreter **eingebaute Funktion** `print()` genutzt. Wir werden in L-Fun die Konzepte von Funktionen und
eingebauten ("nativen") Funktionen kennenlernen.
:::

::: important
Lispy ist wie viele funktionale Sprachen **immutable**: Variablen können nicht verändert werden. Damit lassen sich die
klassischen Schleifenkonstrukte wie `for` und `while` zwar prinzipiell darstellen, aber so richtig sinnvoll sind sie nicht, da beide
Kontrollstrukturen auf veränderbaren Variablen basieren. D.h. unsere `while`-Schleife könnte zwar die Bedingung abfragen, aber da wir die
eingesetzte Variable nicht mehr ändern können, würde diese Schleife entweder nie (Bedingung ist falsch) oder "ewig" (Bedingung ist wahr)
laufen ...

Wir werden in L-Fun sehen, wie wir klassische `for`- und `while`-Schleifen mit Hilfe rekursiver Funktionen modellieren können.

In **Mini-C++** sind Variablen **mutable**. Hier machen die klassischen `for`- und `while`-Schleifen wieder mehr Sinn, weshalb wir
diese dort einbauen. Zudem werden wir `for`-Schleifen nach dem Parsen in `while`-Schleifen im AST umbauen, so dass der Interpreter gar keine
`for`-Schleifen kennen muss. Das ist ein Beispiel für **Desugaring** (Auflösen von syntaktischem "Zucker").
:::

:::

# L-If: Konkrete Syntax

::: notes
Wie immer ergänzen wir die bisherige konkrete Syntax mit den neuen Regeln:
:::

```ebnf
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
sform ::= '(' 'if' eform sform+ elseb? ')'
        | '(' 'times' eform '(' ID ')'  sform+ ')'
elseb ::= '(' 'else' sform+ ')'
type  ::= 'bool'

lif   ::= sform* EOF
```

::: notes
Wir führen hier den Typ `bool` ein. Als Werte erlauben wir die Literale `true` und `false`, die für sich bereits Expressions (`eform`) sind.
Darüber hinaus gibt es neue Expressions, um zwei Ausdrücke auf größer/kleiner und Gleichheit vergleichen zu können.

Die Schleife mit `times` und die Verzweigung mit `if`/`else` sind in Lispy Statements, d.h. sie ergeben jeweils keinen Wert. Es gibt Sprachen,
wo beispielsweise `if` wie eine Expression genutzt werden kann.

::: tip
**Hinweis**: Aus der konkreten Syntax kann man wieder die ANTLR-Grammatik ableiten bzw. ergänzen.
:::
:::

# L-If: Abstrakte Syntax

::: notes
Wir hatten in der konkreten Syntax für L-If neue Expressions für Vergleiche und die Boolean-Literale sowie zwei neue Statements
eingeführt. Diese müssen wir in der abstrakten Syntax berücksichtigen:
:::

```ebnf
Expr = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
---
Expr = MulExpr(Expr, Expr) | DivExpr(Expr, Expr)
---
Expr = VarExpr(String)
Stmt = ExprStmt(Expr) | VarDecl(String, Type, Expr?) | BlockStmt([Stmt])
Type = IntType
---

Expr = BoolLiteral(Bool) | LessThanExpr(Expr, Expr) | GreaterThanExpr(Expr, Expr)
     | EqualsExpr(Expr, Expr) | NotEqualsExpr(Expr, Expr)
Stmt = IfStmt(Expr, BlockStmt, BlockStmt) | TimesStmt(Expr, String, [Stmt])
Type = BoolType

Lif  = [Stmt]
```

::: notes
::: tip
## Designentscheidung

Der `else`-Zweig im `IfStmt` ist optional, aber wir bauen im AST immer ein `BlockStmt` ein. Dieses enthält eine Liste mit Statements, die dann ggf. leer ist.

Die Alternative wäre ein `Optional<BlockStmt>` in der API gewesen mit den dann nachfolgend notwendigen Sonderbehandlungen.

Vergleiche mit dem Initialisierungsausdruck für `VarDecl`!
:::

::: tip
**Hinweis**: Daraus leiten wir wieder Klassen für den AST ab und ergänzen die bisherigen Klassen.
:::
:::

::: notes
# L-If: AST-Builder ableiten und ergänzen

Der AST-Builder für L-If wird wie gewohnt vom AST-Builder der Vorstufe (hier L-Var) abgeleitet. Damit erben wir alle
bisherigen Fähigkeiten und brauchen nur noch die neuen Funktionen ergänzen. Nachfolgend ist ein Teil der `visitXYZ()`-Methoden exemplarisch
dargestellt:

```java
public class LispyAstBuilderLif extends LispyAstBuilderLvar {

    @Override
    public List<Stmt> visitLif(LifContext ctx) {
        return ctx.sform().stream().map(this::visit).map(Stmt.class::cast).toList();
    }

    @Override
    public Expr visitNotEqualsExpr(NotEqualsExprContext ctx) {
        Expr left = asExpr(visit(ctx.eform(0)));
        Expr right = asExpr(visit(ctx.eform(1)));
        return new NotEqualsExpr(left, right);
    }

    @Override
    public Stmt visitIfStmt(IfStmtContext ctx) {
        Expr cond = asExpr(visit(ctx.eform()));

        var thenStmts = ctx.thenBranch().sform().stream().map(this::visit).map(this::asStmt).toList();
        var thenBlock = new BlockStmt(thenStmts);

        var elseBlock = new BlockStmt(List.of());
        if (ctx.elseBranch() != null) {
            var elseStmts = ctx.elseBranch().sform().stream().map(this::visit).map(this::asStmt).toList();
            elseBlock = new BlockStmt(elseStmts);
        }

        return new IfStmt(cond, thenBlock, elseBlock);
    }

    // ...
}
```

Für den Vergleich auf *not equal*  hatten wir die Regel in der konkreten Syntax:

```ebnf
'(' '!=' eform eform ')'
```

In der `visitNotEqualsExpr()`-Methode haben wir also über das Kontextobjekt Zugriff auf beide `eform`-Ausdrücke, d.h. der
Zugriff über `ctx.eform()` liefert uns eine Liste mit beiden Ausdrücken.
Wir müssen jeden Ausdruck einmal besuchen, damit wir aus dem Parsetree hier einen AST bekommen und fügen das dann in unserer
neuen `NotEqualsExpr` zusammen.

Für das `if`-Statement hatten wir einen Ausdruck für die Bedingung und immer einen "then-Branch", der
`else`-Teil ist optional. Deshalb besuchen wir den Ausdruck für die Bedingung und ebenso die Statements im "then-Branch". Letztere
fassen wir zu einem `BlockStmt`-Knoten im AST zusammen. Falls wir einen `else`-Teil haben, wiederholen wir das Vorgehen vom "then-Branch";
anderenfalls legen wir einen `BlockStmt`-Knoten mit einer leeren Liste von Statements an. So ersparen wir uns in den nachfolgenden Bausteinen
die Sonderbehandlung.
:::


# L-If: Nameresolver ableiten und ergänzen

::: notes
Wir leiten den Nameresolver von der vorigen Sprachstufe L-Var ab und ergänzen die neuen Fälle (Auswahl):
:::

```java
public class NameResolverLif extends NameResolverLvar {
    @Override
    protected void resolve(Stmt stmt) {
        sema.symbols.put(stmt, scope);

        switch (stmt) {
            case IfStmt(var cond, var thenbranch, var elsebranch) -> {
                resolve(cond);
                resolve(thenbranch);
                resolve(elsebranch);
            }
            // ...
            default -> super.resolve(stmt);
        }
    }
    @Override
    protected void resolve(Expr expr) {
        switch (expr) {
            case BoolLiteral _ -> {} // nothing to do
            case LessThanExpr(var l, var r) -> List.of(l, r).forEach(this::resolve);
            // ...
            default -> super.resolve(expr);
        }
    }
}
```
::: notes
Die neuen Statements müssen im `resolve(Stmt)` eingebaut werden, die neuen Expression im `resolve(Expr)`. Im Beispiel oben sind
nur einige der neuen Elemente gezeigt.

Im Nameresolver prüfen wir, ob wir Namen kennen (bzw. "sehen können") und berechnen die Sprungtiefe in den Scopes/Environments. Entsprechend
müssen wir beispielsweise beim `IfStmt` die Bedingung prüfen und auch für alle Statements in den beiden Branches rekursiv `resolve()` aufrufen.
Analog rufen wir bei `LessThanExpr` für beide Kindbäume einmal `resolve()` auf und lösen die gegebenfalls vorhandenen Namen rekursiv auf.

Für alle anderen Fälle rufen wir einfach das geerbte Verhalten der Superklasse mit `super.resolve()` auf.
:::


# L-If: Interpreter ableiten und ergänzen

::: notes
Wir haben einen neuen Typ für boolesche Werte eingeführt. Entsprechend muss auch der Interpreter zur Laufzeit ein neues `Value`
kennenlernen:
:::

```java
record BoolVal(boolean v) implements Value {}
```

\bigskip

::: notes
Den Interpreter leiten wir wie gewohnt vom Baustein der Vorstufe L-Var ab und überschreiben die relevanten Methoden: `exec()` und
`eval()`. Für den neuen booleschen Wert brauchen wir auch einen Defaultwert, den wir in `defaultFor()` definieren.

Für jedes neue Statement im AST müssen wir einen weiteren Zweig in `exec()` einbauen, und für jede neue Expression müssen wir
einen Fall in `eval()` ergänzen.
:::

```java
public class InterpreterLif extends InterpreterLvar {
    @Override
    protected void exec(Stmt stmt) {
        switch (stmt) {
            // ...
            default -> super.exec(stmt);
        }
    }
    @Override
    protected Value eval(Expr expr) {
        return switch (expr) {
            // ...
            default -> super.eval(expr);
        };
    }

    @Override
    protected Value defaultFor(Type t) {
        if (t == BOOL) return new BoolVal(false);
        return super.defaultFor(t);
    }
}
```

# L-IF: Interpretation der Verzweigung

::: notes
Das `IfStmt` soll nun im Interpreter ausgeführt werden.
:::

```java
    case IfStmt(var cond, var thenbranch, var elsebranch) ->
        exec(isTruthy(eval(cond)) ? thenbranch : elsebranch);
```

::: notes
Dazu werten wir zuerst mit `eval()` die Bedingung aus. Dabei akzeptieren wir alle Werte und müssen sie noch in einen Wahrheitswert
umrechnen. In Anlehnung an C gilt:

- `true` ist wahr
- `false` ist falsch
- `0` ist falsch
- andere Integerwerte als `0` sind wahr

Wir können also die booleschen Werte direkt nutzen, und Integerwerte vergleichen wir einfach auf ungleich `0`.

Alle anderen Werte gelten als "wahr" - noch kennt unsere `Value`-Hierarchie nur `IntVal` und `BoolVal`.
In L-Class kommen hier Klassenwerte hinzu, die wir als "wahr" bewerten im booleschen Kontext.

Damit können wir entscheiden, welchen der beiden Zweige wir betreten: Wenn die Bedingung wahr ist, dann den `thenBranch`, sonst den
`elseBranch`. Erinnerung: Der `elseBranch` ist selbst ein `BlockStmt`-Knoten im AST, der gegebenenfalls eine leere Liste mit Statements enthält - die Behandlung des optionalen `else`
ist auf diesem Weg transparent und ohne Sonderbehandlung möglich.
:::

\bigskip

```java
protected boolean isTruthy(Value v) {
    return switch (v) {
        case IntVal val -> val.v() != 0;
        case BoolVal val -> val.v();
        default -> true;
    };
}
```

::: notes
::: tip
Hier könnte man natürlich auch einfordern, dass die Bedingung im `IfStmt` zu einem booleschen Wert evaluiert. Das müsste dann
der Typchecker separat prüfen.
:::
:::

# L-IF: Interpretation von Schleifen

```java
    case TimesStmt(var count, var index, var body) -> {
        int steps = asInt(eval(count));

        for (int i = 0; i < steps; i++) {
            env = new Env(env);
            env.define(index, new IntVal(i));
            body.forEach(this::exec);
            env = env.parent();
        }
    }
```

::: notes
Schleifen drücken wir in L-If mit `times` aus. Der Ausdruck für den Zähler müssen wir evaluieren, und hier muss der Typechecker
prüfen, dass der Ausdruck tatsächlich einen Integerwert ergibt.

Da wir keine Zuweisung haben, legen wir in jedem Schritt ein neues lokales Environment an und binden darin eine neue Zählervariable mit dem aktuellen Wert des Zählers, den
wir in unserer Hostsprache hochzählen (in Java haben wir natürlich eine Zuweisung). Die Zählervariable
ist implizit vom Typ `int`, und der Typechecker hat geprüft, dass die Variable von den Statements in der Schleife auch korrekt benutzt wird.

Dann können wir in dem lokalen Environment alle Statements der Schleife ausführen. Am Ende eines jeden Durchlaufs setzen wir das Environment wieder zurück - eine Schleife bildet also
analog zum `let` einen lokalen Scope, und jeder Durchlauf ist ein eigener neuer lokaler Scope! Die einzelnen Durchläufe bekommen also nicht voneinander mit, das ist die übliche Semantik in Sprachen wie C++ oder Java.
:::



# Wrap-up

TODO

-   L-Var: Variablen, Scopes und **Zustand**
    -   **Expressions** (liefern Wert)
    -   **Statements** (ändern Zustand, liefern keinen Wert)

\smallskip

-   Scopes bestimmen die **Sichtbarkeit** von Variablen
    -   innere Scopes sehen äußere Variablen, umgekehrt nicht

\smallskip

-   Sprachfeatures in L-Var:
    -   `def`: definiert neue Variablen mit Typ und Initialwert
    -   `let`: neue **lokale Variablen** mit eigenem lokalem Scope

::: readings
In [@Nystrom2021] kann man in Kapitel 9 "Control Flow" nachlesen. Auch die
Darstellungen im [@Siek2023python] in Kapitel 5 "Booleans and Conditionals" und Kapitel 6 "Loops and Dataflow Analysis"  sind sehr
hilfreich.
:::

::: outcomes
TODO

-   k1: Ich kann die Begriffe *Expression*, *Statement*, *Scope* und *Variable*
    definieren.
-   k2: Ich kann erläutern, wie Scopes die Sichtbarkeit von Variablen beeinflussen
    und wie globale und lokale Variablen sich unterscheiden.
-   k3: Ich kann Lispy-L-Var-Programme in *konkrete* und *abstrakte* Syntax
    (AST-Bäume mit `Expr`- und `Stmt`-Knoten) übersetzen.
-   k3: Ich kann eine bestehende ANTLR-Grammatik (L-Expr) um Variablen, Statements
    und Scopes zu L-Var erweitern und den AST-Builder entsprechend anpassen.
-   k4: Ich kann für ein gegebenes L-Var-Programm den Scope-Baum bestimmen und jede
    Variablenreferenz (`VarExpr`) der zugehörigen Deklaration (`VarDecl`) zuordnen.
:::

::: challenges
TODO

**Statements vs. Expressions**

1.  Geben Sie für den folgenden Lispy-Code in **L-Var**-Syntax eine AST-Struktur an:

    ``` clojure
    (def x : int 10)
    (let ((y : int 1)
          (z : int 2))
      (+ x y)
      (+ y z))
    ```

    -   Welche `Stmt`-Knoten entstehen?
    -   Welche `Expr`-Knoten entstehen?

2.  Zeichnen Sie den **Scope-Baum**:

    -   Welcher Scope enthält welche Variablen?
    -   Welche Referenz (`VarExpr`) bezieht sich auf welche Deklaration (`VarDecl`)?

**Konkrete vs. abstrakte Syntax für `let`-mit-Scope**

Gegeben ist folgender Lispy-L-Var-Code:

``` clojure
(def x : int 1)
(def y : int 2)
(let ((x : int 3)
      (z : int 4))
  (+ x y)
  (+ x z))
(+ x y)
```

1.  Schreiben Sie die konkrete Grammatikableitung (Parse-Tree) für die `let`-Form
    auf.
2.  Geben Sie den zugehörigen abstrakten Syntaxbaum (AST) für das `let`-Statement
    an:
    -   Welche `Stmt`-Knoten entstehen?
    -   Welche `Expr`-Knoten entstehen?
    -   Markieren Sie im AST, welche `VarExpr`-Knoten sich auf das innere `x` und
        welche sich auf das äußere `y` beziehen.
3.  Wo wäre Shadowing möglich, und warum ist das im AST allein noch nicht aufgelöst?

**Statements aus Expressions bauen**

Betrachten Sie die folgenden Lispy-Fragmente (L-Var):

``` clojure
(+ 1 2)
(def a : int (+ 1 2))
(let (+ a 1))
(let ((b : int 10))
  (+ b 1)
  (+ b (+ b 2)))
```

1.  Ordnen Sie jede Zeile bzw. jeden Block ein als:
    -   reine Expression,
    -   Statement,
    -   Block mit mehreren Statements.
2.  Bestimmen Sie für jede Zeile/jeden Block:
    -   Welche `Stmt`-Knoten entstehen?
    -   Welche `Expr`-Knoten entstehen?
3.  Diskutieren Sie kurz:
    -   Warum ist `(+ 1 2)` in L-Var alleine als Zeile ein Statement, obwohl es
        syntaktisch wie eine Expression aussieht?
    -   Welche Sprache(n), die Sie kennen, erlauben ebenfalls "nackte" Expressions
        als Statements?
:::
