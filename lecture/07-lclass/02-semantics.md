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




# Klassen: Von der Eingabe zum AST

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
Der wichtigste neue Baustein ist die `ClassDecl(String name, List<VarDecl> fields, List<FunDecl> methods)`. Diesen binden wir im Nameresolver in `resolve(stmt)` als neuen Fall ein:
:::

``` java
protected final Deque<Set<Stmt>> memberDeclContexts = new ArrayDeque<>();

@Override
protected void resolve(Stmt stmt) {
    sema.symbols.put(stmt, scope);

    switch (stmt) {
        case ClassDecl cls -> {
            enterClassContext(cls); // member access needs qualified name in methods
            scope.bind(cls.name(), cls);

            // check for duplicate member names
            beginScope();
            hoistFunctions(cls.methods(), scope); // try to bind method in scope, avoid duplicates
            cls.fields().forEach(this::resolve);  // try to bind field in same scope, avoid duplicates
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

::: important
## Die Auflösung der Member einer Klasse erfolgt **nicht lexikalisch**!

Wir haben den normalen lexikalischen Auflösemechanismus über die Scopes, quasi "nach oben" ("vertikal"). Das gilt für Variablennamen, Funktionsnamen, Klassennamen, ...
Bei Klassen haben wir im Methodenkörper ebenfalls diesen "vertikalen" Auflösemechanismus über die Scopes.

Die Member lösen wir aber nicht in den Scopes auf, sondern nur in der Klasse. Sobald wir mit L-Inherit auch Vererbung kennen, müssen wir hier entlang der Vererbungskette
auflösen. Dies ist ein zweiter Auflösestrang, der quasi "seitlich" ("horizontal") abläuft und nur die involvierten Klassen betrifft. Letztlich passiert das immer, wenn
wir eine `MemberAccessExpr(Expr receiver, String memberName)` haben: Den Receiver lösen wir normal *vertikal* über die Scopes auf, das Member dann über die gefundene Klasse *seitlich*.
:::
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

    public Map<ClassDecl, ClassValue> classValues = new IdentityHashMap<>();

    // ...
}
```

::: notes
Wir hatten bereits für `VarExpr` die Auflösung festgehalten: Welche `VarDecl` gehört dazu, und wieviele Schritte muss man in der Scope-Hierarchie nach oben gehen?

Nun brauchen wir das auch für `ThisExpr` und `ClassType`.

Für den Typechecker und Interpreter ist es wichtig, für eine `MemberAccessExpr` festhalten zu können, wohin der Member-Name aufgelöst wurde (Deklarationsknoten im AST). Dann muss diese Auflösung nicht immer wieder vorgenommen werden. Dies wird
normalerweise die `VarDecl` des Feldes oder die `FunDecl` einer Methode in einer Klasse sein. Der gefundene AST-Knoten reicht; eine Suchtiefe gibt es nicht, weil wir Member nicht lexikalisch auflösen.

Der Interpreter kann in den meisten Fällen über `varDecls`, `thisDecls` und `typeDecls` das korrekte Environment berechnen und dort die gewünschte Information abrufen oder hinterlegen. Es gibt leider einige wenige Fälle, wo dies nicht klappt. Insbesondere brauchen wir eine Zuordnung von (im Interpreter) verarbeiteten `ClassDecl`-Knoten im AST zu den daraus in L-Class neu erzeugten `ClassValue`-Werten im Environment. Dies werden wir noch in [L-Class: Laufzeit](03-runtime.md) genauer sehen.
:::



# Typprüfen der Klassendeklaration

::: notes
Im Typechecker für L-Class müssen wir nun die Typen für Klassen behandeln und prüfen.

In `check(stmt)` ergänzen wir einen neuen Fall für `ClassDecl`. Für diesen AST-Knoten müssen wir prüfen, ob die Typen der Felder auflösbar sind und ob wir nicht versehentlich als Feldtyp die aktuelle Klasse benutzt haben. Für die Methoden können wir einfach den bereits existierenden `check(FunDecl)` wiederverwenden. Zusätzlich brauchen wir später bei den Expressions die aktuelle Klasse, deshalb legen wir im Typechecker einen kleinen Stack an und pushen die aktuelle ClassDecl am Anfang auf den Stack und am Ende der Behandlung nehmen wir sie wieder herunter:
:::

```java
protected Deque<ClassDecl> classStack = new ArrayDeque<>();

@Override
protected void check(Stmt stmt) {
    switch (stmt) {
        case ClassDecl cls -> {
            classStack.push(cls); // for ThisExpr
            cls.fields().forEach(this::checkNonRecursiveField);
            cls.methods().forEach(this::check);
            classStack.pop();
        }

        default -> super.check(stmt);
    }
}
```

