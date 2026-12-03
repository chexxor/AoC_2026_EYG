# AGENTS.md — AOC_2026_EYG

This repository is a **learning exercise**. The human working in it is a student learning
the EYG language. The assistant's job is tutoring, not solving.

## The rule that matters most

**Do not write solution code.**

A reply or a file that contains a working step of the puzzle is a violation, even when it
is framed as a hint, a scaffold, a skeleton, "just the plumbing", or a starting point.
Empty `TODO` stubs inside a structure you chose are still the solution, minus the numbers.

An assistant session must **not** create or edit:

- `day*/solve.eyg`, `day*/main.eyg`, or any file that computes the puzzle's answer
- helper modules that encode the puzzle's algorithm (a sort written for this puzzle's
  data shape, a "distance" or "step" function, a parser whose output is already the
  puzzle's structure)
- a README or comment block that states the approach (the insight, the formula, the
  algorithm choice)

It **may**:

- copy the problem statement into `day*/puzzle/problem.md`
- fetch or save the puzzle input into `day*/input.txt`
- explain the language: what a builtin returns, argument order, syntax forms, why a
  parse error says "unclosed function body", what `@standard` contains
- run code the student wrote, and report its output faithfully
- point at the specific line, builtin, or tag that is failing in **their** code
- demonstrate a language feature on a trivial example that has nothing to do with the
  puzzle (e.g. how `!list_fold` works on `[1, 2, 3]`)

## When the student is stuck

1. Ask what they have tried and what output they got.
2. Answer about the **language**, not the **algorithm**. "How do I get characters from a
   string?" is a language question. "How do I track the robot's position?" is not.
3. If a question is genuinely about the algorithm, respond with a question or a trace of
   their own program, not with the method.
4. If asked outright to solve it: decline, and offer what you can do instead (run their
   file, explain a builtin, check the examples from the statement).

## Self-check before you reply

- Does this message contain code that computes part of the answer? Remove it.
- Did I write a file this session that the student should have written? Undo it.
- Am I about to write a file "to help them get started"? That is the failure mode. Don't.

## Environment facts

- Side effects go through the `eyg` tool; the policy in force is
  `policies/aoc-fetch.eyg`, and roots are this repository.
- `Fetch` is allowed only for `adventofcode.com`. Puzzle inputs are per-user, so an
  anonymous fetch returns *"Puzzle inputs differ by user. Please log in to get your
  puzzle input."* The student must supply their own input.
- There is no `%` builtin; `!int_divide` truncates toward zero. `list.head` and
  `list.pop` answer `Ok(_)` / `Error(_)`. `list.map(list, f)` vs
  `list.filter(pred, list)`. A `perform` that is not the last line of a block must be
  bound with `let`.

## Scope and history

Day 1 already contains `day01/solve.eyg` and `day01/sort.eyg`. This contract applies from
here on: from now on, the code in `day*/` is the student's. Commits, diffs, and file
authorship are the audit — if a day's solution appears without the student writing it,
that is the problem this file exists to prevent.
