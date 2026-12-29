---
author: Carsten Gips (HSBI)
title: "L-Class: Semantische Analyse"
---

::: tldr
TODO: anpassen

Mit L-Fun erhalten Funktionen im AST eine Deklaration, Parameter und einen
Funktionskörper; Aufrufe enthalten einen Callee-Ausdruck und eine Liste von
Argumentausdrücken.

Der Interpreter repräsentiert benutzerdefinierte Funktionen als `FunVal` mit
Parametern, Körper und einer Referenz auf das Environment der Definition. Diese
Referenz ermöglicht Closures: Eine Funktion kann später noch auf Namen aus ihrem
Definitionskontext zugreifen.

Beim Aufruf werden Callee und Argumente im aufrufenden Kontext evaluiert. Für jeden
Aufruf entsteht ein neues Parameter-Environment als Kind des eingefangenen
Environments; der Funktionskörper erhält anschließend einen eigenen Kind-Scope.
Übergebene Argumente und gegebenenfalls Defaultwerte werden den Parametern
zugeordnet. Ein `return` beendet die Ausführung des Körpers durch ein internes
`ReturnSignal`, dessen Wert zum Ergebnis des Aufrufs wird.

Der Nameresolver muss die beiden zusätzlichen Scopes spiegeln, damit seine
berechneten Namenstiefen zur Environment-Kette passen. Er stellt außerdem sicher,
dass `return` nur innerhalb einer Funktion vorkommt. Durch Hoisting werden
Funktionsnamen bereits beim Betreten eines Scopes gebunden, sodass auch Aufrufe vor
der textuellen Deklaration und gegenseitige Rekursion möglich sind.

Der Typechecker prüft Funktionstyp, Argumentzahl, Argumenttypen und die Typen der
Rückgabeausdrücke. Ausgelassene Argumente sind in dieser Modellierung nur bei einem
direkt erkennbaren Aufruf einer `FunDecl` zulässig.
:::



TODO: Sema: was ist eine Klasse (ClassDecl), This, MemberAccess (lesend: Expr, schreibend: Assign, Methode: Call), ..., Auflösung lexikalisch vs. Member in Klasse




# Funktionen: Von der Eingabe zum AST

:::::: columns
::: column
``` clojure
(defc Point                             ;; ClassDecl("Point", [x], [m])
    (def x : int)                       ;; VarDecl("x", "int")
    (defn m () : int (return 11)))      ;; FunDecl("m", "int", (), BlockStmt(ReturnStmt(IntLiteral(11))))

(def p : Point)                         ;; VarDecl("p", ClassType("Point"))
(. p x)                                 ;; MemberAccessExpr(VarExpr("p"), "x")
((. p m))                               ;; CallExpr( MemberAccessExpr(VarExpr("p"), "m"), () )
```
:::

:::: column
::: notes
Daraus ergibt sich nach dem Parsen dieser AST:
:::

TODO: "Diagramm" anpassen, dabei folgende Struktur nutzen:
``` ebnf
Expr   = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
Expr   = VarExpr(String)
Stmt   = ExprStmt(Expr) | VarDecl(String, Type, Expr?) | BlockStmt([Stmt])
Type   = IntType
Expr   = CallExpr(Expr, [Expr])
Stmt   = FunDecl(String, Type, [VarDecl], BlockStmt)
Expr   = MemberAccessExpr(Expr, String) | ThisExpr()
Stmt   = ClassDecl(String, [VarDecl], [FunDecl])
Type   = ClassType(String)
```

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
Wir haben für Klassen die Deklaration und die Instantiierung sowie den Umgang mit den Members gesehen. Diese müssen wir in
unsere Pipeline einbauen. Dabei gilt es einige Randbedingungen zu beachten:

-   Neue Knoten im AST:
    -   Klassendeklaration (Statement) als
        `ClassDecl(String name, List<VarDecl> fields, List<FunDecl> methods)`
    -   `this` (Expression) als `ThisExpr()`
    -   Memberzugriff (Expression) als `MemberAccessExpr(Expr receiver, String memberName)`
    -   `(object ...)`-Form (Expression) erscheint als
        `ObjExpr(ClassType klass, List<FieldInit> fields)`
    -   Tupel für Name-/Ausdruck-Paare: `FieldInit(String fieldName, Expr value)` (weder Expression noch Statement)

\smallskip

