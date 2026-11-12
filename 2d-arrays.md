# AP CSA 2D Arrays: Bounds, Order & Traversal 🧱

A 2D array is an array of arrays. Almost every lost point in this topic comes from one of three things: the wrong `length`, the loops in the wrong order, or an index that walks off the edge while checking neighbours.

---

## 1. Shape: Rows First, Then Columns

```java
int[][] grid = new int[3][4];     // 3 rows, 4 columns (row-major)
int[][] grid2 = {                 // same idea, with values
    {1, 2, 3},
    {4, 5, 6}
};
int[][] ragged = new int[3][];    // 3 rows, each row still null
ragged[0] = new int[5];           // row 0 has 5 columns
```

| Expression | Means | Note |
| :--- | :--- | :--- |
| `grid.length` | number of **rows** | The outer array's length |
| `grid[0].length` | number of **columns** in row 0 | `grid[r].length` is the safe form |
| `grid[2][3]` | row 2, column 3 | Index order is `[row][col]`, never `[x][y]` |
| `grid[0]` | the whole first row (an `int[]`) | Sortable, printable, passable to a method |

**The empty-array trap.** `grid[0].length` throws `ArrayIndexOutOfBoundsException` when the array has zero rows, because there is no row 0 to ask. Guard it, or take the column count as a parameter:

```java
if (grid.length == 0) return 0;          // guard before touching grid[0]
int cols = grid[0].length;
```

---

## 2. Traversal: Which Loop Is Outer?

| Order | Outer loop | Inner loop | Visit sequence |
| :--- | :--- | :--- | :--- |
| **Row-major** | `for (int r = 0; r < grid.length; r++)` | `for (int c = 0; c < grid[r].length; c++)` | (0,0) (0,1) (0,2) (1,0) ... |
| **Column-major** | `for (int c = 0; c < grid[0].length; c++)` | `for (int r = 0; r < grid.length; r++)` | (0,0) (1,0) (2,0) (0,1) ... |

```java
// Row-major: the default for "process every element"
for (int r = 0; r < grid.length; r++) {
    for (int c = 0; c < grid[r].length; c++) {
        System.out.print(grid[r][c] + " ");
    }
    System.out.println();               // newline at the end of each ROW
}

// Column-major: needed for column sums, or transposed output
for (int c = 0; c < grid[0].length; c++) {
    int colSum = 0;
    for (int r = 0; r < grid.length; r++) colSum += grid[r][c];
    System.out.println("column " + c + ": " + colSum);
}
```

**Ragged rows break `grid[0].length`.** If rows can differ in length, the inner loop bound must be `grid[r].length`, not `grid[0].length`:

```java
for (int r = 0; r < ragged.length; r++) {
    for (int c = 0; c < ragged[r].length; c++) {   // per-row bound
        // ...
    }
}
```

---

## 3. Four Patterns You Will Be Asked to Write

```java
// 1. Total of every element
public static int total(int[][] grid) {
    int sum = 0;
    for (int r = 0; r < grid.length; r++)
        for (int c = 0; c < grid[r].length; c++)
            sum += grid[r][c];
    return sum;
}

// 2. Largest element: seed with the first cell, not with 0
public static int max(int[][] grid) {
    int best = grid[0][0];
    for (int r = 0; r < grid.length; r++)
        for (int c = 0; c < grid[r].length; c++)
            if (grid[r][c] > best) best = grid[r][c];
    return best;
}

// 3. Row with the largest sum: aggregate, then compare
public static int bestRow(int[][] grid) {
    int bestIndex = 0, bestSum = Integer.MIN_VALUE;
    for (int r = 0; r < grid.length; r++) {
        int sum = 0;
        for (int c = 0; c < grid[r].length; c++) sum += grid[r][c];
        if (sum > bestSum) { bestSum = sum; bestIndex = r; }
    }
    return bestIndex;
}

// 4. Count elements matching a condition
public static int countAbove(int[][] grid, int limit) {
    int count = 0;
    for (int[] row : grid)                    // enhanced for over rows
        for (int value : row)                 // then over the cells
            if (value > limit) count++;
    return count;
}
```

The enhanced `for` reads cleanly but gives you **no indices** — use it only when you do not need `r` / `c`.

---

## 4. Neighbours: The Off-By-One Factory

Any "check the cells around this one" question needs four boundary tests. Forget one and you get `ArrayIndexOutOfBoundsException` at runtime, not a compile error.

```java
public static int countNeighbours(int[][] grid, int r, int c) {
    int count = 0;
    for (int dr = -1; dr <= 1; dr++) {
        for (int dc = -1; dc <= 1; dc++) {
            boolean isSelf = (dr == 0 && dc == 0);
            int nr = r + dr, nc = c + dc;
            if (!isSelf && nr >= 0 && nr < grid.length &&
                nc >= 0 && nc < grid[nr].length) {
                count++;
            }
        }
    }
    return count;
}
```

Order matters in that guard: check `nr` first, then use it to bound `nc`. Reversing them re-creates the exception you were avoiding.

---

## 5. Passing and Copying

- A 2D array parameter is a **reference**: changes to `grid[r][c]` are visible to the caller.
- `int[][] copy = grid;` is an **alias**, not a copy — two names, one grid.
- A real copy needs a new outer array **and** new rows; `Arrays.copyOf` is not on the quick reference, so write the loops.
- `int[][] fresh = new int[3][4];` comes filled with `0`; a `String[][]` comes filled with `null` slots.
- 2D arrays have no `.size()` and no `.add()`. Nothing resizes.

---

## 6. Traps

| Written | What happens | Correct form |
| :--- | :--- | :--- |
| `for (int c = 0; c < grid.length; c++)` for columns | Only walks as many columns as there are rows | `c < grid[0].length` (or `grid[r].length`) |
| `grid[0].length` on a 0-row array | `ArrayIndexOutOfBoundsException` | Guard with `grid.length == 0` |
| `grid[i][j]` with `i` = column | Transposed values, silently wrong | `grid[row][col]` |
| Inner loop bound `grid[0].length` on a ragged array | `AIOOBE` or skipped cells | `grid[r].length` |
| Neighbour check without `nr >= 0` | `AIOOBE` at the top/left edge | Full four-part guard |
| `new int[4][3]` meaning "4 columns, 3 rows" | Shape swapped: everything is transposed | First size is **rows** |
| `grid.length()` | `CE: cannot find symbol` | `grid.length` (field, no parentheses) |
| `int[][] c = grid;` then editing `c` | Caller's grid changes too | Copy row by row |
| `grid[r][c] = "x"` on an `int[][]` | `CE: incompatible types` | Match the element type |

---

## 7. Before You Submit

- [ ] Declared shape read as **rows then columns**; loops match that order.
- [ ] Outer bound `grid.length`, inner bound `grid[r].length` (never `grid.length` twice).
- [ ] Empty-input case handled before touching `grid[0]`.
- [ ] Row-major vs column-major chosen deliberately; the printed output order matches the prompt.
- [ ] Neighbour access guarded on all four sides, and the guard uses the updated index.
- [ ] Accumulators seeded correctly (`0` for sums, `grid[0][0]` for max).
- [ ] Any "modify the array" method mutates in place and returns `void`; anything else returns a new value.
- [ ] Traced once on a 2×3 grid by hand, writing down the `(r, c)` pairs in visit order.
