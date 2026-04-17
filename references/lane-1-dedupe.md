# Lane 1: Deduplicate and Consolidate Code

## Goal

Remove duplication and apply DRY only when the result is simpler, more local, and easier to maintain than the current code.

## What to Inspect

- near-identical functions, hooks, helpers, and serializers
- repeated switch logic and condition ladders
- copy-pasted validation or normalization code
- duplicate orchestration around slightly different data shapes
- duplicated test helpers or fixture builders

## Evidence Required Before Changing Code

- prove the duplicated logic has the same real contract, not just similar text
- compare call sites and side effects
- verify lifecycle differences, ordering, and error behavior
- confirm that merging will not create a wider, more confusing abstraction

## High-Confidence Recommendations

- inline one-off wrappers that add no policy
- extract a shared helper when at least two call sites already agree on behavior and naming
- consolidate duplicated constant maps and lookup tables
- collapse duplicated control flow into one explicit implementation when inputs and outputs match

## Anti-Patterns to Avoid

- abstracting too early
- creating generic utilities that only hide domain meaning
- merging paths that look similar but differ at boundary behavior
- replacing duplication with indirection and option bags

## Implementation Workflow

1. group candidate duplicates by behavior, not by syntax
2. compare call sites, inputs, outputs, side effects, and tests
3. choose the clearest canonical implementation
4. migrate callers incrementally
5. delete the duplicate path immediately after migration

## Validation

- run tests around merged call sites
- run lint and typecheck if available
- confirm stack traces, logging, and ordering remain acceptable

## Critical Assessment

Most failed DRY work comes from treating repetition as the problem instead of inconsistent policy. Duplicate code is often a symptom; the real question is whether the underlying behavior is actually shared.
