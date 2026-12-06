# Handout

## Handout Woche 7: Strings und Objekte mit Verhalten

Letzte Woche haben Sie Ihre ersten Objekte erstellt: einen `Point`, der nur Daten enthielt, während alle Operationen als `static`-Methoden in einer anderen Klasse lagen. Diese Woche arbeiten Sie mit der meistgenutzten Klasse in Java, **`String`**, und verlagern anschließend Operationen *in* Ihre eigenen Klassen: **Instanzmethoden**, **Konstruktoren** und **`private`-Attribute**.

### Vorgeschlagener Ablauf für zwei Termine

| Termin | Zeit | Inhalt |
| --- | --- | --- |
| 1 | 0-10 min | Strings sind Objekte; `length`, `charAt`, Schleifen über Zeichen |
| 1 | 10-20 min | `substring`, `indexOf`, `contains`, Groß-/Kleinschreibung, `trim`, `split` |
| 1 | 20-25 min | Strings vergleichen: `equals` vs. `==`; Unveränderlichkeit |
| 1 | 25-40 min | Übungen 1.1-1.6 |
| 1 | 40-45 min | `StringBuilder`; häufige Fehler |
| 2 | 0-10 min | Von `static`-Hilfsmethoden zu Instanzmethoden; `this` |
| 2 | 10-20 min | Konstruktoren; Überladen; `createPoint` ersetzen |
| 2 | 20-28 min | Kapselung: `private`-Attribute, Getter, Setter, Validierung |
| 2 | 28-42 min | Übungen 2.1-2.5 |
| 2 | 42-45 min | `toString` und Ausblick auf Woche 8 |

***

## Termin 1: Strings

### 1. Strings sind Objekte

Ein `String` ist eine Folge von Zeichen. Strings sind so verbreitet, dass Java ihnen eine eigene Literal-Syntax gibt, aber eine `String`-Variable ist eine **Referenz**, genau wie ein Array oder ein `Point`:

```java
String name = "Ada";
```

```text
name o---> "Ada"
```

Anders als `Point` bringt ein `String` viele nützliche **Methoden** mit. Eine Methode rufen Sie auf einem Objekt mit einem Punkt auf: `name.length()`.

### 2. Länge und Zeichen

```java
String word = "Java";
System.out.println(word.length());   // 4
System.out.println(word.charAt(0));  // J
System.out.println(word.charAt(3));  // a
```

- Indizes beginnen bei `0`, genau wie bei Arrays. Gültige Indizes sind `0` bis `length() - 1`.
- `length()` ist eine **Methode** mit Klammern. Bei Arrays ist `length` ein Attribut ohne Klammern. Eine Verwechslung führt zu einem Compilerfehler.
- `charAt` liefert ein `char`, keinen `String`. Ein `char`-Literal verwendet einfache Anführungszeichen: `'J'`.
- `word.charAt(4)` stürzt mit einer `StringIndexOutOfBoundsException` ab.

Die Schleife über alle Zeichen folgt dem bekannten Muster:

```java
static int countVowels(String s) {
    int count = 0;
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        if (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u') {
            count++;
        }
    }
    return count;
}
```

`char`-Werte werden mit `==` verglichen, da `char` ein primitiver Typ ist. Nützliche Hilfsmethoden finden sich in der Klasse `Character`:

```java
Character.isDigit('7')        // true
Character.isLetter('x')       // true
Character.isUpperCase('Q')    // true
Character.toLowerCase('Q')    // 'q'
```

### 3. Suchen und Herausschneiden

```java
String s = "programming";

s.indexOf('g')          // 3   (erste Position, oder -1, falls nicht gefunden)
s.lastIndexOf('g')      // 10
s.indexOf("gram")       // 3
s.contains("gram")      // true
s.startsWith("pro")     // true
s.endsWith("ing")       // true

s.substring(3)          // "gramming"  (von Index 3 bis zum Ende)
s.substring(3, 7)       // "gram"      (von 3 bis ausschließlich 7)
```

`substring(begin, end)` schließt `begin` ein und `end` aus, genau wie eine Schleife `for (int i = begin; i < end; i++)`. Die Länge des Ergebnisses ist `end - begin`.

