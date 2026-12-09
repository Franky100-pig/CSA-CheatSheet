# AP CSA Cheat Sheet ☕📘

Each topic contains both the **Markdown (`.md`)** source and its exact matching **PDF (`.pdf`)** for easy downloading and printing:

> **2026 framework note:** inheritance (`extends` / `super`) is *enrichment* in the current course description, not required content — the framework carries an exclusion statement for designing and implementing inheritance. The exam instead added `File` / `Scanner`, `String.split`, `Integer.parseInt` / `Double.parseDouble`, and data ethics. Anything marked *enrichment* below is worth class time, not exam priority.

---

## 📑 Documents & Direct Downloads

### 1. Compile Errors (CE) Guide
11 Most frequent Java compilation errors with definitions, causes, broken code, and verified fixes:
- 📄 **PDF**: **[common-compile-errors.pdf](./common-compile-errors.pdf)** (Print-ready)
- 📝 **Markdown**: **[common-compile-errors.md](./common-compile-errors.md)** (Raw / GitHub Markdown)

---

### 2. Key Concepts Checklist (Static vs. Non-Static #01)
Master review checklist for core AP CSA concepts:
- 📄 **PDF**: **[key-concepts-checklist.pdf](./key-concepts-checklist.pdf)** (Print-ready)
- 📝 **Markdown**: **[key-concepts-checklist.md](./key-concepts-checklist.md)** (Raw / GitHub Markdown)

---

### 3. Class Template (Write-a-Class-from-Scratch)
Complete annotated class skeleton, a six-step recipe for "write a class" questions, four variations (subclass, `ArrayList` field, array field, static utility), and the traps that cost points:
- 📄 **PDF**: **[class-template.pdf](./class-template.pdf)** (Print-ready)
- 📝 **Markdown**: **[class-template.md](./class-template.md)** (Raw / GitHub Markdown)

---

### 4. Writing Methods: Rules, Patterns & Traps
Method anatomy, return rules, parameter passing (the highest-value trap), shadowing, overloading vs overriding, six method patterns you actually write, recursion notes, a section on calling library methods (`Math` return types, cast traps, random ranges, `String`/`ArrayList` signatures — expanded into its own sheet in topic 6), and a trap table:
- 📄 **PDF**: **[method-writing-notes.pdf](./method-writing-notes.pdf)** (Print-ready)
- 📝 **Markdown**: **[method-writing-notes.md](./method-writing-notes.md)** (Raw / GitHub Markdown)

---

### 5. Keywords & Modifiers Reference
Every keyword the exam uses, grouped by job: access modifiers, `static`, `final`, `void`, `this`/`super`, `new`, `null`, `extends`, `return`, control flow, the combinations you type constantly, and a keyword-level trap table:
- 📄 **PDF**: **[keyword-reference.pdf](./keyword-reference.pdf)** (Print-ready)
- 📝 **Markdown**: **[keyword-reference.md](./keyword-reference.md)** (Raw / GitHub Markdown)

---

### 6. The Math Class: Methods, Casts & Ranges
Standalone reference for `Math`: the four quick-reference methods with exact signatures, `abs` overloads, `pow`/`sqrt` returning `double`, `NaN` and overflow edge cases, the random range formulas (and the three ways they break), a four-way rounding comparison, exam patterns, and a trap table:
- 📄 **PDF**: **[math-class.pdf](./math-class.pdf)** (Print-ready)
- 📝 **Markdown**: **[math-class.md](./math-class.md)** (Raw / GitHub Markdown)

---

### 7. 2D Arrays: Bounds, Order & Traversal
`grid.length` vs `grid[0].length`, the empty-array exception, row-major vs column-major, four patterns you get asked to write, neighbour loops with four-sided guards, aliasing, and a trap table:
- 📄 **PDF**: **[2d-arrays.pdf](./2d-arrays.pdf)** (Print-ready)
- 📝 **Markdown**: **[2d-arrays.md](./2d-arrays.md)** (Raw / GitHub Markdown)

---

### 8. ArrayList: Index Shifts & Safe Mutation
The index map for every method, the forward-removal bug with both safe fixes, `remove(int)` vs `remove(Object)`, what enhanced `for` cannot do, aliasing vs copying, four patterns, and a trap table:
- 📄 **PDF**: **[arraylist.pdf](./arraylist.pdf)** (Print-ready)
- 📝 **Markdown**: **[arraylist.md](./arraylist.md)** (Raw / GitHub Markdown)

---

### 9. Reading Text Files (one-page note)
`File` + `Scanner` template, the six things that bite (including `nextLine()` returning an empty string after `nextInt()`), and what the reference lists versus what the framework excludes. Short on purpose: no FRQ type asks you to write this:
- 📄 **PDF**: **[reading-files-note.pdf](./reading-files-note.pdf)** (Print-ready)
- 📝 **Markdown**: **[reading-files-note.md](./reading-files-note.md)** (Raw / GitHub Markdown)

