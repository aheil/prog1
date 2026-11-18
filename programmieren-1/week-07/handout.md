# Handout

## Week 7 Handout: Strings and Objects with Behaviour

Last week you created your first objects: a `Point` that only held data, with all operations as `static` methods in another class. This week you work with the most-used class in Java, **`String`**, and then move operations *into* your own classes: **instance methods**, **constructors**, and **`private` fields**.

### Suggested two-session sequence

| Session | Time | Content |
| --- | --- | --- |
| 1 | 0-10 min | Strings are objects; `length`, `charAt`, looping over characters |
| 1 | 10-20 min | `substring`, `indexOf`, `contains`, case conversion, `trim`, `split` |
| 1 | 20-25 min | Comparing strings: `equals` vs `==`; immutability |
| 1 | 25-40 min | Exercises 1.1-1.6 |
| 1 | 40-45 min | `StringBuilder`; common mistakes |
| 2 | 0-10 min | From `static` helpers to instance methods; `this` |
| 2 | 10-20 min | Constructors; overloading; replacing `createPoint` |
| 2 | 20-28 min | Encapsulation: `private` fields, getters, setters, validation |
| 2 | 28-42 min | Exercises 2.1-2.5 |
| 2 | 42-45 min | `toString` and outlook to week 8 |

***

## Session 1: Strings

### 1. Strings are objects

A `String` is a sequence of characters. Strings are so common that Java gives them a special literal syntax, but a `String` variable is a **reference**, just like an array or a `Point`:

```java
String name = "Ada";
```

```text
name o---> "Ada"
```

Unlike `Point`, a `String` comes with many useful **methods**. You call a method on an object with a dot: `name.length()`.

### 2. Length and characters

```java
String word = "Java";
System.out.println(word.length());   // 4
System.out.println(word.charAt(0));  // J
System.out.println(word.charAt(3));  // a
```

- Indexes start at `0`, just like arrays. Valid indexes are `0` to `length() - 1`.
- `length()` is a **method** with parentheses. For arrays, `length` is a field without parentheses. Mixing them up is a compile error.
- `charAt` returns a `char`, not a `String`. A `char` literal uses single quotes: `'J'`.
- `word.charAt(4)` crashes with `StringIndexOutOfBoundsException`.

Looping over all characters uses the familiar pattern:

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

`char` values are compared with `==`, because `char` is a primitive type. Useful helpers live in the class `Character`:

```java
Character.isDigit('7')        // true
Character.isLetter('x')       // true
Character.isUpperCase('Q')    // true
Character.toLowerCase('Q')    // 'q'
```

### 3. Searching and extracting

```java
String s = "programming";

s.indexOf('g')          // 3   (first position, or -1 if not found)
s.lastIndexOf('g')      // 10
s.indexOf("gram")       // 3
s.contains("gram")      // true
s.startsWith("pro")     // true
s.endsWith("ing")       // true

s.substring(3)          // "gramming"  (from index 3 to the end)
s.substring(3, 7)       // "gram"      (from 3 up to, but not including, 7)
```

`substring(begin, end)` includes `begin` and excludes `end`, just like a loop `for (int i = begin; i < end; i++)`. The length of the result is `end - begin`.

A typical combination: split an e-mail address at the `@`.

```java
String email = "ada@example.org";
int at = email.indexOf('@');
String user = email.substring(0, at);      // "ada"
String domain = email.substring(at + 1);   // "example.org"
```

### 4. Transforming strings

```java
"Hello".toUpperCase()          // "HELLO"
"Hello".toLowerCase()          // "hello"
"  hi  ".trim()                // "hi"
"a-b-c".replace('-', '+')      // "a+b+c"
"ab".repeat(3)                 // "ababab"
"".isEmpty()                   // true
"   ".isBlank()                // true
```

`split` cuts a string into an array of parts:

```java
String line = "Ada,36,London";
String[] parts = line.split(",");
// parts[0] = "Ada", parts[1] = "36", parts[2] = "London"
int age = Integer.parseInt(parts[1]);   // 36
```

`Integer.parseInt` and `Double.parseDouble` convert text into numbers. Reading a line, splitting it, and parsing the parts is the standard way to process structured input.

### 5. Strings are immutable

No method changes a `String`. Every "changing" method returns a **new** string:

```java
String s = "hello";
s.toUpperCase();            // result is thrown away
System.out.println(s);      // hello

s = s.toUpperCase();        // keep the result
System.out.println(s);      // HELLO
```

This is the most frequent string mistake: calling a method and forgetting to use the result.

### 6. Comparing strings: `equals`, not `==`

Remember from week 6: `==` on references compares **addresses**, not contents.

```java
Scanner in = new Scanner(System.in);
String answer = in.next();          // user types: yes

answer == "yes"                     // may be false!
answer.equals("yes")                // true
answer.equalsIgnoreCase("YES")      // true
```

`==` sometimes appears to work for strings because Java reuses identical literals. Do not rely on it. **Always compare strings with `equals`.**

For alphabetical order, use `compareTo`:

```java
"apple".compareTo("banana")   // negative: "apple" comes first
"pear".compareTo("pear")      // 0: equal
"pear".compareTo("fig")       // positive: "pear" comes later
```

### 7. Building strings: `+` and `StringBuilder`

Concatenation with `+` is fine for a few pieces. In a loop it creates a new string in every iteration. `StringBuilder` is a *mutable* string buffer:

