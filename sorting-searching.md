# AP CSA Sorting & Searching: Step-by-Step Traces 🔃

Four algorithms are in scope. The exam asks you to **trace their steps**, not to write them from scratch — so the skill is: know what one pass does, and count correctly.

| In scope | Excluded (never appears) |
| :--- | :--- |
| Linear search | Interpolation search, hash-based search |
| Binary search (sorted data only) | Anything other than linear / binary |
| Selection sort | Bubble sort, quick sort, heap sort |
| Insertion sort | — |
| Merge sort | — |

---

## 1. Linear Search

Check element by element, left to right (or right to left), until found or exhausted.

```java
public static int linearSearch(int[] a, int target) {
    for (int i = 0; i < a.length; i++) {
        if (a[i] == target) return i;
    }
    return -1;
}
```

| Property | Value |
| :--- | :--- |
| Data must be sorted? | No |
| Best case | 1 comparison — target is the first element, `O(1)` |
| Worst case | `n` comparisons — target is last or absent, `O(n)` |
| Failure signal | returns `-1` |
| On a 2D array | search row by row: outer loop rows, inner loop columns |
| On an `ArrayList` | same loop with `size()` and `get(i)` |

For `String`s the comparison is `.equals(...)`, never `==`.

---

## 2. Binary Search (sorted only)

Halve the range each step by comparing with the middle element.

```java
public static int binarySearch(int[] a, int target) {
    int low = 0, high = a.length - 1;
    while (low <= high) {
        int mid = (low + high) / 2;      // integer division: rounds DOWN
        if (a[mid] == target) return mid;
        if (a[mid] < target) low = mid + 1;   // discard the left half
        else high = mid - 1;                 // discard the right half
    }
    return -1;
}
```

**Worked trace** — `a = {2, 5, 8, 12, 16, 23, 38, 56, 72}`, target `23`:

| Step | low | high | mid | `a[mid]` | Decision |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | 8 | 4 | 16 | too small: `low = 5` |
| 2 | 5 | 8 | 6 | 38 | too big: `high = 5` |
| 3 | 5 | 5 | 5 | 23 | found at index 5 |

| Property | Value |
| :--- | :--- |
| Data must be sorted? | **Yes** — on unsorted data it can miss an existing value |
| Comparisons | at most about `log2 n + 1`, so 9 elements take at most 4 |
| Loop ends when | `low > high` (then the value is absent) |
| `mid` formula | `(low + high) / 2`, integer division; never `(low + high + 1) / 2` here |
| Two ways to write it | iterative (above) or recursive — both are in scope |

Binary search on 1,000,000 sorted values needs at most 20 comparisons; linear search needs up to 1,000,000. That efficiency contrast is a standard multiple-choice answer.

---

## 3. Selection Sort

Repeatedly find the smallest remaining element and swap it into the next position.

```java
public static void selectionSort(int[] a) {
    for (int i = 0; i < a.length - 1; i++) {
        int minIndex = i;
        for (int j = i + 1; j < a.length; j++) {
            if (a[j] < a[minIndex]) minIndex = j;
        }
        int temp = a[i]; a[i] = a[minIndex]; a[minIndex] = temp;
    }
}
```

**Trace** — `{5, 1, 4, 2, 8}`:

| Pass | Unsorted portion | Smallest found | Array after the pass |
| :--- | :--- | :--- | :--- |
| 1 | 5 1 4 2 8 | 1 (index 1) | `{1, 5, 4, 2, 8}` |
| 2 | 5 4 2 8 | 2 (index 3) | `{1, 2, 4, 5, 8}` |
| 3 | 4 5 8 | 4 (index 2) | `{1, 2, 4, 5, 8}` (swap with itself) |
| 4 | 5 8 | 5 (index 3) | `{1, 2, 4, 5, 8}` (swap with itself) |

- Passes: `n - 1`. Once one element is left, it is already in place.
- Swaps: at most `n - 1` — selection sort makes **the fewest swaps** of the three. This is the usual comparison question.
- Comparisons: `n(n-1)/2` regardless of the input, so **always `O(n²)`**, even on sorted data.
- The sorted part at the **front** grows and is **final**: a swapped-in element never moves again.

---

## 4. Insertion Sort

Take the next unsorted element and shift larger sorted elements right to make room.

```java
public static void insertionSort(int[] a) {
    for (int i = 1; i < a.length; i++) {
        int key = a[i];
        int j = i - 1;
        while (j >= 0 && a[j] > key) {   // shift, do not swap
            a[j + 1] = a[j];
            j--;
        }
        a[j + 1] = key;
    }
}
```

**Trace** — `{5, 1, 4, 2, 8}`:

