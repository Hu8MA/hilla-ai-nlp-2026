# Lecture 8: Text Classification with Naive Bayes

**University of Hilla** · Dept. AI / NLP · 2026/27
**Assistant lecturer:** Hussein Mahdi Al-Rubaie
**Duration:** 90 minutes (theory) · **Date:** TBD

---

## Questions for today

By the end of this lecture, you will be able to answer:

1. What is **classification**, and what is **text classification**?
2. Which NLP tasks are **classification** tasks, at the document level and below it?
3. What is **supervised machine learning**, and who gives the **labels**?
4. What is the **bag-of-words** representation, and why do we use it?
5. What are the **prior**, the **likelihood** and the **posterior**?
6. What are the **two assumptions** of Naive Bayes, and why is it called **"naive"**?
7. How do we **train** a Naive Bayes classifier, and what is **add-one smoothing**?
8. How do we **classify** a new document, step by step?

---

## 1. Where We Stopped Last Lecture

- **CKY** finds all parse trees of a sentence efficiently, using a table.
- **PARSEVAL** evaluates a parser with **precision**, **recall** and **F1**.
- **Today:** a new kind of problem. Instead of finding the **structure** of a sentence, we give a whole text **one label**: is this email spam? Which language is this tweet in?

*Parsing asks "how are the words organized?". Classification asks "what kind of text is this?".*

---

## 2. What is Classification?

- **Classification** = taking **one input**, extracting some useful **properties** from it, and assigning it to **one class** from a fixed set of classes.
- We classify things all the time: recognizing a letter, a word or a face, sorting mail, grading homework.
- In NLP, the classes are usually easy to define (spam or not-spam, English or Arabic, …).

```
input text  →  extract properties (features)  →  choose one class
```

**Key idea:** the input can be any text; the output is always **one class** from a fixed list.

---

## 3. Text Classification

- **Text classification** (also called **text categorization**) = assigning a label or category to a **whole text** or document.

| Task                                    | Classes                          | Input                                 |
|-----------------------------------------|----------------------------------|---------------------------------------|
| **Spam detection**                      | spam / not-spam                  | An email                              |
| **Sentiment analysis**                  | positive / negative              | A review of a movie, book or product  |
| **Language identification (language ID)** | English, Arabic, French, …     | A tweet or a web page                 |
| **Authorship attribution**              | Author A, Author B, …            | A text of unknown author              |
| **Topic (subject) labeling**            | sports, politics, medicine, …    | A news article or research paper      |

- Topic labeling is the **oldest** task: Naive Bayes was invented for it in **1961** (Maron).
- *Sentiment analysis as a full topic comes in Lecture 10. Today it is only one example among others.*

**Key idea:** all these tasks use the **same method**. Only the **classes** and the **clues** change.

---

## 4. Classification is Everywhere in NLP

- Classification also works **below the document level**:

| Task                       | What we classify           | Classes                                          |
|----------------------------|----------------------------|--------------------------------------------------|
| **Period disambiguation**  | Each period "."            | end of sentence / part of a word (like *Prof.*)  |
| **Word tokenization**      | Each character             | word boundary / not a boundary                   |
| **Part-of-speech tagging** | Each word in a sentence    | noun, verb, adjective, … (Lecture 5)             |
| **Language modeling**      | The context so far         | Each possible next word is a class               |

**Key idea:** even predicting the **next word**, the basis of large language models, can be seen as classification.

---

## 5. Each Task Has Its Own Clues (Features)

- A **feature** (property) = any piece of information we take from the input to help choose the class.

| Task                   | Example clues                                                                 |
|------------------------|-------------------------------------------------------------------------------|
| **Spam detection**     | Phrases like *"WITHOUT ANY COST"*, *"Dear Winner"*; subject line in all capital letters |
| **Sentiment analysis** | Words like *great, awesome* vs. *awful, pathetic*                             |
| **Language ID**        | Short letter sequences (**character n-grams**) like *zw*, *nya*, *thei*       |
| **Topic labeling**     | Domain words like *goal, election, patient*                                   |

**Key idea:** the most common features are the **words** of the text, but **any property** of the input can be a feature.

---

## 6. Three Ways to Build a Classifier

