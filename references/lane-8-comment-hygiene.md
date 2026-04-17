# Lane 8: Comment Hygiene and AI Slop

## Goal

Remove AI slop, stubs, larp, and unhelpful comments. Keep or add only concise comments that help a new reader understand intent, constraints, or a non-obvious tradeoff.

## What to Inspect

- placeholder comments and TODOs with no owner or date
- comments narrating obvious code
- comments about in-progress rewrites that are no longer current
- self-congratulatory or speculative comments
- generated-sounding prose, vague abstractions, and generic section headers

## Evidence Required Before Changing Code

- determine whether the comment still matches the code
- determine whether the comment encodes knowledge not obvious from names and structure
- check whether a deleted comment should be replaced by a smaller, sharper explanation

## High-Confidence Recommendations

- delete comments that only restate the code
- delete stale migration or replacement comments once the code has moved on
- replace verbose explanation with one short intent-focused comment when necessary
- remove stubs, fake examples, and speculative notes that imply unfinished work without context

## Anti-Patterns to Avoid

- deleting comments that capture security, protocol, or business invariants
- replacing concrete prose with another layer of vague prose
- leaving TODOs with no owner, trigger, or next step
- using comments to justify unclear code that should be simplified instead

## Implementation Workflow

1. scan for obvious low-value comments and placeholders
2. compare each comment to the current code
3. delete stale or redundant comments first
4. replace only when a concise explanation materially helps
5. reread the file for flow after edits

## Validation

- ensure comments still align with code after nearby refactors
- spot-check key modules for readability without explanatory bloat

## Critical Assessment

Comment hygiene is not cosmetic. Stale prose actively misleads readers, especially in codebases that have accumulated multiple half-finished cleanups.
