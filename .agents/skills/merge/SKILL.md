---
name: merge
description: >-
  Merge the current changes of the orca-plugin-taskfile repository into main
  and push them to GitHub. Invoke only when the user has explicitly requested
  merging the current changes — via Merge Change, /merge, or equivalent
  wording. Never invoke for review, preparation, passing checks, or skill
  installation alone.
disable-model-invocation: true
metadata:
  delta-action: land
---

# Merge changes into main (orca-plugin-taskfile)

Single-maintainer GitHub project. History is direct commits on `main` — no pull
requests, no merge queue, no CI workflows, no contribution templates, no signing
requirements. Landing means: verify locally, commit on `main`, push to
`origin/main` over SSH, confirm the remote moved.

Do not ask whether the user wants to merge — being invoked *is* the explicit
merge request. Proceed through the workflow below. Stop only for genuine
blockers listed under "Stop and report".

## 1. Preflight

- Work in the Delta worktree for this thread; never in another checkout.
- `git status --short --branch` — see what the change consists of.
- `git fetch origin main` — learn the real remote state before touching anything.

## 2. Verify the change (required checks)

This repository has no CI; the required checks are the local plugin checks from
the README's «Разработка» section (`README.md`), run against the current
worktree state:

```sh
orca-ide plugin validate .   # manifest check
orca-ide plugin test .       # plugin unit tests (src/*.test.ts)
```

Resolve `orca-ide` from `PATH`; do not use bare `orca`, which may be the GNOME
screen reader.

Both must pass. A failure stops the merge — report the failing output, never
skip or bypass a failing check.

## 3. Commit the worktree changes

- If `git status` shows uncommitted changes: `git add` the modified tracked
  files of this change (review untracked files individually; add only what
  belongs to the change) and commit with a short imperative subject matching
  the existing `git log` style (e.g. "Add a close button to the run cards").
- If the worktree is clean but local `main` is ahead of `origin/main`, those
  commits are the change — continue with them.
- If there is nothing to commit and nothing to push, stop and report that there
  is no change to merge.

## 4. Sync with the remote

- If `origin/main` moved ahead of the local base, rebase the local commits onto
  it: `git rebase origin/main` (non-interactive; never open an editor — use
  `GIT_EDITOR=true` for any git command that might).
- Conflict preference: resolve conflicts automatically when the intended result
  is clear, preserving unrelated work. Pause on ambiguous intent — report the
  conflicting files and what is unclear, and wait for the user's decision
  instead of guessing.
- If the rebase pulled in upstream commits, re-run `orca-ide plugin test .`
  before pushing; it must pass on the exact commits being pushed.

## 5. Land

```sh
git push origin main
```

Plain push only — never force-push, never rewrite shared history. Then confirm
the landing:

```sh
git fetch origin main
git rev-parse HEAD origin/main   # must be equal
```

If the push is rejected (protected branch, another update raced in), do not
retry blindly and do not force-push — treat it as a blocker.

## Stop and report

Report that the changes have **not** merged, with the specific blocker, when:

- a required check fails or cannot be run (e.g. `orca-ide` unavailable);
- the rebase hits ambiguous conflicts;
- the push is rejected;
- there is no change to merge.

## Out of scope

Release mechanics — bumping `version` in `orca-plugin.json` and creating `v*`
tags — are manual steps the user performs separately. This skill does not tag
releases or publish anything beyond pushing `main`.