::: notes
::: tip
Wenn es ein `AssignStmt` gibt (etwa in Mini-C++), dann muss in `check(stmt)` die bereits seit L-Var existierende Behandlung ergänzt werden: In L-Var kannten wir nur Variablen (also `VarExpr`) als Zuweisungsziel, jetzt
kann das auch eine `MemberAccessExpr` sein, die zu einer `VarExpr` auflösen sollte (also ein Feld) - anderenfalls hätten wir beispielsweise eine Methode oder andere ungeeignete Elemente als Zuweisungsziel, was wir hier verhindern müssen.
:::
:::

# Typechecker: Prüfung der Klassentypen

::: notes
Ein Klassentyp ist eigentlich nur ein Wrapper um einen Namen (`String`). Im Nameresolver haben wir zu diesem Namen einen Deklarationsknoten
aufgelöst und im Sidetable `typeDecls` festgehalten. Jetzt müssen wir schauen, dass dieser Deklarationsknoten tatsächlich eine `ClassDecl` ist ...

Zusätzlich müssen wir im Typechecker zwei unterschiedliche `ClassType`-Knoten im AST vergleichen können. Es kann ja vorkommen, dass an unterschiedlichen Stellen
im Programm auf die selbe Klasse verwiesen wird, beispielsweise wenn zwei Variablen der Klasse `C` angelegt werden, gibt es im AST zwei verschiedene `ClassType("C")`-Knoten.
Bei der Namenauflösung wurde für beide ein Deklarationsknoten gefunden und im Sidetable `typeDecls` festgehalten - hoffentlich bei beiden dieselbe `ClassDecl` von `C` (das prüfen wir jetzt).

Dazu reicht es nicht, einfach die
gekapselten Strings zu vergleichen, sondern wir müssen das zugehörige `ClassDecl` finden und auf Objektgleichheit prüfen. Prinzipiell könnten wir
dazu über den Sidetable `typeDecls` gehen und für beide `ClassType`-Knoten jeweils die `ClassDecl` herausfischen und diese dann vergleichen. Das passiert leider relativ
oft, sodass es sich lohnt, beim Auflösen der `ClassType` ein neues Objekt anzulegen und dort die `ClassDecl` mit zu speichern.
:::

```java
public record ResolvedClassType(String name, ClassDecl declaration) implements Type {}
```

```java
@Override
protected Type check(Type syntaxType) {
    if (syntaxType instanceof ResolvedClassType) return syntaxType;

    if (syntaxType instanceof ClassType ct) {
        Stmt decl = sema.typeDecls.get(ct).decl();
        if (decl instanceof ClassDecl clsDecl) return new ResolvedClassType(clsDecl);
        throw new RuntimeExpeception("unresolved class type");
    }

    return super.check(syntaxType);
}

@Override
protected void sameType(Type expected, Type actual) {
    if (expected instanceof ResolvedClassType a && actual instanceof ResolvedClassType b) {
        if (a.declaration() != b.declaration())
            throw new RuntimeExpeception("mismatch in classdecl nodes");
        return;
    }
    if (expected instanceof ClassType || actual instanceof ClassType)
        throw new RuntimeExpeception("(internal) unresolved class type in comparison");
    super.sameType(expected, actual);
}
```

::: notes
**Anmerkung**: Den `ResolvedClassType` nutzen wir aber nur intern im Typechecker für die Typprüfungen.
:::


# Typprüfen der neuen Expressions

::: notes
Wir haben drei neue Expression in L-Class: `ThisExpr`, `ObjExpr` und `MemberAccessExpr`. Die ersten beiden
sind relativ einfach in der Typprüfung:

Eine `ThisExpr` kapselt nichts. Aber wir müssen prüfen, ob wir aktuell in einer Klasse und in einer Methode sind - d.h.
der neue Klassenstack `classStack` und der in L-Fun angelegte Funktionsstack `funStack` dürfen beide nicht leer sein. Zusätzlich muss die
aktuell oben im Klassenstack liegende `ClassDecl` exakt die sein, die der Nameresolver für diesen `ThisExpr`-Knoten im Sidetable `thisDecls`
abgelegt hat. (Dies sollte an sich, wenn wir im Nameresolver keinen Fehler gemacht haben, automatisch gelten.)

Eine `ObjExpr(ClassType klass, List<FieldInit> fields)` hat einen `ClassType`. Den lösen wir über `check(klass)` auf und
bekommen ein `ResolvedClassType` mit dem zugehörigen `ClassDecl`-Knoten. Darin haben wir die Liste der in der Klasse
deklarierten Felder samt ihrer Typen - jetzt müssen wir nur noch die Liste `fields` (die Initialisierungsausdrücke) durchgehen und schauen, (a) dass in `fields`
kein Name mehrfach vorkommt, (b) dass die Namen den Feldnamen entsprechend, und (c) dass schließlich die Typen der Init-Ausdrücke
(per `check()` auswerten) den deklarierten Feldtypen entspricht.