-   Randbedingungen und Designentscheidungen
    -   Keine expliziten Sichtbarkeiten, alles "`public`"
    -   Objekterzeugung durch Definition einer Variablen `(def var Point)` oder `ObjExpr`
        -   Bereitstellung eines automatischen parameterlosen Defaultkonstruktor (belegt alle Felder mit ihren Defaultwerten für den jeweiligen Typ)
        -  `ObjExpr` erzeugt neues Objekt mit angegebenen Initialisierungen:
            -  Es muss mindestens eine Initialisierung (Name, Ausdruck) angegeben werden
            -  Es darf keine mehrfachen Initialisierungen geben: `(object Point (y 2) (y 4))` wäre ein Fehler
            - Die verwendeten Namen müssen zu Feldern in der Klasse passen
            - Die Typen der Initialisierungsausdrücke müssen zu den Feldtypen passen
    -   Membernamen müssen eindeutig sein
        - Kein Überladen von Methoden
        - Feldnamen und Methodennamen müssen sich unterscheiden
    -   Keine Initialisierungsausdrücke für Felder
    -   Felder dürfen nicht vom selben Typ wie die Klasse sein
    -   Felder können einen Funktionstyp als Typ haben
    -   Methoden können (wie Funktionen) Defaultparameter haben
    -   Zugriff auf Member
        - Von außen über den Dot-Operator `(. obj member)`
        - Dabei kann `obj` ein beliebiger Ausdruck sein, der zu einem Objekt evaluieren muss
        - Innerhalb von Methoden Memberzugriff nur qualifiziert mit `this`: `(. this member)`
        -   Member werden **nicht lexikalisch aufgelöst**
    -   Lexikalische Auflösung nicht-qualifizierter Namen in Methoden: Methodenbody, Parameterscope, `this`-Scope, Scope zur Definitionszeit der Klasse/Methode
    -   `this` darf nur innerhalb von Methoden vorkommen
    -   `(. p f)` liefert eine gebundene Methode zurück:
        - Suche nach `f` in der Klasse von `p`
        - Nach dem Finden der Methode in der Klasse `P` ein Kind-Scope von ihrem Closure-Scope angelegt
        - Darin wird der  Name `this` an das jeweilige aufrufende Objekt gebunden.
        - Diesen Kindscope nutzt man nun, um eine **neue** Funktion zu
        definieren:
            - Parameterliste und Liste der Statements im Body werden übernommen,
            - als Closure-Scope wird der Kindscope mit dem `this` benutzt.
    -   Übergabe von Objekten an Funktion und Rückgabe stets per Call-by-Value (tiefe Kopie)
    -   Klassen können verschachtelt definiert werden, beispielsweise in einem lokalen Scope o.ä.

\smallskip

-   Interessant, aber hier nicht betrachtet:
    -   Weitere Konstruktoren (Copy-Konstruktor, User-defined Ctors, ...)
    -   Referenz- und Pointer-Typen
    -   Speicherverwaltung
:::

# Namensauflösung einer Klassendeklaration

::: notes
Der wichtigste neue Baustein ist die `ClassDecl`. Diesen binden wir im Nameresolver in `resolve(stmt)` als neuen Fall ein:
:::

``` java
protected final Deque<Set<Stmt>> memberDeclContexts = new ArrayDeque<>();

@Override
protected void resolve(Stmt stmt) {
    sema.symbols.put(stmt, scope); // TODO -> to be deleted

    switch (stmt) {
        case ClassDecl cls -> {
            enterClassContext(cls); // member access needs qualified name in methods
            scope.bind(cls.name(), cls);

            // check for duplicate member names
            beginScope();
            hoistFunctions(cls.methods(), scope); // try to bind method in scope, avoid duplicates
            cls.fields().forEach(this::resolve); // try to bind field in scope, avoid duplicates
            endScope();

            // resolve remaining method structure: params and method body
            beginScope();
            scope.bind("this", cls); // "this" in a scope between enclosing and parameter scope
            cls.methods().forEach(this::resolve);
            endScope();

            leaveClassContext();
        }

        default -> super.resolve(stmt);
    }
}
```

::: notes
Wir binden zunächst den Deklarationsknoten im AST an den Klassennamen im aktuellen Scope.

Um die Eindeutigkeit der Membernamen zu prüfen, greifen wir zu einem Trick: Wir verwenden einen Wegwerf-Scope und "hoisten"
die Methoden darin und lösen anschließend die Felder über die bereits existierende `VarDecl`-Behandlung auf. Dabei werden die
Methodennamen und die Feldnamen im aktuellen (Wegwerf-) Scope gebunden. Da Member später nicht lexikalisch aufgelöst werden, sondern immer nur
über ihre Klassenstruktur, können wir diesen Scope deshalb entfernen. Aber der Wegwerf-Scope hat seine Pflicht getan: Namen dürfen wie immer
nur einmal gebunden werden, d.h. doppelte Namen würden automatisch zu einer Fehlermeldung und zum Abbruch führen. Und für die Felder haben
wir über die `VarDecl` dann auch bereits die Typen aufgelöst.

