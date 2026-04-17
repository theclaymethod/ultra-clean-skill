# Lane 7: Legacy, Deprecated, and Fallback Paths

## Goal

Remove deprecated, compatibility, migration, and fallback code once the live path is understood and a singular clean code path can safely replace it.

## What to Inspect

- `deprecated`, `legacy`, `compat`, `fallback`, `old`, `v1`, `temporary` markers
- dual-path implementations
- old feature flags and migration scaffolding
- compatibility shims for removed APIs
- comments promising future deletion

## Evidence Required Before Changing Code

- proof of the active code path
- confirmation from config, tests, and code search that the old path is not still required
- ownership of migration status if stored data or external clients are involved
- confirmation that monitoring or rollout code is no longer needed

## High-Confidence Recommendations

- delete dead dual-path logic when one path is clearly canonical
- remove compatibility wrappers after callers have already migrated
- collapse feature-flag branches whose off-path is obsolete
- delete expired migration helpers once data shape and deployment state are stable

## Anti-Patterns to Avoid

- deleting compatibility code for external consumers without checking version support
- removing rollout safety before a migration is actually complete
- keeping both paths because "it might be useful later"
- preserving obsolete comments after removing the underlying code

## Implementation Workflow

1. inventory legacy markers and dual paths
2. identify the canonical path
3. verify rollout or migration status
4. remove the obsolete branch completely
5. simplify tests and docs to the surviving path

## Validation

- tests for the canonical path
- config and deployment checks where relevant
- confirm no stale references to removed flags or legacy names remain

## Critical Assessment

Legacy code lingers because deletion feels riskier than accretion. The real risk is split ownership and unclear behavior over time.
