# Project reference

## README

The README is the front page and usually the only page a reader opens: expressive enough to make someone understand and want the thing in under a minute.

- One line up top: what this is and who it is for. No throat-clearing, no history.
- Why it exists: the problem, and what makes this approach different from the obvious alternative.
- Show it working: a screenshot, asciinema cast, diagram, or real terminal transcript beats any paragraph, and anything visual (UI, plots, generated output, hardware) needs an image.
- A copy-pasteable install and a first command that produces visible output.
- One real usage example, from actual runs, not invented.
- Honest status: what works, what is partial, what is planned. A README that oversells erodes trust.
- Links out to `docs/` and the deeper references.

One screen per idea; detail lives in `docs/`. Badge walls, full feature lists, roadmap dumps, and marketing adjectives are noise, not expressiveness.

## PRD / RFC / ADR

- **PRD**: product requirements. What to build and why (problem, requirements, acceptance).
- **RFC**: request for comments. The technical proposal (the "how"), circulated before the decision locks.
- **ADR**: a decision already made (Context, Decision, Consequences). Statuses: Accepted, Amended by NNN, Superseded by NNN.

A decision still being made is an RFC, never a "proposed ADR". Decisions live in `docs/adr/` as `NNN-short-title.md` or `YYYY-MM-DD-topic.md`, listed in a README index. A reversal supersedes the record, never edits it. Small fixes go in the CHANGELOG, not an ADR.

---

## Code Search

- **`rg` (ripgrep)** for plain-text and literal search, never `grep -r`, `find | xargs grep`, or `ls -R | grep`: faster, respects `.gitignore`, skips binaries and `.git`. `rg --files` replaces `find -type f`.
- **`ast-grep` (`sg`)** for structural search and rewrites, in place of `sed`: it matches the AST, so comments, strings, and formatting do not interfere. Use it for "what kind of code is this" and for multi-line or syntax-aware rewrites.
- **`semcode`** when installed, for semantic queries on large indexed C/C++/Rust trees ("who calls X", "what does X call", "where is type X defined"): `semcode-index -s .` builds the DB, then `func`, `callers`, `calls`, `callchain`, `vgrep`.

Plain `grep` is fine for non-code text and quick one-offs.

A custom `ast-grep` language needs its grammar registered and its `expandoChar` checked before any pattern can be trusted: with the wrong placeholder, every metavariable pattern parses as an error node and matches nothing, silently, at exit 0. Working setups for Zig, C3, and Hare (grammar build script, config, probe rules) live in `ast-grep-grammars/` when present.

---

## Python Toolchain

`uv` is the only allowed Python toolchain. Never `pip`, `pip3`, `pipenv`, `poetry`, `conda`, `mamba`, `pyenv`, or `pipx` directly, and never `pip install --break-system-packages`.

```bash
uv python install 3.12       # replaces pyenv install
uv python pin 3.12           # writes .python-version

uv venv .venv && source .venv/bin/activate
uv pip install <package>     # replaces pip install
uv add <package>             # pyproject.toml + uv.lock, never hand-edit them
uv add --optional dev <pkg>  # dev dependency
uv pip install -r requirements.txt   # sync a bare requirements file
uv lock                      # resolve and write uv.lock
uv sync                      # install exact lockfile
uv sync --frozen             # CI: fail if lockfile is stale
uv run python script.py      # project env without activating
uv run pytest
uv tool install <tool>       # replaces pipx install
uvx ruff check .             # ephemeral tool, replaces pipx run
```

Install uv with `curl -LsSf https://astral.sh/uv/install.sh | sh` (or `brew install uv`).

**Use `black`, `ruff`, and `ty` for new projects’ pre-commit and CI gates.** Run `uv run ty check` when the project pins `ty`, or `uvx ty check` for local checks. Run existing mypy-based commands only when reproducing a required CI or hook check that still uses mypy. **Static types always:** annotations on every param and return, PEP 604 unions (`T | None`), specific generics (`dict[int, str]`, not bare `dict`), named aliases for complex types. Each remaining `Any` explains why narrowing is infeasible.

Standalone scripts declare inline deps and run with `uv run script.py`:

```python
# /// script
# dependencies = ["httpx", "rich"]
# ///
import httpx
```

---

## JS / TS Toolchain

`bun` is the only allowed JS/TS runtime and package manager. Never `npm`, `yarn`, `pnpm`, `npx`, or `node` directly unless a project needs Node for native addons that do not compile under bun.

```bash
bun install                  # replaces npm install / yarn
bun add <package>            # replaces npm install <pkg>
bun add -d <package>         # dev dep
bun run dev                  # run package.json scripts
bun script.ts                # run TS directly, no compile step
bun test                     # replaces jest / vitest, also runs node:test suites
bun build --compile          # replaces esbuild / webpack / pkg
bun audit                    # replaces npm audit
bun install -g <pkg>         # global CLI, into ~/.bun, not a system path
bun build <file> >/dev/null  # syntax check, replaces node --check
bunx tsc --noEmit            # bun does not type check; this is the exception
bunx oxlint                  # lint (see below); eslint may run beside it
```

