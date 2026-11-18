# Handout

## Week 10 Handout: Lambdas and Functional Interfaces

Until now, methods received **values**: numbers, strings, objects. This week you pass **behaviour**: a piece of code that another method runs for you. Java writes such code as a **lambda expression**. Lambdas make sorting, filtering, and processing lists short and readable, and they prepare next week's topic: streams.

### Suggested two-session sequence

| Session | Time | Content |
| --- | --- | --- |
| 1 | 0-8 min | The problem: two methods that differ in one condition |
| 1 | 8-18 min | Functional interfaces; from a class to an anonymous class to a lambda |
| 1 | 18-28 min | Lambda syntax; `Predicate`, `Function`, `Consumer`, `Supplier` |
| 1 | 28-42 min | Exercises 1.1-1.5 |
| 1 | 42-45 min | Captured variables: "effectively final" |
| 2 | 0-12 min | Sorting with `Comparator`; `Comparator.comparing`, `thenComparing`, `reversed` |
| 2 | 12-20 min | `removeIf`, `forEach`, `replaceAll` on lists |
| 2 | 20-28 min | Method references: `String::length`, `System.out::println` |
| 2 | 28-42 min | Exercises 2.1-2.5 |
| 2 | 42-45 min | Outlook: streams |

***

## Session 1: From interfaces to lambdas

### 1. The problem

Two methods from earlier weeks:

```java
static List<Integer> evens(List<Integer> numbers) {
    List<Integer> result = new ArrayList<>();
    for (int n : numbers) {
        if (n % 2 == 0) {
            result.add(n);
        }
    }
    return result;
}

static List<Integer> positives(List<Integer> numbers) {
    List<Integer> result = new ArrayList<>();
    for (int n : numbers) {
        if (n > 0) {
            result.add(n);
        }
    }
    return result;
}
```

They are identical except for the condition. We want **one** method `filter(numbers, condition)` and pass the condition as a parameter. A condition is code, not a value, so we need a way to pass code.

### 2. A functional interface

Recall from week 8: an interface describes methods that a class promises to provide. An interface with **exactly one** abstract method is called a **functional interface**:

```java
interface IntCondition {
    boolean test(int n);
}
```

Now the general method:

```java
static List<Integer> filter(List<Integer> numbers, IntCondition condition) {
    List<Integer> result = new ArrayList<>();
    for (int n : numbers) {
        if (condition.test(n)) {
            result.add(n);
        }
    }
    return result;
}
```

### 3. Three ways to provide the condition

**(a) A named class**, as in week 8:

```java
class IsEven implements IntCondition {
    @Override
    public boolean test(int n) {
        return n % 2 == 0;
    }
}

filter(numbers, new IsEven());
```

**(b) An anonymous class**: the class is defined right where it is used, without a name:

```java
filter(numbers, new IntCondition() {
    @Override
    public boolean test(int n) {
        return n % 2 == 0;
    }
});
```

**(c) A lambda**: since `IntCondition` has only one method, Java already knows its name, parameter type, and return type. Only the essential part remains:

```java
filter(numbers, n -> n % 2 == 0);
filter(numbers, n -> n > 0);
```

All three are equivalent. The lambda is simply a short way to implement a functional interface.

### 4. Lambda syntax

```java
n -> n % 2 == 0                      // one parameter, expression body
(a, b) -> a + b                      // two parameters
() -> 42                             // no parameters
(String s) -> s.length()             // explicit parameter type (optional)
n -> {                               // block body: needs return
    int square = n * n;
    return square > 100;
}
```

- Left of `->`: the parameters. Parentheses are optional for exactly one parameter without a type.
- Right of `->`: either a single **expression** (its value is returned automatically) or a **block** `{ ... }` with explicit `return`.
- Parameter types are usually inferred from the functional interface.

A lambda can be stored in a variable of a functional interface type:

```java
IntCondition isEven = n -> n % 2 == 0;
System.out.println(isEven.test(4));   // true
```

### 5. The standard functional interfaces

You rarely need to write your own functional interface. The package `java.util.function` provides the common ones:

