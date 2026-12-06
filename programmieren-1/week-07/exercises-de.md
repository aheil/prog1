# Übungen

## Woche 7: Strings und Objekte mit Verhalten

**Hausaufgabe:** Siehe die separaten [Hausaufgaben und täglichen Übungen](homework-de.md).

**Ziele:** Texte mit `String`-Methoden verarbeiten, Strings korrekt vergleichen, Strings mit `StringBuilder` zusammenbauen und eigene Klassen mit Konstruktoren, Instanzmethoden, `private`-Attributen, Gettern und `toString` schreiben.

**Stufen:** **C** = Kern (alle), **E** = Erweiterung (schnelle Studierende / Hausaufgabe), **X** = Herausforderung (optional).

> **Hinweis:** Diese Übungen sind identisch mit der englischen Fassung ([exercises.md](exercises.md)) und werden mit denselben Tests geprüft. Klassennamen, Methodennamen und erwartete Rückgabewerte (auch englische Texte wie `"pages"` oder `"from"`) müssen daher **exakt** wie angegeben übernommen werden.

***

### Regeln für diese Woche: Alles wird mit Unit-Tests geprüft

Alle Übungen werden mit **automatischen Unit-Tests** (JUnit) geprüft. Die Tests rufen Ihre Methoden und Konstruktoren direkt auf und lesen keine Konsolenausgabe. Halten Sie sich genau an diese Regeln:

- Verwenden Sie **exakt** die angegebenen Klassennamen, Methodennamen, Parametertypen, Rückgabetypen und Sichtbarkeiten. Ein Tippfehler bedeutet, dass der Test nicht kompiliert.
- Geforderte Methoden **liefern** ihr Ergebnis **zurück**. Sie **geben nichts aus** und **lesen keine Eingabe**.
- Termin 1: Alle geforderten Methoden sind `public static` und stehen in der angegebenen Klasse (z. B. `Week07Ex11`). Sie dürfen eine `main`-Methode zum Ausprobieren ergänzen; die Tests ignorieren sie.
- Termin 2: Geforderte Methoden sind `public` **Instanzmethoden** (ohne `static`), und Attribute sind `private`. Jede Klasse kommt in eine eigene Datei (`Book.java`, `Account.java`, ...).
- Verändern Sie niemals einen übergebenen Parameter (bei Strings ist das ohnehin unmöglich, sie sind unveränderlich).
- Sofern nicht anders angegeben, sind Parameter nie `null`.
- Verwenden Sie keine regulären Ausdrücke (außer dem in einer Übung genannten einfachen `split(",")` / `split(" ")`) und kein `StringBuilder.reverse()`, sofern die Übung es nicht erlaubt.

Jede Übung enthält **Beispiele**. Die Tests verwenden diese Beispiele sowie weitere, verborgene Fälle, insbesondere Randfälle (leerer String, einzelnes Zeichen, Wert an der Grenze). Testen Sie diese selbst.

***

### Termin 1: Strings

Zeitplan: 0-25 min Handout, 25-40 min Übungen, 40-45 min `StringBuilder` und häufige Fehler.

#### Ex 1.1 (C): Zeichen zählen

Klasse `Week07Ex11`.

```java
public static int countVowels(String s)
public static int countChar(String s, char c)
public static int countDigits(String s)
```

- `countVowels` zählt die Vokale `a e i o u`, **in Groß- und Kleinschreibung**.
- `countChar` zählt, wie oft `c` in `s` vorkommt (Groß-/Kleinschreibung wird unterschieden).
- `countDigits` zählt die Zeichen, für die `Character.isDigit` wahr ist.

| Aufruf | Ergebnis |
| --- | --- |
| `countVowels("Programming")` | `3` |
| `countVowels("AEIOU xyz")` | `5` |
| `countVowels("")` | `0` |
| `countChar("banana", 'a')` | `3` |
| `countChar("banana", 'A')` | `0` |
| `countDigits("R2-D2 and C-3PO")` | `3` |

#### Ex 1.2 (C): Eine E-Mail-Adresse zerlegen

Klasse `Week07Ex12`.

```java
public static boolean isValidEmail(String email)
public static String userPart(String email)
public static String domainPart(String email)
```

- `isValidEmail` liefert `true`, wenn `email` **genau ein** `@` enthält, mindestens ein Zeichen davor steht und **nach** dem `@` irgendwo mindestens ein `.` steht, das weder direkt nach dem `@` noch das letzte Zeichen ist.
- `userPart` liefert den Text vor dem `@`, `domainPart` den Text danach. Beide dürfen eine gültige Adresse voraussetzen.

