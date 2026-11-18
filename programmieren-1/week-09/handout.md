# Handout

## Week 9 Handout: Exceptions

You have already met many exceptions: `ArrayIndexOutOfBoundsException`, `NullPointerException`, `InputMismatchException`. So far they simply crashed your program. This week you learn to **read** them, **handle** them with `try` and `catch`, and **throw** them yourself to protect your classes from invalid data.

### Suggested two-session sequence

| Session | Time | Content |
| --- | --- | --- |
| 1 | 0-10 min | What is an exception? Reading a stack trace |
| 1 | 10-22 min | `try` / `catch`; several `catch` blocks; `finally` |
| 1 | 22-28 min | Example: robust number input with `NumberFormatException` |
| 1 | 28-42 min | Exercises 1.1-1.5 |
| 1 | 42-45 min | The exception hierarchy at a glance |
| 2 | 0-10 min | `throw`: rejecting invalid arguments |
| 2 | 10-18 min | Protecting invariants in constructors and methods |
| 2 | 18-25 min | Checked vs. unchecked exceptions; `throws` |
| 2 | 25-30 min | Writing your own exception class |
| 2 | 30-42 min | Exercises 2.1-2.5 |
| 2 | 42-45 min | Testing exceptions with `assertThrows` |

***

## Session 1: Handling exceptions

### 1. What is an exception?

An **exception** is an object that describes an error at runtime. When something goes wrong, Java **throws** an exception: the normal flow stops immediately, and Java looks for code that **catches** it. If nobody catches it, the program ends and prints a message.

```java
public class Crash {
    public static void main(String[] args) {
        int[] a = {1, 2, 3};
        System.out.println("before");
        System.out.println(a[3]);
        System.out.println("after");   // never reached
    }
}
```

```text
before
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3
	at Crash.main(Crash.java:5)
```

### 2. Reading a stack trace

A stack trace answers three questions:

1. **What** went wrong? The exception class: `ArrayIndexOutOfBoundsException`.
2. **Why?** The message: `Index 3 out of bounds for length 3`.
3. **Where?** The `at` lines, newest call first: file `Crash.java`, line 5.

When methods call methods, the trace lists every level:

```text
Exception in thread "main" java.lang.NullPointerException: Cannot read field "x" because "p" is null
	at Geometry.distance(Geometry.java:12)
	at Geometry.main(Geometry.java:5)
```

Read from the top: the crash happened in `distance` at line 12, which was called from `main` at line 5. Start debugging at the topmost line that belongs to **your** code.

### 3. Exceptions you have already seen

| Exception | Typical cause |
| --- | --- |
| `ArrayIndexOutOfBoundsException` | `a[a.length]`, negative index |
| `StringIndexOutOfBoundsException` | `s.charAt(s.length())`, wrong `substring` bounds |
| `IndexOutOfBoundsException` | `list.get(list.size())` |
| `NullPointerException` | method call or field access on `null` |
| `ArithmeticException` | integer division by zero |
| `NumberFormatException` | `Integer.parseInt("abc")` |
| `InputMismatchException` | `scanner.nextInt()` when the user types text |
| `ConcurrentModificationException` | removing from a list inside for-each |

Most of these indicate a **bug** that you should fix, not catch. A few, like `NumberFormatException`, signal **bad input** that a correct program must expect.

### 4. `try` and `catch`

```java
try {
    int n = Integer.parseInt(text);
    System.out.println("Number: " + n);
} catch (NumberFormatException e) {
    System.out.println("Not a number: " + text);
}
```

- The `try` block contains code that might throw.
- If an exception is thrown, the rest of the `try` block is **skipped** and the matching `catch` block runs.
- If no exception is thrown, the `catch` block is skipped.
- After either path, the program continues after the whole `try`/`catch`.
- `e` is the exception object. `e.getMessage()` returns its message.

### 5. Example: reading a number robustly

```java
static int parseOrDefault(String text, int defaultValue) {
    try {
        return Integer.parseInt(text.trim());
    } catch (NumberFormatException e) {
        return defaultValue;
    }
}
```

