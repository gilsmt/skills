---
name: no-over-abstraction
description: Micro boundary decision (should I add a boundary?). Use when adding or modifying code and deciding whether to introduce a function, constant, hook, component, file, or layer, or when reviewing a proposed extraction. Default to inline, collocated code. For where boundaries should go when splitting a feature or domain into modules, use decomposing-systems.
---

# Do not over-abstract

<!-- Based on https://ondrejvelisek.github.io/the-cost-of-abstraction-for-humans-and-ai-agents -->

Every abstraction is a boundary the reader must jump across. For an agent, a jump into another file is a round trip and a first read of new tokens; that, not the amount of code, is the bill. Measured: up to 5x on a one-value change, about 30% over a normal mix of work. Abstractions inside one file are nearly free for agents but still cost humans. Abstractions across files cost both.

## Abstraction hides knowledge; indirection only moves it

Extracting code is only indirection until its contract lets callers stop knowing its internals. Both add a boundary to jump across. Only abstraction pays for the jump.

- **Indirection:** code is moved or renamed, but the caller must still open it to learn its behavior, mutations, preconditions, or edge cases. You learn a second name and save no knowledge: `createUser(name, email, age)` returning an object literal, `STATUS_TO_TYPE[status]`, a wrapper that only forwards props.
- **Abstraction:** a decision, invariant, or messy detail is hidden behind a contract the caller can use safely without reading the implementation: `useAuth()` hiding token refresh and expiry, `inTransaction()` hiding rollback and savepoints. Inlining it would force each caller to relearn and repeat that detail.

Test: mentally inline it. If the caller must know no more than before, it was indirection. If inlining forces the caller to handle a decision or invariant, it was abstraction.

## Default: inline

Add a function, constant, hook, component, class, file or layer only if at least one holds:

- It hides non-trivial logic or an invariant the caller should not have to read.
- It is used in three or more places with identical intent. Two is not enough.
- A likely change would otherwise force lockstep edits across files that must stay in sync.
- It names a well-known concept or shared domain policy (`PI`, `HTTP_UNAUTHORIZED`, `MAX_RETRIES`), not an incidental value.

Otherwise inline it. When unsure, inline it. Duplication is cheaper than the wrong abstraction. Abstraction is fine; put boundaries only where they pay for themselves.

## Collocate

Default to one file per feature or component, not per function and not per layer. Avoid internal barrel `index.ts` re-exports and per-feature `types/` `constants/` `hooks/` `utils/` splits; reserve `index.ts` for real package or module entrypoints (or existing repo conventions). When a file grows too large, split it vertically by sub-feature or component, not by layer.

## Types, not indirection, for values

Prefer inline literals constrained by tight types (literal unions, discriminated unions, enums) over trivial wrappers or incidental constants: `const user: User = { name, email, age }`, not a pass-through `createUser(name, email, age)`; `variant="outline"` inline, not `const VARIANT = "outline"` reused twice. Extract a factory or constant only when it enforces an invariant, supplies non-trivial defaults, or names a shared policy.

## A new feature is a new file, not a new table entry

Add it as its own file next to similar ones. Do not create a data table, config list, generic factory or base class that generates features from entries just to hold the first or second one. If such a table (or a shared token) already exists, add your entry there; do not bypass it with a one-off.

## Components

Default to writing small static JSX out directly instead of `array.map` over an inline config array, especially when items differ or may diverge; use a data list and `.map` when rendering many uniform items with shared markup or wiring (such as a long nav or settings list) or when the list data is also used elsewhere. Default to reading context in the deepest component scoped to it instead of prop-drilling through intermediates, except in generic or pure reusable components that should stay decoupled from specific context. Prefer hooks over HOCs. Avoid primitive stacks (`Box` → `Stack` → `BaseButton` → `Button`), slot-based compound components for one or two fixed layouts, or wrappers that only forward fixed props, unless the codebase already uses them.

## Naming

Avoid layers that only rename (`STATUS_TO_TYPE[status]`). Default to reusing the names of the library, API, or backend you consume, even when they are slightly off, to keep one vocabulary instead of two; translate only once at an explicit integration boundary when external or legacy names genuinely clash with the codebase's domain vocabulary (see `decomposing-systems`) or to clarify generic names like `data`. When you do abstract, name the file after the concern it owns. Good file names are the one abstraction that measurably helps agents find things.

## When editing existing code

Change the existing layer; never add a new one on top because the old one is unfamiliar. Never refactor toward abstraction unasked. Never extract helpers, constants or components from code you were not asked to touch. On meeting a wrong abstraction, prefer inlining it back into its callers over extending it. Removing a feature: delete every type, handler, token or layer left with no other user. Nothing "for future flexibility" or speculative abstraction; wait for the third concrete case before extracting for reuse.
