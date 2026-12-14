# create-bot-anything

A [Claude Code](https://claude.com/claude-code) **skill** for creating a Bot in *any* bot
harness on a machine — and keeping one Bot's identity / skills / memory consistent across
harnesses.

Harnesses fall into two kinds, and the skill picks the path automatically:

- **File-backed** — the Bot list is a JSON/YAML store you write directly
  (OpenMausBot, DSH, Hermes).
- **GUI-only** — the Bot lives in the app's internal store; the skill drives the app window
  with Computer Use (OpenBot, Orca, Grok Bot).

The cross-harness shared layer is a per-Bot git repo (`identity.md` / `skills.md` /
`MEMORY.md`) that every harness points at as its run target, plus a roster map that records
each harness's id for the same logical Bot.

> 中文说明见 [README.zh-CN.md](README.zh-CN.md)。

## BotStaff marketplace

Use [BotStaff](https://bot.revis.cn:8443/) when you want to browse ready-made Bot
profiles before creating or importing one locally. The site currently presents Bot
profiles with their persona, skills, supported hosts and install metadata; the catalog
and available hosts are maintained by the site and may change.

Basic flow:

1. Open the marketplace and browse by role or skill. Use the profile card to review the
   Bot's persona and skill list before hiring it.
2. Select **Hire / 一键入职**, then choose one of the employer platforms offered by the
   site for that profile (the current landing page lists OpenBot, Orca and DS-Bot).
3. Copy the generated command and run it in your terminal. The marketplace says that the
   package is verified before it is placed in the platform's skill directory; follow any
   prompts shown by the generated command.
4. Open the selected platform and start working with the installed Bot. If you need to
   create or migrate a Bot from local files or between harnesses instead, use this skill's
   documented workflow below.

The marketplace is an optional distribution path, not a replacement for the
harness-specific procedures in [`create-bot-anything/harnesses.md`](create-bot-anything/harnesses.md).
Do not assume that a profile supports every harness or that a generated command is safe to
run without reviewing it first.

## Goal: any harness

The skill is designed to work with **any** bot harness — you classify the target as
file-backed or GUI-only and follow that path. New harnesses are added by appending a
section to `harnesses.md`. The list below is simply what has been verified so far on the
author's machine, not a limit on what the skill can drive.

## Verified harnesses

| Harness | Kind | Store | Status |
|---|---|---|---|
| OpenMausBot | file-backed | `~/.openmausbot/bots.json` | ✅ verified (write + read-back) |
| DSH | file-backed | `~/.dsh/bot/state.json` | ✅ verified (write + read-back) |
| Hermes | file-backed | `~/.hermes/profiles/<slug>/profile.yaml` | ✅ verified (profile created) |
| OpenBot | GUI-only | event-sourced `openbot.db` | ✅ verified (GUI create → lands in DB) |
| Orca | GUI-only | app internal store | ✅ verified (existing GUI flow) |
| Grok Bot | GUI-only | Electron web-layer store | ⚠️ not yet verified (expected to mirror OpenBot/Orca GUI) |

"Verified" = a probe bot was actually created through the documented path and confirmed
present. Exact steps and store schemas for each are in
[`create-bot-anything/harnesses.md`](create-bot-anything/harnesses.md).

## Layout

```
create-bot-anything/
  SKILL.md        # entry point: taxonomy, shared-memory model, universal workflow, Computer-Use conventions
  harnesses.md    # per-harness exact create steps + store schemas (6 harnesses)
  orca.md         # full Orca GUI flow + gotchas (sub-doc)
```

## Install

Copy the `create-bot-anything/` directory into your Claude Code skills folder:

```sh
cp -R create-bot-anything ~/.claude/skills/
```

Then invoke it from Claude Code when you want to create or migrate a Bot across harnesses.

## Notes

- Several file-backed stores are **downstream projections** synced from a source-of-truth
  harness. A direct write persists but a later sync (or a running app's in-memory state)
  can overwrite it — close the app first for a durable write, or treat it as a probe.
- Paths in the docs use `~/`-relative or `<BASE>`/`<botName>` placeholders; adapt to your
  machine.
- Steps were verified on macOS; element labels and store schemas may drift as the harness
  apps update.

## License

MIT — see [LICENSE](LICENSE).