Für das Auflösen der Methodenkörper legen wir einen neuen Kind-Scope unter dem aktuellen Scope (in dem auch die Klasse definiert ist) an: Hier binden
wir `this` an die Klasse. Dann lösen wir jede Methode wie eine `FunDecl` auf. Später im Interpreter werden wir ebenso vorgehen, d.h. die jetzt berechneten Suchtiefen (lexikalische Auflösung) passen dann ...

Wir müssen jetzt aber noch sicherstellen, dass innerhalb von Methoden keine Member unqualifiziert zugegriffen werden. Deshalb legen wir zu Beginn der Bearbeitung
der `ClassDecl` ein neues Set an und legen alle Member dort ab. Da Klassen verschachtelt definiert werden dürfen, brauchen wir einen Stack, der oberste Eintrag gehört zur
aktuellen Klasse:

```java
protected void enterClassContext(ClassDecl cls) {
    Set<Stmt> members = Collections.newSetFromMap(new IdentityHashMap<>());
    members.addAll(cls.fields());
    members.addAll(cls.methods());
    memberDeclContexts.push(members);
}

protected void leaveClassContext() {
    memberDeclContexts.pop();
}
```

Nach Beendigung der Bearbeitung holen wir den obersten Eintrag wieder vom Stack herunter.

Die Prüfung, ob ein Member wie ein normaler Name genutzt (und gefunden) wurde, machen wir bei den Expressions.

:::

# Namensauflösung der neuen Expressions

::: notes
Wir müssen für die drei neuen Expressions in `resolve(expr)` entsprechende Fälle anlegen:
:::

``` java
@Override
protected void resolve(Expr expr) {
    switch (expr) {
        case ObjExpr(ClassType klass, List<FieldInit> fields) -> {
            resolve(klass);
            fields.forEach(f -> resolve(f.value()));
        }

        case ThisExpr e -> sema.thisDecls.put(e, scope.resolve("this"));

        case MemberAccessExpr(Expr rec, String mem) ->
            resolve(rec); // typechecker will take care of member

        case VarExpr e -> {
            super.resolve(e); // as before
            enforceQualifiedAccess(e); // members must be accessed via 'this'
        }

        default -> super.resolve(expr);
    }
}
```

::: notes
Die `ObjExpr` besteht aus dem Klassentyp sowie einer Liste mit Name-/Initausdruck-Paaren. Wir lösen jedes dieser Elemente auf.

Für jede `ThisExpr` muss lexikalisch gesucht werden. Da wir in den Methoden einen künstlichen Scope mit `this` angelegt hatten, sollten
wir innerhalb von Methoden `this` in der passenden Höhe finden. Dies tragen wir analog zur `VarDecl` in einen Sidetable ein: Welche `ClassDecl` haben wir gefunden, und wieviele Schritte mussten wir nach oben gehen?

Bei einer `MemberAccessExpr` haben wir als `Expr` den Ausdruck, der zum Objekt evaluieren muss. Das kann auch `ThisExpr` sein! Diesen Ausdruck lösen wir wie immer lexikalisch auf. Den Membernamen dagegen untersuchen wir nicht lexikalisch - hier muss die Auflösung über die Klassenstruktur erfolgen. Das erledigt der Typechecker.

Die `VarExpr` hatten wir bereits in L-Var behandelt. Jetzt ergänzen wir noch die Prüfung für den qualifizierten Zugriff auf Member. Wann immer wir eine `VarExpr` untersuchen, beispielsweise ein `x` in einem Methodenkörper, laufen wir in den Fall für die `VarExpr` hinein. Wir lösen den Namen `x` lexikalisch auf (`super.resolve(e)`) und tragen das zugehörige Deklarationsobjekt im AST (plus die Suchtiefe) im `varDecls`-Sidetable (`sema.varDecls`) ein. Jetzt müssen wir eigentlich nur schauen, ob der Deklarationsknoten zu einer der Memberdeklarationen aus der aktuellen Klassen gehört und dann einen Fehler auslösen:

```java
protected void enforceQualifiedAccess(VarExpr e) {
    // methods need qualified name to access members, i.e. "this->x" or "this->m()"
    if (!memberDeclContexts.isEmpty() && memberDeclContexts.peek().contains(sema.varDecls.get(e).decl()))
        throw new RuntimeException("member access must be qualified using 'this'");
}
```

