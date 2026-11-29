# Lecture 7: CKY Parsing and Evaluating Parsers

**University of Hilla** · Dept. AI / NLP · 2026/27
**Assistant lecturer:** Hussein Mahdi Al-Rubaie
**Duration:** 90 minutes (theory) · **Date:** 11/28/2026

---

## Questions for today

By the end of this lecture, you will be able to answer:

1. Why does parsing need **dynamic programming**?
2. What is **Chomsky Normal Form (CNF)**, and how do we **convert** a CFG to CNF?
3. What does a cell **[i, j]** in the **CKY table** mean, and what are **fenceposts**?
4. In what **order** does CKY fill the table, and what is the **split point k**?
5. What is the difference between a **recognizer** and a **parser**, and what are **back-pointers**?
6. Does CKY choose the **best** parse tree?
7. How do we **evaluate** a parser with **PARSEVAL**?

---

## 1. Where We Stopped Last Lecture

- A **context-free grammar (CFG)** describes how words combine into **constituents** (NP, VP, PP) and sentences.
- A **parse tree** shows the structure of a sentence.
- **Ambiguity:** one sentence can have **more than one parse tree** (*I saw the man with a telescope*).
- **Syntactic disambiguation:** choosing the most appropriate tree.
- **Today:** how a parser **finds all the trees efficiently** (**CKY**), and how we **measure** whether a parser's output is correct.

*In Lecture 6 we built every tree by hand. A computer needs an algorithm.*

---

## 2. Dynamic Programming for Parsing

- **Dynamic programming** fills a **table** with the solutions to **small subproblems**. The complete table contains everything needed to solve the whole problem.
- In parsing, a subproblem is: *which constituents can cover this part of the sentence?*
- **Why does this work?** Because the grammar is **context-free**: once we find that *"the flight"* is an NP, it **stays an NP** whatever words come before or after it.
- **Benefit:** subtrees are **looked up** in the table, not re-analyzed. This saves both **time** and **storage**.
- The **CKY algorithm** (Cocke-Kasami-Younger) is the most widely used dynamic-programming approach to parsing.
- **Chart parsing** (Kaplan 1973, Kay 1982) is a related approach. Dynamic-programming parsing methods are often called **chart parsing** methods.

*We already met this idea in Lecture 5: Viterbi fills a table so it never recomputes the same path. CKY does the same for trees. But first, CKY needs the grammar in a special form.*

---

## 3. Chomsky Normal Form (CNF)

- CKY requires the grammar to be in **Chomsky Normal Form first**.
- In CNF, every rule has **one of two forms**:

| Form          | Meaning                          | Example             |
|---------------|----------------------------------|---------------------|
| **A → B C**   | exactly **two non-terminals**    | NP → Det Nominal    |
| **A → w**     | exactly **one terminal** (a word) | Det → the          |

- As a result, **every CNF tree is binary**: each node above the part-of-speech level has **exactly two children**.
- **No loss of expressiveness:** any CFG can be converted into a CNF grammar that accepts **exactly the same set of sentences**.

**Key idea:** CNF does not change **which** sentences are accepted. It only changes the **shape** of the rules, so that every node splits into two.

---

## 4. Converting a CFG to CNF: Three Problems

- Assuming the grammar has no **ε (empty) rules**, **three kinds** of rules break CNF:

| Problem                                   | Example            | Why it breaks CNF                        |
|-------------------------------------------|--------------------|------------------------------------------|
| **1. Terminals mixed with non-terminals** | INF-VP → *to* VP   | A word and a symbol on the right side    |
| **2. Unit productions**                   | S → VP             | Only one non-terminal on the right side  |
| **3. Right side longer than 2**           | S → Aux NP VP      | Three symbols on the right side          |

> **In the lab:** Lab 6 converted a tree to CNF with NLTK:
> ```python
> tree = trees[1].copy(deep=True)
> tree.chomsky_normal_form()
> tree.pretty_print()
> ```

---

## 5. Fix 1: Mixed Terminals and Non-Terminals

- Introduce a new **dummy non-terminal** that covers **only the word**.
- Example: *to* is the **word** before a verb (*I want **to** book a flight*):

```
INF-VP → to VP          (word + non-terminal: not CNF)

becomes

INF-VP → TO VP          (two non-terminals ✔)
TO     → to             (one word ✔)
```

