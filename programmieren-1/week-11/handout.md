# Handout

## Week 11 Handout: Streams

Since week 3 you have written the same loop patterns again and again: sum, count, maximum, filter, transform. Last week you passed conditions and transformations as lambdas. This week brings both together: a **stream** is a pipeline that takes data from a source, passes it through steps such as `filter` and `map`, and produces a result. Many loops shrink to one readable line.

### Suggested two-session sequence

| Session | Time | Content |
| --- | --- | --- |
| 1 | 0-8 min | Loop vs. stream: the same task twice |
| 1 | 8-18 min | The pipeline: source, intermediate operations, terminal operation |
| 1 | 18-28 min | `filter`, `map`, `toList`, `count`, `forEach`; `IntStream` with `sum`, `average`, `max` |
| 1 | 28-42 min | Exercises 1.1-1.6 |
| 1 | 42-45 min | Laziness and "a stream is used once" |
| 2 | 0-10 min | `sorted`, `distinct`, `limit`, `skip` |
| 2 | 10-18 min | `anyMatch`, `allMatch`, `findFirst`, and `Optional` |
| 2 | 18-25 min | `Collectors.joining`, `groupingBy`, `counting` |
| 2 | 25-43 min | Integration task: from text input to a report |
| 2 | 43-45 min | When to use a loop, when a stream |

***

## Session 1: Stream pipelines

### 1. Loop vs. stream

Task: from a list of numbers, take the positive ones, square them, and collect the results.

With a loop:

```java
List<Integer> result = new ArrayList<>();
for (int n : numbers) {
    if (n > 0) {
        result.add(n * n);
    }
}
```

With a stream:

```java
List<Integer> result = numbers.stream()
                              .filter(n -> n > 0)
                              .map(n -> n * n)
                              .toList();
```

The stream version reads like a description of the task: "take the numbers, keep the positive ones, square them, make a list". You say **what** you want, not **how** to loop.

### 2. The pipeline

Every stream pipeline has three parts:

```text
source              intermediate operations          terminal operation
numbers.stream()  -> .filter(...) -> .map(...)    -> .toList()
```

1. **Source:** where the elements come from. `list.stream()`, `Arrays.stream(array)`, `IntStream.range(0, 10)`, `Stream.of("a", "b")`.
2. **Intermediate operations:** transform the stream and return a new stream. You can chain any number of them: `filter`, `map`, `sorted`, `distinct`, `limit`, ...
3. **Terminal operation:** produces the result and ends the stream: `toList`, `count`, `sum`, `forEach`, `anyMatch`, ...

A stream does **not** change its source. `numbers` is the same list after the pipeline.

### 3. `filter` and `map`

- `filter(predicate)` keeps the elements for which the `Predicate` returns `true`.
- `map(function)` replaces every element with the result of the `Function`. The element type may change.

```java
List<String> names = List.of("Ada", "Linus", "Grace", "Alan");

names.stream()
     .filter(s -> s.startsWith("A"))
     .toList();                           // [Ada, Alan]

names.stream()
     .map(String::length)
     .toList();                           // [3, 5, 5, 4]

names.stream()
     .filter(s -> s.length() > 3)
     .map(String::toUpperCase)
     .toList();                           // [LINUS, GRACE, ALAN]
```

These are exactly the `filter` and `map` methods you wrote yourself last week.

### 4. Simple terminal operations

```java
names.stream().count();                               // 4 (a long)
names.stream().filter(s -> s.length() == 5).count();  // 2
names.stream().forEach(System.out::println);          // prints each name
List<String> copy = names.stream().toList();           // new unmodifiable list
```

`toList()` returns an unmodifiable list. If you need to change the result, use `new ArrayList<>(stream.toList())` or `.collect(Collectors.toList())`.

### 5. Number streams: `IntStream`

For sums and averages, convert to an `IntStream` with `mapToInt`:

```java
List<Student> students = ...;

int total = students.stream()
                    .mapToInt(Student::getGrade)
                    .sum();

double avg = students.stream()
                     .mapToInt(Student::getGrade)
                     .average()
                     .orElse(0.0);

int best = students.stream()
                   .mapToInt(Student::getGrade)
                   .min()
                   .orElse(0);
```

