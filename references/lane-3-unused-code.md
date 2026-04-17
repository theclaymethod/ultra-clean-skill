# Lane 3: Unused Code

## Goal

Remove code only when it is proven unused across compile-time references, runtime wiring, tests, and framework conventions.

## What to Inspect

- `knip` results when available
- unreferenced files, exports, and dependencies
- dead feature flags and unused config keys
- unused fixtures, mocks, helpers, and scripts
- stale package dependencies and scripts

## Evidence Required Before Changing Code

- tool output from `knip` or an equivalent
- code search for direct and indirect usage
- checks for config-driven and string-driven references
- checks for test-only, CLI-only, or framework-convention usage
- confirmation that public packages are not exporting the symbol intentionally

## High-Confidence Recommendations

- delete private unreferenced helpers after verifying no runtime registration uses them
- remove unused exports once imports and barrel behavior are confirmed
- remove stale dependencies with a follow-up install or lockfile validation
- delete old flags after confirming no environment or deployment path still depends on them

## Anti-Patterns to Avoid

- trusting `knip` blindly
- deleting framework entry points because they have no direct importers
- removing public exports from libraries without checking external consumers
- deleting scripts that are used by CI or release automation

## Implementation Workflow

1. run the strongest unused-code tool available
2. classify findings by file, export, dependency, script, and config
3. verify each finding with search and repo conventions
4. batch-delete only clearly safe items
5. rerun the tool and validation after each batch

## Validation

- rerun `knip` or equivalent
- run install validation if dependencies changed
- run tests, typecheck, and build where applicable

## Critical Assessment

Unused-code cleanup fails when agents confuse "not imported" with "not used." Modern codebases hide usage in config, reflection, framework conventions, and external consumers.