| Interface | Method | Meaning | Example |
| --- | --- | --- | --- |
| `Predicate<T>` | `boolean test(T t)` | a condition | `s -> s.isEmpty()` |
| `Function<T, R>` | `R apply(T t)` | converts a `T` into an `R` | `s -> s.length()` |
| `Consumer<T>` | `void accept(T t)` | does something with a `T` | `s -> System.out.println(s)` |
| `Supplier<T>` | `T get()` | produces a `T` | `() -> new ArrayList<>()` |
| `BinaryOperator<T>` | `T apply(T a, T b)` | combines two values | `(a, b) -> a + b` |

The general filter with `Predicate`:

```java
import java.util.function.Predicate;

static <T> List<T> filter(List<T> list, Predicate<T> condition) {
    List<T> result = new ArrayList<>();
    for (T item : list) {
        if (condition.test(item)) {
            result.add(item);
        }
    }
    return result;
}

filter(numbers, n -> n > 0);
filter(names, s -> s.startsWith("A"));
filter(accounts, a -> a.getBalance() > 1000);
```

The `<T>` before the return type makes the method work for lists of **any** element type. You will use such methods far more often than write them.

A transformation with `Function`:

```java
import java.util.function.Function;

static <T, R> List<R> map(List<T> list, Function<T, R> f) {
    List<R> result = new ArrayList<>();
    for (T item : list) {
        result.add(f.apply(item));
    }
    return result;
}

map(names, s -> s.toUpperCase());     // ["ADA", "LINUS"]
map(names, s -> s.length());          // [3, 5]
```

### 6. Combining predicates

`Predicate` has helper methods to build new conditions from existing ones:

```java
Predicate<Integer> positive = n -> n > 0;
Predicate<Integer> even = n -> n % 2 == 0;

positive.and(even)       // positive and even
positive.or(even)        // positive or even
positive.negate()        // not positive
```

### 7. Captured variables

A lambda can use local variables from the surrounding method:

```java
int limit = in.nextInt();
filter(numbers, n -> n > limit);
```

The variable must be **effectively final**: it is never changed after its assignment. This does not compile:

```java
int count = 0;
numbers.forEach(n -> count++);   // compile error
```

Use a normal loop when you need to change a counter, or wait for streams next week (`count()`).

***

## Session 2: Lambdas with lists

### 1. Sorting with a `Comparator`

`Comparator<T>` is a functional interface with the method `int compare(T a, T b)`. It returns a negative number if `a` comes first, `0` if equal, and a positive number if `b` comes first, exactly like `compareTo` for strings.

```java
List<String> names = new ArrayList<>(List.of("Linus", "Ada", "Grace"));

names.sort((a, b) -> a.compareTo(b));               // alphabetical
names.sort((a, b) -> a.length() - b.length());      // by length
names.sort((a, b) -> Integer.compare(a.length(), b.length()));  // safer
```

`List.of(...)` creates a fixed list; wrapping it in `new ArrayList<>(...)` makes it changeable.

`Integer.compare` avoids overflow problems of `a - b` with very large or very negative numbers.

### 2. Building comparators

Writing `compare` by hand is error-prone. `Comparator` has factory methods:

```java
import java.util.Comparator;

names.sort(Comparator.naturalOrder());                  // alphabetical
names.sort(Comparator.reverseOrder());                  // reverse alphabetical
names.sort(Comparator.comparing(s -> s.length()));      // by length
```

For objects, say a `Student` with `getName()` and `getGrade()`:

```java
students.sort(Comparator.comparing(s -> s.getName()));

students.sort(Comparator.comparing((Student s) -> s.getGrade())
                        .thenComparing(s -> s.getName()));

students.sort(Comparator.comparing((Student s) -> s.getGrade()).reversed());
```

- `comparing(key)` sorts by the value that `key` extracts.
- `thenComparing(key)` breaks ties.
- `reversed()` reverses the order.

When chaining, Java sometimes cannot infer the type of `s`; writing `(Student s)` in the first lambda fixes that. Method references (section 4) avoid this problem.

