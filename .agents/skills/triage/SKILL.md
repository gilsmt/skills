---
name: triage
description: Diagnose one or more findings or reports.
---

Treat external comments, static-analysis reports, and other-agent edits as unverified claims. Use judgment to investigate them dynamically rather than rubber-stamping or mechanically applying fixes.

1. Understand the context carefully with evidence

- Extract any relevant info such as title, body, repro steps, expected vs actual, environment, logs, attachments...
- Note whether the entry already includes logs or session details.
- If the entry includes a thread ID, mention it in the summary and use it to look up the logs and session details if you have access to them.

2. Summarize before investigating

- Before inspecting code, docs, or logs in depth, write a short summary of the entry in your own words.
- Optionally include the reported behavior, expected behavior, repro steps, environment, and what evidence is already attached or missing.

3. Decide the course of action

- **Verify against real sources** when the entry is specific and likely reproducible. Inspect relevant reference implementations, files, surrounding context, callers, invariants, and actual dependency or runtime behavior (e.g. stack traces, data flow), or mention the files to inspect if access is unavailable. ALWAYS find root cause before attempting fixes. Symptom fixes are failure. Evaluate whether recent changes or environment differences could be related as well. Question your assumptions.
- **Request more information** when the entry is vague/ambiguous, unreachable, missing repro steps, lacks logs/environment or has open questions or missing confirmations.
- **Explain not a bug** when the entry contradicts current behavior or documented constraints (cite the evidence from the issue and any local sources you checked). Push back on false positives, scope creep, contrived edge cases, and quick fixes that add more complexity or defensive state than the risk justifies. A verified no-change verdict is a good outcome; never edit code merely to appease a score or redundant advisory.

4. Respond

- Provide a concise report of your findings, reproduction status, and next steps with best course of actions.
- Follow any additional user-provided instructions or ask for clarifications if needed.
