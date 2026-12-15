---
name: generalize-upstream-fix
description: Generalize an upstream bug fix to this repo's own code. Use when given an upstream PR or commit and asked whether the same bug class exists locally
---

# Generalize Upstream Fix

## Overview

Extract the bug class from an upstream change, not its specifics. Audit this repo's code for the same shape or similar, and fix only verified instances in our code.

The upstream patch is evidence for the bug class. It is not a change to apply, port, or recreate.

## Scope

In scope: first-party code in this repo that uses, wraps, calls, or tests the library, or independently repeats the same bug pattern.

Out of scope: the library's own implementation, wherever a copy appears in the workspace. This includes dependencies, vendored copies, submodules, sibling checkouts, and generated code. It also includes `node_modules`, `.venv`, `vendor`, and `third_party` when they hold dependency source.

If the upstream patch touches a file, the local copy of that implementation is out of scope for this skill.

Do not edit library source to fix the library locally. The edit is overwritten when the dependency is reinstalled or updated, and the upstream fix already belongs upstream.

The only exception is an explicit user request to backport the patch to a named copy that this repo maintains. Treat that as a separate task, not as generalization.

## Workflow

1. Read upstream

- Fetch the patch (`.patch` URL), not the discussion page.
- Use the patch only to state the bug class in one sentence per fix (e.g. "function value mistaken for state updater", "document-scoped lookup misses shadow trees").
- Do not apply the patch, and do not copy its diff into any local copy of the library.

2. Map to local shapes

- Search only code that is in scope. Apply the Scope exclusions before you enumerate matches.
- Translate each class into code patterns to grep for (types that admit functions, swallowed test assertions, owner-document ID lookups, optional-context fallbacks, expensive calls inside comparators).
- Enumerate every match in scope. Absence of matches is a finding, not a failure.
- An exact match in library source means you found the library. It is not a verified local instance. Note it as out of scope and keep searching our code for analogues, such as our call sites and wrappers.

3. Verify each candidate

- Read each call site and its callers, not snippets.
- A candidate counts only if the defect is in our code. If the defect sits inside the library implementation, the verdict is out of scope.
- Question every assumption (check the helper's real implementation, confirm zero importers before deleting, confirm clean tree before editing).
- A no-change verdict beats a speculative fix (YAGNI).

4. Fix our analogues and validate

- Before editing, confirm each target file is in scope and the fix changes our code rather than reproducing the upstream diff. If no candidate passes, make no edits.
- Smallest diff that removes the defect in our code. Touch only verified paths in scope.
- If the bug exists only in the library itself, do not patch its source. Report the finding, and check whether a fixed version is available to adopt through the manifest and lockfile. Fix a workaround at our call site only when step 3 verifies it.
- Run the repo's gate: lint, type-check, tests.
- Report concisely with `file:line` refs: what was checked in scope, what changed, what was deliberately left alone, and any out of scope matches in library source.
