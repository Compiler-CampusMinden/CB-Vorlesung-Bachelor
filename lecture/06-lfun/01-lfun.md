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


# L-Fun: Beispiel Funktionsdefinition, Rückgabe und Aufruf

::: notes
Bisher kennen wir in Lispy nur einfache arithmetische Ausdrücke und (seit L-Var)
Variablen und Scopes. Mit L-If kommen nun weitere nützliche Features hinzu: Wir
führen boolesche Werte (`true`, `false`) ein und können Ausdrücke vergleichen.
Zusätzlich führen wir Kontrollstrukturen wie Verzweigung mit `if`/`else` und
Schleifen mit `times` ein.
:::

``` clojure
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

::: notes
Die Vergleiche `<` und `>` sind nur für Integerwerte definiert, während die
Operanden `==` und `!=` jeweils zwei Operanden desselben Typs akzeptieren, hier also
zwei `int`- oder zwei `bool`-Werte. Das Ergebnis ist jeweils `bool`.
:::

# L-Fun: Beispiel Eingebaute (Native) Funktionen

::: notes
Da wir nun boolesche Werte haben, können wir auch Verzweigungen wie `if`/`else`
einbauen:
:::

``` clojure
(def x : int 10)

(if (< 1 x) 1 (else 2))     ;; 1

(if x 1 (else 2))           ;; 1
(if 0 1 (else 2))           ;; 2
```

:::: notes
Die Form ist `(if cond ifbranch (else elsebranch))`. Dabei ist der `else`-Zweig
optional.

::: important
## Truthiness

Die Bedingung `cond` **kann** in Lispy ein **boolescher Ausdruck** sein. Aber auch
andere Werte (wir kennen im Moment nur Integer und Booleans) können wie in der
Programmiersprache C als "*truthy*" ausgewertet werden: In C können Integerwerte in
booleschen Kontexten verwendet werden; dabei gilt `0` als falsch, jeder andere Wert
als wahr. Lispy übernimmt diese Truthiness-Regel für Integerwerte.

Unsere Typregeln erlauben für `if` sowohl `bool`- als auch `int`-Bedingungen. Der
Interpreter wertet `bool` direkt aus und behandelt `0` als falsch sowie andere
Integerwerte als wahr.
:::
::::

\bigskip

::: notes
Auch Schleifen sind mit `times` möglich:
:::

``` clojure
(times 3 (i) (print i))     ;; 0 1 2
```

:::::: notes
Der Ausdruck hinter `times` gibt an, wie oft die Schleife durchlaufen werden soll.
Die Auswertung des Ausdrucks muss entsprechend einen Integerwert ergeben. Danach
folgt ein Variablenname, über den man in den nachfolgenden Statements der Schleife
auf den Zählindex zugreifen kann. Für die Zählvariable wird kein Typ angegeben; sie
hat implizit den Typ `int`.

::: tip
Wenn der Zählerausdruck zu einer negativen Zahl oder 0 evaluiert, dann wird die
Schleife nicht vom Interpreter ausgeführt.
:::

::: tip
Im Beispiel wurde zur Demonstration die im Lispy-Interpreter **eingebaute Funktion**
`print()` genutzt. Wir werden in L-Fun die Konzepte von Funktionen und eingebauten
("nativen") Funktionen kennenlernen.
:::

::: important
Variablen sind in Lispy unveränderlich gebunden, d.h. es gibt keine Zuweisung und
der Wert von Variablen kann nicht verändert werden. Damit lassen sich die
klassischen Schleifenkonstrukte wie `for` und `while` zwar prinzipiell darstellen,
aber so richtig sinnvoll sind sie nicht, da beide Kontrollstrukturen auf
veränderbaren Variablen basieren. D.h. unsere `while`-Schleife könnte zwar die
Bedingung abfragen, aber da wir die eingesetzte Variable nicht mehr ändern können,
würde diese Schleife entweder nie (Bedingung ist falsch) oder "ewig" (Bedingung ist
wahr) laufen ...

Wir werden in L-Fun sehen, wie wir klassische `for`- und `while`-Schleifen mit Hilfe
rekursiver Funktionen modellieren können.

In **Mini-C++** sind Variablen **mutable**. Hier machen die klassischen `for`- und
`while`-Schleifen wieder mehr Sinn, weshalb wir diese dort einbauen. Zudem werden
wir `for`-Schleifen nach dem Parsen in `while`-Schleifen im AST umbauen, so dass der
Interpreter gar keine `for`-Schleifen kennen muss. Das ist ein Beispiel für
**Desugaring** (Auflösen von syntaktischem "Zucker").
:::
::::::

# L-Fun: Beispiel Rekursive Funktion

::: notes
Da wir nun boolesche Werte haben, können wir auch Verzweigungen wie `if`/`else`
einbauen:
:::

``` clojure
(def x : int 10)