- Now each rule is in CNF: **two non-terminals, or one word**.

---

## 6. Fix 2: Unit Productions

- A **unit production** is a rule with a **single non-terminal** on the right side: **A → B**.
- **Fix:** replace the chain with the rules it **eventually leads to**.
  - Formally: if **A ⇒\* B** through unit productions, and **B → γ** is a non-unit rule, add **A → γ**, then **delete** the unit productions.

Examples from grammar **L₁**:

| Original chain                    | New CNF rule                               |
|-----------------------------------|--------------------------------------------|
| S → VP, VP → Verb, Verb → book    | S → **book** \| include \| prefer          |
| VP → Verb, Verb → book            | VP → **book** \| include \| prefer         |
| S → VP, VP → Verb NP              | S → Verb NP                                |
| NP → Pronoun, Pronoun → I         | NP → I \| she \| me                        |
| Nominal → Noun, Noun → flight     | Nominal → **book** \| flight \| meal \| money |

**Effect:** the grammar becomes **flatter**, and words are **promoted** to higher levels. A word like *book* can now be a **Verb, Noun, Nominal, VP, or S** directly.

---

## 7. Fix 3: Rules Longer Than Two

- Replace the **leftmost pair** of non-terminals with a **new symbol**, and add a rule for that symbol.
  - Formally: **A → B C γ** becomes **A → X1 γ** and **X1 → B C**
- **Repeat** until every rule has exactly two symbols on the right.

Examples from **L₁**:

| Original rule        | CNF rules                     |
|----------------------|-------------------------------|
| S → Aux NP VP        | S → X1 VP, X1 → Aux NP        |
| VP → Verb NP PP      | VP → X2 PP, X2 → Verb NP      |

- **X1** and **X2** are **helper symbols**. They have **no linguistic meaning**. X2 simply means *"a Verb + NP still waiting for its PP"*.
- Choosing the **leftmost pair is arbitrary**; any systematic way of making rules binary works.

---

## 8. Conversion Summary

The full conversion procedure:

1. **Copy** all rules that are already in CNF to the new grammar unchanged.
2. Convert **terminals inside rules** to dummy non-terminals.
3. Convert **unit productions**.
4. Make all rules **binary**, and add them to the new grammar.

**Key idea:** after conversion, every rule is either **A → B C** or **A → w**, and the new grammar accepts the **same sentences** as the original.

> **In the book:** Fig. 18.10, the grammar L₁ and its conversion to CNF (p. 415). The original lexical rules are not shown there: they are already in CNF, so they carry over unchanged.

*Now the grammar is ready. Next: the table that CKY fills.*

---

## 9. The CKY Table and Fenceposts

- In CNF every constituent has **two children**, so the whole tree structure fits in a **two-dimensional table**.
- For a sentence of **n** words, we use the **upper-triangular** part of an **(n + 1) × (n + 1)** matrix.
- Each cell **[i, j]** holds the **set of all non-terminals** that can cover the words from position **i** to position **j**.

### Fenceposts: numbering the gaps

- The positions do **not** number the words. They number the **gaps** between the words.
- These gaps are called **fenceposts**, like the posts between sections of a fence.

```
0  Book  1  the  2  flight  3  through  4  Houston  5
|--------|  [0,1] Book
         |------------------|  [1,3] the flight
                 |----------------------------------|  [2,5] flight through Houston
|---------------------------------------------------|  [0,5] the whole sentence
```

- **Why gaps?** Splitting is clean: [i, j] splits at **k** into **[i, k]** and **[k, j]**. **The split point k is the end of the left part and the start of the right part.** The length of a span is simply **j − i**.
- The cell for the whole sentence is always **[0, n]**.

---

## 10. The Split Point k

- Every constituent in cell [i, j] has two children, so there must be a position **k** where it splits:

$$
i < k < j \quad\Rightarrow\quad \text{left part } [i, k] \;+\; \text{right part } [k, j]
$$

- In the table:
  - The **left part** [i, k] lies to the **left** of [i, j], along **row i**.
  - The **right part** [k, j] lies **below** [i, j], along **column j**.

Example: cell **[1,3]** *"the flight"*, **k = 2**:

```
        NP  [1,3]
       /  \
    Det    Nominal
   [1,2]    [2,3]
    the     flight
```

