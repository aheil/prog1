# Exercises

## Week 7: Strings and Objects with Behaviour

**Homework:** See the separate [homework and daily exercises](homework.md).

**Goals:** process text with `String` methods, compare strings correctly, build strings with `StringBuilder`, and write your own classes with constructors, instance methods, `private` fields, getters, and `toString`.

**Tiers:** **C** = core (everyone), **E** = extension (fast students / homework), **X** = challenge (optional).

***

### Rules for this week: everything is unit tested

All exercises are checked by **automatic unit tests** (JUnit). The tests call your methods and constructors directly and do not read console output. Follow these rules exactly:

- Use the **exact** class names, method names, parameter types, return types, and visibility given. A typo means the test does not compile.
- Required methods **return** their result. They **do not print** and **do not read input**.
- Session 1: all required methods are `public static` and live in the given class (e.g., `Week07Ex11`). You may add a `main` method to try things out; the tests ignore it.
- Session 2: required methods are `public` **instance methods** (no `static`), and fields are `private`. Each class goes into its own file (`Book.java`, `Account.java`, ...).
- Never change a parameter that is passed in (for strings this is impossible anyway, they are immutable).
- Unless stated otherwise, parameters are never `null`.
- Do not use regular expressions (except the plain `split(",")` / `split(" ")` stated in an exercise) and do not use `StringBuilder.reverse()` unless the exercise allows it.

Each exercise lists **examples**. The tests use these examples plus further hidden cases, especially edge cases (empty string, single character, value at the boundary). Test those yourself.

***

### Session 1: Strings

Time plan: 0-25 min handout, 25-40 min exercises, 40-45 min `StringBuilder` and common mistakes.

#### Ex 1.1 (C): Counting characters

Class `Week07Ex11`.

```java
public static int countVowels(String s)
public static int countChar(String s, char c)
public static int countDigits(String s)
```

- `countVowels` counts the vowels `a e i o u`, **upper and lower case**.
- `countChar` counts how often `c` occurs in `s` (case-sensitive).
- `countDigits` counts characters for which `Character.isDigit` is true.

| Call | Result |
| --- | --- |
| `countVowels("Programming")` | `3` |
| `countVowels("AEIOU xyz")` | `5` |
| `countVowels("")` | `0` |
| `countChar("banana", 'a')` | `3` |
| `countChar("banana", 'A')` | `0` |
| `countDigits("R2-D2 and C-3PO")` | `3` |

#### Ex 1.2 (C): Splitting an e-mail address

Class `Week07Ex12`.

```java
public static boolean isValidEmail(String email)
public static String userPart(String email)
public static String domainPart(String email)
```

- `isValidEmail` returns `true` if `email` contains **exactly one** `@`, at least one character before it, and at least one `.` somewhere **after** it that is neither directly after the `@` nor the last character.
- `userPart` returns the text before the `@`, `domainPart` the text after it. Both may assume a valid address.

| Call | Result |
| --- | --- |
| `isValidEmail("ada@example.org")` | `true` |
| `isValidEmail("ada@@example.org")` | `false` |
| `isValidEmail("@example.org")` | `false` |
| `isValidEmail("ada@example")` | `false` |
| `isValidEmail("ada@.org")` | `false` |
| `isValidEmail("ada@example.")` | `false` |
| `userPart("ada@example.org")` | `"ada"` |
| `domainPart("ada@example.org")` | `"example.org"` |

Hint: `indexOf` and `lastIndexOf` tell you whether there is more than one `@`.

#### Ex 1.3 (C): Comparing strings

Class `Week07Ex13`.

```java
public static boolean isYes(String answer)
public static String firstAlphabetically(String a, String b)
public static boolean sameIgnoringSpaces(String a, String b)
```

- `isYes` returns `true` if `answer`, after removing leading and trailing whitespace, equals `yes`, `y`, or `ja`, **ignoring case**.
- `firstAlphabetically` returns whichever of `a` and `b` comes first according to `compareTo`. If they are equal, return `a`.
- `sameIgnoringSpaces` returns `true` if both strings are equal after **all** space characters `' '` have been removed (case-sensitive).