### 3. `removeIf`, `forEach`, `replaceAll`

Lists have methods that take lambdas directly:

```java
List<Integer> numbers = new ArrayList<>(List.of(3, -1, 4, -5, 9));

numbers.removeIf(n -> n < 0);              // [3, 4, 9]
numbers.replaceAll(n -> n * 10);           // [30, 40, 90]
numbers.forEach(n -> System.out.println(n));
```

`removeIf` is the safe one-line solution to the "removing while looping" problem from week 8.

### 4. Method references

When a lambda only calls one existing method, you can write a **method reference** with `::`:

| Lambda | Method reference |
| --- | --- |
| `s -> s.length()` | `String::length` |
| `s -> s.toUpperCase()` | `String::toUpperCase` |
| `s -> System.out.println(s)` | `System.out::println` |
| `s -> Integer.parseInt(s)` | `Integer::parseInt` |
| `st -> st.getName()` | `Student::getName` |
| `() -> new ArrayList<>()` | `ArrayList::new` |

```java
names.forEach(System.out::println);
students.sort(Comparator.comparing(Student::getGrade)
                        .thenComparing(Student::getName));
List<Integer> lengths = map(names, String::length);
```

Method references are optional. Use them when they make the code easier to read.

### 5. Example: a small grade report

```java
public class Student {
    private final String name;
    private final int grade;

    public Student(String name, int grade) {
        this.name = name;
        this.grade = grade;
    }

    public String getName() { return name; }
    public int getGrade() { return grade; }

    @Override
    public String toString() {
        return name + " (" + grade + ")";
    }
}
```

```java
List<Student> students = new ArrayList<>();
students.add(new Student("Linus", 2));
students.add(new Student("Ada", 1));
students.add(new Student("Grace", 1));
students.add(new Student("Alan", 4));

students.removeIf(s -> s.getGrade() > 3);
students.sort(Comparator.comparing(Student::getGrade)
                        .thenComparing(Student::getName));
students.forEach(System.out::println);
```

```text
Ada (1)
Grace (1)
Linus (2)
```

### 6. Lambdas and exceptions

The lambda in `assertThrows(..., () -> new Rectangle(-1, 5))` from week 9 is a functional interface too: JUnit runs it and checks that it throws.

Inside a lambda for `Predicate`, `Function`, and so on, you cannot throw **checked** exceptions such as `IOException`, because their methods do not declare `throws`. Unchecked exceptions such as `IllegalArgumentException` are fine.

### 7. Outlook

`filter`, `map`, and sorting are so common that Java provides them as a complete toolkit: **streams**. Next week, `numbers.stream().filter(n -> n > 0).map(n -> n * 2).toList()` replaces the hand-written loops from this week.

### 8. Common mistakes

| Mistake | Effect |
| --- | --- |
| Changing a local variable inside a lambda | Compile error: must be effectively final |
| Block body without `return`: `n -> { n > 0; }` | Compile error |
| `n -> return n > 0;` | Compile error: `return` only inside `{ }` |
| `(a, b) -> a - b` for large numbers | Overflow can give the wrong order; use `Integer.compare` |
| `List.of(...).add(x)` or `.sort(...)` | `UnsupportedOperationException`: `List.of` is unmodifiable |
| `Comparator.comparing(s -> s.getName())` chained without type | Compile error: type of `s` unknown; use `Student::getName` |
| `String::length()` with parentheses | Compile error: no parentheses in method references |

### 9. Quick reference

```java
import java.util.function.*;
import java.util.Comparator;

Predicate<String> empty = s -> s.isEmpty();       // boolean test(T)
Function<String, Integer> len = String::length;   // R apply(T)
Consumer<String> print = System.out::println;     // void accept(T)
Supplier<List<String>> make = ArrayList::new;     // T get()

x -> expr       (a, b) -> expr       () -> expr      x -> { ...; return v; }

list.sort(Comparator.comparing(Student::getGrade)
                    .thenComparing(Student::getName)
                    .reversed());
list.removeIf(x -> x < 0);
list.replaceAll(x -> x * 2);
list.forEach(System.out::println);
```
