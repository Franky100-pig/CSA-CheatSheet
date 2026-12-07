# AP CSA Tracing Traps: Reading Code Without Guessing 🔍

Most multiple-choice points are lost by *guessing* at output instead of tracing. These are the constructs where a guess is reliably wrong — plus the paper method that catches all of them.

---

## 1. Loop Bounds: Count Before You Execute

| Loop header | Iterations | Values taken |
| :--- | :--- | :--- |
| `for (int i = 0; i < 5; i++)` | 5 | 0 1 2 3 4 |
| `for (int i = 0; i <= 5; i++)` | **6** | 0 1 2 3 4 5 |
| `for (int i = 1; i <= 5; i++)` | 5 | 1 2 3 4 5 |
| `for (int i = 5; i > 0; i--)` | 5 | 5 4 3 2 1 |
| `for (int i = 0; i < n; i += 2)` | ceil(n / 2) | 0 2 4 ... |
| `for (int i = 1; i < n; i *= 2)` | floor(log2 n) + 1 | 1 2 4 8 ... |

- `<` with `length` is the correct idiom: `i < arr.length`. Using `<=` adds one iteration and then an exception.
- `i *= 2` means the loop runs far fewer times than it looks — trace it, do not estimate.
- A loop whose condition never becomes false is an infinite loop: `for (int i = 0; i < 5; i--)`.

**Off-by-one at the end of the body.** `for (int i = 0; i < arr.length - 1; i++)` visits every element except the last — sometimes intended (comparing neighbours), often a bug.

---

## 2. The Loop Variable After the Loop

```java
int i;
for (i = 0; i < 5; i++) { }
System.out.println(i);      // 5  - the value that FAILED the condition
```

- A `for` loop always leaves the counter at the first value that failed the test — one past the last executed value (or one below, counting down).
- If the counter was declared in the header (`for (int i = ...)`), it is **out of scope** after the loop: using it is a CE, not a zero.
- A `while` loop's variable keeps whatever the last body execution left.

---

## 3. Nested Loops: Multiply, Then Check the Inner Reset

```java
for (int r = 0; r < 3; r++) {
    for (int c = 0; c < 4; c++) {
        // body runs 3 * 4 = 12 times
    }
}
```

| Shape | Total executions of the body |
| :--- | :--- |
| Outer `n`, inner `m`, independent | `n * m` |
| Inner bound depends on outer: `c < r` | `0 + 1 + 2 + ... + (n-1)` = `n(n-1)/2` |
| Inner bound: `c <= r` | `1 + 2 + ... + n` = `n(n+1)/2` |
| Inner loop restarts `c` at 0 each time | Inner runs fully for **every** outer iteration |

The classic mistake is assuming the inner loop continues where it left off. It **resets every time** the outer body starts.

```java
int count = 0;
for (int i = 0; i < 4; i++)
    for (int j = i; j < 4; j++)
        count++;          // 4 + 3 + 2 + 1 = 10
```

---

## 4. Short-Circuit: The Right Side May Never Run

```java
int count = 0;
if (count++ > 0 && expensive()) { ... }   // expensive() is NEVER called
System.out.println(count);                // 1   (the ++ still happened)
```

- `A && B`: if `A` is `false`, `B` is skipped. `A || B`: if `A` is `true`, `B` is skipped.
- Skipped means **side effects do not happen** — no increment, no method call, no exception.
- This is why `list.size() > 0 && list.get(0) > 0` is safe and the reversed order is not.
- In a trace, write down whether each operand actually executed; the whole point of the question is usually that one did not.

---

## 5. Integer Arithmetic Inside Expressions

```java
int a = 7, b = 2;
a / b                 // 3     integer division, truncates toward zero
(double) a / b        // 3.5   cast applies to a, then promotion
(double) (a / b)      // 3.0   division already happened: too late
a % b                 // 1
-7 % 3                // -1    the sign follows the LEFT operand
7 % -3                // 1
5 / 2 * 2             // 4     not 5
```

- Cast placement decides the answer; `(double)` must appear **before** the division.
- `%` is not "always positive": with a negative left operand the result is negative. Useful test: `i % 2 == 0` is the even check, `i % 2 != 0` the odd.
- Overflow wraps silently: `int` arithmetic that exceeds `Integer.MAX_VALUE` goes negative with no error.

