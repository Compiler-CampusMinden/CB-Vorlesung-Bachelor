---
author: Carsten Gips (HSBI)
title: "L-Class: Laufzeit"
---

::: tldr
TODO: anpassen

Builtin-Funktionen wie `print` können in Lispy aufgerufen werden, obwohl ihre
Definition nicht im Quelltext und damit nicht im AST steht. Trotzdem benötigen
Nameresolver und Typechecker einen sichtbaren Namen und eine Funktionssignatur. Der
Interpreter benötigt dagegen einen ausführbaren Funktionswert.

Eine `BuiltinFunDef` hält Namen, Parametertypen, Rückgabetyp und die in Java
geschriebene Implementierung zusammen. Für die statische Analyse erzeugen wir daraus
eine künstliche `FunDecl` und binden sie vor der Namensauflösung im globalen Scope.
Sie dient als Signatur für Aufrufe; ihr leerer Funktionskörper wird nicht wie eine
normale Funktionsdefinition analysiert. Für die Laufzeit legen wir die
Implementierung als `NativeFunVal` im globalen Environment ab. Dadurch kann der
Interpreter den Wert mit der vom Nameresolver ermittelten Tiefe erreichen.

Beim Aufruf wertet der Interpreter zuerst den Callee und die Argumente aus. Ein
`FunVal` wird wie bisher mit Funktions-Environments und Lispy-Statements ausgeführt;
bei einem `NativeFunVal` ruft er unmittelbar dessen Java-Methode `apply()` auf. Das
Prelude richtet beide Einträge vor Analyse und Ausführung ein. In der gezeigten
einfachen Variante haben Builtins keine Defaultparameter. Die deklarierte Signatur
ist ein Vertrag, den die native Implementierung einhalten muss.
:::




# Definition von Klassen

Erinnerung: `ClassDecl(String name, List<VarDecl> fields, List<FunDecl> methods)`, plus Code-Beispiel

Erinnerung: `ClassType(String name)`, plus Code-Beispiel


# Modellierung von Klassen zur Laufzeit

```java
public interface ClassValue extends Value {
    Map<String, VarDecl> fields();
    Map<String, Callable> methods();
}


public record ClassVal(Map<String, VarDecl> fields, Map<String, Callable> methods)
    implements ClassValue {}

```

```java
public interface InstanceValue extends Value {
    ClassValue klass();
    Map<String, Value> fields();
}


public record InstanceVal(ClassValue klass, Map<String, Value> fields)
    implements InstanceValue {}
```

::: notes

Der Code im Interpreter wird deutlich lesbarer, wenn man den beiden neuen Record-Klassen noch jeweils einen Concenvience-Konstruktor mitgibt:

```java
    // record ClassVal
    public ClassVal() { this(new HashMap<>(), new HashMap<>()); }

    // record InstanceVal
    public InstanceVal(ClassValue klass) { this(klass, new HashMap<>()); }
```


:::

Mechanismus, Bild

# Interpretieren der Klassendefinition

```java
@Override
protected void exec(Stmt stmt) {
    switch (stmt) {
        case ClassDecl cls -> {
            ClassValue klass = makeClassVal(cls, new ClassVal());
            env.define(cls.name(), klass);
            sema.classValues.put(cls, klass);
        }
        default -> super.exec(stmt);
    }
}
```

```java
protected ClassValue makeClassVal(ClassDecl cls, ClassValue klass) {
    for (var field : cls.fields()) klass.fields().put(field.name(), field);
    for (var md : cls.methods()) {
        FunVal methodFn = new FunVal(md.params(), md.body(), env);
        klass.methods().put(md.name(), methodFn);
    }
    return klass;
}
```

# Anlegen neuer Objekte


```java
@Override
protected Value defaultFor(Type type) {
    if (type instanceof ClassType ct) {
        var res = sema.typeDecls.get(ct);
        ClassValue klass = sema.classValues.get((ClassDecl) res.decl());
        return createInstance(klass);
    }
    return super.defaultFor(type);
}

protected InstanceValue createInstance(ClassValue klass) {
    return initFields(new InstanceVal(klass));
}

protected InstanceValue initFields(InstanceValue instance) {
    for (var field : instance.klass().fields().values())
        instance.fields().put(field.name(), defaultFor(field.type()));
    return instance;
}
```

::: notes

```java
protected Value eval(Expr expr) {
    return switch (expr) {
        case ObjExpr(var klass, var fields) -> {
            InstanceValue instance = (InstanceValue) defaultFor(klass);
            for (FieldInit f : fields) instance.fields().put(f.fieldName(), copyValue(eval(f.value())));
            yield instance;
        }
        // ...
    }
}
```
:::


# Zugriff auf Member

