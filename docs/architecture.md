# wish-forge architecture

This document is for the people who evaluate, deploy, maintain and extend wish-forge. For day-to-day use, see the [user guide](user-guide.md). For every option and file location, see the [README](../README.md).

## 1. Overview

wish-forge is Wishtree's accelerator for AI-assisted software delivery. It packages a tested set of coding agents, delivery workflows, coding standards and safety hooks. It then installs them into the AI coding tool each developer already uses: Claude Code, Codex, OpenCode or Cursor. Each of these tools is called a _harness_.

wish-forge is a compiler and package manager for agent definitions. It does not call a model. It does three things:

1. It reads a **catalog** of harness-neutral items: agents, skills, rules packs and hooks. Each one is a Markdown file with YAML frontmatter.
2. It **renders** each item into the native format of one or more harnesses.
3. It **installs** those files into a project, or into the user's home folder. It records what it wrote in a lockfile, so that later `update` and `remove` runs never damage a file the user edited.

The quality gates and session memory need one more part: a small **hook runtime** in JavaScript. It is copied into the project, and the harness runs it with plain `node`.

| At a glance           |                                                                                                          |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| Agents                | 23: 11 flow-stage agents (REQUIREMENT … FEEDBACK) and 12 specialists (security, performance, database …) |
| Flows                 | `forge-quick` (6 stages) and `forge-full` (12 stages, with human approval before deploy)                  |
| Rules packs           | 10: common, TypeScript, Python, PHP, Java, C#, Go, React, Vue, Angular                                   |
| Hooks                 | 4 quality gates and session memory                                                                       |
| Harnesses             | Claude Code, Codex, OpenCode, Cursor                                                                     |
| Runtime requirements  | Node 20 or newer. The installed hooks have no dependencies.                                              |
| Model and data access | None. wish-forge writes files; the harness runs the agents with its own model and account.               |
| Status                | Version 0.1.0, internal. Checks inside each harness ([verification.md](verification.md)) are still open. |

## 2. Business impact and ROI metrics

### 2.1 The problem

Teams that adopt AI coding tools tend to end up with one prompt collection per developer and per tool. Quality depends on who wrote the prompt. Nothing stops an agent from pushing unreviewed code or writing a secret into a file. Every new session starts without knowing the project. And when a team uses more than one harness, the same guidance has to be written several times.

### 2.2 What wish-forge changes

| Area             | Without wish-forge                                    | With wish-forge                                                                                                   |
| ---------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Consistency      | Each developer writes their own prompts               | One reviewed catalog. The same agents and stages for every developer, in every harness                            |
| Delivery process | Ad hoc requests to the model                          | Defined flows: requirement, plan, build, test, review, release gate, each saved as a file in the run folder       |
| Review depth     | One general review, if any                            | A general reviewer, plus optional security, performance, database, accessibility and standards reviewers          |
| Standards        | In a wiki the model never reads                       | Rules packs loaded by the harness for every task, and `standards-reviewer` to check them                          |
| Safety           | Depends on the model following instructions           | Hooks the harness enforces: no push before human approval, no secrets written, no `.env` edits                     |
| Onboarding       | Each session rediscovers the project                  | A committed project map and lessons file, given to every new session                                              |
| Multi-tool cost  | Guidance maintained once per tool                     | Written once, compiled for four harnesses                                                                          |

### 2.3 ROI model

wish-forge has no licence or runtime cost. Its costs are the extra model context its instructions add, which is fixed and measurable, and the time to adopt it. Its return is the developer and reviewer time saved, plus the cost of the defects and incidents it helps avoid.

```
Monthly ROI = (hours saved × loaded hourly rate)
            + (defects and incidents avoided × average cost of each)
            − (fixed context tokens × runs × token price)
            − adoption effort
```

Every term is either already measured or can be measured in a pilot:

| Term                  | Source                                                                                                    | Status                         |
| --------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------ |
| Fixed context per run | `wishforge tokens`: about 5,800 tokens for one pass of the quick flow, about 7,980 for the full flow       | Measured (section 5.2)         |
| Context every session | About 2,074 tokens with every agent and the `common` pack installed for Claude Code                       | Measured (section 5.2)         |
| Install effort        | One command per bundle, each under 0.2 seconds                                                             | Measured (section 5.1)         |
| Hours saved           | Lead time for comparable changes, before and after adoption                                               | To measure in a pilot          |
| Defects avoided       | Findings from the flow reviewers that were fixed before merge; defects escaping to QA or production       | To measure in a pilot          |
| Incidents avoided     | Blocks recorded by `secret-guard`, `protected-paths` and `approval-gate`                                  | To measure in a pilot          |

