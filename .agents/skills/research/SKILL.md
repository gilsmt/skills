---
name: research
description: Delegate noisy investigation to subagents so your context stays clean, then work from the distilled answer. Use when answering a question would require reading many files, long logs, large diffs, or a wide codebase survey.
---

# Research

<!-- Based on https://github.com/warpdotdev/common-skills/blob/main/.agents/skills/research/SKILL.md -->

Delegate the *work of finding the answer* to a subagent, so the byproducts — file
contents, log noise, dead-end reads — never enter your context. You get back a
distilled answer plus the evidence that supports it, and stay sharp for the
actual task.

## The rule

Delegate when **the cost of producing the answer is far greater than the answer
itself**. Context is the scarce resource: reading twenty files to learn that
three matter pollutes every later decision.

## Delegate

- You need to read many files to find the few that are relevant.
- You need to extract a failure from long test output, CI logs, or stack traces.
- You need to survey how a pattern, API, or symbol is used across the repo.
- You need to read and summarize a large diff or PR.
- The question splits into independent sub-parts that can run in parallel.

## Do it yourself

- Two or three files you already know you need.
- A single grep or one-line lookup.
- Anything where you need the raw material for your next step. If you are about
  to *edit* the files you would be reading, delegation just makes you read them
  twice.

The cost of a subagent is real (latency and tokens). The test is always: does
the noise avoided outweigh that cost?

## Brief the subagent

It starts blank and does not share your intent, so spell it out:

- The exact question to answer.
- Where to look: repo path, branch, suspected files or symbols.
- That it is **read-only**: investigate and report, do not modify files.
- What to return: the direct answer, the key evidence (exact file paths and
  symbols, e.g. `src/session.rs:142`, `fn reconnect`), and anything surprising
  or unknown.
- Signal, not transcript. A bloated report wastes the context you delegated to
  save. If it comes back bloated, send a focused follow-up to the same subagent
  asking it to tighten the answer.

## Single vs. parallel

Default to one subagent. Spawn several in parallel only when the parts are
genuinely independent and need not share intermediate findings ("how does auth
work" and "how does billing work"). Do not fragment one coherent question
artificially.

## After the answer

Work from the distilled result. If you later need the underlying files to make
edits, read them directly at that point — now you know which ones matter, so
you read three files instead of twenty.

## Without subagents

If the harness has none, keep the same discipline inline: locate before reading
(grep first, read narrow ranges), and write down the findings as you go so the
noise does not accumulate.