(if (< 1 x) 1 (else 2))     ;; 1

(if x 1 (else 2))           ;; 1
(if 0 1 (else 2))           ;; 2
```

:::: notes
Die Form ist `(if cond ifbranch (else elsebranch))`. Dabei ist der `else`-Zweig
optional.

::: important
## Truthiness

Die Bedingung `cond` **kann** in Lispy ein **boolescher Ausdruck** sein. Aber auch
andere Werte (wir kennen im Moment nur Integer und Booleans) können wie in der
Programmiersprache C als "*truthy*" ausgewertet werden: In C können Integerwerte in
booleschen Kontexten verwendet werden; dabei gilt `0` als falsch, jeder andere Wert
als wahr. Lispy übernimmt diese Truthiness-Regel für Integerwerte.

Unsere Typregeln erlauben für `if` sowohl `bool`- als auch `int`-Bedingungen. Der
Interpreter wertet `bool` direkt aus und behandelt `0` als falsch sowie andere
Integerwerte als wahr.
:::
::::

\bigskip

::: notes
Auch Schleifen sind mit `times` möglich:
:::

``` clojure
(times 3 (i) (print i))     ;; 0 1 2
```

:::::: notes
Der Ausdruck hinter `times` gibt an, wie oft die Schleife durchlaufen werden soll.
Die Auswertung des Ausdrucks muss entsprechend einen Integerwert ergeben. Danach
folgt ein Variablenname, über den man in den nachfolgenden Statements der Schleife
auf den Zählindex zugreifen kann. Für die Zählvariable wird kein Typ angegeben; sie
hat implizit den Typ `int`.

::: tip
Wenn der Zählerausdruck zu einer negativen Zahl oder 0 evaluiert, dann wird die
Schleife nicht vom Interpreter ausgeführt.
:::

::: tip
Im Beispiel wurde zur Demonstration die im Lispy-Interpreter **eingebaute Funktion**
`print()` genutzt. Wir werden in L-Fun die Konzepte von Funktionen und eingebauten
("nativen") Funktionen kennenlernen.
:::

::: important
Variablen sind in Lispy unveränderlich gebunden, d.h. es gibt keine Zuweisung und
der Wert von Variablen kann nicht verändert werden. Damit lassen sich die
klassischen Schleifenkonstrukte wie `for` und `while` zwar prinzipiell darstellen,
aber so richtig sinnvoll sind sie nicht, da beide Kontrollstrukturen auf
veränderbaren Variablen basieren. D.h. unsere `while`-Schleife könnte zwar die
Bedingung abfragen, aber da wir die eingesetzte Variable nicht mehr ändern können,
würde diese Schleife entweder nie (Bedingung ist falsch) oder "ewig" (Bedingung ist
wahr) laufen ...

Wir werden in L-Fun sehen, wie wir klassische `for`- und `while`-Schleifen mit Hilfe
rekursiver Funktionen modellieren können.

In **Mini-C++** sind Variablen **mutable**. Hier machen die klassischen `for`- und
`while`-Schleifen wieder mehr Sinn, weshalb wir diese dort einbauen. Zudem werden
wir `for`-Schleifen nach dem Parsen in `while`-Schleifen im AST umbauen, so dass der
Interpreter gar keine `for`-Schleifen kennen muss. Das ist ein Beispiel für
**Desugaring** (Auflösen von syntaktischem "Zucker").
:::
::::::

# L-Fun: Beispiel While-Schleife mit rekursiven Funktionen

::: notes
Da wir nun boolesche Werte haben, können wir auch Verzweigungen wie `if`/`else`
einbauen:
:::

``` clojure
(def x : int 10)

