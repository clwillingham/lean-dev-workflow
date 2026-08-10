# The rigor contract

## Resolution order

**Checklist → file → task.** Read it in that order, every time:

1. The **escalation checklist** proposes a starting contract from the nature of the change.
2. The **file-level** `rigor:` block in frontmatter is what the human approved. It wins over the checklist.
3. A **task-level** `rigor:` line overrides the file contract, for that task only, subject to the ratchet rule below.

If a task has no `rigor:` line, the file contract applies unchanged. Most tasks have no `rigor:` line.

## Keys

| Key | Values | Default | Task override |
|---|---|---|---|
| `tests` | `tdd` / `test-after` / `none` | `tdd` for new behavior | **raise only** |
| `review` | `spec+code` / `code` / `skip` | `code` | **raise only** |
| `review_at` | `per-task` / `end` | `end` | **raise only** |
| `rereview` | `always` / `on-nontrivial` / `never` | `always` | free |
| `execution` | `inline` / `subagent` | `inline` | free |
| `triggers_fired` | list | — | set by the checklist, never by hand |

## Ratchets vs levers

**Ratchets** — `tests`, `review`, `review_at`. These are quality guarantees. A task may tighten them and may never loosen them. Ordering, lowest to highest:

- `tests`: `none` < `test-after` < `tdd`
- `review`: `skip` < `code` < `spec+code`
- `review_at`: `end` < `per-task`

A task-level value below the file contract is an error. Keep the file contract's value and note the conflict in the Log.

**Levers** — `execution`, `rereview`. Cost and judgement choices with no quality guarantee attached. A task may set these either way.

## Escalation checklist

Check the change against each category. **Any hit** sets `tests: tdd`, `review: spec+code`, `review_at: per-task`, and records the category in `triggers_fired`:

- authentication, authorization, or session handling
- money, pricing, rates, or financial calculation
- database migration or schema change
- public or consumed API contract, or serialization shape
- concurrency, scheduling, retries, or idempotency
- deleting or bulk-mutating data
- crossing a service or deployment boundary

**No hits**, and the change is bounded work on already-covered code → propose `tests: test-after`, `review: code`, `review_at: end`.

**New feature work gets `tests: tdd` regardless of hits.**

This is pattern-matching against named categories, not risk estimation. Do not reason about how risky something feels — check whether it lands in a category. The human corrects the proposal at approval; that is the one place risk judgement happens.

## Choosing `execution`

Inline is the default and cheaper in the common case: no cold start, and the output is already where the next task needs it.

**Use `subagent` when:**
- subagents route to a cheaper or faster model
- the task produces high-volume output that would pollute the main context (bulk codegen, large fixtures, wide mechanical refactors)
- several tasks touch disjoint files and could run in parallel
- the task is exploratory enough that its dead ends aren't worth keeping

**Stay inline when:**
- the task builds directly on the previous task's work
- the task is small, or `tests: tdd` with tight cycles
- the working context is useful for the next task
