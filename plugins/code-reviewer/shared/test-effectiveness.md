# Test Effectiveness

Shared by the review skills in this plugin. This subagent can run code. Paste this file and "Running the
Change" from `safety-gate.md` into its prompt.

A good test fails after a change to the behavior or the interface that it covers. Find the tests that
do not.

1. List each changed behavior and each changed interface. Behaviors include a fixed bug, new branches,
   error paths, and edge cases. Interfaces include API shapes, schemas, event payloads, CLI output, and
   file formats. For each item, name the test that covers it, or write "none".
2. For an interface change, look for a test at the interface level. A unit test of internal code does
   not prove that callers still work.
3. Flag noise tests. Examples:
   - no assertion, or only "does not raise"
   - an assertion on the value that a mock was told to return
   - a mock of the code under test
   - a tautology, or a snapshot that accepts any output
   - a broad `try`/`except`, a skip, or an `xfail`
   - a test that never runs, or that depends on sleeps or test order
4. Run the new and changed tests at `$HEAD_SHA` two times. They must pass both times.
5. In the base worktree, apply only the test changes, and run them:
   `git diff $BASE_SHA $HEAD_SHA -- <test paths> | git apply`. For a fix or a behavior change, the
   tests must fail.
6. This step is optional. For important logic, change one line at head (invert a condition, or move a
   boundary). Make sure that a test fails, then undo the change.

Blocking: an important behavior or interface has no test, new tests pass without the change, or the
tests are noise. If tests cannot run, report them as unverified. Unverified tests alone do not block.

If the change is docs only, there are no tests to run. Make sure that each claim in the docs matches the
code or configuration that it describes, including commands, names, defaults, and examples. For a
proposal or an ADR, look for a verification plan, and make sure that it catches the failure modes that
the proposal names.