(if (< 1 x) 1 (else 2))     ;; 1

(if x 1 (else 2))           ;; 1
(if 0 1 (else 2))           ;; 2
```

:::: notes
Die Form ist `(if cond ifbranch (else elsebranch))`. Dabei ist der `else`-Zweig
optional.

::: important
## Truthiness

Die Bedingung `cond` **kann** in Lispy ein **boolescher Ausdruck** sein. Aber auch
andere Werte (wir kennen im Moment nur Integer und Booleans) können wie in der
Programmiersprache C als "*truthy*" ausgewertet werden: In C können Integerwerte in
booleschen Kontexten verwendet werden; dabei gilt `0` als falsch, jeder andere Wert
als wahr. Lispy übernimmt diese Truthiness-Regel für Integerwerte.

Unsere Typregeln erlauben für `if` sowohl `bool`- als auch `int`-Bedingungen. Der
Interpreter wertet `bool` direkt aus und behandelt `0` als falsch sowie andere
Integerwerte als wahr.
:::
::::

\bigskip

::: notes
Auch Schleifen sind mit `times` möglich:
:::

``` clojure
(times 3 (i) (print i))     ;; 0 1 2
```

:::::: notes
Der Ausdruck hinter `times` gibt an, wie oft die Schleife durchlaufen werden soll.
Die Auswertung des Ausdrucks muss entsprechend einen Integerwert ergeben. Danach
folgt ein Variablenname, über den man in den nachfolgenden Statements der Schleife
auf den Zählindex zugreifen kann. Für die Zählvariable wird kein Typ angegeben; sie
hat implizit den Typ `int`.

::: tip
Wenn der Zählerausdruck zu einer negativen Zahl oder 0 evaluiert, dann wird die
Schleife nicht vom Interpreter ausgeführt.
:::

::: tip
Im Beispiel wurde zur Demonstration die im Lispy-Interpreter **eingebaute Funktion**
`print()` genutzt. Wir werden in L-Fun die Konzepte von Funktionen und eingebauten
("nativen") Funktionen kennenlernen.
:::

::: important
Variablen sind in Lispy unveränderlich gebunden, d.h. es gibt keine Zuweisung und
der Wert von Variablen kann nicht verändert werden. Damit lassen sich die
klassischen Schleifenkonstrukte wie `for` und `while` zwar prinzipiell darstellen,
aber so richtig sinnvoll sind sie nicht, da beide Kontrollstrukturen auf
veränderbaren Variablen basieren. D.h. unsere `while`-Schleife könnte zwar die
Bedingung abfragen, aber da wir die eingesetzte Variable nicht mehr ändern können,
würde diese Schleife entweder nie (Bedingung ist falsch) oder "ewig" (Bedingung ist
wahr) laufen ...

Wir werden in L-Fun sehen, wie wir klassische `for`- und `while`-Schleifen mit Hilfe
rekursiver Funktionen modellieren können.

In **Mini-C++** sind Variablen **mutable**. Hier machen die klassischen `for`- und
`while`-Schleifen wieder mehr Sinn, weshalb wir diese dort einbauen. Zudem werden
wir `for`-Schleifen nach dem Parsen in `while`-Schleifen im AST umbauen, so dass der
Interpreter gar keine `for`-Schleifen kennen muss. Das ist ein Beispiel für
**Desugaring** (Auflösen von syntaktischem "Zucker").
:::
::::::

# L-Fun: Beispiel Defaultparameter


# L-Fun: Beispiel Forwärtsdeklaration


# L-Fun Konkrete Syntax

::: notes
Wie immer ergänzen wir die bisherige konkrete Syntax mit den neuen Regeln:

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
---

eform ::= '(' eform eform* ')'
sform ::= '(' 'defn' ID '(' param* ')' ':' type sform+ ')'
        | '(' 'return' eform ')'
param ::= '(' ID ':' type eform? ')'
type  ::= 'void'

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
type  ::= 'void'

lfun  ::= sform* EOF
```
:::