| Aufruf | Ergebnis |
| --- | --- |
| `isValidEmail("ada@example.org")` | `true` |
| `isValidEmail("ada@@example.org")` | `false` |
| `isValidEmail("@example.org")` | `false` |
| `isValidEmail("ada@example")` | `false` |
| `isValidEmail("ada@.org")` | `false` |
| `isValidEmail("ada@example.")` | `false` |
| `userPart("ada@example.org")` | `"ada"` |
| `domainPart("ada@example.org")` | `"example.org"` |

Tipp: Mit `indexOf` und `lastIndexOf` erkennen Sie, ob es mehr als ein `@` gibt.

#### Ex 1.3 (C): Strings vergleichen

Klasse `Week07Ex13`.

```java
public static boolean isYes(String answer)
public static String firstAlphabetically(String a, String b)
public static boolean sameIgnoringSpaces(String a, String b)
```

- `isYes` liefert `true`, wenn `answer` nach dem Entfernen führender und nachfolgender Leerzeichen gleich `yes`, `y` oder `ja` ist, **ohne Beachtung der Groß-/Kleinschreibung**.
- `firstAlphabetically` liefert denjenigen der beiden Strings `a` und `b`, der laut `compareTo` zuerst kommt. Sind beide gleich, wird `a` geliefert.
- `sameIgnoringSpaces` liefert `true`, wenn beide Strings gleich sind, nachdem **alle** Leerzeichen `' '` entfernt wurden (Groß-/Kleinschreibung wird unterschieden).

| Aufruf | Ergebnis |
| --- | --- |
| `isYes("  YES ")` | `true` |
| `isYes("Ja")` | `true` |
| `isYes("yess")` | `false` |
| `firstAlphabetically("pear", "fig")` | `"fig"` |
| `firstAlphabetically("Zebra", "apple")` | `"Zebra"` (Großbuchstaben kommen vor Kleinbuchstaben) |
| `sameIgnoringSpaces("a b c", "abc")` | `true` |
| `sameIgnoringSpaces("abc", "ABC")` | `false` |

Sie dürfen `==` nicht zum Vergleichen von Strings verwenden.

#### Ex 1.4 (C): Umkehren und Palindrom

Klasse `Week07Ex14`.

```java
public static String reverse(String s)
public static boolean isPalindrome(String s)
```

- `reverse` liefert `s` rückwärts. Verwenden Sie eine Schleife mit `StringBuilder` (`sb.reverse()` ist hier **nicht** erlaubt).
- `isPalindrome` liefert `true`, wenn `s` vorwärts und rückwärts gleich gelesen wird, **ohne Beachtung der Groß-/Kleinschreibung und aller Zeichen, die keine Buchstaben sind** (`Character.isLetter`).

| Aufruf | Ergebnis |
| --- | --- |
| `reverse("Java")` | `"avaJ"` |
| `reverse("")` | `""` |
| `isPalindrome("Anna")` | `true` |
| `isPalindrome("A man, a plan, a canal: Panama")` | `true` |
| `isPalindrome("Java")` | `false` |
| `isPalindrome("")` | `true` |

#### Ex 1.5 (C): Eine CSV-Zeile parsen

Klasse `Week07Ex15`.

```java
public static String name(String line)
public static int age(String line)
public static String city(String line)
public static String format(String line)
```

Eine Zeile hat die Form `name,age,city`, z. B. `"Ada,36,London"`. Die Teile können führende oder nachfolgende Leerzeichen enthalten, die entfernt werden müssen.

- `name`, `age`, `city` liefern den jeweiligen Teil (`age` als `int`, verwenden Sie `Integer.parseInt`).
- `format` liefert `"<name> (<age>) from <city>"`.

| Aufruf | Ergebnis |
| --- | --- |
| `name("Ada,36,London")` | `"Ada"` |
| `age(" Ada , 36 , London ")` | `36` |
| `city(" Ada , 36 , London ")` | `"London"` |
| `format("Grace, 85,New York")` | `"Grace (85) from New York"` |

#### Ex 1.6 (C): Wörter großschreiben

Klasse `Week07Ex16`.

```java
public static String capitalize(String word)
public static String capitalizeWords(String sentence)
public static int countWords(String sentence)
```

