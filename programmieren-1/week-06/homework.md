# Week 6 Homework: Arrays, References, and First Objects

Use the exercises below to practise this week's arrays, references, and objects. Save each public class in a file with the matching class name. Reuse the `Point.java` from the exercises; do not create a second `Point` class in the same folder.

The same rules apply as in the [exercises](exercises.md#rules-for-this-week-compute-in-methods-print-in-main): the **required methods** compute and **return** their results without printing; `main` reads the input, calls the methods, and prints in the format shown. The automatic tests call the methods directly and also run `main`. Use the exact names and signatures.

The corresponding JUnit checks are documented in [tests/README.md](tests/README.md).

## Daily exercises

Try one exercise each day. Trace or predict the result before running your program, then test it with the examples and one additional input of your own.

### Day 1: Trace an array loop

Create `Week06Daily1.java`.

```java
static int[] buildSequence(int length)
```

`buildSequence` uses the loop below and returns the array. Before running anything, write down the contents of `a` after each loop iteration for `length = 5` in a table (`i`, `a[i - 1]`, `a[i]`). Then let `main` print `buildSequence(5)` on one line, separated by spaces, and compare. You may assume `length` is at least 1.

```java
int[] a = new int[length];
a[0] = 1;
for (int i = 1; i < a.length; i++) {
    a[i] = a[i - 1] + i;
}
```

Expected output:

```text
1 2 4 7 11
```

### Day 2: Even first, then odd

Create `Week06Daily2.java`.

```java
static int[] readValues(Scanner sc)
static int[] evens(int[] values)
static int[] odds(int[] values)
```

`evens` returns a new array containing exactly the even values, in their original order. `odds` does the same for odd values. Because an array cannot grow, first **count** the matching values, then create an array of that size, then fill it. `main` prints both arrays with a label.

Input `5  3 4 5 2 7` → Output:

```text
Even: 4 2
Odd: 3 5 7
```

If there are no even (or odd) values, the method returns an empty array and the line contains only the label, e.g. `Even:`. Watch out for negative odd numbers: `-3 % 2` is `-1`, not `1`.

### Day 3: Running sums

Create `Week06Daily3.java`.

```java
static int[] readValues(Scanner sc)
static int[] runningSums(int[] values)
```

`runningSums` returns a **new** array whose element `i` is the sum of the input elements `0` to `i`. It must not change `values`.

Input `4  1 2 3 4` → Output:

```text
1 3 6 10
```

### Day 4: Aliasing puzzle with objects

Create `Week06Daily4.java`. Copy the code below into `main`, add the method `static void move(Point p, int dx, int dy)`, and **predict all four output lines before running**. Then add a comment with a memory diagram (ASCII is fine) that explains each line.

```java
Point p = new Point();
p.x = 1;
p.y = 2;
Point q = p;
Point r = new Point();
r.x = 1;
r.y = 2;

q.x = 5;
move(r, 1, 1);

System.out.println(p.x + " " + p.y);
System.out.println(r.x + " " + r.y);
System.out.println(p == q);
System.out.println(p == r);
```

### Day 5: Dice statistics with a seed

Create `Week06Daily5.java`.

```java
static int[] countRolls(Random random, int count)
```

`countRolls` rolls `count` dice with `random.nextInt(6) + 1` using the given `Random` object and returns a counter array of length 7 (index = face, index 0 unused). `main` reads a `seed`, creates one `Random` object, calls `countRolls(random, 100)`, and prints the frequencies in the format `face: count`, one per line, from `1` to `6`. The six counts must add up to 100. The beginning of the output looks like this (the counts depend on the seed):

```text
1: 17
2: 15
...
```

## Homework assignments

### Assignment 1: Grade statistics

Create `GradeStatistics.java`.

```java
static double[] readGrades(Scanner sc, int n)
static double average(double[] grades)
static double best(double[] grades)
static double worst(double[] grades)
static int countPassed(double[] grades)
```

- `readGrades` reads `n` grades and returns them.
- `best` returns the smallest grade (German scale: 1.0 is best), `worst` the largest.
- `countPassed` returns the number of grades ≤ 4.0.
- `average`, `best`, and `worst` may assume the array is not empty.

`main` reads `n`. If `n` is 0 or negative, it prints only `Invalid input`. Otherwise it reads the grades and prints:

Input `4  1.3 2.7 5.0 4.0` → Output:

```text
Average: 3.25
Best: 1.3
Worst: 5.0
Passed: 3
```

**Acceptance criteria:** exact signatures; no required method prints; the output format matches exactly; the program does not crash for `n = 1` or `n = 0`.

### Assignment 2: Array toolbox

Create `ArrayTools.java` with the following `public static` methods. `ArrayTools` needs no `main` method; the tests call the methods directly. You may add a `main` method for your own experiments.

| Method | Behaviour |
| --- | --- |
| `int sum(int[] values)` | Sum of all elements; `0` for an empty array |
| `int indexOf(int[] values, int target)` | Index of the first occurrence, or `-1` |
| `int countGreaterThan(int[] values, int limit)` | Number of elements strictly greater than `limit` |
| `boolean isSorted(int[] values)` | `true` if the values never decrease (`{1, 2, 2, 5}` is sorted); empty and one-element arrays are sorted |
| `void reverse(int[] values)` | Reverses the array **in place** |
| `int[] reversed(int[] values)` | Returns a **new** reversed array and leaves the parameter unchanged |

**Acceptance criteria:** exact method names and signatures; no method prints anything; `reversed` does not change its parameter; the methods work for empty arrays.

### Assignment 3: Dice simulation

Create `DiceStatistics.java`.

```java
static int[] simulate(Random random, int count)
static int mostFrequent(int[] counts)
```

- `simulate` rolls `count` dice with `random.nextInt(6) + 1`, using only the given `Random` object, and returns a counter array of length 7 (index = face, index 0 unused).
- `mostFrequent` gets such a counter array and returns the face (1 to 6) with the highest count. If several faces are equally frequent, it returns the smallest one.

`main` reads a `seed` and the number of rolls `n`. If `n` is 0 or negative, it prints only `Invalid input`. Otherwise it creates **one** `Random` object with the seed, calls both methods, and prints:

```text
1: 3
2: 1
3: 2
4: 2
5: 0
6: 2
Most frequent: 1
```

**Acceptance criteria:** exact signatures; `main` creates exactly one `Random` object; with the same seed the output is always the same.

### Assignment 4: Grade book with objects

Create `Student.java` with two fields: `String name` and `double grade`. Then create `GradeBook.java`:

```java
static Student createStudent(String name, double grade)
static Student[] readStudents(Scanner sc, int n)
static Student findBest(Student[] students)
static double average(Student[] students)
static Student[] passed(Student[] students)
```

- `readStudents` reads `n` lines, each with a name (one word, read with `sc.next()`) and a grade, and returns one `Student` object per line.
- `findBest` returns the student object with the smallest grade (the first one if there is a tie), not a copy.
- `passed` returns a new array with the students whose grade is ≤ 4.0, in their original order (empty if nobody passed). Count first, then fill, as in Daily 2.
- `findBest` and `average` may assume the array is not empty.

`main` reads `n`. If `n` is 0 or negative, it prints only `Invalid input`. Otherwise:

Input:

```text
3
Alice 1.3
Bob 4.3
Chen 2.0
```

Output:

```text
Best: Alice (1.3)
Average: 2.53
Passed: Alice Chen
```

If nobody passed, the last line is `Passed:`.

**Acceptance criteria:** exact signatures; each student is a separate `Student` object; no required method prints.

### Assignment 5 (optional challenge): Second largest value

Create `SecondLargest.java`.

```java
static boolean hasSecondLargest(int[] values)
static int secondLargest(int[] values)
```

`hasSecondLargest` returns `true` if the array contains at least two **distinct** values. `secondLargest` returns the second-largest distinct value; it may assume that one exists. Solve `secondLargest` in a **single pass** without sorting. `main` reads `n` and `n` integers and prints the result, or `None`.

| Input | Output |
| --- | --- |
| `5  4 9 2 9 7` | `Second largest: 7` |
| `3  5 5 5` | `None` |
| `1  8` | `None` |
| `3  -3 -1 -2` | `Second largest: -2` |
