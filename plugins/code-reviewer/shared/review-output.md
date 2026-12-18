# Review Output

Shared by the skills in this plugin: the banners, the finding format, triage, and posting.

## Banner

Every posted comment starts with this banner. This includes the review body and each inline comment.
A findings file written to disk also starts with it. Commit messages do not get the banner.

```
<details><summary>🤖 Drafted by AI ({Model}) · a human picked the focus and the findings</summary>
Not written by a human. A human chose the review focus, triaged the findings, and made the final call.
</details>
```

A reply to review feedback uses this banner instead. `address-pr-comments` uses it to tell its own replies
from reviews that come from the same account. Older replies start with `> [!NOTE]` and then
`🤖 AI reply` or `🤖 Automated comment by`. Treat them the same way.

```
<details><summary>🤖 AI-written ({Model}) reply, human-directed</summary>
Not written by a human. A human chose which feedback to act on.
</details>
```

`{Model}` is the display name of the current model. The banner is one collapsed line, so that PRs with many
comments stay short. Put a blank line after `</details>`, or GitHub does not render the Markdown that
follows.

## Finding Format

Each review subagent returns these fields:

- `intent`: the name of its review area.
- `summary`: one line.
- `evidence[]`: commands that ran and their results. Only subagents that run code fill this in.
- `unverified[]`: checks that the subagent did not do, and why.
- `findings[]`, each with these fields:
  - `blocking`: yes or no.
  - `kind`: `issue`, `question`, `nit`, or `optional`.
  - `file`, `line`, `start_line`: only for new-side lines inside the diff, or for lines in a document.
  - `body`: the problem and the action, in one or two sentences.
  - `suggestion`: optional. The exact replacement text for lines `start_line` to `line`, with
    indentation. Use it only for small fixes that you are sure of.

## Merge

1. Merge duplicate findings by root cause. Keep the most specific location.
2. Put blocking findings first, then other issues and questions, then `nit` and `optional`. In each
   group, use the intent order of the calling skill.
3. A finding with a diff location becomes an inline comment. A finding with a `suggestion` becomes a
   GitHub suggested change. All other findings go in the review body.
4. Propose one verdict:
   - Approve (`APPROVE`): there are no blocking findings and no open questions.
   - Request changes (`REQUEST_CHANGES`): there is at least one blocking finding.
   - Comment (`COMMENT`): there are only non-blocking issues or open questions.

## Triage

Show the user these items:

- the gate verdict, in one line
- the numbered findings in priority order, each with its blocking state, intent, `file:line` or
  "overall", text, suggestion, and any evidence from code that ran
- the proposed verdict, with a one-line reason
- the unverified checks, and why each one did not run
- any questions for the author, with a choice: post the question, or the user answers it now

Then wait. The user can keep, drop, merge, or rewrite any finding. The user can also change a
blocking state or the verdict. Show the final text before you post. Do not post anything until the
user says yes.

## Post to GitHub

Write the payload to `$WORK/review.json`, then post it:

```bash
gh api repos/$OWNER/$REPO/pulls/$PR/reviews --method POST --input "$WORK/review.json"
```

```json
{
  "commit_id": "<gated head sha>",
  "event": "REQUEST_CHANGES",
  "body": "<banner>\n\n**Request changes.**\n\n1. <overall finding>",
  "comments": [
    { "path": "src/foo.py", "line": 42, "side": "RIGHT", "body": "<banner>\n\n<comment>" },
    { "path": "src/bar.py", "start_line": 10, "line": 12, "side": "RIGHT", "start_side": "RIGHT",
      "body": "<banner>\n\n<comment>\n\n```suggestion\n<replacement for lines 10-12>\n```" }
  ]
}
```

- The body holds the banner, the verdict in words, and the overall findings, numbered in priority order.
- A suggestion block holds the complete replacement for its line range, with correct indentation.
- If the head moved since the gate, and the calling skill did not move it, stop. Run the review again
  from the start.
- If GitHub rejects an inline comment as outside the diff, move that comment to the body. Then post again.
- If the PR author is the authenticated user (`gh api user -q .login`), post the review as `COMMENT`.
  Put the verdict in the body. GitHub does not let authors approve or reject their own PRs. If
  `gh api user` fails (for example, with an App token), ask the user if they wrote the PR.
