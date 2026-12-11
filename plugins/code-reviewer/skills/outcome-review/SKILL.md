---
name: outcome-review
description: Use when the user asks for an "outcome review", or asks what a PR, branch, or design document does to production, operations, system or team boundaries, tests, or backwards compatibility. Works on the user's own changes and on changes from peers or strangers. A read-only safety gate runs first, then parallel reviews, then user triage before anything is posted. For a contribution from outside the team to an open-source project, prefer oss-review.
---

# Outcome Review

Review a change by what it does to the world: production, operations, the boundaries it crosses, the
tests that prove it, and the users it can break. The input is a PR, a local branch, or a document such
as a design doc, an ADR, or an architecture proposal.

## Shared Parts

Read these files before Step 1:

- `${CLAUDE_PLUGIN_ROOT}/shared/safety-gate.md`: trust rules, the gate prompt, verdicts, and how to run
  the change.
- `${CLAUDE_PLUGIN_ROOT}/shared/test-effectiveness.md`: the test review.
- `${CLAUDE_PLUGIN_ROOT}/shared/review-output.md`: the banner, the finding format, triage, and posting.

Only the test subagent can run code. `$SCRATCH` is the session scratch directory. `$WORK` is
`$SCRATCH/outcome-review-<id>`. `<id>` is the PR number, the branch name, or the document file name,
with each `/` replaced by `-`. Run `mkdir -p "$WORK"`. Step 1 writes its files there.

`$RECORD` is `$(git rev-parse --git-common-dir)/outcome-review/<id>.md`. It is an untracked file that
lasts across sessions. Branch and document reviews keep their findings there for a re-review.

## Requirements

- `git`.
- For a PR: `gh`, authenticated with a user token or a GitHub App token. Use only `gh api` REST calls.
  Do not use GraphQL, `gh pr`, or `gh auth status`. Check access with
  `gh api repos/$OWNER/$REPO -q .full_name`.
- Subagents with a selectable model (Opus and Sonnet).

## Usage

```
outcome review <PR number | PR URL | branch | document path>
```

Read the input this way:

- Digits or a PR URL: a PR. `$OWNER/$REPO` comes from the URL or from the `origin` remote.
- A path to an existing file: a document.
- Anything else: a branch.
- No input: the open PR for the current branch
  (`gh api "repos/$OWNER/$REPO/pulls?head=$OWNER:$BRANCH&state=open"`). If there is no PR, the current
  branch. If the current branch is the default branch, ask.

## Step 1: Collect context (read-only)

Set the values that `safety-gate.md` needs, and save the change to `$WORK`.

PR: `$HEAD_SHA` is `.head.sha` and `$BASE_REF` is `.base.ref` in `pr.json`. `$AUTHOR` is `.user.login`.
Fetch both sides with `git fetch origin "$BASE_REF" "pull/$PR/head"`, then set `$BASE_SHA`. Page the
review and comment lists the same way as the file list.

```bash
gh api repos/$OWNER/$REPO/pulls/$PR > pr.json
gh api repos/$OWNER/$REPO/pulls/$PR -H "Accept: application/vnd.github.diff" > pr.diff
gh api "repos/$OWNER/$REPO/pulls/$PR/files?per_page=100&page=1" > files-1.json   # repeat until empty
gh api "repos/$OWNER/$REPO/pulls/$PR/commits?per_page=100" > commits.json
gh api repos/$OWNER/$REPO/issues/$PR/comments > discussion.json
gh api "repos/$OWNER/$REPO/pulls/$PR/comments?per_page=100&page=1" > review-comments-1.json
gh api "repos/$OWNER/$REPO/pulls/$PR/reviews?per_page=100&page=1" > reviews-1.json
```

Branch: `$HEAD_SHA` is `git rev-parse <branch>`. `$BASE_REF` is the default branch, from
`git symbolic-ref --short refs/remotes/origin/HEAD` without the `origin/` prefix. If that fails, use
`git remote show origin`, or ask. Run `git fetch origin "$BASE_REF"`, then set `$BASE_SHA`. Save
`git diff $BASE_SHA $HEAD_SHA` and `git log $BASE_SHA..$HEAD_SHA`. Only commits are reviewed. If the
working copy has uncommitted changes, tell the user that they are not part of the review.

Document: `$HEAD_SHA` is the last commit that changed the file (`git log -1 --format=%H -- <path>`).
If the file is not committed, use `git hash-object <path>` and note that there is no commit. Copy the
file to `$WORK`. All subagents read that copy. A document has no base, no worktree, and nothing that
runs.

