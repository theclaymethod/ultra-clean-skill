# Baseline

Build a baseline before any cleanup edits.

## Inventory

- Detect languages, packages, apps, workspaces, and build systems.
- Find the strongest validation commands already used by the repo.
- Separate source, generated, vendor, dist, snapshots, fixtures, and test data.
- Identify public and semi-public interfaces:
  - exported packages
  - CLI commands
  - HTTP handlers
  - RPC contracts
  - config-driven registries
  - persistence schemas

## Tool Discovery

Prefer repo-native tooling first. Use the strongest available combination:

- tests
- typecheck
- lint
- build
- package boundary checks
- architecture checks

Useful targeted tools when present:

- `knip` for unused files, exports, and dependencies
- `madge` for circular dependencies
- `tsc --noEmit` or language equivalent for contract changes
- `eslint` or language equivalent for unsafe patterns

Tool output is a lead, not a verdict. Always confirm with code search and runtime entry points.

## Safety Gates

Check these before removing or moving code:

- dynamic imports
- reflection or registry lookups
- framework conventions
- environment-specific wiring
- test-only imports that still matter
- backwards-compatibility promises in public packages
- serialization boundaries and stored data

## High-Confidence Change Criteria

Treat a change as high confidence only when:

- the affected path is understood
- the usage graph has been checked
- the intended validation command is known
- the change reduces complexity without changing intended behavior

If any of those are missing, keep the recommendation in the report and stop short of implementation.
