# wish-forge user guide

This guide is for developers and team leads who use wish-forge in their projects. It follows the accelerator documentation structure: overview, business impact, architecture and integration, guardrails, performance and use cases, then deployment and extensibility. For every option, item and file location, see the [README](../README.md). For how wish-forge works inside, see [architecture.md](architecture.md).

## 1. Overview

wish-forge is Wishtree's accelerator for AI-assisted software delivery. It installs ready-made coding agents, delivery workflows, coding standards and safety hooks into the AI coding tool you already use: Claude Code, Codex, OpenCode or Cursor. Each tool is called a _harness_ below.

| You want                                                | Install                                       |
| ------------------------------------------------------- | --------------------------------------------- |
| A guided change: define, plan, build, test, review      | a **flow**: `--flow quick` or `--flow full`   |
| One expert on demand (security, performance, docs …)    | a **specialist**, such as `security-reviewer` |
| Your stack's coding standards always in view            | **rules packs**, such as `common typescript`  |
| Hard stops on secrets, `.env` writes, unapproved pushes | **quality gates**: `--hooks`                  |
| Sessions that remember the project                      | **session memory**: `--memory`                |

wish-forge only writes files. Your harness runs the agents with its own model and account, so no code or prompt leaves the tool your organization already approved.

## 2. Business impact and ROI metrics

### 2.1 What changes for your team

- **The same process for everyone.** Every developer gets the same agents and stages, whichever harness they use.
- **Reviews before code reaches a person.** Each change gets a general review, and optionally security, performance, database, accessibility and standards reviews, before you see it.
- **Fewer costly mistakes.** Gates stop secrets being written into files, keep agents away from `.env` and key files, and hold pushes and deploys until a person approves.
- **Faster starts.** A committed project map and lessons file brief every new session, and every new teammate.
- **A record of every change.** Each flow run saves its requirement, plan, test results, review verdicts and approval.

### 2.2 Measuring the return

wish-forge has no licence cost. Its running cost is the extra model context its instructions add, which you can see for your own project:

```bash
wishforge tokens
```

One pass of the quick flow adds about 5,800 tokens of fixed instructions, and the full flow about 7,980. The harness's usage view shows the full spend, including the code the agents read.

To measure the benefit, compare a pilot period with the period before it:

| KPI                         | How to collect it                                                                       |
| --------------------------- | --------------------------------------------------------------------------------------- |
| Lead time                   | Time from request to merged change, for changes of similar size                         |
| Rework rate                 | Changes needing a second review round, or a fix after merge                             |
| Findings caught before merge | CHANGES_REQUESTED findings in the run folder's `07-review*.md` files                   |
| Escaped defects             | Bugs found in QA or production that trace back to changes made with wish-forge          |
| Gate blocks                 | Pushes held for approval, secrets blocked and protected files kept safe                 |
| Onboarding time             | A new developer's time to a first merged change                                         |

The [architecture document](architecture.md), section 2, gives the full ROI model. No pilot figures exist yet.

## 3. Architectural blueprint and integration model

### 3.1 How it fits together

```
   catalog (written once)          wishforge add …            your project
┌──────────────────────────┐   ┌──────────────────────┐   ┌───────────────────────┐
│ 23 agents · 5 commands   │──▶│ compiles each item   │──▶│ .claude/  .codex/     │
│ 10 rules packs · 5 hooks │   │ for each harness,    │   │ .cursor/  .opencode/  │
└──────────────────────────┘   │ records it in a lock │   │ .wishforge/lock.json  │
                               └──────────────────────┘   └───────────┬───────────┘
                                                                      │ loads
                                                          ┌───────────▼───────────┐
                                                          │ your harness runs the │
                                                          │ agents; hooks guard   │
                                                          │ tool calls and pushes │
                                                          └───────────────────────┘
```

wish-forge integrates only through files and settings that each harness already supports. It installs no extra plugin service, and nothing runs in the background.

### 3.2 Where things go