- `capitalize` liefert das Wort mit dem ersten Zeichen in Großschreibung und **allen übrigen Zeichen in Kleinschreibung**. Ein leerer String bleibt leer.
- `capitalizeWords` schreibt jedes Wort groß. Wörter sind durch **einzelne** Leerzeichen getrennt; der Satz hat keine führenden oder nachfolgenden Leerzeichen.
- `countWords` liefert die Anzahl der Wörter. Wörter können durch **ein oder mehrere** Leerzeichen getrennt sein, und es kann führende oder nachfolgende Leerzeichen geben. Ein leerer bzw. nur aus Leerzeichen bestehender String hat `0` Wörter. (Verwenden Sie hier kein `split`; laufen Sie über die Zeichen.)

| Aufruf | Ergebnis |
| --- | --- |
| `capitalize("jAVA")` | `"Java"` |
| `capitalize("x")` | `"X"` |
| `capitalize("")` | `""` |
| `capitalizeWords("hello big world")` | `"Hello Big World"` |
| `countWords("  hello   big world ")` | `3` |
| `countWords("   ")` | `0` |

#### Ex 1.7 (E): Caesar-Verschlüsselung

Klasse `Week07Ex17`.

```java
public static String encrypt(String text, int shift)
public static String decrypt(String text, int shift)
```

`encrypt` verschiebt jeden Buchstaben `a-z` und `A-Z` um `shift` Positionen im Alphabet, wobei am Ende wieder von vorne begonnen wird (`z` + 1 → `a`). Die Groß-/Kleinschreibung bleibt erhalten; alle anderen Zeichen bleiben unverändert. `shift` kann jeden Wert von `0` bis `25` annehmen. `decrypt` macht `encrypt` rückgängig.

| Aufruf | Ergebnis |
| --- | --- |
| `encrypt("abc", 1)` | `"bcd"` |
| `encrypt("Hello, World!", 3)` | `"Khoor, Zruog!"` |
| `encrypt("xyz", 3)` | `"abc"` |
| `decrypt("Khoor, Zruog!", 3)` | `"Hello, World!"` |

Tipp: `(char) ('a' + (c - 'a' + shift) % 26)`.

#### Ex 1.8 (E): Lauflängenkodierung

Klasse `Week07Ex18`.

```java
public static String compress(String s)
public static String expand(String s)
```

- `compress` ersetzt jede Folge gleicher Zeichen durch das Zeichen, gefolgt von der Länge der Folge: `"aaabccdddd"` → `"a3b1c2d4"`. Die Eingabe enthält nur Buchstaben.
- `expand` macht dies rückgängig. Anzahlen können mehr als eine Ziffer haben: `"x12"` → zwölf `x`.

| Aufruf | Ergebnis |
| --- | --- |
| `compress("aaabccdddd")` | `"a3b1c2d4"` |
| `compress("")` | `""` |
| `compress("abc")` | `"a1b1c1"` |
| `expand("a3b1c2d4")` | `"aaabccdddd"` |
| `expand("x12")` | `"xxxxxxxxxxxx"` |

#### Ex 1.9 (X): Anagramme

Klasse `Week07Ex19`.

```java
public static boolean isAnagram(String a, String b)
```

Liefert `true`, wenn `a` und `b` dieselben Buchstaben mit denselben Häufigkeiten enthalten, ohne Beachtung der Groß-/Kleinschreibung und unter Ignorieren aller Nicht-Buchstaben. Verwenden Sie ein Zähl-Array `int[26]`.

| Aufruf | Ergebnis |
| --- | --- |
| `isAnagram("Listen", "Silent")` | `true` |
| `isAnagram("Dormitory", "dirty room")` | `true` |
| `isAnagram("abc", "abd")` | `false` |

***

### Termin 2: Objekte mit Verhalten

Zeitplan: 0-28 min Handout, 28-42 min Übungen, 42-45 min `toString` und Ausblick.

Jede Klasse dieses Termins kommt in **eine eigene Datei**. Alle Attribute sind `private`. Die Tests erzeugen Objekte mit `new`, rufen die Methoden auf und prüfen die Ergebnisse; sie greifen nie direkt auf Attribute zu.

#### Ex 2.1 (C): Point mit Verhalten

Datei `Point.java`.

```java
public Point(int x, int y)
public Point()                          // der Ursprung (0, 0); this(...) verwenden
public int getX()
public int getY()
public double distanceTo(Point other)
public void move(int dx, int dy)
public String toString()                // "(x, y)"
```