The lockfile is `bun.lock`: no `package-lock.json` beside it, and drop `.nvmrc` and `engines.node` once a repo is on bun. `.env` loads on its own, so no `dotenv`. CI uses `oven-sh/setup-bun@v2` (and `astral-sh/setup-uv@v5` for uv), never `actions/setup-node`. `.npmrc`'s `ignore-scripts` has no bun equivalent and needs none: bun runs lifecycle scripts only for packages in `trustedDependencies`, so installs are inert by default.

A repo already standardized on another package manager keeps it; do not migrate unasked.

**Linting is `oxlint`** with [anti-slop](https://github.com/dmmulroy/anti-slop) and [@rikalabs/oxlint-standards](https://github.com/Rika-Labs/oxlint-standards) at `strict`. ESLint can run beside it for rules oxlint has no port of; oxlint is the fast default, not a ban on the other. Silencing moves to watch for: disabling an anti-slop rule, an empty `SAFETY:` comment, type laundering (`as any`, `as unknown as T`, a widened signature). Review `oxlint --fix` rewrites before committing: its one-var, numeric-separator, and comment-case changes have broken bit-exact ports.

**Built-in APIs to check before adding any package:**

| Task | Bun built-in | Replaces |
|------|-------------|---------|
| HTTP server + WebSockets + HTTP/3 | `Bun.serve()` | express, fastify, hono |
| File I/O | `Bun.file()` / `Bun.write()` | fs, fs-extra |
| PostgreSQL | `Bun.sql` | pg, postgres.js |
| SQLite | `import { Database } from "bun:sqlite"` | better-sqlite3 |
| Redis | `Bun.redis` | ioredis, redis |
| S3 / R2 / Spaces / MinIO | `Bun.S3Client` | @aws-sdk/client-s3 |
| Image processing (resize, JPEG/PNG/WebP/AVIF/HEIC) | `Bun.image()` | sharp, jimp |
| Shell scripting | `` Bun.$`cmd` `` | execa, shelljs |
| Subprocess / child process | `Bun.spawn()` | child_process, execa |
| TCP sockets | `Bun.connect()` / `Bun.listen()` | net |
| DNS | `Bun.dns.resolve()` | dns, node:dns/promises |
| Glob | `new Bun.Glob(pattern)` | glob, fast-glob |
| Password hashing | `Bun.password` | bcrypt, argon2 |
| Hashing | `Bun.hash()` / `new Bun.CryptoHasher()` | crypto, xxhash, md5 |
| UUID | `Bun.randomUUIDv7()` | uuid |
| Markdown | `Bun.markdown` | marked, remark |
| JSON with comments | `Bun.JSONC` | json5 |
| Semver | `Bun.semver` | semver |
| Color parsing / conversion | `Bun.color()` | chalk (color math), tinycolor2 |
| Terminal string width | `Bun.stringWidth()` | string-width |
| Object inspection | `Bun.inspect()` | util.inspect |
| Deep equality | `Bun.deepEquals()` | deep-equal, lodash.isequal |
| Bundler | `Bun.build()` | esbuild, webpack, rollup |
| Transpile TS/JSX | `new Bun.Transpiler()` | esbuild (direct use) |
| File archives (tar/gz) | `Bun.Archive` | tar, archiver |
| Cron | `Bun.cron()` | node-cron |
| Terminal / PTY | `Bun.Terminal` | node-pty |
| WebView / browser automation | `Bun.WebView` | puppeteer, playwright (simple cases) |

---

## Diagrams

Render Mermaid `.mmd` files to SVG and PNG with [beautiful-mermaid](https://github.com/lukilabs/beautiful-mermaid), installed globally via bun, not added to a project `package.json`:

```bash
bun add -g beautiful-mermaid @resvg/resvg-js puppeteer
```

Use `classDef`, not inline `style`, for semantic color coding:

```mermaid
classDef setup     fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
classDef sync      fill:#dcfce7,stroke:#22c55e,color:#14532d
classDef migration fill:#fef9c3,stroke:#eab308,color:#713f12
classDef success   fill:#bbf7d0,stroke:#16a34a,color:#14532d
classDef danger    fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
classDef optional  fill:#f3e8ff,stroke:#9333ea,color:#581c87
```

Colors: blue = infra/prereqs, amber = in-flight work, green = incremental sync, dark green = done, red = rollback/failure, purple = optional/shared. `flowchart TD` for sequential flows, `flowchart LR` for architecture and component diagrams.

Diagram new state machines and non-obvious logic in the change that introduces them.