| Target     | Agents              | Commands and flows  | Gates                                                    |
| ---------- | ------------------- | ------------------- | -------------------------------------------------------- |
| `claude`   | `.claude/agents/`   | `.claude/skills/`   | `.claude/wishforge/`, entries in `.claude/settings.json` |
| `codex`    | `.codex/agents/`    | `.agents/skills/`   | `.codex/wishforge/`, entries in `.codex/hooks.json`      |
| `opencode` | `.opencode/agents/` | `.opencode/skills/` | `.opencode/wishforge/`, `.opencode/plugins/wishforge.js` |
| `cursor`   | `.cursor/agents/`   | `.cursor/skills/`   | `.cursor/wishforge/`, entries in `.cursor/hooks.json`    |

`.wishforge/` in the project holds wish-forge's own files: the lockfile, gate settings, flow runs, and the memory files.

### 3.3 The flows

| Flow          | Stages                                                                                                                     | Start it with            |
| ------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| `forge-quick` | DEFINE → PLAN → BUILD → VERIFY → REVIEW → SHIP                                                                             | `/forge-quick <request>` |
| `forge-full`  | REQUIREMENT → ANALYZE → PLAN → ARCHITECT → BUILD → TEST ⇄ FIX → REVIEW → RELEASE_GATE → HUMAN_APPROVAL → DEPLOY → FEEDBACK | `/forge-full <request>`  |

In Codex, start a flow with `$` instead of `/`, for example `$forge-quick <request>`. Each stage is handled by its own agent, and its output is saved in the run folder, `.wishforge/runs/<date>-<slug>/`.

## 4. Enterprise guardrails (security, governance and cost)

### 4.1 Quality gates

```bash
wishforge add --hooks --target claude          # all four gates
wishforge add secret-guard protected-paths --target cursor
```

| Gate              | You will notice it when…                                                             |
| ----------------- | ------------------------------------------------------------------------------------ |
| `approval-gate`   | during a flow, the agent's `git push` or deploy is blocked until you type `approve`  |
| `secret-guard`    | the agent tries to write an API key or private key into a file                       |
| `protected-paths` | the agent tries to edit `.env`, `*.pem` or another protected path                    |
| `test-reminder`   | the agent edited code and ended its turn without running tests                       |

While gates are installed, agents cannot edit the gate scripts, the hook config, `.wishforge/config.json` or the lockfile, and cannot run `wishforge remove`. Only a person can change the guardrails.

**Codex only:** the project must be a git repository, and you must trust the hooks once with `/hooks`.

### 4.2 Configuring the gates

Create `.wishforge/config.json` and commit it:

```json
{
  "releaseCommands": ["\\bmake\\s+deploy\\b"],
  "protectedPaths": ["migrations/**", "package-lock.json"],
  "secretAllow": ["EXAMPLE_[A-Z0-9]+"],
  "testCommands": ["\\bmake\\s+check\\b"]
}
```

`protectedPaths` are globs; the other three are regular expressions. If `secret-guard` blocks something harmless, add `wishforge-allow-secret` to that line.

### 4.3 Coding standards (rules packs)

```bash
wishforge add common typescript react --target claude,codex
wishforge list --type rule
```

- `common` applies to all work. Language packs apply to their file types.
- If a pack disagrees with your project's own convention, your convention wins. The packs say so themselves.
- To check a change against the packs, install `standards-reviewer`.
- On Codex, wish-forge lists the packs in a marked block in `AGENTS.md`. Keep your own text **outside** the `<!-- wishforge:rules:… -->` markers, because text between them is rewritten.

### 4.4 Data and privacy

- wish-forge itself sends nothing anywhere. Your harness's own data policy applies to the agents.
- Session memory keeps your last three prompts from each of the last two sessions in `.wishforge/local/`. Text that looks like a credential is stored as `[redacted]`. The folder ignores itself in git, but other copies of the project folder, such as a container build, still include it.
- The lessons file and project map are committed and read into every teammate's agent. Review changes to `.wishforge/memory/` as carefully as code.

### 4.5 Keeping cost in check

