# LC Cheatsheet — future improvements

Handoff notes. Everything lives in `index.html`; the `DATA` array near the top of the
`<script>` block is the only thing you normally need to touch.

**Hard constraints — do not break these:**

- No build step. Plain HTML/CSS/vanilla JS. No npm, no bundler, no framework.
- Notes are keyed by `groupId + "::" + rowName`. **Renaming a row orphans its note.**
  Changing column *headers* is safe; changing the first cell's text is not.
- Don't add code or pseudocode to the practice cards. See "Deliberately not doing" below.
- Keep `sw.js`'s `CACHE` constant bumped when shipping a change, or clients keep the old copy.

---

## 1. Recognition-cue columns for every pattern table  ← main item

**Problem.** Only `hash-key` uses `Problem | What am I looking for? | Look up`.
The other 15 pattern tables use the generic `Pattern | Rule | Example`.

The Hash·Key format works because the middle column names *the question you ask yourself
to select the technique* — not the technique, and not the data structure. That's the
layer that's actually missing when you're stuck.

**But it doesn't copy directly.** "What am I looking for → look up" is a hashing frame.
Each family has its own selecting question. Generalise the middle column to
**"Reach for it when"** — the cue in the problem statement that triggers this pattern.

### Target shape

```js
cols:["Pattern","Reach for it when","Then"],
rows:[
  {c:["Sorted squeeze","the array is sorted and you need a pair","too big → move right in; too small → move left in"], u:"two-sum-ii-..."},
]
```

The existing `Rule` text moves to column 3 (`Then`). Column 2 is new writing.

### The selecting question per table

Use this to keep each table's middle column coherent:

| table | the question column 2 answers |
|---|---|
| Hash · Key | can I name the exact value I'm looking for? |
| Hash · Value | what do I not want to recompute? |
| Two Pointers | what tells me which side to move? |
| Sliding Window | what makes the window invalid? |
| Prefix / Suffix | what am I subtracting from what? |
| Stack / Heap | am I waiting to resolve something, or do I only need the extreme? |
| Binary Search | what's the yes/no test that flips exactly once? |
| Intervals | sort by start, or sort by end? |
| Linked List | which special case is the dummy head removing? |
| Matrix | what counts as a neighbour? |
| Backtracking | what's the choice, and what do I undo? |
| Bit Manipulation | which identity applies? |
| Greedy | why is the local choice safe? |
| Tree / Graph | does the answer flow upward, or spread outward? |
| DP | what does dp[i] mean, in one sentence? |
| One-offs | *(no cue — these are memorised, leave as is)* |

### Sample rows to match the tone

```
Two Pointers
  Sorted squeeze      | the array is sorted and you need a pair        | too big → right in, too small → left in
  Fast & slow         | you need the middle or a cycle, one pass, O(1) | one steps 1, one steps 2
  Read / write split  | in-place removal or compaction                 | one pointer reads, one writes

Sliding Window
  Variable window     | "longest/shortest CONTIGUOUS ... such that"    | grow right, shrink left when invalid
  Counter in window   | the condition is about counts inside the range | keep a tally, compare to the target tally
  Fixed window        | the size k is given                           | one in, one out

Binary Search
  Plain search        | sorted array, find a target                   | halve each step
  Rotated array       | sorted but rotated                            | work out which half is sorted, then decide
  Search the answer   | the answer is a number in a range AND "is k feasible?" is writable | binary search k, not the array
```

Keep `↳` rows as they are — those are follow-ups, not selection cues. Either leave their
middle cell as the existing rule text, or leave it blank.

---

## 2. Expand the DP table

Blind 75 has 11 DP problems; the table has 5 rows. Missing recurrence *shapes*
(not variants of existing rows):

- Longest Increasing Subsequence — `dp[i]` = best ending at i, scan all j < i
- Longest Common Subsequence — 2-D over two strings, match vs skip
- Word Break — `dp[i]` = is prefix i breakable, try every split point
- Decode Ways — like Fibonacci but with validity conditions on 1- and 2-digit reads
- Palindromic Substrings — expand from each centre, or 2-D interval DP

---

## 3. Practice-card format for more tables — ✅ shipped

Done, as per-problem detail pages rather than converting tables to cards.
Every leetcode problem referenced by any table now lives in the `PROBLEMS`
registry (keyed by leetcode slug) with the full card shape, and clicking a
problem name anywhere opens its inner page — description, 3 examples, hints,
top-3 solutions, a leetcode link, and the notes field. The same problem opened
from different tables shares one page and one set of notes.

