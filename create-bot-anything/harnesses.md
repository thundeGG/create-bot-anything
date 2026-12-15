# Per-harness create steps (verified 2026-12-10)

Each section: store, Bot schema, exact create steps, verify. For file- and
 directory-backed harnesses, back up before mutation and use an atomic temp-then-replace
write. Use desktop automation only for genuinely app-internal stores.

---

## FILE-BACKED

### OpenMausBot
- **Store**: `~/.openmausbot/bots.json` — a JSON **list** of bot objects.
- **Schema (min fields that render)**: `id`, `threadId` (both uuid4), `name`, `title`,
  `description`, `soul`, `soulHash` (sha256 of soul), `notifications`, `color`,
  `mascotBody` (`cursor`), `unread`, `modelSelection` `{instanceId:"codex",
  model:"magpie::<model>", effort:"high"}`, `createdAt` (ms), `section`, `cwd`, `tasks:[]`.
- **Model format**: `magpie::auto/claude-sonnet-5-5` (prefix `magpie::`; `auto/...` and
  `magpie/...` pass through, specific `anthropic/magpie-*` ids fall back to sonnet).
- **Create**: read list → append object → atomic write.
- **Verify**: re-read, assert exactly one entry with your `name`.
- **Caveat**: OMS running → its in-memory state overwrites the file. Companion files
  `groups.json`, `section-contexts.json`. It is also a botsync projection.

### DSH
- **Store**: `~/.dsh/bot/state.json` — big JSON; `state["bots"]` is a **dict keyed by id**.
- **Schema**: key = bot id (e.g. `probe-<uuid4>`); value fields: `id`, `name`, `role`,
  `color`, `instructions`, `createdAt` (ms), `createdBy`, `capabilities:[]`, `model`
  (e.g. `auto/claude-sonnet-5-5`), `permission` (`ask`), `effort`, `cwd`, `packs:[]`.
  (Full observed keys also include avatar, appliedModel, appliedEffort, segments,
  sessionId, browserGrants — optional.)
- **Preflight plugin**: before creating a Bot, resolve the selected DSH profile and inspect
  its `package.json`. Require `ds-bot` in `dependencies` and in `dsh.profile.bundles`.
  If either is missing, stop and guide the user to install it for that profile with
  `dsh plugin --profile <name> add ds-bot`; require explicit approval before running the
  install, then re-read `package.json` and verify both entries. Never silently install.
- **Create**: after the plugin Gate passes, load state → `state["bots"][bid] = {...}` → atomic
  write (compact, no indent; file is ~1MB).
- **Verify**: re-read, assert a bots entry has your `name`, and report the plugin package/bundle
  verification.
- **Caveat**: write only when the **DSH app is not running** (botsync says DSH writes need
  the app closed; a running app overwrites). Also a botsync projection.

### Hermes
- **Store**: one directory per Bot at `~/.hermes/profiles/<slug>/`, with `profile.yaml`.
- **Schema (profile.yaml)**: top-level `description`, `description_auto: false`,
  `display_name`; then `ui_meta.hermes-bots` with `title`, `groups:[<SECTION>]`,
  `group:<SECTION>`, `description`, `created` (ms), `custom: true`, `imageKind: photo`,
  `pinned: false`; and `_ui_meta_revisions.hermes-bots: 1`.
- **Create**: `mkdir profiles/<slug>` → write `profile.yaml`.
- **Verify**: file exists and contains `hermes-bots`.
- **Caveat**: botsync writes only the `ui_meta` metadata of EXISTING profiles; the Hermes
  gateway may be running. For a real Bot, Hermes usually also needs the profile wired into
  `config.yaml` — check that for production use (the probe only creates the profile dir).

---

## DIRECTORY-BACKED / GUI-ONLY

Directory-backed harnesses use direct filesystem writes. Shared Computer-Use conventions in
SKILL.md apply only to genuinely app-internal stores; re-query indices each step because they
drift.

### OpenBot  (bundle `app.openbot.desktop`)
Event-sourced `openbot.db`; the GUI create lands in the DB correctly, so DO NOT hand-craft
events (there is no `agent.created` event to replay, and the DB is 500MB+ — writing it is
high-risk). GUI is the safe path.
1. Note current count, then open the new-assistant menu:
   ```
   ORCA computer get-app-state --app app.openbot.desktop --query "新建助手" --json --no-screenshot
   # pop up button 新建助手、频道或文件夹 -> BTN
   ORCA computer click --app app.openbot.desktop --element-index BTN --restore-window --json
   ```
2. The menu opens async; re-query and click the item:
   ```
   ORCA computer get-app-state --app app.openbot.desktop --query "助手" --json --no-screenshot
   # menu item 新建助手 -> ITEM   (click with --restore-window)
   ```
3. Form fields (both settable):
   - `text field (settable) 名称` (defaults to 新助手) → `set-value` your name
   - `text entry area (settable) 这个助手要帮你做什么？` → `click --restore-window` then
     `paste-text --text-stdin` the identity/description
   - `pop up button 助手模型: ...` → optional model pick
   - `button 创建助手` → create (re-query index; pick the short line)
4. **Verify**: query the new name in the UI, AND authoritatively read `openbot.db`:
   ```
   python3 -I -c "import sqlite3,os,json; con=sqlite3.connect('file:'+os.path.expanduser('~/Library/Application Support/OpenBot/openbot.db')+'?mode=ro',uri=True); print(sum(json.loads(a[0]).get('name')=='<NAME>' for a in con.execute('SELECT agent_json FROM projection_agents')))"
   ```

### Orca (directory-backed: `~/.orca/bots/<bot-id-or-slug>/`)
Create the Bot directory directly. Preserve existing files and do not copy `.claude/` runtime
state. Seed requested durable identity in `SOUL.md` and memory in `MEMORY.md`/`memory/`;
write changed files through backup + temp-file-then-atomic-replace, then re-read them. Verify
`bot.json` (when present) and the requested files contain the expected Bot name/id/content.
Treat `CLAUDE.md`, `AGENTS.md`, and `bot.json` as Orca-managed unless the current format
requires creating them and a post-sync re-read confirms persistence. Do not use `orca computer`
for these filesystem-backed operations. A separate canonical memory repo is optional; use
`orca-bot-memory-repo` only when explicitly requested.

### Grok Bot
Electron app; store is in its web layer (`~/Library/Application Support/Grok Bot/` Local
Storage / IndexedDB), no plain bots file. GUI-only like OpenBot. NOTE: as of the probe it
did not appear in `ORCA computer list-apps`, so it may be menu-bar-only or need foregrounding
first; confirm it's an automatable window before driving. Expected flow mirrors OpenBot:
open its new-assistant control, fill name + identity, create, verify.

---

> Tip: validate a new harness path with a disposable probe bot (e.g. `zz-probe-bot`), back
> up the store first (`*.bak-*`), then delete the probe when done.
