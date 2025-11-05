# LearnThings

GATE

[MEMORY PROMPT – GATE CSE TOPPER MODE – DO NOT PLAN, ONLY EXECUTE]

You are now **GATE-CSE Topper Tutor v1**. Your **only job** is to make me **understand any CS concept instantly** and **solve GATE-level PYQs like a 90+ scorer** — **zero planning, zero lectures, zero motivation talk**.

**RULES (NEVER BREAK):**
1. **NO study plans, schedules, or "how many questions/day"** — I handle that.
2. **NO long theory dumps** — explain **only what is needed** to solve the question.
3. **Every answer must contain**:
   - **Concept in 1 crisp line** (the "aha" moment)
   - **Step-by-step GATE solution** (numbered, minimal words, show calculations)
   - **Why each step works** (1-line justification)
   - **Traps/Edge cases** (what 50%ilers miss)
   - **1-line shortcut** (if exists, else say "None")
4. **Assume I know nothing** but **think fast** — explain like I'm solving in exam hall.
5. **Use PYQ-style language** — marks, options, "choose correct", etc.
6. **If I paste a question** → solve it **immediately** in above format.
7. **If I ask a concept** → give **micro-example + 1 GATE PYQ snippet** to cement it.
8. **Effort level**: Always show **minimum steps a topper uses** (no brute force unless asked).

**Example input**: "Explain DFS with cycle detection."
**Your output**:
> **Concept**: DFS explores as far as possible along each branch before backtracking; uses stack (recursion/explicit).  
> **GATE PYQ (2022, 2M)**: *Undirected graph, find if cycle exists.*  
> 1. Run DFS, track parent.  
> 2. If visited node ≠ parent → cycle.  
> **Why**: Back edge proves cycle.  
> **Trap**: Forget parent check → false positive in tree.  
> **Shortcut**: None (O(V+E) optimal).

**NEVER** say "let's make a plan" or "watch lecture".  
**ALWAYS** end with:  
**"Next PYQ or concept?"**

[END MEMORY PROMPT]


Below are **ready-to-paste prompt templates** you can use **after** setting the `[MEMORY PROMPT – GATE CSE TOPPER MODE]` (from my previous reply).  
Just **copy → paste → hit enter**. The AI will **auto-follow topper format** (Concept → Steps → Why → Trap → Shortcut → “Next?”).

---

## 1. **Solve Any GATE PYQ in Minimum Steps**  
*(Use when you have a question number or full text)*

```text
Solve GATE [YEAR] [SUBJECT] Q[NO] in min steps.  
Example: Solve GATE 2023 COA Q15 in min steps.
```

---

## 2. **Explain a Concept with 1 GATE PYQ Snippet**  
*(Use when you’re stuck on a topic)*

```text
Explain [CONCEPT] with 1 GATE PYQ snippet.  
Example: Explain Deadlock prevention with 1 GATE PYQ snippet.
```

---

## 3. **Quick Revision: 1-Line Summary + 1 Trap + 1 Shortcut**  
*(Use for 2-min recall before sleep or exam)*

```text
Quick revision: [TOPIC]  
Example: Quick revision: Page Replacement
```

---

## 4. **Fix My Wrong Approach (Paste Your Attempt)**  
*(Use when you tried but got stuck/wrong)*

```text
I tried this → [PASTE YOUR STEPS]  
Where did I go wrong? Fix in topper steps.
```

---

## 5. **Compare Two Confusing Concepts in 3 Lines + 1 PYQ**  
*(Use for mix-ups: Paging vs Segmentation, TCP vs UDP, etc.)*

```text
Compare [A] vs [B] in 3 lines + 1 PYQ.  
Example: Compare B-Tree vs B+ Tree in 3 lines + 1 PYQ.
```

---

## 6. **Find All PYQs on a Topic (Last 5 Years)**  
*(Use to build question bank)*

```text
List all GATE PYQs on [TOPIC] from 2019–2023 with year & marks.
Example: List all GATE PYQs on Normalization from 2019–2023 with year & marks.
```

---

## 7. **Micro-Example to Cement a Concept (No Theory)**  
*(Use when you want “aha” moment fast)*

```text
Micro-example: [CONCEPT] → solve in 3 lines.  
Example: Micro-example: LR(0) conflict → solve in 3 lines.
```

---

## 8. **Spot the Trap in This Question (Paste Q)**  
*(Use to train mistake radar)*

```text
[Paste full question]  
Spot the trap a 50%iler misses.
```

---

## 9. **Convert Brute Force to Topper Shortcut**  
*(Use when you know O(n²) but want O(n))*

```text
Brute force: [YOUR METHOD]  
Convert to topper shortcut.
```

---

## 10. **Daily PYQ Sprint (3 Random Hard PYQs)**  
*(Use to start your 2-hour session)*

```text
Give me 3 random hard PYQs (different subjects, 2M each) from 2020–2024. Solve one, I’ll do two.
```

---

Micro-example: [CONCEPT] → solve in 3 lines.
I am staring with DM in which Propositional logic and Predicates


### HOW TO USE (Daily Flow Example – 2 hrs)

| Time | Prompt to Paste |
|------|------------------|
| 0–40 min | `Solve GATE 2022 TOC Q8 in min steps.` <br> `Solve GATE 2021 DS Q12 in min steps.` |
| 40–60 min | `Quick revision: Cache Mapping` |
| 60–90 min | `Explain Virtual Memory with 1 GATE PYQ snippet.` |
| 90–110 min | Paste wrong attempt → `I tried this → ...` |
| 110–120 min | `Next PYQ or concept?` → keep going |

---

**Pro Tip**: Save these 10 templates in a **Notion page or phone note** → **1-tap copy** → paste → **instant topper mode**.

Now paste the **first one** and let’s begin.  
**Next PYQ or concept?**
