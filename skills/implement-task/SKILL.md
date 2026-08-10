---
name: implement-task
description: Executes the next pending task from an approved work file, then dispatches review and records the commit. Dispatched by dev-workflow when a work file has status approved with unchecked tasks, when review findings need addressing, or when all tasks are done and the ship gate should run. Use directly when the user says to continue, proceed, or implement the next task.
---

# Implement Task

Executes exactly one task from an approved work file. Read `dev-workflow/references/work-file.md` and `dev-workflow/references/contract.md` if you have not already.

## Step 1: Read state and resolve the contract

Read the work file. Confirm `status: approved` — if it is `draft`, stop and go back to `plan-work`.

Take the **first `[ ]` task**. Resolve its effective contract: file-level `rigor:`, overridden by the task's own `rigor:` line, with ratchets raise-only. Details in `contract.md`.

## Step 2: Load only what the task names

Read the files listed on the task line, plus the answers already recorded in **Unknowns**. Nothing else.

Do not re-explore the codebase. Everything the plan learned is already in the file.

## Step 3: New unknown?

If something you need isn't in the file, **append it to Unknowns and dispatch `codebase-recon`.** Write the answer back.

Do not guess, and do not start grepping. Unbounded exploration inside implementation is the main way this workflow leaks tokens.

## Step 4: Implement

If `tests: tdd`, follow `dev-workflow/references/tdd-loop.md`.

If `tests: test-after`, write tests before marking the task implemented — "after" means after the implementation, not after the review.

If `tests: none`, implement directly.

Touch only the files the task names. If you notice a problem outside the task's scope, **record it in the Log; do not fix it.** Unrelated fixes hide inside diffs and defeat review.

Run only the tests covering this task. Capture summary lines, not full output.

## Step 5: Mark implemented

Mark the task `[~]`. Append one line to the **Log**.

## Step 6: Review

Dispatch `review-changes` per `review` and `review_at`. If `review_at: end`, only do this after the last task.

**Never mark a task `[x]` without a verdict.**

## Step 7: Address findings

For each finding, either fix it, or **record disagreement in the Log with your reasoning** — reviewers can be wrong, and a documented disagreement is a legitimate outcome. What is not legitimate is silently ignoring a finding.

Re-run targeted tests. Then re-review per `rereview`:

- `always` (default) — re-run the **code reviewer** against the fix commit alone, paired with the finding it addresses. Not the whole task diff.
- `on-nontrivial` — re-review only if the fix was substantial.
- `never` — skip.

The spec reviewer re-runs only if addressing findings changed scope or touched a `Done when` criterion.

## Step 8: Commit

Commit and append the sha to the task's `commits:` list. Implementation first, then one commit per round of fixes.

Mark `[x]` once review passes.

## Step 9: Ship gate

When no `[ ]` tasks remain:

1. Run the **full test suite** — the only time it runs.
2. Run lint and build.
3. Check the whole diff (`git diff <base>..HEAD`) for anything outside the tasks' stated scope.
4. Set `status: done` and move the file to `docs/work/done/`.

## Context between tasks is disposable

The work file is sufficient to resume any task from a cold context. Do not carry state forward in your head, do not rely on remembering what task 2 did, and do not treat a compaction as data loss. Write what matters into the file.

## No narration

Do not describe the process as you go. A failure line, a diff, and a summary line are the evidence.
