# AP CSA FRQ Strategy: Four Questions, 90 Minutes 🕐

Section II is 4 questions in 1 hour 30 minutes, worth 45% of the exam, typed in the Bluebook code editor. Every question asks you to **develop code** — and every point comes from a rubric that checks specific behaviours, not from how clever the answer looks.

---

## 1. The Shape of Section II

| Q | Name | What you write | Focus |
| :--- | :--- | :--- | :--- |
| 1 | Methods and Control Structures | 2 methods, or 1 constructor + 1 method, of a given class | Part A: iteration and conditionals, **calling methods of the class**. Part B: **calling String methods** |
| 2 | Class Design | A whole class from a written spec | Class header, instance variables, constructor, one required method (a second class may appear) |
| 3 | Data Analysis with ArrayList | **One** method of a given class | Traverse, analyse and modify an `ArrayList` |
| 4 | 2D Array | **One** method of a given class | Traverse, analyse and modify a 2D array |

Two structural facts worth internalising:

- **Q1 has two parts and Q3/Q4 have one.** In Q1, Part B frequently depends on a method you wrote in Part A — if Part A is blank, Part B is usually unrecoverable. Write something for Part A even if it is imperfect.
- **Q2 is the only place you create a class.** Fields, constructor and methods all come from the specification table, not from imagination.

---

## 2. How the Points Are Earned

Each question is scored against a rubric of specific checkpoints (typically 5–9 per question). Readers look for behaviours, not style. That means:

| Earns points | Does not earn points |
| :--- | :--- |
| Correct method header, copied from the prompt | A different but "equivalent" signature |
| Returning the required value on every path | Printing the value instead of returning it |
| Calling the provided methods (`getBalance()`, `getSize()`) | Re-implementing what those methods already do |
| A general algorithm that works for any input | Code that only works for the example in the prompt |
| Correct types on every variable and parameter | Pseudo-code, comments describing an algorithm you did not write |
| Every part attempted | One part polished, another left empty |

Partial credit is real: declaring variables with correct types, writing the loop skeleton, or returning the right type on one branch each score something. **Never leave a part blank.** A commented outline of your intended logic is worth more than nothing, and sometimes worth a point.

---

## 3. Seven Rules That Apply to Every FRQ

1. **Copy the header exactly.** Name, parameter types, parameter order, return type. The prompt gives it; retyping it "better" loses points immediately.
2. **Return, do not print.** If the signature returns `int`, there must be a `return` on every path. `System.out.println` inside a value-returning method is the single most common zero.
3. **Call the class's existing methods** instead of recomputing their results. Rubrics award the call.
4. **Do not rewrite provided code**, add a `main`, or invent extra classes unless asked.
5. **Write a general algorithm.** Hardcoding `if (names.size() == 5)` or the literal values from the example scores nothing on hidden cases.
6. **Declare, then use.** Every variable gets a type and an initial value before the loop that accumulates into it.
7. **Answer in Java**, not English. Comments are allowed; they are not a substitute for code.

---

## 4. Q1 — Methods and Control Structures

Two independent parts, same class, same scenario.

- **Part A** is a loop with a decision: count, sum, find, build. It almost always also requires **calling one of the class's other methods** — that call is a checkpoint of its own.
- **Part B** is text processing: `substring`, `indexOf`, `equals`, `length`, `split`. Expect a loop over characters or words.

```java
// Part A shape: accumulate while calling a given method
public int countPassing() {
    int count = 0;
    for (int i = 0; i < students.size(); i++) {
        if (students.get(i).getScore() >= 60) count++;   // the call is graded
    }
    return count;
}

// Part B shape: String walking with substring
public int countVowels(String word) {
    String vowels = "aeiou";
    int count = 0;
    for (int i = 0; i < word.length(); i++) {
        if (vowels.indexOf(word.substring(i, i + 1)) != -1) count++;
    }
    return count;
}
```

Watch for: forgetting the class-method call, using `==` on Strings, walking past `length()`.

---

## 5. Q2 — Class Design

The specification table **is** the answer key. Read it row by row before writing anything.

| Row type | Example wording | What it tells you |
| :--- | :--- | :--- |
| Construction / state | `Team t = new Team("Tigers", 3); t.getName()` returns `"Tigers"` | Field names, types, and constructor parameter order |
| Query | `t.getWins()` returns `7` | A getter exists, returns that type |
| Behaviour | `t.recordWin()` then `t.getWins()` returns `8` | The method mutates a specific field by a specific amount |
| Boundary | `t.recordWin()` on a full team returns `false` | A guard clause with a return value |

