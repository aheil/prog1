# Handout

## Week 8 Handout: Lists and Interfaces

Arrays have a fixed size. Most real data does not: a shopping cart grows, a to-do list shrinks. This week you use **`ArrayList`**, a list that grows and shrinks as needed. In Session 2 you learn how different classes can promise the same behaviour through an **interface**, and how one variable can refer to objects of different classes (**polymorphism**).

### Suggested two-session sequence

| Session | Time | Content |
| --- | --- | --- |
| 1 | 0-10 min | Why arrays are not enough; creating an `ArrayList`; `add`, `get`, `size` |
| 1 | 10-18 min | Wrapper types and autoboxing: `ArrayList<Integer>` |
| 1 | 18-25 min | `set`, `remove`, `contains`, `indexOf`; lists of objects |
| 1 | 25-40 min | Exercises 1.1-1.6 |
| 1 | 40-45 min | Removing while looping; common mistakes |
| 2 | 0-10 min | Several classes, the same behaviour: the problem |
| 2 | 10-22 min | Interfaces: declaring, implementing, `@Override` |
| 2 | 22-28 min | Polymorphism: `List<Shape>` and one loop for all shapes |
| 2 | 28-33 min | A short look at inheritance: `extends` and `super` |
| 2 | 33-45 min | Exercises 2.1-2.4 |

***

## Session 1: `ArrayList`

### 1. Why arrays are not enough

```java
String[] names = new String[3];
```

What if a fourth name arrives? You must create a larger array and copy everything. Removing an element leaves a gap that you must close by shifting. `ArrayList` does all of this for you.

### 2. Creating and filling a list

```java
import java.util.ArrayList;

ArrayList<String> names = new ArrayList<>();
names.add("Ada");
names.add("Linus");
names.add("Grace");

System.out.println(names.size());   // 3
System.out.println(names.get(0));   // Ada
System.out.println(names);          // [Ada, Linus, Grace]
```

- `ArrayList<String>` means "a list of `String`". The type in angle brackets is the **element type**.
- `new ArrayList<>()` creates an **empty** list. The `<>` (diamond) repeats the element type automatically.
- `add` appends at the end. The list grows as needed.
- `get(i)` reads element `i`; indexes start at `0`, valid up to `size() - 1`.
- Printing a list prints all elements, because `ArrayList` has a `toString` method.

| Array | `ArrayList` |
| --- | --- |
| `String[] a = new String[3];` | `ArrayList<String> l = new ArrayList<>();` |
| `a.length` | `l.size()` |
| `a[i]` | `l.get(i)` |
| `a[i] = x;` | `l.set(i, x);` |
| fixed size | grows and shrinks |

### 3. Wrapper types: lists of numbers

The element type must be a **class**. Primitive types such as `int` are not allowed:

```java
ArrayList<int> numbers;       // compile error
ArrayList<Integer> numbers = new ArrayList<>();   // correct
```

Every primitive type has a **wrapper class**:

| Primitive | Wrapper |
| --- | --- |
| `int` | `Integer` |
| `double` | `Double` |
| `boolean` | `Boolean` |
| `char` | `Character` |

Java converts automatically between them (**autoboxing** and **unboxing**):

```java
numbers.add(42);              // int 42 is boxed into an Integer
int first = numbers.get(0);   // Integer is unboxed into an int
```

### 4. Changing a list

```java
ArrayList<String> l = new ArrayList<>();
l.add("a");            // [a]
l.add("c");            // [a, c]
l.add(1, "b");         // [a, b, c]   insert at index 1
l.set(0, "A");         // [A, b, c]   replace
l.remove(2);           // [A, b]      remove by index
l.remove("A");         // [b]         remove by value
l.contains("b");       // true
l.indexOf("b");        // 0  (-1 if not found)
l.isEmpty();           // false
l.clear();             // []
```

`contains`, `indexOf`, and `remove(Object)` use `equals` to compare, just like you should for strings.

**Trap with `Integer`:** `numbers.remove(1)` removes the element at **index** 1, not the value 1. To remove the value, write `numbers.remove(Integer.valueOf(1))`.

### 5. Looping over a list

Both loop styles from arrays work:

```java
for (int i = 0; i < names.size(); i++) {
    System.out.println(i + ": " + names.get(i));
}

for (String name : names) {
    System.out.println(name);
}
```

The standard patterns (sum, max, count, search) are the same as for arrays. Methods can take and return lists:

```java
static ArrayList<Integer> evens(ArrayList<Integer> numbers) {
    ArrayList<Integer> result = new ArrayList<>();
    for (int n : numbers) {
        if (n % 2 == 0) {
            result.add(n);
        }
    }
    return result;
}
```

Building a new result list instead of changing the input is usually the cleanest approach.

### 6. Lists of objects

```java
ArrayList<Account> accounts = new ArrayList<>();
accounts.add(new Account("Ada"));
accounts.add(new Account("Linus"));

accounts.get(0).deposit(500);

int total = 0;
for (Account a : accounts) {
    total += a.getBalance();
}
```

The list stores **references**. `accounts.get(0)` returns a reference to the object in the list, so `deposit` changes that object.

### 7. Removing while looping

This crashes with `ConcurrentModificationException`:

```java
for (String name : names) {
    if (name.startsWith("A")) {
        names.remove(name);   // not allowed inside for-each
    }
}
```

This skips elements, because every removal shifts the rest to the left:

```java
for (int i = 0; i < names.size(); i++) {
    if (names.get(i).startsWith("A")) {
        names.remove(i);      // next element moves to i and is skipped
    }
}
```