- `wishforge tokens` shows what the installed items add to every session, and to each agent when it runs. Add `--json` for scripts.
- Install only the specialists you need. Each review specialist adds one agent run to every review round.
- Use the quick flow for everyday changes; keep the full flow for larger or riskier work.

### 4.6 What the guardrails do not do

Gates raise the bar; they are not a sandbox. Shell commands are matched by pattern, so a script that pushes is not caught. Files changed by a shell command are not seen by `secret-guard` or `protected-paths`. If the hook runner crashes, the action goes through. The README lists every limit.

## 5. Benchmark performance and real-world use cases

### 5.1 Performance

Measured on 5 November 2026 on a 4-core Linux workstation, for all four harnesses at once:

| Operation                                | Time          |
| ---------------------------------------- | ------------- |
| Install the full flow                    | 161 ms        |
| Install all 12 specialists               | 174 ms        |
| Install gates and session memory         | 145 ms        |
| Update everything installed (151 files)  | 141 ms        |
| Each gate check on an agent's tool call  | about 50 ms   |

With all 23 agents and the `common` pack installed for Claude Code, every session carries about 2,074 tokens of wish-forge context. [token-usage.md](token-usage.md) has the figures per stage.

### 5.2 Use case: an everyday change with the quick flow

```bash
wishforge add --flow quick --target claude
```

In your harness: `/forge-quick add a --verbose flag to the export command`.

1. The orchestrator creates a run folder, `.wishforge/runs/<date>-<slug>/`, and tells you its path.
2. Each stage is delegated to its agent, and the output is saved as a numbered file, such as `01-requirement.md` or `03-plan.md`.
3. If VERIFY fails, `fixer` repairs the code and `tester` runs again.
4. REVIEW runs `reviewer`, plus any review specialists you have installed. If any of them requests changes, the flow goes back to BUILD.
5. SHIP runs `release-gate` and asks you to confirm. The quick flow **does not deploy**.

### 5.3 Use case: a risky release with the full flow

```bash
wishforge add --flow full --hooks --target claude
```

Start it with `/forge-full <request>`. It adds REQUIREMENT, ANALYZE, ARCHITECT, a TEST ⇄ FIX loop, RELEASE_GATE, **HUMAN_APPROVAL**, DEPLOY and FEEDBACK. At HUMAN_APPROVAL the flow stops and waits. To go on to DEPLOY, reply with a message that starts with `approve`. Anything else declines. With the gates installed, the harness itself blocks any push or deploy until then.

### 5.4 Use case: picking up where someone left off

Every run keeps its state in `.wishforge/runs/<run>/state.md`. To continue in a new session, or in a different harness, start the flow again and point it at that folder:

```
/forge-full continue the run in .wishforge/runs/20261104-1015-export-verbose-flag
```

To abandon a run, set `status: stopped` in its `state.md`.

### 5.5 Use case: deeper reviews on sensitive code

```bash
wishforge add security-reviewer database-reviewer --target claude
# or every specialist:
wishforge add --specialists --target claude
```

Installed review specialists join REVIEW in both flows automatically. Each one writes `07-review-<name>.md`. Every agent also works on its own, outside a flow. For example, ask: _"Use the debugger agent on the failing test in `tests/export.test.ts`."_

### 5.6 Use case: a project that remembers

```bash
wishforge add --memory --target claude
```

1. **Map the project once:** run `/forge-map`. The agent writes `.wishforge/memory/map.md`. Review it like code and commit it. Run it again when the project changes shape; sessions warn you once the map is more than 30 days old.
2. **Teach it as you go:** run `/forge-lesson <fact>`, for example _"tests need `DB_URL` set to the test database"_. Lessons go in `.wishforge/memory/lessons.md`, which you commit. The agent also adds a lesson by itself when you correct it, and tells you.
3. **Hand off at the end of a day:** run `/forge-handoff`. The agent writes `.wishforge/local/handoff.md` for the next session. The file is private and not committed.

## 6. Deployment and extensibility

### 6.1 Install the command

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

### 6.2 Set up a project