| Method                               | How it works                                                              | Weakness                                                   |
|--------------------------------------|---------------------------------------------------------------------------|------------------------------------------------------------|
| **Hand-written rules**               | A person writes rules: *if "love" appears and is not after "don't" → positive* | **Fragile:** breaks when the data changes; good rules are hard to write |
| **Prompting a large language model** | Ask an LLM to give the label                                              | May **hallucinate**, and cannot always explain its choice  |
| **Supervised machine learning**      | The computer **learns from examples** that already have labels            | Needs **labeled data**                                     |

**Key idea:** supervised machine learning is the **most common** way. **Naive Bayes** is one supervised method.

---

## 7. Supervised Machine Learning

- We are given a **labeled training set**: many texts, each one with its **correct class**.

$$
\{(d_1, c_1),\ (d_2, c_2),\ \ldots,\ (d_N, c_N)\}
$$

- Read it as: document 1 with its class, document 2 with its class, …, for **N** documents.
- The correct class is called the **supervision signal**. **Who gives it?** People. For example:
  - **annotators** read each text and write its label;
  - users click **"Report spam"**, which labels the email as spam;
  - **star ratings** on reviews (4–5 stars = positive).
- **Goal:** learn from these examples, then give the correct class to a **new** text that has **no label**.

**Key idea:** "supervised" means the training data comes **with the correct answers**.

---

## 8. Notation

- The two parts of the book use **different letters** for the same things:

| Meaning                      | Chapter 4 writes       | Appendix B writes | Example (spam)              |
|------------------------------|------------------------|-------------------|-----------------------------|
| One input (**observation**)  | x                      | **d** (document)  | One email                   |
| One class                    | y                      | **c** (class)     | spam                        |
| The set of classes           | Y = {y₁, …, y_M}       | **C**             | {spam, not-spam}            |
| The predicted class          | ŷ (y-hat)              | **ĉ** (c-hat)     | The class the model chooses |

- **The letters change, the meaning does not.** In this lecture we use **d** and **c**.
- The **hat** ( ^ ) always means *"our estimate"* or *"our prediction"*.
- One **d** can be a sentence, an email, a review or a whole article. Whatever its length, it gets **one** class.
- **Binary** classification = 2 classes (spam / not-spam). **Multi-class** = more than 2 (many languages).

---

## 9. Two Phases and Probabilistic Classifiers

| Phase         | Input                     | What happens                                                       |
|---------------|---------------------------|--------------------------------------------------------------------|
| **Training**  | Labeled documents         | The classifier **learns its numbers** from the examples            |
| **Test**      | A new document, no label  | The classifier computes a **score for each class** and returns the best one |

- A **probabilistic classifier** gives the answer **and** the probability of each class (e.g. spam 0.9, not-spam 0.1).
- These probabilities are useful when the classifier is **one part of a bigger system**.

---

## 10. Two Families of Classifiers

| Family              | Question it asks                                         | Example                          |
|---------------------|----------------------------------------------------------|----------------------------------|
| **Generative**      | *"Which class most likely **produced** this input?"*     | **Naive Bayes** (this lecture)   |
| **Discriminative**  | *"Which features best **separate** the classes?"*        | Logistic regression (Chapter 4)  |

- Discriminative classifiers are often **more accurate**, but generative classifiers like Naive Bayes are **simple, fast** and still useful.

**Key idea:** Naive Bayes imagines **how a text of each class is written**, then picks the class that best explains the text.

*Before any math: how does Naive Bayes see a document?*

---

## 11. Bag of Words

- Naive Bayes represents a document as a **bag of words**: cut the text into words and throw them into a bag.
- We **lose** the word **order** (the position of each word).
- We **keep** which words appear and **how many times** (their frequency).

```
"win money now, win today"  →  { win: 2, money: 1, now: 1, today: 1 }
```

- The same representation works for any document: an email, a review, a news article.

> **In the book:** Fig. B.1, a movie review turned into a bag of words (p. 3).

### Why throw away the order?

| Keeping the order                                   | Bag of words                                         |
|-----------------------------------------------------|------------------------------------------------------|
| *"win money now"* is one unique sentence            | {win, money, now}: three words seen many times       |
| We must have seen this **exact sentence** before    | We only need to have seen **each word** before       |
| Counts are almost always **0**                      | Counts are useful: *win* appears in 200 spam emails  |

- **The price:** *"not good"* and *"good, not bad"* look almost the same. For most classification tasks, **which words appear** matters more than their order.