:::: notes
Wir führen hier den Typ `bool` ein. Als Werte erlauben wir die Literale `true` und
`false`, die für sich bereits Expressions (`eform`) sind. Darüber hinaus gibt es
neue Expressions, um zwei Ausdrücke auf größer/kleiner und Gleichheit vergleichen zu
können.

Die Schleife mit `times` und die Verzweigung mit `if`/`else` sind in Lispy
Statements, d.h. sie ergeben jeweils keinen Wert. Es gibt Sprachen, wo
beispielsweise `if` wie eine Expression genutzt werden kann.

::: tip
**Hinweis**: Aus der konkreten Syntax kann man wieder die ANTLR-Grammatik ableiten
bzw. ergänzen.
:::
::::

# L-Fun: Abstrakte Syntax

::: notes
Wir hatten in der konkreten Syntax für L-If neue Expressions für Vergleiche und die
Boolean-Literale sowie zwei neue Statements eingeführt. Diese müssen wir in der
abstrakten Syntax berücksichtigen:
:::

```ebnf
Expr  = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
---
Expr  = MulExpr(Expr, Expr) | DivExpr(Expr, Expr)
---
Expr  = VarExpr(String)
Stmt  = ExprStmt(Expr) | VarDecl(String, Type, Expr?) | BlockStmt([Stmt])
Stmt  = AssignStmt(Expr, Expr)  // C-Var only
Type  = IntType
---
Expr  = BoolLiteral(Bool) | LessThanExpr(Expr, Expr) | GreaterThanExpr(Expr, Expr)
      | EqualsExpr(Expr, Expr) | NotEqualsExpr(Expr, Expr)
Stmt  = IfStmt(Expr, BlockStmt([Stmt], BlockStmt([Stmt]) | TimesStmt(Expr, String, BlockStmt([Stmt])
Stmt  = WhileStmt(Expr, BlockStmt([Stmt])  // C-Var only
Type  = BoolType
---

Expr  = CallExpr(Expr, [Expr])
Stmt  = ReturnStmt(Expr) | FunDecl(String, Type, [VarDecl], BlockStmt([Stmt]))
Type  = VoidType

Lfun  = [Stmt]
```

::::: notes
::: tip
## Designentscheidung

Der AST-Knoten für ein `if`-Statement muss drei Dinge repräsentieren: die Bedingung,
die Statements für den `then`-Zweig, und die Statements für den `else`-Zweig. Für
die beiden Zweige eignet sich jeweils ein `BlockStmt`, da die jeweiligen Statements
in einem lokalen Scope ausgeführt werden sollen. Das `BlockStmt` erzeugt im Resolver
und Interpreter jeweils einen neuen lokalen Scope beziehungsweise ein neues
Environment.

Der `else`-Zweig im `if` ist in der konkreten Grammatik optional.

Wir könnten das entsprechend mit einem `Optional<BlockStmt>` in der API
berücksichtigen für den `else`-Zweig. Allerdings zieht das dann in den nachfolgenden
Bausteinen eine entsprechende Sonderbehandlung nach sich (vgl. den Umgang mit dem
optionalen Initialisierungsausdruck für `VarDecl`).

Wir können einen abwesenden `else`-Zweig aber auch einfach über ein `BlockStmt` mit
einer leeren Liste repräsentieren. Wenn der `else`-Zweig vorhanden ist, dann ist die
Liste des `BlockStmt` mit den Statements im `else`-Zweig befüllt. Damit brauchen wir
keine Sonderbehandlung ...
:::

::: tip
**Hinweis**: Daraus leiten wir wieder Klassen für den AST ab und ergänzen die
bisherigen Klassen.
:::
:::::


# L-Fun: Erweiterung der Pipeline für L-Fun

- `class LispyAstBuilderLfun extends LispyAstBuilderLif`
- `class NameResolverLfun extends NameResolverLif`
- `class TypeCheckerLfun extends TypeCheckerLif`
- `class InterpreterLfun extends InterpreterLif`

\bigskip

- Ergänzen von:
  - Funktionsdeklaration `FunDecl`
  - Return `ReturnStmt`
  - Funktionsaufruf `CallExpr`


::::::::: notes
## AST-Builder ableiten und ergänzen

`class LispyAstBuilderLfun extends LispyAstBuilderLif`

