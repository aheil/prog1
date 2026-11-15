# Exercises

## Week 6: Arrays, References, and First Objects

**Homework:** See the separate [homework and daily exercises](homework.md).

**Goals:** store many values in an array, process them with loops, pass arrays to methods and return them, understand references and aliasing, and create and use objects of a first class of your own.

**Tiers:** **C** = core (everyone), **E** = extension (fast students / homework), **X** = challenge (optional).

***

### Rules for this week: compute in methods, print in `main`

From this week on, every exercise separates **computing** from **printing**:

- Each exercise names **required methods** with exact signatures. These methods **return** their result (a number, an array, a `Point`, ...). They **do not print** and **do not read input**, except for the reading methods (`readValues`, `readPoints`), which get the `Scanner` as a parameter.
- `main` reads the input, calls the methods, and prints the results in the format shown.
- The automatic tests call your methods directly with their own arrays and objects, and they also run `main` with the example input. Use the exact class names (e.g., `Week06Ex12`), method names, parameter types, and return types.
- Required methods are `static`. Declare them inside the class, outside `main`.

Why? A method that returns its result can be **reused** (by `main`, by other methods, and by tests), and it can be **checked automatically** without comparing console text. See section 10 of Session 1 in the [handout](handout.md).

**Input** is what you type; **Output** is what the program displays. Inputs are separated by spaces or line breaks. Unless stated otherwise, the first input number `n` says how many values follow.

**Shared classes:** In Session 2 you create `Point.java` (Ex 2.3) and `Rectangle.java` (Ex 2.6) **once** and reuse them in later exercises. Do not define a second `Point` class in another file of the same folder.

***

### Session 1: Arrays

Time plan: 0-5 min retrieve loop patterns, 5-35 min exercises, 35-42 min compare solutions, 42-45 min wrap-up.

#### Ex 1.1 (C): One week of temperatures

Class `Week06Ex11`.

```java
static int[] temperatures()
```

`temperatures` creates and returns the array `{12, 15, 9, 17, 20, 18, 14}` using an initializer list. `main` calls it, prints each element with its index using an index-based `for` loop, and then prints the number of elements using `length`.

Output:

```text
Day 0: 12
Day 1: 15
Day 2: 9
Day 3: 17
Day 4: 20
Day 5: 18
Day 6: 14
Days: 7
```

#### Ex 1.2 (C): Read and reverse

Class `Week06Ex12`.

```java
static int[] readValues(Scanner sc)
static int[] reversed(int[] values)
```

- `readValues` reads `n` from the scanner, then `n` integers, and returns them as an array. You will reuse this method in many exercises; copy it into each class that needs it.
- `reversed` returns a **new** array with the elements in reverse order. It must not change `values`.

`main` creates the `Scanner`, calls both methods, and prints the reversed array on one line, separated by spaces.

Input `4  3 8 1 6` → Output:

```text
6 1 8 3
```

Test `n = 1` and `n = 0`.

#### Ex 1.3 (C): Sum and average

Class `Week06Ex13`.

```java
static int[] readValues(Scanner sc)
static int sum(int[] values)
static double average(int[] values)
```

`sum` returns the sum of all elements (`0` for an empty array). `average` returns the average as a `double`; it may assume the array is not empty. Use `sum` inside `average`. `main` prints both, the average with two decimals (`%.2f`).

Input `3  1 2 2` → Output:

```text
Sum: 5
Average: 1.67
```

Why would `sum(values) / values.length` give the wrong average?

#### Ex 1.4 (C): Maximum and position

Class `Week06Ex14`.

```java
static int[] readValues(Scanner sc)
static int indexOfMax(int[] values)
```

`indexOfMax` returns the index of the **first** occurrence of the largest value. It may assume the array is not empty. `main` uses the index to print both the value and its position.

Input `5  4 9 2 9 1` → Output:

```text
Max: 9 at index 1
```

Test an input with only negative numbers, e.g. `3  -5 -2 -7` → `Max: -2 at index 1`.

#### Ex 1.5 (C): Above average

Class `Week06Ex15`.

```java
static int[] readValues(Scanner sc)
static double average(int[] values)
static int countAbove(int[] values, double limit)
```

`countAbove` returns how many values are **strictly greater** than `limit`. `main` computes the average and passes it as the limit.

Input `4  1 2 3 10` → Output (average is 4.0):

