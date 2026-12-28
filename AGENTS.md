# Agent Instructions

## What This Repo Is

A Claude Code **marketplace** hosting multiple independently-installable plugins with SDLC skills:

- **`agentsmith-refinement`** — two sibling skills for hardening a plan/spec before it's trusted:
  - `agentsmith-refinement:critique-plan` cynically reviews a markdown plan or spec for gaps (unstated assumptions, vague success criteria, unhandled edge cases, silent dependencies, scope ambiguity, contradictions), resolving what it can from the codebase and asking the user for the rest.
  - `agentsmith-refinement:to-beads` converts a markdown plan, spec, or design doc into Beads issues (epic + tasks + deps + gap review). Requires `bd` (Beads CLI), installed and initialized.
  - Both auto-activated by context.
- **`agentsmith-code-reviewer`** — review a change, and address the feedback on your own:
  - `agentsmith-code-reviewer:dillon-reviewer` reviews in Dillon's voice; only when asked for by name.
  - `agentsmith-code-reviewer:oss-review` reviews an outside open-source contribution: a read-only Opus security gate first (stops and recommends closing if malicious), then six parallel Sonnet reviews (alignment, problem/solution, test effectiveness, compatibility, docs, maintainability/extensibility/testability). Only the problem/solution and test-effectiveness reviews may run code, after the gate passes and in an isolated scratch worktree with no secrets. The user triages a prioritized list and can approve trivial fixes (typos, lockfile regeneration) that a Sonnet subagent pushes to the PR branch; then one review is posted with a single verdict and an AI-review banner noting the human in the loop.
  - `agentsmith-code-reviewer:outcome-review` reviews a PR, branch, or design doc by its impact: intent and outcome, production, operations, architecture and team boundaries, test effectiveness, and backwards compatibility (strict by default). It reviews against a scoped context brief (design docs, existing interfaces and their consumers, related systems one step out), not the diff alone. A Sonnet collector subagent builds the brief and returns a short digest, so the main session does not read the full diff or discussion. Same read-only Opus gate first, then six parallel subagents (Sonnet, except Opus for architecture), each writing its full report to a file and returning only its blocking findings. The user triages before anything is posted. Works for the user's own changes too, with an offer to address the kept findings and a re-review mode.
  - `agentsmith-code-reviewer:design-review` reviews a draft PR, branch, or design doc for direction, not polish: implementation complexity, naming and data modeling, extensibility, alignment with the cited issue (any tracker the session can reach), and sequencing. Each finding proposes a simpler alternative. Same read-only Opus gate first, then two parallel subagents (Opus for design, Sonnet for alignment and sequencing). It runs no tests. The default verdict is Comment. During triage the user can add their own design alternative to a finding. `outcome-review` points draft PRs here.
  - `agentsmith-code-reviewer:address-pr-comments` acts on review feedback from other people, Claude, or the user: open PR comments, or local `outcome-review` findings. The user picks fix, decline, discuss, or skip per item before anything changes, or says to address all. The user's own do or do-not replies in the threads set the action. Then it fixes by theme with a ripple check, verifies, pushes, resyncs the PR, and replies. `outcome-review` uses it as its fix loop. It was the `agentsmith-pr-comments` plugin, and `renames` in `marketplace.json` migrates old installs.
  - `oss-review`, `outcome-review`, and `design-review` share the gate, test review, banner, finding format, triage, and posting steps in `plugins/code-reviewer/shared/`. Skills link to them with `${CLAUDE_PLUGIN_ROOT}/shared/<file>.md`. `design-review` does not use the test review. `address-pr-comments` uses the reply banner from there. Edit the shared file, not a copy in a skill. `dillon-reviewer` keeps its own banner and format and does not use `shared/`.

Skills are auto-activated by Claude based on context. Each plugin installs independently — installing one does not pull in the other.

## Plugin Structure