| Code | Ergebnis |
| --- | --- |
| `new Point(3, 4).toString()` | `"(3, 4)"` |
| `new Point().toString()` | `"(0, 0)"` |
| `new Point(0, 0).distanceTo(new Point(3, 4))` | `5.0` |
| `p = new Point(1, 1); p.move(2, -3); p.toString()` | `"(3, -2)"` |

`distanceTo` darf keinen der beiden Punkte verändern.

#### Ex 2.2 (C): Buch

Datei `Book.java`.

```java
public Book(String title, String author, int pages)
public String getTitle()
public String getAuthor()
public int getPages()
public boolean isLong()                 // mehr als 300 Seiten
public String toString()                // "<title> by <author> (<pages> pages)"
```

`title` und `author` haben keine Setter; sie können nach der Erzeugung nicht mehr geändert werden.

| Code | Ergebnis |
| --- | --- |
| `new Book("Dune", "Frank Herbert", 412).toString()` | `"Dune by Frank Herbert (412 pages)"` |
| `new Book("Dune", "Frank Herbert", 412).isLong()` | `true` |
| `new Book("Momo", "Michael Ende", 300).isLong()` | `false` |

#### Ex 2.3 (C): Bankkonto mit Invariante

Datei `Account.java`. Beträge sind in **Cent** (`int`) angegeben. Die Invariante: **Der Kontostand ist niemals negativ.**

```java
public Account(String owner)                     // Kontostand 0
public Account(String owner, int initialBalance) // negativer Anfangsbestand → 0
public String getOwner()
public int getBalance()
public boolean deposit(int amount)
public boolean withdraw(int amount)
public boolean transferTo(Account target, int amount)
public String toString()                         // "<owner>: <euros>.<cents> EUR"
```

- `deposit` addiert `amount`, wenn es `> 0` ist, und liefert `true`; andernfalls ändert es nichts und liefert `false`.
- `withdraw` subtrahiert `amount`, wenn `0 < amount <= balance`, und liefert `true`; andernfalls ändert es nichts und liefert `false`.
- `transferTo` überweist `amount` von diesem Konto auf `target` und verwendet dazu `withdraw` und `deposit`. Schlägt die Abhebung fehl, ändert sich **keines** der beiden Konten, und das Ergebnis ist `false`.
- `toString` gibt die Cent immer zweistellig aus: `1205` → `"Ada: 12.05 EUR"`, `7` → `"Ada: 0.07 EUR"`.

| Code | Ergebnis |
| --- | --- |
| `a = new Account("Ada"); a.deposit(500); a.getBalance()` | `500` |
| `a.deposit(-10)` | `false`, Kontostand unverändert |
| `a.withdraw(600)` | `false`, Kontostand unverändert |
| `new Account("Bob", -100).getBalance()` | `0` |
| `new Account("Ada", 1205).toString()` | `"Ada: 12.05 EUR"` |

#### Ex 2.4 (C): Rechteck

Datei `Rectangle.java`. Breite und Höhe sind immer **mindestens 1**: Jeder kleinere Wert, der dem Konstruktor oder `setWidth`/`setHeight` übergeben wird, wird durch `1` ersetzt.

```java
public Rectangle(int width, int height)
public Rectangle(int side)                       // ein Quadrat; this(...) verwenden
public int getWidth()
public int getHeight()
public void setWidth(int width)
public void setHeight(int height)
public int area()
public int perimeter()
public boolean isSquare()
public void scale(int factor)                    // factor < 1 → keine Änderung
public boolean fitsInside(Rectangle other)       // ohne Drehen
public String toString()                         // "<width>x<height>"
```

| Code | Ergebnis |
| --- | --- |
| `new Rectangle(3, 4).area()` | `12` |
| `new Rectangle(3, 4).perimeter()` | `14` |
| `new Rectangle(5).isSquare()` | `true` |
| `new Rectangle(0, -2).toString()` | `"1x1"` |
| `r = new Rectangle(3, 4); r.scale(2); r.toString()` | `"6x8"` |
| `new Rectangle(3, 4).fitsInside(new Rectangle(3, 5))` | `true` |
| `new Rectangle(3, 4).fitsInside(new Rectangle(4, 3))` | `false` |

#### Ex 2.5 (C): Zähler