Two safe options: loop **backwards**, or build a new list with the elements you want to keep. In week 10 you will learn the one-line solution `names.removeIf(...)`.

```java
for (int i = names.size() - 1; i >= 0; i--) {
    if (names.get(i).startsWith("A")) {
        names.remove(i);
    }
}
```

### 8. `List` as the variable type

You will often see:

```java
import java.util.List;

List<String> names = new ArrayList<>();
```

`List` is an **interface** that describes what every list can do; `ArrayList` is one class that does it. Session 2 explains what this means.

***

## Session 2: Interfaces and polymorphism

### 1. The problem

Suppose you have classes `Circle`, `Rectangle`, and `Triangle`. Each can compute its area. You want one list of all shapes and the total area:

```java
ArrayList<???> shapes = new ArrayList<>();
```

What element type should the list have? The three classes are unrelated as far as Java knows. You need a way to say "all of these can compute an area".

### 2. Declaring an interface

An **interface** is a list of methods that a class promises to provide:

```java
public interface Shape {
    double area();
    String name();
}
```

- The methods have no body, only a signature followed by `;`.
- Methods in an interface are automatically `public`.
- You cannot write `new Shape()`. An interface is a promise, not a finished object.

### 3. Implementing an interface

```java
public class Circle implements Shape {
    private double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    @Override
    public double area() {
        return Math.PI * radius * radius;
    }

    @Override
    public String name() {
        return "circle";
    }
}
```

```java
public class Rectangle implements Shape {
    private double width;
    private double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    @Override
    public double area() {
        return width * height;
    }

    @Override
    public String name() {
        return "rectangle";
    }
}
```

- `implements Shape` is the promise. The compiler checks that every method of `Shape` is present.
- The implementing methods must be `public`.
- `@Override` tells the compiler "this method fulfils a method from above". If you mistype the name, `@Override` turns a silent bug into a compile error. Always write it.

### 4. Polymorphism

A variable of an interface type can refer to an object of **any** class that implements it:

```java
Shape s = new Circle(1.0);
System.out.println(s.area());   // 3.14159...
s = new Rectangle(2, 3);
System.out.println(s.area());   // 6.0
```

The same call `s.area()` runs different code depending on the actual object. This is **polymorphism** ("many forms"). Now the list from the beginning works:

```java
List<Shape> shapes = new ArrayList<>();
shapes.add(new Circle(1.0));
shapes.add(new Rectangle(2, 3));
shapes.add(new Circle(2.0));

double total = 0;
for (Shape s : shapes) {
    System.out.println(s.name() + ": " + s.area());
    total += s.area();
}
```

Adding a `Triangle` class later requires **no change** to this loop. It only has to implement `Shape`.

Through a `Shape` variable you can only call `Shape` methods. `s.getRadius()` does not compile, even if `s` currently refers to a `Circle`, because the compiler only knows that `s` is *some* shape.

### 5. Interfaces you already use

- `List` is an interface; `ArrayList` implements it. Writing `List<String> l = new ArrayList<>();` means "I only need list behaviour; the concrete class does not matter".
- `Comparable<T>` lets objects be sorted. `String` implements it, which is why `"a".compareTo("b")` exists.
- In week 10, **functional interfaces** with a single method become the basis for lambdas.

### 6. A short look at inheritance

An interface shares **method signatures**. Sometimes classes should also share **code and fields**. A class can **extend** another class:

```java
public class Animal {
    protected String name;

    public Animal(String name) {
        this.name = name;
    }

    public String describe() {
        return name + " makes a sound";
    }
}

public class Dog extends Animal {
    public Dog(String name) {
        super(name);                 // call the constructor of Animal
    }

    @Override
    public String describe() {
        return name + " barks";      // replace the inherited behaviour
    }
}
```

```java
Animal a = new Dog("Rex");
System.out.println(a.describe());   // Rex barks
```

- `Dog` inherits all fields and methods of `Animal` and can **override** methods.
- `super(name)` must be the first statement in the constructor.
- A class can extend only **one** class but implement **many** interfaces.
- Every class implicitly extends `Object`. That is where `toString` and `equals` come from; overriding them is exactly what you did with `toString` last week.

Prefer interfaces when classes only share behaviour. Use inheritance when there is a real "is a" relationship and shared code.

### 7. Common mistakes

| Mistake | Effect |
| --- | --- |
| `ArrayList<int>` | Compile error: use `Integer` |
| `list.length` or `list[i]` | Compile error: use `size()` and `get(i)` |
| `list.get(list.size())` | `IndexOutOfBoundsException` |
| `numbers.remove(1)` to remove the value 1 | Removes index 1 |
| `remove` inside for-each | `ConcurrentModificationException` |
| Implementing method without `public` | Compile error: weaker access than in the interface |
| Forgetting a method of the interface | Compile error: class is not abstract and does not override ... |
| `new Shape()` | Compile error: interfaces cannot be instantiated |

### 8. Quick reference

```java
import java.util.ArrayList;
import java.util.List;

List<String> l = new ArrayList<>();
l.add(x);  l.add(i, x);  l.get(i);  l.set(i, x);
l.remove(i);  l.remove(x);  l.size();  l.isEmpty();
l.contains(x);  l.indexOf(x);  l.clear();
for (String s : l) { ... }

List<Integer> nums = new ArrayList<>();   // wrapper type
nums.remove(Integer.valueOf(1));          // by value

interface Shape { double area(); }
class Circle implements Shape {
    @Override public double area() { ... }
}
Shape s = new Circle(1.0);                // polymorphism

class Dog extends Animal {
    Dog(String n) { super(n); }
    @Override public String describe() { ... }
}
```
