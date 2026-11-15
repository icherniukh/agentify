---
name: crafting-commits
description: Turn a branch's changes (existing commits, uncommitted work, or both) into a clean, reviewable commit history with accurate messages. Use when the user asks to clean up, split, squash, reorder or reword commits, to commit a large set of mixed changes, or to prepare a branch for review. Not for committing a single small coherent change — just commit it.
---

# crafting-commits

Goal: a history a reviewer can read top to bottom, where each commit is one logical change, builds on its own where practical, and has a message that explains what a reader cannot get from the diff. The final tree must be byte-identical to what the user had before — this skill reorganises history, it never changes content.

## Principles

- **Content is sacred.** Never edit file content while restructuring. Every run ends with a tree-equality check against a backup ref.
- **Nothing irreversible before approval.** Read-only inspection first; `reset`, `rebase` and `commit` only after the user approves the plan. A backup ref is created before the first write. Never push; print the push command.
- **Split for the reviewer, not for the count.** Split when parts could be reviewed, reverted or bisected independently. A coherent 200-line change is one commit; a 5-line rename mixed into a feature is its own commit.
- **Dependencies are explicit.** If commit B only works because of commit A, order A first and say so in B's body. If two changes cannot work apart, keep them together.
- **Follow the repo's conventions.** Detect the message style from `git log`; don't impose Conventional Commits on a repo that doesn't use them.

## 1. Inspect (read-only)

```bash
git rev-parse --abbrev-ref HEAD
git status --porcelain
git log -20 --format='%s'                      # message style of the repo
git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null   # default branch
```

Determine:

- **Target** (what the branch will merge into): user-supplied, else the remote default branch. Fetch it read-only: `git fetch origin <target>`.
- **Base**: `git merge-base HEAD origin/<target>`. If the branch *is* the target (work done on `main`), base is `@{upstream}` — only unpushed commits may be rewritten. If nothing is unpushed and the user only has uncommitted changes, there is nothing to rewrite: just plan new commits on top of HEAD.
- **Published commits**: `git branch -r --contains <sha>` for each commit in `base..HEAD`. Commits already on a shared branch other than this one must not be rewritten without explicit confirmation; commits only on this branch's own remote may be rewritten (requires `--force-with-lease` later).
- **Scope of work**: `git log --reverse --format='%h %s%n%b' <base>..HEAD`, `git diff --stat <base>`, then read the full diff (`git diff <base>` covers committed + uncommitted tracked changes). List untracked files separately and ask which belong in the history.
- Stop if a rebase, merge, cherry-pick or bisect is in progress.

## 2. Evaluate existing commits

For each commit decide keep / reword / squash / split, with a one-line reason. Keep a commit when it is one logical change and its message is accurate; reword when only the message is wrong; squash fixups, `wip`, "address review", and reverts-of-own-work into the commit they belong to; split when it bundles unrelated concerns. If everything is already good, say so and stop.

## 3. Design the plan

Group the total diff (base → tip including chosen uncommitted/untracked files) into commits. Units are **hunks**, not files: one file may contribute to several commits.

Order:
1. Pure refactors, renames, moves, formatting (no behaviour change) — reviewers can skim these.
2. Build, config, dependency changes the rest depends on.
3. Schema / data model.
4. Core logic, then wiring/integration, then UI.
5. Docs.

Tests go in the same commit as the code they test unless they are a separate effort.

Messages:
- Subject: imperative, ≤72 chars, no trailing period, in the repo's style. For Conventional Commits: `type(scope): description`, scope = module/component, not a filename; `!` and a `BREAKING CHANGE:` footer for breaking changes.
- Body: why the change was made, constraints, non-obvious consequences, and dependencies on other commits in the series. Omit only when the subject says everything. Don't narrate the diff line by line.
- Keep issue references and trailers (`Co-authored-by`, `Closes #`) from the original commits.

## 4. Self-check, then present

Before presenting, verify:
- Every hunk of the total diff is in exactly one commit; none invented.
- No commit mixes behaviour change with mass formatting/renames.
- Each intermediate state is plausibly buildable (no commit uses a symbol introduced later).
- Generated files, lockfiles and binaries are flagged, not silently included.

Present in chat:

```
Target: origin/main   Base: <sha>   Backup: refs/craft-backup/<branch>
Existing: <sha> "wip stuff" → split (parser fix + API remap)

1. fix(csv): filter shift variants by name column
   csv_parser.py (hunks 1–2)
   Body: <full body>
2. fix(rekordbox): map loop/browse functions to DDJ-FLX4 names
   rekordbox_api.py
   Body: ... Relies on 1: ActiveLoop rows are only kept after the filter fix.

Afterwards: git push --force-with-lease   (branch was already pushed)
```

Then ask for approval. Apply requested edits and re-present. Do not proceed without an explicit yes.

## 5. Execute (after approval)

```bash
BR=$(git rev-parse --abbrev-ref HEAD)
TIP=$(git stash create); TIP=${TIP:-$(git rev-parse HEAD)}   # tip incl. uncommitted tracked changes
git update-ref "refs/craft-backup/$BR" "$TIP"
git update-ref "refs/craft-backup/$BR-head" HEAD
git reset --mixed <base>          # history gone, working tree untouched
```

For each planned commit:
- Whole files: `git add -- <paths>` (also for deletions/renames; use `git add -A -- <paths>`).
- Partial files: write the file's patch outside the worktree, keep only the planned hunks, apply to the index:
  ```bash
  P="$(git rev-parse --git-dir)/craft"; mkdir -p "$P"
  git diff <base> "$TIP" -- <path> > "$P/f.patch"
  # edit $P/f.patch: delete hunks belonging to later commits
  git apply --cached --recount "$P/f.patch"
  git diff --cached --stat        # confirm exactly what is staged
  ```
  Later commits take the remainder with `git add -- <path>` once it is fully theirs.
- `git commit -F <msgfile>` (message written to `$P`, not passed through shell quoting).

Verify — all must pass:
```bash
git diff --quiet "$TIP" HEAD -- . && echo TREE-MATCH      # add ':!<path>' for untracked files committed, they aren't in $TIP
git status --porcelain                                     # only untracked files the user excluded
git log --oneline <base>..HEAD
rm -rf "$(git rev-parse --git-dir)/craft"
```

If a test command is known (from the repo's CI, Makefile, package.json, pyproject), optionally check each commit builds/passes without touching the worktree:
```bash
for c in $(git rev-list --reverse <base>..HEAD); do
  git worktree add -q --detach "$P/wt" "$c" && (cd "$P/wt" && <test cmd>) ; echo "$c $?"
  git worktree remove --force "$P/wt"
done
```
Report failures; fix by re-grouping, never by changing content.

On any failure or mismatch: stop, report, and offer to restore with `git reset --hard refs/craft-backup/$BR-head` (then `git stash apply` of `$TIP` if there were uncommitted changes). Do not improvise recovery.

## 6. Finish

Show the final `git log`, the backup ref name and how to delete it (`git update-ref -d refs/craft-backup/<branch>`), and the push command if the branch has a remote. Rebasing onto a newer target is a separate step: offer it, run it only if asked.
