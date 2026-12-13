---
name: audit-variable-aliases
description: Find and remove unnecessary variable aliases, especially renamed props, destructured fields, and returned bindings. Use when auditing naming indirection or simplifying aliases without changing scope, types, or API keys.
---

# Audit variable aliases

Remove a rename when both names describe the same value in the same role and
the direct name resolves correctly everywhere. Keep a rename that makes a
real distinction or protects a contract.

1. **Find candidates.** Inspect destructuring (`{ value: localValue }`),
   direct rebinding (`const localValue = value`), and returned or forwarded
   aliases (`return { value: localValue }`). Start with the requested scope
   and trace producers and consumers before broadening it. Search or use an
   AST to collect candidates; neither proves that a rename is safe.
2. **Check role and boundary.** Follow the original key, local binding, and
   outbound key separately. Prefer the original name if it is precise.
   Keep names that distinguish roles such as current vs. next or
   controlled vs. uncontrolled; a local name may also clarify a generic
   SDK field like `data` or provide an uppercase JSX component name.
   Do not rename external props, exports, schema fields, or JSON keys as
   part of this audit. Preserve explicit object keys or export aliases
   where shorthand would change the contract.
3. **Prove the rename by scope.** Use binding-aware rename/references or
   inspect every read and write, including uses in callbacks and nested
   scopes. Check for both directions of capture: an inner binding can
   capture a rewritten reference, and the proposed binding can shadow an
   outer name already used in its scope. Check imports, parameters,
   defaults, nested destructuring, and closures. If there is a real
   collision or the binding cannot be verified, keep the alias. A small
   group of aliases can be simplified together if every original binding
   maps unambiguously to its own final name; verify the final scope as a
   unit. Do not rename unrelated bindings to force a cleanup.
4. **Preserve behavior and verify.** An alias can snapshot a mutable value
   or getter; do not turn one read into repeated or later reads, or change
   a method receiver, default, narrowing, type, or dependency identity.
   Review the diff for mechanical local changes and unchanged public keys.
   Run the project's type check, scoped lint, and relevant tests. Report
   what changed, meaningful aliases kept, and checks not run. Do not
   rewrite unrelated code to make aliases disappear.

**Safe:** `const { label: itemLabel } = item; return { title: itemLabel };`
becomes `const { label } = item; return { title: label };`, provided the
binding check passes. The outgoing key is still `title`.

**Keep:** `const { label: itemLabel } = item;` followed by
`sections.map(({ label }) => itemLabel + label)`. Replacing
`itemLabel` with `label` here would read the section's label twice.