### Change type

Set the change type from the changed files, not from the input form. A PR or a branch can be docs
only.

- Code: changes to code, configuration, schemas, build, or CI.
- Docs: changes only to documentation, agent context files, ADRs, or code comments. A diff that changes
  only comments in a code file is docs.
- Mixed: both.

### Context brief

A review of the diff alone gives wrong findings in two ways. Code can look wrong in the diff but follow
a pattern that the repo already set. Code can look right in the diff but break a contract, a caller,
or a design decision that is not in the diff. Write `$WORK/context.md` on the base branch (the default
branch for a document) before the gate returns. Keep it to what the change touches:

- Design: the parts of README, CLAUDE.md or AGENTS.md, ADRs, and architecture docs that cover the
  changed areas. Record the decisions and conventions that apply.
- Interfaces: each public interface that the change adds, changes, or uses. Interfaces include APIs,
  schemas, events, configuration keys, and CLI flags. Record its current contract and its callers and
  consumers in this repo.
- Related systems: other repos, services, or teams that the docs, CODEOWNERS, or the interfaces name as
  producers or consumers of the changed parts. Record who they are and which contract connects them.
  Read another repo only to make sure that a named contract exists. Do not explore it further.
- Conventions: how nearby code already handles the same concern, for example errors, logging, tests,
  and configuration.
- Intent: linked issues and tickets.

For docs changes, the brief covers these items instead of interfaces and code conventions:

- Subject: the code, configuration, or behavior that the docs describe, as it is now. Reviewers use it
  to make sure that each claim is true.
- Neighbors: other docs on the same topic. Look for duplicates and conflicts. For an ADR, record the
  earlier ADRs that it extends or replaces, and their status.
- Audience: humans, agents, or both. A change to an agent context file changes how agents behave.
  Review it as a behavior change.
- Conventions: where this kind of doc lives in the repo, and its structure and style.

For a mixed change, the brief covers both lists.

Stop at one step from the change: the changed code or docs, their direct callers, consumers, or
subjects, and the docs that govern them. Do not map the whole system. Note in `context.md` what you did not check.

Changed files that are missing from the diff text (binary, too large) go to the gate as unreviewed.

## Step 2: Safety gate (Opus, read-only)

Run the gate in `safety-gate.md`. Start nothing else until it returns.

## Step 3: Outcome reviews (parallel)

Start six subagents at the same time. Give each one the trust rules, the Step 1 files, `context.md`,
`$HEAD_SHA`, the change type, and its intent. Each subagent reviews the change against
`context.md`. A subagent can read more of the repo to make sure that a finding is true. Before it
reports a finding, it makes sure that the repo does not already accept the pattern. It also reports
conflicts with the context that the diff does not show. Each subagent starts its reply with an `outcome`
line: what will be different, and for whom, after this ships. Use the finding format in
`review-output.md`, with one more field on each finding: `impact`, who or what it affects, in a few
words. No subagent posts or pushes.

For a docs change, each intent reads the docs as the change:

- Intent and outcome: do the docs say what they mean to say, correctly, for their audience?
- Production impact: do the docs tell people or agents to do something that touches running systems?
- Operations impact: runbooks, on-call notes, deploy steps, and alert docs.
- Architecture and boundaries: does an ADR or design doc fit, extend, or replace recorded decisions?
  Are its ownership claims correct?
- Test effectiveness: see the docs rule in `test-effectiveness.md`.
- Backwards compatibility: do the docs remove or change a documented promise, a documented contract,
  or a link or anchor that others use?

A subagent with nothing in scope returns an empty finding list and one line that says why.

**Intent and outcome** (`sonnet`, read-only). What problem does the change claim to solve? Does it fix
the cause or only a symptom? Look for work that the description claims but the change does not do.
Also look for work that the change does but the description does not mention. Is the scope right for one
change?
Blocking: the change does not do what it says, or it fixes a symptom and leaves the cause.

**Production impact** (`sonnet`, read-only). What changes for running systems and their users? Look at
correctness under real inputs and load, failure modes and blast radius, data integrity, irreversible
writes, migration order, performance, cost, concurrency, retries, and idempotency. Can the change ship
safely? Look for a feature flag, a staged rollout, a rollback path, and expand-contract for schema or
API changes.
Blocking: a likely path to data loss, an outage, or a security hole, or an irreversible change with
no rollback.