Order of work (follow it literally):

1. **Fields** — one per column of state, `private`, correct type.
2. **Constructor** — parameters in the order the table's construction row uses; assign **every** field.
3. **Required method(s)** — signature from the prompt, behaviour from the table, guard for the boundary row.
4. **`toString`** — only if the table shows a printed form or the prompt asks.

```java
public class Team {
    private String name;
    private int wins;
    private static final int MAX_WINS = 20;   // only if a boundary row implies a cap

    public Team(String name, int wins) {
        this.name = name;
        this.wins = wins;
    }

    public String getName() { return name; }

    public boolean recordWin() {
        if (wins >= MAX_WINS) return false;    // boundary row
        wins++;
        return true;
    }
}
```

Watch for: a field that never gets assigned, constructor parameters in the wrong order, a method that prints the result the table says should be returned, `static` on something that belongs to an instance.

---

## 6. Q3 — ArrayList Data Analysis

One method. Usually one of: count matching, collect into a new list, remove matching, compute an average, find an extreme.

```java
public double averageOfPassing(ArrayList<Integer> scores) {
    if (scores.size() == 0) return 0.0;          // empty guard
    int sum = 0, count = 0;
    for (int s : scores) {
        if (s >= 60) { sum += s; count++; }
    }
    if (count == 0) return 0.0;                  // no match guard
    return (double) sum / count;                 // cast before dividing
}
```

Watch for: `length` instead of `size()`, removing forward in a loop, forgetting the `(double)` cast, no guard when `count == 0`.

---

## 7. Q4 — 2D Array

One method. Usually one of: count/sum matching cells, a column total, a row search returning an index, a neighbour check.

```java
public int columnTotal(int[][] grid, int col) {
    int total = 0;
    for (int r = 0; r < grid.length; r++) {
        total += grid[r][col];                   // grid.length = rows
    }
    return total;
}
```

Watch for: `grid.length` used as the column count, `r`/`c` swapped, neighbour access without bounds checks, and assuming rows are equal length when the prompt does not say so.

---

## 8. Time Budget (90 minutes, typed)

| Block | Minutes | What to do |
| :--- | :--- | :--- |
| Q1 | 20 | Part A first; Part B only after A returns something |
| Q2 | 25 | Read the spec table twice, then fields → constructor → methods |
| Q3 | 18 | Short method; do not over-engineer |
| Q4 | 17 | Loops and bounds; check rows vs columns once |
| Review | 10 | Re-read each prompt and check the four rules below |

The Bluebook editor highlights syntax but does **not** autocomplete. Budget time for typos, keep braces balanced, and do not rename variables mid-answer.

---

## 9. The Twelve Point-Losers

| Mistake | Why it costs | Fix |
| :--- | :--- | :--- |
| Printing instead of returning | The rubric looks for `return` | Return the value; print nothing |
| Changed method signature | Header points are gone before logic is read | Copy it character for character |
| `void` on a constructor | Compile error in the answer | No return type on constructors |
| Hardcoded to the example | Hidden cases fail | Write the general loop |
| Re-implementing a provided method | The required call is missing | Call `obj.method()` |
| No `return` on one path | Missing-return checkpoint | Sentinel return after the loop |
| Forward removal from a list | Skips elements | Backward loop |
| `size` / `length` mix-up | Compile error, wrong bounds | `list.size()`, `arr.length`, `grid[r].length` |
| Integer division | Wrong numeric answer | `(double)` before dividing |
| Empty input unhandled | Exception or wrong value | Guard at the top |
| Uninitialised accumulator | Compile error | Declare with `0` / `""` / `false` |
| Leaving a part blank | Certain zero for that part | Write the skeleton and a comment |

---

## 10. Pre-Submit Check (each question)

- [ ] Header identical to the prompt (name, parameter types and order, return type).
- [ ] Value-returning method: `return` on every path; no `System.out.print` inside.
- [ ] All required provided-method calls present.
- [ ] Every field assigned in the constructor; every variable initialised.
- [ ] Collection bounds: `size()`, `length`, `grid.length` vs `grid[r].length` all correct.
- [ ] Removal loops walk backwards.
- [ ] Casts in place before any division that must be decimal.
- [ ] Empty / no-match input handled.
- [ ] Both parts of Q1 answered.
- [ ] Nothing hardcoded to the sample values in the prompt.