### 2.4 KPIs for a pilot

Run a pilot of four to six weeks with one or two teams, and compare these KPIs with the same teams' previous period:

- **Lead time:** from request to merged change, for changes of similar size.
- **Rework rate:** the share of changes that need a second review round, or a fix after merge.
- **Review findings caught before merge:** the CHANGES_REQUESTED findings in `07-review*.md` files that were addressed.
- **Escaped defects:** bugs found in QA or production that trace back to changes made with wish-forge.
- **Gate blocks:** pushes held for approval, secrets blocked and protected files kept safe.
- **Onboarding time:** how long a new developer takes to make a first merged change, with and without the project map.
- **Context spend:** harness usage per run, compared with the fixed cost from `wishforge tokens`.

No pilot figures exist yet. This document will be updated with them once a pilot has run.

## 3. Architectural blueprint and integration model

### 3.1 System context

```
┌──────────────┐   loadCatalog   ┌─────────┐  resolve   ┌──────────────┐
│  catalog/    │ ──────────────▶ │ Catalog │ ─────────▶ │ ordered items│
│  *.md, *.mjs │   validate      │  (Map)  │  requires  │  (deps first)│
└──────────────┘                 └─────────┘            └──────┬───────┘
                                                               │ adapter.render
                                                               ▼
┌──────────────┐  applyActions   ┌─────────┐  plan*     ┌──────────────┐
│ project files│ ◀────────────── │ Action[]│ ◀───────── │RenderedFile[]│
│ + lock.json  │  then writeLock │         │  vs lock   │  per target  │
└──────────────┘                 └─────────┘            └──────────────┘
                                                               ▲
                        harness at run time                    │
┌──────────┐  stdin JSON  ┌─────────┐ normalize ┌──────────┐   │ copied by
│ harness  │ ───────────▶ │ run.mjs │ ────────▶ │ gates/*  │ ──┘ the same
│ hook     │ ◀─────────── │ runtime │  respond  │ check()  │     pipeline
└──────────┘  exit/stdout └─────────┘           └──────────┘
```

wish-forge works in two separate phases:

- **At install time:** the `wishforge` command turns the catalog into native files for each harness and records them in the lockfile.
- **At run time:** the harness loads those files. It runs the agents with its own model, and it calls the hook runtime on tool calls, prompts, stops, session starts and compactions.

### 3.2 Repository layout

| Path                     | Role                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------ |
| `src/bin.ts`             | Process entry point. Builds the `Io` object and sets `process.exitCode`.                         |
| `src/cli.ts`             | Parses arguments, expands bundle flags, prints output, maps errors to exit codes.                |
| `src/catalog.ts`         | Loads and validates the catalog: frontmatter fields, names, placeholders, the `requires` graph.  |
| `src/frontmatter.ts`     | Splits a file into YAML frontmatter and body.                                                    |
| `src/placeholders.ts`    | `{{agents-dir}}`, `{{global-agents-dir}}`, `{{rules-location}}`, plus near-miss detection.       |
| `src/resolve.ts`         | Turns a short name into a full id and orders an item's requirements before it.                   |
| `src/ops.ts`             | The operations: `add`, `update`, `remove` and `status`. Builds plans and commits them.           |
| `src/plan.ts`            | Pure planning. Compares rendered files and harness configs with the disk and the lock.           |
| `src/apply.ts`           | The only module that writes item files: a writability pre-check, atomic writes, pruning.         |
| `src/lock.ts`            | Reads, validates and writes `.wishforge/lock.json`.                                              |
| `src/wiring.ts`          | Merges wishforge's hook entries into a harness's JSON hook config and strips them out again.     |
| `src/rules-wiring.ts`    | The `AGENTS.md` marker block (Codex) and the `opencode.json` `instructions` entries (OpenCode).  |
| `src/tokens.ts`          | Estimates the context that installed items add (`wishforge tokens`).                             |
| `src/doctor.ts`          | Health checks: the Node version, catalog validity, and whether the install matches the lock.     |
| `src/errors.ts`          | The error classes: `UsageError`, `CatalogError`, `LockError`, `ConfigError`, `ConflictError`.    |
| `src/types.ts`           | The shared types, including the `Adapter` contract.                                              |
| `src/adapters/*.ts`      | One module per harness. `shared.ts` holds the rendering helpers they share.                      |
| `catalog/agents/`        | 23 agents.                                                                                       |
| `catalog/skills/`        | Flows (`forge-quick`, `forge-full`) and memory commands (`forge-map`, `forge-lesson`, `forge-handoff`). |
| `catalog/rules/`         | 10 rules packs.                                                                                  |
| `catalog/hooks/`         | 5 hooks, each with `HOOK.md` and `gate.mjs`.                                                     |
| `catalog/runtime/hooks/` | The hook runtime: `run.mjs`, `runtime.mjs` and `opencode-plugin.js`.                             |
| `tests/`                 | Vitest suites: unit, CLI, end-to-end and content/doc consistency.                                |
| `docs/superpowers/`      | Original design specs and plans. They predate the rename, so they say forgeflow.                 |

