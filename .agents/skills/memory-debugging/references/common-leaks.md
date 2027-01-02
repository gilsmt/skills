# Common Memory Leaks

When a retainer trace from memlab or a retaining path from Chrome DevTools MCP points into application code, look for these common patterns:

## 1. Uncleared Event Listeners

Event listeners attached to global objects (like `window` or `document`) or long-living objects prevent garbage collection of the objects referenced in their callbacks.

**Fix:** Always call `removeEventListener` when a component unmounts or the listener is no longer needed. Apply the same lifetime discipline to any subscription, not only DOM listeners:

- One-shot handlers should deregister themselves after they fire once, instead of staying registered until teardown.
- A method called repeatedly must not add another subscription to a long-lived owner on every call. Replace the previous subscription so at most one stays active, or return a dispose/unsubscribe handle per call for the caller to own.
- Subscriptions tied to a factory-made, pooled, or otherwise short-lived object belong to that object. Dispose them when the object is disposed or discarded, not when the pool or other long-lived owner is torn down.

## 2. Detached DOM Nodes

A DOM node is removed from the document tree but is still referenced by a JavaScript variable. While detachedness is a good signal for a memory leak, it's not always a bug. For example, websites sometimes intentionally cache detached navigation trees.

**Fix:** Signal the detached nodes to the user first. **Ask the user first** before nulling the references or changing the code, as the detached nodes might be part of an intentional cache. If confirmed as a leak, ensure variables holding DOM references are set to `null` when the node is removed, or limit their scope.

## 3. Unintentional Global Variables

Variables declared without `var`, `let`, or `const` (in non-strict mode) or explicitly attached to `window` remain in memory forever.

**Fix:** Use strict mode, properly declare variables, and avoid global state.

## 4. Closures

Closures can unintentionally keep references to large objects in their outer scope.

**Fix:** Nullify large objects when they are no longer needed, or refactor the closure to not capture unnecessary variables.

## 5. Unbounded Caches or Arrays

Data structures used for caching (like objects, Arrays, or Maps) that grow without limits.

**Fix:** Implement caching limits, use LRU caches, or use `WeakMap`/`WeakSet` for data associated with object lifecycles.

## Verify the fix

Repeat the create/use/dispose cycle (or the suspect interaction) several times in a test or measurement and assert that listener/subscription counts and retained object counts stay stable instead of growing with each cycle. A count that grows linearly with usage is a leak even when a single pass looks clean.