Run every command from the **root of the project**, not from your home folder.

```bash
cd ~/code/my-app
wishforge list                                         # what is available
wishforge add --flow quick --target claude --dry-run   # preview
wishforge add --flow quick --target claude             # install
wishforge status                                       # confirm
```

Using more than one harness? Give them all at once: `--target claude,codex,cursor`. Add `--global` to install agents, commands and rules for yourself in every project. Gates, memory and Cursor rules are per project only.

### 6.3 Roll out to a team

Commit these files so teammates get the same setup:

| Commit                                                 | Why                                 |
| ------------------------------------------------------ | ----------------------------------- |
| `.wishforge/lock.json`                                 | What is installed, for each harness |
| `.wishforge/config.json`                               | Gate settings                       |
| `.wishforge/memory/`                                   | Lessons and the project map         |
| The installed harness files (`.claude/`, `.codex/`, …) | The agents themselves               |
| `.wishforge/runs/`                                     | Optional: a record of past runs     |

Do **not** commit `.wishforge/local/`; it already ignores itself. Teammates need Node 20 for the gates, and do not need wish-forge itself unless they change what is installed.

### 6.4 Keep things current

| Task                                 | Command                                          |
| ------------------------------------ | ------------------------------------------------ |
| What is installed here?              | `wishforge status`                               |
| Is everything healthy?               | `wishforge doctor`                               |
| Refresh after upgrading wish-forge   | `wishforge update` (`--dry-run` to preview)      |
| Refresh one item only                | `wishforge update reviewer`                      |
| Remove an item                       | `wishforge remove reviewer --target claude`      |
| Remove a whole bundle                | `wishforge remove --specialists --target claude` |
| How much context does this add?      | `wishforge tokens`                               |

- `update` refreshes what is installed. It never adds new items. If a newer catalog adds something to a bundle, run the `add` command again.
- A file you edited after install is **never** overwritten or deleted unless you pass `--force`. `status` shows such files as `edited`.
- `remove` also removes requirements that nothing else needs. If something still needs an item, `remove` keeps it and tells you.
- Your memory files are never deleted by `remove`.

### 6.5 Extend wish-forge and contribute

Anyone can add an agent, a rules pack, a gate or a whole harness. Most improvements are a single Markdown file in `catalog/`; no TypeScript is needed.

**Set up a working copy.**

```bash
git clone git@github.com:wishtree-hkumar/wish-forge.git
cd wish-forge
npm install          # installs dev tools and builds dist/bin.js
npm link             # your `wishforge` now runs this checkout
npm test             # make sure you start from green
```

Create a branch for your change, such as `git checkout -b add-rust-rules`. To try the change in a real project, run `npm run build`, then `wishforge add <your-item> --target claude --dry-run` from a scratch project.

**What you can add.**

| To add           | Create                                                          | Notes                                                                                                                                                            |
| ---------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A specialist     | `catalog/agents/<name>.md`                                      | Leave out `stage`. Set `access: read-only` or `write`. Add `joins: review` if the flows should run it at REVIEW, and name it in both flow skills.                |
| A flow agent     | `catalog/agents/<name>.md` with a `stage`                       | Stages are fixed in `src/catalog.ts` (`STAGES`). Wire it into the flow skill that runs that stage.                                                              |
| A command / flow | `catalog/skills/<name>/SKILL.md` (plus any supporting files)    | List the agents it needs under `requires`. Set `user-invocable-only: true` if only a person should start it.                                                    |
| A rules pack     | `catalog/rules/<name>.md`                                       | Optional `paths` list of globs, one per entry, no commas or backticks. Keep it under 6,000 bytes. Defer to the project's own conventions.                        |
| A quality gate   | `catalog/hooks/<name>/HOOK.md` and `gate.mjs`                   | `gate.mjs` exports `check(event, ctx)` and imports only `node:` built-ins. Return `{ block }`, `{ note }`, or nothing. Never throw on bad input: gates fail open. |
| A harness        | `src/adapters/<name>.ts`, registered in `src/adapters/index.ts` | Implement the `Adapter` type in `src/types.ts`. For hooks, extend `normalize` and `respond` in `catalog/runtime/hooks/runtime.mjs`.                              |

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

