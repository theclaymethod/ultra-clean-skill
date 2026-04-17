# Lane 4: Circular Dependencies

## Goal

Break cycles with the smallest change that restores directional clarity and does not spread architecture churn through the repo.

## What to Inspect

- `madge` results when available
- import graphs around barrel files
- feature-to-feature imports that skip intended boundaries
- type-only imports that accidentally become runtime imports
- shared utility modules that quietly depend on higher layers

## Evidence Required Before Changing Code

- a concrete cycle path
- the runtime consequence or maintenance cost of the cycle
- ownership of each node in the cycle
- proof that the proposed extraction or boundary change improves directionality

## High-Confidence Recommendations

- replace runtime imports with type-only imports where valid
- move neutral shared logic downward to a lower-level module
- break barrels that create hidden back-edges
- extract tiny interface or adapter modules to invert a single dependency

## Anti-Patterns to Avoid

- large architectural rewrites for small cycles
- moving everything into `shared`
- introducing service locators or global registries to dodge imports
- masking cycles with dynamic imports unless runtime laziness is actually desired

## Implementation Workflow

1. list cycles and rank them by blast radius
2. identify the smallest back-edge causing the cycle
3. fix one cycle cluster at a time
4. rerun cycle detection after each cluster
5. watch for new cycles created by type or barrel changes

## Validation

- rerun `madge` or equivalent cycle detection
- run typecheck and targeted tests on the affected cluster
- confirm import direction now matches intended architecture

## Critical Assessment

Cycles usually come from unclear ownership or convenience imports. The right fix is often local and boring: a moved helper, a deleted barrel, or a type-only import.
