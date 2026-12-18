# machin-tasks

A get-things-done task list for [machin-365](https://github.com/javimosch/machin-365)
— offline-first, native, single binary. Part of the Machin desktop ecosystem.

- Two data backends, picked automatically at launch (sticky for the session):
  - **local bkn** (preferred): the suite-managed bkn at
    `$MACHIN_365_HOME/config.json` (default
    `~/.local/share/machin-365/config.json`) → `local_port`/`local_token`,
    collection `m365/tasks`. `machin-365 run` auto-starts the service;
    changes made by `machin-365 sync` appear within ~5s. Every write stamps
    `_mtime` for
    last-writer-wins sync.
  - **SQLite fallback**: `$MDK_TASKS_DB` >
    `$MACHIN_365_HOME/data/tasks/tasks.db` > `~/.local/share/mdk-tasks/tasks.db`
    — used when no bkn endpoint is configured or reachable.
- Force a backend with `MDK_TASKS_BACKEND=bkn|sqlite`, or point at any bkn
  with `MDK_TASKS_BKN_URL` + `MDK_TASKS_BKN_TOKEN`.
- Deletes propagate through suite sync via `sync/tombstones` markers
  (written before the DELETE) — a task deleted locally stays deleted on
  synced devices.
- Add (Enter or button), toggle done, delete, filter Active/Done/All

## CLI (agent-first)

The same binary is the desktop app (no args) and a spec-conformant CLI
(any verb) — verbs run before SDL initializes, so they work headless:

```sh
machin-tasks list [--active|--done] [--text]
machin-tasks add "<title>"
machin-tasks done <id> | undone <id> | toggle <id>
machin-tasks rm <id>
machin-tasks guide          # the embedded mental model (JSON or --human)
machin-tasks help-json      # machine-readable command catalog
```

JSON on stdout, typed errors, semantic exit codes
([cli-specs](https://cli-specs.intrane.fr/), conformance 19/19). The CLI and
the GUI share one store: a task added by either appears in the other within
its poll cycle.

## Build

Requires a [machin-desktop](https://github.com/javimosch/machin-desktop)
checkout (framework + SDL3/OpenGL host + `mdk` tool) and `machin` >= v0.141.0
on PATH — the framework uses `poke_i64` (javimosch/machin#680), and
`build.sh` checks the version up front with an upgrade hint:

```sh
git clone https://github.com/javimosch/machin-tasks
cd machin-tasks && ./build.sh        # → build/machin-tasks (~2.6 MB)
```

`MDK_DESKTOP=/path/to/machin-desktop` overrides the default `~/ai/machin-desktop`.

## Develop

```sh
~/ai/machin-desktop/mdk dev app/      # hot reload, state kept across edits
~/ai/machin-desktop/mdk shot app/ out.ppm   # render frames to a screenshot
~/ai/machin-desktop/mdk check app/    # typecheck only
```

## License

MIT