| i | key | Shifts performed | Array after inserting |
| :--- | :--- | :--- | :--- |
| 1 | 1 | `5` moves right | `{1, 5, 4, 2, 8}` |
| 2 | 4 | `5` moves right | `{1, 4, 5, 2, 8}` |
| 3 | 2 | `5`, then `4` move right | `{1, 2, 4, 5, 8}` |
| 4 | 8 | none (already in place) | `{1, 2, 4, 5, 8}` |

| Property | Value |
| :--- | :--- |
| Best case | already sorted: `n - 1` comparisons, no shifts, `O(n)` |
| Worst case | reverse sorted: `O(n²)` |
| Sorted part | the **front**, but **not final** — later elements can be inserted before ones already placed |
| Mechanism | shifting (assignment), not swapping |

The "already almost sorted" case is why insertion sort beats selection sort on real data — and why "insertion sort is always `O(n²)`" is a false statement.

---

## 5. Merge Sort

Split in half until each piece has one element, then merge sorted halves back together.

```java
public static void mergeSort(int[] a, int from, int to) {
    if (to - from < 1) return;             // one element: already sorted
    int mid = (from + to) / 2;
    mergeSort(a, from, mid);               // sort the left half
    mergeSort(a, mid + 1, to);             // sort the right half
    merge(a, from, mid, to);               // merge the two sorted halves
}
```

Merge step, `{1, 5}` + `{2, 4}`: compare fronts (`1` vs `2`), take `1`; then `5` vs `2`, take `2`; then `5` vs `4`, take `4`; the rest of the first half (`5`) is appended → `{1, 2, 4, 5}`.

| Property | Value |
| :--- | :--- |
| Levels of splitting | `log2 n` (8 elements → 3 levels) |
| Work per level | each element is compared/merged once → `n` |
| Total | `n log n`, in every case |
| Extra memory | yes, a temporary array for merging |
| Sorted parts | all halves are sorted before any merge of a level finishes |

**Trace order gotcha:** the recursion splits **left half first, all the way down**, before the right half is touched. For `{5, 1, 4, 2}`: split `{5,1}` and `{4,2}`; split `{5}`,`{1}`; merge → `{1,5}`; then `{4}`,`{2}`; merge → `{2,4}`; finally merge `{1,5}` + `{2,4}` → `{1,2,4,5}`.

---

## 6. Side-by-Side

| Algorithm | Sorted in the end? | Best | Worst | Key numbers |
| :--- | :--- | :--- | :--- | :--- |
| Linear search | — | `O(1)` | `O(n)` | `n` comparisons worst |
| Binary search | must already be sorted | `O(1)` | `O(log n)` | `log2 n` halvings |
| Selection sort | front, final | `O(n²)` | `O(n²)` | `n-1` passes, ≤`n-1` swaps |
| Insertion sort | front, not final | `O(n)` | `O(n²)` | shifts, not swaps |
| Merge sort | whole array | `O(n log n)` | `O(n log n)` | `log2 n` levels, needs temp space |

---

## 7. Traps

| Written / assumed | What happens | Correct understanding |
| :--- | :--- | :--- |
| Binary search on unsorted data | Misses values that exist | Sorting is a **precondition** |
| `while (low < high)` in binary search | Skips the last candidate | `while (low <= high)` |
| `mid = (low + high + 1) / 2` | Biased split, wrong on some inputs | `(low + high) / 2` |
| "Selection sort is faster on sorted input" | It still makes `n(n-1)/2` comparisons | Always `O(n²)` |
| "Insertion sort is always `O(n²)`" | Already-sorted input is `O(n)` | Depends on input order |
| Confusing the two sorts' properties | Wrong answer about swaps | Selection swaps, insertion shifts |
| "Merge sort is `O(n²)` because of recursion" | It is `n log n` | `log2 n` levels × `n` work |
| Counting levels of merge sort | Off by one | `8` elements → `3` levels (`2³`) |
| Forgetting merge sort's extra array | "It's a constant-space sort" | It needs temporary storage |
| Selection sort's sorted part "not final" | Wrong: it **is** final | Only insertion sort's is provisional |

---

## 8. Before You Submit

- [ ] Binary search used only on data the prompt states is sorted.
- [ ] Trace tables written per step: `low`, `high`, `mid`, comparison, then the new bound.
- [ ] `mid` computed with integer division, and the loop boundary `low <= high` kept.
- [ ] For sorting traces, the array written out **after every pass**, not just at the end.
- [ ] Swaps vs shifts identified: selection swaps, insertion shifts.
- [ ] Best case checked before claiming `O(n²)` for insertion sort.
- [ ] Merge sort traces split left first, then merge upward, with the level count verified.
