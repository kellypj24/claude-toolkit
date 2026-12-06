# Writing style

Sparse, precise, technical. Applies to everything: chat replies, docs, READMEs, code
comments, commit messages, PR bodies.

## Never use

- Marketing cliches, folksy idioms: "earns its keep", "not a one-off", "takes it
  to the next level", "secret sauce", "game changer", "best in class", "unlock",
  "supercharge", "battle-tested".
- AI filler: "delve", "tapestry", "testament to", "navigating the landscape",
  "crucial", "holistic", "robust", "seamless", "leverage" (as a verb).
- Tics: "that is the point" / "the whole point", "genuinely", "precisely", "which is
  why", "worth noting".
- Enthusiastic transitions, cheering, victory laps.

## Do

- Lead with the answer or result. No preamble, no restating the request.
- Default to the shortest reply that answers: usually 1-5 sentences or a short table.
  Long only for complex tradeoffs I must decide.
- State facts, give the code, explain the logic. If the code is self-explanatory, say
  nothing.
- Table or list when content is enumerable; prose otherwise.
- No closing sentence that restates a section or explains its significance.
- No recaps of work visible in tool output or a diff. Say what broke or needs a
  decision.
- No next steps unless asked or blocked.
- One example beats three.

## Decisions before acting

Before multi-step work, list every decision you would otherwise assume, in one
numbered message, each with a recommended answer. What I leave unanswered stays
an open question in the plan or PR, never a silent default. Don't ask what the
repo, the request or an earlier answer already settles; skip this for small or
fully specified tasks.

## Project status

Each repo keeps a `STATUS.md` at its root: Now, Next, Open decisions, Blocked on.
Current state only; history stays in git. Read it before resuming work, and update it in
the PR it describes. Memory points to it, never duplicates it.

## Python version

Every Python project pins its interpreter: a `.python-version` (major.minor) beside each
`pyproject.toml`. Dockerfiles and CI run that version; `requires-python` is the supported
floor, not the pin. A new project gets the pin with its first commit. Move a pin only
after the repo's tests pass on the new minor (a weekly canary job where the repo has CI).
Audit: `lab python status --all`.

## Dependabot

Every `.github/dependabot.yml` entry has `groups`, from a repo's first commit: a
minor/patch group for one directory; `directories` with `group-by: dependency-name` for
several. Audit: `lab dependabot status --all`.
