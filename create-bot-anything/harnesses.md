# Per-harness create steps (verified 2026-12-04)

Each section: store, Bot schema, exact create steps, verify. `ORCA` = resolved Orca
executable (drives any app via `--app <bundleId>`). Back up before any file write; use an
atomic temp-then-replace write.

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
- **Create**: load state → `state["bots"][bid] = {...}` → atomic write (compact, no indent;
  file is ~1MB).
- **Verify**: re-read, assert a bots entry has your `name`.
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

## GUI-ONLY

Shared Computer-Use conventions are in SKILL.md. Steps below are the verified element
labels; re-query indices each step (they drift).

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

### Orca  (bundle `com.stablyai.orca`)
Dialog `新建 bot 或群组` → `新建 bot`; fields `text field 名称` (set-value),
`text entry area 身份` (click + paste-text), `button 创建`. Identity is **write-once** (no
post-creation edit surface) — seed the memory repo instead. Verify sidebar count +1
(`折叠 Bots，N 个 bot`). **Full step-by-step + gotchas: see `orca.md` in this skill dir.**
Run-target auto-association: the `orca-bot-memory-repo` skill.

### Grok Bot
Electron app; store is in its web layer (`~/Library/Application Support/Grok Bot/` Local
Storage / IndexedDB), no plain bots file. GUI-only like Orca/OpenBot. NOTE: as of the probe
it did not appear in `ORCA computer list-apps`, so it may be menu-bar-only or need
foregrounding first; confirm it's an automatable window before driving. Expected flow
mirrors OpenBot/Orca: open its new-assistant control, fill name + identity, create, verify.

---

> Tip: validate a new harness path with a disposable probe bot (e.g. `zz-probe-bot`), back
> up the store first (`*.bak-*`), then delete the probe when done.
