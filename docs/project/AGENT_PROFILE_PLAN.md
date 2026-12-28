# Agent Profile Canon and SWARQ Integration Plan

Status: proposal (not yet applied). Branch: `claude/great-thompson-z0qd1t`.

## 1. What the repository has today (verified)

| Item | Finding | Evidence |
| --- | --- | --- |
| Agent files | 109 `.md` files in 25 category folders under `agent-prompts/` | `find agent-prompts -name '*.md'` |
| Documented count | `package.json` and `VERSION.json` say 89 agents, 109 prompts | `package.json`, `docs/configuration/VERSION.json` |
| Front matter | Every file has `name` and `description`. Only 13 also have `tools`. No other keys. | front matter key survey |
| Front matter position | It starts at **line 11**, after an HTML version-header comment. Parsers that expect `---` on line 1 will not read it. | `grep -n '^---$'` |
| Version header | HTML comment with Version, Status, Repository, License, Last Updated, Category, Integrity | all 109 files |
| Integrity field | Values are `sha256-AGENT-<slug>` placeholders, not hashes. Nothing can be verified. | `grep '^- Integrity'` |
| Canonical ID | None. Only the `name` in front matter, and its uniqueness is not enforced. | no schema or validator |
| Manifests | `docs/reference/agents-manifest.json`, `marketplace-registry.json` and `marketplace.json` are generated, and their shapes differ | `jq` inspection |
| SWARQ | No reference to swarq anywhere in the repo. No `.swarq/` board and no `docs/project/handoff.md`. | `grep -ril swarq` |
| SWARQ connector | `swarq_workspace_status` returns `healthy: false, error: request failed`. The plan must work through the CLI fallback until this is fixed. | MCP call |

Two conflicts with existing repo rules:

- `CLAUDE.md` says "Don't remove version headers". This plan moves that metadata into front matter, so `CLAUDE.md` must be updated in the same change.
- `CLAUDE.md` says "Don't manually edit version numbers". The migration will be done by a script, which is consistent with that rule.

## 2. Goal

Give each agent profile one canonical, machine-readable identity, so that:

1. the marketplace registry, the MCP connector and the SWARQ board all refer to the same profile ID;
2. profile metadata lives in one place (front matter), and the JSON catalogs are generated from it;
3. integrity can be checked, not just claimed.

The repository stays the source of profiles. SWARQ owns runtime state (task status, slot ownership). The repo must not store runtime state.

## 3. Proposed canonical profile (front matter)

The front matter moves to **line 1** of each file. The schema is YAML, and the body stays as it is.

```yaml
---
id: core/coder                 # immutable, kebab-case, unique: <category>/<slug>
name: coder                    # display name (existing key, kept)
description: Implementation specialist for writing clean, efficient code  # existing key, kept
version: 1.0.2                 # semver, owned by the validator script
status: active                 # draft | active | deprecated
category: core                 # must equal the folder name
license: Non-Commercial v1.0
tools: [Read, Edit, Bash]      # optional allowlist (existing key, now optional)
capabilities: [implementation, refactoring]   # routing tags, controlled vocabulary
swarq:
  role: implementer            # planner | implementer | reviewer | tester | researcher | coordinator
  slot_hint: null              # optional preferred SWARQ slot name, never a secret
  max_tasks: 1                 # tasks an agent slot holds at once (SWARQ holds one per slot)
  check_in_minutes: 60         # default check-in for board assign
integrity: sha256-<64 hex>     # sha256 of the body after the front matter
updated: 2026-09-30
---
```

Field rules:

- `id` must be unique across the repo, and it is never renamed. Renaming means a new ID plus `status: deprecated` on the old one, with `replaced_by`.
- `category` must equal the folder name. The validator checks this.
- `capabilities` uses a fixed vocabulary, defined in one schema file. Free text stays in `description`.
- `swarq` is optional. Profiles without it are catalog-only.
- No secrets, tokens, hostnames or account identifiers in any field. The SWARQ tools already refuse credential-shaped text, and this repo should enforce the same.

## 4. Deliverables