Each plugin is its own directory under `plugins/<dir-name>/`, with its own `.claude-plugin/plugin.json` manifest. Skills live at `plugins/<dir-name>/skills/<skill-name>/SKILL.md` (not `skills/<name>.md`). The repo root's `.claude-plugin/marketplace.json` lists every plugin and points `source` at its directory — the root itself is not a plugin.

The directory name and the plugin's invocation prefix (`agentsmith-<x>`) are separate. The prefix comes only from the `name` field in `plugin.json` and the matching entry in `marketplace.json` — directories drop the `agentsmith-` prefix (e.g. `plugins/refinement/`, not `plugins/agentsmith-refinement/`). This keeps a repo-wide prefix change to editing `name` fields, not renaming directories.

Adding a new plugin: create `plugins/<dir-name>/.claude-plugin/plugin.json` with `"name": "agentsmith-<dir-name>"` (plus version, description, author) and its `skills/` (or `commands/`) content, then add a matching entry to the root `marketplace.json`.

## Installing Locally

First, register the local path as a marketplace source (one-time):

```
/plugin marketplace add /path/to/agentsmith
```

Then install and reload whichever plugin(s) you want:

```
/plugin install agentsmith-refinement@dlstadther-agentsmith
/reload-plugins
```

No build step. Changes take effect after update + reload.

## Releases & Versioning

Releases are automated via `semantic-release` on every push to `main`. Commit type determines the version bump:

- `feat:` → minor, `fix:` → patch, `feat!:` / `BREAKING CHANGE` → major
- `chore:`, `docs:`, `refactor:`, `ci:`, etc. → no release

One repo-wide version is applied to every plugin's `.claude-plugin/plugin.json` on release.

**Do not edit `version` in any `plugins/*/.claude-plugin/plugin.json` manually** — CI owns that field.

## Pull requests

- Write the PR title as a [Conventional Commit](https://www.conventionalcommits.org), for example
  `feat(refinement): add plan template`. The squash commit takes the PR title.
- Write the PR description with the
  [shared template](https://github.com/dlstadther/.github/blob/main/.github/PULL_REQUEST_TEMPLATE.md). Put text in
  each section. Keep each section brief, but do not lose the meaning or the intent.
- The `pr-check / format` check enforces both rules.

## Key Design Decisions

**`agentsmith-refinement:to-beads` always runs a gap review** (Step 5 of the skill) before pushing. The skill comment "The gap review always finds something" is a load-bearing instruction — do not optimize it away.

**`bd edit` is explicitly forbidden** in `agentsmith-refinement:to-beads` because it opens `$EDITOR` and blocks agents. Use `bd update --description` instead.

**Dependency direction in Beads:** `bd dep add <waiter> <provider>` — the thing that waits comes first.

## Non-Interactive Shell Commands

**ALWAYS use non-interactive flags** with file operations to avoid hanging on confirmation prompts.

Shell commands like `cp`, `mv`, and `rm` may be aliased to include `-i` (interactive) mode on some systems, causing the agent to hang indefinitely waiting for y/n input.

**Use these forms instead:**
```bash
# Force overwrite without prompting
cp -f source dest           # NOT: cp source dest
mv -f source dest           # NOT: mv source dest
rm -f file                  # NOT: rm file

# For recursive operations
rm -rf directory            # NOT: rm -r directory
cp -rf source dest          # NOT: cp -r source dest
```

**Other commands that may prompt:**
- `scp` - use `-o BatchMode=yes` for non-interactive
- `ssh` - use `-o BatchMode=yes` to fail instead of prompting
- `apt-get` - use `-y` flag
- `brew` - use `HOMEBREW_NO_AUTO_UPDATE=1` env var

<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:ca08a54f -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

## Session Completion

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **PUSH TO REMOTE** - This is MANDATORY:
   ```bash
   git pull --rebase
   bd dolt push
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session

**CRITICAL RULES:**
- Work is NOT complete until `git push` succeeds
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds
<!-- END BEADS INTEGRATION -->