```text
Above average: 1
```

Explain why this task needs an array, while Ex 1.3 could also be solved without one.

#### Ex 1.6 (C): Linear search

Class `Week06Ex16`.

```java
static int[] readValues(Scanner sc)
static int indexOf(int[] values, int target)
```

`indexOf` returns the index of the first occurrence of `target`, or `-1` if it does not occur. Return as soon as you find the value. `main` reads the values, then a `target`, and prints the result.

Input `5  7 3 9 3 1  3` → `Index: 1`

Input `3  1 2 3  8` → `Not found`

#### Ex 1.7 (C): Fix the bugs

Class `Week06Ex17`. `createNumbers(n)` should return the array `{1, 2, ..., n}`, and `sum` should return the sum of its elements. The code contains four bugs: some stop compilation and some crash or give wrong results. Find and fix them all, without changing the method signatures.

```java
public class Week06Ex17 {
    public static void main(String[] args) {
        int[] numbers = createNumbers(5);
        System.out.println(java.util.Arrays.toString(numbers));
        System.out.println("Sum: " + sum(numbers));
    }

    static int[] createNumbers(int n) {
        int[] numbers = new int[n];
        for (int i = 1; i <= numbers.length(); i++) {
            numbers[i] = i;
        }
        return numbers;
    }

    static int sum(int[] numbers) {
        int sum;
        for (int i = 0; i <= numbers.length; i++) {
            sum += numbers[i];
        }
        return sum;
    }
}
```

Expected output:

```text
[1, 2, 3, 4, 5]
Sum: 15
```

#### Ex 1.8 (E): Dice frequencies

Class `Week06Ex18`.

```java
static int[] readValues(Scanner sc)
static int[] countFaces(int[] rolls)
```

`countFaces` gets die rolls (values 1 to 6) and returns a counter array of length **7**: element `face` holds how often `face` appeared, and element `0` stays `0`. `main` prints the counts for the faces 1 to 6.

Input `6  3 1 3 6 3 1` → Output:

```text
1: 2
2: 0
3: 3
4: 0
5: 0
6: 1
```

#### Ex 1.9 (X): Histogram

Class `Week06Ex19`.

```java
static int[] readValues(Scanner sc)
static int[] countFaces(int[] rolls)
static String stars(int count)
```

`stars` returns a text made of `count` asterisks, built with a loop and `+=` (e.g., `stars(3)` returns `"***"` and `stars(0)` returns `""`). `main` prints one row per face, reusing `countFaces` from Ex 1.8.

Input `6  3 1 3 6 3 1` → Output:

```text
1 | **
2 |
3 | ***
4 |
5 |
6 | *
```

***

### Session 2: Arrays and methods, references, first objects

Time plan: 0-5 min sketch the memory model, 5-35 min exercises, 35-42 min draw aliasing diagrams together, 42-45 min outlook.

#### Ex 2.1 (C): Predict before you run

Class `Week06Ex21`. Copy the program, but **before running it**, write down the six output lines and draw a memory diagram for `a`, `b`, and `c`. Then run it and compare.

```java
import java.util.Arrays;

public class Week06Ex21 {
    public static void main(String[] args) {
        int[] a = {1, 2, 3};
        int[] b = a;
        int[] c = {1, 2, 3};
        b[1] = 20;
        System.out.println(a[1]);
        System.out.println(a == b);
        System.out.println(a == c);
        System.out.println(Arrays.equals(a, c));

        doubleFirst(c);
        System.out.println(c[0]);

        int n = 5;
        doubleNumber(n);
        System.out.println(n);
    }

    static void doubleFirst(int[] values) {
        values[0] *= 2;
    }

    static void doubleNumber(int x) {
        x *= 2;
    }
}
```

Explain in one sentence each: why does `doubleFirst` change `c`, and why does `doubleNumber` not change `n`? (The tests also call `doubleFirst` directly and check that it changes the array it is given.)

#### Ex 2.2 (C): Rolling dice with `Random`

Class `Week06Ex22`.

```java
static int[] rollDice(Random random, int count)
static int sum(int[] values)
```

`rollDice` rolls `count` dice with `random.nextInt(6) + 1` and returns the results as an array. It uses the `Random` object it is given and does **not** create its own. `main` reads a `seed`, creates **one** `Random` object with that seed, rolls 10 dice, prints the rolls on one line, and then prints their sum.

