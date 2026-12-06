# Hausaufgabe Woche 7: Strings und Objekte mit Verhalten

Nutzen Sie die folgenden Übungen, um die String-Methoden dieser Woche sowie eigene Klassen mit Konstruktoren, Instanzmethoden und `private`-Attributen zu üben. Speichern Sie jede öffentliche Klasse in einer Datei mit dem passenden Klassennamen. Verwenden Sie die Klassennamen aus den [Übungen](exercises-de.md) (`Point`, `Book`, `Account`, `Rectangle`, `Counter`, `Time`, `Student`, `Fraction`) nicht für andere Klassen im selben Ordner.

> **Hinweis:** Diese Aufgaben sind identisch mit der englischen Fassung ([homework.md](homework.md)) und werden mit denselben Tests geprüft. Klassennamen, Methodennamen und erwartete Rückgabewerte (auch englische Texte wie `"weak"` oder `"in stock"`) müssen daher **exakt** wie angegeben übernommen werden.

Es gelten dieselben Regeln wie in den [Übungen](exercises-de.md#regeln-für-diese-woche-alles-wird-mit-unit-tests-geprüft): Alle geforderten Methoden **liefern** ihr Ergebnis **zurück**, sie **geben nichts aus** und **lesen keine Eingabe**. Die automatischen Unit-Tests rufen Ihre Methoden und Konstruktoren direkt auf; eine `main`-Methode ist optional und wird von den Tests ignoriert. Verwenden Sie exakt die angegebenen Namen, Signaturen und Sichtbarkeiten.

Die zugehörigen JUnit-Tests sind in [tests/README.md](tests/README.md) dokumentiert.

## Tägliche Übungen

Bearbeiten Sie jeden Tag eine Übung. Sagen Sie das Ergebnis voraus, bevor Sie Ihren Code ausführen, und testen Sie ihn dann mit den Beispielen und mindestens einem eigenen Randfall (leerer String, einzelnes Zeichen, Grenzwert).

### Day 1: Eine String-Schleife nachverfolgen

Erstellen Sie `Week07Daily1.java`.

```java
public static String mystery(String s)
```

`mystery` verwendet die folgende Schleife und liefert das Ergebnis zurück. Notieren Sie, bevor Sie irgendetwas ausführen, für `s = "Java"` die Werte von `i`, `c` und `result` nach jedem Schleifendurchlauf in einer Tabelle. Prüfen Sie Ihre Vorhersage anschließend mit einer kleinen `main`-Methode.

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

| Aufruf | Ergebnis |
| --- | --- |
| `mystery("Java")` | `"aaJV"` |
| `mystery("")` | `""` |
| `mystery("x")` | `"X"` |

### Day 2: Initialen

Erstellen Sie `Week07Daily2.java`.

```java
public static String initials(String fullName)
```

`initials` liefert den ersten Buchstaben jedes Wortes in Großschreibung, jeweils gefolgt von einem Punkt. Wörter sind durch ein oder mehrere Leerzeichen getrennt; es kann führende oder nachfolgende Leerzeichen geben. Ein leerer bzw. nur aus Leerzeichen bestehender Name liefert `""`.

| Aufruf | Ergebnis |
| --- | --- |
| `initials("Ada Lovelace")` | `"A.L."` |
| `initials("  grace   brewster murray hopper ")` | `"G.B.M.H."` |
| `initials("alan")` | `"A."` |
| `initials("   ")` | `""` |

### Day 3: Zeichen verbergen

Erstellen Sie `Week07Daily3.java`.

```java
public static String maskCardNumber(String number)
public static String censor(String text, String word)
```

- `maskCardNumber` ersetzt jede Ziffer außer den **letzten vier Ziffern** durch `*`. Alle anderen Zeichen (Leerzeichen, Bindestriche) bleiben unverändert. Bei vier oder weniger Ziffern wird nichts ersetzt.
- `censor` ersetzt jedes Vorkommen von `word` in `text` durch so viele `*`, wie `word` Zeichen hat (Groß-/Kleinschreibung wird unterschieden). `word` ist nicht leer.

| Aufruf | Ergebnis |
| --- | --- |
| `maskCardNumber("1234 5678 9012 3456")` | `"**** **** **** 3456"` |
| `maskCardNumber("12-34")` | `"12-34"` |
| `censor("this is bad, very bad", "bad")` | `"this is ***, very ***"` |
| `censor("nothing here", "bad")` | `"nothing here"` |

### Day 4: Rätsel zu `this` und Konstruktoren

Erstellen Sie `Week07Daily4.java` und die folgende Klasse `Lamp.java`. **Sagen Sie alle drei Rückgabewerte von `Week07Daily4.check()` voraus, bevor Sie den Code ausführen.** Korrigieren Sie dann `Lamp`, sodass jeder Konstruktor wie in den Kommentaren beschrieben funktioniert, und erklären Sie in einem Kommentar, was schiefgelaufen ist.

```java
public class Lamp {
    private boolean on;
    private int brightness;

    public Lamp(boolean on, int brightness) {   // speichert beide Werte
        on = on;
        brightness = brightness;
    }

    public Lamp() {                             // aus, Helligkeit 50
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

Nach Ihrer Korrektur:

| Aufruf | Ergebnis |
| --- | --- |
| `Week07Daily4.check()` | `"on 80 / off 50 / true"` |
| `new Lamp(true, 30).getBrightness()` | `30` |

### Day 5: Eine Temperatur-Klasse

Erstellen Sie `Temperature.java`. Eine Temperatur wird in Grad Celsius gespeichert und kann nie unter dem absoluten Nullpunkt `-273.15` liegen. Kleinere Werte werden durch `-273.15` ersetzt.

```java
public Temperature(double celsius)
public double getCelsius()
public double getFahrenheit()                 // celsius * 9 / 5 + 32
public void setCelsius(double celsius)        // gleiche Regel wie im Konstruktor
public boolean isFreezing()                   // celsius <= 0
public String toString()                      // "<celsius> °C", z. B. "21.5 °C"
```

| Code | Ergebnis |
| --- | --- |
| `new Temperature(100).getFahrenheit()` | `212.0` |
| `new Temperature(-300).getCelsius()` | `-273.15` |
| `new Temperature(0).isFreezing()` | `true` |
| `new Temperature(21.5).toString()` | `"21.5 °C"` |

## Hausaufgaben

### Assignment 1: Textstatistik

Erstellen Sie `TextStatistics.java` mit den folgenden `public static`-Methoden.

| Methode | Verhalten |
| --- | --- |
| `int countWords(String text)` | Anzahl der Wörter; Wörter sind durch ein oder mehrere Leerzeichen getrennt; `0` für einen leeren Text |
| `String longestWord(String text)` | Das längste Wort; sind mehrere gleich lang, das erste; `""` für einen leeren Text |
| `int countSentences(String text)` | Anzahl der Zeichen `.`, `!`, `?` |
| `String mostFrequentLetter(String text)` | Der Buchstabe `a`-`z` (ohne Beachtung der Groß-/Kleinschreibung), der am häufigsten vorkommt, als einzelnes Zeichen in Kleinschreibung; bei Gleichstand der alphabetisch erste; `""`, wenn es keine Buchstaben gibt |

| Aufruf | Ergebnis |
| --- | --- |
| `countWords("  The quick  brown fox ")` | `4` |
| `longestWord("The quick brown fox")` | `"quick"` |
| `countSentences("Hi! How are you? Fine.")` | `3` |
| `mostFrequentLetter("Hello World")` | `"l"` |
| `mostFrequentLetter("123")` | `""` |

**Abnahmekriterien:** exakte Methodennamen und Signaturen; keine Methode gibt etwas aus; alle Methoden funktionieren für den leeren String.

### Assignment 2: Passwortprüfung

Erstellen Sie `PasswordChecker.java`.

```java
public static boolean hasMinLength(String password, int min)
public static boolean hasUpperAndLower(String password)
public static boolean hasDigit(String password)
public static boolean hasSpecial(String password)
public static int strength(String password)
public static String rating(String password)
```

- `hasSpecial` ist `true`, wenn das Passwort mindestens ein Zeichen enthält, das weder Buchstabe noch Ziffer noch Leerzeichen ist.
- `strength` liefert die Anzahl der erfüllten Regeln aus diesen vier: Länge mindestens 8, Groß- **und** Kleinbuchstaben, eine Ziffer, ein Sonderzeichen (`0` bis `4`).
- `rating` liefert `"weak"` für Stärke 0-1, `"medium"` für 2-3 und `"strong"` für 4.

| Aufruf | Ergebnis |
| --- | --- |
| `strength("abc")` | `0` |
| `strength("abcdefgh")` | `1` |
| `strength("Abcdefg1")` | `3` |
| `rating("Abcdefg1!")` | `"strong"` |
| `rating("password")` | `"weak"` |

**Abnahmekriterien:** exakte Signaturen; `strength` verwendet die vier Prüfmethoden wieder; keine Methode gibt etwas aus.

### Assignment 3: Produkt mit Lagerbestand

Erstellen Sie `Product.java`. Preise sind in **Cent** angegeben. Invarianten: Der Preis ist nie negativ, und der Lagerbestand ist nie negativ.

```java
public Product(String name, int price)               // Bestand 0; negativer Preis → 0
public Product(String name, int price, int stock)    // negativer Bestand → 0; this(...) verwenden
public String getName()
public int getPrice()
public int getStock()
public void setPrice(int price)                      // negativ → keine Änderung
public boolean restock(int amount)                   // amount > 0, sonst false
public boolean sell(int amount)                      // 0 < amount <= stock, sonst false
public int stockValue()                              // price * stock
public String toString()                             // "<name>: <euros>.<cents> EUR (<stock> in stock)"
```

| Code | Ergebnis |
| --- | --- |
| `new Product("Pen", 199, 10).stockValue()` | `1990` |
| `new Product("Pen", -5).getPrice()` | `0` |
| `p = new Product("Pen", 199, 3); p.sell(5)` | `false`, Bestand bleibt `3` |
| `p.sell(3); p.getStock()` | `0` |
| `new Product("Pen", 199, 10).toString()` | `"Pen: 1.99 EUR (10 in stock)"` |

**Abnahmekriterien:** alle Attribute `private`; `name` hat keinen Setter; fehlgeschlagene Operationen ändern nichts; Cent werden in `toString` immer zweistellig ausgegeben.

### Assignment 4: Playlist mit Songs

Erstellen Sie `Song.java` und `Playlist.java`.

```java
// Song.java
public Song(String title, String artist, int seconds)   // seconds < 1 → 1
public String getTitle()
public String getArtist()
public int getSeconds()
public String getDuration()                             // "m:ss", z. B. "3:07"
public String toString()                                // "<artist> - <title> (<m:ss>)"
```

```java
// Playlist.java
public Playlist(String name, int capacity)              // capacity < 1 → 1
public String getName()
public int size()
public boolean add(Song song)                           // false, wenn voll
public Song get(int index)                              // null bei ungültigem Index
public int totalSeconds()
public Song longest()                                   // bei Gleichstand der erste; null, wenn leer
public int countByArtist(String artist)                 // Vergleich mit equalsIgnoreCase
public String toString()                                // "<name> (<size> songs, <total m:ss>)"
```

`Playlist` speichert die Songs in einem Array `private Song[] songs` der Länge `capacity` und einem `private int count`, wie `Student` in Ex 2.7.

| Code | Ergebnis |
| --- | --- |
| `new Song("Intro", "XX", 187).getDuration()` | `"3:07"` |
| `new Song("Intro", "XX", 187).toString()` | `"XX - Intro (3:07)"` |
| Playlist `"Mix"` mit Kapazität 2 nach Hinzufügen von Songs mit 187 s und 65 s: `totalSeconds()` | `252` |
| dieselbe Playlist: `add(...)` eines dritten Songs | `false` |
| dieselbe Playlist: `toString()` | `"Mix (2 songs, 4:12)"` |
| dieselbe Playlist: `get(5)` | `null` |

**Abnahmekriterien:** exakte Signaturen; alle Attribute `private`; `get` und `longest` liefern das gespeicherte Objekt, keine Kopie; keine Methode gibt etwas aus.

### Assignment 5 (optionale Herausforderung): Römische Zahlen

Erstellen Sie `RomanNumerals.java`.

```java
public static String toRoman(int number)
public static int fromRoman(String roman)
```

`toRoman` wandelt eine Zahl von `1` bis `3999` in römische Zahlen um und verwendet dabei die Subtraktionsschreibweise (`IV`, `IX`, `XL`, `XC`, `CD`, `CM`); für Zahlen außerhalb dieses Bereichs liefert es `""`. `fromRoman` wandelt eine gültige römische Zahl (in Großbuchstaben) zurück.

| Aufruf | Ergebnis |
| --- | --- |
| `toRoman(1994)` | `"MCMXCIV"` |
| `toRoman(4)` | `"IV"` |
| `toRoman(0)` | `""` |
| `fromRoman("MMXXVI")` | `2026` |
| `fromRoman("XLII")` | `42` |

Tipp: Zwei parallele Arrays `{1000, 900, 500, ...}` und `{"M", "CM", "D", ...}` lösen `toRoman` mit einer einzigen Schleife.
