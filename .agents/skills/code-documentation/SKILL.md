---
name: code-documentation
description: On writing code comments and documentation for functions and modules. Run this before adding or editing any comment. The default is no comment.
---

The default is no comment. Before writing a comment, or reviewing one, mentally delete it: if a reader at HEAD would not lose something the code cannot say, omit or remove it. Accuracy alone never justifies a comment.

- **Why, not what:** The code shows what it does. Explain only why it exists, why it works this way, or what could go wrong when the code cannot show it.
- **Design choices:** When choosing between reasonable alternatives, state the reason in a sentence (e.g. "Package X uses functional options Y rather than a config struct because Z" or "Returns X rather than failing on Y because Z").
- **What not to do:** Warn against common mistakes when misuse is easy and costly.
- **Depth matches complexity:** A simple getter needs at most one line. A distributed algorithm may need multiple.

## Boundaries and truth

- **Verified facts only:** State only facts verified in the code or repo. Never invent a performance, security, or compatibility rationale, and never document intended behavior as if it already exists.
- **Present state, no history:** Never log change history or chat context: no "previously did X, now does Y", "per <task/PR>", "changed because…", or "AI:"/"agent:" notes.
- **Preserve earned comments on refactor:** When refactoring or moving code, keep existing comments unless the change explicitly makes them obsolete, especially any _why_ the code cannot convey (contextual URLs, bugs, tickets, specs, RFCs, ADRs, TODOs/FIXMEs, compatibility).

## Style

Use mostly ASD-STE100 Simplified Technical English: active voice, simple tenses, single-meaning sentences, and consistent terms. Avoid redundant, dense, jargon-heavy, or ambiguous prose.

No em-dash (—) or double hyphens (--). Avoid any two-part phrase joined by a dash, like `# do the thing — it's faster`. Use a connective instead ("because", "so that", "which means", "to avoid").

- ❌ `# batch here — avoids N+1`
- ✅ `# batch here to avoid an N+1 against module_organizationmembership`

Before commenting, try in order: (1) a better name, (2) a smaller function, (3) a type, (4) a test or assertion. Comment only when none of those can carry the meaning.
