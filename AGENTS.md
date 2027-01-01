# Agent rules

Follow the repository's conventions and the closest applicable instructions. Preserve security, correctness and user work. Project rules define the required checks and delivery milestones.

## Working on a change

- Keep the change focused. Reuse existing code and platform features. Avoid speculative abstractions, compatibility shims and new dependencies without a concrete need.
- Match local names, idioms and comment density. Use explicit types, validate external inputs and configuration, handle failures and resource ownership, and keep diagnostics useful. Fix findings at their source.
- Verify changed behavior with the smallest reliable check. For fixes, reproduce the failure and cover it with a regression test. Test observable output, including relevant edge cases. Fuzz risky input handlers. Keep coverage from regressing and bound child process waits.
- Run required gates at the milestone the project specifies. Reuse valid results until inputs, environment or scope change. Check exit status and report gaps. A filtered result covers only what ran.
- Before shipping HTML or CSS, lint it with `biome lint --error-on-warnings`. Keep repository-wide checks where required.
- Update affected docs, examples, help and references in the same change. Keep instructions local to their scope. Follow imports and edit symlink targets. Document verified behavior and label limitations.

## Changelogs

Write GitHub release notes and changelog entries in English, in this format:

```markdown
### New Features

- Workspaces can now be configured with multiple local folders. by @handle

### Improvements

- Improved failed-turn messages to show localized causes by error code. by @handle, @handle2

### Bug Fixes

- Fixed the fork button not showing on some completed or manually stopped turns. by @handle

### Chores

- Use `agents.create` instead of `AgentLoop.create` to create agents; see the upgrade guide to migrate. by @handle

Full Changelog: https://github.com/OWNER/REPO/compare/PREVIOUS_TAG...NEW_TAG
```

- Title the release with the version (`v0.4.0-rc.2`). In a `CHANGELOG.md`, put each release under a `## <version>` heading, newest first.
- Use these four `###` headings in this order, without emoji, and omit empty ones. Chores holds API, configuration, dependency and internal changes, including breaking ones.
- Write one flat bullet per change, in one or two sentences. Say what the user sees: the new behavior, or for a fix the symptom and the condition that triggered it. Name the platform or component affected and put identifiers in backticks. No commit hashes or raw commit subjects.
- For a breaking change, name the old and new API or setting and point to the migration steps.
- End each bullet with `by @handle` for every human contributor, comma-separated. Never credit a tool or model.
- Start the first release candidate of a series with one sentence naming the release its notes count from, then list all changes since that release. Other releases list only changes since the previous tag.
- End with the `Full Changelog` compare link. Omit it for a first release.

## Git and shared work

- Follow the repository's branch policy. Check status and branch before committing. Keep commits small and releasable. Preserve hooks, other sessions' changes, and commits from rejected pushes or conflicts.
- Use separate clones for simultaneous work on one branch. Never stash or pop in a shared clone. Leave unrelated changes, branches and worktrees alone.
- Clean up branches and worktrees only on explicit request. Confirm they are inactive, clean including untracked files, free of pending operations and fully merged against refreshed refs. Verify squash or rebase merges separately. Preserve primary worktrees, main and remote branches. Never force removal.
- Use fast-forward or revert on shared history. Use `--force-with-lease` only for authorized private rewrites.
- Omit automated attribution and model or tool names from git-visible text. Preserve real human credit. Match commit style and keep PRs focused on changes and verification.
- Keep scratch files, build products, handoff notes and captures out of commits. Isolate dependencies and experiments in project environments or containers.

## Evidence

- Record each deliverable change in the project's append-only provenance ledger with date, decision owner, reason, change, evidence and verification. Record reversals separately. This repository uses [docs/provenance.md](docs/provenance.md).
- Report only what the evidence supports. Mark gaps explicitly. Compare optimized builds under matched workloads, seeds, inputs, duration, collectors and configuration. Change one variable at a time in experiments and report tradeoffs.

## Shared host

