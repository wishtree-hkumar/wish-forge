# wish-forge user guide

This guide walks through using `wishforge` in a real project, from install to everyday use, and ends with how to enhance and contribute to it (section 12). For every option, item and file location, see the [README](../README.md). For how wish-forge works inside, see [architecture.md](architecture.md).

## 1. What you get

wish-forge installs ready-made coding agents and workflows into the AI coding tool you already use: Claude Code, Codex, OpenCode or Cursor. Each tool is called a _harness_ below.

| You want                                         | Install                                     |
| ------------------------------------------------ | ------------------------------------------- |
| A guided change: define, plan, build, test, review | a **flow**: `--flow quick` or `--flow full` |
| One expert on demand (security, perf, docs …)    | a **specialist**, such as `security-reviewer` |
| Your stack's coding standards always in view     | **rules packs**, such as `common typescript`  |
| Hard stops on secrets, `.env` writes, unapproved pushes | **quality gates**: `--hooks`          |
| Sessions that remember the project               | **session memory**: `--memory`              |

wish-forge only writes files. Your harness runs the agents with its own model and account.

## 2. Install

You need Node 20 or newer.

```bash
git clone git@github.com:wishtree-hkumar/wish-forge.git
cd wish-forge
npm install     # also builds dist/bin.js
npm link        # puts `wishforge` on your PATH
wishforge --version
```

- **Upgrade:** run `git pull && npm install`. Then, in each project, run `wishforge update`.
- **Uninstall the command:** run `npm rm -g wish-forge`.
- **Coming from forgeflow?** Run `forgeflow remove …` with the old build in each project first, then reinstall with `wishforge`.

## 3. Your first project in five minutes

Run every command from the **root of the project** you want the agents in, not from your home folder.

```bash
cd ~/code/my-app
wishforge list                                   # see what is available
wishforge add --flow quick --target claude --dry-run   # preview
wishforge add --flow quick --target claude       # install
wishforge status                                 # confirm
```

Then open the project in your harness and start the flow:

| Harness     | Start the quick flow       |
| ----------- | -------------------------- |
| Claude Code | `/forge-quick <request>`   |
| Cursor      | `/forge-quick <request>`   |
| OpenCode    | `/forge-quick <request>`   |
| Codex       | `$forge-quick <request>`   |

Example: `/forge-quick add a --verbose flag to the export command`.

Using more than one harness? Give them all at once: `--target claude,codex,cursor`.

## 4. Running a flow

### 4.1 Quick flow: everyday changes

The stages are **DEFINE → PLAN → BUILD → VERIFY → REVIEW → SHIP**.

1. The orchestrator creates a run folder, `.wishforge/runs/<date>-<slug>/`, and tells you its path.
2. Each stage is delegated to its agent. The agent's output is saved as a numbered file, such as `01-requirement.md` or `03-plan.md`.
3. If VERIFY fails, `fixer` repairs the code and `tester` runs again.
4. REVIEW runs `reviewer`, plus any review specialists you have installed. If any of them requests changes, the flow goes back to BUILD.
5. SHIP runs `release-gate` and asks you to confirm. The quick flow **does not deploy**.

### 4.2 Full flow: larger or riskier work

```bash
wishforge add --flow full --target claude
```

Start it with `/forge-full <request>`. It adds REQUIREMENT, ANALYZE, ARCHITECT, a TEST ⇄ FIX loop, RELEASE_GATE, **HUMAN_APPROVAL**, DEPLOY and FEEDBACK.

At HUMAN_APPROVAL the flow stops and waits. To go on to DEPLOY, reply with a message starting with `approve`. Anything else declines.

### 4.3 Resuming a run

Every run keeps its state in `.wishforge/runs/<run>/state.md`. To continue in a new session, or in a different harness, start the flow again and point it at that folder:

```
/forge-full continue the run in .wishforge/runs/20261104-1015-export-verbose-flag
```

To abandon a run, set `status: stopped` in its `state.md`.

### 4.4 Adding reviewers to the flows

Installed review specialists join REVIEW automatically:

```bash
wishforge add security-reviewer performance-reviewer --target claude
# or every specialist:
wishforge add --specialists --target claude
```

Each one writes `07-review-<name>.md`. Each also adds one more agent run to every review round, so install only the ones you need.

### 4.5 Using an agent on its own

Every agent works outside a flow. Ask your harness, for example: _"Use the debugger agent on the failing test in `tests/export.test.ts`."_

## 5. Coding standards (rules packs)

```bash
wishforge add common typescript react --target claude,codex
wishforge list --type rule
```

- `common` applies to all work. Language packs apply to their file types.
- If a pack disagrees with your project's own convention, your convention wins. The packs say so themselves.
- To check a change against the packs, install `standards-reviewer`.
- On Codex, wish-forge lists the packs in a marked block in `AGENTS.md`. Keep your own text **outside** the `<!-- wishforge:rules:… -->` markers, because text between them is rewritten.

## 6. Quality gates

```bash
wishforge add --hooks --target claude          # all four gates
wishforge add secret-guard protected-paths --target cursor
```

| Gate              | You will notice it when…                                                        |
| ----------------- | ------------------------------------------------------------------------------- |
| `approval-gate`   | during a flow, the agent's `git push` or deploy is blocked until you type `approve` |
| `secret-guard`    | the agent tries to write an API key or private key into a file                  |
| `protected-paths` | the agent tries to edit `.env`, `*.pem` or another protected path               |
| `test-reminder`   | the agent edited code and ended its turn without running tests                  |

### Tuning them

Create `.wishforge/config.json` and commit it:

```json
{
  "releaseCommands": ["\\bmake\\s+deploy\\b"],
  "protectedPaths": ["migrations/**", "package-lock.json"],
  "secretAllow": ["EXAMPLE_[A-Z0-9]+"],
  "testCommands": ["\\bmake\\s+check\\b"]
}
```

- If `secret-guard` blocks something harmless, add `wishforge-allow-secret` to that line.
- Agents cannot edit this file, the hook config or the gate scripts while gates are installed. You make those changes yourself.
- **Codex only:** the project must be a git repository, and you must trust the hooks once with `/hooks`.

Gates raise the bar; they are not a sandbox. The README lists what they do not catch.

## 7. Session memory

```bash
wishforge add --memory --target claude
```

This gives every new or compacted session a short briefing about the project. Use it as a loop:

1. **Map the project once:** run `/forge-map`. The agent writes `.wishforge/memory/map.md`. Review it like code and commit it. Run it again when the project changes shape; sessions warn you once the map is more than 30 days old.
2. **Teach it as you go:** run `/forge-lesson <fact>`, for example _"tests need `DB_URL` set to the test database"_. Lessons go in `.wishforge/memory/lessons.md`, which you commit. The agent also adds a lesson by itself when you correct it, and tells you.
3. **Hand off at the end of a day:** run `/forge-handoff`. The agent writes `.wishforge/local/handoff.md` for the next session. The file is private and not committed.

`.wishforge/local/` keeps your recent prompts and gate state. It ignores itself in git, but other copies of the folder, such as a container build, still include it.

## 8. Keeping things current

| Task                                    | Command                                            |
| --------------------------------------- | -------------------------------------------------- |
| What is installed here?                 | `wishforge status`                                 |
| Is everything healthy?                  | `wishforge doctor`                                 |
| Refresh after upgrading wish-forge      | `wishforge update` (`--dry-run` to preview)        |
| Refresh one item only                   | `wishforge update reviewer`                        |
| Remove an item                          | `wishforge remove reviewer --target claude`        |
| Remove a whole bundle                   | `wishforge remove --specialists --target claude`   |
| How much context does this add?         | `wishforge tokens` (`--json` for scripts)          |
| Install for every project of yours      | add `--global`. This works for agents, skills and rules, but not for gates, memory or Cursor rules. |

- `update` refreshes what is installed. It never adds new items. If a newer catalog adds something to a bundle, run the `add` command again.
- A file you edited after install is **never** overwritten or deleted unless you pass `--force`. `status` shows such files as `edited`.
- `remove` also removes requirements that nothing else needs. If something still needs an item, `remove` keeps it and tells you.
- Your memory files are never deleted by `remove`.