**Key idea:** whole sentences are **too rare** to learn from; single words **repeat** often enough to count.

---

## 12. The Goal of Naive Bayes

- Naive Bayes is a **probabilistic** classifier: it computes a probability for **each class**, then picks the class with the **highest** one.

$$
\hat{c} = \operatorname*{argmax}_{c \in C} P(c \mid d)
$$

| Symbol                    | How to read it                                                         |
|---------------------------|------------------------------------------------------------------------|
| **P(c \| d)**             | The probability of class c **given** document d (after reading the text) |
| **argmax over c ∈ C**     | *"Try every class c in C and return the one that gives the biggest value"* |
| **ĉ**                     | The class we predict                                                   |

- **Problem:** we cannot count P(c | d) directly. **Bayes' rule** turns it into things we **can** count.

---

## 13. Prior, Likelihood and Posterior

| Name           | Symbol         | Question it answers                                  | Example (spam)                                          |
|----------------|----------------|------------------------------------------------------|---------------------------------------------------------|
| **Prior**      | P(c)           | **Before** reading the text, how common is this class? | 30 of 100 training emails are spam → P(spam) = 0.3    |
| **Likelihood** | P(d \| c)      | **If** the class were c, how likely are these words? | If an email is spam, how likely is the word *winner*?   |
| **Posterior**  | P(c \| d)      | **After** reading the text, how likely is class c?   | The final answer we want                                |

### An analogy: a doctor

| Term           | Question                                                       |
|----------------|----------------------------------------------------------------|
| **Prior**      | How common is the flu these days?                              |
| **Likelihood** | If a patient has the flu, how likely are fever and cough?     |
| **Posterior**  | For **this** patient with fever and cough, how likely is the flu? |

**Key idea:** posterior ∝ prior × likelihood (**∝** means *"is proportional to"*).

---

## 14. How We Reach the Final Form

*No derivation, only the four steps:*

1. **Bayes' rule** rewrites P(c | d) as P(d | c) × P(c) ÷ P(d).
2. **Drop P(d).** It is the **same for every class**, because it is the same document. Dividing all classes by the same number does not change which one is biggest.
3. **Represent d by its features** (its words) w₁, w₂, …, wₙ.
4. **Make two simplifying assumptions** (next section), so the likelihood of the whole document becomes a **product** of the likelihoods of **single words**.

- Without these assumptions, we would need the probability of **every possible combination of words**, which needs impossibly large training sets.

**Key idea:** we never compute P(d). We only compare **prior × likelihood** across the classes.

---

## 15. The Two Simplifying Assumptions

| Assumption                                              | What it says                                                     | Example                                                  |
|---------------------------------------------------------|------------------------------------------------------------------|----------------------------------------------------------|
| **1. Bag of words**                                     | Word **position** does not matter                                | *free* has the same effect anywhere in the email         |
| **2. Naive Bayes assumption** (conditional independence) | Once we know the class, each word is treated as **independent** of the other words | P(free, winner \| spam) = P(free \| spam) × P(winner \| spam) |

- **"Conditional"** means: independent ***given the class***. Inside the spam class, each word is a separate draw from the same bag.
- **Why "naive"?** Because it is **not really true**: *not* and *good*, or *New* and *York*, clearly depend on each other. The assumption keeps the math **simple**, and the classifier still works **well**.

---

## 16. The Final Naive Bayes Equation

$$
c_{NB} = \operatorname*{argmax}_{c \in C} \; P(c) \prod_{i \in \text{positions}} P(w_i \mid c)
$$

| Part               | Meaning                                               |
|--------------------|-------------------------------------------------------|
| **P(c)**           | The **prior** of the class                            |
| **∏** (capital pi) | **Multiply** all the terms together                   |
| **i ∈ positions**  | Go through **every word position** in the test document |
| **P(wᵢ \| c)**     | The probability of the i-th word in class c           |

- In words: for each class, **multiply its prior by the probability of every word in the text**, then choose the class with the **biggest** result.

---

## 17. Working in Log Space

$$
c_{NB} = \operatorname*{argmax}_{c \in C} \; \log P(c) + \sum_{i \in \text{positions}} \log P(w_i \mid c)
$$