`IntStream` has `sum()`, `average()`, `min()`, `max()`, and `count()`. `average`, `min`, and `max` return an "optional" value, because an empty stream has no average; `orElse` supplies a default (see Session 2).

`IntStream` can also replace counting loops and process arrays:

```java
IntStream.range(0, 5)                 // 0, 1, 2, 3, 4
IntStream.rangeClosed(1, 5)           // 1, 2, 3, 4, 5

int sumOfSquares = IntStream.rangeClosed(1, 10)
                            .map(i -> i * i)
                            .sum();   // 385

int[] temps = {12, 15, 9, 17};
int max = Arrays.stream(temps).max().getAsInt();   // 17
```

### 6. Laziness and single use

Intermediate operations do nothing until a terminal operation runs. Without a terminal operation, nothing happens:

```java
names.stream().filter(s -> {
    System.out.println("checking " + s);
    return true;
});   // prints nothing: no terminal operation
```

A stream can be used **only once**:

```java
Stream<String> s = names.stream();
s.count();
s.count();   // IllegalStateException: stream has already been operated upon or closed
```

Create a new stream from the source each time: `names.stream()`.

***

## Session 2: More operations and an integration task

### 1. `sorted`, `distinct`, `limit`, `skip`

```java
List<Integer> nums = List.of(5, 3, 8, 3, 1, 8, 9);

nums.stream().sorted().toList();                          // [1, 3, 3, 5, 8, 8, 9]
nums.stream().sorted(Comparator.reverseOrder()).toList(); // [9, 8, 8, 5, 3, 3, 1]
nums.stream().distinct().toList();                        // [5, 3, 8, 1, 9]
nums.stream().sorted().limit(3).toList();                 // [1, 3, 3]
nums.stream().skip(2).toList();                           // [8, 3, 1, 8, 9]
```

`sorted` takes the same comparators as `list.sort` from last week:

```java
students.stream()
        .sorted(Comparator.comparing(Student::getGrade)
                          .thenComparing(Student::getName))
        .limit(3)
        .map(Student::getName)
        .toList();                         // names of the three best students
```

Unlike `list.sort`, `sorted` does not change the original list.

### 2. Matching

```java
nums.stream().anyMatch(n -> n > 8);    // true:  at least one
nums.stream().allMatch(n -> n > 0);    // true:  all
nums.stream().noneMatch(n -> n < 0);   // true:  none
```

These stop as soon as the answer is known, just like a loop with `return` inside.

### 3. `Optional`: a result that may be missing

Searching may find nothing. Instead of returning `null`, streams return an `Optional`:

```java
Optional<String> first = names.stream()
                              .filter(s -> s.startsWith("G"))
                              .findFirst();

first.isPresent()            // true
first.get()                  // "Grace"  (crashes if empty)
first.orElse("none")         // "Grace", or "none" if empty
```

```java
Optional<Student> best = students.stream()
                                 .min(Comparator.comparing(Student::getGrade));
String text = best.map(Student::getName).orElse("no students");
```

Prefer `orElse` over `get`: it makes you think about the empty case and avoids `NoSuchElementException`.

### 4. Collectors

`collect` with a `Collector` builds more complex results.

Joining strings:

```java
import java.util.stream.Collectors;

names.stream().collect(Collectors.joining(", "));         // "Ada, Linus, Grace, Alan"
names.stream().collect(Collectors.joining(", ", "[", "]")); // "[Ada, Linus, Grace, Alan]"
```

Grouping into a `Map` (a table from keys to values):

```java
Map<Integer, List<String>> byLength =
    names.stream().collect(Collectors.groupingBy(String::length));
// {3=[Ada], 4=[Alan], 5=[Linus, Grace]}

Map<Integer, Long> countPerGrade =
    students.stream().collect(Collectors.groupingBy(Student::getGrade,
                                                    Collectors.counting()));
// {1=2, 2=1, 4=1}
```

`map.get(5)` returns the value for key `5`. To print a map in key order, wrap it in a `TreeMap`: `new TreeMap<>(byLength)`.

### 5. Integration task: from text to report