## 9. Working as a team

Commit these files so teammates get the same setup:

| Commit                                  | Why                                                  |
| --------------------------------------- | ---------------------------------------------------- |
| `.wishforge/lock.json`                  | What is installed, for each harness                  |
| `.wishforge/config.json`                | Gate settings                                        |
| `.wishforge/memory/`                    | Lessons and the project map                          |
| The installed harness files (`.claude/`, `.codex/`, …) | The agents themselves                     |
| `.wishforge/runs/`                      | Optional: a record of past runs                      |

Do **not** commit `.wishforge/local/`; it already ignores itself. Teammates need Node 20 for the gates, and do not need wish-forge itself unless they change what is installed.

Review changes to `.wishforge/memory/` as carefully as code. Every teammate's agent reads them.

## 10. Troubleshooting

| You see                                                                 | Do                                                                                                                         |
| ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `N file(s) would be overwritten … Nothing was written. Re-run with --force` | Those files were edited, or were not installed by wish-forge. Keep your edits, or re-run with `--force` to replace them. |
| `this is your home folder, where --global installs live`                | `cd` into a project folder, or add `--global`.                                                                             |
| `--target is required`                                                  | `add` and `remove` need `--target claude`, `codex`, `opencode` or `cursor`.                                                |
| `"x" is ambiguous: use agent:x or skill:x`                              | Use the full id it suggests.                                                                                               |
| `.wishforge/lock.json is not valid JSON` / `unsupported format`          | Fix the file (often a merge conflict), or delete it and reinstall.                                                         |
| `contains an unsafe file path`                                          | Someone edited the lockfile by hand. Fix the path, or delete the lockfile.                                                  |
| `AGENTS.md has damaged wishforge markers`                               | Restore exactly one start marker and one end marker, or delete both markers and the text between them, then re-run.       |
| `opencode.jsonc exists and opencode.json does not`                      | Add the printed entry to `instructions` in `opencode.jsonc` by hand, then re-run.                                         |
| `… is a symbolic link to a file outside the project`                    | wish-forge will not edit it. Make the printed change by hand, or replace the link.                                         |
| `cannot remove X: Y requires it`                                        | Remove `Y` first, or remove both together.                                                                                 |
| `wishforge doctor` shows `FAIL … is missing` / `edited`                 | Run `wishforge update` to restore missing files, or `update --force` to replace edited ones.                               |
| `hook wiring … is missing`                                              | Run `wishforge update`. This often happens after upgrading from a version without session memory.                          |
| Gates do nothing in Codex                                               | Make sure the project is a git repository, then run `/hooks` in Codex and trust the hooks.                                  |
| `wishforge hook failed and was skipped`                                 | The runner crashed, and the action went through. Run `wishforge doctor`, and check that Node 20 or newer is on your PATH.   |
| A push is blocked but the run was abandoned                             | Set `status: stopped` in that run's `state.md`.                                                                             |

Exit codes: `0` means success, `1` means an error or a failed doctor check, and `2` means a usage error.

## 11. Harness notes

- **Claude Code:** sets each agent's model (haiku, sonnet or opus) from its tier. Read-only agents keep `Bash`, so "read-only" there relies on the agent's instructions.
- **Codex:** start flows with `$forge-…`. Read-only agents run in a read-only sandbox, so `debugger` may be unable to run the failing command. Nothing stops the model from starting `forge-map` by itself.
- **OpenCode:** every installed rules pack, and all memory files, are always in context. `test-reminder` does nothing. Notes from gates are not shown to the agent, though blocks are.
- **Cursor:** there are no user-level rules (`--global`), and memory cannot be re-injected after compaction; you are told which files to point the agent at instead.

[`docs/verification.md`](verification.md) lists the manual checks to run in each harness.

## 12. Enhancing wish-forge and contributing

Anyone can add an agent, a rules pack, a gate or a whole harness. Most improvements are a single Markdown file in `catalog/`; no TypeScript is needed.

