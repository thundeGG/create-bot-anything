# Changelog

## 1.1.0 - 2026-12-10

- Added `DIRECTORY-BACKED` harness support for Orca.
- Replaced Orca desktop creation guidance with direct writes under `/Users/zhanglei/.orca/bots/<bot-id-or-slug>/`.
- Added backup, atomic-write, re-read verification, managed-file, and runtime-state safeguards for Orca.
- Kept OpenBot and Grok Bot on their GUI-only creation paths.
- Added a DSH preflight gate for the `ds-bot` package and profile bundle.
- Added explicit guidance to stop and ask for approval before installing a missing DSH plugin.
- Added a temporary Orca create/delete probe and verified that it leaves no runtime state.