Eine typische Kombination: eine E-Mail-Adresse am `@` aufteilen.

```java
String email = "ada@example.org";
int at = email.indexOf('@');
String user = email.substring(0, at);      // "ada"
String domain = email.substring(at + 1);   // "example.org"
```

### 4. Strings umwandeln

```java
"Hello".toUpperCase()          // "HELLO"
"Hello".toLowerCase()          // "hello"
"  hi  ".trim()                // "hi"
"a-b-c".replace('-', '+')      // "a+b+c"
"ab".repeat(3)                 // "ababab"
"".isEmpty()                   // true
"   ".isBlank()                // true
```

`split` zerlegt einen String in ein Array von Teilen:

```java
String line = "Ada,36,London";
String[] parts = line.split(",");
// parts[0] = "Ada", parts[1] = "36", parts[2] = "London"
int age = Integer.parseInt(parts[1]);   // 36
```

`Integer.parseInt` und `Double.parseDouble` wandeln Text in Zahlen um. Eine Zeile einlesen, aufteilen und die Teile parsen ist der Standardweg, um strukturierte Eingaben zu verarbeiten.

### 5. Strings sind unveränderlich

Keine Methode verändert einen `String`. Jede „verändernde“ Methode liefert einen **neuen** String:

```java
String s = "hello";
s.toUpperCase();            // Ergebnis wird verworfen
System.out.println(s);      // hello

s = s.toUpperCase();        // Ergebnis behalten
System.out.println(s);      // HELLO
```

Das ist der häufigste Fehler im Umgang mit Strings: eine Methode aufrufen und vergessen, das Ergebnis zu verwenden.

### 6. Strings vergleichen: `equals`, nicht `==`

Erinnerung an Woche 6: `==` vergleicht bei Referenzen **Adressen**, nicht Inhalte.

```java
Scanner in = new Scanner(System.in);
String answer = in.next();          // Benutzer tippt: yes

answer == "yes"                     // kann false sein!
answer.equals("yes")                // true
answer.equalsIgnoreCase("YES")      // true
```

`==` scheint bei Strings manchmal zu funktionieren, weil Java identische Literale wiederverwendet. Verlassen Sie sich nicht darauf. **Vergleichen Sie Strings immer mit `equals`.**

Für die alphabetische Reihenfolge verwenden Sie `compareTo`:

```java
"apple".compareTo("banana")   // negativ: "apple" kommt zuerst
"pear".compareTo("pear")      // 0: gleich
"pear".compareTo("fig")       // positiv: "pear" kommt später
```

### 7. Strings zusammenbauen: `+` und `StringBuilder`

Verkettung mit `+` ist für wenige Teile in Ordnung. In einer Schleife entsteht dabei aber in jedem Durchlauf ein neuer String. `StringBuilder` ist ein *veränderlicher* String-Puffer:

```java
static String reverse(String s) {
    StringBuilder sb = new StringBuilder();
    for (int i = s.length() - 1; i >= 0; i--) {
        sb.append(s.charAt(i));
    }
    return sb.toString();
}
```

`StringBuilder` bietet außerdem `sb.reverse()`, `sb.insert(0, "x")` und `sb.length()`. Rufen Sie am Ende `toString()` auf, um einen normalen `String` zu erhalten.

### 8. Häufige Fehler

| Fehler | Auswirkung |
| --- | --- |
| `s.length` bei einem String | Compilerfehler: `length()` ist eine Methode |
| `a.length()` bei einem Array | Compilerfehler: `length` ist ein Attribut |
| `s == "yes"` | Vergleicht Referenzen; kann bei gleichem Text `false` sein |
| `s.toUpperCase();` ohne Zuweisung | `s` bleibt unverändert |
| `s.substring(2, 5)` und 4 Zeichen erwarten | Endindex ist ausgeschlossen: 3 Zeichen |
| `s.charAt(s.length())` | `StringIndexOutOfBoundsException` |
| `'a' + 'b'` und `"ab"` erwarten | Ergebnis ist der `int` 195; `char` + `char` ist Arithmetik |

***