Data shape (unchanged): `{n, look, key, desc, exs:[{i,o,w,t?}], hints:[…], sols:[{n,h,t,s}]}`

**Max 3 examples per problem.** Two normal, one edge — still the rule for new entries.

---

## 4. Smaller items

- **Section-level filter** — the filter box currently searches whatever is on screen.
  Could scope it to a section, or add `↳`-only / unwritten-only toggles.
- **Sorting the index by state** — "show me only rows I haven't checked off."
- **Cache version bump** — `sw.js` has `CACHE = "lc-cheatsheet-v1"` hard-coded. Bump on release.
- **Export to Markdown** — for pasting the accumulated sentences somewhere else.

---

## Deliberately NOT doing

**No code or pseudocode in the cards.** Two reasons:

1. It turns this into a worse NeetCode. They have videos, multiple languages, a community.
   Competing there is pointless.
2. More importantly: the gap between "I know the logic" and "I can type it" is the only
   thing that forces keyboard practice. Filling that gap with readable code kills the
   discomfort, and the discomfort is the mechanism. The sheet stops at logic on purpose.

**No sync backend.** localStorage plus the copy/send buttons is enough. A backend means
accounts, hosting, and a thing to maintain.

**No more tables without a trigger.** 411 rows already. Add a row when a real interview
question doesn't map onto anything here — not because a topic feels uncovered.

---

## Resources (checked Aug 2026)

This is a crowded genre. **Read these instead of rebuilding them.** The split:
*their* sheets are for reading, *this* repo is for writing your own sentences into.

### The actual work queue — start here

- **NeetCode roadmap** — https://neetcode.io/practice
  150 problems in dependency order, free video solution for each. This is what you
  work through at a keyboard. This repo is the notebook, not the curriculum.
- **Exercism Python track** — https://exercism.org/tracks/python
  146 exercises, 17 concepts, free, in-browser editor, hidden tests. Built for people
  who already program and are picking up their Nth language. Typing fluency lives here.
- **Helsinki Python MOOC** — https://programming-26.mooc.fi/
  University of Helsinki's own intro course, free, auto-graded, hundreds of small
  exercises. Parts 1–7 only; 8–14 is OOP you already know from Java.

### Recognition cheat sheets — this is what item 1 above duplicates

Read these *before* writing new middle-column text; they've solved the same problem.

- **techinterview.org — 15 Patterns Master Cheat Sheet**
  https://www.techinterview.org/post/3233474379/coding-interview-coding-patterns-master-cheat-sheet-all-15-patterns-recognition-template-time-complexity-when-to-use/
  Recognition + template + complexity per pattern, plus a decision tree.
  Closest thing to what this repo is trying to be.
- **Grokking — Coding Patterns: A Cheat Sheet**
  https://www.designgurus.io/course-play/grokking-the-coding-interview/doc/coding-patterns-a-cheat-sheet
  Uses the exact phrase "recognition cues". Card-per-pattern format.
- **intervu.dev — Coding Interview Patterns**
  https://intervu.dev/blog/coding-interview-patterns/
  "Key phrases" per pattern — the literal trigger words in a problem statement.
- **craqly — LeetCode Patterns Cheat Sheet**
  https://craqly.com/blog/leetcode-patterns-cheat-sheet
  "When to use / Key insight" format.
- **codeanddebug — DSA Interview Cheat Sheet**
  https://codeanddebug.in/blog/dsa-interview-cheat-sheet/

### Problem lists

- **Sean Prashad — Leetcode Patterns** — https://seanprashad.com/leetcode-patterns/
  (repo: https://github.com/seanprashad/leetcode-patterns) ~13k stars. Problems grouped
  by pattern, filterable, with checkboxes. Indexes by structure/pattern, no cue column.
- **Blind 75** — https://www.designgurus.io/blind75 · https://crackr.dev/blind75
  The original 75. NeetCode 150 is this plus 75 more.

### Broad reference

- **Tech Interview Handbook** — https://www.techinterviewhandbook.org/
  Free, wide, well maintained. Algorithms, behavioural, resume, negotiation.
- **techinterview.org — patterns by frequency**
  https://www.techinterview.org/post/3233474682/leetcode-patterns-by-frequency/
  Which patterns actually show up most, and a prep timeline by target level.
- **techinterview.org — interview language choice**
  https://www.techinterview.org/post/3233474680/coding-interview-language-choice/
  Python vs Java vs Go vs C++ for coding rounds, with the trade-offs.

---

## What this repo is actually for

Everything above is written to be **read**. None of them make you **produce**.

The "in my words" field is the only thing here that isn't already covered better
elsewhere. **If features ever get cut, cut everything else before that one.**

