# Orca — full GUI create flow (sub-doc of create-bot-anything)

> Detailed, verified steps for the Orca harness. The parent skill (SKILL.md) and
> harnesses.md summarize it; this file is the complete reference. NOTE: Orca identity is
> write-once — seed the bot's run-target memory repo (orca-bot-memory-repo skill) and edit
> that repo to change identity later; there is no post-creation identity edit surface.

# Create an Orca Bot (GUI automation)

Creates a Bot inside the **Orca desktop app** by automating its "新建 bot" dialog. Orca's
Bots live in the app's internal store; there is **no CLI/file batch API**, so GUI
automation is the only programmatic path. This skill encodes a flow verified to work
despite several Orca-specific traps (see Gotchas).

## Preconditions

- Orca app running: bundle id `com.stablyai.orca`. Confirm with
  `ORCA computer list-apps --json` (ORCA = the executable resolved per the orca-cli /
  orca-computer-use stub; on this machine `/Applications/Orca.app/Contents/Resources/bin/orca`).
- The sidebar shows a **Bots** section with a **新建 bot 或群组** pop-up button.
- macOS: opening the menu and clicking buttons needs `--restore-window` (foreground).
  **Tell the user first** that Orca will come to the front and take keyboard/pointer during
  creation; ask them not to touch input until done.

## Gotchas (why the naive approach fails)

1. **Index drift from the chat transcript.** If the automating agent's own conversation is
   in the same Orca window, every message/read renumbers elements, and the dialog's field
   indexes collide with transcript-text lines. **Mitigation:** before each action, run
   `get-app-state --query "<label>"` and act on the returned index *immediately* — never
   reuse an index across reads. When picking the 创建 button, ignore lines that are long
   transcript echoes; the real control is a short `button 创建` line.
2. **身份 is a rich text area.** It rejects `set-value` and `type-text --element-index`
   with `value_not_settable`. **Mitigation:** `click --restore-window` to focus it, then
   `paste-text --text-stdin` (verifies `focusedText`). 名称 is a plain `text field` and
   does accept `set-value` (verifies `value`).
3. **Popup menu needs foreground.** A background click on 新建 bot 或群组 is refused with
   `background_unavailable`. Use `--restore-window`.
4. **JSON control chars.** Orca `--json` output can contain raw control characters that
   break strict JSON parsers. Parse with Python `json.load(f, strict=False)` (save output
   to a file first), not a strict one-liner. This applies to the outer `--json` envelope.
5. **get-app-state returns plain text, not a node tree.** `get-app-state --json` puts the
   UI state at `result.snapshot.treeText` as a STRING of lines, each `<index> <role>
   <name>` (e.g. `31 button (expanded) 折叠 Bots，12 个 bot...`). Parse by splitting into
   lines and matching the leading integer as the element index — NOT by walking a nested
   JSON tree. Two traps: (a) lines are indented with TAB characters for tree depth, so the
   integer is not at column 0 — match `^\s*(\d+)\s` after stripping leading tabs; (b)
   treeText also carries non-element header/status lines with no leading integer (e.g.
   `App=com.stablyai.orca (pid ...)`, `Window: "Orca", App: Orca.`, a `N of M elements
   match "..."` summary, and a focus line) — skip these. `result.snapshot` also exposes
   `focusedElementId`, `elementCount`, and `window` geometry.
6. **Dismiss a wrong overlay with `press-key`, not `key`.** There is no `orca computer key`
   subcommand and no `--keys` flag. Send Escape with `ORCA computer press-key` (its help:
   "Press a single key such as Return or Escape"). Verify the overlay is gone with a fresh
   `get-app-state` before the next action.

## Per-bot workflow (run for each bot)

Substitute `ORCA`, `<NAME>`, `<IDENTITY>`. Save each command's `--json` to a temp file and
parse with `strict=False`. After each step, read `ok` and the action `verification`.

1. **Open the menu** — query the button, click it (foreground), grab the menu item:
   ```
   ORCA computer get-app-state --app com.stablyai.orca --query "新建 bot 或群组" --json --no-screenshot
   # take the `pop up button 新建 bot 或群组` index -> BTN
   ORCA computer click --app com.stablyai.orca --element-index BTN --restore-window --json
   # in the returned tree, take the `menu item 新建 bot` index -> ITEM
   ```
2. **Open the form:**
   ```
   ORCA computer click --app com.stablyai.orca --element-index ITEM --restore-window --json
   ```
   The form has: `text field 名称`, `text entry area 身份` (placeholder 它是谁，负责做什么),
   `button 浏览运行目标` (optional repo/cwd, opens a file picker — skip unless needed),
   `pop up button 选择智能体` (default 聊天默认), `button 模板`, `button 创建`.
