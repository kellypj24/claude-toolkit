---
name: ship-pr
description: Use when the user asks to start work on a branch, ship a PR, open a PR, push the current branch, merge or land work, or finish up changes. One `lab git` call per step (start, ship, land) in place of git/gh sequences; runs the repo's local check before anything is pushed and never delegates validation to CI.
---

# ship-pr

Branch, check, commit, push, PR and merge are scripts, not a sequence of tool calls. Each
`git status`, `gh pr view` or `sleep` you run by hand re-reads the whole context; the
light-labs usage marts put that at a quarter of all output tokens. Use one call per step.

`lab` is on the PATH (`command -v lab`) and works in any repo with an `origin` on GitHub.
From outside the repo: `lab git -C ~/<repo> <command>`.

| Step | Call | Replaces |
|---|---|---|
| Begin work | `lab git start <topic>` (`--type fix` for `fix/<topic>`) | `git fetch`, `worktree add`, `checkout -b`, `branch`, `status` |
| Where things stand | `lab git status` (`--pr <n>` for one PR) | `git status`/`log`/`branch`/`worktree list`, `gh pr view`/`checks` |
| Check, commit, push, PR | `lab git ship -F <message file> --body-file <body file>` | the check commands, `git add`/`commit`/`push`, `gh pr create` |
| CI wait, merge, clean up | `lab git land <n>` | `gh pr checks`, `sleep`, `gh run view`, `gh pr merge`, `git pull`, `branch -D`, `worktree remove` |

## Rules

1. **Start in a worktree.** `lab git start <topic>` makes `../<repo>-<topic>` on
   `feature/<topic>` from a freshly fetched origin/main and prints the path. Work there;
   the main checkout stays on main. Never commit on main.
2. **Ship runs the check first.** `lab git ship` runs the repo's check (`just check` when
   the justfile has it; `--check "<command>"` otherwise) and commits nothing when it
   fails. Fix, then ship again; a mechanical fix (`ruff format`) needs no confirmation.
   Write the commit message and the PR body to files in the scratchpad and pass them
   with `-F` and `--body-file`. Never `--no-verify`.
3. **Land waits for CI itself.** `lab git land <n>` blocks until the checks finish, prints
   the failing lines when one is red, squash-merges, updates main and deletes the branch.
   Run from the main checkout, it also removes the branch's worktree when that has no
   uncommitted changes. Do not poll with `sleep` or `gh pr checks`. When the merge is
   refused by a review rule, `gh pr merge <n> --squash --admin`, then
   `lab git -C <main checkout> tidy` to see what is left.
4. **Report what failed.** A red check or a refused merge goes to the user with its
   output. Do not push a partial fix.

## Without `lab`

On a machine where `command -v lab` finds nothing, do the same steps by hand, in this
order, stopping at the first failure: confirm the branch (`git branch --show-current`;
stop on main), run lint, format check, typecheck and tests from the repo's `justfile`,
`Makefile`, `package.json`, `pyproject.toml` or `go.mod`, commit, `git push -u origin
HEAD`, then `gh pr create` with a title under 70 characters and a body of what changed
and which checks passed.
