# AP CSA String Methods: Bounds, Returns & Immutability 🔤

Strings cause more lost points than any other type, for one structural reason: **every method returns a new String**, and the index model has three different failure modes. This sheet is the complete trap list.

---

## 1. What the Reference Actually Gives You

| Signature | Returns | Meaning |
| :--- | :--- | :--- |
| `String(String str)` | `String` | Copy constructor |
| `int length()` | `int` | Number of characters |
| `String substring(int from, int to)` | `String` | Characters `from` up to **but not including** `to` |
| `String substring(int from)` | `String` | From `from` to the end |
| `int indexOf(String str)` | `int` | First index of `str`, or **-1** |
| `boolean equals(Object other)` | `boolean` | Same sequence of characters |
| `int compareTo(String other)` | `int` | Negative / zero / positive — a **sign**, not a distance |
| `String[] split(String del)` | `String[]` | Pieces around the delimiter, as an **array** |

**What is *not* printed on the reference:** `charAt`, `toUpperCase`, `toLowerCase`, `trim`, `contains`, `replace`, `isEmpty`, `startsWith`, `concat`. They are all legal Java and fine in your own code, but exam questions will not require them — and if a prompt only gives you the printed methods, `substring(i, i + 1)` is the way to reach one character.

---

## 2. The Index Model

```java
String s = "HELLO";
// index:  01234
s.length()               // 5        last valid index is 4
s.substring(0, 5)        // "HELLO"  to is exclusive
s.substring(2, 4)        // "LL"
s.substring(2)           // "LLO"
s.substring(5)           // ""       legal: the empty tail
s.substring(1, 1)        // ""       legal: empty range
```

Three ways it throws `StringIndexOutOfBoundsException`:

```java
s.substring(6)        // from > length()
s.substring(2, 6)     // to > length()
s.substring(3, 1)     // from > to
```

| Expression | `s = "HELLO"` | Note |
| :--- | :--- | :--- |
| `s.length()` | `5` | Method with `()`; an array would use `.length` |
| `s.substring(0, 0)` | `""` | Empty result is legal |
| `s.substring(s.length())` | `""` | Tail of length 0 — legal, a common loop terminator |
| `s.substring(i, i + 1)` | one character | The `charAt` replacement |

**Empty string is not null.** `"".length()` is `0` and `"".substring(0)` is `""` — no exception. `null.length()` throws `NullPointerException`.

---

## 3. Immutability: Nothing Changes In Place

```java
String s = "hello";
s.toUpperCase();              // returns "HELLO" and DISCARDS it
System.out.println(s);        // still "hello"

s = s.toUpperCase();          // has to be assigned back
String upper = s.toUpperCase();  // or stored somewhere
```

- Every "modifying" method returns a **new** String; the original is untouched forever.
- A method that receives a String cannot change the caller's String — it must return the new one.
- Consequence for FRQs: if the spec says "return the reversed string", build and return; do not expect `s.reverse()`-style mutation.
- `s += "x"` inside a loop *does* work (concatenation creates a new String and re-assigns `s`), but it is quadratic — legal, just slow.

```java
public static String shout(String word) {
    word = word.toUpperCase();   // rebinds the LOCAL parameter only
    return word;
}
String greeting = "hi";
shout(greeting);                 // caller's greeting is still "hi"
greeting = shout(greeting);      // this is what actually changes it
```

---

## 4. `equals` vs `==`, and the Null Direction

```java
String a = new String("cat");
String b = new String("cat");
a == b            // false: two different objects
a.equals(b)       // true: same characters

String c = "cat";  // from the string pool
"cat".equals(c)    // true, and safe when c might be null
c.equals(null)     // false, no exception
null.equals(c)     // NullPointerException - never write this
```

- `==` on Strings compares **references**; use it only for `null` checks.
- Put the literal first when either side may be null: `"yes".equals(answer)`.
- `equals` is case-sensitive and whitespace-sensitive: `"Hi".equals("hi ")` is `false`.
- `equals` is also the method the exam expects you to call on objects you define — not `==`.

---

## 5. `compareTo`: Read the Sign, Not the Number

```java
"A".compareTo("B")     // negative   A comes before B
"B".compareTo("A")     // positive
"cat".compareTo("cat") // 0
"a".compareTo("A")     // positive: lowercase letters have larger codes
"apple".compareTo("apples") // negative: shorter prefix comes first
```

- Only the **sign** is predictable. The exact value (a difference of character codes) is not something to rely on.
- Alphabetical order is code order: all uppercase before all lowercase, so `"Zed".compareTo("apple")` is **negative**.
- Typical use: sorting, or `if (a.compareTo(b) < 0)` for "a comes first".