| Call | Result |
| --- | --- |
| `isYes("  YES ")` | `true` |
| `isYes("Ja")` | `true` |
| `isYes("yess")` | `false` |
| `firstAlphabetically("pear", "fig")` | `"fig"` |
| `firstAlphabetically("Zebra", "apple")` | `"Zebra"` (upper case comes before lower case) |
| `sameIgnoringSpaces("a b c", "abc")` | `true` |
| `sameIgnoringSpaces("abc", "ABC")` | `false` |

You must not use `==` to compare strings.

#### Ex 1.4 (C): Reverse and palindrome

Class `Week07Ex14`.

```java
public static String reverse(String s)
public static boolean isPalindrome(String s)
```

- `reverse` returns `s` backwards. Use a loop with `StringBuilder` (`sb.reverse()` is **not** allowed here).
- `isPalindrome` returns `true` if `s` reads the same forwards and backwards, **ignoring case and all characters that are not letters** (`Character.isLetter`).

| Call | Result |
| --- | --- |
| `reverse("Java")` | `"avaJ"` |
| `reverse("")` | `""` |
| `isPalindrome("Anna")` | `true` |
| `isPalindrome("A man, a plan, a canal: Panama")` | `true` |
| `isPalindrome("Java")` | `false` |
| `isPalindrome("")` | `true` |

#### Ex 1.5 (C): Parsing a CSV line

Class `Week07Ex15`.

```java
public static String name(String line)
public static int age(String line)
public static String city(String line)
public static String format(String line)
```

A line has the form `name,age,city`, e.g. `"Ada,36,London"`. Parts may have leading or trailing spaces, which must be removed.

- `name`, `age`, `city` return the respective part (`age` as an `int`, use `Integer.parseInt`).
- `format` returns `"<name> (<age>) from <city>"`.

| Call | Result |
| --- | --- |
| `name("Ada,36,London")` | `"Ada"` |
| `age(" Ada , 36 , London ")` | `36` |
| `city(" Ada , 36 , London ")` | `"London"` |
| `format("Grace, 85,New York")` | `"Grace (85) from New York"` |

#### Ex 1.6 (C): Capitalising words

Class `Week07Ex16`.

```java
public static String capitalize(String word)
public static String capitalizeWords(String sentence)
public static int countWords(String sentence)
```

- `capitalize` returns the word with the first character in upper case and **all other characters in lower case**. An empty string stays empty.
- `capitalizeWords` capitalises every word. Words are separated by **single** spaces; the sentence has no leading or trailing spaces.
- `countWords` returns the number of words. Words may be separated by **one or more** spaces, and there may be leading or trailing spaces. A blank string has `0` words. (Do not use `split` here; walk through the characters.)

| Call | Result |
| --- | --- |
| `capitalize("jAVA")` | `"Java"` |
| `capitalize("x")` | `"X"` |
| `capitalize("")` | `""` |
| `capitalizeWords("hello big world")` | `"Hello Big World"` |
| `countWords("  hello   big world ")` | `3` |
| `countWords("   ")` | `0` |

#### Ex 1.7 (E): Caesar cipher

Class `Week07Ex17`.

```java
public static String encrypt(String text, int shift)
public static String decrypt(String text, int shift)
```

`encrypt` shifts every letter `a-z` and `A-Z` by `shift` positions in the alphabet, wrapping around (`z` + 1 → `a`). Case is preserved; all other characters stay unchanged. `shift` may be any value from `0` to `25`. `decrypt` reverses `encrypt`.

| Call | Result |
| --- | --- |
| `encrypt("abc", 1)` | `"bcd"` |
| `encrypt("Hello, World!", 3)` | `"Khoor, Zruog!"` |
| `encrypt("xyz", 3)` | `"abc"` |
| `decrypt("Khoor, Zruog!", 3)` | `"Hello, World!"` |

Hint: `(char) ('a' + (c - 'a' + shift) % 26)`.

#### Ex 1.8 (E): Run-length encoding

Class `Week07Ex18`.

```java
public static String compress(String s)
public static String expand(String s)
```

- `compress` replaces each run of equal characters with the character followed by the run length: `"aaabccdddd"` → `"a3b1c2d4"`. The input contains only letters.
- `expand` reverses it. Counts may have more than one digit: `"x12"` → twelve `x`.

| Call | Result |
| --- | --- |
| `compress("aaabccdddd")` | `"a3b1c2d4"` |
| `compress("")` | `""` |
| `compress("abc")` | `"a1b1c1"` |
| `expand("a3b1c2d4")` | `"aaabccdddd"` |
| `expand("x12")` | `"xxxxxxxxxxxx"` |