- [1,2] = **Det** + [2,3] = **Nominal** → rule **NP → Det Nominal** → **NP** goes into [1,3].

**Key idea:** to fill a cell, try **every split point k**, and check whether a rule **A → B C** combines something from the **left** cell with something from the **right** cell.

---

## 11. The Filling Order

- Fill **one column at a time**, left to right (**one column per word**).
- Each column starts at the **superdiagonal**: the **single word**, filled from the **lexicon**.
- Then move **up** the column: each cell is a **longer phrase**, built from **shorter** ones.
- **Why?** When we reach [i, j], the cells to its **left** and **below** are already filled.

Fill order for our sentence (numbers = order, 1 to 15):

```
            Book    the    flight  through  Houston
            j=1     j=2     j=3     j=4      j=5
   i=0     [ 1]    [ 3]    [ 6]    [10]     [15]   ← [0,5] = whole sentence
   i=1             [ 2]    [ 5]    [ 9]     [14]
   i=2                     [ 4]    [ 8]     [13]
   i=3                             [ 7]     [12]
   i=4                                      [11]

   Superdiagonal (single words, from the lexicon): 1, 2, 4, 7, 11
   Each column is filled bottom to top ↑
```

| Column         | Cells, in order                        |
|----------------|----------------------------------------|
| 1 (*Book*)     | [0,1]                                  |
| 2 (*the*)      | [1,2], [0,2]                           |
| 3 (*flight*)   | [2,3], [1,3], [0,3]                    |
| 4 (*through*)  | [3,4], [2,4], [1,4], [0,4]             |
| 5 (*Houston*)  | [4,5], [3,5], [2,5], [1,5], [0,5]      |

- It also mirrors **online processing**: each new column corresponds to **reading one more word**.

---

## 12. The CKY Algorithm

```
function CKY-PARSE(words, grammar) returns table
  for j ← from 1 to LENGTH(words) do
    for all {A | A → words[j] ∈ grammar}
      table[j−1, j] ← table[j−1, j] ∪ A
    for i ← from j−2 down to 0 do
      for k ← i+1 to j−1 do
        for all {A | A → B C ∈ grammar and B ∈ table[i,k] and C ∈ table[k,j]}
          table[i, j] ← table[i, j] ∪ A
```

> **In the book:** Fig. 18.12, the CKY algorithm (p. 416).

How to read it (example: **j = 3**, the word *flight*):

| Line              | Meaning                                             | Example (j = 3)                       |
|-------------------|-----------------------------------------------------|---------------------------------------|
| **Loop j**        | Read the next word, and open its column             | column 3 = *flight*                   |
| **Lexical step**  | Fill the single-word cell [j−1, j] from the lexicon | [2,3] ← Noun, Nominal                 |
| **Loop i**        | Move up the column to longer phrases                | i = 1 → [1,3], then i = 0 → [0,3]     |
| **Loop k**        | Try every way to cut [i, j] into two parts          | [0,3]: k = 1 and k = 2                |
| **Rule check**    | If A → B C matches the two parts, add A             | Verb + NP → S, VP, X2                 |

- **Why i starts at j − 2:** cell [j−1, j] is the single word, already filled by the lexical step. The first cell to build is one step up: a 2-word phrase.
- **Why k goes from i + 1 to j − 1:** k is a cut **inside** [i, j]. k = i or k = j would leave one part **empty**.

---

## 13. Worked Example, Step 1: The Words

- Sentence: ***Book the flight through Houston***
- Cells just above the diagonal hold **one word each**. Fill them from the lexicon and the new CNF lexical rules:

| Cell    | Word        | Categories                     | Rules used                                                         |
|---------|-------------|--------------------------------|--------------------------------------------------------------------|
| [0,1]   | *Book*      | Verb, Noun, Nominal, VP, S     | Verb → **book**, Noun → **book**, Nominal → **book**, VP → **book**, S → **book** |
| [1,2]   | *the*       | Det                            | Det → the                                                          |
| [2,3]   | *flight*    | Noun, Nominal                  | Noun → flight, Nominal → flight                                    |
| [3,4]   | *through*   | Preposition                    | Preposition → through                                              |
| [4,5]   | *Houston*   | Proper-Noun, NP                | Proper-Noun → Houston, NP → Houston                                |