- **Why logs?** A real document has hundreds of words. Multiplying hundreds of small probabilities gives a number so tiny that the computer rounds it to **0** (**underflow**). Adding logs is **safe** and **faster**.
- **log(a × b) = log a + log b**, so the product becomes a **sum**.
- The class with the biggest product also has the biggest log-sum. **The winner does not change.**
- In practice, the computer takes the log of **each** probability **first**, then **adds**. It never multiplies.
- In this book, **log** means the natural log (**ln**).

### Naive Bayes is a linear classifier

- The score is a **sum**: every word adds its own fixed amount, log P(w | c), plus a starting value, log P(c).
- Classifiers whose score is a sum of the inputs like this are called **linear classifiers**. Logistic regression (Chapter 4) has the same shape.

---

## 18. Naive Bayes as a Generative Model

- Naive Bayes tells a **"story"** of how a document is written:
  1. Pick a **class** using P(c), for example *spam*.
  2. Pick **each word** from that class's bag using P(w | c).

### Connection to n-gram language models (Lecture 4)

| Model                      | Predicts each word using…                       |
|----------------------------|-------------------------------------------------|
| **Unigram** language model | P(w): no context                                |
| **Bigram** language model  | P(w \| previous word)                           |
| **Naive Bayes**            | **P(w \| class)**: the class is the only context |

**Key idea:** Naive Bayes is **one unigram language model per class**. To classify, we ask which class model (times its prior) most likely **produced** the text.

---

## 19. Two Classes or Many Classes

- Naive Bayes works the **same way** for **any number of classes**: compute the score for every class and pick the biggest.

| Task                 | Number of classes | Scores to compute               |
|----------------------|-------------------|---------------------------------|
| **Spam detection**   | 2                 | score(spam), score(not-spam)    |
| **Topic labeling**   | e.g. 5            | one score per topic             |
| **Language ID**      | e.g. 50           | one score per language          |

**Key idea:** Naive Bayes is **already a multi-class** classifier. No change to the method is needed.

*We have the equation. Where do the numbers P(c) and P(w | c) come from?*

---

## 20. Training = Counting

- To use the equation, we need two kinds of numbers: **P(c)** and **P(w | c)**.
- We learn both from the labeled training set, simply by **counting**.
- This is called the **maximum likelihood estimate**: use the frequencies we see in the data.

**Key idea:** training Naive Bayes needs **no iterations** and **no gradient descent**. It is **just counting**.

---

## 21. Learning the Prior P(c)

$$
\hat{P}(c) = \frac{N_c}{N_{doc}}
$$

| Symbol      | Meaning                                         |
|-------------|-------------------------------------------------|
| **N_c**     | Number of training **documents** in class c     |
| **N_doc**   | Total number of training **documents**          |

- Example: 100 training emails, 30 spam and 70 not-spam → **P(spam) = 0.3**, **P(not-spam) = 0.7**.
- We count **documents** here, **not words**.

---

## 22. Learning the Likelihood P(w | c)

- Join all the training documents of class c into **one big document** (the book calls it ***bigdoc***).
- Count how often word w appears in it, and divide by the **total number of words** in it.

$$
\hat{P}(w_i \mid c) = \frac{count(w_i, c)}{\sum_{w \in V} count(w, c)}
$$

| Part                             | Meaning                                                                         |
|----------------------------------|---------------------------------------------------------------------------------|
| **count(wᵢ, c)**                 | How many times word wᵢ appears in class c                                       |
| **Σ over w ∈ V of count(w, c)**  | Add up the counts of **all** words in class c = the **total number of words in class c** |
| **V**                            | The **vocabulary**: all **different** words in the training set (**all classes together**) |

**Key idea:** the bottom of the fraction is just *"how many words does class c have in total"*.

---

## 23. Two Different Ways to Count Words

*This is the most common point of confusion, so we separate the two counts clearly.*

| Count                                      | What we count                                    | Repeats?                  | Used for                |
|--------------------------------------------|--------------------------------------------------|---------------------------|-------------------------|
| **Total words in class c** (**tokens**)    | **Every** word in all the documents of class c   | Yes: *win* twice = **2**  | Bottom of P(w \| c)     |
| **Vocabulary size \|V\|** (**types**)      | Each **different** word **once**, across all classes | No: *win* twice = **1** | Smoothing (next section) |

Example: two spam emails, *"win money now"* + *"win a free prize"*

- **Tokens** = 3 + 4 = **7** (*win* is counted twice)
- **Types** = **6** different words (*win* is counted once)