---

## 6. `split`: An Array, and Empty Pieces

```java
String line = "red,green,blue";
String[] parts = line.split(",");   // {"red", "green", "blue"}
parts.length                        // 3  (array field, no parentheses)

"a,b,,".split(",")                  // {"a", "b"}  trailing empties are dropped
"abc".split(",")                    // {"abc"}     no match: one element
",a".split(",")                     // {"", "a"}   leading empty IS kept
```

- The return type is `String[]` — so `.length` (field) and `parts[i]`, never `.size()` or `.get()`.
- The delimiter is a plain string on the exam; regex features are excluded from the course.
- Numbers still need conversion: `Integer.parseInt(parts[0])`.
- `split` on a delimiter that does not occur gives a one-element array, not an empty array.

---

## 7. Concatenation and Type Promotion

```java
System.out.println(1 + 2 + "x");    // "3x"   ints added first, then joined
System.out.println("x" + 1 + 2);    // "x12"  left to right: "x1", then "x12"
System.out.println('a' + 'b');      // 195    char + char is int arithmetic!
System.out.println("" + 'a' + 'b'); // "ab"   empty string forces concatenation
System.out.println('a' + "b");      // "ab"   String on either side means concat
```

- `+` is evaluated **left to right**: whatever happens before the first String is arithmetic.
- `char + char` and `char + int` produce an `int`, not a String. This is the classic output question.
- `"" + 5` and `5 + ""` are the standard ways to make a String out of a number.

---

## 8. Patterns You Will Write

```java
// 1. Count overlapping occurrences of a substring (reference methods only)
public static int count(String text, String target) {
    int count = 0;
    for (int i = 0; i + target.length() <= text.length(); i++) {
        if (text.substring(i, i + target.length()).equals(target)) count++;
    }
    return count;
}

// 2. Reverse a String
public static String reverse(String s) {
    String out = "";
    for (int i = s.length() - 1; i >= 0; i--) out += s.substring(i, i + 1);
    return out;
}

// 3. Count characters matching a condition
public static int countVowels(String s) {
    String vowels = "aeiouAEIOU";
    int count = 0;
    for (int i = 0; i < s.length(); i++) {
        if (vowels.indexOf(s.substring(i, i + 1)) != -1) count++;
    }
    return count;
}

// 4. Split and convert
public static int[] parseScores(String line) {
    String[] parts = line.split(",");
    int[] scores = new int[parts.length];
    for (int i = 0; i < parts.length; i++) scores[i] = Integer.parseInt(parts[i]);
    return scores;
}
```

Note in pattern 3: `indexOf` takes a **String**, so `substring(i, i + 1)` is used rather than `charAt(i)`. Same result, and it only uses methods printed on the reference.

---

## 9. Traps

| Written | What happens | Correct form |
| :--- | :--- | :--- |
| `s.toUpperCase();` with no assignment | Result discarded, `s` unchanged | `s = s.toUpperCase();` |
| `s.substring(1, s.length() + 1)` | `StringIndexOutOfBoundsException` | `s.substring(1)` or `to = length()` |
| `s.substring(3, 1)` | Exception: `from > to` | Swap the arguments |
| Treating `substring(0, 3)` as inclusive | Off by one: that is 3 characters (0,1,2) | `to` is exclusive |
| `if (s == "yes")` | Reference comparison, usually false | `"yes".equals(s)` |
| `indexOf` result used directly as an index | `-1` becomes `substring(-1)` → exception | Check `!= -1` first |
| `s.charAt(0)` assumed to be on the reference | Works in Java, but questions will not require it | `s.substring(0, 1)` |
| `s.length` on a String | `CE: cannot find symbol` | `s.length()` |
| `arr.length()` on an array | `CE: cannot find symbol` | `arr.length` |
| `parts.size()` after `split` | `CE` (it is an array) | `parts.length` |
| `'a' + 'b'` expected to be `"ab"` | It is `195` (int arithmetic) | `"" + 'a' + 'b'` |
| Modifying a String parameter inside a method | Caller unaffected | Return the new String |

---

## 10. Before You Submit

- [ ] Every String "change" is assigned somewhere or returned.
- [ ] `substring` arguments: `0 <= from <= to <= length()`.
- [ ] `indexOf` results checked against `-1` before being used as an index.
- [ ] `.equals` used for content, `==` only for `null`.
- [ ] `compareTo` results used as a sign (`< 0`, `== 0`, `> 0`), never as a distance.
- [ ] `length()` with parentheses on Strings, `.length` without on arrays and `split` results.
- [ ] `char` arithmetic checked: `char + char` is an `int`.
- [ ] Traced once with a 0-character, 1-character, and normal string.