- *Book* gets **five** labels: it is **ambiguous** (Verb or Noun), and removing unit productions **promoted** it to Nominal, VP and S.

---

## 14. Worked Example, Step 2: Longer Spans

| Cell                  | Span                         | Split k | Left + Right        | Rule                                    | Result      |
|-----------------------|------------------------------|---------|---------------------|-----------------------------------------|-------------|
| [0,2]                 | *Book the*                   | 1       | Verb… + Det         | none                                    | ∅           |
| [1,3]                 | *the flight*                 | 2       | Det + Nominal       | NP → Det Nominal                        | **NP**      |
| [0,3]                 | *Book the flight*            | 1       | Verb + NP           | S → Verb NP, VP → Verb NP, X2 → Verb NP | **S, VP, X2** |
| [2,4], [1,4], [0,4]   | *…through*                   | all     | no matching pair    | none                                    | ∅           |
| [3,5]                 | *through Houston*            | 4       | Preposition + NP    | PP → Preposition NP                     | **PP**      |
| [2,5]                 | *flight through Houston*     | 3       | Nominal + PP        | Nominal → Nominal PP                    | **Nominal** |
| [1,5]                 | *the flight through Houston* | 2       | Det + Nominal       | NP → Det Nominal                        | **NP**      |
| [0,5]                 | whole sentence               | 1       | Verb + NP           | S, VP, X2 → Verb NP                     | **S, VP, X2** |
|                       |                              | 3       | VP + PP             | S → VP PP, VP → VP PP                   | **S, VP**   |
|                       |                              | 3       | X2 + PP             | S → X2 PP, VP → X2 PP                   | **S, VP**   |

- **Empty cells (∅) are normal.** They mean that span is not a constituent (*Book the* is not a phrase).
- A cell **collects** the results of **all** its splits together.

### The completed table

|          | *Book* (j=1)                | *the* (j=2) | *flight* (j=3) | *through* (j=4) | *Houston* (j=5) |
|----------|-----------------------------|-------------|----------------|-----------------|-----------------|
| **i=0**  | S, VP, Verb, Nominal, Noun  | ∅           | S, VP, X2      | ∅               | **S**, VP, X2   |
| **i=1**  |                             | Det         | NP             | ∅               | NP              |
| **i=2**  |                             |             | Nominal, Noun  | ∅               | Nominal         |
| **i=3**  |                             |             |                | Preposition     | PP              |
| **i=4**  |                             |             |                |                 | NP, Proper-Noun |

**Key idea:** CKY **recognition** succeeds if and only if **S** appears in cell **[0, n]**.

> **In the book:** Fig. 18.11, the completed parse table for *Book the flight through Houston* (p. 416), and Fig. 18.14, filling the cells of column 5 after reading *Houston* (p. 418).

---

## 15. Interactive Demo: CKY Step by Step

🔗 **[Open the CKY demo](demos/cky_interactive.html)** *(download the file and open it in a browser)*

What to watch:

- **Phase 1:** the table fills column by column, bottom to top. For each cell you see the split **k**, the **left** and **right** parts, every pair tried, and the **rule** that matched.
- Click any **label** in a cell to see where it came from.
- **Phase 2:** the three parse trees are rebuilt from the table by following **back-pointers** (next sections).

---

## 16. From Recognizer to Parser

- The algorithm in Fig. 18.12 is a **recognizer**, not a **parser**.

| Type            | Output                                                     |
|-----------------|------------------------------------------------------------|
| **Recognizer**  | Yes or no: is there an **S** in [0, n]?                    |
| **Parser**      | Also returns the **derivation**: the parse tree itself     |

- Two simple changes turn CKY into a parser:
  1. **Back-pointers:** store with each non-terminal the table entries it was **built from**.
  2. Allow **multiple versions** of the same non-terminal in one cell (S1, S2, S3), each with its own pointers.
- With these changes, the completed table contains **all possible parses** of the sentence.

---

## 17. What a Back-Pointer Stores

- Each entry in a cell is stored as:

```
label · rule used · split point k · left child entry · right child entry
```

Example: the **three S entries** in [0,5]:

| Entry   | Rule          | k   | Left child       | Right child      |
|---------|---------------|-----|------------------|------------------|
| **S1**  | S → Verb NP   | 1   | Verb in [0,1]    | NP in [1,5]      |
| **S2**  | S → VP PP     | 3   | VP in [0,3]      | PP in [3,5]      |
| **S3**  | S → X2 PP     | 3   | X2 in [0,3]      | PP in [3,5]      |

**Key idea:** a label in a cell is not just a name. It **remembers** which two smaller constituents built it.

---

## 18. Reading the Trees out of the Table

- To get a parse: choose an **S** in [0, n], then **recursively follow its pointers** down to its children, until every branch ends in a word.

The three trees for our sentence:

```
Tree 1: [S [Verb Book] [NP [Det the] [Nominal [Nominal flight] [PP [Preposition through] [NP Houston]]]]]
Tree 2: [S [VP [Verb Book] [NP [Det the] [Nominal flight]]] [PP [Preposition through] [NP Houston]]]
Tree 3: [S [X2 [Verb Book] [NP [Det the] [Nominal flight]]] [PP [Preposition through] [NP Houston]]]
```

Tree 1 (*the flight* goes through Houston):

```
            S
  __________|_____
 |                NP
 |     ___________|_______
 |    |                Nominal
 |    |      _____________|_______
 |    |     |                     PP
 |    |     |              _______|_____
Verb Det Nominal     Preposition        NP
 |    |     |             |             |
Book the  flight       through       Houston
```

Tree 2 (*book* it through Houston):

```
                S
       _________|_________________
      VP                          |
  ____|___                        |
 |        NP                      PP
 |     ___|_____           _______|_____
Verb Det     Nominal Preposition        NP
 |    |         |         |             |
Book the      flight   through       Houston
```

- Tree 3 has the same shape as Tree 2, with **X2** in place of VP.
- Trees **share parts**. For example, the PP *through Houston* in [3,5] is **stored once** and used by **all three** trees. This sharing is what makes CKY **efficient**.

---

## 19. CKY Does Not Choose

- Basic CKY **compactly represents all possible parses**, but it does **not choose** a single best parse.
- The **grammar** decides which trees are **possible**. Choosing the **best** one (**syntactic disambiguation**) needs an additional **scoring model**, for example probabilities or a neural network that scores each constituent.
- Those scoring methods use a **modified CKY**. They are outside the scope of this lecture.

**Key idea:** CKY **finds** all trees efficiently. Disambiguation **chooses** one.

*If a parser outputs one tree, how do we know whether it is correct?*

---

## 20. Evaluating Parsers: PARSEVAL

- The standard tool for parsers that output a single tree is the **PARSEVAL** metrics (Black et al., 1991).
- Compare the parser's tree (**hypothesis**) to a hand-labeled tree (**reference**, or **gold standard**), usually taken from a **treebank** such as the Penn Treebank.
- **A constituent in the hypothesis is correct if the reference contains a constituent with:**
  - **the same starting point,**
  - **the same ending point, and**
  - **the same non-terminal label.**

---

## 21. Labeled Precision, Recall, and F1

