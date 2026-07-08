---
name: upstream-sync-rebase
description: >
  Sync this markitdown fork with microsoft/markitdown upstream by rebasing
  the small set of homelab-only commits on top of the latest upstream main,
  and flag anything that can't rebase cleanly or shouldn't be upstreamed.
  Use when asked to update/sync/rebase markitdown against upstream, before
  adding a new homelab-only commit, or when `git fetch origin` shows main
  has moved.
---

# Upstream Sync Rebase Skill

This repo is a local clone of `microsoft/markitdown` (remote `origin`) used
mainly to ship `packages/markitdown-mcp` to the homelab (pushed to the
`vdw-dk` fork remote, not to `origin`). The project's own `CLAUDE.md` is
explicit: "Do not break upstream API compatibility... keep changes minimal
and focused so they can be upstreamed or cleanly rebased." That only stays
true if the homelab-only commits are kept small, current, and periodically
rebased forward — this skill does that check/rebase mechanically instead of
letting local `main` silently diverge from upstream.

## Remotes (confirm these before doing anything else)

```bash
git remote -v
# origin  -> github.com/microsoft/markitdown (upstream, read-mostly)
# vdw-dk  -> github.com/vdw-dk/markitdown (this fork, where homelab commits are pushed)
```

Local `main` tracks `origin/main` — homelab-only commits sit on top of it and
get pushed to `vdw-dk/main`, never to `origin`.

## Process

1. **Identify the homelab-only commits** — these are what's ahead of
   upstream:
   ```bash
   git fetch origin main --quiet
   git log --oneline origin/main..main
   ```
   This should be a short, well-understood list (at the time this skill was
   written, it was exactly one commit: the project-level `CLAUDE.md`). If
   this list has grown long or contains something you don't recognize, stop
   and ask before rebasing — don't silently carry forward a commit whose
   purpose is unclear.

2. **Check whether upstream has moved:**
   ```bash
   git log --oneline main..origin/main | head -20
   ```
   If empty, nothing to do. If non-empty, proceed to rebase.

3. **Rebase the homelab-only commits onto the new upstream tip:**
   ```bash
   git rebase origin/main
   ```
   Resolve conflicts if any arise. A conflict here is itself useful signal —
   it usually means a homelab-only change touched something upstream also
   changed, which is exactly the kind of drift the CLAUDE.md instruction
   ("keep changes minimal") is trying to prevent.

4. **Re-run tests before pushing** — per this repo's CLAUDE.md, always use
   `hatch`, never call `pytest` directly:
   ```bash
   cd packages/markitdown && hatch test
   # and for any other package touched by the homelab-only commits, e.g.:
   cd packages/markitdown-mcp && hatch test
   ```

5. **Push the rebased branch to the fork remote only:**
   ```bash
   git push vdw-dk main --force-with-lease
   ```
   Never push to `origin` — this repo doesn't send homelab-only commits
   upstream by default (see Boundaries).

## Flagging non-upstreamable changes

While rebasing, check each homelab-only commit against the CLAUDE.md's
explicit overrides of the global rules — these are deliberately
**not** upstreamable and should stay flagged as homelab-local forever, not
mistaken for something to eventually PR to `microsoft/markitdown`:
- Anything assuming the managed-pipelines CI pattern (this repo uses
  upstream's own `tests.yml`/`pre-commit.yml` instead).
- Anything replacing the upstream Dockerfiles' `python:3.13-slim-bullseye`
  base image with Chainguard (homelab-specific container builds belong in
  `homelab-platform`, not here).
- Any new converter that doesn't extend `_base_converter.py`, or a new
  optional dependency added to `[all]` instead of its own named extra in
  `pyproject.toml` — these are correctness issues regardless of upstream
  status, flag them for a fix rather than rebasing them through as-is.

## Boundaries

- Never push to `origin` (`microsoft/markitdown`) — only `vdw-dk`.
- Never force-push without `--force-with-lease` — this avoids clobbering a
  push someone else made to the fork in the meantime.
- If a homelab-only commit's purpose is unclear during the rebase, stop and
  ask rather than guessing whether to keep, drop, or squash it.