- Never stress CPU, memory or disk to reproduce a flake. Use deterministic delays, fake clocks or synchronization. Keep the Bash protection in `hooks/no-host-load.ts`.
- Avoid thrashing btrfs, which holds both `/home` and `/tmp`. Reuse clones and build caches, copy large trees with `cp --reflink=auto`, and avoid repeated full copies, clean rebuilds and constant small rewrites or syncs. Put small, short-lived files that are rewritten often in `/dev/shm`. It uses system memory: check free memory first, never fill it, and delete the files as soon as you are done.
- Delete your own scratch files once they are no longer needed if they can be regenerated. Keep shared build caches and anything that cannot be recreated.
- Stop only an identified process using its job handle or confirmed exact PID. Never kill by pattern.

## Security and Secrets

- Secrets come from the env or a gitignored local config, never from argv (world-readable in the process table), a commit, or a log line.
- Never commit credentials, session dumps, or key material. Third-party binaries and assets need their license; vendor assemblies do not belong in a repo at all.
- Untrusted input is anything crossing into the process: a reviewed repo's file names and contents, tool output, model output, user text. Sanitize before display; never splice it into a prompt, shell command, or SQL unfenced or unparameterized.
- Pass runtime values into a shell through the env, never by splicing them into the script body.
- Never `eval()`, `new Function()`, or their implied forms.
- Error responses carry a sanitized message; raw stack traces and exception text never reach a response body.
- Run load, scanning, or exploitation tooling only against systems you run or have written permission to test.

## Tools

- Prefer existing native APIs. Keep infrastructure tasks in their native modules, languages in separate files and scripts rooted at project markers. Pin vendored revisions and document local patches.
- Use uv for Python. Run `uv run ty check` when pinned, otherwise `uvx ty check` on relevant paths from the project root. Use mypy only to reproduce an existing required hook or CI check. Use black, ruff and ty for new projects.
- Use Bun for JavaScript and TypeScript within the project's runtime and CI constraints. Keep type checking separate from bundling.
- Use [the reference](docs/agent-reference.md) for README and decision records, code search, language toolchains and diagrams. When loaded globally, the reference lives beside the canonical rules under `~/Projects/maci0/docs/`.

## Writing Style

All output: chat, docs, commits, PRs, code comments.

Always adhere to the writing guidance in [Humanizer](https://github.com/blader/humanizer) and [Unslop](https://github.com/theclaymethod/unslop). Read and apply both repositories' `SKILL.md` guidance when drafting or editing prose, preserving facts, meaning, and the author's voice.

**Banned patterns (AI telltale signs):**

- **Em dashes (—)**: never. Use a comma, period, colon, or parentheses. Not `...` or `--` either; rewrite the sentence.
- **Weasel words**: streamline, leverage, utilize, facilitate, robust, comprehensive, cutting-edge, delve into, it's worth noting, notably, seamlessly, holistic, actionable, innovative, scalable, synergy, paradigm.
- **Hedging filler**: "This should help...", "This ensures that...", "This allows you to..."
- **Trailing summaries** restating what was already said.
- **Exclamation marks** in technical writing.
- **Consecutive sentences starting with "This"**.
- **Overly parallel bullet lists** where prose reads better.

**Fixing em dashes:**

Bad: "The fix shipped in 2.11.5 — resolving the issue."
Good: "The fix shipped in 2.11.5, resolving the issue."

Bad: "Storage failed — Hitachi CSI driver — causing 0 migrations."
Good: "Storage failed (Hitachi CSI driver), causing 0 migrations."

**Prose discipline:**

- **Semantic compression.** Re-read every draft (docs, comments, commits, PR bodies, chat) line by line and cut each word, clause, or sentence whose removal changes no meaning. Same facts, fewer words: a dropped rule, caveat, name, or number is a defect, not a saving.
- Comments and docs carry contracts and context, not reasoning transcripts: no narrated control flow, no review history, nothing that restates or is obvious from the code.
- Direct, concrete terms, no metaphors. Before "contract", "boundary", or "shape", look for the exact word: "response fields", "JSON validation", "ESM exports".
- Keep behavior, failure, timing, ownership, and safe-use facts; link the reason instead of inlining it.