---

## 6. Boolean Operator Precedence

```java
!a && b || c          // ((!a) && b) || c
a || b && c           // a || (b && c)
!(a && b)             // equals !a || !b   (De Morgan)
```

Order: `!` binds tightest, then `&&`, then `||`. `&&` and `||` do **not** have equal precedence — that assumption flips answers.

---

## 7. Aliasing During a Trace

```java
int[] a = {1, 2, 3};
int[] b = a;          // same array, two names
b[0] = 9;
System.out.println(a[0]);   // 9

int x = a[1];         // copies the VALUE
x = 100;              // a[1] is still 2
```

- Assignment of an array or object copies the **reference**; assignment of a primitive copies the value.
- Two references to one object: every change is visible through both names. When a question shows `arr2 = arr1`, write "alias" next to them before tracing.
- Swapping contents through a reference (`b[0] = 9`) is not the same as reassigning the variable (`b = new int[3]`).

---

## 8. Recursion: Trace the Two Directions

> Recursion is **trace-only** on the exam: you are never asked to write a recursive method, only to determine the result of calling one.

```java
public static void f(int n) {
    if (n == 0) return;      // base case
    System.out.print(n);     // on the way DOWN
    f(n - 1);                // recursive call
    System.out.print(n);     // on the way BACK UP
}
f(3);                        // prints 321123
```

| Call | Depth | Prints before | Prints after |
| :--- | :--- | :--- | :--- |
| `f(3)` | 1 | `3` | `3` |
| `f(2)` | 2 | `2` | `2` |
| `f(1)` | 3 | `1` | `1` |
| `f(0)` | 4 | — | — |

- Statements **before** the recursive call run on the way down; statements **after** run on the way up, in reverse order.
- Number of calls for `f(n)` with base case at 0: `n + 1` (including the base call).
- A value that accumulates returns only when the stack unwinds: `return n + f(n - 1)` builds its result while coming back up.
- Tracing order: expand calls downward first, then evaluate returns upward — never both at once.

---

## 9. `switch` Falls Through

```java
int n = 2;
switch (n) {
    case 1: System.out.print("one");
    case 2: System.out.print("two");     // matches here
    case 3: System.out.print("three");   // NO break above -> runs too
    default: System.out.print("other");
}
// prints "twothreeother"
```

Without `break`, execution continues into the next case regardless of the value. Always check for a missing `break` before deciding the output.

---

## 10. How to Trace on Paper (the part that actually saves points)

1. **One column per variable**, one row per change; add a "printed" column for output questions.
2. Execute **one iteration at a time** — do not jump to the pattern, even when it "looks like" a sum.
3. Write the value of every condition as `true`/`false` before entering the body.
4. When a method call appears, note whether it even ran (see short-circuit).
5. For recursion, draw the calls downward, then the returns upward.
6. Verify the loop count against the formula in §1 — if they disagree, re-trace, do not re-guess.

---

## 11. Trap Round-Up

| Situation | The wrong instinct | The truth |
| :--- | :--- | :--- |
| `i <= arr.length` | "covers every index" | Exception on the last iteration |
| `count++ > 0 && ...` | "count is incremented anyway" | It is: `count` goes up, but the right side never runs |
| Nested loops | "inner continues from where it stopped" | Inner restarts at its initial value |
| `(double) (a / b)` | "this is 3.5" | `3.0` — the integer division already happened |
| `-7 % 3` | "1" | `-1` |
| `a || b && c` | `(a || b) && c` | `a || (b && c)` |
| `arr2 = arr1` | "a copy" | An alias: both names, one array |
| Recursive print | "prints in call order" | Post-call prints come back in reverse |
| `switch` without `break` | Runs one case | Runs every case after the match |
| Loop counter after the loop | "last value used" | First value that failed the test |

---

## 12. Before You Move On

- [ ] Iteration count computed from the header, not estimated.
- [ ] Each condition's `true`/`false` written down before entering a body.
- [ ] Short-circuited operands marked as "not executed".
- [ ] Casts placed before the arithmetic they are meant to affect.
- [ ] Every `arr2 = arr1` labelled alias or copy.
- [ ] Recursion traced down, then up, with call count checked.
- [ ] Missing `break` checked in every `switch`.
- [ ] Final answer re-read against the trace table, not against intuition.
