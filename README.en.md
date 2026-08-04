# ⚡ ALGORITHM INTERVIEW CHEATSHEET

> **From zero → offer.** An all-in-one weapon for coding rounds: Fresher · Intern · Junior · Senior.  
> Every algorithm ships with **diagrams**, **step-by-step walkthroughs**, **code**, **common traps**, and **lines interviewers love to hear**.

**Languages:** [🇻🇳 Tiếng Việt](./README.md) · **🇺🇸 English**

```text
  ╔══════════════════════════════════════════════════════════╗
  ║   🎯 CLARIFY → BRUTE → OPTIMIZE → CODE → TEST → FLEX    ║
  ║   Pattern > Memorization    Complexity before coding    ║
  ╚══════════════════════════════════════════════════════════╝
```

[![Levels](https://img.shields.io/badge/Levels-Fresher%20%7C%20Intern%20%7C%20Junior%20%7C%20Senior-ff2d55?style=for-the-badge)](#-2-level-map)
[![Patterns](https://img.shields.io/badge/Patterns-20%2B-00d2ff?style=for-the-badge)](#-6-pattern-catalog--weapon-map)
[![Diagrams](https://img.shields.io/badge/Diagrams-Mermaid%20%2B%20ASCII-7c3aed?style=for-the-badge)](#-1-big-o--see-it-feel-it)
[![Lang](https://img.shields.io/badge/Code-Python-3776ab?style=for-the-badge)](#)

---

## 📑 Table of Contents

| # | Section | For |
|---|---------|-----|
| 0 | [Warm-up: what interviewers score](#-0-warm-up--what-are-interviewers-scoring) | Everyone |
| 1 | [Big-O — see it, feel it](#-1-big-o--see-it-feel-it) | Everyone |
| 2 | [Level Map](#-2-level-map) | Everyone |
| 3 | [🔥 FRESHER / INTERN — Boss Stage 1](#-3-fresher--intern--boss-stage-1) | Entry |
| 4 | [⚔️ JUNIOR — Boss Stage 2](#-4-junior--boss-stage-2) | Mid |
| 5 | [👑 SENIOR — Final Boss](#-5-senior--final-boss) | Senior |
| 6 | [Pattern Catalog](#-6-pattern-catalog--weapon-map) | Everyone |
| 7 | [Complexity tables](#-7-complexity-tables-deep-cut) | Everyone |
| 8 | [Interview talk script](#-8-interview-talk-script) | Everyone |
| 9 | [Practice plans 14 / 30 / 60 days](#-9-practice-plans--14--30--60-days) | Everyone |
| 10 | [One-page cheat card](#-10-one-page-cheat-card--pin-this) | Everyone |

---

## 🎬 0. Warm-up — What are interviewers scoring?

They **don’t** need perfect code on the first try. They need to see **your brain working**.

```mermaid
flowchart LR
  A["1️⃣ Clarify<br/>constraints + edge"] --> B["2️⃣ Brute force<br/>+ O(?)"]
  B --> C["3️⃣ Optimize<br/>name the pattern"]
  C --> D["4️⃣ Code<br/>clean + narrate"]
  D --> E["5️⃣ Dry-run<br/>example + bugs"]
  E --> F["6️⃣ Trade-offs<br/>scale / memory"]

  style A fill:#1e293b,stroke:#38bdf8,color:#fff
  style B fill:#1e293b,stroke:#a78bfa,color:#fff
  style C fill:#1e293b,stroke:#f472b6,color:#fff
  style D fill:#1e293b,stroke:#34d399,color:#fff
  style E fill:#1e293b,stroke:#fbbf24,color:#fff
  style F fill:#1e293b,stroke:#fb7185,color:#fff
```

| Signal | Fresher | Junior | Senior |
|--------|---------|--------|--------|
| Clarify | Ask I/O | Ask `n`, duplicates | Ask scale, QPS, memory budget |
| Approach | Has brute force | Names pattern fast | Compares 2–3 options + picks |
| Code | Correct easy | Clean medium, few bugs | Hard + API-minded |
| Follow-up | — | Optimize time/space | Distributed / approx / failure modes |

### Quick rubric (out of 5)

```text
5 █████  Production-ready thinking, trade-offs, clean code
4 ████░  Solid medium/hard, self-catches small bugs
3 ███░░  Right direction, needs light hints
2 ██░░░  Brute only, stuck on optimize
1 █░░░░  No clarify, messy code, silence
```

---

## 📈 1. Big-O — See it, feel it

### The cosmic scale

```mermaid
graph LR
  A["O(1)<br/>⚡ Instant"] --> B["O(log n)<br/>🔪 Halve"]
  B --> C["O(n)<br/>🚶 Scan"]
  C --> D["O(n log n)<br/>📊 Sort"]
  D --> E["O(n²)<br/>🐢 Pairs"]
  E --> F["O(n³)<br/>🐌"]
  F --> G["O(2ⁿ)<br/>💥 Explode"]
  G --> H["O(n!)<br/>☠️ Death"]

  style A fill:#059669,color:#fff
  style B fill:#10b981,color:#fff
  style C fill:#34d399,color:#000
  style D fill:#fbbf24,color:#000
  style E fill:#f97316,color:#fff
  style F fill:#ef4444,color:#fff
  style G fill:#dc2626,color:#fff
  style H fill:#7f1d1d,color:#fff
```

### Real feel at `n = 1_000_000`

| Class | ~Ops | Feel |
|-------|------|------|
| `O(1)` | 1 | Instant |
| `O(log n)` | ~20 | Binary search |
| `O(n)` | 10⁶ | Fine |
| `O(n log n)` | ~2×10⁷ | Sort OK |
| `O(n²)` | 10¹² | 💀 Timeout |
| `O(2ⁿ)` | effectively ∞ | Only `n ≤ 20–40` |

### Binary Search — cut the space in half

```text
 n = 16 elements

 ████████████████   mid?
 ████████░░░░░░░░   drop right half
 ████░░░░░░░░░░░░   drop right half
 ██░░░░░░░░░░░░░░
 █ ← found (~4 steps = log₂16)
```

```mermaid
flowchart TD
  S["lo, hi"] --> M["mid = lo + (hi-lo)//2"]
  M --> C{"a[mid] ? target"}
  C -->|"=="| Win["✅ Found"]
  C -->|"<"| R["lo = mid+1"]
  C -->|">"| L["hi = mid-1"]
  R --> Ok{"lo <= hi?"}
  L --> Ok
  Ok -->|yes| M
  Ok -->|no| Fail["❌ Not found"]
```

### Master theorem (read recursion trees)

```text
T(n) = a·T(n/b) + O(n^d)

Compare d with log_b(a):
  d < log_b(a)  →  O(n^{log_b a})
  d = log_b(a)  →  O(n^d · log n)
  d > log_b(a)  →  O(n^d)

Merge sort: a=2,b=2,d=1 → log2(2)=1=d → O(n log n)
```

---

## 🗺️ 2. Level Map

```mermaid
flowchart TB
  subgraph S1["🌱 STAGE 1 — Fresher / Intern"]
    direction TB
    A1["Arrays & Strings"]
    A2["HashMap / Frequency"]
    A3["Two Pointers"]
    A4["Sliding Window"]
    A5["Linked List basics"]
    A6["Binary Search + Sort"]
  end

  subgraph S2["⚔️ STAGE 2 — Junior"]
    direction TB
    B1["Trees / BST"]
    B2["BFS / DFS Graph"]
    B3["Heap / Top-K"]
    B4["Stack / Monotonic"]
    B5["Backtracking"]
    B6["DP Intro"]
  end

  subgraph S3["👑 STAGE 3 — Senior"]
    direction TB
    C1["Advanced DP"]
    C2["Dijkstra / UF / MST"]
    C3["Trie / String algo"]
    C4["Streaming / Approx"]
    C5["Design × Algorithm"]
    C6["Concurrency trade-offs"]
  end

  S1 ==> S2 ==> S3

  style S1 fill:#0f172a,stroke:#34d399,color:#fff
  style S2 fill:#0f172a,stroke:#38bdf8,color:#fff
  style S3 fill:#0f172a,stroke:#f472b6,color:#fff
```

| Level | LeetCode vibe | Time / problem | Bar |
|-------|---------------|----------------|-----|
| Fresher/Intern | Easy | 15–25 min | Correct + state Big-O |
| Junior | Easy→Medium | 25–40 min | Pattern + clean code |
| Senior | Medium→Hard + Design | 40–50 min | Trade-offs, scale, alternatives |

---

## 🌱 3. FRESHER / INTERN — Boss Stage 1

> **Mission:** Be correct, speak clearly, don’t panic on arrays + hashes + pointers.

---

### 3.1 Arrays & Strings — foundations

#### 🔥 Two Sum — the national anthem problem

**Prompt:** Find two indices such that `a[i] + a[j] == target`.

```mermaid
flowchart TD
  A["Scan i = 0..n-1"] --> B["need = target - a[i]"]
  B --> C{"need ∈ map?"}
  C -->|YES| D["return map need, i"]
  C -->|NO| E["map a i = i"]
  E --> A

  style D fill:#059669,color:#fff
```

**Cinematic walkthrough:**

```text
nums = [2, 7, 11, 15]   target = 9

 Step │ num │ need │ map before       │ action
──────┼─────┼──────┼──────────────────┼─────────────────
  0   │  2  │  7   │ {}               │ store 2→0
  1   │  7  │  2   │ {2:0}            │ 🔥 HIT → (0,1)
```

```python
def two_sum(nums, target):
    seen = {}
    for i, x in enumerate(nums):
        if target - x in seen:
            return [seen[target - x], i]
        seen[x] = i
    return []
```

| Approach | Time | Space | When to say it |
|----------|------|-------|----------------|
| Brute nested loops | `O(n²)` | `O(1)` | Always state first |
| Hash map | `O(n)` | `O(n)` | Main answer |
| Sort + 2 pointers | `O(n log n)` | `O(1)*` | If you need values, not original indices |

**💣 Traps:** Duplicates · using the same element twice · index vs value.

---

#### Reverse in-place — two-pointer warmup

```text
  h   e   l   l   o
  ↑               ↑
  L               R
      swap

  o   e   l   l   h
      ↑       ↑
      L       R
      swap

  o   l   l   e   h
          ↑
        meet → STOP
```

```python
def reverse(s):
    a = list(s)
    L, R = 0, len(a) - 1
    while L < R:
        a[L], a[R] = a[R], a[L]
        L += 1; R -= 1
    return "".join(a)
```

---

#### Valid Anagram — frequency count

```text
"listen"  →  e:1 i:1 l:1 n:1 s:1 t:1
"silent"  →  e:1 i:1 l:1 n:1 s:1 t:1  ✅

Trick: size-26 array if lowercase English only.
```

```python
def is_anagram(s, t):
    if len(s) != len(t):
        return False
    cnt = [0] * 26
    for ch in s: cnt[ord(ch) - 97] += 1
    for ch in t: cnt[ord(ch) - 97] -= 1
    return all(c == 0 for c in cnt)
```

---

### 3.2 Two Pointers — #1 weapon on sorted arrays

```mermaid
flowchart TD
  S["L = 0, R = n-1"] --> C{"sum = a L + a R"}
  C -->|"== target"| Win["✅ return"]
  C -->|"< target"| Inc["L += 1  need larger"]
  C -->|"> target"| Dec["R -= 1  need smaller"]
  Inc --> Ok{"L < R"}
  Dec --> Ok
  Ok -->|yes| C
  Ok -->|no| Fail["❌ none"]
```

```text
a = [1, 2, 4, 6, 8, 9]  target = 10

 1  2  4  6  8  9
 ↑              ↑   sum=10 ✅

If target=14:
 1 ... 9 → 10 < 14 → L++
 2 ... 9 → 11 < 14 → L++
 4 ... 9 → 13 < 14 → L++
 6 ... 9 → 15 > 14 → R--
 6 ... 8 → 14 ✅
```

**Family:** Container With Most Water · 3Sum · Remove duplicates · Trapping Rain Water (junior+).

---

### 3.3 Sliding Window — contiguous subarray / substring

#### Max sum of fixed window size `K`

```text
arr = [2, 1, 5, 1, 3, 2]  K=3

 [2 1 5] 1 3 2   = 8
  2[1 5 1]3 2   = 7   ← -2 +1
  2 1[5 1 3]2   = 9   ← max
  2 1 5[1 3 2]  = 6
```

```python
def max_sum_k(arr, k):
    window = sum(arr[:k])
    best = window
    for i in range(k, len(arr)):
        window += arr[i] - arr[i - k]
        best = max(best, window)
    return best
```

#### Longest substring without repeats (dynamic window)

```mermaid
flowchart TD
  R["right runs 0→n-1"] --> Add["add s[right] to set/map"]
  Add --> Dup{"duplicate?"}
  Dup -->|yes| Shrink["left++ until unique"]
  Dup -->|no| Upd["max = max window size"]
  Shrink --> Upd
  Upd --> R
```

```text
s = "abcabcbb"

 a b c a b c b b
[a]             len=1
[a b]           len=2
[a b c]         len=3  ← max
  [b c a]       still 3
    [c a b]     3
      [a b c]   3
        [b c] → [c b] → [b] ...
```

```python
def length_of_longest_substring(s):
    seen = set()
    left = best = 0
    for right, ch in enumerate(s):
        while ch in seen:
            seen.remove(s[left])
            left += 1
        seen.add(ch)
        best = max(best, right - left + 1)
    return best
```

**Memory formula:**

```text
Fixed window   → add new, subtract old
Dynamic window → expand right; when invalid, shrink left
```

---

### 3.4 Linked List — draw the arrows and you win

```mermaid
flowchart LR
  H["HEAD"] --> A["1"] --> B["2"] --> C["3"] --> N["null"]
  style H fill:#38bdf8,color:#000
  style N fill:#64748b,color:#fff
```

#### Reverse Linked List — main character arc

```text
BEFORE:  1 → 2 → 3 → null

prev=null  curr=1
────────────────────────────────
null ← 1    2 → 3 → null
       ↑    ↑
     prev  curr

null ← 1 ← 2    3 → null
           ↑    ↑
         prev  curr

null ← 1 ← 2 ← 3
               ↑
          NEW HEAD = prev
```

```mermaid
flowchart TD
  A["prev=None, curr=head"] --> B{"curr?"}
  B -->|None| Ret["return prev"]
  B -->|node| C["nxt = curr.next"]
  C --> D["curr.next = prev"]
  D --> E["prev = curr"]
  E --> F["curr = nxt"]
  F --> B
```

```python
def reverse_list(head):
    prev, curr = None, head
    while curr:
        nxt = curr.next
        curr.next = prev
        prev, curr = curr, nxt
    return prev
```

#### Detect Cycle — Floyd (tortoise & hare)

```text
        ┌──────────────┐
  1 → 2 → 3 → 4 → 5 → 6 ┘
      ↑               │
      └───────────────┘

slow +1, fast +2
If they meet → cycle exists
Entry point: reset one pointer to head, both walk +1
```

```mermaid
flowchart TD
  A["slow=fast=head"] --> B["slow+=1, fast+=2"]
  B --> C{"fast exhausted?"}
  C -->|yes| No["No cycle"]
  C -->|no| D{"slow == fast?"}
  D -->|yes| Yes["Cycle!"]
  D -->|no| B
```

---

### 3.5 Recursion — understand the call stack before DP

```text
factorial(4)
 └─ 4 * factorial(3)
        └─ 3 * factorial(2)
               └─ 2 * factorial(1)
                      └─ 1          ← base
               unwind: 2 → 6 → 24
```

```mermaid
flowchart TD
  F5["fib 5"] --> F4["fib 4"]
  F5 --> F3a["fib 3"]
  F4 --> F3b["fib 3"]
  F4 --> F2a["fib 2"]
  F3a --> F2b["fib 2"]
  F3a --> F1["fib 1"]

  style F5 fill:#f472b6,color:#000
```

> Naive fib = `O(2ⁿ)`. Interviewer will ask: *how do you fix it?* → **memo / DP**.

---

### 3.6 Sorting & Searching — must know cold

#### Merge Sort — cleanest divide & conquer

```mermaid
flowchart TD
  A["38 27 43 3"] --> B["38 27"]
  A --> C["43 3"]
  B --> D["38"]
  B --> E["27"]
  C --> F["43"]
  C --> G["3"]
  D --> H["27 38"]
  E --> H
  F --> I["3 43"]
  G --> I
  H --> J["3 27 38 43"]
  I --> J

  style J fill:#059669,color:#fff
```

| Sort | Avg | Worst | Space | Stable | Interview note |
|------|-----|-------|-------|--------|----------------|
| Merge | `n log n` | `n log n` | `n` | ✅ | Mention when stability matters |
| Quick | `n log n` | `n²` | `log n` | ❌ | Bad pivot → worst case |
| Heap | `n log n` | `n log n` | `1` | ❌ | In-place guarantee |
| Timsort | `n log n` | `n log n` | `n` | ✅ | What Python uses |

#### Binary Search template (no off-by-one)

```python
def binary_search(a, target):
    lo, hi = 0, len(a) - 1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if a[mid] == target:
            return mid
        if a[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

---

### ✅ Fresher checklist — tick when it “clicks”

- [ ] Two Sum (hash) + explain brute
- [ ] Valid Anagram / Frequency map
- [ ] Two pointers on sorted arrays
- [ ] Fixed + dynamic sliding window
- [ ] Reverse linked list + cycle detect
- [ ] Binary search solid template
- [ ] Valid Parentheses (stack intro)
- [ ] Merge Two Sorted Lists
- [ ] Best Time to Buy/Sell Stock I
- [ ] State time/space on every problem

---

## ⚔️ 4. JUNIOR — Boss Stage 2

> **Mission:** Name the **pattern** in 30 seconds. Ship clean mediums.

---

### 4.1 Stack & Monotonic Stack

#### Valid Parentheses

```text
"({[]})"

 push (    stack: (
 push {    stack: ( {
 push [    stack: ( { [
 pop  ]    stack: ( {
 pop  }    stack: (
 pop  )    stack: ∅  ✅
```

```python
def is_valid(s):
    pairs = {')':'(', ']':'[', '}':'{'}
    st = []
    for ch in s:
        if ch in '([{':
            st.append(ch)
        elif not st or st[-1] != pairs[ch]:
            return False
        else:
            st.pop()
    return not st
```

#### Next Greater Element — monotonic stack

```text
nums = [2, 1, 2, 4, 3]
ans  = [4, 2, 4,-1,-1]

Keep a decreasing stack of values.
When a larger number arrives → pop and assign answers.
```

```mermaid
flowchart LR
  Cur["current"] -->|" > stack.top "| Pop["pop → assign next greater"]
  Pop --> Push["push current"]
  Cur -->|" <= top "| Push
```

**Family:** Daily Temperatures · Largest Rectangle in Histogram · Online Stock Span.

---

### 4.2 Trees & BST — you must be able to draw these

```mermaid
flowchart TD
  R((10)) --> L((5))
  R --> Ri((15))
  L --> LL((3))
  L --> LR((7))
  Ri --> RL((12))
  Ri --> RR((18))

  style R fill:#f472b6,color:#000
```

| Traversal | Order | Golden use-case |
|-----------|-------|-----------------|
| **Inorder** | L → Root → R | BST → sorted |
| **Preorder** | Root → L → R | Serialize / copy |
| **Postorder** | L → R → Root | Delete / expr eval |
| **Level-order** | BFS | Shortest / levels |

```text
Inorder of BST above:  3, 5, 7, 10, 12, 15, 18
```

```mermaid
flowchart LR
  subgraph IN["Inorder"]
    I1[L] --> I2[Root] --> I3[R]
  end
  subgraph PRE["Preorder"]
    P1[Root] --> P2[L] --> P3[R]
  end
  subgraph POST["Postorder"]
    O1[L] --> O2[R] --> O3[Root]
  end
```

#### Max Depth

```python
def max_depth(root):
    if not root:
        return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))
```

#### LCA in a BST — use the property

```text
root=10, p=3, q=7
both < 10 → go left to 5
3 < 5 < 7 → 5 is LCA 🎯
```

```mermaid
flowchart TD
  A{"both p,q < root?"} -->|yes| L["go left"]
  A{"both p,q > root?"} -->|yes| R["go right"]
  A -->|split / equal| Hit["root = LCA"]
```

```python
def lca_bst(root, p, q):
    while root:
        if p.val < root.val and q.val < root.val:
            root = root.left
        elif p.val > root.val and q.val > root.val:
            root = root.right
        else:
            return root
```

#### Validate BST

Don’t only check local `left < root < right` — pass **bounds `(min, max)`** down!

```python
def is_valid_bst(root, lo=float("-inf"), hi=float("inf")):
    if not root:
        return True
    if not (lo < root.val < hi):
        return False
    return (is_valid_bst(root.left, lo, root.val) and
            is_valid_bst(root.right, root.val, hi))
```

---

### 4.3 Graphs — BFS / DFS (junior’s heart)

#### Two ways to store a graph

```text
Adjacency List (usual choice):
  0: [1, 2]
  1: [0, 3]
  2: [0]
  3: [1]

Adjacency Matrix: O(1) edge check, O(n²) memory
```

```mermaid
graph LR
  0 --- 1
  0 --- 2
  1 --- 3
  style 0 fill:#38bdf8,color:#000
```

#### BFS = shortest path on **unweighted** graphs

```text
Start 0:

 Level 0:  0
 Level 1:  1, 2
 Level 2:  3
```

```mermaid
flowchart TD
  Q["queue ← start"] --> V["visit + mark"]
  V --> N["enqueue unvisited neighbors"]
  N --> Emp{"queue empty?"}
  Emp -->|no| Q
  Emp -->|yes| Done["done"]
```

```python
from collections import deque

def bfs(graph, start):
    q = deque([start])
    seen = {start}
    while q:
        u = q.popleft()
        for v in graph[u]:
            if v not in seen:
                seen.add(v)
                q.append(v)
```

#### DFS — dig deep / count components / detect cycles

```python
def dfs(graph, u, seen):
    seen.add(u)
    for v in graph[u]:
        if v not in seen:
            dfs(graph, v, seen)
```

#### Number of Islands — classic flood fill

```text
Grid:
1 1 0 0
1 0 0 1
0 0 1 1

Flood each '1' → mark visited
→ 2 islands
```

```mermaid
flowchart TD
  Scan["Scan every cell"] --> Land{"land & unvisited?"}
  Land -->|yes| Flood["DFS/BFS flood 4 dirs"]
  Flood --> Inc["islands += 1"]
  Inc --> Scan
  Land -->|no| Scan
```

```python
def num_islands(grid):
    if not grid:
        return 0
    m, n = len(grid), len(grid[0])

    def sink(i, j):
        if i<0 or j<0 or i>=m or j>=n or grid[i][j] != "1":
            return
        grid[i][j] = "0"
        for di, dj in ((1,0),(-1,0),(0,1),(0,-1)):
            sink(i+di, j+dj)

    count = 0
    for i in range(m):
        for j in range(n):
            if grid[i][j] == "1":
                sink(i, j)
                count += 1
    return count
```

**BFS classics:** Rotting Oranges · Word Ladder · Binary Tree Level Order · Shortest Path in Grid.  
**DFS classics:** Course Schedule (cycle) · Clone Graph · Path Sum · Connected Components.

---

### 4.4 Heap / Priority Queue — the Top-K machine

```mermaid
flowchart TD
  R["15 ← root = min"] --> A["20"]
  R --> B["17"]
  A --> C["25"]
  A --> D["30"]

  style R fill:#fbbf24,color:#000
```

| Op | Time |
|----|------|
| peek | `O(1)` |
| push / pop | `O(log n)` |
| heapify | `O(n)` |

#### Kth Largest — min-heap of size K

```text
Keep heap size = K
If new number > root → pop root, push new
At the end, root = Kth largest
```

```python
import heapq

def find_kth_largest(nums, k):
    heap = nums[:k]
    heapq.heapify(heap)
    for x in nums[k:]:
        if x > heap[0]:
            heapq.heapreplace(heap, x)
    return heap[0]
```

**Family:** Top K Frequent · Merge K Sorted Lists · Meeting Rooms II · Find Median (2 heaps — senior lite).

---

### 4.5 Backtracking — choose → recurse → undo

```mermaid
flowchart TD
  R["state"] --> C1["choose A"]
  R --> C2["choose B"]
  C1 --> D1["recurse"]
  C2 --> D2["recurse"]
  D1 --> U1["UNDO A"]
  D2 --> U2["UNDO B"]

  style U1 fill:#64748b,color:#fff
  style U2 fill:#64748b,color:#fff
```

#### Permutation tree for `[1,2,3]`

```mermaid
flowchart TD
  E["[]"] --> A["1"]
  E --> B["2"]
  E --> C["3"]
  A --> A2["1,2"]
  A --> A3["1,3"]
  A2 --> A23["1,2,3"]
  A3 --> A32["1,3,2"]
  B --> B1["2,1"]
  B --> B3["2,3"]

  style A23 fill:#059669,color:#fff
  style A32 fill:#059669,color:#fff
```

```python
def permute(nums):
    res = []
    def bt(path, used):
        if len(path) == len(nums):
            res.append(path[:])
            return
        for i, x in enumerate(nums):
            if used[i]:
                continue
            used[i] = True
            path.append(x)
            bt(path, used)
            path.pop()
            used[i] = False
    bt([], [False]*len(nums))
    return res
```

**Holy template:**

```text
def backtrack(path):
    if goal:
        record(path); return
    for choice in choices:
        if valid(choice):
            path.add(choice)
            backtrack(path)
            path.remove(choice)   # ← NEVER FORGET
```

---

### 4.6 Dynamic Programming Intro — from fear → addiction

**Two conditions:** overlapping subproblems + optimal substructure.

#### Climbing Stairs

```text
n:   1  2  3  4  5  6
dp:  1  2  3  5  8 13
dp[i] = dp[i-1] + dp[i-2]
```

```mermaid
flowchart LR
  S0["0"] --> S1["1"]
  S0 --> S2["2"]
  S1 --> S2
  S1 --> S3["3"]
  S2 --> S3
  S2 --> S4["4"]
  S3 --> S4
```

#### House Robber

```text
At house i:  max( rob i + dp[i-2] ,  skip → dp[i-1] )
```

#### Coin Change (unbounded)

```text
coins=[1,2,5] amount=11
dp[x] = min coins to make x
dp[0]=0; else = inf
Update with each coin → dp[11]=3  (5+5+1)
```

```mermaid
flowchart LR
  d0["0"] --> d1["1"] --> d2["1"] --> d3["2"] --> d4["2"]
  d4 --> d5["1"] --> d6["2"] --> d7["2"] --> d8["3"]
  d8 --> d9["3"] --> d10["2"] --> d11["3"]

  style d11 fill:#059669,color:#fff
```

```python
def coin_change(coins, amount):
    dp = [0] + [float("inf")] * amount
    for x in range(1, amount + 1):
        for c in coins:
            if c <= x:
                dp[x] = min(dp[x], dp[x - c] + 1)
    return dp[amount] if dp[amount] != float("inf") else -1
```

#### 0/1 Knapsack mental model

```mermaid
flowchart TD
  I["item i, capacity w"] --> Skip["skip → dp i-1 w"]
  I --> Take["take → val + dp i-1 w-wt"]
  Skip --> M["max"]
  Take --> M
```

#### Unique Paths (grid DP)

```text
dp[i][j] = dp[i-1][j] + dp[i][j-1]
Only down / right from top-left → bottom-right
```

---

### ✅ Junior checklist

- [ ] Tree traversals + LCA + Validate BST
- [ ] Number of Islands (DFS/BFS)
- [ ] Course Schedule (topo / cycle)
- [ ] Top K Frequent Elements
- [ ] Subsets / Permutations / Combination Sum
- [ ] Climbing Stairs · House Robber · Coin Change · Unique Paths
- [ ] Longest Substring Without Repeating
- [ ] Search in Rotated Sorted Array
- [ ] Daily Temperatures (monotonic stack)
- [ ] Merge Intervals

---

## 👑 5. SENIOR — Final Boss

> **Mission:** Not just solve Hard — explain **why this algo**, **how it scales**, **how it fails**, **what’s the alternative**.

---

### 5.1 Advanced DP

#### Edit Distance (Levenshtein)

```text
dp[i][j] = distance between word1[:i] and word2[:j]

equal → dp[i-1][j-1]
else  → 1 + min(
          insert  = dp[i][j-1],
          delete  = dp[i-1][j],
          replace = dp[i-1][j-1]
        )
```

```mermaid
flowchart TD
  C{"chars equal?"} -->|yes| Eq["dp i-1,j-1"]
  C -->|no| M["1 + min insert / delete / replace"]

  style Eq fill:#059669,color:#fff
  style M fill:#f97316,color:#fff
```

#### LIS — `O(n log n)` patience sorting

```text
Keep tails[] = smallest tail of an LIS of length i
For each x: binary-search replacement spot in tails
len(tails) = LIS length
```

#### DP family map (seniors must locate themselves)

| Family | Examples |
|--------|----------|
| 1D decision | House Robber, Climb Stairs |
| Knapsack | 0/1, Unbounded, Bounded |
| Grid | Unique Paths, Min Path Sum |
| String | Edit Distance, LCS |
| Interval | Burst Balloons, Matrix Chain |
| Tree DP | House Robber III |
| Bitmask | TSP `n≤20`, assignment |
| Digit DP | Count numbers in range |

---

### 5.2 Graph Algorithms — boss tier

#### Topological Sort (Kahn)

```mermaid
flowchart LR
  A --> B
  A --> C
  B --> D
  C --> D

  style A fill:#38bdf8,color:#000
  style D fill:#f472b6,color:#000
```

```text
indegree: A:0 B:1 C:1 D:2
queue starts with A
emit A → decrease B,C → ...
order: A, B, C, D   (or A,C,B,D)
Cycle ↔ didn’t emit all V nodes
```

```python
from collections import deque, defaultdict

def topo_sort(n, edges):
    g = defaultdict(list)
    indeg = [0] * n
    for u, v in edges:
        g[u].append(v)
        indeg[v] += 1
    q = deque([i for i in range(n) if indeg[i] == 0])
    order = []
    while q:
        u = q.popleft()
        order.append(u)
        for v in g[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                q.append(v)
    return order if len(order) == n else []  # [] = cycle
```

#### Dijkstra — shortest path with weights ≥ 0

```mermaid
flowchart LR
  A((A)) -->|1| B((B))
  A -->|4| C((C))
  B -->|2| C
  B -->|6| D((D))
  C -->|3| D

  style A fill:#34d399,color:#000
  style D fill:#f472b6,color:#000
```

```text
dist[A]=0
pop A → B=1, C=4
pop B → C=min(4, 1+2)=3 , D=7
pop C → D=min(7, 3+3)=6
pop D → done
A → D = 6
```

```mermaid
flowchart TD
  PQ["Min-PQ by dist"] --> U["pop closest node"]
  U --> R["relax all outgoing edges"]
  R --> PQ
```

```python
import heapq
from collections import defaultdict

def dijkstra(n, edges, src):
    g = defaultdict(list)
    for u, v, w in edges:
        g[u].append((v, w))
    dist = [float("inf")] * n
    dist[src] = 0
    pq = [(0, src)]
    while pq:
        d, u = heapq.heappop(pq)
        if d > dist[u]:
            continue
        for v, w in g[u]:
            nd = d + w
            if nd < dist[v]:
                dist[v] = nd
                heapq.heappush(pq, (nd, v))
    return dist
```

| Algo | When | Time |
|------|------|------|
| BFS | Unweighted | `O(V+E)` |
| Dijkstra | w ≥ 0 | `O((V+E) log V)` |
| Bellman-Ford | negatives, detect neg cycle | `O(VE)` |
| A* | admissible heuristic | often faster in practice |
| Floyd-Warshall | all-pairs, small `n` | `O(n³)` |

> **Senior question:** *Why does Dijkstra fail with negative edges?* → The “popped = finalized” assumption breaks when a later negative edge can still decrease distance.

---

#### Union-Find (DSU) — blazing connectivity

```text
find(x):  path compression  parent[x] = find(parent[x])
union(a,b): attach lower-rank root under higher-rank
Almost O(1) amortized  (α(n) ≈ constant)
```

```mermaid
flowchart TD
  subgraph Before
    R1((1)) --> X((2))
    R1 --> Y((3))
    R2((4)) --> Z((5))
  end
  subgraph After["union(1,4)"]
    R((1)) --> A((2))
    R --> B((3))
    R --> C((4))
    C --> D((5))
  end
```

```python
class DSU:
    def __init__(self, n):
        self.p = list(range(n))
        self.r = [0] * n

    def find(self, x):
        if self.p[x] != x:
            self.p[x] = self.find(self.p[x])
        return self.p[x]

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False
        if self.r[ra] < self.r[rb]:
            ra, rb = rb, ra
        self.p[rb] = ra
        if self.r[ra] == self.r[rb]:
            self.r[ra] += 1
        return True
```

**Classics:** Number of Provinces · Accounts Merge · Redundant Connection · Kruskal MST.

#### MST

```mermaid
flowchart LR
  K1["Kruskal: sort edges"] --> K2["add if no cycle via UF"]
  P1["Prim: grow from one node"] --> P2["heap lightest edge out"]
```

---

### 5.3 Trie — prefix power

```mermaid
flowchart TD
  R((·)) --> c["c"]
  c --> a["a"]
  a --> t["t ★"]
  a --> r["r ★"]
  R --> d["d"]
  d --> o["o"]
  o --> g["g ★"]

  style t fill:#059669,color:#fff
  style r fill:#059669,color:#fff
  style g fill:#059669,color:#fff
```

Words: `cat`, `car`, `dog`

```python
class TrieNode:
    def __init__(self):
        self.child = {}
        self.end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for ch in word:
            node = node.child.setdefault(ch, TrieNode())
        node.end = True

    def search(self, word):
        node = self.root
        for ch in word:
            if ch not in node.child:
                return False
            node = node.child[ch]
        return node.end
```

**Design crossover:** Autocomplete · IP routing · Word Search II · Spellcheck.

---

### 5.4 Streaming & “data too big”

#### Median of Data Stream — 2 heaps

```mermaid
flowchart LR
  L["Max-heap<br/>lower half"] --- M["median"]
  M --- U["Min-heap<br/>upper half"]

  style M fill:#fbbf24,color:#000
```

#### Sliding Window Maximum — deque `O(n)`

Keep a decreasing deque of values; pop front when out of window.

#### Reservoir Sampling

Unknown / huge stream length `n` → pick item `i` with probability `k/i`.

#### Approximate structures (senior design talk)

| Tool | Solves | Trade-off |
|------|--------|-----------|
| Bloom filter | “Might we have seen it?” | False positives, no false negatives |
| HyperLogLog | Count huge uniques | ~2% error, tiny memory |
| Count-Min Sketch | Approx frequency | Over-estimates |
| Consistent hashing | Shard + rebalance | Virtual nodes fight hot spots |

```mermaid
flowchart TD
  subgraph Ring["Consistent Hashing Ring"]
    N1["Node A"] --- N2["Node B"]
    N2 --- N3["Node C"]
    N3 --- N1
  end
  Key["hash(key)"] --> Spot["point on ring"]
  Spot --> Owner["next node clockwise"]
```

---

### 5.5 System Design × Algorithm (“grown-up” interview prompts)

| Prompt | Algorithmic core |
|--------|------------------|
| Autocomplete | Trie + heap ranking + cache |
| Rate limiter | Token bucket / sliding window log |
| Top-K trending | Count-Min + heap / stream |
| Dedup 100TB URLs | External sort · hash shard · Bloom |
| Maps / routing | Dijkstra / A* + graph partition |
| News feed | Fan-out on write/read + ranking heap |
| Unique visitors | HyperLogLog |

**Seniors must verbalize:**

```text
bottleneck?     CPU / RAM / disk / network
exact vs approx?
latency vs throughput?
failure mode?   hot key, skew, clock skew, retry storm
idempotency?
```

---

### 5.6 Concurrency mental model

```mermaid
sequenceDiagram
  participant P as Producer
  participant Q as Bounded Queue
  participant C as Consumer
  P->>Q: put blocks if full
  C->>Q: take blocks if empty
  Note over P,C: Natural backpressure
```

Deadlock — Coffman’s 4: mutual exclusion · hold-and-wait · no preemption · circular wait.

---

### ✅ Senior checklist

- [ ] Dijkstra + when to use Bellman-Ford / A*
- [ ] Topo sort + prove cycle
- [ ] DSU + path compression / union by rank
- [ ] Edit Distance · LIS `n log n` · knapsack variants
- [ ] Trie + Word Search II mindset
- [ ] 2-heaps median · sliding window max
- [ ] Bloom / HLL / consistent hashing (verbal)
- [ ] Design prompt: rate limit / autocomplete / top-K at scale
- [ ] State trade-offs **without being asked twice**

---

## 🧭 6. Pattern Catalog — Weapon Map

```mermaid
mindmap
  root((20+ Patterns))
    Array
      Two pointers
      Sliding window
      Prefix sums
      Kadane
    Hash
      Freq map
      Index map
      Set
    LinkedList
      Reverse
      Fast slow
      Dummy head
    Tree
      DFS
      BFS levels
      BST props
    Graph
      BFS DFS
      Topo
      UF
      Shortest
    DP
      1D 2D
      Knapsack
      Interval
      Bitmask
    Search
      Binary search
      Binary on answer
      Backtracking
    Extra
      Monotonic stack
      Heap TopK
      Trie
      Bit tricks
```

### See the prompt → hit the pattern button

| If you see… | Hit |
|-------------|-----|
| Pair / complement | Hash map |
| **Sorted** array + pair | Two pointers |
| Contiguous subarray / substring | Sliding window / prefix |
| Shortest path **unweighted** | BFS |
| Components / cycle / path exists | DFS |
| Dependency order | Topo sort |
| Top K / running extreme | Heap |
| Overlapping subproblems | DP |
| All configurations | Backtracking |
| Dynamic connectivity | Union-Find |
| Prefix / dictionary | Trie |
| Weighted shortest (w≥0) | Dijkstra |
| Answer monotonic in X | Binary search on answer |
| Next greater / histogram | Monotonic stack |

### Binary Search on Answer

```mermaid
flowchart TD
  L["lo = min feasible"] --> M["mid"]
  H["hi = max feasible"] --> M
  M --> P{"feasible mid?"}
  P -->|yes| T["hi = mid  try smaller"]
  P -->|no| U["lo = mid+1"]
  T --> C{"lo < hi?"}
  U --> C
  C -->|yes| M
  C -->|no| A["lo = answer"]

  style A fill:#059669,color:#fff
```

Examples: Koko Eating Bananas · Capacity To Ship Packages · Split Array Largest Sum.

---

## 📊 7. Complexity Tables — Deep Cut

### Sorting

| Algo | Best | Avg | Worst | Space | Stable |
|------|------|-----|-------|-------|--------|
| Insertion | `n` | `n²` | `n²` | `1` | ✅ |
| Merge | `n log n` | `n log n` | `n log n` | `n` | ✅ |
| Quick | `n log n` | `n log n` | `n²` | `log n` | ❌ |
| Heap | `n log n` | `n log n` | `n log n` | `1` | ❌ |
| Counting | `n+k` | `n+k` | `n+k` | `k` | ✅ |

### Data structures

| DS | Access | Search | Insert | Delete |
|----|--------|--------|--------|--------|
| Array | `O(1)` | `O(n)` | `O(n)` | `O(n)` |
| Dynamic array* | `O(1)` | `O(n)` | `O(1)` am. | `O(n)` |
| Linked list | `O(n)` | `O(n)` | `O(1)`† | `O(1)`† |
| Hash table avg | — | `O(1)` | `O(1)` | `O(1)` |
| Balanced BST | `O(log n)` | `O(log n)` | `O(log n)` | `O(log n)` |
| Heap | `O(n)` | `O(n)` | `O(log n)` | `O(log n)` |
| Trie | — | `O(L)` | `O(L)` | `O(L)` |

\*amortized · †when already at the node

### Graphs

| Algo | Time | Note |
|------|------|------|
| BFS/DFS | `O(V+E)` | Unweighted shortest = BFS |
| Dijkstra | `O((V+E) log V)` | Non-negative |
| Bellman-Ford | `O(VE)` | Negatives |
| Kruskal | `O(E log E)` | MST + UF |
| Prim | `O((V+E) log V)` | MST + heap |
| Topo | `O(V+E)` | DAG |
| Floyd-Warshall | `O(n³)` | All pairs |

---

## 🎙️ 8. Interview Talk Script

### 8-line template (memorize this)

```text
1. Restate   : "So we need to … — does that match?"
2. Constraints: "What's the range of n? Negatives? Duplicates?"
3. Examples  : 1 normal + 1 edge (empty / single / all same)
4. Brute     : "Straight approach: … complexity O(…)"
5. Optimize  : "I see pattern X because … → O(…)"
6. Confirm   : "I'll implement this direction — sound good?"
7. Narrate   : talk while typing — what each variable means
8. Dry-run   : walk your example on the code you just wrote
9. Flex      : "If n=1e9 / stream / distributed I'd…"
```

```mermaid
sequenceDiagram
  participant U as You
  participant I as Interviewer
  U->>I: Clarify + constraints
  U->>I: Brute + complexity
  U->>I: Optimized pattern
  I->>U: OK, implement
  U->>I: Code + dry-run
  U->>I: Scale / trade-offs
  I->>U: Follow-up hard mode
  U->>I: Alternatives + failure modes
```

### Edge cases — verbal checklist

```text
□ empty / null head
□ single element
□ all duplicates
□ negatives / zeros
□ already sorted / reverse sorted
□ int overflow
□ disconnected graph / self-loop / cycle
□ Unicode / case sensitivity (strings)
```

### Vocabulary interviewers love

```text
"brute force first"
"trade space for time"
"amortized"
"overlapping subproblems"
"monotonic"
"admissible heuristic"
"false positive rate"
"hot key / skew"
"idempotent retry"
```

---

## 📅 9. Practice Plans — 14 / 30 / 60 Days

### 🔥 14 days — Fresher → Junior-ready

```mermaid
gantt
  title 14-Day Algorithm Bootcamp
  dateFormat  X
  axisFormat %d

  section Foundations
  Arrays + Hash          :0, 2
  Two pointers + Window  :2, 2
  Linked List            :4, 1
  Stack Queue            :5, 1
  Review Easy Contest    :6, 1

  section Core Junior
  Trees BFS DFS          :7, 2
  Heap TopK              :9, 1
  DP Intro               :10, 2
  Backtracking           :12, 1
  Mock Interview         :13, 1
```

| Day | Focus | # problems |
|-----|--------|------------|
| 1–2 | Arrays + Hash | 8 |
| 3–4 | Two pointers + Window | 8 |
| 5 | Linked list | 5 |
| 6 | Stack/Queue | 5 |
| 7 | Timed review | — |
| 8–9 | Trees | 8 |
| 10 | Heap | 4 |
| 11–12 | DP | 6 |
| 13 | Backtracking | 4 |
| 14 | Mock 2–3 mediums | — |

### 🚀 30 days — solid Junior

- Every day: **2 mediums** (1 known pattern + 1 new)
- End of week: **1 timed contest** + note “bugs I keep hitting”
- Week 4: add **1 hard / week** + 1 design-lite

### 👑 60 days — Senior signal

| Week | Theme |
|------|-------|
| 1–2 | Advanced graphs (Dijkstra, UF, Topo) |
| 3–4 | Hard DP + strings |
| 5 | Trie + advanced window/stack |
| 6 | Streaming + approx structures (verbal) |
| 7 | System×Algo prompts (8 prompts) |
| 8 | Mock interviews + weak-pattern review |

### Problem ladder (ground → sky)

```text
FRESHER
  Two Sum → Valid Parentheses → Merge Lists → Binary Search
  → Stock I → Reverse List → Climb Stairs

JUNIOR
  Islands → Course Schedule → LCA → Top K Frequent
  → Combination Sum → Coin Change → Longest Substring
  → Rotated Search → Merge Intervals → Daily Temperatures

SENIOR
  Word Search II → Edit Distance → Network Delay Time
  → Accounts Merge → Trapping Rain Water → Serialize Tree
  → Median Data Stream → Design: Rate Limit / Autocomplete
```

---

## 🃏 10. One-Page Cheat Card — Pin This

```text
╔════════════════════════════════════════════════════════════════╗
║                    PATTERN INSTINCT CARD                       ║
╠════════════════════════════════════════════════════════════════╣
║ pairs / complement ..................... HashMap               ║
║ sorted + pair / remove ................. Two Pointers          ║
║ contiguous subarray/substring .......... Sliding Window        ║
║ subarray sum / range ................... Prefix Sum            ║
║ cycle / middle of list ................. Fast & Slow           ║
║ shortest unweighted .................... BFS                   ║
║ components / all paths / cycle ......... DFS                   ║
║ prerequisites / order .................. Topological Sort      ║
║ Top-K / running median ................. Heap / 2 Heaps        ║
║ overlapping + optimal .................. DP                    ║
║ all configs ............................ Backtracking          ║
║ dynamic connectivity ................... Union-Find            ║
║ prefixes / dictionary .................. Trie                  ║
║ weighted shortest (w≥0) ................ Dijkstra              ║
║ answer monotonic in X .................. Binary Search Answer  ║
║ next greater / histogram ............... Monotonic Stack       ║
╠════════════════════════════════════════════════════════════════╣
║ INTERVIEW FLOW                                                 ║
║ Clarify → Brute+O → Pattern+O → Code → Dry-run → Trade-offs    ║
╠════════════════════════════════════════════════════════════════╣
║ COMPLEXITY QUICK                                               ║
║ log n ≈ 20 (1e6) · n² dies at 1e5 · 2ⁿ only n≤20~40            ║
╚════════════════════════════════════════════════════════════════╝
```

---

## 🏁 Closing — explosive mindset

```mermaid
flowchart LR
  M1["Memorize<br/>solutions"] -.-> X["❌ easy to forget"]
  M2["Master<br/>patterns"] ==> Y["✅ transfers to new prompts"]
  M3["Narrate<br/>out loud"] ==> Z["✅ interviewer trusts you"]
  M4["Review<br/>bugs"] ==> W["✅ stop repeating them"]

  style Y fill:#059669,color:#fff
  style Z fill:#059669,color:#fff
  style W fill:#059669,color:#fff
  style X fill:#7f1d1d,color:#fff
```

> Interviews don’t hire people who memorized 300 solutions.  
> They hire people who **see a prompt → pick a weapon → explain trade-offs → ship clean code**.

**Now open LeetCode / the whiteboard — Stage 1 starts.** ⚡

---

### License

Free for personal interview prep. Share with study groups freely.

---

<p align="center">
  <b>CLARIFY · PATTERN · COMPLEXITY · CODE · FLEX</b><br/>
  <sub>Algorithm Interview Cheatsheet — built to get offers</sub>
</p>