visitLfun
visitCallExpr
visitFunDecl
visitReturnStmt


Der AST-Builder für L-If wird wie gewohnt vom AST-Builder der Vorstufe (hier L-Var)
abgeleitet. Damit erben wir alle bisherigen Fähigkeiten und brauchen nur noch die
neuen Funktionen ergänzen. Nachfolgend ist ein Teil der `visitXYZ()`-Methoden
exemplarisch dargestellt:

``` java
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

Für den Vergleich auf Ungleichheit hatten wir die Regel in der konkreten Syntax:

``` ebnf
'(' '!=' eform eform ')'
```

In der `visitNotEqualsExpr()`-Methode haben wir also über das Kontextobjekt Zugriff
auf beide `eform`-Ausdrücke, d.h. der Zugriff über `ctx.eform()` liefert uns eine
Liste mit beiden Ausdrücken. Wir müssen jeden Ausdruck einmal besuchen, damit wir
aus dem Parsetree hier einen AST bekommen und fügen das dann in unserer neuen
`NotEqualsExpr` zusammen.

Für das `if`-Statement hatten wir einen Ausdruck für die Bedingung und immer einen
"then-Branch", der `else`-Zweig ist optional. Deshalb besuchen wir den Ausdruck für
die Bedingung und ebenso die Statements im "then-Branch". Letztere fassen wir zu
einem `BlockStmt`-Knoten im AST zusammen. Falls wir einen `else`-Zweig haben,
wiederholen wir das Vorgehen vom "then-Branch"; anderenfalls legen wir einen
`BlockStmt`-Knoten mit einer leeren Liste von Statements an. So ersparen wir uns in
den nachfolgenden Bausteinen die Sonderbehandlung.

## L-Fun: Nameresolver ableiten und ergänzen

TODO: hier nur `class NameResolverLfun extends NameResolverLif` und ergänzen
von
FunDecl
ReturnStmt
CallExpr

Details siehe 02-functions.md


Wir leiten den Nameresolver von der vorigen Sprachstufe L-Var ab und ergänzen die
neuen Fälle (Auswahl):

``` java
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
Die neuen Statements müssen in `resolve(Stmt)` eingebaut werden, die neuen
Expression in `resolve(Expr)`. Im Beispiel oben sind nur einige der neuen Elemente
gezeigt.

Im Nameresolver prüfen wir, ob wir Namen kennen (bzw. "sehen können") und berechnen
die Sprungtiefe in den Scopes/Environments. Entsprechend müssen wir beispielsweise
beim `IfStmt` die Bedingung prüfen und auch für alle Statements in den beiden
Branches rekursiv `resolve()` aufrufen. Analog rufen wir bei `LessThanExpr` für
beide Kindbäume einmal `resolve()` auf und lösen die gegebenenfalls vorhandenen
Namen rekursiv auf.

Für alle anderen Fälle rufen wir einfach das geerbte Verhalten der Superklasse mit
`super.resolve()` auf.

## L-Fun: Typechecker ableiten und ergänzen

TODO: hier nur `class TypeCheckerLfun extends TypeCheckerLif` und ergänzen
von
FunDecl
ReturnStmt
CallExpr

Details siehe 02-functions.md

## L-If: Interpreter ableiten und ergänzen

TODO: hier nur `class InterpreterLfun extends InterpreterLif` und ergänzen
von
FunDecl
ReturnStmt
CallExpr

Details siehe 02-functions.md

Wir haben einen neuen Typ für boolesche Werte eingeführt. Entsprechend muss auch der
Interpreter zur Laufzeit ein neues `Value` kennenlernen:

``` java
record BoolVal(boolean v) implements Value {}
```

\bigskip

Den Interpreter leiten wir wie gewohnt vom Baustein der Vorstufe L-Var ab und
überschreiben die relevanten Methoden: `exec()` und `eval()`. Für den neuen
booleschen Wert brauchen wir auch einen Defaultwert, den wir in `defaultFor()`
definieren.

Für jedes neue Statement im AST müssen wir einen weiteren Zweig in `exec()`
einbauen, und für jede neue Expression müssen wir einen Fall in `eval()` ergänzen.

``` java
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
:::::::::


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