This example combines the topics of the last weeks: strings, classes, lists, exceptions, lambdas, and streams.

Input: one line per product in the format `name,category,price`; invalid lines are skipped with a message.

```text
Laptop,electronics,999.00
Pen,office,1.50
Phone,electronics,abc
Desk,office,250.00
Mouse,electronics,25.00
```

The model class validates its data (week 9):

```java
public class Product {
    private final String name;
    private final String category;
    private final double price;

    public Product(String name, String category, double price) {
        if (price < 0) {
            throw new IllegalArgumentException("negative price: " + price);
        }
        this.name = name;
        this.category = category;
        this.price = price;
    }

    public String getName() { return name; }
    public String getCategory() { return category; }
    public double getPrice() { return price; }
}
```

Parsing a line uses strings and exceptions (weeks 7 and 9):

```java
static Product parse(String line) {
    String[] parts = line.split(",");
    if (parts.length != 3) {
        throw new IllegalArgumentException("expected 3 fields: " + line);
    }
    return new Product(parts[0].trim(), parts[1].trim(),
                       Double.parseDouble(parts[2].trim()));
}
```

`main` reads the input into a list (week 8) and catches invalid lines:

```java
List<Product> products = new ArrayList<>();
while (in.hasNextLine()) {
    String line = in.nextLine();
    if (line.isBlank()) {
        continue;
    }
    try {
        products.add(parse(line));
    } catch (IllegalArgumentException e) {   // includes NumberFormatException
        System.out.println("Skipped: " + line);
    }
}
```

The report uses streams:

```java
double total = products.stream().mapToDouble(Product::getPrice).sum();

String expensive = products.stream()
        .filter(p -> p.getPrice() > 100)
        .map(Product::getName)
        .sorted()
        .collect(Collectors.joining(", "));

Map<String, Long> perCategory = products.stream()
        .collect(Collectors.groupingBy(Product::getCategory, Collectors.counting()));

System.out.printf("Total: %.2f%n", total);
System.out.println("Expensive: " + expensive);
System.out.println("Per category: " + new TreeMap<>(perCategory));
```

```text
Skipped: Phone,electronics,abc
Total: 1275.50
Expensive: Desk, Laptop
Per category: {electronics=2, office=2}
```

### 6. Loop or stream?

| Prefer a stream when ... | Prefer a loop when ... |
| --- | --- |
| you filter, transform, count, sum, or group | you need the index `i` or neighbouring elements `a[i - 1]` |
| the task reads naturally as a pipeline | you change several variables at once |
| no side effects are needed | you read input or handle checked exceptions |
| | you stop based on complex conditions |

Both are correct Java. Choose the one that is easier to read for the task at hand.

### 7. Common mistakes

| Mistake | Effect |
| --- | --- |
| No terminal operation | Nothing happens |
| Using a stream twice | `IllegalStateException` |
| `.sum()` on a `Stream<Integer>` | Compile error: use `mapToInt(...)` first |
| `average().get()` / `getAsDouble()` on an empty stream | `NoSuchElementException`; use `orElse` |
| Changing the source list inside a pipeline | `ConcurrentModificationException` or wrong results |
| `toList()` result changed with `add` | `UnsupportedOperationException` |
| Changing an outside counter in `forEach` | Compile error: use `count()` or `sum()` instead |

### 8. Quick reference

```java
import java.util.stream.*;

list.stream()  Arrays.stream(arr)  Stream.of(a, b, c)
IntStream.range(0, n)  IntStream.rangeClosed(1, n)

// intermediate
.filter(x -> cond)   .map(x -> expr)   .mapToInt(X::getValue)
.sorted()   .sorted(comparator)   .distinct()   .limit(n)   .skip(n)

// terminal
.toList()   .count()   .forEach(System.out::println)
.sum()   .average().orElse(0)   .max()   .min(comparator)
.anyMatch(p)   .allMatch(p)   .noneMatch(p)   .findFirst()
.collect(Collectors.joining(", "))
.collect(Collectors.groupingBy(X::getKey))
.collect(Collectors.groupingBy(X::getKey, Collectors.counting()))

Optional<T> o;   o.isPresent()   o.orElse(def)   o.map(f)
```