| # | Path | Purpose |
| --- | --- | --- |
| D1 | `docs/reference/agent-profile.schema.json` | JSON Schema for the front matter |
| D2 | `scripts/validate-agents.js` | Checks every profile against the schema, checks uniqueness of `id`, checks `category` against folder, checks `integrity` against the body. Exit code 1 on failure. No new npm dependency (Node >= 14 is the engine floor). |
| D3 | `scripts/migrate-agent-profiles.js` | One-time migration. Reads the HTML header, builds front matter, moves it to line 1, computes integrity, keeps the body byte-for-byte. Has `--dry-run` and writes a report. |
| D4 | `scripts/build-agent-index.js` | Generates `docs/reference/agent-index.json` from front matter only. This replaces hand-maintained counts. |
| D5 | `.swarq/board.json` (created by `swarq board init --name <text> --agents <a,b,c>`, not written by hand) | SWARQ board. Agent slots and milestones only. Task files are written by `board plan`, and the maintainer decides whether they are committed. |
| D6 | `docs/project/handoff.md` | Handoff file the swarq-pm skill requires at session start. **Do not run `swarq init-workspace` in this repo** (see Phase 0). It would also create `CHANGELOG.md`, `.gitignore`, `.githooks/pre-commit` and set `core.hooksPath`. Write the handoff by hand. |
| D7 | `docs/reference/SWARQ_INTEGRATION.md` | How a profile maps to a SWARQ task and slot, and the commands to use. |
| D8 | `CLAUDE.md`, `AGENTS.md`, `CHANGELOG.md`, `package.json` | Updated to the new rules, new scripts (`agents:validate`, `agents:index`) and a version bump. |

The file `docs/project/AGENT_PROFILE_PLAN.md` (this file) is the plan of record.

## 5. Mapping to SWARQ

- A profile is a **capability**, not a running agent. The board holds tasks and agent slots, and a slot holds one task at a time.
- `swarq.role` tells the planner which kind of task a profile can take. A task carries its profile reference as a tag, `profile:<id>` (for example `profile:core/coder`). **Verified in Phase 0** with `@h4shed/swarq` 0.9.0 in a scratch board: `board plan` keeps `tags`, `dependsOn`, `points` and `description`, sets `status: todo`, and adds `start` and `due` dates. Epics use `"kind": "epic"` in the plan file, but the task written for a non-epic entry gets `kind: "task"`.
- Epics: one epic per agent category, with micro-tasks of at most three points each (the swarq-pm convention).
- Dependencies (`dependsOn`) are used only for real ordering. Migration of the 109 files can run in parallel within a wave.
- Tasks that need a maintainer decision (see section 7) are planned as `"status": "blocked"` with a note, not decided silently.
- `swarq_board_assign` is refused if `github.repo` is set, so the board stays local unless the maintainer asks for GitHub sync.

## 6. Phased plan