## Termin 2: Objekte mit Verhalten

### 1. Von `static`-Hilfsmethoden zu Instanzmethoden

Letzte Woche enthielt `Point` nur Daten, und die Operationen lagen woanders:

```java
static double distance(Point a, Point b) { ... }

distance(p, q);
```

Strings zeigen einen anderen Stil: Die Operation gehört zum Objekt, `word.length()`. Ihre eigenen Klassen können Sie genauso schreiben. Eine **Instanzmethode** ist eine Methode ohne `static`, die innerhalb der Klasse deklariert wird:

```java
public class Point {
    int x;
    int y;

    double distanceTo(Point other) {
        int dx = x - other.x;
        int dy = y - other.y;
        return Math.sqrt(dx * dx + dy * dy);
    }

    void move(int dx, int dy) {
        x = x + dx;
        y = y + dy;
    }
}
```

```java
p.distanceTo(q);    // Abstand von p zu q
p.move(1, 2);       // verändert p
```

Innerhalb einer Instanzmethode bedeuten `x` und `y` „die Attribute des Objekts, auf dem die Methode aufgerufen wurde“. Bei `p.move(1, 2)` ist das Objekt `p`; bei `q.move(1, 2)` ist es `q`.

| `static`-Methode | Instanzmethode |
| --- | --- |
| `static double distance(Point a, Point b)` | `double distanceTo(Point other)` |
| Aufruf als `distance(p, q)` | Aufruf als `p.distanceTo(q)` |
| Hat kein „aktuelles“ Objekt | Arbeitet auf dem Objekt vor dem Punkt |

### 2. `this`

`this` ist eine Referenz auf das aktuelle Objekt. Sie brauchen es, wenn ein Parameter denselben Namen wie ein Attribut hat:

```java
void setX(int x) {
    this.x = x;   // Attribut x = Parameter x
}
```

Ohne `this` weist `x = x;` den Parameter sich selbst zu, und das Attribut bleibt unverändert. Der Compiler beschwert sich nicht.

### 3. Konstruktoren

Ein **Konstruktor** initialisiert ein neues Objekt. Er hat denselben Namen wie die Klasse und keinen Rückgabetyp, nicht einmal `void`:

```java
public class Point {
    int x;
    int y;

    Point(int x, int y) {
        this.x = x;
        this.y = y;
    }
}
```

```java
Point p = new Point(3, 4);   // ersetzt createPoint(3, 4) aus Woche 6
```

Wichtige Regeln:

- Schreiben Sie **keinen** Konstruktor, stellt Java einen unsichtbaren leeren bereit, sodass `new Point()` funktioniert.
- Sobald Sie **irgendeinen** Konstruktor schreiben, verschwindet dieser leere. `new Point()` ist dann ein Compilerfehler, es sei denn, Sie schreiben ihn zusätzlich.
- Eine Klasse kann mehrere Konstruktoren mit unterschiedlichen Parameterlisten haben (**Überladen**). Ein Konstruktor kann einen anderen mit `this(...)` aufrufen:

```java
Point() {
    this(0, 0);   // der Ursprung
}
```

### 4. Kapselung: `private`-Attribute

Bisher kann jeder `p.x = -999;` schreiben. Oft muss eine Klasse ihre Daten schützen. Betrachten Sie ein Bankkonto:

```java
public class Account {
    private String owner;
    private int balance;   // in Cent, niemals negativ

    public Account(String owner) {
        this.owner = owner;
        this.balance = 0;
    }

    public int getBalance() {
        return balance;
    }

    public String getOwner() {
        return owner;
    }

    public void deposit(int amount) {
        if (amount > 0) {
            balance = balance + amount;
        }
    }

    public boolean withdraw(int amount) {
        if (amount <= 0 || amount > balance) {
            return false;
        }
        balance = balance - amount;
        return true;
    }
}
```