Asking again until the input is valid:

```java
static int readInt(Scanner in) {
    while (true) {
        String line = in.nextLine();
        try {
            return Integer.parseInt(line.trim());
        } catch (NumberFormatException e) {
            System.out.println("Please enter a whole number.");
        }
    }
}
```

Reading whole lines with `nextLine()` and parsing them is more robust than `nextInt()`, because a failed `nextInt()` leaves the bad input in the `Scanner`.

### 6. Several `catch` blocks

```java
try {
    String[] parts = line.split(",");
    int age = Integer.parseInt(parts[1]);
    System.out.println(parts[0] + " is " + age);
} catch (NumberFormatException e) {
    System.out.println("Age is not a number");
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Missing comma");
}
```

Java checks the `catch` blocks from top to bottom and runs the **first** that matches. Several types with the same handling can be combined: `catch (NumberFormatException | ArrayIndexOutOfBoundsException e)`.

### 7. `finally`

A `finally` block runs **always**, whether an exception occurred or not, even after a `return`:

```java
try {
    System.out.println("working");
    return;
} finally {
    System.out.println("cleanup");
}
```

```text
working
cleanup
```

`finally` is used for cleanup, such as closing files.

### 8. The exception hierarchy

Exceptions are classes that extend each other:

```text
Throwable
├── Error                        (serious JVM problems; do not catch)
└── Exception
    ├── IOException              (checked)
    ├── ...                      (checked)
    └── RuntimeException         (unchecked)
        ├── NullPointerException
        ├── ArithmeticException
        ├── IllegalArgumentException
        │   └── NumberFormatException
        └── IndexOutOfBoundsException
            ├── ArrayIndexOutOfBoundsException
            └── StringIndexOutOfBoundsException
```

A `catch` block also catches all **subclasses**: `catch (IndexOutOfBoundsException e)` catches array and string index errors. Avoid `catch (Exception e)`: it also hides bugs you did not expect.

***

## Session 2: Throwing exceptions

### 1. `throw`: rejecting invalid arguments

In week 7, `deposit` silently ignored invalid amounts:

```java
public void deposit(int amount) {
    if (amount > 0) {
        balance += amount;
    }
}
```

The caller never learns that nothing happened. Better: **throw** an exception.

```java
public void deposit(int amount) {
    if (amount <= 0) {
        throw new IllegalArgumentException("amount must be positive: " + amount);
    }
    balance += amount;
}
```

- `throw` takes an exception **object**, created with `new`.
- The message should explain what was wrong and include the bad value.
- `throw` ends the method immediately, like `return`.

Common exceptions to throw yourself:

| Exception | Use when |
| --- | --- |
| `IllegalArgumentException` | a parameter has an invalid value |
| `IllegalStateException` | the object is in the wrong state for this call |
| `NullPointerException` | a parameter must not be `null` |

### 2. Protecting invariants in constructors

A constructor is the most important place to validate, because it guarantees that **no invalid object can ever exist**:

```java
public class Rectangle {
    private final int width;
    private final int height;

    public Rectangle(int width, int height) {
        if (width <= 0 || height <= 0) {
            throw new IllegalArgumentException(
                "width and height must be positive: " + width + "x" + height);
        }
        this.width = width;
        this.height = height;
    }
}
```

If the constructor throws, `new` does not return an object. `final` fields can be assigned only once, so the dimensions can never change afterwards.

A method that cannot run in the current state:

```java
public void withdraw(int amount) {
    if (amount <= 0) {
        throw new IllegalArgumentException("amount must be positive: " + amount);
    }
    if (amount > balance) {
        throw new IllegalStateException("insufficient funds: " + balance);
    }
    balance -= amount;
}
```

**Fail fast:** check parameters at the beginning of the method, before you change anything. Then an exception never leaves the object half-changed.

### 3. Where to catch

Throw where the problem is **detected**; catch where you can **do something useful** about it, usually close to the user:

```java
public static void main(String[] args) {
    Scanner in = new Scanner(System.in);
    Account acc = new Account("Ada");
    acc.deposit(1000);
    int amount = Integer.parseInt(in.nextLine());
    try {
        acc.withdraw(amount);
        System.out.println("New balance: " + acc.getBalance());
    } catch (IllegalArgumentException | IllegalStateException e) {
        System.out.println("Error: " + e.getMessage());
    }
}
```

`Account` does not print anything. It reports the problem; `main` decides how to show it. This is the same separation as "compute in methods, print in `main`".

### 4. Checked and unchecked exceptions

- **Unchecked** exceptions (`RuntimeException` and its subclasses) usually indicate programming errors or invalid arguments. The compiler does not force you to handle them.
- **Checked** exceptions (all other `Exception` subclasses, for example `IOException`) indicate problems outside your control, such as a missing file. The compiler **forces** you to either catch them or declare them with `throws`:

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

static String readFirstLine(String fileName) throws IOException {
    return Files.readAllLines(Path.of(fileName)).get(0);
}

public static void main(String[] args) {
    try {
        System.out.println(readFirstLine("data.txt"));
    } catch (IOException e) {
        System.out.println("Cannot read file: " + e.getMessage());
    }
}
```

`throws IOException` in the method header passes the responsibility to the caller. Somebody must eventually catch it, or `main` declares it too and the program crashes on error.

### 5. Writing your own exception class

When the built-in exceptions do not describe the problem well, write your own by extending `RuntimeException` (unchecked) or `Exception` (checked):

```java
public class InsufficientFundsException extends RuntimeException {
    public InsufficientFundsException(String message) {
        super(message);
    }
}
```

```java
if (amount > balance) {
    throw new InsufficientFundsException(
        "cannot withdraw " + amount + ", balance is " + balance);
}
```

```java
try {
    acc.withdraw(5000);
} catch (InsufficientFundsException e) {
    System.out.println(e.getMessage());
}
```

The class name itself documents the problem, and callers can catch exactly this case.

### 6. Testing exceptions

Since week 4, automatic tests have checked your return values. With JUnit you can also check that invalid input is rejected:

```java
import static org.junit.jupiter.api.Assertions.*;
import org.junit.jupiter.api.Test;

class RectangleTest {
    @Test
    void negativeWidthIsRejected() {
        assertThrows(IllegalArgumentException.class,
                     () -> new Rectangle(-1, 5));
    }

    @Test
    void validRectangleHasCorrectArea() {
        assertEquals(15, new Rectangle(3, 5).area());
    }
}
```

The `() -> ...` is a **lambda**: a piece of code passed to `assertThrows`, which runs it and checks that it throws. Lambdas are next week's topic.

Good test cases for a method that validates: one valid value, the boundary values (`0`, `1`), and one clearly invalid value.

### 7. Common mistakes

| Mistake | Effect |
| --- | --- |
| Empty `catch` block: `catch (Exception e) { }` | Errors vanish silently; bugs become invisible |
| `catch (Exception e)` for everything | Also catches bugs such as `NullPointerException` |
| Catching `ArrayIndexOutOfBoundsException` instead of fixing the loop | Hides a bug |
| `throw IllegalArgumentException("...")` without `new` | Compile error |
| Validating after changing fields | Object is left half-changed |
| Printing an error inside a model class | Mixes logic and output; tests cannot check it |
| Broad `catch` before narrow `catch` | Compile error: the narrow one is unreachable |

### 8. Quick reference

```java
try {
    // code that might throw
} catch (NumberFormatException e) {
    System.out.println(e.getMessage());
} catch (IllegalArgumentException | IllegalStateException e) {
    // several types, same handling
} finally {
    // always runs
}

if (x < 0) {
    throw new IllegalArgumentException("x must not be negative: " + x);
}

static void load() throws IOException { ... }   // checked: declare or catch

class MyException extends RuntimeException {
    MyException(String msg) { super(msg); }
}

assertThrows(IllegalArgumentException.class, () -> new Rectangle(-1, 5));
```