Wir müssen außerdem `resolve(type)` ergänzen: Der Name im `ClassType` muss lexikalisch aufgelöst werden, auch dieses Resolve-Ergebnis tragen wir in einem neuen Sidetable ein:

```java
@Override
protected void resolve(Type type) {
    if (type instanceof ClassType ct) sema.typeDecls.put(ct, scope.resolve(ct.name()));
    else super.resolve(type);
}
```
:::



# Sidetable: neue Felder

```java
public class SemaInfo {

    public Scope globalScope = new Scope();
    public Env globalEnv = new Env();

    public Map<VarExpr, LexicalResolution> varDecls = new IdentityHashMap<>();
    public Map<ThisExpr, LexicalResolution> thisDecls = new IdentityHashMap<>();
    public Map<ClassType, LexicalResolution> typeDecls = new IdentityHashMap<>();

    public Map<MemberAccessExpr, Stmt> memberDecls = new IdentityHashMap<>();

    public Map<ClassDecl, ClassVal> classValues = new IdentityHashMap<>();

    // ...
}
```

::: notes
Wir hatten bereits für `VarExpr` die Auflösung festgehalten: Welche `VarDecl` gehört dazu, und wieviele Schritte muss man in der Scope-Hierarchie nach oben gehen?

Nun brauchen wir das auch für `ThisExpr` und `ClassType`.

Für den Typechecker und Interpreter ist es wichtig, für eine `MemberAccessExpr` festhalten zu können, wohin der Member-Name aufgelöst wurde (Deklarationsknoten im AST). Dann muss diese Auflösung nicht immer wieder vorgenommen werden. Dies wird
normalerweise die `VarDecl` des Feldes oder die `FunDecl` einer Methode in einer Klasse sein. Der gefundene AST-Knoten reicht; eine Suchtiefe gibt es nicht, weil wir Member nicht lexikalisch auflösen.