---

### 10. String Methods: Bounds, Returns & Immutability
The reference's String methods with exact return types, what is *not* printed on it (`charAt`, `toUpperCase`, ...), the three ways `substring` throws, `indexOf` returning `-1`, `compareTo` as a sign, `split` returning an array, `char + char` arithmetic, and four write-up patterns:
- 📄 **PDF**: **[string-methods.pdf](./string-methods.pdf)** (Print-ready)
- 📝 **Markdown**: **[string-methods.md](./string-methods.md)** (Raw / GitHub Markdown)

---

### 11. Tracing Traps: Reading Code Without Guessing
Loop iteration counts, the counter's value after the loop, nested and triangular loops, short-circuited side effects, integer division and cast placement, aliasing, recursion traced in both directions, `switch` fall-through, and a paper-tracing method:
- 📄 **PDF**: **[tracing-traps.pdf](./tracing-traps.pdf)** (Print-ready)
- 📝 **Markdown**: **[tracing-traps.md](./tracing-traps.md)** (Raw / GitHub Markdown)

---

### 12. Sorting & Searching: Step-by-Step Traces
The five algorithms in scope (and the ones that never appear), a worked binary-search trace table, per-pass traces for selection and insertion sort, merge-sort levels, a side-by-side comparison of swaps/shifts and complexities, and the counting traps:
- 📄 **PDF**: **[sorting-searching.pdf](./sorting-searching.pdf)** (Print-ready)
- 📝 **Markdown**: **[sorting-searching.md](./sorting-searching.md)** (Raw / GitHub Markdown)

---

### 13. Ethics & Data Sets: Privacy, Bias, Quality
The four ideas from Topics 4.1–4.2, a scenario → concern matching table, the data-set analysis workflow, how the multiple-choice options are usually worded, and a six-question self-test with answers:
- 📄 **PDF**: **[ethics-datasets.pdf](./ethics-datasets.pdf)** (Print-ready)
- 📝 **Markdown**: **[ethics-datasets.md](./ethics-datasets.md)** (Raw / GitHub Markdown)

---

### 14. Wrapper Classes: Autoboxing & the Integer Traps
Why `ArrayList<Integer>` needs objects, the autoboxing/unboxing rules, what the reference gives you, and the four traps: `==` on two `Integer`s, `null` unboxing, silent overflow, and `remove` ambiguity:
- 📄 **PDF**: **[wrapper-classes.pdf](./wrapper-classes.pdf)** (Print-ready)
- 📝 **Markdown**: **[wrapper-classes.md](./wrapper-classes.md)** (Raw / GitHub Markdown)

---

### 15. FRQ Strategy: Four Questions, 90 Minutes
The structure of Section II, how the rubric awards points, seven rules that apply to every FRQ, a playbook per question (Q1 two parts, Q2 spec table → class, Q3 ArrayList, Q4 2D array), a time budget for the Bluebook editor, the twelve point-losers, and a pre-submit check:
- 📄 **PDF**: **[frq-strategy.pdf](./frq-strategy.pdf)** (Print-ready)
- 📝 **Markdown**: **[frq-strategy.md](./frq-strategy.md)** (Raw / GitHub Markdown)

---

## 🚀 Quick Exam Tips
1. **Static vs. Non-Static**: `static` belongs to the Class (1 shared copy); non-static belongs to individual object instances created with `new`.
2. **Syntax Differences**:
   - Arrays: `arr.length` (variable, no `()`)
   - Strings: `str.length()` (method, with `()`)
   - ArrayLists: `list.size()` (method, with `()`)
3. **Integer Division**: `5 / 2 == 2`. Cast to double first if decimal is required: `(double) 5 / 2 == 2.5`.
4. **Strings are Immutable**: `str.toLowerCase()` produces a new string; it does NOT alter the original.
5. **ArrayList Removals**: Always iterate backwards (`for (int i = list.size() - 1; i >= 0; i--)`) when removing elements in a loop to avoid index skip bugs.
6. **Constructors Have No Return Type**: `public Student(String n)` — adding `void` breaks it (`invalid method declaration; return type required`).
7. **Parameters Are Copies**: for an object the copy is the *reference*. Mutating the object is visible to the caller; reassigning the parameter is not.
8. **`final` Does Not Freeze Contents**: `final int[] a` locks the reference, not the values — `a[0] = 5;` is still legal.
9. **Cast the Whole Expression**: `(int) Math.random() * 10` is always `0` — the cast hits the fraction first. Write `(int) (Math.random() * 10)`.
10. **`Math.pow` Returns a `double`**: `int x = Math.pow(2, 3);` does not compile, even though the answer looks like an integer.

---
Created with GitDev Studio.
