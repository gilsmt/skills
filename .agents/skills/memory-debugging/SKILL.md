---
name: memory-debugging
description: Use when a user reports high memory usage, OOM errors, or wants to capture, compare, or inspect heap snapshots with Chrome DevTools MCP memory tools or analyze them with memlab.
---

# Memory Leak Debugging

This skill provides expert guidance and workflows for finding, diagnosing, and fixing
memory leaks in JavaScript and Node.js applications using Chrome DevTools MCP tools
and memlab.

## Prerequisites

Advanced MCP memory tools (`compare_heapsnapshots`, `get_heapsnapshot_details`, etc.)
are only available when the server is started with the `--memoryDebugging` flag.
First check if these tools are available. If not, try reading the MCP configuration
file to check if the flag is enabled. If unavailable, use the memlab branch in
Workflow 2.

## Core Principles

- **Prefer summarized snapshot analysis:** Do NOT attempt to read raw
  `.heapsnapshot` files directly, as they are extremely large and will consume too
  many tokens. Use Chrome DevTools MCP memory tools when available, otherwise
  memlab, to summarize, compare, and inspect snapshots.
- **Close loaded snapshots:** Heap snapshots can be large. After completing an
  investigation, use `close_heapsnapshot` for each loaded snapshot to release memory
  held by the MCP server.
- **Isolate the Leak:** Determine if the leak is in the browser (client-side) or
  Node.js (server-side).
- **Common Culprits:** Look for detached DOM nodes, unhandled closures, global
  variables, event listeners not being removed, and caches growing unbounded. _Note:
  Detached DOM nodes are sometimes intentional caches; always ask the user before
  nulling them._

## Workflows

### 1. Capturing Snapshots

When investigating a frontend web application memory leak, utilize the
`chrome-devtools-mcp` tools to interact with the application and take snapshots.

- Use page-scoped tools like `click`, `navigate_page`, `fill`, etc. (specifying
  `pageId`) to manipulate the page into the desired state.
- Revert the page back to the original state after interactions to see if memory is
  released.
- Repeat the same user interactions 10 times to amplify the leak.
- Use `take_heapsnapshot` (with `pageId`) to save `.heapsnapshot` files to disk at
  baseline, target (after actions), and final (after reverting actions) states.

### 2. Comparing and Inspecting Snapshots

Choose the analysis backend by tool availability.

#### A. Chrome DevTools MCP memory tools

Use when the memory tools are available, especially in an interactive browser
session.

- Start with `get_heapsnapshot_summary` for each snapshot to confirm that the files
  load and to compare high-level totals.
- Use `compare_heapsnapshots` to compare baseline and target snapshots. Start
  without `classIndex` for the summary diff, then request detailed class diffs
  only for suspicious growth by specifying `classIndex`. Use the summary output
  before drilling into specific node IDs.
- When a class grows unexpectedly, inspect its retaining path before changing code.
  Use `get_heapsnapshot_class_nodes` to list instances of the suspicious class.
  Use `get_heapsnapshot_retainers`, `get_heapsnapshot_retaining_paths`,
  `get_heapsnapshot_dominators`, and `get_heapsnapshot_edges` to understand why
  representative nodes are still reachable.
- Use `get_heapsnapshot_object_details` with a specific `nodeId` for size, type,
  distance, and DOM detachedness. Use `get_heapsnapshot_duplicate_strings` when
  string growth dominates the diff.
- Use categorized filters directly with `get_heapsnapshot_details` or
  `get_heapsnapshot_class_nodes` and `filterName`:
  - `objectsRetainedByDetachedDomNodes`: objects retained by detached DOM elements.
  - `objectsRetainedByEventHandlers`: objects kept alive by unremoved listeners.
  - `objectsRetainedByContexts`: objects trapped in closures or execution contexts.
  - `objectsRetainedByConsole`: objects retained by console logging.

#### B. Memlab

Use when MCP memory tools are unavailable, or when analyzing saved snapshot files
outside an interactive browser session. Once `.heapsnapshot` files exist, use
memlab to automatically find memory leaks.

- Read [references/memlab.md](references/memlab.md) for how to use `memlab` to
  analyze the generated heapsnapshots.
- Do **not** read raw `.heapsnapshot` files using `read_file` or `cat`.

### 3. Identifying the Root Cause

When analysis points into application code, whether through an MCP retaining path
and dominator chain or a memlab trace, identify the root cause in the code.

- Read [references/common-leaks.md](references/common-leaks.md) for examples of
  common memory leaks and how to fix them.

### 4. Fallback: Comparing Snapshots Manually

If neither MCP memory tools nor memlab is available, you MUST use the fallback
script in the references directory to compare two `.heapsnapshot` files and
identify the top growing objects and common leak types.

Run the script using Node.js from this skill's directory:

```bash
node references/compare_snapshots.js <baseline.heapsnapshot> <target.heapsnapshot>
```

The script will analyze and output the top growing objects by size and highlight
the 3 most common types of memory leaks (e.g., Detached DOM nodes, closures,
Contexts) if they are present.

### 5. Close Loaded Snapshots

After the investigation, close every snapshot loaded through MCP with
`close_heapsnapshot` to release memory held by the MCP server. Saved
`.heapsnapshot` files on disk are unaffected.