---

## 24. Zero Probabilities and Add-One Smoothing

- **The problem:** if a word never appears in class c, then P(word | c) = **0**. Naive Bayes **multiplies** all the word probabilities, so **one zero** makes the **whole product 0**, and class c can **never win**, whatever the other words say.
- **The fix: add-one (Laplace) smoothing**

$$
\hat{P}(w_i \mid c) = \frac{count(w_i, c) + 1}{\left(\sum_{w \in V} count(w, c)\right) + |V|}
$$

| Part of the fraction | What we do                       | Why                                                                     |
|----------------------|----------------------------------|-------------------------------------------------------------------------|
| **Top**              | count **+ 1**                    | No word has a zero count any more                                       |
| **Bottom**           | total words in class c **+ \|V\|** | We added 1 for **each** of the \|V\| words, so the probabilities still **add up to 1** |

- **Example:** class c has 9 words, |V| = 20, and *fantastic* never appears in c → without smoothing 0/9 = **0**; with smoothing (0+1)/(9+20) = **1/29**.
- **V** = the vocabulary of **all classes together**. (The same smoothing we used for n-gram language models in Lecture 4.)

**Key idea:** smoothing gives every known word a **small probability**, so **one missing word** cannot cancel all the other evidence.

---

## 25. Unknown Words and Stop Words

| Word type          | Definition                                                     | What Naive Bayes does                                            |
|--------------------|----------------------------------------------------------------|------------------------------------------------------------------|
| **Unknown word**   | Appears in the test document but in **no** training document   | **Remove it** from the test document; it gets no probability     |
| **Stop words**     | Very frequent words like *the*, *a*                            | Can be removed, but usually this **does not help**, so most systems keep all words |

Do not confuse the two cases:

- a word seen in training, but only in **one** class → **keep it**, smoothing handles it;
- a word **never** seen in training → **delete it**.

---

## 26. The Naive Bayes Algorithm

```
function TRAIN-NAIVE-BAYES(D, C) returns V, log P(c), log P(w|c)
  for each class c ∈ C                         # Calculate P(c) terms
    Ndoc ← number of documents in D
    Nc   ← number of documents from D in class c
    logprior[c] ← log(Nc / Ndoc)
    V ← vocabulary of D
    bigdoc[c] ← append(d) for d ∈ D with class c
    for each word w in V                       # Calculate P(w|c) terms
      count(w, c) ← # of occurrences of w in bigdoc[c]
      loglikelihood[w, c] ← log( (count(w, c) + 1) / Σ_{w' in V} (count(w', c) + 1) )
  return logprior, loglikelihood, V

function TEST-NAIVE-BAYES(testdoc, logprior, loglikelihood, C, V) returns best c
  for each class c ∈ C
    sum[c] ← logprior[c]
    for each position i in testdoc
      word ← testdoc[i]
      if word ∈ V
        sum[c] ← sum[c] + loglikelihood[word, c]
  return argmax_c sum[c]
```

> **In the book:** Fig. B.2, the Naive Bayes algorithm with add-one smoothing (p. 7).

How to read it:

| Step                                    | Meaning                                                      |
|-----------------------------------------|--------------------------------------------------------------|
| **Training: for each class c**          | Compute **log P(c)** = log(N_c / N_doc)                      |
| **Training: build V**                   | Collect all **different** words in the training set          |
| **Training: build bigdoc[c]**           | **Join** all training documents of class c                   |
| **Training: for each word w in V**      | Compute **log P(w \| c)** with add-one smoothing             |
| **Test: for each class c**              | Start the score with **log P(c)**                            |
| **Test: for each word in the test doc** | If the word is in V, **add** log P(word \| c); otherwise **skip** it |
| **Test: decide**                        | Return the class with the **highest score**                  |

- To use **add-α** smoothing instead, replace the **+1** with **+α**.

*Now we run all of this by hand on a tiny example.*

---

## 27. Worked Example: The Data

- The book's example has two classes, written **+** and **−**, and five tiny training documents (short movie reviews).
- The steps are **exactly the same** for spam / not-spam, topics, languages, or any other classes.

