# AP CSA ArrayList: Index Shifts & Safe Mutation 🧺

Everything that surprises people about `ArrayList` is one problem wearing different hats: **the indices move**. Add shifts everything right, remove shifts everything left, and any loop that assumed the old indices is now wrong.

---

## 1. Declaration and Construction

```java
ArrayList<String> names = new ArrayList<String>();   // empty, ready to use
ArrayList<Integer> scores = new ArrayList<Integer>(); // wrapper type, not int
ArrayList<Double> rates = new ArrayList<Double>();
```

| Rule | Consequence |
| :--- | :--- |
| `new` is required | `ArrayList<String> x;` alone leaves `x` as `null`; the first `add` throws `NullPointerException` |
| No primitives as type parameters | `ArrayList<int>` is a CE; use `ArrayList<Integer>` (autoboxing handles the rest) |
| Import needed | `import java.util.ArrayList;` |
| `size()` not `length` | Method, with parentheses — the array's `.length` has none |
| `get(i)` not `[i]` | Bracket syntax is a CE on an `ArrayList` |

---

## 2. The Index Map (memorise this table)

| Call | Returns | What happens to indices |
| :--- | :--- | :--- |
| `size()` | `int` | — |
| `get(i)` | element | Nothing moves; `i` must satisfy `0 <= i < size()` |
| `set(i, v)` | the **old** element | Nothing moves |
| `add(v)` | `boolean` (`true`) | New element at the end |
| `add(i, v)` | `void` | Elements at `i` and beyond shift **right** (+1) |
| `remove(i)` | the removed element | Elements after `i` shift **left** (-1); size decreases |

```java
ArrayList<String> list = new ArrayList<String>();
list.add("a");            // ["a"]
list.add("b");            // ["a", "b"]
list.add("c");            // ["a", "b", "c"]
list.add(1, "x");         // ["a", "x", "b", "c"]   b and c moved right
String old = list.set(0, "A");   // old = "a";  ["A", "x", "b", "c"]
String gone = list.remove(1);    // gone = "x"; ["A", "b", "c"]  b and c moved left
```

---

## 3. The Forward-Removal Bug (the classic)

```java
// WRONG: consecutive matches are skipped
for (int i = 0; i < list.size(); i++) {
    if (list.get(i).equals("bad")) {
        list.remove(i);      // everything shifts left, so index i now holds a NEW element
    }                        // ...and i++ skips it
}

// CORRECT: walk backwards, so the unvisited part never moves
for (int i = list.size() - 1; i >= 0; i--) {
    if (list.get(i).equals("bad")) list.remove(i);
}

// ALSO CORRECT: do not advance when you removed something
for (int i = 0; i < list.size(); ) {
    if (list.get(i).equals("bad")) list.remove(i);
    else i++;
}
```

Trace it once with `["bad", "bad", "ok"]` both ways. The forward version leaves one `"bad"` behind — that is the whole bug, and it is worth memorising the trace.

---

## 4. Removing by Value vs by Index

```java
ArrayList<Integer> nums = new ArrayList<Integer>();
nums.add(10); nums.add(20); nums.add(30);

nums.remove(1);                     // removes INDEX 1 -> [10, 30]
nums.remove(Integer.valueOf(30));   // removes the VALUE 30 -> [10]
```

- `remove(int i)` matches first, so on an `ArrayList<Integer>` a literal number is always an **index**.
- To remove a value you must pass an object: `remove(Integer.valueOf(30))`.
- For `ArrayList<String>`, `remove("bad")` removes the object, because a `String` is not an `int`.
- **Neither `contains` nor `indexOf` is printed on the AP CSA quick reference** — they are legal Java, but write your own loop if a prompt expects one.

---

## 5. Enhanced `for` Cannot Change the Structure

```java
for (String s : list) {
    if (s.equals("bad")) list.remove(s);   // ConcurrentModificationException at runtime
}

for (String s : list) {
    s = s.toUpperCase();                   // legal, and does NOTHING: s is a copy
}
```

- Adding or removing inside an enhanced `for` throws `ConcurrentModificationException`.
- Reassigning the loop variable only rebinds the local copy (Strings are immutable anyway).
- Reading, counting and summing are fine; to **change elements** use `set` through an indexed loop.
- `for (int i = 0; i < list.size(); i++)` is the safe form when the size can change — and if you remove, walk backwards or skip the `i++`.

---

## 6. Aliasing and Copies

```java
ArrayList<String> b = a;                       // ALIAS: one list, two names
ArrayList<String> c = new ArrayList<String>(a); // real copy: independent contents
```

- `b.add("x")` is visible through `a`.
- Returning the internal list from a getter hands the caller the right to wreck it — return `new ArrayList<...>(field)` instead.
- Comparing lists with `==` compares addresses; there is no `.equals` shortcut on the exam. Compare sizes and elements in a loop.

---

## 7. Patterns You Will Actually Write

```java
// 1. Filter into a new list
public static ArrayList<Integer> above(ArrayList<Integer> nums, int limit) {
    ArrayList<Integer> out = new ArrayList<Integer>();
    for (int n : nums) if (n > limit) out.add(n);
    return out;
}

// 2. Remove all matching, safely
public static void removeAll(ArrayList<String> list, String target) {
    for (int i = list.size() - 1; i >= 0; i--) {
        if (list.get(i).equals(target)) list.remove(i);
    }
}

// 3. Insert keeping sorted order
public static void insertSorted(ArrayList<Integer> nums, int value) {
    int i = 0;
    while (i < nums.size() && nums.get(i) < value) i++;
    nums.add(i, value);            // add(i, ...) shifts the rest right for us
}

// 4. Find the index of the largest
public static int indexOfMax(ArrayList<Integer> nums) {
    if (nums.size() == 0) return -1;
    int best = 0;
    for (int i = 1; i < nums.size(); i++) {
        if (nums.get(i) > nums.get(best)) best = i;
    }
    return best;
}
```

---

## 8. Traps

| Written | What happens | Correct form |
| :--- | :--- | :--- |
| `list.length` | `CE: cannot find symbol` | `list.size()` |
| `list[i]` | `CE: array required, but ArrayList found` | `list.get(i)` / `list.set(i, v)` |
| `ArrayList<int>` | `CE: unexpected type` | `ArrayList<Integer>` |
| Forward loop removing | Skips every other match | Backward loop |
| `remove` inside enhanced `for` | `ConcurrentModificationException` | Indexed loop |
| `nums.remove(2)` on `ArrayList<Integer>` | Removes the element at index 2, not the value 2 | `remove(Integer.valueOf(2))` |
| Forget `new ArrayList<...>()` | `NullPointerException` on first use | Construct it in the field or constructor |
| `add` after the loop ends with a stale index | Inserts in the wrong place | Recompute the index after every structural change |
| Return the internal list | Caller mutates your state | Return a copy |
| Assume `add` returns `void` | `CE` if you use its value | `boolean add(E)` returns `true`; `void add(int, E)` returns nothing |

---

## 9. Before You Submit

- [ ] `size()`, `get`, `set`, `add`, `remove` used with the right signatures.
- [ ] Any removal loop walks backwards, or skips the increment after a removal.
- [ ] No `add` / `remove` inside an enhanced `for`.
- [ ] Element type matches the generic: no `int` in the angle brackets.
- [ ] The list is constructed (`new`) before the first `add`, both in fields and locals.
- [ ] A method that "returns the list" returns a **copy**, not the field itself.
- [ ] Empty-list case handled before `get(0)` or `size() - 1`.
- [ ] Traced once on `["a","b","c"]` with a removal in the middle, writing the size after each step.
