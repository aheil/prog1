# Week 7 Homework: Strings and Objects with Behaviour

Use the exercises below to practise this week's string methods and your own classes with constructors, instance methods, and `private` fields. Save each public class in a file with the matching class name. Do not reuse the class names from the [exercises](exercises.md) (`Point`, `Book`, `Account`, `Rectangle`, `Counter`, `Time`, `Student`, `Fraction`) for different classes in the same folder.

The same rules apply as in the [exercises](exercises.md#rules-for-this-week-everything-is-unit-tested): all required methods **return** their results, they **do not print** and **do not read input**. The automatic unit tests call your methods and constructors directly; a `main` method is optional and ignored by the tests. Use the exact names, signatures, and visibility.

The corresponding JUnit checks are documented in [tests/README.md](tests/README.md).

## Daily exercises

Try one exercise each day. Predict the result before running your code, then test it with the examples and at least one edge case of your own (empty string, single character, boundary value).

### Day 1: Trace a string loop

Create `Week07Daily1.java`.

```java
public static String mystery(String s)
```

`mystery` uses the loop below and returns the result. Before running anything, write down the values of `i`, `c`, and `result` after each iteration for `s = "Java"` in a table. Then check your prediction with a small `main`.

```java
String result = "";
for (int i = 0; i < s.length(); i++) {
    char c = s.charAt(i);
    if (i % 2 == 0) {
        result = result + Character.toUpperCase(c);
    } else {
        result = c + result;
    }
}
return result;
```

| Call | Result |
| --- | --- |
| `mystery("Java")` | `"aaJV"` |
| `mystery("")` | `""` |
| `mystery("x")` | `"X"` |

### Day 2: Initials

Create `Week07Daily2.java`.

```java
public static String initials(String fullName)
```

`initials` returns the first letter of every word in upper case, each followed by a dot. Words are separated by one or more spaces; there may be leading or trailing spaces. A blank name returns `""`.

| Call | Result |
| --- | --- |
| `initials("Ada Lovelace")` | `"A.L."` |
| `initials("  grace   brewster murray hopper ")` | `"G.B.M.H."` |
| `initials("alan")` | `"A."` |
| `initials("   ")` | `""` |

### Day 3: Hiding characters

Create `Week07Daily3.java`.

```java
public static String maskCardNumber(String number)
public static String censor(String text, String word)
```

- `maskCardNumber` replaces every digit except the **last four digits** with `*`. All other characters (spaces, dashes) stay unchanged. With four or fewer digits nothing is replaced.
- `censor` replaces every occurrence of `word` in `text` with as many `*` as `word` has characters (case-sensitive). `word` is not empty.

| Call | Result |
| --- | --- |
| `maskCardNumber("1234 5678 9012 3456")` | `"**** **** **** 3456"` |
| `maskCardNumber("12-34")` | `"12-34"` |
| `censor("this is bad, very bad", "bad")` | `"this is ***, very ***"` |
| `censor("nothing here", "bad")` | `"nothing here"` |

### Day 4: `this` and constructors puzzle

Create `Week07Daily4.java` and the class `Lamp.java` below. **Predict all three return values of `Week07Daily4.check()` before running.** Then fix `Lamp` so that every constructor works as the comments describe, and add a comment explaining what went wrong.

```java
public class Lamp {
    private boolean on;
    private int brightness;

    public Lamp(boolean on, int brightness) {   // stores both values
        on = on;
        brightness = brightness;
    }

    public Lamp() {                             // off, brightness 50
        this(false, 50);
    }

    public boolean isOn() { return on; }
    public int getBrightness() { return brightness; }
    public String toString() { return (on ? "on" : "off") + " " + brightness; }
}
```

```java
public static String check() {
    Lamp a = new Lamp(true, 80);
    Lamp b = new Lamp();
    return a + " / " + b + " / " + a.isOn();
}
```

After your fix:

| Call | Result |
| --- | --- |
| `Week07Daily4.check()` | `"on 80 / off 50 / true"` |
| `new Lamp(true, 30).getBrightness()` | `30` |

### Day 5: A temperature class

Create `Temperature.java`. A temperature is stored in degrees Celsius and can never be below absolute zero, `-273.15`. Smaller values are replaced by `-273.15`.

```java
public Temperature(double celsius)
public double getCelsius()
public double getFahrenheit()                 // celsius * 9 / 5 + 32
public void setCelsius(double celsius)        // same rule as the constructor
public boolean isFreezing()                   // celsius <= 0
public String toString()                      // "<celsius> °C", e.g. "21.5 °C"
```

| Code | Result |
| --- | --- |
| `new Temperature(100).getFahrenheit()` | `212.0` |
| `new Temperature(-300).getCelsius()` | `-273.15` |
| `new Temperature(0).isFreezing()` | `true` |
| `new Temperature(21.5).toString()` | `"21.5 °C"` |

## Homework assignments

### Assignment 1: Text statistics

Create `TextStatistics.java` with the following `public static` methods.

| Method | Behaviour |
| --- | --- |
| `int countWords(String text)` | Number of words; words are separated by one or more spaces; `0` for a blank text |
| `String longestWord(String text)` | The longest word; if several are equally long, the first one; `""` for a blank text |
| `int countSentences(String text)` | Number of characters `.`, `!`, `?` |
| `String mostFrequentLetter(String text)` | The letter `a`-`z` (ignoring case) that occurs most often, as a one-character lower-case string; on a tie the alphabetically first; `""` if there are no letters |

| Call | Result |
| --- | --- |
| `countWords("  The quick  brown fox ")` | `4` |
| `longestWord("The quick brown fox")` | `"quick"` |
| `countSentences("Hi! How are you? Fine.")` | `3` |
| `mostFrequentLetter("Hello World")` | `"l"` |
| `mostFrequentLetter("123")` | `""` |

**Acceptance criteria:** exact method names and signatures; no method prints anything; all methods work for the empty string.

### Assignment 2: Password checker

Create `PasswordChecker.java`.

```java
public static boolean hasMinLength(String password, int min)
public static boolean hasUpperAndLower(String password)
public static boolean hasDigit(String password)
public static boolean hasSpecial(String password)
public static int strength(String password)
public static String rating(String password)
```

- `hasSpecial` is `true` if the password contains at least one character that is neither a letter nor a digit nor a space.
- `strength` returns the number of fulfilled rules out of these four: length at least 8, upper **and** lower case letters, a digit, a special character (`0` to `4`).
- `rating` returns `"weak"` for strength 0-1, `"medium"` for 2-3, and `"strong"` for 4.

| Call | Result |
| --- | --- |
| `strength("abc")` | `0` |
| `strength("abcdefgh")` | `1` |
| `strength("Abcdefg1")` | `3` |
| `rating("Abcdefg1!")` | `"strong"` |
| `rating("password")` | `"weak"` |

**Acceptance criteria:** exact signatures; `strength` reuses the four check methods; no method prints anything.

### Assignment 3: Product with stock

Create `Product.java`. Prices are in **cents**. Invariants: the price is never negative, and the stock is never negative.

```java
public Product(String name, int price)               // stock 0; negative price → 0
public Product(String name, int price, int stock)    // negative stock → 0; use this(...)
public String getName()
public int getPrice()
public int getStock()
public void setPrice(int price)                      // negative → no change
public boolean restock(int amount)                   // amount > 0, otherwise false
public boolean sell(int amount)                      // 0 < amount <= stock, otherwise false
public int stockValue()                              // price * stock
public String toString()                             // "<name>: <euros>.<cents> EUR (<stock> in stock)"
```

| Code | Result |
| --- | --- |
| `new Product("Pen", 199, 10).stockValue()` | `1990` |
| `new Product("Pen", -5).getPrice()` | `0` |
| `p = new Product("Pen", 199, 3); p.sell(5)` | `false`, stock stays `3` |
| `p.sell(3); p.getStock()` | `0` |
| `new Product("Pen", 199, 10).toString()` | `"Pen: 1.99 EUR (10 in stock)"` |

**Acceptance criteria:** all fields `private`; `name` has no setter; failed operations change nothing; cents always have two digits in `toString`.

### Assignment 4: Playlist with songs

Create `Song.java` and `Playlist.java`.

```java
// Song.java
public Song(String title, String artist, int seconds)   // seconds < 1 → 1
public String getTitle()
public String getArtist()
public int getSeconds()
public String getDuration()                             // "m:ss", e.g. "3:07"
public String toString()                                // "<artist> - <title> (<m:ss>)"
```

```java
// Playlist.java
public Playlist(String name, int capacity)              // capacity < 1 → 1
public String getName()
public int size()
public boolean add(Song song)                           // false if full
public Song get(int index)                              // null if index is invalid
public int totalSeconds()
public Song longest()                                   // first on a tie; null if empty
public int countByArtist(String artist)                 // compare with equalsIgnoreCase
public String toString()                                // "<name> (<size> songs, <total m:ss>)"
```

`Playlist` stores the songs in a `private Song[] songs` array of length `capacity` and a `private int count`, like `Student` in Ex 2.7.

| Code | Result |
| --- | --- |
| `new Song("Intro", "XX", 187).getDuration()` | `"3:07"` |
| `new Song("Intro", "XX", 187).toString()` | `"XX - Intro (3:07)"` |
| playlist `"Mix"` with capacity 2 after adding songs of 187 s and 65 s: `totalSeconds()` | `252` |
| the same playlist: `add(...)` a third song | `false` |
| the same playlist: `toString()` | `"Mix (2 songs, 4:12)"` |
| the same playlist: `get(5)` | `null` |

**Acceptance criteria:** exact signatures; all fields `private`; `get` and `longest` return the stored object, not a copy; no method prints anything.

### Assignment 5 (optional challenge): Roman numerals

Create `RomanNumerals.java`.

```java
public static String toRoman(int number)
public static int fromRoman(String roman)
```

`toRoman` converts a number from `1` to `3999` into Roman numerals using the subtractive form (`IV`, `IX`, `XL`, `XC`, `CD`, `CM`); it returns `""` for numbers outside this range. `fromRoman` converts a valid Roman numeral (upper case) back.

| Call | Result |
| --- | --- |
| `toRoman(1994)` | `"MCMXCIV"` |
| `toRoman(4)` | `"IV"` |
| `toRoman(0)` | `""` |
| `fromRoman("MMXXVI")` | `2026` |
| `fromRoman("XLII")` | `42` |

Hint: two parallel arrays `{1000, 900, 500, ...}` and `{"M", "CM", "D", ...}` solve `toRoman` with one loop.