- `private`-Attribute sind nur innerhalb der Klasse sichtbar. `acc.balance = -5;` in einer anderen Klasse ist ein Compilerfehler.
- **Getter** (`getBalance`) erlauben lesenden Zugriff. **Setter** oder andere Methoden (`deposit`) erlauben kontrollierten schreibenden Zugriff.
- Die Regel „der Kontostand ist niemals negativ“ ist eine **Invariante**: eine Bedingung, die für jedes Objekt zu jeder Zeit gilt. Da nur die eigenen Methoden der Klasse `balance` ändern können, kann die Klasse sie garantieren.

Nicht jedes Attribut braucht einen Setter. `owner` hat keinen und kann sich daher nach der Erzeugung nicht mehr ändern. In Woche 9 lernen Sie, ungültige Werte mit Exceptions deutlich abzulehnen, statt sie stillschweigend zu ignorieren.

### 5. `toString`

Die Ausgabe eines Objekts liefert etwas wie `Point@1b6d3586`. Hat die Klasse eine Methode `public String toString()`, verwendet Java diese automatisch:

```java
public String toString() {
    return "(" + x + ", " + y + ")";
}
```

```java
Point p = new Point(3, 4);
System.out.println(p);            // (3, 4)
String s = "p = " + p;            // "p = (3, 4)"
```

`toString` **liefert** den Text zurück; es gibt ihn nicht aus. So bleibt die Regel aus Woche 6 erhalten: in Methoden rechnen, in `main` ausgeben.

### 6. Ein vollständiges Beispiel

```java
public class Rectangle {
    private int width;
    private int height;

    public Rectangle(int width, int height) {
        this.width = width;
        this.height = height;
    }

    public int area() {
        return width * height;
    }

    public boolean isSquare() {
        return width == height;
    }

    public void scale(int factor) {
        width = width * factor;
        height = height * factor;
    }

    public String toString() {
        return width + "x" + height;
    }
}
```

```java
public class RectangleDemo {
    public static void main(String[] args) {
        Rectangle r = new Rectangle(3, 4);
        System.out.println(r + " area " + r.area());   // 3x4 area 12
        r.scale(2);
        System.out.println(r + " area " + r.area());   // 6x8 area 48
        System.out.println(r.isSquare());              // false
    }
}
```

### 7. Ausblick

Ein einzelnes Objekt reicht für echte Programme nicht aus. Nächste Woche speichern Sie viele Objekte in einer `ArrayList`, die bei Bedarf wächst, und lernen, wie verschiedene Klassen ein gemeinsames **Interface** teilen können.

### 8. Häufige Fehler

| Fehler | Auswirkung |
| --- | --- |
| `void Point(int x, int y)` | Kein Konstruktor, sondern eine Methode namens `Point` |
| `x = x;` in einem Konstruktor | Attribut bleibt `0`; verwenden Sie `this.x = x;` |
| `Point(int x, int y)` schreiben und dann `new Point()` aufrufen | Compilerfehler: kein leerer Konstruktor |
| Instanzmethode aus `static main` ohne Objekt aufrufen | Compilerfehler: „non-static method cannot be referenced from a static context“ |
| `toString`, das ausgibt statt zurückzuliefern | Ausgabe erscheint an der falschen Stelle; `println(p)` gibt den Text `null` aus |
| Öffentliche Attribute „aus Bequemlichkeit“ | Beliebiger Code kann die Invarianten verletzen |

### 9. Kurzreferenz

```java
s.length()  s.charAt(i)  s.isEmpty()
s.indexOf(c)  s.contains(t)  s.startsWith(t)  s.endsWith(t)
s.substring(b)  s.substring(b, e)   // e ausgeschlossen
s.toUpperCase()  s.toLowerCase()  s.trim()  s.replace(a, b)
s.split(",")                         // String[]
s.equals(t)  s.equalsIgnoreCase(t)  s.compareTo(t)
Integer.parseInt(s)  Double.parseDouble(s)

StringBuilder sb = new StringBuilder();
sb.append(x);  sb.reverse();  sb.toString();

class Point {
    private int x, y;                       // Attribute
    Point(int x, int y) { this.x = x; this.y = y; }   // Konstruktor
    int getX() { return x; }                // Getter
    void move(int dx, int dy) { ... }       // Instanzmethode
    public String toString() { return ...; }
}
Point p = new Point(3, 4);
p.move(1, 1);
System.out.println(p);
```