```java
static String reverse(String s) {
    StringBuilder sb = new StringBuilder();
    for (int i = s.length() - 1; i >= 0; i--) {
        sb.append(s.charAt(i));
    }
    return sb.toString();
}
```

`StringBuilder` also has `sb.reverse()`, `sb.insert(0, "x")`, and `sb.length()`. Call `toString()` at the end to get a normal `String`.

### 8. Common mistakes

| Mistake | Effect |
| --- | --- |
| `s.length` for a string | Compile error: `length()` is a method |
| `a.length()` for an array | Compile error: `length` is a field |
| `s == "yes"` | Compares references; may be `false` for equal text |
| `s.toUpperCase();` without assignment | `s` is unchanged |
| `s.substring(2, 5)` expecting 4 characters | End index is excluded: 3 characters |
| `s.charAt(s.length())` | `StringIndexOutOfBoundsException` |
| `'a' + 'b'` expecting `"ab"` | Result is the `int` 195; `char` + `char` is arithmetic |

***

## Session 2: Objects with behaviour

### 1. From `static` helpers to instance methods

Last week, `Point` only held data and the operations lived elsewhere:

```java
static double distance(Point a, Point b) { ... }

distance(p, q);
```

Strings show a different style: the operation belongs to the object, `word.length()`. You can write your own classes the same way. An **instance method** is a method without `static`, declared inside the class:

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
p.distanceTo(q);    // distance from p to q
p.move(1, 2);       // changes p
```

Inside an instance method, `x` and `y` mean "the fields of the object the method was called on". In `p.move(1, 2)` that object is `p`; in `q.move(1, 2)` it is `q`.

| `static` method | Instance method |
| --- | --- |
| `static double distance(Point a, Point b)` | `double distanceTo(Point other)` |
| Called as `distance(p, q)` | Called as `p.distanceTo(q)` |
| Has no "current" object | Works on the object before the dot |

### 2. `this`

`this` is a reference to the current object. You need it when a parameter has the same name as a field:

```java
void setX(int x) {
    this.x = x;   // field x = parameter x
}
```

Without `this`, `x = x;` assigns the parameter to itself and the field stays unchanged. The compiler does not complain.

### 3. Constructors

A **constructor** initialises a new object. It has the same name as the class and no return type, not even `void`:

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
Point p = new Point(3, 4);   // replaces createPoint(3, 4) from week 6
```

Important rules:

- If you write **no** constructor, Java provides an invisible empty one, so `new Point()` works.
- As soon as you write **any** constructor, that empty one disappears. `new Point()` is now a compile error unless you also write it.
- A class can have several constructors with different parameter lists (**overloading**). One constructor can call another with `this(...)`:

```java
Point() {
    this(0, 0);   // the origin
}
```

### 4. Encapsulation: `private` fields

So far anyone can write `p.x = -999;`. Often a class must protect its data. Consider a bank account:

```java
public class Account {
    private String owner;
    private int balance;   // in cents, never negative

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

- `private` fields are visible only inside the class. `acc.balance = -5;` in another class is a compile error.
- **Getters** (`getBalance`) give read access. **Setters** or other methods (`deposit`) give controlled write access.
- The rule "balance is never negative" is an **invariant**: a condition that is true for every object at all times. Because only the class's own methods can change `balance`, the class can guarantee it.

Not every field needs a setter. `owner` has none, so it cannot change after construction. In week 9 you will learn to reject invalid values loudly with exceptions instead of silently ignoring them.

### 5. `toString`

Printing an object prints something like `Point@1b6d3586`. If the class has a method `public String toString()`, Java uses it automatically:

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

`toString` **returns** the text; it does not print it. This keeps the rule from week 6: compute in methods, print in `main`.

### 6. A complete example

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

### 7. Outlook

One object at a time is not enough for real programs. Next week you store many objects in an `ArrayList` that grows as needed, and you learn how different classes can share a common **interface**.

### 8. Common mistakes

| Mistake | Effect |
| --- | --- |
| `void Point(int x, int y)` | Not a constructor, but a method named `Point` |
| `x = x;` in a constructor | Field stays `0`; use `this.x = x;` |
| Writing `Point(int x, int y)` and then calling `new Point()` | Compile error: no empty constructor |
| Calling an instance method from `static main` without an object | Compile error: "non-static method cannot be referenced from a static context" |
| `toString` that prints instead of returning | Output appears in the wrong place; `println(p)` prints `null` text |
| Public fields "for convenience" | Any code can break the invariants |

### 9. Quick reference

```java
s.length()  s.charAt(i)  s.isEmpty()
s.indexOf(c)  s.contains(t)  s.startsWith(t)  s.endsWith(t)
s.substring(b)  s.substring(b, e)   // e excluded
s.toUpperCase()  s.toLowerCase()  s.trim()  s.replace(a, b)
s.split(",")                         // String[]
s.equals(t)  s.equalsIgnoreCase(t)  s.compareTo(t)
Integer.parseInt(s)  Double.parseDouble(s)

StringBuilder sb = new StringBuilder();
sb.append(x);  sb.reverse();  sb.toString();

class Point {
    private int x, y;                       // fields
    Point(int x, int y) { this.x = x; this.y = y; }   // constructor
    int getX() { return x; }                // getter
    void move(int dx, int dy) { ... }       // instance method
    public String toString() { return ...; }
}
Point p = new Point(3, 4);
p.move(1, 1);
System.out.println(p);
```
