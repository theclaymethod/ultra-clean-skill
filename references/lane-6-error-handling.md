# Lane 6: Error Handling and Defensive Fallbacks

## Goal

Remove try/catch blocks and fallback behavior that hide bugs or duplicate boundary protection, while preserving explicit handling for genuinely untrusted input and operational boundaries.

## What to Inspect

- blanket try/catch around local pure logic
- default return values that suppress failures
- fallback branches that duplicate old and new behavior
- swallowed logging-only catches
- retry or recovery code with no clear owner

## Evidence Required Before Changing Code

- identify whether the code is at a trust boundary or an internal invariant boundary
- determine whether the catch adds observability, cleanup, translation, or policy
- confirm whether callers already handle the failure
- confirm whether fallback behavior is still relied on

## High-Confidence Recommendations

- remove catches that only repackage or suppress internal errors
- keep catches that translate external failures into explicit domain errors
- keep cleanup-oriented `finally` or equivalent when resource management requires it
- replace silent fallback values with explicit failure paths where the caller can decide

## Anti-Patterns to Avoid

- deleting boundary validation for untrusted input
- turning controlled operational errors into crashes without checking caller expectations
- keeping "just in case" fallbacks with no owner
- logging and continuing when invariants are broken

## Implementation Workflow

1. classify each defensive block by boundary type
2. keep the blocks that perform translation, cleanup, or security policy
3. remove or simplify internal suppression paths
4. tighten caller contracts if a fallback path disappears
5. validate failure behavior directly

## Validation

- targeted tests for error cases and boundary inputs
- verify logs, exit codes, API responses, and cleanup behavior
- confirm failures surface at the right level

## Critical Assessment

Most defensive clutter is legacy scar tissue. The right standard is not "never catch," but "catch only where ownership of the error is real."
