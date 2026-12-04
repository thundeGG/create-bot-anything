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