Example output format (the numbers depend on the seed):

```text
1 5 2 6 3 3 4 1 2 6
Sum: 33
```

Run it twice with the same seed and compare. Why is it useful that `rollDice` receives the `Random` object as a parameter instead of creating one itself?

#### Ex 2.3 (C): A first class: `Point`

Create `Point.java` with two `int` fields `x` and `y` (no methods, no constructor). Then write class `Week06Ex23`:

```java
static Point createPoint(int x, int y)
static String format(Point p)
static double distance(Point a, Point b)
```

- `createPoint` creates a new `Point`, sets its fields, and returns it. (In week 9 you will replace this method with a constructor.)
- `format` returns the text `"(x, y)"`, e.g. `"(3, 4)"`. Build it with `+`.
- `distance` returns the distance between the two points.

`main` reads four integers `x1 y1 x2 y2`, creates both points with `createPoint`, prints both with `format`, and prints the distance with `%.2f`.

Input `3 4 6 8` → Output:

```text
(3, 4)
(6, 8)
Distance: 5.00
```

#### Ex 2.4 (C): Moving a point

Class `Week06Ex24`.

```java
static Point createPoint(int x, int y)
static String format(Point p)
static void move(Point p, int dx, int dy)
```

`move` adds `dx` and `dy` to the fields of the given point. It returns nothing; its result is the changed object. `main` reads `x y dx dy`, creates the point, and prints it before and after the move.

Input `1 2 3 4` → Output:

```text
Before: (1, 2)
After: (4, 6)
```

Why does `move` work without returning anything, while a method `static void increase(int x)` cannot change the caller's variable?

#### Ex 2.5 (C): Fix the `NullPointerException`

Class `Week06Ex25`. `readPoints` should read `n` and then `n` pairs of coordinates and return them as a `Point[]`. It crashes. Explain why and fix it without changing the signatures.

```java
import java.util.Scanner;

public class Week06Ex25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Point[] points = readPoints(sc);
        for (Point p : points) {
            System.out.println(format(p));
        }
    }

    static Point[] readPoints(Scanner sc) {
        int n = sc.nextInt();
        Point[] points = new Point[n];
        for (int i = 0; i < n; i++) {
            points[i].x = sc.nextInt();
            points[i].y = sc.nextInt();
        }
        return points;
    }

    static String format(Point p) {
        return "(" + p.x + ", " + p.y + ")";
    }
}
```

Input `2  1 2  3 4` → Output:

```text
(1, 2)
(3, 4)
```

#### Ex 2.6 (E): `Rectangle`

Create `Rectangle.java` with `int` fields `width` and `height`. Write class `Week06Ex26`:

```java
static Rectangle createRectangle(int width, int height)
static int area(Rectangle r)
static int perimeter(Rectangle r)
```

`main` reads `width height` and prints both values.

Input `3 4` → Output:

```text
Area: 12
Perimeter: 14
```

#### Ex 2.7 (E): Closest to the origin

Class `Week06Ex27`.

```java
static Point[] readPoints(Scanner sc)
static String format(Point p)
static Point closestToOrigin(Point[] points)
```

`readPoints` is your corrected version from Ex 2.5. `closestToOrigin` returns the point object closest to `(0, 0)`, **not a copy**. If two points are equally close, it returns the first one. It may assume the array is not empty. Hint: comparing `x * x + y * y` is enough; you do not need `Math.sqrt`.

Input `3  5 5  -1 2  3 0` → Output:

```text
Closest: (-1, 2)
```

#### Ex 2.8 (X): Shallow and deep copies

Class `Week06Ex28`.

```java
static Point createPoint(int x, int y)
static String format(Point p)
static Point[] copyDeep(Point[] points)
```

`copyDeep` returns a **new** array containing **new** `Point` objects with the same coordinates. In `main`:

1. Create `original` with the points `(1, 2)` and `(3, 4)`.
2. `Point[] deep = copyDeep(original);` then set `deep[0].x = 99;` and print `original[0]`.
3. `Point[] shallow = java.util.Arrays.copyOf(original, original.length);` then set `shallow[0].x = 99;` and print `original[0]` again.

Output:

```text
After deep copy change: (1, 2)
After shallow copy change: (99, 2)
```

Draw the memory diagram for both copies. Why does `Arrays.copyOf` behave differently for `Point[]` than for `int[]`?