```java
@Override
protected Value eval(Expr expr) {
    return switch (expr) {
        case ThisExpr e -> {
            int depth = sema.thisDecls.get(e).depth();
            yield env.get("this", depth);
        }

        case MemberAccessExpr mae -> {
            InstanceValue instance = (InstanceValue) eval(mae.receiver());
            yield switch (sema.memberDecls.get(mae)) {
                case VarDecl _ -> instance.fields().get(mae.memberName()); // obj.x
                case FunDecl _ -> createBoundMethod(instance, mae.memberName(),
                                                    sema.staticTargets.get(mae)); // obj.m()
                default -> throw new RuntimeExpeception("(internal) unresolved member");
            };
        }

        default -> super.eval(expr);
    };
}
```

::: notes
::: tip
Für das **Schreiben in Felder** reicht der gezeigte Mechanismus nicht. In L-Var wurde für Mini-C++ ein `AssignStmt`
eingeführt, welches auf der linken Seite eine `VarExpr` hatte. In L-Class muss man in `exec(stmt)` einen weiteren
`case` für `AssignStmt` ergänzen, wo man eine `MemberAccessExpr(Expr receiver, String memberName)` auf der linken Seite erlaubt...

Wie schon in L-Var wertet man zunächst die rechte Seite der Zuweisung zu einem Wert aus. Dann evaluiert man den
Receiver der `MemberAccessExpr` und hat damit Zugriff auf das zugehörige `InstanceVal`, welches in den
Environments gespeichert ist. Dann kann man auf diesem `InstanceVal` das in der `MemberAccessExpr` bezeichnete
Feld `memberName` mit dem zuvor berechneten Wert aktualisieren. Der Wert landet also **nicht** in den Environments, sondern
im durch die `MemberAccessExpr` bezeichneten `InstanceVal` (welches selbst als Wert in einem Environment gespeichert ist).
:::
:::


# Aufruf von Methoden: Gebundene Methoden und "self"

::: notes
Bei `eval(expr)` wurde für `MemberAccessExpr` der Receiver ausgewertet und das dadurch bezeichnete `InstanceVal` aus
den Environments geholt. Wenn das dort gefundene Member ein `VarDecl` ist, dann haben wir ein Feld vorliegen (der Fall war oben
bereits abschließend modelliert). Wenn das im `InstanceVal` gefundene Member ein `FunDecl` ist, dann haben wir eine Methode.
Oben wurde in diesem Fall zurückgeliefert:

```java
    case FunDecl _ -> createBoundMethod(instance, mae.memberName(), sema.staticTargets.get(mae)); // obj.m()
```

Dies müssen wir noch genauer anschauen.
:::

```java
protected Callable createBoundMethod(InstanceValue self, String name, ClassDecl staticTarget) {
    Callable method = lookupMethod(self, name, staticTarget);
    if (method instanceof FunVal(var params, var body, var closureEnv)) {
        Env methodEnv = new Env(closureEnv);
        methodEnv.define("this", self);
        return new FunVal(params, body, methodEnv);
    }
    throw new RuntimeExpeception("(internal) unsupported method type");
}

protected Callable lookupMethod(InstanceValue receiver, String name, ClassDecl staticTarget) {
    return receiver.klass().methods().get(name);
}
```

::: notes



::: tip
Das ist im Prinzip ähnlich zum Mechanismus mit "self" in Python!

Zur Erinnerung: In Python haben alle Methoden als ersten Parameter immer eine Referenz auf das Objekt. In der Regel wird dieser Parameter `self` genannt (ist aber
prinzipiell frei wählbar). Wenn man eine Methode auf einem Objekt aufruft, gibt man diesen Parameter als User nicht mit - der Interpreter holt die Methode als normale Funktion aus der Klasse
und interpretiert sie, indem er als zusätzlichen ersten Parameter das Objekt mit übergibt.

Wir übergeben das Objekt nicht und ersparen uns damit die Verwirrung um diesen virtuellen ersten Parameter. Stattdessen erzeugen wir aus der Methode eine neue Funktion, indem wir unter das
Closure-Environment der Methode ein neues Environment hängen und dort `this` an das Objekt binden. Dieses neue `this`-Environment wird als Closure-Environment für die aus der Methode erzeugten Funktion
genutzt. Bei der Interpretation dieser neuen Funktion gehen dann alle Verweise auf `this` in das `this`-Environment und finden dort das gebundene Objekt - die Funktion greift über diesen Weg auf die
Felder des Objekts zu ...
:::
:::


# Call-by-Value Semantik

::: notes
Wir haben für Lispy die Entscheidung getroffen, dass wir analog zu C++ eine Call-by-Value-Semantik haben. Das bedeutet,
dass bei Übergaben von Werten diese stets kopiert werden. Beispielsweise betrifft das die Übergaben von Argumenten an
eine Funktion, die Rückgabe von Werten aus einer Funktion, die Zuweisung ...

Bisher hatten wir nur einfache eingebaute Werte wie `IntVal`, die durch die verwendeten Record-Klassen in Java von sich
aus immutable sind. Jetzt hantieren wir aber mit Objekten, die über `InstanceVal` repräsentiert sind, und die eigene Felder
über eine Map haben. Deshalb müssen wir noch einmal zurückgehen und in den Interpretern für L-Var, L-Fun und jetzt L-Class
die Copy-Semantik mit einbauen.
:::

