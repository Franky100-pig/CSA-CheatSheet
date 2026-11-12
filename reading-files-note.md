# AP CSA Reading Text Files: One-Page Note 📄

Framework Topic 4.6 asks you to "develop code to read data from a text file", and `File` / `Scanner` are on the quick reference — but no FRQ type is a file question. Multiple choice may show a snippet to trace; no FRQ asks you to write one. So: read it fluently, memorise one template.

---

## 1. The Template

```java
import java.io.File;
import java.io.IOException;
import java.util.Scanner;

public class Reader {
    public static void main(String[] args) throws IOException {
        Scanner in = new Scanner(new File("scores.txt"));
        while (in.hasNext()) {                 // hasNext drives the loop
            String line = in.nextLine();
            // ... process line ...
        }
        in.close();                            // always close
    }
}
```

- `File` and `IOException` live in `java.io`, `Scanner` in `java.util` — both imports are required.
- `throws IOException` goes on the header of the method that opens the file. Without it, `new Scanner(new File(...))` does not compile.
- If the path is wrong, the program terminates with the exception; there is no recovery expected on the exam.

---

## 2. The Six Things That Bite

| Situation | Behaviour | What to do |
| :--- | :--- | :--- |
| `nextInt()` immediately followed by `nextLine()` | `nextLine()` returns the **empty string** (the newline was left behind) | Call `nextLine()` once to clear it, or read tokens with `next()` |
| Reading past the end | `NoSuchElementException` | Loop condition `in.hasNext()` |
| Token of the wrong type | `InputMismatchException` | Check `hasNextInt()` / `hasNextDouble()` (existence only: only `hasNext` is on the reference) |
| Forgetting `close()` | File handle leaks; marked wrong in a written answer | Close once, after the loop |
| Forgetting `throws IOException` | `CE: unreported exception IOException` | Add it to the method header |
| File line is `"12,34"` and you call `nextInt()` | `InputMismatchException` | Read the line, then `split(",")` and `Integer.parseInt` |

---

## 3. What Is On the Reference — and What Is Excluded

| On the quick reference | Excluded by the framework |
| :--- | :--- |
| `Scanner(File f)`, `File(String pathname)` | `new Scanner(System.in)` — keyboard input is out of scope |
| `int nextInt()`, `double nextDouble()`, `boolean nextBoolean()` | Writing to files (`PrintWriter`, `FileWriter`) |
| `String nextLine()`, `String next()` | Any special regex behaviour of a `split` delimiter |
| `boolean hasNext()`, `void close()` | `hasNextInt()` / `hasNextDouble()` — legal Java, not printed; `try` / `catch` unnecessary |

---
