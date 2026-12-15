---
name: decomposing-systems
description: Macro boundary decision (where should the boundary go?). Use when deciding how to split a feature or domain into modules or reviewing an existing split. Split by likely change and owned invariants, with minimal explicit contracts and acyclic dependencies. For whether a specific new boundary is justified while adding or editing code, use no-over-abstraction.
---

# Decomposing systems

Split by what is likely to change, not by the order in which work happens or by
technical layer. Give each module one hard decision or invariant to hide. Other
modules depend only on a small explicit contract.

## Split by likely change

List the decisions that are hard to make or likely to change. Group the code that
changes for the same reason behind one module, so each change edits one module.

Bad first cuts:

- **Execution steps.** Intake, processing, output, or one module per step in a
  workflow. Steps change together and scatter one decision across all of them.
- **Technical layers.** One module for screens, one for logic, one for storage
  across a whole feature. A change to one capability then travels through every
  layer, and no layer owns a domain decision.

Dependency direction may still be layered. Do not forbid that. Forbid making the
layer the boundary that decides what a module contains.

For example, checkout is a workflow that coordinates modules, not a module itself.
Pricing hides discount, rounding, and tax rules. Changing rounding edits Pricing
only, not checkout, payment, and receipt code. Payments hides provider retry and
idempotency rules so one payment intent is charged once.

## Let each module own its invariants and language

- **Own the data.** Only the owning module creates or changes its state. Others
  act through its contract and never write its stored records directly.
- **Enforce invariants in the owner.** Put the rule where the data lives, once.
  For example, only Billing can decide whether an invoice may be paid, because
  only Billing knows invoice status and totals.
- **Speak one product vocabulary.** Name concepts as the product names them, with
  one name per concept inside the module and in its contract. Synonyms force every
  caller to translate. If an outside system uses different terms, translate at the
  boundary, once.
- **Keep representation private.** Keep stored data and the operations that maintain
  it in the same module. Callers see behavior, not layout.

## Promise only the semantics callers need

Give each module a minimal interface: product vocabulary, inputs, outputs,
errors, and guaranteed invariants.

Do not promise accidental details unless product behavior requires them: storage
format, returned-item order, internal identifiers, encoding, processing order.
Leaving them unspecified lets the module change internals without breaking callers.

If a caller truly needs a detail, such as a required sort order, state it in the
contract and test it. Unspecified behavior that callers happen to rely on becomes
an accidental contract, so remove the reliance or make it explicit.

## Communicate through explicit contracts

Modules talk through that contract: a published command, query, event, API, or module interface.

Never reach into another module's records, entities, helpers, or shared mutable
state. Its owner can then change storage and implementation behind the contract.

If two modules constantly need each other's internals, redraw the boundary or
merge them. Do not paper over it with shared helpers.

## Keep dependencies acyclic and layered

Draw an arrow from each module to every module it imports. The graph must have no
cycles. Higher level policy and orchestration depend on lower, more stable domain
capabilities. Lower modules never depend on higher ones, on screens or delivery
mechanisms, or on a specific outside provider.

A cycle usually means a decision was cut in the wrong place. Move the shared
concept down into a lower module, invert the dependency through a contract owned
by the lower side, or merge the modules.

Test: remove the top module. The lower modules should still form a coherent,
usable whole on their own.

## Quick review

- What likely change stays inside one module?
- Who owns each invariant, and is it enforced in exactly one place?
- What does the contract promise, and what does it leave unspecified?
- Is there any cycle, upward dependency, or reach into another module's internals?

Source: [D. L. Parnas, _On the Criteria To Be Used in Decomposing Systems into Modules_ (1972)](https://dl.acm.org/doi/pdf/10.1145/361598.361623)