**Phase 0: Unblock and confirm (read-only)**
- Restore the SWARQ connector. **Still failing** (`healthy: false, error: request failed`) after retry. Falling back to the CLI.
- Install `@h4shed/swarq` 0.9.0 in a scratch directory (not the repo). Maintainers are `supitsj` and `jlucus`; no install-time lifecycle scripts; license PolyForm-Noncommercial-1.0.0; **engines `node >=22`** (the repo's `engines` says `>=14`, so the validator must not depend on the swarq CLI).
- Probe in scratch: `swarq board init` and `swarq board plan` work as described in section 5. `swarq init-workspace` also works but writes files and git config, so it is not used in this repo. Record in D7.
- Run a read-only baseline across the 109 files (results in section 11).

**Phase 1: Schema and validator**
- Write D1 and D2. Test D2 against three fixtures (valid, missing `id`, wrong `category`).

**Phase 2: Migration**
- Run D3 with `--dry-run` and read the report. Then apply it one category per commit, so each change is reviewable.
- Run `npm run agents:validate`. It must pass with zero errors before the next step.
- Check that every body is byte-identical to the original (the script hashes the body before and after).

**Phase 3: Generated indexes**
- Write D4. Regenerate `docs/reference/agent-index.json`. Keep the existing `marketplace*.json` files working, or mark them as generated from the new index in `CHANGELOG.md`.
- Fix the count mismatch (89 vs 109) by making the index the source of truth. Do not hand-edit counts.

**Phase 4: SWARQ wiring**
- Create D5 (`board init`), write D6 by hand, and create D7.
- Build the initial plan file from the index (one epic per category). Run `board plan --file`, then `board check` and `board view`.
- Do not assign or release tasks in this phase unless the maintainer asks.

**Phase 5: Docs, changelog, version**
- Update D8. Bump the version. This change adds required fields to every profile, so it is a **minor** bump (1.1.0) if the old header is still accepted as a fallback for one release, or a **major** bump (2.0.0) if the header is removed at once. The recommendation is 1.1.0 with a deprecation note.

## 7. Decisions needed from you

1. **ID scheme**: `<category>/<slug>` (recommended), or a flat slug?
2. **Header removal**: remove the HTML header now (recommended, one source of truth), or keep it for one release?
3. **`tools` allowlist**: make it required for all profiles, or leave it optional as it is today?
4. **Board state in git**: commit `.swarq/tasks/` (shared history, merge conflicts likely) or keep `.swarq/` local and ignored? I recommend local, and committing only `board.json`.
5. **GitHub sync**: should `github.repo` be set in `board.json`? If yes, assignment must go through the CLI.
6. **Integrity scope**: hash the body only (recommended), or the full file including front matter?
7. **Owner for each category**: needed for the `owners` field if you want per-team review.

## 8. Risks

- **Front matter position change** can break any external tool that reads the HTML header. Search the connector and plugin code for `Version:` header parsing before Phase 2.
- **`id` collisions** with existing names in the 109 files. Phase 0 reports these before any change.
- **Scope creep into the SWARQ CLI.** This plan only consumes the CLI. It does not change the swarq package.
- **Stale manifests.** Until Phase 3 is done, the JSON catalogs and the files can disagree. Phase 2 must not be merged alone.

## 9. Not in scope

- Publishing to npm, pushing, or opening a PR. Those need your go-ahead.
- Installing the wider `h4shed` ecosystem. The swarq-pm skill and the MCP connector are the only tools this plan relies on.
- Changing any agent's behaviour. Only metadata and structure change; bodies stay byte-identical.

## 10. Verification checklist (for the implementation PR)

- [ ] `npm run agents:validate` passes with 0 errors
- [ ] Every profile starts with `---` on line 1
- [ ] Every `id` is unique; every `category` matches its folder
- [ ] Every `integrity` matches the body hash
- [ ] Body hash before and after migration is identical for all 109 files
- [ ] `jq empty` passes on every generated JSON file
- [ ] `swarq board check` and `board view` run on the new board
- [ ] `git diff --check` is clean
- [ ] CLAUDE.md, AGENTS.md and CHANGELOG.md match the new rules

## 11. Phase 0 results (read-only, 2026-12-28)

**SWARQ**
- Connector: `swarq_workspace_status` still returns `healthy: false, error: request failed` after retry. The CLI path is used instead.
- CLI: `@h4shed/swarq` 0.9.0 installed in a scratch directory only. The repo was not touched. Engines `node >=22` (local Node is 22.24.0).
- `swarq init-workspace` creates `.swarq/board.json`, `CHANGELOG.md`, `release-contract.config.json`, `docs/project/handoff.md`, `.gitignore`, `.githooks/pre-commit`, and sets `core.hooksPath`. It is unsafe in this repo as it stands, because `CHANGELOG.md` and `.gitignore` already exist.
- `swarq board plan` writes one JSON file per task with `tags`, `dependsOn`, `points`, `description`, `status: todo`, and `start`/`due` dates.

**Baseline across 109 agent files**

| Check | Result |
| --- | --- |
| Front matter starts on line 1 | **0 of 109** |
| Integrity is a real hash | **0 of 109** (all `sha256-AGENT-<slug>` placeholders) |
| Header `Category` matches folder | 109 of 109 |
| Duplicate `name` values | **5 names, 10 files**: `backend-dev`, `code-analyzer`, `pr-manager`, `production-validator`, `tdd-london-swarm` |
| `name` equals filename | Many differ. Examples: `optimization/load-balancer.md` has `name: Load Balancing Coordinator`; `goal/agent.md` has `name: sublinear-goal-planner`; `templates/sparc-coordinator.md` has `name: sparc-coord`. Several `name` values contain spaces or capitals. |

The duplicate names are the most important finding for the `id` scheme. Each pair needs a decision before Phase 2. Pairs:
- `development/backend/dev-backend-api.md` and `development/dev-backend-api.md`
- `analysis/code-review/analyze-code-quality.md` and `analysis/analyze-code-quality.md`
- `templates/github-pr-manager.md` and `github/pr-manager.md`
- `testing/production-validator.md` and `testing/validation/production-validator.md`
- `testing/unit/tdd-london-swarm.md` and `testing/tdd-london-swarm.md`

**Corrections to earlier sections**
- Section 4 and Phase 4 said `swarq board init` creates the workspace. That is correct for `board.json` only. Section 6 Phase 0 is updated to say so.
- Section 1's count mismatch (89 agents against 109 prompts) is still open.

**Open items before Phase 1**
1. Decide how to resolve the five duplicate-name pairs. This is a maintainer decision, not something the validator should guess.
2. Confirm the `id` scheme (decision 1 in section 7).
3. The validator must not require `@h4shed/swarq`, because that package needs Node 22 and the repo's engine floor is 14.