| Set          | Class (given by people) | Document                                | Number of words |
|--------------|-------------------------|-----------------------------------------|-----------------|
| Training     | −                       | *just plain boring*                     | 3               |
| Training     | −                       | *entirely predictable and lacks energy* | 5               |
| Training     | −                       | *no surprises and very few laughs*      | 6               |
| Training     | +                       | *very powerful*                         | 2               |
| Training     | +                       | *the most fun film of the summer*       | 7               |
| **Test**     | **?**                   | ***predictable with no fun***           |                 |

- The training classes were given by **people**. The test class **(?)** is what the model must find. We use **add-one smoothing**.

> **In the book:** §B.3, the worked example (pp. 6–7).

---

## 28. Step 1: Count the Totals

| Count                                                   | How                   | Result  |
|---------------------------------------------------------|-----------------------|---------|
| **Total words in class −** (tokens)                     | 3 + 5 + 6             | **14**  |
| **Total words in class +** (tokens)                     | 2 + 7                 | **9**   |
| **Vocabulary size \|V\|** (different words, all classes) | count each word once | **20**  |

- The 20 different words: *just, plain, boring, entirely, predictable, and, lacks, energy, no, surprises, very, few, laughs, powerful, the, most, fun, film, of, summer*.
- *and* appears **twice** in class −, but in V it is counted **once**. *very* and *the* are also counted once.

---

## 29. Step 2: The Priors and the Test Words

### The priors (count documents)

$$
P(-) = \frac{3}{5} \qquad P(+) = \frac{2}{5}
$$

- 3 of the 5 training documents are in class −, and 2 are in class +.
- Before reading anything, the model already leans slightly toward class −.

### The test words (keep only known words)

| Word            | Seen in training?          | What we do   |
|-----------------|----------------------------|--------------|
| *predictable*   | Yes                        | Keep         |
| ***with***      | **No**, in no training document | **Remove** |
| *no*            | Yes                        | Keep         |
| *fun*           | Yes                        | Keep         |

- Words left: **predictable, no, fun** (3 words).

---

## 30. Step 3: The Likelihoods (with Add-One)

- Bottom of the fraction for class **−**: 14 + 20 = **34**
- Bottom of the fraction for class **+**: 9 + 20 = **29**

| Word           | Count in − | P(w \| −)              | Count in + | P(w \| +)              |
|----------------|------------|------------------------|------------|------------------------|
| *predictable*  | 1          | (1+1)/34 = **2/34**    | 0          | (0+1)/29 = **1/29**    |
| *no*           | 1          | (1+1)/34 = **2/34**    | 0          | (0+1)/29 = **1/29**    |
| *fun*          | 0          | (0+1)/34 = **1/34**    | 1          | (1+1)/29 = **2/29**    |

- Thanks to smoothing, **no probability is zero**, even for words that never appeared in a class.

---

## 31. Step 4: Multiply Prior × Likelihoods

$$
P(-)\,P(S \mid -) = \frac{3}{5} \times \frac{2 \times 2 \times 1}{34^3} = 0.6 \times \frac{4}{39304} \approx 6.1 \times 10^{-5}
$$

$$
P(+)\,P(S \mid +) = \frac{2}{5} \times \frac{1 \times 1 \times 2}{29^3} = 0.4 \times \frac{2}{24389} \approx 3.3 \times 10^{-5}
$$

- **S** = the test sentence after removing *with*.

### Where does the power 3 come from?

- We multiply **3 fractions** (one per test word), and they share the **same bottom number**:

```
2/34 × 2/34 × 1/34   →   tops:    2 × 2 × 1    = 4
                         bottoms: 34 × 34 × 34 = 34³ = 39,304
```

- With 5 test words, it would be 34⁵.
- **Note:** in the PDF, 34³ and 29³ are printed as *"343"* and *"293"*. They mean **34 to the power 3** and **29 to the power 3**.

---

## 32. Step 5: The Decision

### The same calculation in log space (how the computer does it)

| Term                     | Class −              | Class +              |
|--------------------------|----------------------|----------------------|
| log prior                | ln(3/5) = −0.51      | ln(2/5) = −0.92      |
| *predictable*            | ln(2/34) = −2.83     | ln(1/29) = −3.37     |
| *no*                     | ln(2/34) = −2.83     | ln(1/29) = −3.37     |
| *fun*                    | ln(1/34) = −3.53     | ln(2/29) = −2.67     |
| **Sum (score)**          | **−9.70**            | **−10.33**           |