### 3.3 The catalog

#### Item types

| Type      | On disk                                                 | Id form         | Key frontmatter                                                             |
| --------- | ------------------------------------------------------- | --------------- | --------------------------------------------------------------------------- |
| `agent`   | `catalog/agents/<name>.md`                              | `agent:<name>`  | `stage?`, `access` (`read-only`/`write`), `model-tier?`, `joins?`            |
| `skill`   | `catalog/skills/<name>/SKILL.md` and supporting files   | `skill:<name>`  | `user-invocable-only?`, `group?`, `requires?`                               |
| `rule`    | `catalog/rules/<name>.md`                               | `rule:<name>`   | `paths?` (globs; without it the pack applies to all work)                   |
| `hook`    | `catalog/hooks/<name>/HOOK.md` and `gate.mjs`           | `hook:<name>`   | `events` (`shell`, `write`, `prompt`, `stop`, `start`, `compact`), `group?` |
| `runtime` | `catalog/runtime/hooks/RUNTIME.md` and three sources    | `runtime:hooks` | none. It is never listed, and gets installed only as a requirement.          |

Classification is derived from the data. Nothing else records it:

- An agent with a `stage` is a **flow agent**. Without one, it is a **specialist**.
- A specialist with `joins: review` is run by the flows at REVIEW. `joins` requires `access: read-only` and no `stage`.
- `group: memory` puts a skill or hook in the `--memory` bundle. `--hooks` takes only hooks that have no group.
- Every hook gets `runtime:hooks` added to its `requires` automatically.

#### Validation

`loadCatalog` fails fast with a `CatalogError` that names the source file. It checks that:

- the frontmatter has only the fields allowed for the type;
- `name` matches `^[a-z][a-z0-9-]{0,62}$` and equals the file or folder name;
- `description` is 1–1024 characters and the body is not empty;
- each enum field (`stage`, `access`, `model-tier`, `joins`, `group`, `events`) holds an allowed value;
- rule `paths` contain no comma or backtick, because Cursor joins globs with commas and Codex quotes them in backticks;
- agent and skill bodies contain no placeholder outside the known three, including near-misses such as `{agents-dir}`;
- every `requires` names an existing item and the graph has no cycles. The cycle is reported as `a → b → a`.

#### Dependency resolution

`findId` accepts either a full id or a bare name. A bare name is tried against `agent:`, `skill:`, `hook:` and `rule:`. If more than one type has that name, the reference is ambiguous and is an error. `resolve` walks `requires` depth-first and returns items with their requirements first. Each item is marked `explicit` when the user named it, or when the lock already records it as explicit. That flag decides whether `remove` later sweeps it as an orphan.

### 3.4 Integration model: one adapter per harness

An adapter is a module that implements `Adapter` in `src/types.ts`. Each one is registered in one line in `src/adapters/index.ts`. wish-forge integrates with each harness only through files and configuration that the harness already supports. It adds no plugin to install and no service to run.

