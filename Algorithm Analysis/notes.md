# 📚 Data Structures & Algorithms — Study Notes

---

## Table of Contents

- [1. What Are Data Structures & Algorithms?](#1-what-are-data-structures--algorithms)
- [2. Analyzing Algorithms](#2-analyzing-algorithms)
- [3. Counting Primitive Operations](#3-counting-primitive-operations)
- [4. Worst-Case vs. Average-Case Analysis](#4-worst-case-vs-average-case-analysis)
- [5. The Seven Key Functions](#5-the-seven-key-functions)
- [6. Big-O Notation & Asymptotic Analysis](#6-big-o-notation--asymptotic-analysis)

---

## 1. What Are Data Structures & Algorithms?

### Data Structure
A **data structure** is a systematic way of organizing and accessing data.

- It defines *how* data is stored in memory and *how* it can be retrieved or modified.
- The choice of data structure directly affects algorithm performance.
- Examples: arrays, linked lists, stacks, queues, hash tables, trees, graphs.

### Algorithm
An **algorithm** is a step-by-step procedure for performing a task in a **finite** amount of time.

- Must terminate (finite steps).
- Must be unambiguous (each step is clearly defined).
- Must produce a correct result for all valid inputs.

> **Key Insight:** A data structure without an algorithm is just storage. An algorithm without a suitable data structure is inefficient. They are studied together because they are deeply interdependent.

---

## 2. Analyzing Algorithms

The goal of algorithm analysis is to characterize an algorithm's efficiency **independently** of any specific hardware or software environment.

### Why Environment-Independent Analysis?

| Factor | Problem |
|---|---|
| Hardware speed | A faster CPU makes every algorithm look faster |
| Programming language | Compiled vs. interpreted changes raw speed |
| Compiler optimizations | Can change constant factors dramatically |
| OS scheduling | Affects wall-clock time unpredictably |

> **Rule:** When comparing algorithms, hold everything else constant — or better, abstract it away entirely using mathematical analysis.

### What We Do Instead

1. Study a **high-level description** of the algorithm (pseudocode), not an implementation.
2. Count **primitive operations** rather than measuring seconds.
3. Express performance as a **function of input size `n`**.
4. Account for **all possible inputs**, not just one test case.

### Input Size (`n`)

`n` is the parameter that captures the "scale" of the problem:

| Problem | What `n` represents |
|---|---|
| Sorting a list | Number of elements in the list |
| Finding a path in a graph | Number of vertices or edges |
| Multiplying two matrices | Dimensions of the matrices |
| Searching a string | Length of the string |

---

## 3. Counting Primitive Operations

Rather than measuring time in seconds, we count **primitive operations** — basic steps that take constant time on a RAM (Random Access Machine) model.

### What Counts as a Primitive Operation?

| Operation | Example |
|---|---|
| Assigning a value | `x = 5` |
| Arithmetic | `a + b`, `a * b` |
| Comparison | `a < b`, `a == b` |
| Array indexing | `arr[i]` |
| Following a pointer/reference | `node.next` |
| Returning from a function | `return x` |

> **Key assumption:** Each primitive operation takes the same constant amount of time, regardless of the specific values involved.

### Why This Works

On a RAM model:
- Memory is infinite and access is uniform (no cache effects).
- Each primitive op costs exactly 1 unit of time.

This lets us count operations algebraically and compare algorithms by their **operation counts as a function of `n`**.

### Example: Finding the Max in an Array

```python
def find_max(arr):
    max_val = arr[0]          # 1 op (assignment)
    for i in range(1, n):     # loop runs (n-1) times
        if arr[i] > max_val:  # 1 comparison per iteration
            max_val = arr[i]  # 1 assignment (worst case, every iteration)
    return max_val             # 1 op
```

**Worst-case operation count:**  
`1 + (n-1)*2 + 1 = 2n` → grows **linearly** with `n`

---

## 4. Worst-Case vs. Average-Case Analysis

When we say an algorithm runs in time `T(n)`, we must specify: time *for which input?*

### Average-Case Analysis

- Compute expected running time over **all possible inputs of size `n`**, weighted by probability.
- Requires defining a **probability distribution** over inputs.
- **Problem:** The real distribution is often unknown or highly context-dependent.
- Used occasionally (e.g., Quicksort average case), but difficult to apply generally.

### Worst-Case Analysis ✅ (Preferred)

- Find the input of size `n` that causes the **maximum** number of operations.
- Provides an **upper bound guarantee** — the algorithm will *never* exceed this time.
- Does not require probability assumptions.
- Often corresponds to a recognizable, simple input (e.g., already-sorted array for naive sort).

> **Guiding Principle:** Designing for the worst case produces algorithms that are robust for *all* cases. If an algorithm is efficient in the worst case, it's efficient everywhere.

### Comparison Table

| Criterion | Average Case | Worst Case |
|---|---|---|
| Difficulty | Hard (requires probability model) | Easy (just find the bad input) |
| Practicality | Depends on knowing input distribution | Always applicable |
| Guarantee | Expected, not guaranteed | Guaranteed upper bound |
| Preferred for | Randomized algorithms | Deterministic algorithms |

---

## 5. The Seven Key Functions

These are the mathematical functions that appear most frequently when characterizing algorithm running times. From slowest-growing to fastest:

### 1. Constant — `f(n) = c`

- Output never changes regardless of input size.
- The algorithm does the *same amount of work* no matter how big `n` is.
- **Examples:** Array index access `arr[i]`, hash table lookup (average), stack push/pop.
- **Big-O:** `O(1)`

```
n = 1      → c ops
n = 1,000  → c ops
n = 10^9   → c ops
```

> **Key distinction:** O(1) means *growth is zero*, not that the algorithm is fast. An O(1) algorithm doing 10 million constant operations is still O(1).

---

### 2. Logarithmic — `f(n) = log n`

- Grows extremely slowly. Doubling `n` adds only **1 more operation**.
- Arises when each step **halves** the remaining problem.
- **Examples:** Binary search, balanced BST operations, finding height of a complete binary tree.
- **Big-O:** `O(log n)`
- **Base:** In CS, `log` typically means `log₂`, but bases only differ by a constant factor so Big-O ignores them.

```
n = 2      → 1 op
n = 4      → 2 ops
n = 1,024  → 10 ops
n = 10^9   → ~30 ops
```

---

### 3. Linear — `f(n) = n`

- Grows proportionally with input size. Doubling `n` doubles the work.
- Arises when you must examine **every element** at least once.
- **Examples:** Linear search, traversing a linked list, reading all elements of an array.
- **Big-O:** `O(n)`

```
n = 1,000   → 1,000 ops
n = 10,000  → 10,000 ops
```

---

### 4. N-Log-N — `f(n) = n log n`

- Slightly worse than linear but far better than quadratic.
- Arises in **divide-and-conquer** algorithms that split the problem and then combine results.
- **Examples:** Merge Sort, Heap Sort, Fast Fourier Transform.
- **Big-O:** `O(n log n)`
- **Significance:** This is the **lower bound** for comparison-based sorting — no comparison sort can do better than `O(n log n)` in the worst case.

```
n = 1,000   → ~10,000 ops
n = 10,000  → ~130,000 ops
```

---

### 5. Quadratic — `f(n) = n²`

- Grows as the *square* of input size. Doubling `n` **quadruples** the work.
- Arises when there are **nested loops**, each of size `n`.
- **Examples:** Bubble Sort, Insertion Sort, Selection Sort, checking all pairs in a set.
- **Big-O:** `O(n²)`

```
n = 1,000   → 1,000,000 ops
n = 10,000  → 100,000,000 ops
```

> **Practical limit:** Quadratic algorithms typically become unusably slow around `n = 10,000–100,000` on modern hardware.

---

### 6. Cubic — `f(n) = n³`

- Grows as the *cube* of input size. Arises in **triple nested loops**.
- **Examples:** Naive matrix multiplication, some dynamic programming solutions.
- **Big-O:** `O(n³)`

```
n = 100    → 1,000,000 ops
n = 1,000  → 1,000,000,000 ops
```

---

### 7. Exponential — `f(n) = 2ⁿ`

- Grows astronomically fast. Adding 1 to `n` **doubles** the work.
- Arises in algorithms that try **all possible subsets** or combinations.
- **Examples:** Brute-force subset enumeration, naive Traveling Salesman, some recursive solutions without memoization.
- **Big-O:** `O(2ⁿ)`

```
n = 10  → 1,024 ops
n = 30  → 1,073,741,824 ops
n = 60  → ~10^18 ops (infeasible)
```

> **For graduate algorithms:** You will study how to convert exponential problems into polynomial ones using dynamic programming, approximation, or randomization. Recognizing when a problem is inherently exponential (NP-hard) is a core skill.

### Growth Rate Summary

| Function | Big-O | Growth rate | Example algorithm |
|---|---|---|---|
| `1` | O(1) | Constant | Hash table lookup |
| `log n` | O(log n) | Logarithmic | Binary search |
| `n` | O(n) | Linear | Linear scan |
| `n log n` | O(n log n) | Linearithmic | Merge sort |
| `n²` | O(n²) | Quadratic | Insertion sort |
| `n³` | O(n³) | Cubic | Naive matrix multiply |
| `2ⁿ` | O(2ⁿ) | Exponential | Brute-force subset search |

---

## 6. Big-O Notation & Asymptotic Analysis

### Formal Definition

`f(n) = O(g(n))` means there exist constants `c > 0` and `n₀ ≥ 1` such that:

```
f(n) ≤ c · g(n)   for all n ≥ n₀
```

In plain English: after a certain input size `n₀`, `f(n)` is always bounded above by some constant multiple of `g(n)`.

### Rules & Properties

| Rule | Example |
|---|---|
| Drop lower-order terms | `5n² + 3n + 7 = O(n²)` |
| Drop constant coefficients | `100n = O(n)` |
| Transitivity | If `f = O(g)` and `g = O(h)`, then `f = O(h)` |
| Sum rule | `O(f) + O(g) = O(max(f, g))` |
| Product rule | `O(f) · O(g) = O(f · g)` |

### The Three Asymptotic Notations

| Notation | Meaning | Analogy |
|---|---|---|
| `O(g(n))` | Upper bound — grows **at most** as fast as `g` | `≤` |
| `Ω(g(n))` | Lower bound — grows **at least** as fast as `g` | `≥` |
| `Θ(g(n))` | Tight bound — grows **exactly** as fast as `g` | `=` |

> **For CS 6515:** You will use all three notations. Θ is the most precise — it pins the growth rate from both sides. When people casually say "the algorithm is O(n log n)", they often mean Θ(n log n).

### Common Pitfalls

```
// O(1) — fixed iterations, does NOT depend on n
for i in range(3):
    do_something()

// O(n) — depends on n
for i in range(n):
    do_something()

// O(n²) — nested, both depend on n
for i in range(n):
    for j in range(n):
        do_something()

// Still O(n²) — inner loop is n/2 on average, but constants drop
for i in range(n):
    for j in range(i, n):
        do_something()
```

---

*Notes will be expanded as new topics are covered.*  
*Last updated: 2026*