$$
\text{labeled recall} = \frac{\#\text{ of correct constituents in hypothesis parse}}{\#\text{ of total constituents in reference parse}}
$$

$$
\text{labeled precision} = \frac{\#\text{ of correct constituents in hypothesis parse}}{\#\text{ of total constituents in hypothesis parse}}
$$

$$
F_1 = \frac{2PR}{P + R}
$$

| Metric         | Question it answers                                     |
|----------------|---------------------------------------------------------|
| **Recall**     | How much of the **correct** structure did the parser find? |
| **Precision**  | How much of what the parser **produced** is correct?    |

---

## 22. Worked Example: PARSEVAL

- **Reference:** *Book [the flight through Houston]*
- **Hypothesis** (parser output): *[Book the flight] through Houston*

| Hypothesis constituent          | Also in reference? |
|---------------------------------|--------------------|
| S [0,5]                         | ✔                  |
| VP [0,5]                        | ✔                  |
| VP [0,3] *"Book the flight"*    | ✘                  |
| NP [1,3] *"the flight"*         | ✘                  |
| Nominal [2,3] *"flight"*        | ✔                  |
| PP [3,5] *"through Houston"*    | ✔                  |
| NP [4,5] *"Houston"*            | ✔                  |

- Correct = **5**. Hypothesis total = **7**. Reference total = **7**.
- **Precision** = 5/7 ≈ **0.71** · **Recall** = 5/7 ≈ **0.71** · **F1** ≈ **0.71**

### Cross-brackets

- **Cross-brackets:** how many brackets in the hypothesis **overlap** a reference bracket **without one being inside the other**.
- Example: hypothesis *[Book the flight]* crosses reference *[the flight through Houston]*.

> **In the lab:** these spans are exactly what Lab 6 printed for the two trees (`trees[0]` and `trees[2]`).

---

## Summary

| Question                                | Answer                                                                         |
|-----------------------------------------|--------------------------------------------------------------------------------|
| **Why dynamic programming?**            | CKY stores each constituent once in a table and reuses it                      |
| **What is CNF?**                        | Rules of the form A → B C or A → w; any CFG can be converted                   |
| **How do we convert to CNF?**           | Fix mixed terminals, unit productions, and long rules                          |
| **What is cell [i, j]?**                | All non-terminals covering fenceposts i to j                                   |
| **In what order is the table filled?**  | Column by column, left to right; each column bottom-up, trying every split k   |
| **When is a sentence recognized?**      | When S is in [0, n]                                                            |
| **How do we get the trees?**            | Back-pointers plus multiple entries per label; CKY does not choose the best one |
| **How do we evaluate a parser?**        | PARSEVAL: labeled precision, labeled recall, F1, and cross-brackets            |

---

## Quiz

**Q1.** CKY can be applied directly to any CFG without changing the grammar. *(True / False)*

**Q2.** Which rule is already in Chomsky Normal Form?
- a) S → Aux NP VP
- b) NP → Pronoun
- c) PP → Preposition NP
- d) INF-VP → to VP

**Q3.** For a sentence of 6 words, which cell represents the whole sentence?
- a) [1,6]
- b) [0,6]
- c) [0,5]
- d) [6,6]

**Q4.** When cell [i, j] is split at position k, the two parts are:
- a) [i,k] and [k+1,j]
- b) [i,k] and [k,j]
- c) [i,j] and [k,j]
- d) [0,k] and [k,n]

**Q5.** The basic CKY algorithm returns the single best parse tree. *(True / False)*

**Q6.** A parser's tree has 8 constituents, and 6 of them are correct. The reference tree has 10 constituents. What are the labeled precision and recall?

<details>
<summary><b>Answer key</b></summary>

| Q | Answer                  | Why                                                                                          |
|---|-------------------------|----------------------------------------------------------------------------------------------|
| 1 | **False**               | The grammar must first be converted to CNF.                                                  |
| 2 | **c**                   | Two non-terminals on the right. (a) has three symbols, (b) is a unit production, (d) mixes a word with a non-terminal. |
| 3 | **b**                   | With fenceposts 0 to n, the whole sentence is [0, n] = [0, 6].                               |
| 4 | **b**                   | The split point k is shared: it ends the left part and starts the right part.                |
| 5 | **False**               | It represents all parses, but does not choose one. Choosing needs a scoring model.           |
| 6 | **P = 0.75, R = 0.60**  | P = 6/8, R = 6/10, F1 = 2(0.75)(0.60)/(1.35) ≈ 0.67                                          |

</details>

---

## Wrap-up

- **Dynamic programming:** CKY stores each constituent **once** in a table and **reuses** it.
- **CNF:** CKY needs rules of the form **A → B C** or **A → w**; any CFG can be converted.
- **CKY table:** cell **[i, j]** holds all non-terminals covering fenceposts **i** to **j**; fill **column by column**, each column **bottom-up**, trying every split **k**.
- **Recognition:** the sentence is grammatical if **S is in [0, n]**.
- **Parsing:** **back-pointers** let us read **all** parse trees from the table; CKY does **not** choose the best one.
- **Evaluation:** **PARSEVAL** compares constituents with a gold-standard tree: **labeled precision**, **labeled recall**, **F1**, and **cross-brackets**.
- **Next lecture:** **Text Classification**.

---

## References

- Jurafsky & Martin, [*Speech and Language Processing*](https://web.stanford.edu/~jurafsky/slp3/), Chapter 18: Context-Free Grammars and Constituency Parsing, Sections 18.6 and 18.8 (pp. 413–419, 421–422)