| Concern               | `claude`                                            | `codex`                                                  | `opencode`                                                      | `cursor`                                          |
| --------------------- | --------------------------------------------------- | -------------------------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------- |
| Agent file            | `.claude/agents/<n>.md`                             | `.codex/agents/<n>.toml`                                 | `.opencode/agents/<n>.md`                                       | `.cursor/agents/<n>.md`                           |
| Read-only enforced by | `tools: Read, Grep, Glob, Bash` (instructions only) | `sandbox_mode = "read-only"`                             | `permission: { edit: deny }`                                    | `readonly: true`                                  |
| Model tier            | `model: haiku/sonnet/opus`                          | the session model                                        | the session model                                               | the session model                                 |
| Skills                | `.claude/skills/<n>/`                               | `.agents/skills/<n>/`                                    | `.opencode/skills/<n>/`                                         | `.cursor/skills/<n>/`                             |
| User-only skill       | `disable-model-invocation: true`                    | not possible                                             | `metadata.opencode/autoinvoke: "false"`                         | `disable-model-invocation: true`                  |
| Rules                 | `.claude/rules/wishforge/<n>.md` with `paths`       | `.codex/wishforge/rules/<n>.md` and an `AGENTS.md` block | `.opencode/wishforge/rules/<n>.md` and an `opencode.json` entry | `.cursor/rules/wishforge-<n>.mdc` with `globs`    |
| Hook runtime          | `.claude/wishforge/`                                | `.codex/wishforge/`                                      | `.opencode/wishforge/` and `.opencode/plugins/wishforge.js`     | `.cursor/wishforge/`                              |
| Hook config           | `.claude/settings.json`                             | `.codex/hooks.json` (runner found via `git rev-parse`)   | none: the plugin is the wiring                                  | `.cursor/hooks.json`                              |
| Global root           | `~`                                                 | `~`                                                      | `~/.config/opencode`                                            | `~`, with no global rules (`globalRules = false`) |

Every rendered file carries a marker such as `managed by wishforge: agent:reviewer@0.1.0`. It is an HTML comment in Markdown, a `#` comment in TOML, and a `//` line in JavaScript. The marker is for people. Ownership is decided by the lockfile hashes, not by the marker.

