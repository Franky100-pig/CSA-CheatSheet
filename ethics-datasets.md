# AP CSA Ethics & Data Sets: Privacy, Bias, Quality 🧭

Topic 4.1 and 4.2 of the framework are short, mostly conceptual, and worth 2%–10% of the multiple-choice section. They are pure recall once you know the four ideas — and they are easy points that many students skip.

---

## 1. The Four Ideas Being Tested

| Objective | The question it shows up as |
| :--- | :--- |
| **Privacy** | "Which practice best protects user privacy?" |
| **Algorithmic bias** | "The tool performs worse for group X. What is this called?" |
| **Data quality** | "The data set is incomplete. What is the likely effect?" |
| **Choosing a data set** | "Which data set is appropriate for this question?" |

### Privacy

- Personal data on a computer is at risk; programmers are expected to **safeguard** it.
- Risk grows with three things: **how much is collected**, **how long it is stored**, and **how many places it is shared with**.
- Practical safeguards: collect only what the task needs, remove identifying fields before analysis, limit access, delete when no longer needed, tell users what is collected and get consent.
- **Combining data sets re-identifies people.** A "anonymous" browsing log plus a public profile can point at one person, even though neither data set does alone. This is the usual "why is anonymisation not enough?" answer.

### Algorithmic bias

> **Algorithmic bias** — systemic and repeated errors in a program that create unfair outcomes for a specific group of users.

- It is **systematic**, not a one-off bug: the same group is affected again and again.
- It usually comes from the **data**, not from a programmer writing `if` statements against a group:
  - the sample did not include the group, or included it unequally;
  - the data records **past** decisions, so the past pattern is learned and repeated;
  - a **proxy** variable stands in for a protected trait (postcode for income, device type for age).
- A program can be biased even when its code is correct. "The algorithm follows the data it was trained on" is the correct framing.

### Data quality

- Data sets can be **incomplete** or **inaccurate**. Using them makes a program produce wrong results or work inefficiently.
- Two failure shapes to recognise:
  - **missing values**: averages and totals are skewed, categories disappear;
  - **wrong values**: the program runs, but answers are silently false - the worse case, because nothing throws.
- Cleaning is part of the job: drop or repair bad records, state assumptions, check ranges.

### Choosing a data set

- A data set's contents are tied to the **specific question** it was collected for. Using it for a different question is invalid, even if the fields look reusable.
- Before extrapolating, know **how the data was collected** — a self-selected survey, a single-city sample, or a one-year snapshot all limit what can be concluded.

---

## 2. Using a Data Set: The Workflow

| Step | What it looks like |
| :--- | :--- |
| 1. Understand the shape | A data set is a collection of values; rows are records, columns are fields |
| 2. Plan on paper | Sketch a table or chart of the fields you need before writing code |
| 3. Access one value at a time | Your algorithm reads one field, processes it, moves on — like a loop over records |
| 4. Accumulate | Count / sum / max / filter into a running variable |
| 5. Interpret with care | Report what the data supports, not what you hoped |

In code, a "data set" is just an array, an `ArrayList`, or a 2D array of records, and the analysis is the loops you already know:

```java
// average of one column, skipping records with a missing value (-1 here)
public static double averageValid(int[][] records, int column) {
    int sum = 0, count = 0;
    for (int r = 0; r < records.length; r++) {
        int v = records[r][column];
        if (v >= 0) { sum += v; count++; }
    }
    if (count == 0) return 0.0;          // never divide by zero
    return (double) sum / count;
}
```

---

## 3. Scenario → Concern (the matching question)

| Scenario | Concern |
| :--- | :--- |
| An app collects birth dates it never uses | Over-collection / privacy risk |
| Two "anonymous" data sets are joined and one person is identifiable | Re-identification |
| A hiring tool trained on ten years of past hires keeps favouring one group | Algorithmic bias from historical data |
| A medical model trained only on adults performs badly on children | Sampling bias / unrepresentative data |
| A survey posted on one forum is treated as national opinion | Self-selected, non-representative sample |
| Average income looks wrong because 40% of rows are blank | Incomplete data |
| A price field contains text like `"12,50"` and totals come out wrong | Inaccurate / misformatted data |
| A model for housing prices is reused to predict rents | Data set does not match the question |
| A sensor feed is used to make decisions after its calibration drifted | Stale / inaccurate data |

---

## 4. Answering These Questions

- Pick the **most specific** option: "the training data under-represents the group" beats "the program is unfair" and beats "the computer is broken".
- Bias is a property of **outcomes across a group**, not of a single wrong prediction. One bad output is a bug; the same bad output for one group repeatedly is bias.
- Privacy answers favour **collecting less, storing less, sharing less** — any option that adds collection "for later use" is wrong.
- Data-set answers favour **checking provenance first**: who collected it, from whom, for what question.
- If an option says "the data is anonymous, so privacy is protected", it is almost always a distractor.

---

## 5. Traps

| Assumption | Why it is wrong |
| :--- | :--- |
| "Deleting the name column makes a data set anonymous" | Combinations of remaining fields can re-identify |
| "A correct algorithm cannot produce biased results" | Correct code plus biased data = biased outcomes |
| "Bias means the programmer intended it" | It is usually an unintended consequence of sampling |
| "More data always improves quality" | More of the same biased or inaccurate data does not |
| "A large data set is a representative one" | Size says nothing about coverage |
| "Any data set with the fields I need will do" | Provenance and target question matter more than fields |
| "Missing values can be ignored" | Averages, totals and counts are all skewed |

---

## 6. Before You Move On

- [ ] Can state the definition of algorithmic bias in one sentence.
- [ ] Can name three privacy safeguards (collect less, anonymise, limit sharing).
- [ ] Can explain why anonymised data sets may still identify people.
- [ ] Can name two sources of bias (sampling, historical data, proxies).
- [ ] Can describe what incomplete or inaccurate data does to a program's output.
- [ ] Can explain why a data set collected for one question may not fit another.

---

## 7. Quick Self-Test

Six scenarios, one line each. Say the concern out loud before reading the answers.

1. A campus app asks for your home address so it can show the cafeteria menu.
2. A screening tool trained on five years of past applications keeps rejecting one group of applicants.
3. A survey open only to the app's own users is used to describe all teenagers.
4. An income column is 30% blank, and the program's average comes out far too high.
5. Two separately anonymised data sets are joined and a single person can be identified.
6. A model built for one city's housing market is reused for another city's rents.

### Answers

1. **Over-collection** — the address is not needed for the stated purpose; collect the minimum.
2. **Algorithmic bias from historical data** — the tool reproduces past decisions; the code is not the problem.
3. **Sampling bias** — the sample is self-selected and not representative of the population described.
4. **Incomplete data** — missing rows skew the total; a program can also be wrong without throwing.
5. **Re-identification** — anonymisation is per data set; combining sets restores uniqueness.
6. **Data set does not match the question** — contents were collected for a different context, so conclusions do not transfer.
