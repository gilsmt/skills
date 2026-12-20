---
name: zed-workspaces
description: Use when inspecting Zed's local workspace state (open folders, multi-workspace sidebar, window layout, session ids) in its SQLite database.
---

# Zed workspace state

Zed's configuration lives in `~/.config/zed/` (settings, keymap, themes), but
its workspace state lives in SQLite:

```
~/Library/Application Support/Zed/db/0-stable/db.sqlite   # workspaces, panes, editors, threads...
~/Library/Application Support/Zed/db/0-global/db.sqlite    # global/shared state
```

## Reading it safely

The database is live while Zed runs. Copy it with its WAL/SHM sidecars and
query the copy (the WAL holds recent writes):

```sh
ZED="$HOME/Library/Application Support/Zed/db/0-stable"
T="$(mktemp -d)"
cp "$ZED"/db.sqlite* "$T/"
sqlite3 "$T/db.sqlite" ".tables"
```

## Where things are

- `workspaces` table: history of workspaces. Columns include `workspace_id`,
  `paths` (newline-separated folders), `timestamp`, `session_id`, `window_id`.
  It keeps every workspace ever opened, so it is not the list of what is open.
- `kv_store` table: key/value app state. Useful keys: `session_id` (current
  run) and `session_window_stack` (JSON array of window ids, most recent first).
- `scoped_kv_store` table: namespaced key/value state, keyed per window. The
  `multi_workspace_state` namespace holds each window's sidebar JSON
  (`project_groups`, `active_workspace_id`, `sidebar_open`).

## What is open now

The multi-workspace sidebar is the source of truth for open projects:

```sh
WID=$(sqlite3 "$T/db.sqlite" \
  "select json_extract(value, '\$[0]') from kv_store where key = 'session_window_stack';")

sqlite3 "$T/db.sqlite" \
  "select value from scoped_kv_store
   where namespace = 'multi_workspace_state' and key = '$WID';" \
| jq -r '.active_workspace_id, (.project_groups[].path_list.paths)'
```

`active_workspace_id` is a `workspaces.workspace_id`:

```sh
sqlite3 "$T/db.sqlite" \
  "select replace(paths, char(10), ', ') from workspaces where workspace_id = 109;"
```

## Caveats

- Trust `multi_workspace_state` for what is open; `workspaces` is history and
  its `session_id` scoping can under-report.
- Paths may no longer exist (deleted or moved repos).