### 12.1 Set up a working copy

```bash
git clone git@github.com:wishtree-hkumar/wish-forge.git
cd wish-forge
npm install          # installs dev tools and builds dist/bin.js
npm link             # your `wishforge` now runs this checkout
npm test             # make sure you start from green
```

Create a branch for your change: `git checkout -b add-rust-rules`.

To try your change in a real project, rebuild, then install from the scratch project:

```bash
npm run build                            # in wish-forge
cd ~/scratch/demo && wishforge add <your-item> --target claude --dry-run
```

### 12.2 What you can add

| To add           | Create                                                         | Notes                                                                                                                                                         |
| ---------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A specialist     | `catalog/agents/<name>.md`                                     | Leave out `stage`. Set `access: read-only` or `write`. Add `joins: review` if the flows should run it at REVIEW, and name it in both flow skills.            |
| A flow agent     | `catalog/agents/<name>.md` with a `stage`                      | Stages are fixed in `src/catalog.ts` (`STAGES`). Wire it into the flow skill that runs that stage.                                                           |
| A command / flow | `catalog/skills/<name>/SKILL.md` (plus any supporting files)   | List the agents it needs under `requires`. Set `user-invocable-only: true` if only a person should start it.                                                 |
| A rules pack     | `catalog/rules/<name>.md`                                      | Optional `paths` list of globs, one per entry, no commas or backticks. Keep it under 6,000 bytes. Defer to the project's own conventions.                     |
| A quality gate   | `catalog/hooks/<name>/HOOK.md` and `gate.mjs`                  | `gate.mjs` exports `check(event, ctx)` and imports only `node:` built-ins. Return `{ block }`, `{ note }`, or nothing. Never throw on bad input: gates fail open. |
| A harness        | `src/adapters/<name>.ts`, registered in `src/adapters/index.ts` | Implement the `Adapter` type in `src/types.ts`. For hooks, extend `normalize` and `respond` in `catalog/runtime/hooks/runtime.mjs`.                           |

Agent and skill bodies may use `{{agents-dir}}`, `{{global-agents-dir}}` and `{{rules-location}}`; each harness fills in its own folders. Copy an existing item of the same kind as your starting point. A minimal specialist looks like this:

```markdown
---
name: rust-reviewer
description: Reviews Rust changes for ownership, error handling and unsafe code, and gives an APPROVE or CHANGES_REQUESTED verdict.
access: read-only
model-tier: strong
---

## Role

…

## Procedure

…

## Output

…
```

The frontmatter fields for each type are described in [architecture.md](architecture.md), section 3, and in the specs in `docs/superpowers/specs/`.

### 12.3 Check your change

```bash
wishforge doctor      # validates the catalog: names, fields, placeholders, requires
npm test              # builds, then runs every test
npm run typecheck
npm run lint
npm run format        # prettier
```

- The content and doc tests compare the README with the catalog. If you add an item, they tell you which README table to update.
- Add a test for new logic in `src/` or in a gate, beside the existing tests for that area (`tests/hook-*.test.ts` for gates, `tests/rule-*.test.ts` for rules, and so on).
- For a new agent, flow or harness, run the relevant checks in [verification.md](verification.md) in the harness itself: the tests prove the files are well formed, not that the harness loads them.

### 12.4 Send it in

1. Commit with a short, plain subject in the imperative, matching the history: `Add a Rust rules pack`, not `feat: rust`.
2. Push your branch and open a pull request against `main`. Say what the change does, why, and which harnesses you tried it in.
3. Keep one change per pull request. A new item plus its README rows and tests is one change.

### 12.5 Ground rules

- wish-forge never calls a model. Keep it that way: it only writes files.
- Never overwrite or delete a user's file without `--force`. Anything that edits a harness config must touch only wishforge's own entries.
- Shipped hook code runs in other people's projects: no dependencies, no network, fail open.
- Write agent and rule text for the model that will read it: direct, specific, and short. Every word costs context in every session (`wishforge tokens` shows how much).

For how the pieces fit together, read [architecture.md](architecture.md) before changing `src/`.