#### Ex 1.9 (X): Anagrams

Class `Week07Ex19`.

```java
public static boolean isAnagram(String a, String b)
```

Returns `true` if `a` and `b` contain the same letters with the same frequencies, ignoring case and ignoring all non-letters. Use an `int[26]` counting array.

| Call | Result |
| --- | --- |
| `isAnagram("Listen", "Silent")` | `true` |
| `isAnagram("Dormitory", "dirty room")` | `true` |
| `isAnagram("abc", "abd")` | `false` |

***

### Session 2: Objects with behaviour

Time plan: 0-28 min handout, 28-42 min exercises, 42-45 min `toString` and outlook.

Every class in this session goes into **its own file**. All fields are `private`. The tests create objects with `new`, call the methods, and check the results; they never access fields directly.

#### Ex 2.1 (C): Point with behaviour

File `Point.java`.

```java
public Point(int x, int y)
public Point()                          // the origin (0, 0); use this(...)
public int getX()
public int getY()
public double distanceTo(Point other)
public void move(int dx, int dy)
public String toString()                // "(x, y)"
```

| Code | Result |
| --- | --- |
| `new Point(3, 4).toString()` | `"(3, 4)"` |
| `new Point().toString()` | `"(0, 0)"` |
| `new Point(0, 0).distanceTo(new Point(3, 4))` | `5.0` |
| `p = new Point(1, 1); p.move(2, -3); p.toString()` | `"(3, -2)"` |

`distanceTo` must not change either point.

#### Ex 2.2 (C): Book

File `Book.java`.

```java
public Book(String title, String author, int pages)
public String getTitle()
public String getAuthor()
public int getPages()
public boolean isLong()                 // more than 300 pages
public String toString()                // "<title> by <author> (<pages> pages)"
```

`title` and `author` have no setters; they cannot change after construction.

| Code | Result |
| --- | --- |
| `new Book("Dune", "Frank Herbert", 412).toString()` | `"Dune by Frank Herbert (412 pages)"` |
| `new Book("Dune", "Frank Herbert", 412).isLong()` | `true` |
| `new Book("Momo", "Michael Ende", 300).isLong()` | `false` |

#### Ex 2.3 (C): Bank account with an invariant

File `Account.java`. Amounts are in **cents** (`int`). The invariant: **the balance is never negative.**

```java
public Account(String owner)                     // balance 0
public Account(String owner, int initialBalance) // negative initial balance → 0
public String getOwner()
public int getBalance()
public boolean deposit(int amount)
public boolean withdraw(int amount)
public boolean transferTo(Account target, int amount)
public String toString()                         // "<owner>: <euros>.<cents> EUR"
```

- `deposit` adds `amount` if it is `> 0` and returns `true`; otherwise it changes nothing and returns `false`.
- `withdraw` subtracts `amount` if `0 < amount <= balance` and returns `true`; otherwise it changes nothing and returns `false`.
- `transferTo` moves `amount` from this account to `target`, using `withdraw` and `deposit`. If the withdrawal fails, **neither** account changes and the result is `false`.
- `toString` always prints two digits for the cents: `1205` → `"Ada: 12.05 EUR"`, `7` → `"Ada: 0.07 EUR"`.

| Code | Result |
| --- | --- |
| `a = new Account("Ada"); a.deposit(500); a.getBalance()` | `500` |
| `a.deposit(-10)` | `false`, balance unchanged |
| `a.withdraw(600)` | `false`, balance unchanged |
| `new Account("Bob", -100).getBalance()` | `0` |
| `new Account("Ada", 1205).toString()` | `"Ada: 12.05 EUR"` |

#### Ex 2.4 (C): Rectangle

File `Rectangle.java`. Width and height are always **at least 1**: any smaller value passed to the constructor or `setWidth`/`setHeight` is replaced by `1`.

```java
public Rectangle(int width, int height)
public Rectangle(int side)                       // a square; use this(...)
public int getWidth()
public int getHeight()
public void setWidth(int width)
public void setHeight(int height)
public int area()
public int perimeter()
public boolean isSquare()
public void scale(int factor)                    // factor < 1 → no change
public boolean fitsInside(Rectangle other)       // without rotating
public String toString()                         // "<width>x<height>"
```

