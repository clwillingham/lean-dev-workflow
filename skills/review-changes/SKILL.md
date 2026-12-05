---
name: review-changes
description: Runs independent spec and code review of a completed task using fresh subagents with fixed briefs, returns severity-tagged findings, and records deferred findings in a triage backlog. Dispatched by dev-workflow or implement-task when a task is marked implemented, or at the end of a change when review_at is set to end. Use directly when the user asks for an independent review of work that was just done.
---

# Review Changes

Independent review of a task. **The first review uses fresh subagents.** That isolation is the entire product here — a reviewer that shares context with the author is not a reviewer. Re-review resumes the same reviewer conversation, for the reasons in that section.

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

## Verdicts and severity

Three verdicts:

- `pass` — every `Done when` criterion is satisfied, and there are no blocker or major findings.
- `pass-with-nits` — criteria are satisfied; only `minor` or `nit` findings remain. The task may be marked `[x]`, and the nits go to the triage backlog unless fixed for free.
- `findings` — at least one `blocker` or `major`. The task is not done.

Every finding carries a severity tag:

| Severity | Meaning | Resolution |
|---|---|---|
| `blocker` | Violates a `Done when` criterion, breaks correctness, build, or tests, or exposes a security or data-handling defect | Must be fixed before `[x]`; only a human may explicitly accept it, recorded in the Log |
| `major` | Real defect, or missing coverage on the stated behavior | Fix before `[x]` unless a human accepts it |
| `minor` | Quality or maintainability issue that does not change stated behavior | Fix if cheap; otherwise triage |
| `nit` | Style or preference | Triage or ignore |

**A finding without a concrete failure scenario is not a finding.** Each must cite `file:line` and say what goes wrong, or be dropped. A reviewer that cannot articulate the failure is guessing.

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
VERDICT: pass | pass-with-nits | findings
FINDINGS: numbered. Each starts with [blocker], [major], [minor], or [nit],
cites the criterion or scope line at issue, and states the concrete failure.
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
VERDICT: pass | pass-with-nits | findings
FINDINGS: numbered. Each starts with [blocker], [major], [minor], or [nit],
cites file:line, and states the concrete failure scenario. If you cannot
name a scenario, drop the finding.
No praise, no summary, no restatement of the diff.
```

## Re-review

Re-review **continues the first reviewer's conversation** when the harness supports it. Same subagent, same context: send only the fix and the finding it addresses. The earlier review stays in view, which stops the reviewer from re-litigating the whole task and is the cheapest way to avoid review loops.

```
ORIGINAL FINDING: <the finding this fix addresses>
DIFF: <git show <fix commit>>
```

Run the **code reviewer only**. The spec reviewer re-runs only if the fix changed scope or touched a `Done when` criterion.

If the harness cannot resume a subagent conversation, dispatch a fresh reviewer with the prior verdict and findings included above the fix:

```
PRIOR REVIEW:
VERDICT: <original verdict>
FINDINGS: <original findings>

ORIGINAL FINDING: <the finding this fix addresses>
DIFF: <git show <fix commit>>
```

Either way, the payload is one commit plus the finding, not the whole task. New findings introduced by the fix are allowed and carry severity like any other finding.

## Triage backlog

Findings that survive review but are not fixed go into `docs/work/triage.md` — a single append-only backlog. This is where `minor` and `nit` findings land, plus any `major` a human chose to accept. Nothing gets lost because a reviewer was ignored or a fix felt out of scope.

Write an entry when returning a `pass-with-nits` or `findings` verdict:

```
## YYYY-MM-DD — <task or change slug>
source: <work file path>, commit <sha>, <reviewer: spec|code>
- [ ] [minor] <finding> — `file:line`
      failure: <concrete scenario>
      recommendation: <the smallest fix worth considering>
- [ ] [nit] <finding> — `file:line`
```

Rules:

- One entry per finding. Merge duplicates; do not restate the same defect twice.
- Blockers and majors are not backlogged unless a human explicitly accepts them. They are handled by `implement-task`.
- `[ ]` means undecided. Mark `[x] fixed in <sha>` when a fix resolves it, `[x] keep` when the human wants it planned later, or `[-]` when the human drops it.
- `plan-work` may read the backlog when scoping related work; it must not silently promote entries. Promotion is a human decision.
- Keep the backlog append-only. Resolved entries stay, marked, so the history of what was deferred and why is not rewritten.

## Returning results

Report verdicts as received, with severities intact. Do not soften findings, do not pre-emptively argue with them, and do not fix anything here — `implement-task` handles findings, and it is allowed to disagree in writing.

- `pass` — say so in one line.
- `pass-with-nits` — say so, list the nits, and append them to `docs/work/triage.md`.
- `findings` — list blockers and majors first, then minors and nits, and append the minors and nits to `docs/work/triage.md`.

Do not ask a reviewer to edit files. The reviewer reports; the orchestrator writes the backlog.