```java
// InterpreterLvar
protected Value copyValue(Value value) {
    return value; // primitive values are records, nothing to do here
}
```

```java
    // InterpreterLvar, exec(stmt)
    case VarDecl(var name, var type, var init) -> {
        Value i = init.map(this::eval).map(this::copyValue).orElseGet(() -> defaultFor(type));
        env.define(name, i);
    }

    // InterpreterLfun, eval(expr)
    case CallExpr(var callee, var args) -> {
        var fn = eval(callee);

        // call-by-value semantics
        List<Value> as = args.stream().map(this::eval).map(this::copyValue).toList();

        yield switch (fn) {
            case FunVal f -> apply(f, as);
            case NativeFunVal nf -> copyValue(nf.apply(as));  // native fun has no return with copy-semantics
        default -> throw new RuntimeExpeception("(internal) expected function");
    };


```

```java
// InterpreterLclass
@Override
protected Value copyValue(Value value) {
    if (value instanceof InstanceVal(var klass, var fields))
        return new InstanceVal(klass, copyFields(fields));
    return super.copyValue(value);
}

protected Map<String, Value> copyFields(Map<String, Value> fields) {
    var fieldCopy = new HashMap<>(fields);
    fieldCopy.replaceAll((key, fieldValue) -> copyValue(fieldValue));
    return fieldCopy;
}
```
::: notes
Wenn in der Sprache eine Zuweisung existiert, muss das entsprechend dort auch nachgezogen werden.
:::










# Wrap-up
TODO: anpassen


-   **Repräsentation** über `BuiltinFunDef`
-   **Builtin-Aufruf im AST**: `CallExpr(VarExpr("print"), ...)`
    `\newline`{=tex}(ohne Funktionsdefinition im Quelltext!)
-   **Statische Analyse**: Künstliche `FunDecl` macht Name und Signatur im globalen
    Scope bekannt
-   **Laufzeit**: `NativeFunVal` stellt Java-Implementierung im globalen Environment
    bereit
    -   `FunVal` führt Lispy-Code aus
    -   `NativeFunVal` verarbeitet ausgewertete Argumentwerte direkt
-   **Prelude:** Beide globale Einträge **vor Analyse und Ausführung** aus selber
    `BuiltinFunDef`

::: readings
In [@Nystrom2021] kann man in Kapitel 12 "Classes" nachlesen. Wir werden allerdings einige Stellen etwas anders handhaben als im Buch.
:::

::: outcomes
TODO: anpassen

-   k2: Ich kann erklären, warum ein Builtin sowohl einen Eintrag im globalen Scope
    als auch einen Wert im globalen Environment benötigt.
-   k2: Ich kann die Aufgaben von `BuiltinFunDef`, künstlicher `FunDecl` und
    `NativeFunVal` voneinander abgrenzen.
-   k3: Ich kann aus Name, Parametertypen und Rückgabetyp einer Builtin-Funktion
    eine passende künstliche `FunDecl` ableiten.
-   k3: Ich kann eine Builtin-Funktion im Prelude für semantische Analyse und
    Ausführung registrieren.
-   k3: Ich kann für einen gegebenen `CallExpr` beschreiben, ob der Interpreter
    `FunVal` oder `NativeFunVal` ausführt und welche Argumentwerte übergeben werden.
-   k4: Ich kann bei einer fehlerhaften Prelude-Einbindung prüfen, ob Signatur,
    Laufzeitwert und globale Bindungen zusammenpassen.
:::

::: challenges
TODO: anpassen

**Wo fehlt `print()`?**

Betrachten Sie die folgenden drei Varianten der oben gezeigten L-Fun-Pipeline:

1.  `print()` wird nur im globalen Scope gebunden.
2.  `print()` wird nur im globalen Environment definiert.
3.  `print()` wird in beiden Strukturen eingetragen.

Notieren Sie für `(print 42)`, welche Variante funktioniert und an welcher Stelle
die anderen scheitern: Namensauflösung, Typprüfung oder Ausführung.

**Ein zweites Builtin entwerfen**

Skizzieren Sie eine `BuiltinFunDef` `SQUARE` mit der Signatur `square : int -> int`,
die das Quadrat ihres Arguments zurückgibt.

Stellen Sie die beiden Einträge, die `preloadFun(SQUARE)` erzeugt, dar. Was sollte
der Typechecker bei `(square 3)` und `(square (print 3))` feststellen?

**Doppelte Bedeutung von print()**

Betrachten Sie das folgende Lispy-L-Fun-Programm:

``` clojure
(defn print ((x:int)) : int
  (return x))
(print 42)
```

Was passiert bei der Verarbeitung in unserer L-Fun-Pipeline und warum und wann?
:::