**Operations impact** (`sonnet`, read-only). What changes for the people who run the system? Can they
see that it works, through logs, metrics, alerts, and dashboards? Look for new configuration, secrets,
infrastructure, or deploy steps, and for their documentation. Look at on-call load, runbooks, manual
steps, and deploy order across services.
Blocking: a new failure mode that nobody can detect, or a deploy step that is not written down.

**Architecture and boundaries** (`opus`, read-only). Does the change fit the stated architecture?
Does it cross a technical boundary, such as a service, a module, data ownership, or a trust zone? Does
it cross a people boundary, such as another team's code, data, on-call, or roadmap? Look for new
coupling, shared internals in place of a contract, logic in the wrong owner, and work that copies
another system's job. Who outside the author must know or agree, and is there evidence that they do?
Blocking: the change breaks a recorded architecture decision, or it changes another owner's contract
or system without their agreement.

**Test effectiveness** (`sonnet`, can run code). Follow `test-effectiveness.md`. For code, also give
this subagent "Running the Change" and its worktree path.

**Backwards compatibility** (`sonnet`, read-only). Existing users, callers, data, and deployments must
keep working with no change on their side. List every changed public surface: API, schema, event, file
or output format, configuration key, CLI flag, default value, error type, dependency floor, and stored
data. For each one, name the consumers. Then say what happens to them on upgrade, on rollback, and
while old and new versions run side by side.
Blocking: any breaking change. There is one exception: the change fixes a basic flaw, or it states
the break with a strong reason. Even then, require a migration path, a deprecation period where
possible, and a changelog entry.

## Step 4: Merge and propose a verdict

Follow "Merge" in `review-output.md`. Intent order: security (from the gate), production impact,
backwards compatibility, architecture and boundaries, operations impact, test effectiveness, intent and
outcome.

Write an outcome summary of three lines at most from the `outcome` lines. Say what ships, who it
affects, and what must happen before or after deploy.

## Step 5: Triage

Follow "Triage" in `review-output.md`. Show the outcome summary first.

## Step 6: Deliver

- PR: follow "Post to GitHub" in `review-output.md`. The body starts with the banner, then the line
  `<!-- outcome-review -->`, then the verdict and the outcome summary.
- Branch or document: write the kept findings to `$RECORD`. The file starts with the banner and the line
  `reviewed_sha: $HEAD_SHA`. Show the path.

## Own Changes

The change belongs to the user if the PR author is `gh api user -q .login`, or if the commits use
`git config user.email`. If you are not sure, ask.

For the user's own change, the triage step also asks: post the findings, fix them, or both? If both,
post first, then fix. The user chooses for each finding to fix it, reply to it, or skip it. Before a
fix, make sure that the change's branch is checked out in the user's working copy and that the working
copy is clean. Commit each fix. Run tests for the fixes in a `$WORK` worktree, never in the working
copy. For a PR, push after the user says yes. Never force-push. If
`agentsmith-pr-comments:address-pr-comments` is installed, use it for findings that are already posted.

## Re-review

The user can ask for a new review of the same change after new commits.

1. Find the earlier findings. For a PR, look in the review and comment lists for bodies with
   `<!-- outcome-review -->`, and read their reply threads. For a branch or document, read `$RECORD`.
   If there are no earlier findings, do a full review.
2. Set `$OLD_SHA` to the last reviewed sha: the `commit_id` of the last outcome review, or the
   `reviewed_sha` line.
3. Run the gate on the full new head.
4. A document always gets a full review. For code, do a full review if
   `git merge-base --is-ancestor $OLD_SHA $HEAD_SHA` fails (force-push or rebase),
   or if `git rev-list --merges $OLD_SHA..$HEAD_SHA` is not empty (base merged in). Otherwise, review
   only `git diff $OLD_SHA $HEAD_SHA`, with the full change as context.
5. Mark each earlier finding as resolved, still open, or no longer relevant. Use the author's replies.
6. Triage as usual. For a PR, post one new review that lists resolved and open findings. Reply on each
   open thread only if the user asks.

## Errors and Rules

- If a chosen model is not available, tell the user and ask. Never run the gate on a weaker model
  without asking.
- If a subagent fails, run it again one time. Then report the gap.
- If `gh api` cannot read the repo in PR mode, stop. Ask the user to authenticate `gh`.
- If the PR is closed or merged, ask the user if the review must continue.
- Ask the author about intent. Do not guess.