3. **Set 名称** (set-value works, verifies `value`):
   ```
   ORCA computer get-app-state --app com.stablyai.orca --query "名称" --json --no-screenshot   # -> NAMEIDX (text field)
   ORCA computer set-value --app com.stablyai.orca --element-index NAMEIDX --value "<NAME>" --json
   ```
4. **Set 身份** (focus then paste; verifies `focusedText`):
   ```
   ORCA computer get-app-state --app com.stablyai.orca --query "身份" --json --no-screenshot   # -> IDIDX (text entry area)
   ORCA computer click --app com.stablyai.orca --element-index IDIDX --restore-window --json
   printf '%s' "<IDENTITY>" | ORCA computer paste-text --app com.stablyai.orca --text-stdin --json
   ```
5. **(Optional) run target** — only if binding a repo now. `浏览运行目标` opens a native
   folder picker (another dialog to automate). Prefer leaving it empty and binding the
   repo per-session later; the field is optional.
6. **Create** — query 创建, pick the SHORT `button 创建` line (not transcript echoes):
   ```
   ORCA computer get-app-state --app com.stablyai.orca --query "创建" --json --no-screenshot   # -> CREATEIDX
   ORCA computer click --app com.stablyai.orca --element-index CREATEIDX --restore-window --json
   ```
7. **Verify** — the sidebar bot count must increase by 1:
   ```
   ORCA computer get-app-state --app com.stablyai.orca --query "折叠 Bots" --json --no-screenshot
   # expect "折叠 Bots，N 个 bot..." with N one higher than before
   ```
   If the count did not change, the dialog was likely dismissed by a stray click on a
   transcript line — redo from step 1.

## Batch creation

Read the current bot count once, then loop the per-bot workflow, asserting +1 each time.
Report running total to the user. Keep the bot specs (name + identity, optional repo and
agent type) in a list the caller supplies; this skill does not decide the roster.

## Running the app's own agent per bot

Orca's Bot dialog sets name/identity/agent-type but not a git checkout. To bind a bot to a
repo and run an agent in it, use the **orca-cli** skill (`repo add`, `worktree create
--agent`, `agent launch`) after the bot exists, or set 运行目标 in the dialog.

## Identity is write-once — the memory repo is the editable layer

Orca bots have **no post-creation identity/soul edit surface**. The 身份 field exists ONLY
in the 新建 bot dialog at creation time. There is no CLI path (`ORCA --help` lists only
`bot reply` and `bot connectors` under Bots — neither edits identity), and the GUI has no
gear/right-click identity editor: the global settings panel reached via a bot-search
`<bot> 设置 Claude Code` row shows Claude-Code agent settings, and the sidebar `Bot 选项`
popup is a sort-order menu only (its single item is `排序方式 手动`).

So treat the bot's **run-target git repo as the durable, editable identity layer**. When
creating a bot, also create and bind its repo (see the **orca-bot-memory-repo** skill) and
seed it:

- `<BASE>/<botName>/identity.md` — who the bot is / its soul
- `<BASE>/<botName>/skills.md` — what it can do
- `<BASE>/<botName>/MEMORY.md` — durable memory

Orca auto-associates the same-named repo as the bot's run target, and the running bot reads
those files at runtime. **To change a bot's identity later, edit that repo** — do NOT try to
re-drive the GUI (there is nothing to edit there).

### Locate an existing bot and read its run-target path

The sidebar bots list is virtualized, so a bot scrolled out of view is absent from the tree.
To find one reliably without scrolling, use the search palette:

```
ORCA computer get-app-state --app com.stablyai.orca --query "搜索 bots" --json --no-screenshot
# take the `button 搜索 bots、工作区和浏览器标签页` index -> SEARCHIDX
ORCA computer click --app com.stablyai.orca --element-index SEARCHIDX --restore-window --json
printf '%s' "<botName>" | ORCA computer paste-text --app com.stablyai.orca --text-stdin --json
ORCA computer get-app-state --app com.stablyai.orca --query "<botName>" --json --no-screenshot
```

The run-target path is on the `<botName> 设置 Git • <BASE>/<botName>` result row
(where `<BASE>` is your per-Bot repo base dir, e.g. a `Bots/` folder).
Companion rows typically include the bot itself, its `main` worktree, `项目`,
`设置 Claude Code`, and a `创建工作树` action.
