# Lane 2: Shared Types

## Goal

Find duplicated or drifting type definitions and consolidate shared contracts into one authoritative definition per concept.

## What to Inspect

- repeated interface or type alias names with similar fields
- DTOs copied across layers
- manually duplicated API response types
- schema-derived types and hand-written variants
- enums or string unions that drift across packages

## Evidence Required Before Changing Code

- verify that the definitions represent the same concept, not coincidentally similar shapes
- map ownership: domain layer, transport layer, persistence layer, UI view model
- confirm import direction will stay clean after consolidation
- check whether generated or external types already exist and should stay authoritative

## High-Confidence Recommendations

- consolidate true shared contracts into a single owner module
- derive types from schemas or source-of-truth contracts where possible
- replace copied literal unions with exported shared unions
- split overloaded types when one alias is hiding multiple concepts

## Anti-Patterns to Avoid

- forcing every layer to share one giant type
- importing transport DTOs deep into domain logic
- moving types to "shared" when ownership is actually local
- creating barrels that worsen cycles

## Implementation Workflow

1. inventory types by concept and ownership
2. choose a source of truth for each concept
3. update imports outward from the source of truth
4. delete shadow copies only after all callers migrate
5. rerun type validation after each cluster

## Validation

- full typecheck
- focused tests at serialization and mapping boundaries
- confirm no new dependency cycle was introduced

## Critical Assessment

Type sprawl usually reflects boundary confusion. The fix is not "move types to shared" by default; it is to make ownership explicit and keep each concept authoritative in one place.
