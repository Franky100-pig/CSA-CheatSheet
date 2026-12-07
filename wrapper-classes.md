# AP CSA Wrapper Classes: Autoboxing & the `Integer` Traps 📦

`ArrayList` can only hold objects, so `int` and `double` need object versions: `Integer` and `Double`. The conversion is automatic — and that automatic-ness is exactly where the traps are.

---

## 1. Why They Exist

```java
ArrayList<Integer> nums = new ArrayList<Integer>();
nums.add(5);            // autoboxing: int 5 -> Integer.valueOf(5)
int first = nums.get(0); // unboxing: Integer -> int
```

| Primitive | Wrapper |
| :--- | :--- |
| `int` | `Integer` |
| `double` | `Double` |

- Both classes live in `java.lang` (no import needed).
- Both are **immutable**: once created, the value inside never changes. `x++` on an `Integer` builds a new object.
- `ArrayList<int>` is a compile error; `ArrayList<Integer>` is correct.

---

## 2. Autoboxing and Unboxing

| Direction | Name | When the compiler does it |
| :--- | :--- | :--- |
| `int` -> `Integer` | **Autoboxing** | Passing an `int` to a parameter of type `Integer`; assigning to an `Integer` variable |
| `Integer` -> `int` | **Unboxing** | Passing an `Integer` to a parameter of type `int`; assigning to an `int`; using it in arithmetic |

```java
Integer boxed = 7;          // autoboxing
int plain = boxed;          // unboxing
Integer sum = boxed + 1;    // unbox, add as int, rebox the result
System.out.println(boxed == 7);   // true: the Integer is unboxed for comparison with an int
```

Arithmetic always happens on **primitives**: `Integer` values are unboxed, the maths runs as `int`, and the result is reboxed only if it is assigned back to an `Integer`.

---

## 3. What the Reference Gives You

| Member | Returns | Use |
| :--- | :--- | :--- |
| `Integer.MIN_VALUE` | `int` constant | Smallest int, `-2147483648` |
| `Integer.MAX_VALUE` | `int` constant | Largest int, `2147483647` |
| `static int parseInt(String s)` | `int` | Convert text to a number |
| `static double parseDouble(String s)` | `double` | Convert text to a decimal number |

```java
int n = Integer.parseInt("42");        // 42
double d = Double.parseDouble("3.5");  // 3.5
Integer.parseInt("42.0");              // NumberFormatException: not an int literal
Integer.parseInt(" 42");               // NumberFormatException: the space is not trimmed
```

`parseInt` and a cast are **not** interchangeable: `(int) "42"` does not compile at all, and `(int) 3.9` truncates rather than reads text.

---

## 4. The Four Traps

### 4.1 `==` on two `Integer` objects compares references

```java
Integer a = 100;
Integer b = 100;
a == b                 // true, because small values are cached (-128..127)

Integer c = 1000;
Integer d = 1000;
c == d                 // false: two different objects with equal values
c.equals(d)            // true: compares the values
```

- `==` between an `Integer` and an **`int`** unboxes, so it compares values — that case is safe.
- `==` between two **`Integer`** references compares identity. Small values appear equal only because Java caches them.
- This caching detail is not tested directly, but it is the reason the exam insists on `equals` for objects. Never write `==` to compare two wrappers.

### 4.2 `null` unboxing throws `NullPointerException`

```java
Integer maybe = null;
int value = maybe;          // NullPointerException at runtime, not a compile error
```

- A wrapper field or array slot defaults to **`null`**, not `0` — unlike a primitive.
- Guard before unboxing: `if (maybe != null) { int v = maybe; }`.
- This is the hidden cause of "my loop over an `Integer` array crashed on the empty slots".

### 4.3 Overflow wraps silently

```java
int big = Integer.MAX_VALUE;
big + 1                     // -2147483648  (no exception)
Math.abs(Integer.MIN_VALUE) // still negative
```

Nothing throws. If a question adds to `MAX_VALUE`, the answer is the wrapped negative number.

### 4.4 `remove` on an `ArrayList<Integer>` is ambiguous

```java
nums.remove(2);                  // removes the element at INDEX 2
nums.remove(Integer.valueOf(2)); // removes the VALUE 2
```

A literal `int` always matches `remove(int index)`. See the ArrayList sheet for the full explanation.

---

## 5. Patterns

```java
// Sum an ArrayList<Integer>
public static int sum(ArrayList<Integer> nums) {
    int total = 0;
    for (int n : nums) total += n;    // unboxed automatically
    return total;
}

// Build one from user-entered text
public static ArrayList<Integer> parseAll(String[] parts) {
    ArrayList<Integer> out = new ArrayList<Integer>();
    for (String p : parts) out.add(Integer.parseInt(p));   // autoboxes on add
    return out;
}

// Compare two lists of wrappers element by element
public static boolean sameValues(ArrayList<Integer> a, ArrayList<Integer> b) {
    if (a.size() != b.size()) return false;
    for (int i = 0; i < a.size(); i++) {
        if (!a.get(i).equals(b.get(i))) return false;      // equals, not ==
    }
    return true;
}
```

---

## 6. Traps

| Written | What happens | Correct form |
| :--- | :--- | :--- |
| `ArrayList<int>` | `CE: unexpected type` | `ArrayList<Integer>` |
| `Integer a = 1000, b = 1000; a == b` | `false` (two objects) | `a.equals(b)` |
| `Integer x = null; int y = x;` | `NullPointerException` | Guard with `!= null` |
| `Integer.parseInt("3.5")` | `NumberFormatException` | `Double.parseDouble("3.5")` |
| `Integer.parseInt(" 7")` | `NumberFormatException` (leading space) | Trim the text first |
| `(int) "42"` | `CE: incompatible types` | `Integer.parseInt("42")` |
| `Integer.MAX_VALUE + 1` expected to throw | Silently wraps to the minimum | Check for overflow yourself |
| `nums.remove(2)` intending value 2 | Removes index 2 | `remove(Integer.valueOf(2))` |
| `Integer total = 0; total += 5;` | Works, but creates new objects | Prefer `int` for accumulators |
| `i == someInteger` where both are wrappers | Reference comparison | `.equals` or unbox to `int` |

---

## 7. Before You Move On

- [ ] Can explain autoboxing and unboxing in one sentence each.
- [ ] Knows that wrapper variables can be `null` and primitives cannot.
- [ ] Uses `.equals` for two wrappers, `==` only against a primitive or `null`.
- [ ] Uses `parseInt` / `parseDouble` for text, casts only for numeric narrowing.
- [ ] Knows `Integer.MIN_VALUE` / `MAX_VALUE` and that overflow does not throw.
- [ ] Knows `remove(int)` takes an index even on an `ArrayList<Integer>`.