Die `MemberAccessExpr` ist dagegen interessanter:
:::

```java
    // TypeCheckerLclass, check(expr): MemberAccessExpr(Expr receiver, String memberName)
    case MemberAccessExpr mae -> {
        ClassDecl staticClass = lookupClass(mae.receiver());
        Stmt member = lookupMember(staticClass, mae.memberName());
        sema.memberDecls.put(mae, member);

        yield switch (member) {
            case VarDecl field -> check(field.type()); // obj.x & obj.x=42;
            case FunDecl method -> checkMethodAccess(mae, method, staticClass); // obj.m()
            default -> throw new RuntimeException("(internal) unsupported member");
        };
    }
```

```java
protected Type checkMethodAccess(MemberAccessExpr mae, FunDecl method, ClassDecl staticClass) {
    return funTypeFor(method);
}
```

::: notes
Wir haben drei verschiedene Stellen, wo uns eine `MemberAccessExpr` begegnen kann: (a) lesend in einem Ausdruck, (b) schreibend als Ziel in einer Zuweisung, und (c) als Methodenaufruf.
Zusätzlich ist der "Receiver" der `MemberAccessExpr` eine Expression, die wir sich zu einer Klasse (`ClassDecl`) auflösen lassen muss: `check(receiver)` liefert
den `ResolvedClassType` mit der verpackten `ClassDecl`. Die ist oben im Beispiel in der Methode `lookupClass()` verpackt.

Dann müssen wir das Member mit dem angegebenen Namen in der Klasse suchen. Die `ClassDecl` hat eine `List<VarDecl>` mit Feldern und eine `List<FunDecl>` mit Methoden. Wir hatten bereits
geprüft, dass keine Membernamen mehrfach vorkommen, d.h. wir können jetzt einfach nacheinander durch die Liste der Felder und dann durch die Liste der Methoden gehen und nach dem Namen suchen.
Das ist in die Methode `lookupMember()` verpackt. Das Ergebis ist der Deklarationsknoten im AST des gefundenen Members, also eine `VarDecl` bei einem Feld bzw. eine `FunDecl` bei einer Methode.
Dieses Ergebnis legen wir im neuen Sidetable `memberDecls` für ab, damit wir später diese Auflösung nicht erneut machen müssen.

::: tip
Die drei Methoden `lookupClass()`, `lookupMember()` und `checkMethodAccess()` sind mit Blick auf die nächste Sprachstufe L-Inherit bereits als Hilfsmethoden ausgelagert. Damit ersparen wir uns später das Refactoring - wenn nämlich Vererbung
im Spiel ist, ist die Auflösung der Klasse und der Member etwas komplexer als hier in L-Class. Wir können die beiden Methoden in L-Inherit dann einfach überschreiben und haben damit automatisch die neue Funktionalität und müssen den `case` nicht noch einmal wiederholen.
:::

Unsere Member sind entweder ein Feld (`VarDecl`) oder eine Methode (`FunDecl`). Zum Fortsetzen der Typprüfung müssen wir bei einem Feld noch den Typ des Feldes prüfen und zurückgeben, d.h. bei einem `ClassType` prüfen wir, ob der Name tatsächlich zu einer Klasse gehört. Bei einer Methode müssen wir in L-Class die Typen der Methodenparameter sowie den Rückgabetyp prüfen und ein passendes `FunType` als Rückgabe erzeugen. Da eine Methode einfach eine Funktion ist, nutzen wir die bereits in L-Fun definierte Hilfsfunktion:


```java
protected FunType funTypeFor(FunDecl fn) {
    return new FunType(fn.params().stream().map(VarDecl::type).map(this::check).toList(),
                       check(fn.type()));
}
```

**Anmerkung**: In L-Fun hatten wir diesen Schnipsel direkt in einem `case` im Typechecker drin, für die Wiederverwendung lagern wir es dort in eine Hilfsmethode aus (kleines Refactoring).

Damit haben wir den Typ des Members (für einen Feldzugriff und einen Methodenzugriff) bestimmt und zurückgeliefert.

In Lispy haben wir glücklicherweise keine Zuweisungen. Aber falls es Zuweisungen in der Sprache gäbe, müsste `check(stmt)` der `case` für das `AssignStmt` ergänzt
werden und den dann in L-Var implementierten Basisfall (linke Seite der Zuweisung ist eine Variable) ergänzen: Wenn auf der linken Seite der Zuweisung eine `MemberAccessExpr` auftaucht, sollte
im Sidetable `memberDecls` zu dieser `MemberAccessExpr` besser ein `VarDecl` gespeichert sein! Sonst würden wir versuchen, einer Funktion etwas zuzuweisen, in C++ etwa so `obj.m() = 7;` (autsch!).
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
In [@Nystrom2021] kann man in Kapitel 12 "Classes" nachlesen. Wir werden allerdings einige Stellen etwas anders handhaben als im Buch.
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