Placeholders are filled per adapter (`fillPlaceholders` with the adapter's `places`). The result is that a flow skill installed for Codex looks for specialists in `.codex/agents`, and one installed for Claude Code looks in `.claude/agents`.

### 3.5 Install pipeline

#### Plan, then commit

All four operations in `ops.ts` follow the same two-phase shape.

**Plan.** This phase is pure and reads only from disk.

1. `readLock(base)` reads the lock. The base is `cwd`, or `home` with `--global`.
2. For each target, `adapter.render(item)` produces a `RenderedFile[]`.
3. `planInstall(root, files, recordedFiles)` classifies each file by comparing three sha256 values: the file on disk, the new content, and the hash in the lock.

   | Disk                        | Result                                                |
   | --------------------------- | ----------------------------------------------------- |
   | absent                      | `create`                                              |
   | equals new content          | `skip`                                                |
   | not in lock                 | `conflict`: exists and was not installed by wishforge |
   | in lock, hash differs       | `conflict`: was edited after install                  |
   | in lock, hash matches       | `update`                                              |
   | in lock, no longer rendered | `delete` if unedited, otherwise `keep`                |

4. `planRemove` gives `delete`, `keep` (edited) or `missing` for each recorded file.
5. Hook wiring (`planWire`/`planUnwire`) and rules wiring (`planRulesWiring`) add actions that edit harness config files.

**Commit** (`commit` in `ops.ts`).

1. If any plan has a `conflict` and `--force` was not given, a `ConflictError` is thrown before anything is written.
2. `--dry-run` returns here, after printing the plan.
3. `checkWritable` checks every directory that will be touched across all targets, so that a permissions problem fails before the first write.
4. For each target, `before` (unwire) runs, then the item actions, then `after` (wire).
5. `writeLock` runs **last**.

#### Lockfile

`.wishforge/lock.json`, version 1:

```json
{
  "version": 1,
  "wishforge": "0.1.0",
  "targets": {
    "claude": {
      "items": {
        "agent:reviewer": { "explicit": true, "files": [{ "path": ".claude/agents/reviewer.md", "sha256": "…" }] },
        "runtime:hooks": { "explicit": false, "files": [ … ], "wiring": { "path": ".claude/settings.json", "created": true } }
      },
      "rules": { "path": "AGENTS.md", "created": false, "manual": false }
    }
  }
}
```

- `explicit: false` marks a requirement. `remove` sweeps it when nothing remaining requires it.
- `wiring.created` and `rules.created` record whether wishforge created the config file, so wishforge knows whether it may delete the file when only the skeleton is left.
- A target with no items is dropped. When no targets remain, the lock is deleted, and so is `.wishforge/` if it is empty.

#### Operation specifics

- **`add`** resolves the references, preserves `explicit` from the lock, and installs. Naming `runtime:hooks` directly is refused. Hooks and the runtime with `--global` are refused, because hooks are per project. Rules with `--global` on Cursor are refused.
- **`update`** re-renders installed items only. It never installs a requirement that the catalog added later; that is `add`'s job. Items no longer in the catalog are reported as skipped and left alone.
- **`remove`** accepts full ids of items that left the catalog. Bundle members (`--specialists` and the like) that another installed item still requires are kept, and the output says so. Removing an item that something else requires is an error. After removal, orphaned requirements are swept in a fixed-point loop. When no target keeps the runtime, `.wishforge/local/gate-state.json` is deleted.
- **`status`** and **`doctor`** reuse `planRemove`'s classification to report each file as `ok`, `edited` or `missing`, and `wiringState`/`rulesState` to report the config entries.

#### Rules wiring

Claude Code and Cursor load rule files natively. The other two need help:

- **Codex** (`kind: 'block'`). The rules are listed in `AGENTS.md` (`.codex/AGENTS.md` for global installs) between `<!-- wishforge:rules:start -->` and `<!-- wishforge:rules:end -->`. A marker counts only on a line of its own. Damaged markers (a count other than one start and one end, or the end before the start) are a `ConfigError`. Text outside the markers is never touched.
- **OpenCode** (`kind: 'json'`). wishforge adds entries to the `instructions` list in `opencode.json`. Which entries it wants depends on what is installed: the rules glob if any rule is installed, and the memory globs if `hook:session-memory` is. A project that has only `opencode.jsonc`, or an `opencode.json` that is a link to a file outside the project, is never edited. When the user adds the entries by hand, wishforge records `manual: true` and moves on.

### 3.6 Hook runtime

The runtime is shipped JavaScript, run by the harness on every hook event.

```
harness ── stdin JSON ──▶ run.mjs <harness>
                              │ import runtime.mjs, loadGates(gates/*.mjs)
                              ▼
                         normalize(harness, payload) ─▶ GateEvent[]
                              │   shell | write | prompt | stop | start | compact
                              ▼
                         for each event:
                           selfProtect(event)   ── blocks first
                           for each gate (sorted by file name):
                             gate.check(event, ctx) → { block | note | context | tell }
                           first block wins
                              ▼
                         respond(harness, outcome) ─▶ { code, stdout, stderr }
```

- **`normalize`** maps each harness's payload to neutral events. Examples: Claude Code `PreToolUse` with `Bash` becomes `shell`, and with `Write`/`Edit`/`MultiEdit`/`NotebookEdit` becomes `write`. Codex `apply_patch` is parsed into one `write` per file. Cursor `preToolUse`/`Shell` becomes `shell`. Each OpenCode plugin hook (`tool`, `prompt`, `compact`) is mapped the same way. Paths are made relative to the project root.
- **`ctx`** passed to gates holds `root`, `harness`, `config` (from `.wishforge/config.json`, with regexes compiled), `run`/`runs` (active flow runs found from `.wishforge/runs/*/state.md`), `state` (a JSON store in `.wishforge/local/gate-state.json`), `session`, `now` and `matchesGlob`.
- **`respond`** shapes the outcome for each harness:
  - Claude Code and Codex: exit 2 with stderr to block; `hookSpecificOutput.additionalContext` to add context; `{decision: "block", reason}` on stop to send a reminder.
  - Cursor: `permission: deny`, `additional_context`, `followup_message`, and `user_message` on compaction.
  - OpenCode: the plugin throws to block, and pushes into `output.context` on compaction.

| Gate              | Events                        | Mechanism                                                                                                                                                                                                                                                                                                                         |
| ----------------- | ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `approval-gate`   | shell, write, prompt          | While any active run lacks approval, blocks release commands (`git push`, publish, `kubectl apply` and others, plus `releaseCommands`). Approval is recorded only by the **prompt hook**: when the user's message starts with `approve` and a run's `state.md` says it is waiting at HUMAN_APPROVAL or SHIP, the gate writes `09-approval.md`. Agents are blocked from writing or shell-touching that file. |
| `secret-guard`    | write                         | Blocks new text that matches known credential formats, unless the line contains `wishforge-allow-secret` or matches `secretAllow`.                                                                                                                                                                                                  |
| `protected-paths` | write                         | Blocks writes to `.env*` (but not templates), `.envrc`, `*.pem`, `*.key` and SSH private keys, plus `protectedPaths` globs.                                                                                                                                                                                                          |
| `test-reminder`   | write, shell, stop            | Tracks edits since the last test command, in gate state. At stop, sends one reminder.                                                                                                                                                                                                                                              |
| `session-memory`  | start, compact, write, prompt | Records each session's changed files and last prompts (with credentials redacted) in `.wishforge/local/session.{json,md}`. At start and compaction, returns a memory block: lessons, map, handoff and the last session, each capped (2400/3600/1400/1200 characters, 9800 total). Handoff and record older than 7 days are dropped; a map older than 30 days is flagged. It never blocks. |

### 3.7 Flow runs as shared state

The flows (`forge-quick`, `forge-full`) are skills: instructions for the harness's model, which acts as the orchestrator. Their only contract with the runtime is the run directory, `.wishforge/runs/<YYYYMMDD-HHMM>-<slug>/`:

- `state.md` holds `status` and the current `stage`. `findRuns` reads it to decide which runs are active. A run is active when its status starts with `running` and `state.md` changed in the last 24 hours, or when its status starts with `waiting for user`, at any age. A run is approved when `09-approval.md` contains `decision: approved`.
- Stage outputs are numbered files (`01-requirement.md` … `07-review-<agent>.md`, `08-release-gate.md`).
- `09-approval.md` is written only by `approval-gate`.

This is what makes a run resumable in another session or another harness, and it leaves an audit trail of every stage.

## 4. Enterprise guardrails (security, governance and cost)

### 4.1 Security

| Control                           | How it works                                                                                                                                                                         |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| No model or network access        | wish-forge never calls a model or a network service. Source code and prompts stay with the harness the organization already approved.                                               |
| No third-party code at run time   | The installed hooks import only Node built-ins. The command has one runtime dependency (`yaml`).                                                                                    |
| Secrets kept out of files         | `secret-guard` blocks agent writes that contain AWS, GitHub, Slack, Stripe, Anthropic or OpenAI keys, or PEM private keys.                                                          |
| Sensitive files protected         | `protected-paths` blocks agent writes to `.env` files, `.envrc`, keys and certificates, plus any globs the team adds.                                                               |
| Guardrails cannot be switched off by the agent | `selfProtect` runs before every gate. It blocks agent edits to the hook runner, the hook config, `.wishforge/config.json` and the lockfile, and it blocks `wishforge remove`. |
| Safe file handling                | Writes are atomic and keep the existing file mode. A config that links to a file outside the project is never edited.                                                              |
| Lockfile as untrusted input       | The lockfile is shared through git, so absolute paths, `..` segments and backslashes are rejected before any path is used for deletion.                                             |
| Private session data              | Recorded prompts live in `.wishforge/local/`, which ignores itself in git. Text that looks like a credential is stored as `[redacted]`.                                             |

### 4.2 Governance

- **Human approval before release.** In a flow run, `approval-gate` blocks `git push`, publish and deploy commands until a person types `approve`. The approval is recorded by the hook from the person's own message, never by the agent.
- **Audit trail.** Each flow run keeps every stage's output, every reviewer's verdict and the approval record in `.wishforge/runs/`.
- **Standards as code.** Rules packs put the organization's coding standards in front of the model for every task, and `standards-reviewer` checks changes against them, quoting the rule each finding breaks.
- **Least privilege for agents.** Agents that only review or analyze are installed read-only. Codex, OpenCode and Cursor enforce this; on Claude Code it relies on the agent's tool list and instructions.
- **Controlled change to the installed set.** The lockfile records what is installed and the hash of every file. wish-forge never overwrites or deletes a file someone edited unless `--force` is given, and `wishforge doctor` reports any drift.
- **Reviewed project memory.** The lessons file and project map are committed, so changes to them go through code review like any other change.

### 4.3 Cost

wish-forge's only running cost is the context its instructions add to the harness's model. It is fixed, small and measurable:

- **Every session:** the list of agents and skills the harness can call, the always-on rules packs and the memory block. With all 23 agents and the `common` pack installed for Claude Code, this is about 2,074 tokens.
- **When used:** each agent's own instructions, 396 to 982 tokens, and a flow's instructions when it starts, about 2,000 tokens.
- **Model tiers:** on Claude Code each agent is pinned to a tier. Eleven agents that need judgment (planner, analyzer, architect, reviewer and the security, performance and database reviewers among them) use Opus. Eleven, including builder, tester and fixer, use Sonnet, and `feedback` uses Haiku. The strongest model is spent only where judgment matters most.
- **Opt-in reviewers:** each review specialist adds one subagent run to every review round. Teams install only the ones they need.
- **Visibility:** `wishforge tokens` reports the estimate for any project. The harness's own usage view shows the actual spend.

### 4.4 Known limits

The guardrails raise the bar. They are not a sandbox:

- Shell commands are matched by pattern. A script that pushes, or an obfuscated command, is not caught.
- `secret-guard` and `protected-paths` see file-writing tools only, not files changed by a shell command.
- If the hook runner crashes, the action goes through. This is deliberate, so that a broken hook never blocks a developer, and `wishforge doctor` checks the wiring.
- Rules packs and memory are guidance to a model. Nothing forces the model to follow them.
- Codex runs project hooks only after the developer trusts them with `/hooks`.

## 5. Benchmark performance and real-world use cases

### 5.1 Measured performance

Measured on 5 November 2026 with wish-forge 0.1.0, on a 4-core Linux workstation with Node 22, in an empty git repository. Each install command targeted all four harnesses at once.

| Operation                                                    | Time       |
| ------------------------------------------------------------ | ---------- |
| `add --flow full` (12 agents, 1 flow, × 4 harnesses)         | 161 ms     |
| `add --specialists` (12 agents × 4 harnesses)                | 174 ms     |
| `add --hooks --memory` (5 hooks, runtime, 3 commands, wiring) | 145 ms     |
| `add common typescript` (2 rules packs, `AGENTS.md`, `opencode.json`) | 125 ms |
| `update` (everything installed: 151 files)                   | 141 ms     |
| `status`                                                     | 112 ms     |
| `doctor`                                                     | 128 ms     |
| One hook call (secret-guard blocking a write)                | 45–50 ms   |
| One hook call (an ordinary write, allowed)                   | 48–53 ms   |

About 27 ms of each hook call is Node starting up. The gates themselves add about 20–25 ms to each tool call the agent makes.

### 5.2 Context cost

Estimated by `wishforge tokens` for Claude Code, at about 4 characters per token:

| Item                                           | Tokens |
| ---------------------------------------------- | -----: |
| Every session: all 23 agents listed            |  1,150 |
| Every session: `common` rules pack             |    800 |
| Every session: total with both                 | ~2,074 |
| Quick flow, one full pass (fixed instructions) | ~5,800 |
| Full flow, one full pass (fixed instructions)  | ~7,980 |
| All five review specialists, per review round  |  3,784 |

[token-usage.md](token-usage.md) breaks these down by stage. The task cost, which is the code each agent reads and writes, depends on the task and is shown in the harness.

### 5.3 Quality of the tool itself

- 1,397 automated tests in 59 files cover the catalog, every adapter, planning, the lockfile, wiring, the hook runtime and each gate, and the README's consistency with the catalog.
- On 5 November 2026, 1,389 pass. The 8 that fail are in the session-memory block tests, where the handoff section goes missing. They fail the same way without any change, and are open for investigation.
- `wishforge doctor` validates the catalog and the installed files in every project.

### 5.4 Not yet measured

- The checks in each harness itself ([verification.md](verification.md)) have not been run. The tests prove that wish-forge writes well-formed files, not that every harness loads them as intended.
- No pilot has measured lead time, rework or escaped defects yet. Section 2.4 lists the KPIs to collect.

### 5.5 Use cases

These are the situations wish-forge is designed for:

| Use case                     | What the team does                                                                                       | Result                                                                                               |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Everyday feature or fix      | `/forge-quick <request>`                                                                                 | A planned, tested and reviewed change, with every stage saved in the run folder                      |
| Risky or customer-facing release | `/forge-full <request>`, with gates installed                                                        | Architecture and test stages, a release gate, and no deploy until a person approves                  |
| Security-sensitive code      | Install `security-reviewer` (and `database-reviewer` for schema work)                                    | Every review round includes a focused security verdict                                               |
| Mixed-tool teams             | `wishforge add … --target claude,codex,cursor`                                                           | The same agents, flows and standards in every developer's harness                                    |
| Coding standards across projects | Install `common` and the stack's packs, plus `standards-reviewer`                                    | Standards in the model's context, and a reviewer that quotes the rule a change breaks                |
| New joiner or new session    | `--memory`, then `/forge-map` once                                                                       | Each session starts with the project map, team lessons and the last handoff note                     |
| Legacy code clean-up         | `refactorer`, `test-strategist`, `debugger`                                                              | Behavior-preserving refactors with tests run before and after, and root-cause analysis of failures   |

## 6. Deployment and extensibility

### 6.1 Build and distribution

esbuild bundles `src/bin.ts` into `dist/bin.js` (ESM, Node 20, with dependencies kept external). `tsc` only type-checks. The catalog ships as it is, beside `dist/`, and `cli.ts` finds it with `new URL('../catalog', import.meta.url)`. Today the command is installed from the git repository with `npm install && npm link`.

### 6.2 Deployment model

| Scope            | Where                       | Who it serves                                                         | What can go there                         |
| ---------------- | --------------------------- | --------------------------------------------------------------------- | ----------------------------------------- |
| Project          | The repository              | Everyone who clones it; the files and lockfile are committed          | Everything                                |
| Global (`--global`) | The developer's home folder | That developer, in every project                                   | Agents, skills and rules (not on Cursor)  |

The recommended rollout for a team:

1. A tech lead installs the chosen bundles in the project and commits `.wishforge/lock.json`, `.wishforge/config.json`, `.wishforge/memory/` and the harness folders.
2. Teammates pull. They need Node 20 for the hooks, and do not need wish-forge itself.
3. The lead runs `wishforge update` after upgrading wish-forge, and commits the result.

### 6.3 Errors and exit codes

| Exit | When                                                                                                      |
| ---- | --------------------------------------------------------------------------------------------------------- |
| 0    | Success, including a dry run.                                                                             |
| 1    | `ConflictError`, `CatalogError`, `LockError`, `ConfigError`, an I/O failure, or a failed `doctor` check. |
| 2    | `UsageError` or an argument-parse error.                                                                  |

`ConflictError` lists every conflicting file per target and states that nothing was written.

### 6.4 Tests

The tests are Vitest suites in `tests/`, grouped by feature (`hook-*`, `rule-*`, `memory-*`, `map-*`, `specialist-*`, `minors-*`):

- **Unit tests** cover each module (`plan`, `lock`, `wiring`, `rules-wiring`, `placeholders`, `frontmatter`, `resolve`).
- **CLI and e2e tests** run `main()` against temporary directories, and the built `dist/bin.js` for hooks.
- **Content and doc tests** assert catalog invariants. Examples: both flow skills name the same `joins: review` specialists; the README tables match the catalog; duplicated constants stay identical.

`npm test` builds first, because some tests run the bundled binary. Run `npm run typecheck` and `npm run lint` as well before committing.

### 6.5 Extending

Most extensions need no TypeScript at all: a new agent, rules pack or flow is one Markdown file in the catalog.

| To add                  | Do                                                                                                                                                                                                         |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| An agent, skill or rule | Add the file to `catalog/`. Run `wishforge doctor`, then `npm test`. The content and doc tests will tell you which README tables to update.                                                                 |
| A gate                  | Add `catalog/hooks/<name>/HOOK.md` and `gate.mjs`, which exports `check(event, ctx)` and imports only `node:` built-ins. Describe the event and context shapes in JSDoc.                                     |
| A harness               | Add `src/adapters/<name>.ts`, implementing `Adapter`, and register it in `src/adapters/index.ts`. If it has hooks, extend `normalize` and `respond` in `runtime.mjs` and `WIRING_FILES` for `selfProtect`. |
| A gate event            | Add it to `EVENTS` in `catalog.ts`, to `normalize`, and to each adapter's wiring entries.                                                                                                                  |

Changes that extend wish-forge must keep its invariants:

- **wish-forge never silently overwrites or deletes a file it did not write or that was edited.** Such files are conflicts or `keep`. `--force` overrides this.
- **The lock is written last.** After a crash the lock never claims files that were not written.
- **Wire after files, unwire before files.** A harness config never points at a runner that is missing.
- **Wiring edits only wishforge's entries.** A hook handler is "ours" when its `command` contains the adapter's `runner` path. Everything else in the config is kept.
- **Shipped hook code fails open** and imports only Node built-ins. `tokens.ts` mirrors the session-memory limits (`MEMORY_LIMITS`), and a test keeps the two in step.
- **The home folder is not a project.** `add`, `update` and `remove` in `$HOME` without `--global` are refused.

The [user guide](user-guide.md), section 6.4, describes the contribution process step by step.
