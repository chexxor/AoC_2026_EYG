# Day 2 - Fulminating Farmland

- `puzzle/problem.md` - the statement, copied from https://adventofcode.com/2026/day/2
- `input.txt` - placeholder. The fetch policy reaches `adventofcode.com`, but the
  personalized input needs your AoC login; paste your own into this file.

The solution file is yours to write. Nothing in this directory computes the answer.

## EYG facts worth knowing (reference, not hints)

- No infix operators: `!int_add`, `!int_subtract`, `!int_multiply`, `!equal`.
- No `%` builtin. `!int_divide` truncates **toward zero**, so a divide-then-subtract
  remainder goes negative when the dividend is negative.
- `!string_split(s, "")` splits into one-character strings.
- `list.head` / `list.pop` answer `Ok(_)` / `Error(_)`, not a bare value.
- Argument order varies: `list.map(list, f)`, `list.filter(pred, list)`,
  `!list_fold(list, seed, (item, acc) -> acc)`.
- A `perform` that is not the last line of a block must be bound with `let`, or the
  parser reports "unclosed function body".
- Every `match` arm is braced, all arms must return the same type, and the catch-all
  arm is `| (other) -> { ... }`.
