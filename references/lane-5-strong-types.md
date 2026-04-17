# Lane 5: Strong Types

## Goal

Replace weak types such as `any`, `unknown`, catch-all maps, and similar placeholders with researched, explicit types that reflect real data and behavior.

## What to Inspect

- `any`, `unknown`, loose object maps, broad unions, nullable waterfalls
- implicit `any` or inferred weak boundaries
- schema validators and parser outputs
- third-party package types and generated types
- repeated narrowing logic that signals a missing shared type

## Evidence Required Before Changing Code

- actual runtime shape or source-of-truth schema
- usage sites that demonstrate required fields and optionality
- upstream package types or documented contracts when external
- confirmation that a stronger type will not lie about uncertain input

## High-Confidence Recommendations

- replace `any` with concrete interfaces, tagged unions, or generics when the contract is known
- keep `unknown` only at trust boundaries, then narrow immediately
- introduce parser or validator result types at external input boundaries
- extract reusable discriminated unions for branching logic already present in code

## Anti-Patterns to Avoid

- replacing `any` with a guessed type
- moving uncertainty deeper into the codebase
- using type assertions to silence errors without proof
- broadening a type to avoid fixing the real boundary

## Implementation Workflow

1. inventory weak types by risk and frequency
2. trace each one to a real data source or contract
3. define the strongest honest type at the boundary
4. propagate type improvements through callers
5. delete obsolete narrowing and casts once the contract is explicit

## Validation

- full typecheck
- focused tests around parsing, serialization, and branching behavior
- confirm editor or compiler errors decreased for the right reasons

## Critical Assessment

Weak typing is often a symptom of boundary uncertainty. Stronger types help only when they encode what is true, not what the code wishes were true.
