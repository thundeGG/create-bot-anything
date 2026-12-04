---
name: create-bot-anything
description: >-
  Create a Bot in ANY bot harness on this machine — OpenBot, Orca, DSH, Hermes,
  OpenMausBot, Grok Bot — and share one Bot's identity/skills/memory across harnesses.
  Use when the user asks to create/add a Bot, batch-create Bots, migrate Bots between
  harnesses, or keep the same Bot's info consistent across several harnesses. Harnesses
  split into two kinds: FILE-BACKED (write a JSON/YAML store directly) and GUI-ONLY (drive
  the app window with `orca computer` Computer Use). The cross-harness shared layer is a
  per-Bot memory repo plus the roster map. Not for editing a Bot's business code.
---

# Create a Bot in any harness

A "Bot" (a.k.a. agent / assistant / 助手) is created differently per harness, but the goal
is uniform: name + identity + model, then make the Bot's identity/skills/memory reusable
across harnesses. This skill gives one framework and a per-harness appendix with the exact,
verified steps.

## Harness taxonomy (decide the path by this)

Two kinds. Check which one the target harness is, then use that path.

- **FILE-BACKED** — the Bot list is a plain JSON/YAML file you can write and verify.
  Write it directly (back up first, atomic replace, re-read to verify). Caveat: several of
  these are **downstream projections** synced from OpenBot by `openbot-botsync.py` — a
  direct write persists but the next botsync run (and, for a running app, its in-memory
  state) can overwrite it. Close the app first for a durable write, or accept it as a probe.
  - **OpenMausBot** — `~/.openmausbot/bots.json` (a JSON list)
  - **DSH** — `~/.dsh/bot/state.json` (`bots` is a dict keyed by id)
  - **Hermes** — `~/.hermes/profiles/<slug>/profile.yaml` (`ui_meta.hermes-bots`)
- **GUI-ONLY** — the Bot lives in the app's internal store (Electron LevelDB/IndexedDB or an
  event-sourced SQLite DB). There is **no safe file/CLI write**; drive the app's new-bot
  dialog with `orca computer` Computer Use (`orca` drives ANY app by bundle id, not just
  Orca). See the Computer-Use conventions below.
  - **OpenBot** — bundle `app.openbot.desktop` (event-sourced `openbot.db`; GUI write lands
    in the DB correctly — do NOT hand-craft events)
  - **Orca** — bundle `com.stablyai.orca`
  - **Grok Bot** — Electron app (`~/Library/Application Support/Grok Bot/`, web-layer store)

**Source-of-truth note.** Some setups designate one harness as the single source of truth
and run a sync script (e.g. a `botsync`) that projects it into the others; a shared roster
map (e.g. `~/.dsh/bot/memory/roster.json`) records the per-harness ids. Where that holds
(on the author's machine, OpenBot is the source and botsync projects into DSH/Hermes/OMS),
the clean path for a *durable production* Bot is: create it in the source harness → run the
sync. Direct per-harness writes are for when you explicitly want them (e.g.
probing/validating a path) and don't care about the sync overwriting them later.

## Cross-harness shared identity/skills/memory

Keep one logical Bot's durable info in a **per-Bot git repo** (see the
`orca-bot-memory-repo` skill): `<BASE>/<botName>/` with `identity.md` (who it is / soul),
`skills.md` (shared working rules), `MEMORY.md` (index) + `notes/`. Every harness that
supports a run target / cwd points at this one repo, so the Bot reads the same identity and
memory no matter which harness runs it. This is also the fix for GUI harnesses whose
identity field is write-once (e.g. Orca) — edit the repo, not the GUI.

The machine's existing shared map is `~/.dsh/bot/memory/roster.json`: one entry per logical
Bot mapping its name to each harness's id (`dshBotId`, `hermes` slug, `openbot` agent id,
`openmausbotBotId`) and the canonical memory `dir`. Read it to resolve "the same Bot" across
harnesses; its note: "Same Bot = same memory … every harness resolves the Bot name here."

## Universal workflow

1. **Resolve the target harness** and classify it (file-backed vs GUI-only) from the table.
2. **Back up** the store (file-backed) or note the current Bot count (GUI).
3. **Create**: write the file entry, or drive the new-bot dialog.
4. **Verify**: re-read the file and assert the new Bot is present; or confirm the sidebar
   count +1 / query the new Bot by name. For OpenBot, you can also confirm authoritatively
   by reading `openbot.db` `projection_agents` (read-only).
5. **Bind the shared memory repo** as the run target (file-backed: set `cwd`; GUI: see
   `orca-bot-memory-repo` for same-name auto-association).
6. **Record** the created Bot's per-harness id into `roster.json` (or a run log) so the same
   Bot is resolvable later.

## Computer-Use conventions (GUI-only harnesses)

`ORCA` = the resolved Orca executable (it drives other apps too). Pass `--app <bundleId>`.

- Warn the user first: the target app comes to the FRONT and takes keyboard/pointer (~1 min);
  ask them not to touch input until done.
- `--restore-window` (foreground) is required on macOS for menu opens and button clicks;
  background clicks are refused with `background_unavailable`.
- **get-app-state returns plain text, not a node tree.** State is at
  `result.snapshot.treeText` as a STRING of lines `<index> <role> <name>`. Parse by matching
  the leading integer (strip TAB indentation first: `^\s*(\d+)\s`); skip header/status lines
  with no leading integer (`App=...`, `Window: ...`, `N of M elements match "..."`, focus
  line). `result.snapshot` also has `focusedElementId`, `elementCount`, `window`.
- **Index drift**: query with `get-app-state --query "<label>"` and act on the returned
  index IMMEDIATELY; never reuse an index across reads. When the automating agent's own chat
  is in the same window, ignore long transcript-echo lines; pick the SHORT control line.
- **Settable vs rich field**: a plain `text field (settable)` accepts `set-value`; a
  `text entry area` often rejects it (`value_not_settable`) — `click --restore-window` to
  focus, then `paste-text --text-stdin`. Verify via `value` / `focusedText`.
- **Dismiss a wrong overlay** with `ORCA computer press-key` (Escape) — there is no `key`
  subcommand. Re-query to confirm it's gone before the next action.
- **JSON control chars**: save `--json` output to a file and parse with Python
  `json.load(f, strict=False)`.

## Per-harness appendix

See `harnesses.md` in this skill directory for the exact, verified create steps and store
schemas for each of the six harnesses (field names, file shapes, GUI element labels).
