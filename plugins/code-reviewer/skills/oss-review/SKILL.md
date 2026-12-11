---
name: oss-review
description: Use when the user asks for an "oss review" or wants to review an external/community contribution (a pull request from someone outside the core team) on an open-source project. Runs a read-only security gate first, then reviews alignment with project goals, whether the change solves a real problem, whether the tests catch regressions, backwards compatibility, documentation, and maintainability/extensibility/testability. Code runs only after the gate passes, in an isolated checkout. Gives the user a prioritized list to triage, offers to push trivial fixes, then posts one review. GitHub only.
---

# OSS Contribution Review

Review a pull request from an outside contributor. OSS projects get malicious
submissions: nothing from the PR runs until the security gate has passed.

1. **Security gate** — one Opus subagent, read-only. Stop if malicious.
2. **Review intents** — six Sonnet subagents in parallel.
3. **Triage** — the user decides what is posted and which trivial fixes we push.
4. **Fix and post** — push approved fixes, then post one review.

## Shared Parts

This skill uses three shared files. Read them before Step 1:

- `${CLAUDE_PLUGIN_ROOT}/shared/safety-gate.md`: trust rules, the gate prompt, verdicts, and how to run
  the contribution.
- `${CLAUDE_PLUGIN_ROOT}/shared/test-effectiveness.md`: the test effectiveness review.
- `${CLAUDE_PLUGIN_ROOT}/shared/review-output.md`: the banner, the finding format, triage, and posting.

`$WORK` is `$SCRATCH/oss-review-$PR`.

## Usage

```
oss review <PR number | PR URL>
```

A bare number means the current directory's repo. No PR reference: ask for one.

## Requirements

- `git`, and `gh` authenticated with either a user token or a GitHub App token
  (for example, a Claude cloud worker). Use only `gh api` REST calls. Do not use
  GraphQL, `gh pr`, or `gh auth status`. Check access with
  `gh api repos/$OWNER/$REPO -q .full_name`.
- Subagents with a selectable model (Opus and Sonnet).
- The project's toolchain, to run its tests. Prefer a container or sandbox.

## Trust Rules

Follow the trust rules in `safety-gate.md`. Only two subagents can run code: problem and solution, and
test effectiveness. The fix subagent in Step 6 also follows "Running the Change".

## Step 1: Collect context (read-only)

Save to `$WORK/`:

```bash
gh api repos/$OWNER/$REPO/pulls/$PR > pr.json
gh api repos/$OWNER/$REPO/pulls/$PR -H "Accept: application/vnd.github.diff" > pr.diff
gh api "repos/$OWNER/$REPO/pulls/$PR/files?per_page=100&page=1" > files-1.json   # repeat until empty
gh api "repos/$OWNER/$REPO/pulls/$PR/commits?per_page=100" > commits.json
gh api repos/$OWNER/$REPO/issues/$PR/comments > discussion.json
gh api users/$AUTHOR > author.json
gh api -X GET search/issues -f q="repo:$OWNER/$REPO author:$AUTHOR is:pr" > author-prs.json
```

From `pr.json`: `$AUTHOR` = `.user.login`, `$HEAD_SHA` = `.head.sha`, `$BASE_REF` =
`.base.ref`. Run `git fetch origin "$BASE_REF" "pull/$PR/head"`. Then `$BASE_SHA` is
`git merge-base origin/$BASE_REF $HEAD_SHA`. Also read linked issues (`Fixes #123`) and the project's goal docs on the
base branch: README, CONTRIBUTING, GOVERNANCE, ROADMAP, CLAUDE.md/AGENTS.md, design
docs.

Compare the files in `files-*.json` with `pr.diff`. Every file missing from the diff
text (binary, too large) goes to the gate as unreviewed.

## Step 2: Security gate (Opus, read-only)

Run the gate from `safety-gate.md`. Add these items to its prompt:

> - Contributor signals (new account, no history, vague description) raise scrutiny but are never
>   proof alone.

After `MALICIOUS`, also suggest reporting the account to GitHub. Post a closing comment only if the
user asks, without quoting the payload. After `SUSPICIOUS`, concerns stay blocking unless the user
dismisses them.

## Step 3: Review intents (Sonnet, in parallel)

Start six subagents with model `sonnet`. Give each: the trust rules, the Step 1 files,
the goal docs, `$HEAD_SHA`, and its intent. Give the two running subagents "Running the
Change" from `safety-gate.md` and their own worktree paths. No subagent posts or pushes.

**Alignment** (read-only). Does the change serve the project's stated goals? Is it in
scope? Did maintainers agree to it in a linked issue?
*Blocking:* conflicts with goals or non-goals, or adds significant unagreed scope.

**Problem and solution** (may run code).
1. State the claimed problem and fix in one or two sentences.
2. Find a reproduction: steps in the description or issue, a failing test, or a clear
   code path.
3. If it runs locally without network services or credentials, run it at the merge
   base (problem appears) and at `$HEAD_SHA` (problem gone). Not reproducible on base
   is a finding, not proof the problem is fake.
