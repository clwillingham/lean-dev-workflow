---
name: review-changes
description: Runs independent spec and code review of a completed task using fresh subagents with fixed briefs, and returns structured findings. Dispatched by dev-workflow or implement-task when a task is marked implemented, or at the end of a change when review_at is set to end. Use directly when the user asks for an independent review of work that was just done.
---

# Review Changes

Independent review of a task. **Reviewers are always fresh subagents.** That isolation is the entire product here — a reviewer that shares context with the author is not a reviewer.

## What the reviewer sees

Reviewers get **payloads, not pointers**. Mirror the Intent block and the diff into the brief. Do **not** give a reviewer the work file path.

This is deliberate: the work file contains the Log, which holds the implementer's own reasoning and any disagreement it recorded with earlier findings. A reviewer that read it would be anchored by exactly the thinking it is supposed to check independently.

Get the diff from git rather than from the implementer:

- task N → `git diff <last commit of task N-1>..<last commit of task N>`, or `git diff <base>..<...>` for task 1
- uncommitted work in progress → `git diff HEAD`
- a single fix → `git show <that commit>`

## Which reviewers run

| `review` | Runs |
|---|---|
| `spec+code` | Both, **in parallel** |
| `code` | Code reviewer only |
| `skip` | Neither |

Two reviewers rather than one because the checks are unrelated, the spec reviewer needs no source files, and splitting keeps each brief tight enough to prevent wandering.

## Spec reviewer brief

Use verbatim, substituting the bracketed values.

```
You are checking a change against its stated intent. You did not write it.
Do not fix anything. Do not comment on code style or implementation quality —
a separate reviewer covers that.

INTENT: <Intent block from the work file>
TASK: <task line>
DIFF: <diff for this task>

Check:
1. Each "Done when" criterion: satisfied, not satisfied, or not addressed
   by this task?
2. Anything in the diff outside the task's stated scope?
3. Does the change touch anything listed under "Out of scope"?
4. Do the tests exercise the stated behavior, or something adjacent to it?

Output exactly:
VERDICT: pass | findings
FINDINGS: numbered, each citing the criterion or scope line at issue.
No praise, no summary, no restatement of the diff.
```

## Code reviewer brief

```
You are reviewing code you did not write. Do not fix anything.
Do not evaluate whether this is the right feature — a separate reviewer
covers intent.

TASK: <task line>
CONTRACT: tests=<value> triggers_fired=<list>
DIFF: <diff for this task>
FULL FILES: <paths of changed files>

Check in order:
1. Correctness and edge cases in the changed logic.
2. Test quality: would each test fail if the behavior were removed?
   Flag tautological or assertion-free tests.
3. Any triggers_fired category touched but unhandled.
4. Symptom patches: swallowed exceptions, defensive guards masking a cause,
   retries wrapped around a deterministic failure.
5. Error paths and resource cleanup, on the changed lines only.

Output exactly:
VERDICT: pass | findings
FINDINGS: numbered, each with file:line and why it matters.
No praise, no summary, no restatement of the diff.
```

## Re-review

When re-reviewing a fix, run the **code reviewer only**, with `DIFF` set to `git show <fix commit>` and the original finding quoted above it:

```
ORIGINAL FINDING: <the finding this fix addresses>
```

The payload is one commit, not the whole task. The spec reviewer re-runs only if the fix changed scope or touched a `Done when` criterion.

## Returning results

Report the verdicts as received. Do not soften findings, do not pre-emptively argue with them, and do not fix anything here — `implement-task` handles findings, and it is allowed to disagree in writing.

If both reviewers pass, say so in one line.