Datei `Counter.java`. Ein Zähler zählt von `0` bis zu einem Maximum und beginnt danach wieder bei `0` (wie ein Rundenzähler oder eine Ziffer einer Uhr).

```java
public Counter(int max)                          // max < 1 → 1
public int getValue()
public int getMax()
public void increment()                          // max → 0
public void reset()
public String toString()                         // "<value>/<max>"
```

| Code | Ergebnis |
| --- | --- |
| `c = new Counter(2); c.getValue()` | `0` |
| `c.increment(); c.increment(); c.getValue()` | `2` |
| `c.increment(); c.getValue()` | `0` |
| `new Counter(9).toString()` | `"0/9"` |

#### Ex 2.6 (E): Uhrzeit

Datei `Time.java`. Speichert eine Uhrzeit als Stunden `0-23` und Minuten `0-59`.

```java
public Time(int hours, int minutes)              // außerhalb des Bereichs → 0:00
public int getHours()
public int getMinutes()
public void addMinutes(int minutes)              // minutes >= 0, läuft über Mitternacht
public boolean isBefore(Time other)
public int minutesUntil(Time other)              // vorwärts, ggf. über Mitternacht, 0..1439
public String toString()                         // "HH:MM" mit führenden Nullen
```

| Code | Ergebnis |
| --- | --- |
| `new Time(9, 5).toString()` | `"09:05"` |
| `new Time(25, 0).toString()` | `"00:00"` |
| `t = new Time(23, 50); t.addMinutes(20); t.toString()` | `"00:10"` |
| `new Time(8, 0).isBefore(new Time(8, 1))` | `true` |
| `new Time(22, 0).minutesUntil(new Time(1, 30))` | `210` |

Tipp: Speichern Sie die Uhrzeit intern als Gesamtminuten seit Mitternacht. Die Tests verwenden nur die öffentlichen Methoden, das Innere der Klasse ist also Ihre Entscheidung. Genau dafür gibt es Kapselung.

#### Ex 2.7 (E): Studierende mit Noten

Datei `Student.java`. Noten folgen der deutschen Skala von `1.0` (beste) bis `5.0`; eine Note gilt als bestanden, wenn sie `<= 4.0` ist. Pro Person können höchstens 10 Noten gespeichert werden.

```java
public Student(String name, int matriculationNumber)
public String getName()
public int getMatriculationNumber()
public boolean addGrade(double grade)            // false, wenn nicht in 1.0..5.0 oder bereits 10 Noten
public int getGradeCount()
public double average()                          // 0.0, wenn keine Noten
public double bestGrade()                        // kleinster Wert; 0.0, wenn keine Noten
public int passedCount()
public String toString()                         // "<name> (<number>)"
```

Verwenden Sie intern ein `private double[] grades = new double[10];` und ein `private int count;`.

| Code | Ergebnis |
| --- | --- |
| `s = new Student("Ada", 123456); s.addGrade(1.3); s.addGrade(2.7); s.average()` | `2.0` |
| `s.addGrade(6.0)` | `false` |
| `s.bestGrade()` | `1.3` |
| `s.addGrade(5.0); s.passedCount()` | `2` |

#### Ex 2.8 (X): Bruch

Datei `Fraction.java`. Ein Bruch wird immer **gekürzt** und mit **positivem Nenner** gespeichert.

```java
public Fraction(int numerator, int denominator)  // Nenner 0 → wie 1 behandeln
public int getNumerator()
public int getDenominator()
public Fraction add(Fraction other)              // liefert einen NEUEN Bruch
public Fraction multiply(Fraction other)         // liefert einen NEUEN Bruch
public boolean equals(Fraction other)
public double toDouble()
public String toString()                         // "n/d", oder nur "n", wenn d == 1
```

| Code | Ergebnis |
| --- | --- |
| `new Fraction(2, 4).toString()` | `"1/2"` |
| `new Fraction(3, -6).toString()` | `"-1/2"` |
| `new Fraction(1, 2).add(new Fraction(1, 3)).toString()` | `"5/6"` |
| `new Fraction(2, 3).multiply(new Fraction(3, 2)).toString()` | `"1"` |
| `new Fraction(1, 2).equals(new Fraction(3, 6))` | `true` |
| `new Fraction(1, 4).toDouble()` | `0.25` |

`add` und `multiply` dürfen weder `this` noch `other` verändern. Schreiben Sie dazu eine Hilfsmethode `private static int gcd(int a, int b)`.