| Code | Result |
| --- | --- |
| `new Rectangle(3, 4).area()` | `12` |
| `new Rectangle(3, 4).perimeter()` | `14` |
| `new Rectangle(5).isSquare()` | `true` |
| `new Rectangle(0, -2).toString()` | `"1x1"` |
| `r = new Rectangle(3, 4); r.scale(2); r.toString()` | `"6x8"` |
| `new Rectangle(3, 4).fitsInside(new Rectangle(3, 5))` | `true` |
| `new Rectangle(3, 4).fitsInside(new Rectangle(4, 3))` | `false` |

#### Ex 2.5 (C): Counter

File `Counter.java`. A counter counts from `0` up to a maximum and then wraps around to `0` (like a lap counter or a clock digit).

```java
public Counter(int max)                          // max < 1 → 1
public int getValue()
public int getMax()
public void increment()                          // max → 0
public void reset()
public String toString()                         // "<value>/<max>"
```

| Code | Result |
| --- | --- |
| `c = new Counter(2); c.getValue()` | `0` |
| `c.increment(); c.increment(); c.getValue()` | `2` |
| `c.increment(); c.getValue()` | `0` |
| `new Counter(9).toString()` | `"0/9"` |

#### Ex 2.6 (E): Time of day

File `Time.java`. Stores a time as hours `0-23` and minutes `0-59`.

```java
public Time(int hours, int minutes)              // out of range → 0:00
public int getHours()
public int getMinutes()
public void addMinutes(int minutes)              // minutes >= 0, wraps past midnight
public boolean isBefore(Time other)
public int minutesUntil(Time other)              // forwards, possibly over midnight, 0..1439
public String toString()                         // "HH:MM" with leading zeros
```

| Code | Result |
| --- | --- |
| `new Time(9, 5).toString()` | `"09:05"` |
| `new Time(25, 0).toString()` | `"00:00"` |
| `t = new Time(23, 50); t.addMinutes(20); t.toString()` | `"00:10"` |
| `new Time(8, 0).isBefore(new Time(8, 1))` | `true` |
| `new Time(22, 0).minutesUntil(new Time(1, 30))` | `210` |

Hint: store the time internally as total minutes since midnight. The tests only use the public methods, so the inside of the class is your choice. This is what encapsulation is for.

#### Ex 2.7 (E): Student with grades

File `Student.java`. Grades follow the German scale `1.0` (best) to `5.0`; a grade is passed if it is `<= 4.0`. A student can hold at most 10 grades.

```java
public Student(String name, int matriculationNumber)
public String getName()
public int getMatriculationNumber()
public boolean addGrade(double grade)            // false if not in 1.0..5.0 or already 10 grades
public int getGradeCount()
public double average()                          // 0.0 if no grades
public double bestGrade()                        // smallest value; 0.0 if no grades
public int passedCount()
public String toString()                         // "<name> (<number>)"
```

Use a `private double[] grades = new double[10];` and a `private int count;` internally.

| Code | Result |
| --- | --- |
| `s = new Student("Ada", 123456); s.addGrade(1.3); s.addGrade(2.7); s.average()` | `2.0` |
| `s.addGrade(6.0)` | `false` |
| `s.bestGrade()` | `1.3` |
| `s.addGrade(5.0); s.passedCount()` | `2` |

#### Ex 2.8 (X): Fraction

File `Fraction.java`. A fraction is always stored **reduced** and with a **positive denominator**.

```java
public Fraction(int numerator, int denominator)  // denominator 0 → treat as 1
public int getNumerator()
public int getDenominator()
public Fraction add(Fraction other)              // returns a NEW fraction
public Fraction multiply(Fraction other)         // returns a NEW fraction
public boolean equals(Fraction other)
public double toDouble()
public String toString()                         // "n/d", or just "n" if d == 1
```

| Code | Result |
| --- | --- |
| `new Fraction(2, 4).toString()` | `"1/2"` |
| `new Fraction(3, -6).toString()` | `"-1/2"` |
| `new Fraction(1, 2).add(new Fraction(1, 3)).toString()` | `"5/6"` |
| `new Fraction(2, 3).multiply(new Fraction(3, 2)).toString()` | `"1"` |
| `new Fraction(1, 2).equals(new Fraction(3, 6))` | `true` |
| `new Fraction(1, 4).toDouble()` | `0.25` |

`add` and `multiply` must not change `this` or `other`. Write a `private static int gcd(int a, int b)` helper.
