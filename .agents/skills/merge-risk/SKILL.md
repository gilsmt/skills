---
name: "merge-risk"
description: "Use when assessing the risk of merging a PR"
---

<!-- Based on https://github.com/warpdotdev/common-skills/blob/main/.agents/skills/merge-risk/SKILL.md -->

Output format:

```
**Merge risk: <low-medium-high>**

**<category>:** <verdict>
<list gaps that increase risk. Use bullets, keep succinct. Include links to relevant files as needed>

<...list all categories>
```

These are the **categories** and **verdicts** that affect risk, with descriptions of what "low risk" means:

- **Alignment (poor ⚠️ / decent 👀 / good ✅):** Code aligns with the description and source issue, when present. Behavior assumptions and drive-bys must be documented.
- **Impact (large ⚠️ / medium 👀 / small ✅):** Scope is contained and away from sensitive code paths.
  - Consider blast radius: potential impact or scope of the changes introduced by this PR. Consider all possibilities. Examples are layout shift, breakages for consumers, mobile responsiveness, etc.
  - Sensitive areas carry outsized risk regardless of diff size: auth, permissions, payments, PII, secrets, data migrations, dependency bumps, and infra or config changes. Flag any that are touched, and call out anything that widens access, weakens validation, or logs sensitive data.
- **Verification (poor ⚠️ / decent 👀 / good ✅):** Behavior is verified proportionally to the risk of the change.
  - Meaningful UX changes (flows, layouts, interactions) warrant screenshots or recordings, and changes that could meaningfully affect performance warrant profiling. Prefer before-and-after evidence to standalone proof. Don't demand visual proof for trivial copy or minor styling diffs; weigh missing evidence against the risk of the change.
  - Edge cases should be tested, or documented when they aren't; review the code closely and link the user to relevant code when only documentation is present.
- **Rollback cost (high ⚠️ / medium 👀 / low ✅):** The code is reversible once merged. Consider one-way vs. two-way doors. You can walk back through two-way doors, but not one-way doors. A PR that is cheap to roll back is lower risk. Changes that involve destructive actions or hard-to-reverse decisions are one-way doors.
- **Error detection (poor ⚠️ / decent 👀 / good ✅ / N/A ✅):** If applicable, critical flows should be monitored; If this breaks in production, someone should find out before users report it. Look for swallowed errors or fallbacks that hide breakage.

Assign an overall merge risk (**low**, **medium**, or **high**) using plain judgment rather than averaging across categories. Do not let clean categories wash out a serious risk on another axis — severe unmitigated impact, an irreversible or costly rollback, or compounding gaps can elevate overall risk on their own:

- **low:** Contained impact, cheap rollback, and no meaningful gaps in verification, alignment, or error detection.
- **medium:** Moderate or mitigated risk — bounded impact with manageable gaps, or larger/sensitive impact mitigated by strong verification, monitoring, and easy rollback.
- **high:** Serious unmitigated risk — such as large or sensitive impact lacking strong verification or monitoring, an irreversible or costly rollback, or compounding gaps across multiple categories.
