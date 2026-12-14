# Status

Current state only; history is in git and the PRs. Update this file in the same PR as the
work it describes.

_Updated 2026-12-13._

## Now

- Installed: statusline, notify hooks, `pre-push-check`, `word-budget`, `secret-guard`,
  `private-paths-guard` (inert until `~/.claude/private-paths` exists).
  `install.sh` merges hooks per event, so reruns are safe.
- `claude/CLAUDE.md` and `skills/` (`ship-pr`, `plan-archive`) are symlinked into
  `~/.claude` by `install.sh`.
- `ship-pr` uses `lab git start`/`ship`/`land` (light-labs) in every repo, and since
  2026-12-13 names `lab git ci`, `lab heavy wait` and `lab services status` for CI
  runs, waiting and local service state. The light-labs scoreboard has the weekly
  share still scriptable (7% of Claude's output tokens, week of 2026-12-07) and the
  share already scripted (8%).
- Plan convention: active in `docs/plans/<slug>.md`, done in
  `docs/archive/YYYY-MM-DD-<slug>.md` (the `plan-archive` skill).
- rtk dropped and uninstalled; `install.sh` strips its hook from earlier installs.
- Statusline shows background eval progress from `CLAUDE_EVAL_DIR`.
- Statusline's second line names other live sessions waiting on PJ (same registry
  light-labs' `lab dash` reads).

## Next

Nothing queued; see the backlog in memory for candidates.

## Open decisions

None.

## Blocked on

Nothing.