- −9.70 > −10.33, so the test document is assigned to class **−**.
- These are the logs of the products in Step 4: ln(6.1 × 10⁻⁵) ≈ −9.70 and ln(3.3 × 10⁻⁵) ≈ −10.33. **Same winner.**
- **Why?** *predictable* and *no* are more likely in class −, *fun* is more likely in class +, and the prior also favors class − (3/5).

**Key idea:** the model does **not** count *"words of class A"* against *"words of class B"*. Every word has a probability in **each** class, and we combine them with the prior. **One strong word can beat several weak ones.**

---

## Summary

| Question                                   | Answer                                                                          |
|--------------------------------------------|---------------------------------------------------------------------------------|
| **What is text classification?**           | Assigning one class to a whole text (spam, sentiment, language ID, authorship, topic) |
| **Where else is classification in NLP?**   | Periods, tokenization, POS tagging, even next-word prediction                   |
| **What is supervised learning?**           | Learning from documents that people have already labeled                        |
| **What is a bag of words?**                | Keep which words appear and how often; ignore their order                       |
| **What does Naive Bayes compute?**         | For each class: prior × product of word probabilities; pick the biggest         |
| **What are its two assumptions?**          | Position does not matter; words are independent given the class ("naive")       |
| **How is it trained?**                     | By counting: P(c) from documents, P(w \| c) from words, with add-one smoothing  |
| **What about unknown test words?**         | They are removed                                                                |

---

## Quiz

**Q1.** The bag-of-words representation keeps the order of the words. *(True / False)*

**Q2.** In Naive Bayes, P(c) is called the:
- a) likelihood
- b) prior
- c) posterior
- d) evidence

**Q3.** Why can we drop P(d) from the Naive Bayes equation?

**Q4.** A training set has 100 emails: 30 spam and 70 not-spam. What is P(spam)?

**Q5.** The word *win* appears 4 times in the spam class. The spam class has 50 words in total, and |V| = 50. Using add-one smoothing, what is P(win | spam)?

**Q6.** A word in the test document never appeared in any training document. What does Naive Bayes do?
- a) Gives it probability 0
- b) Gives it 1/|V|
- c) Removes it
- d) Assigns the document to the first class

**Q7.** Give one NLP task, below the document level, that is a classification task.

**Q8.** Why is Naive Bayes called "naive"?

<details>
<summary><b>Answer key</b></summary>

| Q | Answer                                 | Why                                                                              |
|---|----------------------------------------|----------------------------------------------------------------------------------|
| 1 | **False**                              | It keeps only which words appear and how many times; order is lost.             |
| 2 | **b**                                  | P(c) is the prior: how common the class is before reading the text.             |
| 3 | **It is the same for every class**     | It is the same document, so dividing by it does not change which class wins.    |
| 4 | **0.3**                                | P(spam) = 30/100. We count documents, not words.                                |
| 5 | **0.05**                               | (4 + 1) / (50 + 50) = 5/100 = 0.05                                               |
| 6 | **c**                                  | Unknown test words are removed and get no probability.                          |
| 7 | **Period disambiguation, word tokenization, or POS tagging** | Each one assigns a class to a small unit (a period, a character, a word). |
| 8 | **The independence assumption**        | It assumes the words are independent given the class, which is not really true. |

</details>

---

## Wrap-up

- **Text classification** assigns **one class** to a whole text; the same idea appears **below the document level** too.
- **Supervised learning** learns from documents that **people have labeled**.
- A **bag of words** keeps which words appear and how often, and ignores their **order**.
- **Naive Bayes** picks the class with the highest **prior × product of word probabilities**; in practice it **adds logs**.
- Its two assumptions: **position does not matter**, and words are **independent given the class**.
- **Training = counting**, with **add-one smoothing** to avoid zeros; **unknown** test words are removed.
- **Next lecture:** **Text Clustering**.

---

## References

- Jurafsky & Martin, [*Speech and Language Processing*](https://web.stanford.edu/~jurafsky/slp3/), Chapter 4: Logistic Regression and Text Classification, introduction and Section 4.1 (pp. 61–63)
- Jurafsky & Martin, [*Speech and Language Processing*](https://web.stanford.edu/~jurafsky/slp3/), Appendix B: Naive Bayes, Text Classification, and Sentiment, introduction and Sections B.1–B.3 (pp. 1–7) · [B.pdf](https://web.stanford.edu/~jurafsky/slp3/B.pdf)