The frontmatter fields for each type are described in [architecture.md](architecture.md), section 3.3, and in the specs in `docs/superpowers/specs/`.

**Check your change.**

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

**Send it in.**

1. Commit with a short, plain subject in the imperative, matching the history: `Add a Rust rules pack`, not `feat: rust`.
2. Push your branch and open a pull request against `main`. Say what the change does, why, and which harnesses you tried it in.
3. Keep one change per pull request. A new item plus its README rows and tests is one change.

**Ground rules.**

- wish-forge never calls a model. Keep it that way: it only writes files.
- Never overwrite or delete a user's file without `--force`. Anything that edits a harness config must touch only wishforge's own entries.
- Shipped hook code runs in other people's projects: no dependencies, no network, fail open.
- Write agent and rule text for the model that will read it: direct, specific, and short. Every word costs context in every session (`wishforge tokens` shows how much).

## Appendix A. Troubleshooting

| You see                                                                     | Do                                                                                                                       |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `N file(s) would be overwritten … Nothing was written. Re-run with --force` | Those files were edited, or were not installed by wish-forge. Keep your edits, or re-run with `--force` to replace them. |
| `this is your home folder, where --global installs live`                    | `cd` into a project folder, or add `--global`.                                                                           |
| `--target is required`                                                      | `add` and `remove` need `--target claude`, `codex`, `opencode` or `cursor`.                                              |
| `"x" is ambiguous: use agent:x or skill:x`                                  | Use the full id it suggests.                                                                                             |
| `.wishforge/lock.json is not valid JSON` / `unsupported format`             | Fix the file (often a merge conflict), or delete it and reinstall.                                                       |
| `contains an unsafe file path`                                              | Someone edited the lockfile by hand. Fix the path, or delete the lockfile.                                               |
| `AGENTS.md has damaged wishforge markers`                                   | Restore exactly one start marker and one end marker, or delete both markers and the text between them, then re-run.     |
| `opencode.jsonc exists and opencode.json does not`                          | Add the printed entry to `instructions` in `opencode.jsonc` by hand, then re-run.                                        |
| `… is a symbolic link to a file outside the project`                        | wish-forge will not edit it. Make the printed change by hand, or replace the link.                                       |
| `cannot remove X: Y requires it`                                            | Remove `Y` first, or remove both together.                                                                               |
| `wishforge doctor` shows `FAIL … is missing` / `edited`                     | Run `wishforge update` to restore missing files, or `update --force` to replace edited ones.                             |
| `hook wiring … is missing`                                                  | Run `wishforge update`. This often happens after upgrading from a version without session memory.                        |
| Gates do nothing in Codex                                                   | Make sure the project is a git repository, then run `/hooks` in Codex and trust the hooks.                               |
| `wishforge hook failed and was skipped`                                     | The runner crashed, and the action went through. Run `wishforge doctor`, and check that Node 20 or newer is on your PATH. |
| A push is blocked but the run was abandoned                                 | Set `status: stopped` in that run's `state.md`.                                                                          |

Exit codes: `0` means success, `1` means an error or a failed doctor check, and `2` means a usage error.

## Appendix B. Harness notes

- **Claude Code:** sets each agent's model (Haiku, Sonnet or Opus) from its tier. Read-only agents keep `Bash`, so "read-only" there relies on the agent's instructions.
- **Codex:** start flows with `$forge-…`. Read-only agents run in a read-only sandbox, so `debugger` may be unable to run the failing command. Nothing stops the model from starting `forge-map` by itself.
- **OpenCode:** every installed rules pack, and all memory files, are always in context. `test-reminder` does nothing. Notes from gates are not shown to the agent, though blocks are.
- **Cursor:** there are no user-level rules (`--global`), and memory cannot be re-injected after compaction; you are told which files to point the agent at instead.

[verification.md](verification.md) lists the manual checks to run in each harness.
