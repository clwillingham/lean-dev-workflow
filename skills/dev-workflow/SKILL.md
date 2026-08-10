---
name: dev-workflow
description: Routes non-trivial code changes through a plan → implement → review workflow backed by a work file in docs/work/. Use this whenever you are about to write, edit, refactor, or fix code, and whenever the user describes a bug, feature, or change to be made — even if they say nothing about planning, tests, or review. Also use it when resuming work, when asked "where were we", or when a docs/work/ file already exists. If you are unsure whether a code change is big enough to need this, use it.
---

# Dev Workflow

The entry point. This skill holds no domain logic — it decides whether the workflow applies, then dispatches based on state.

## Step 1: Is this trivial?

A change is trivial only if it is **a single-file edit under ~20 lines that adds no new behavior**: typo, log message, comment, formatting, dependency bump, renaming a local variable.

**If you are unsure whether a change qualifies, it does not.**

Trivial → make the change directly. No work file, no plan, no review. Do not read further.

Everything else → continue.

## Step 2: Find the state

Scan `docs/work/` for a file with `status: draft` or `status: approved`. There should be at most one active file; if there are several, ask the user which applies before doing anything else.

## Step 3: Dispatch

| State | Condition | Do this |
|---|---|---|
| **none** | No active work file | Use `plan-work`. It creates the file. |
| **draft** | `status: draft` | Use `plan-work`. Planning is unfinished. |
| **approved** | Unchecked `[ ]` tasks remain | Use `implement-task`. |
| **implemented** | A task is marked `[~]` | Use `review-changes`. |
| **findings** | Review returned findings | Use `implement-task` to address them. |
| **stuck** | Same test or symptom has failed twice | Use `debug-rootcause`. Stop patching. |
| **complete** | All tasks `[x]` | Use `implement-task` for the ship gate. |

## Invariants

These hold regardless of state, and you enforce them even when the user pushes:

1. **Never write implementation code while `status: draft`.** Planning is not finished until a human sets `approved`.
2. **Never mark a task `[x]` without a review verdict.**
3. **Only a human sets `status: approved`.** You may propose; you do not approve.

If the user asks you to skip a gate, say which gate and why it exists, then do as they decide — but do not skip one silently.

## Work file format

See `references/work-file.md` for the full structure, and `references/contract.md` for the rigor contract and escalation checklist. Read those from `plan-work`; you do not need them to route.

## Archiving

On completion, move the file to `docs/work/done/`. A stale `status: draft` file left in `docs/work/` will be picked up by a future session and treated as live work.
