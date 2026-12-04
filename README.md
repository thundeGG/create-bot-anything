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