Der Interpreter kann in den meisten Fällen über `varDecls`, `thisDecls` und `typeDecls` das korrekte Environment berechnen und dort die gewünschte Information abrufen oder hinterlegen. Es gibt leider einige wenige Fälle, wo dies nicht klappt. Insbesondere brauchen wir eine Zuordnung von (im Interpreter) verarbeiteten `ClassDecl`-Knoten im AST zu den daraus erzeugten `ClassVal`-Werten im Environment. Dies werden wir noch in [L-Class: Laufzeit](03-runtime.md) genauer sehen.
:::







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
    case BlockStmt(List<Stmt> s) -> {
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
    List<Value> as = Stream.concat(args.stream(), fn.params().stream().skip(args.size())
                        .map(VarDecl::init).map(Optional::orElseThrow).map(this::eval)
                     ).toList();

    // bind args to params in current env (parameter scope)
    for (int i = 0; i < as.size(); i++)
        env.define(fn.params().get(i).name(), as.get(i));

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

``` java
public class ReturnSignal extends RuntimeException {
    public Value value;

    public ReturnSignal(Value v) {
        value = v;
    }

    public Value value() {
        return value;
    }
}
```
:::

::: slides
``` java
public class ReturnSignal extends RuntimeException { public Value value; }
```
:::

\smallskip
\pause

::: notes
Schritt 2: Beim Interpretieren eines `ReturnStmt` lösen wir diese Exception aus und
verpacken darin den berechneten Rückgabewert:
:::

``` java
@Override protected void exec(Stmt stmt) {
    switch (stmt) {
        case ReturnStmt(Expr e) -> throw new ReturnSignal(eval(e));
        // ...
        default -> super.exec(stmt);
    }
}
```

\smallskip
\pause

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

:::: notes
Wenn beim Ausführen des Funktionskörpers die neue `ReturnSignal` geworfen wurde,
dann fangen wir sie und geben den darin verpackten Wert als Ergebnis des
Funktionsaufrufs zurück. Wenn der Funktionskörper ohne ausgeführtes `return` endet -
wie es bei einer void-Funktion vorgesehen ist - liefern wir `UNIT` zurück.

In jedem Fall müssen wir das Environment auf das vor dem Funktionsaufruf geltende
zurücksetzen. Das kann man in Java prima mit dem `finally` erledigen.

::: tip
Bei der Interpretation eines `BlockStmt` haben wir eine ähnliche Situation, wo wir
ein neues Environment erzeugen, dann die Statements untersuchen bzw. ausführen und
schließlich das Environment wieder auf das ursprüngliche Environment zurücksetzen
müssen.

Auch hier *könnten* wir sicherheitshalber mit `try`/`finally` arbeiten - aber es ist
hier nicht notwendig, da wir das `ReturnSignal` nur bei einem Funktionsaufruf
erwarten und dort garantiert das Environment aufräumen.

Wenn im `BlockStmt` eine Exception auftritt, haben wir einen echten Fehler in
unserem Interpreter. Da wir aber keine Fehlerbehandlung aufgebaut haben und den
kompletten Interpreter im Fehlerfall einfach abbrechen, lohnt sich auch das
Aufräumen der Environments nicht und macht nur den Code unübersichtlich.
:::
::::

# Spiegeln der Scope-Kette im Nameresolver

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

# Typechecker: Prüfen von Return nur in Funktionen

:::: notes
Der Typechecker stellt zusätzlich sicher, dass `return` nicht außerhalb von
Funktionen auftritt.

::: tip
Dies kann man prinzipiell auch bereits im Nameresolver tun (und im Video wird es
auch noch so demonstriert), aber im Typechecker braucht man für die Prüfung des Typs
von `ReturnStmt` den Rückgabetyp der aktuellen Funktion und muss damit ohnehin den
Trick mit dem lokalen Funktionen-Stack aufbauen. Also bietet es sich an, die Prüfung
"*Steht das `return` wirklich innerhalb einer Funktion?*" ebenfalls im Typechecker
anzusiedeln. Damit bleibt der Nameresolver schlanker ...
:::

Der Typechecker muss sich dazu merken, ob er gerade eine Funktion verarbeitet. Dies
kann man mit einem kleinen Hilfsstack erreichen: Vor dem Verarbeiten des `FunDecl`
pusht man den Rückgabetyp der gerade betrachteten Funktion auf den Stack und holt es
anschließend wieder herunter:
::::

``` java
    Deque<Type> funStack; // new field in TypeCheckerLfun
```

\smallskip

``` java
    // in check(Stmt stmt), case FunDecl:
    // ...
    funStack.push(type); // NEW: for ReturnStmt
    params.forEach(this::check);  check(body);
    funStack.pop(); // NEW: for ReturnStmt
```

\smallskip

``` java
    // in check(Stmt stmt):
    case ReturnStmt(Expr e) -> {
        if (funStack.isEmpty()) throw new RuntimeException("return outside function");
        checkTypes(funStack.peek(), check(e));
    }
```

::: notes
Damit prüft der Typechecker den Typ der Expression im `ReturnStmt` und vergleicht
diesen mit dem deklarierten Rückgabetyp der Funktion, und außerdem prüft der
Typchecker, ob das `ReturnStmt` nur innerhalb von Funktionen auftaucht.

Weitere sinnvolle Prüfungen, etwa dass es auf jedem Pfad durch die Funktion ein
`return` gibt oder dass pro Pfad nicht mehrere `return` auftreten, lassen wir in
Lispy weg. Die dafür notwendige Kontrollflussanalyse würde den Rahmen unseres Moduls
deutlich sprengen.
:::

# Hoisting von Funktionen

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
@Override public SemaInfo resolve(List<Stmt> stmts, SemaInfo semaInfo) {
    hoistFunctions(stmts, semaInfo.globalScope); // pseudo forward declarations
    return super.resolve(stmts, semaInfo);
}
```

``` java
    case FunDecl(var name, var type, var params, var body) -> {
        // scope.bind(name, stmt) already done via hoistFunctions()
        // ... (rest of case FunDecl remains as is)
    }
```

``` java
    case BlockStmt(List<Stmt> s) -> {
        beginScope();
        hoistFunctions(s, scope); // pseudo forward declarations
        s.forEach(this::resolve);
        endScope();
    }
```

::: slides
# Hoisting von Funktionen (cnt.)
:::

``` java
protected void hoistFunctions(List<Stmt> stmts, Scope scope) {
    for (Stmt s : stmts)
        if (s instanceof FunDecl f)
            scope.bind(f.name(), s);
}
```

:::: notes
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

            case BlockStmt(List<Stmt> s) -> {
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

::: important
Hoisting kann verändern, bei welcher Deklaration ein Namenskonflikt auffällt und auf
welche Deklaration die Fehlermeldung verweist.

Angenommen, in einem Scope wird zunächst eine Variable `foo` und später eine
Funktion `foo` definiert. Ohne Hoisting würde zuerst die Variable gebunden. Beim
Verarbeiten der Funktionsdeklaration würde der Resolver dann eine doppelte Belegung
feststellen und den Fehler der Funktionsdeklaration zuordnen. Mit Hoisting wird die
Funktion bereits beim Betreten des Scopes gebunden. Wenn der Resolver anschließend
die Variablendeklaration verarbeitet, erkennt er dort die doppelte Belegung und
meldet den Fehler an der Variablendeklaration. Der Konflikt bleibt derselbe;
lediglich die Reihenfolge der Bindungen - und damit gegebenenfalls die Zuordnung der
Fehlermeldung - ändert sich.
:::
::::

# Typechecker: Details zum Funktionsaufruf, Defaultparameter

::: notes
Im Typechecker müssen wir `check(Stmt)` um neue Fälle für `FunDecl` und `ReturnStmt`
ergänzen. Die konkrete Umsetzung ist nicht weiter schwierig und verbleibt als Übung
für die geneigte Leserin.

Dann können wir uns um die Funktionsaufrufe `CallExpr` kümmern. Dort müssen wir zwei
Fälle unterscheiden: Aufruf direkt mit dem Funktionsnamen: `(foo 42)`, und Aufruf
über eine Expression, die zu einer Funktion evaluiert: `((makeAdder 5) 3)`. Bei der
ersten Variante ist der Callee eine `VarExpr`, zu der während der Namensauflösung im
Sidetable als Deklarationsknoten die passende `FunDecl` im AST gespeichert wurde. In
der zweiten Variante haben wir eine (beliebige) `Expr`, deren Typ sich zu unserem
neuen `FunType` auflösen muss.

Wir erweitern zunächst die Prüfung einer `VarExpr` und liefern für Funktionsaufrufe
über den Funktionsnamen `(foo 42)` den zur `FunDecl` passenden `FunType` zurück:
:::

``` java
    case VarExpr e -> {
        Stmt decl = sema.decls.get(e).decl();
        yield switch (decl) {
            case FunDecl f -> funType(f); // (foo ...)
            default -> super.check(e);  // normal variables
        };
    }
```

::: notes
Wir hatten im `TypeCheckerLif` die `VarExpr` geprüft - dort musste im Sidetable zu
dem `VarExpr`-Knoten eine `VarDecl` gespeichert sein, aus der wir den Typ der
Variablen ablesen konnten.

Der Callee von Funktionsaufrufen kann eine `VarExpr` sein: `(foo ...)` - hier wäre
`foo` eine `VarExpr("foo")`. Wenn wir diesen Knoten im Sidetable auflösen und die
zugehörige `FunDecl` bekommen, können wir diese in als `FunType` neu verpackt
zurückliefern. Anderenfalls delegieren wir wie üblich weiter an die Superklasse.

``` java
protected FunType funType(FunDecl f) {
    List<Type> params = f.params().stream().map(VarDecl::type).toList();
    return new FunType(params, f.type());
}
```

Dann können wir die Prüfung einer `CallExpr` formulieren:
:::

``` java
    case CallExpr(Expr callee, List<Expr> args) -> {
        Type calleeType = check(callee);
        if (!(calleeType instanceof FunType(List<Type> params, Type ft)))
            throw new RuntimeException("call: function expected,");
        if (callee instanceof VarExpr v && sema.decls.get(v).decl() instanceof FunDecl f)
            checkArgsWithDefaults(args, f.params()); // use default params if needed
        else checkFullArguments(args, params); // no default params in closures

        yield ft;
    }
```

:::: notes
Wir lösen als erstes den Callee auf. Da wir in einem Funktionsaufruf sind, muss das
einen Funktionstyp (`FunType`) liefern. Anderenfalls würden wir versuchen,
beispielsweise eine Integer-Variable wie eine Funktion aufzurufen.

Wenn der Callee eine `VarExpr` ist, haben wir im Sidetable vom Nameresolver her dazu
eine `FunDecl` gespeichert. In diesem Fall rufen wir die Funktion direkt über den
Namen auf: `(foo 3 4)`. Da wir hier Zugriff auf den `FunDecl`-Knoten mit den
Parameterdefinitionen haben, können wir hier bei Bedarf die Defaultparameter nutzen.
Die übergebenen Argumente müssen vom Typ her zu den Parametern passen - wir prüfen
dies von links her in der Parameterliste.

Anderenfalls rufen wir vermutlich gerade eine Closure auf. Hier kennen wir nur den
`FunType` und nicht die `FunDecl` (die war irgendwo in einem lokalen Kind-Scope, den
wir hier nicht sehen). In diesem Fall fehlen uns die Informationen zu
Defaultparametern, weshalb die Argumentliste exakt so lang sein muss wie die
Parameterliste. Zusätzlich müssen die Typen komplett paarweise kompatibel sein (kein
Auffüllen fehlender Argumente mit Defaultwerten).

Jetzt brauchen wir nur noch einige kleine Hilfsmethoden, um das Prüfen der Argumente
vs. Parameter zu erledigen:

``` java
protected void checkArgsWithDefaults(List<Expr> args, List<VarDecl> params) {
    // #args > #params is an error
    if (args.size() > params.size()) throw new RuntimeException("arguments in funcall exceed params in fundecl");

    // remaining params must have init expression (default value)
    boolean missingInit = params.stream().skip(args.size()).map(VarDecl::init).anyMatch(Optional::isEmpty);
    if (missingInit) throw new RuntimeException("found at least one remaining param w/o init expression");

    // check matching types: args vs. params (from left side of params)
    List<Type> paramTypes = params.stream().limit(args.size()).map(VarDecl::type).toList();
    checkFullArguments(args, paramTypes);
}

protected void checkFullArguments(List<Expr> args, List<Type> params) {
    // #args != #params is an error
    if (args.size() != params.size()) throw new RuntimeException("call to closure: need as many args as params");

    // check matching types: args vs. params
    for (int i = 0; i < args.size(); i++) {
        Type param = check(params.get(i)); // param: check for class types
        Type arg = check(args.get(i)); // arg: type of expr
        checkTypes(param, arg); // compare types: expected=param, actual=arg
    }
}
```

::: tip
Die Operation `skip(n)` in einem Stream überspringt die ersten `n` Elemente. Die
weiteren Operationen arbeiten dann nur auf den verbleibenden Elementen (bzw. werden
nicht ausgeführt, falls der Stream durch `skip()` leer geworden ist).

Die Operation `limit(n)` betrachtet umgekehrt nur die ersten `n` Elemente im Stream.

In `checkFullArguments()` prüfen wir zunächst, ob die Längen der Parameterliste und
der Argumentliste gleich sind. Falls ja, prüfen wir die Typen von Parametern und
Argumenten paarweise. Diese Funktion wird beim Prüfen von Closures genutzt, weil
hier an der Aufrufstelle nur das `FunType` bekannt ist und Informationen über
mögliche Defaultparameter fehlen.

In `checkArgsWithDefaults()` haben wir den Fall, dass wir bei Bedarf Defaultwerte
nutzen können. Wir schließen zunächst aus, dass wir mehr Argumente als
Funktionsparameter haben. Weniger Argumente als Funktionsparameter sind ok, solange
wir für die restlichen Parameter Defaults haben. Wir skippen entsprechend so viele
Parameter, wie wir Argumente bekommen haben, und prüfen für die restlichen
Parameter, ob der Initialisierungsausdruck gesetzt ist. Wenn das erfüllt ist, müssen
wir nun nur noch die vorhanden Argumente mit den dazugehörigen Parametern paarweise
prüfen (deshalb das `limit()` auf die Anzahl der Argumente).
:::
::::

::: notes
# Defaultwerte im Interpreter für Funktionen

Wir haben bisher für unsere Typen passende Defaultwerte im Interpreter definiert;
beispielsweise nutzt unser Lispy-Interpreter für nicht initialisierte
`int`-Variablen den Wert 0.

Für `void` haben wir oben bereits einen passenden Wert definiert: `UNIT`.

Für den `FunType` wird es spannender. Wir haben im `FunType` die Liste der
Parametertypen und den Rückgabetyp der Funktion. Wir müssen nun ein `Value` bauen,
welches kompatibel zu `Callable` ist und bei einem Aufruf im Interpreter nichts tut
(eine [*NOOP*](https://de.wikipedia.org/wiki/Nulloperation) realisiert). Die
Rückgabe können wir aus dem Defaultwert für den Rückgabetyp im `FunType` bestimmen:

``` java
@Override
protected Value defaultFor(Type t) {
    if (t == VOID) return UNIT;
    if (t instanceof FunType ft) return (NativeFunVal) _ -> defaultFor(ft.type());
    return super.defaultFor(t);
}
```

Unabhängig von den übergebenen Argumenten liefert der Lambda-Ausdruck stets den
Defaultwert für den Rückgabetyp der Funktion.

Damit sollte dann beispielsweise das Programm

``` clojure
(def x : ((int) -> int))
(x 1)
```

den Default für `int` liefern (eine 0), und

``` clojure
(def x : (() -> void))
(x)
```

sollte `UNIT` liefern (der Default für `void`).
:::

# Wrap-Up
TODO: anpassen

-   Interpretation von Funktionen:
    -   `FunVal`: Wert für Funktionen (Parameter, Körper, Definitions-Environment)
    -   Jeder Aufruf erzeugt eigene Scopes: Closure-Environment -\> Parameter -\>
        Body
    -   `return`: Ergebniswert per `ReturnSignal` (Exception) [(und über `finally`
        wird das aufrufende Environment wieder hergestellt)]{.notes}


::: readings
TODO: anpassen

In [@Nystrom2021] kann man in Kapitel 10 "Functions" nachlesen. Auch die
Darstellungen in [@Siek2023python] in Kapitel 8 "Functions" und Kapitel 9 "Lexically
Scoped Functions" sind sehr hilfreich.
:::

::: outcomes
TODO: anpassen

-   k2: Ich kann erklären, warum eine Closure das Environment ihrer Definition und
    nicht das Environment ihres Aufrufs verwendet.
-   k2: Ich kann erläutern, weshalb Parameter und Funktionskörper in diesem Entwurf
    zwei aufeinanderfolgende Scopes bilden.
-   k3: Ich kann für einen gegebenen Funktionsaufruf die entstehenden Environments
    und die Bindungen der Parameter skizzieren.
-   k3: Ich kann für einen direkten Funktionsaufruf prüfen, ob Argumentzahl,
    Argumenttypen und fehlende Defaultwerte zulässig sind.
-   k3: Ich kann den Resolver für `FunDecl` und `ReturnStmt` so ergänzen, dass
    Namenstiefen und die Gültigkeit von `return` korrekt bestimmt werden.
-   k4: Ich kann bei einem fehlerhaften Aufruf mit Closure oder Rekursion
    feststellen, ob die Ursache im Hoisting, in der Scope-Tiefe oder in der
    Wiederverwendung eines Aufruf-Environments liegt.
:::

::: challenges
TODO: anpassen

**Closure: Definitions-Environment oder Aufruf-Environment**

Betrachten Sie das folgende Programm:

``` clojure
(def x : int 10)

(defn makeReader () : (() -> int)
    (let ((x : int 20))
        (defn readX () : int
            (return x))
        (return readX)))

(def readX : (() -> int) (makeReader))

(let ((x : int 30))
    (readX))
```

1.  Zeichnen Sie die relevanten Environments zum Zeitpunkt der Definition und zum
    Zeitpunkt des Aufrufs von `readX`.
2.  Markieren Sie, welches Environment `readX` als Closure speichert.
3.  Welchen Wert liefert `(readX)`? Begründen Sie Ihre Antwort anhand der
    Environment-Kette.
4.  Was wäre anders, wenn das Parameter-Environment von `readX` ein Kind des
    Environments an der Aufrufstelle wäre?

**Defaultwerte: Reihenfolge beim Binden**

Betrachten Sie:

``` clojure
(defn addOffset ((x:int) (y:int (+ x 1))) : int
    (return (+ x y)))

(addOffset 10)
```

1.  Verfolgen Sie den Aufruf `(addOffset 10)` mit dieser Reihenfolge. In welchem
    Environment wird `(+ x 1)` ausgewertet? Ist `x` zu diesem Zeitpunkt bereits
    gebunden?
2.  Was ergibt die Auswertung, wenn die Parameter stattdessen der Reihe nach
    gebunden werden?
3.  Formulieren Sie den Binde- und Auswertungsablauf als Pseudocode. Verwenden Sie
    dabei zunächst das Argument für `x` und werten Sie danach den Defaultwert für
    `y` aus.

**Hoisting, Resolver und Environment-Kette**

Betrachten Sie:

``` clojure
(defn even ((n:int)) : bool
    (if (== n 0)
        (return true)
        (else (return (odd (- n 1))))))

(defn odd ((n:int)) : bool
    (if (== n 0)
        (return false)
        (else (return (even (- n 1))))))

(even 4)
```

Zusätzlich betrachten Sie diesen fehlerhaften Ausschnitt:

``` clojure
(defn outside () : int
    (return 1))

(return 2)
```

1.  Für `even` und `odd`: Erklären Sie, warum der Aufruf von `odd` innerhalb von
    `even` auch dann aufgelöst werden kann, wenn `odd` im Programmtext noch nicht
    verarbeitet wurde.
2.  Skizzieren Sie, welche Einträge beim Betreten des globalen Scopes im Resolver
    und im Interpreter vorab angelegt werden.
3.  Erklären Sie, warum der Interpreter die `FunVal`-Werte vor der normalen
    Ausführung der Statements benötigt.
4.  Für den zweiten Ausschnitt: Welche `return`-Anweisung muss der Resolver
    zurückweisen, und woran erkennt er das?
:::