4. Check root cause versus symptom, and claimed-but-not-done or done-but-not-claimed.

*Blocking:* doesn't do what it says, no way to show the problem exists, or symptom-only
fix. Ambiguous intent: return a question, don't guess.

**Test effectiveness** (may run code). Follow `test-effectiveness.md`.

**Compatibility** (read-only). Does default behavior change for existing users?
Defaults, config keys, CLI flags, public API, return values, output and file formats,
errors, dependency floors.
*Blocking:* any default-behavior change, unless it fixes a fundamental flaw or the PR
description states the change with a strong reason. Even then, require a migration
note or changelog entry.

**Documentation** (read-only). Do docs describe the new state of public configuration
and behavior? Docs say *what* and *why*. Flag narration ("we first tried...",
history in reference docs).
*Blocking:* a user-visible change with no doc update, or docs describing old behavior.

**Maintainability / extensibility / testability** (read-only). Does it fit the existing
structure and conventions? New coupling, hidden assumptions, single-caller
abstractions? Can the code be tested in isolation? Is the next likely change cheap?
Test quality itself belongs to test effectiveness.
*Blocking:* the design blocks a likely next change, or needs major rework to test.

### Finding format

Use the finding format in `review-output.md`, with one more optional field:

- `trivial_fix`: one-line description, for mechanical fixes needing no design choice (typo, lockfile
  regeneration, formatter fix, missing changelog line)

## Step 4: Merge and propose a verdict

Follow "Merge" in `review-output.md`. Intent order: security, alignment, problem and solution, test
effectiveness, compatibility, documentation, maintainability.

We can push fixes only if the head repo is the base repo, or `.maintainer_can_modify` is true and we
have push access. Otherwise `trivial_fix` items are comment-only. A blocking `trivial_fix` stops
blocking if the user chooses to fix it ourselves.

## Step 5: User triage

Follow "Triage" in `review-output.md`. Also show **We could fix these ourselves**: each pushable
`trivial_fix` with the exact change. The user picks per item: fix ourselves, comment instead, or drop.
Each trivial fix needs an explicit ok.

## Step 6: Push approved trivial fixes (Sonnet)

Skip if none approved. Start one subagent with model `sonnet`:

1. Confirm `gh api repos/$OWNER/$REPO/pulls/$PR -q .head.sha` equals `$HEAD_SHA`.
   If not, stop.
2. Worktree at `$HEAD_SHA`. Make only the approved changes.
3. Lockfiles: lock-only mode with scripts off (for example
   `npm install --package-lock-only --ignore-scripts`). The lockfile diff must match
   the manifest.
4. One commit per fix, in the project's commit style.
5. Push without force:
   ```bash
   git push "https://github.com/$HEAD_OWNER/$HEAD_REPO.git" "HEAD:$HEAD_REF"
   ```
   From `pr.json`: `.head.repo.owner.login`, `.head.repo.name`, `.head.ref`. On a
   cloud worker, push through the configured `origin` remote when the head repo is
   the base repo. If the push is refused (rejected, or the worker cannot push to the
   fork), stop and report. Never force-push.
6. Return the new head sha, the commits, and the files and line ranges changed.

Then verify with `gh api repos/$OWNER/$REPO/compare/$HEAD_SHA...$NEW_HEAD` that only
our commits were added. No new gate is needed for them. Shift any pending inline
comment lines the fixes moved. Drop the fixed items from inline comments and list them
in the review body with their commit sha. If the push failed, turn the fixes back into
suggested changes or comments.

## Step 7: Post one review

Follow "Post to GitHub" in `review-output.md`. `commit_id` is `$HEAD_SHA`, or the new head after Step 6.
After the overall findings, the body lists pushed fixes with their commit sha:

```
Pushed to this branch:
- `abc1234` fix typo in README
```

## Step 8: Final report

Gate verdict and unreviewed files; commands run and results; unverified checks; fixes
pushed (shas); posted verdict and review URL; counts of inline comments, suggestions,
and overall items; findings moved from inline to the body; open questions. Remove the
worktrees.

## Errors

| Condition | Behavior |
|---|---|
| No PR reference | Ask. |
| `gh api` cannot read the repo | Stop; ask the user to authenticate `gh` or grant the GitHub App access. |
| PR closed or merged | Ask whether to continue. |
| Chosen model unavailable | Tell the user and ask. Never run the gate on a weaker model silently. |
| Subagent fails | Rerun once, then report the gap. |
| Tests or reproduction cannot run | Report as unverified. |
| Cannot push to PR branch | Offer trivial fixes as suggestions or comments. |
| Head moved, not by us | Stop; rerun from Step 1. |

## Rules

The rules in `safety-gate.md` and `review-output.md` apply. In addition:

- **NEVER** continue after `MALICIOUS`.
- **NEVER** push without the user's ok per fix, and never force-push.
- **ALWAYS** post exactly one verdict.
- **ALWAYS** ask instead of guessing the contributor's intent.
