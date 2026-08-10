# Lean Agentic Development Workflow — v5 (final)

Skills are plain markdown plus a state file on disk. Nothing assumes a particular harness; whatever runs them decides how to spawn subagents.

---

## 1. The work file

One file per unit of work, `docs/work/YYYY-MM-DD-slug.md`, committed. Created on the **first substantive turn** — before intent is settled, before tasks exist — so brainstorming itself survives a dropped session. Everything downstream reads it and only it.

Two audiences, two sections:

- **Intent** (the spec) — what and why. Human-owned, stable, survives replanning.
- **Tasks** (the plan) — how. Derived, cheap to regenerate, thrown away when wrong.

Two kinds of gap, kept apart because different parties resolve them:

- **Open Questions** — for the human. Blocks approval.
- **Unknowns** — for the codebase. Resolved by `codebase-recon`. A living list: new ones get appended and answered *during* implementation, not just at plan time.

```markdown
---
status: approved
base: 7f3a91c
rigor:
  tests: tdd
  review: spec+code
  review_at: per-task
  rereview: always
  execution: inline
  triggers_fired: [money, concurrency]
---

# Payment posting job double-posts on overlapping runs

## Intent
- **Problem:** When a scheduled run exceeds its interval, the next run starts
  before the previous commits, and both post the same batch.
- **Behavior change:** A batch posts at most once regardless of run overlap.
- **Out of scope:** Changing the schedule interval. Retry backoff policy.
- **Done when:**
  - Two concurrent runs over the same batch produce exactly one posting.
  - An interrupted run leaves no partial posting.
  - Existing single-run behavior is unchanged.

## Open Questions
- [x] Should a conflicting run log a warning or stay silent? → warning, no alert
- [x] Does any runbook assume the current double-post behavior? → no

## Unknowns
- [x] Existing idempotency key on the posting table?
      → No. `PostingBatch` has PK only. `Data/PostingRepository.cs:88`
- [x] Can two job instances overlap?
      → Quartz, `DisallowConcurrentExecution` not set. `Jobs/PostingJob.cs:21`

## Tasks
- [x] 1. Unique constraint + migration on (BatchId, PostingDate)
      files: Migrations/, Data/PostingRepository.cs
      rigor: execution=subagent
      commits: [a1b2c3d, e4f5a6b]
- [~] 2. Claim the batch inside a transaction before posting
      files: Services/PostingService.cs
- [ ] 3. Treat claim-conflict as a no-op, not an error
      files: Services/PostingService.cs, Jobs/PostingJob.cs
      rigor: rereview=on-nontrivial

## Log
- task 1: reviewed, 1 finding (migration not reversible), fixed in e4f5a6b
```

Intent scales with the work — a small bugfix gets three bullets. Split into a standalone spec document only when the intent outlives the change and several work files will reference it.

---

## 2. Git anchoring

Diffs are never carried in context longer than they're needed; they're reconstructed from git on demand. That requires two anchors:

- **`base`** — set in frontmatter when a human approves the plan. The commit the work started from.
- **`commits`** — a list on the task line. The first is the implementation; each later one is a fix for review findings. A task with a clean first review has one entry.

From those, any diff is recoverable at any later point, in any session:

- task 1 → `git diff <base>..<last commit of task 1>`
- task N → `git diff <last commit of task N-1>..<last commit of task N>`
- whole change → `git diff <base>..HEAD`
- **a single fix** → `git show <that commit>`

That last one matters: **re-review is handed only the fix commit plus the finding it addresses**, not the whole task diff. Re-review payloads stay small no matter how large the task was.

This is also what makes `review_at: end` work, and what lets a post-hoc question be answered days later without the original context. And it's why subagents never echo diffs back — the orchestrator can always fetch one for free.

---

## 3. The contract

All policy in one place. The file-level block sets defaults; a task may carry a `rigor:` line that overrides for that task only. Resolution order is **checklist → file → task**.

| Key | Values | Default | Task override |
|---|---|---|---|
| `tests` | `tdd` / `test-after` / `none` | `tdd` for new behavior | **raise only** |
| `review` | `spec+code` / `code` / `skip` | `code` | **raise only** |
| `review_at` | `per-task` / `end` | `end` | **raise only** (`per-task` is higher) |
| `rereview` | `always` / `on-nontrivial` / `never` | `always` | free |
| `execution` | `inline` / `subagent` | `inline` | free |
| `triggers_fired` | list | — | set by checklist, not by hand |

**Ratchets vs levers.** `tests`, `review`, and `review_at` are quality guarantees — a task may tighten them, never loosen them. `execution` and `rereview` are cost and judgement levers with no guarantee attached, so a task may set them either way.

**Escalation checklist.** Any hit sets `tests: tdd`, `review: spec+code`, `review_at: per-task`, recorded in `triggers_fired`:

auth/authz · money or rate calculation · schema migration · public API contract or serialization shape · concurrency, scheduling, retries, idempotency · data deletion or bulk mutation · crosses a service boundary

No hits, and it's a bounded change to already-covered code → `tests: test-after`, `review: code`, `review_at: end`. New feature work gets `tdd` regardless of hits.

---

## 4. The work file is a state machine

This is how the model decides whether to use a skill: mostly it doesn't decide. It reads state and dispatches. Semantic judgment survives in exactly one place — whether a change is trivial enough to skip the workflow.

| State | Condition | Next action | Skill |
|---|---|---|---|
| **none** | No active file, change is non-trivial | Create the file immediately | `plan-work` |
| **draft** | `status: draft` | Keep planning. **Code is forbidden.** | `plan-work` |
| **approved** | Unchecked tasks remain | Implement first `[ ]` task | `implement-task` |
| **implemented** | Task marked `[~]` | Dispatch review per `review_at` | `review-changes` |
| **findings** | Review returned findings | Address, then re-review per `rereview` | `implement-task` |
| **stuck** | Same test or symptom failed twice | Stop patching | `debug-rootcause` |
| **complete** | All tasks `[x]` | Full suite, lint, `status: done` | `implement-task` |

Every skill opens the same way: read the work file, confirm the state, act. Handoffs go through file state — not model memory, not prose passed between agents, nothing context compaction can eat.

Markers: `[ ]` pending → `[~]` implemented, awaiting review → `[x]` done.

---

## 5. Triggering

**Layer 1 — the `dev-workflow` skill.** The entry point is itself a skill, not a block of CLAUDE.md prose. Its description is already always-resident metadata, so it costs less than the twelve lines it replaces, and it can be installed or omitted per repository — the workflow is opt-in rather than ambient.

Only `dev-workflow` carries a broad, pushy description. `plan-work`, `implement-task`, and `review-changes` are described narrowly, as things `dev-workflow` dispatches to, so the five skills don't compete for the same triggers. `codebase-recon` and `debug-rootcause` keep independent descriptions, since they're entered mid-problem rather than through the router.

**Availability vs mandate.** Installing the skill makes the workflow *available*. To make it *mandatory* in a given repo, one line in CLAUDE.md is enough:

```markdown
This repo uses the dev-workflow skill for all non-trivial code changes.
```

One line, per repo, entirely optional — instead of a twelve-line block every project inherits.

**Layer 2 — state dispatch.** Inside any skill, the work file decides the next move.

**Layer 3 — explicit invocation.** For `debug-rootcause` and `codebase-recon`, entered mid-problem rather than from a clean state.

---

## 6. Pointers vs payloads

Two ways to give a subagent its context, and the choice is principled rather than stylistic:

**The implementer gets a pointer** — the work file path and a task number. It needs current, complete state, and a mirrored copy can go stale between composition and execution. It also benefits from seeing Unknowns already answered.

**The reviewers get payloads** — Intent and a diff, mirrored into the brief. Independence means *controlled* input. A reviewer that read the work file would see the Log, including the implementer's own reasoning about earlier findings and any push-back it recorded. That is precisely the contamination the spec/code split exists to prevent.

So: pointer where currency matters, payload where isolation matters.

Worth measuring in Phase 3 — a mirrored implementation brief is a one-line variant, and if pointer briefs turn out to encourage subagents to wander into adjacent tasks, mirroring is the fallback.

---

## 7. Skill mechanics

### `dev-workflow`

The router, and the only skill with a broad trigger. Holds no domain logic — just the bypass rule and the state table.

1. Is the change **trivial**? Single-file edit under ~20 lines adding no new behavior — typo, log message, comment, formatting, dependency bump. If unsure, it is not trivial. Trivial → do it directly, no work file.
2. Otherwise scan `docs/work/` for a file with `status: draft` or `approved`.
3. Dispatch per the state table in §4.
4. Two invariants it enforces regardless of state: **never write code while `status: draft`**, and **never mark a task `[x]` without a review verdict**.

"Adds no new behavior" is checkable. "Is this simple?" is not — which is why the bypass is phrased the first way.

### `plan-work`

1. **Create the work file now**, `status: draft`, title and problem statement only. Everything below appends to it.
2. **Interrogate the intent.** Ask clarifying questions in batches until Intent is genuinely pinned — no fixed budget. Planning questions are the cheapest tokens in the workflow; each one answered here is rework avoided later. Push on boundaries, on what must explicitly *not* change, on how you'd know it worked, on what the production failure mode looks like. Anything deferred goes to **Open Questions** and blocks approval.
3. **Run the escalation checklist**, write the contract.
4. **Unknowns.** Anything that would otherwise surface mid-implementation. One `codebase-recon` subagent per unknown, in parallel. Answers written back into the file.
5. **Tasks.** One behavior per task, roughly ≤3 files each, ordered so every task leaves the build green. Each names its files, and carries a `rigor:` line only where it differs from the file contract.
6. **Stop.** Print contract and tasks. Only a human sets `status: approved`; on approval, record `base:` as the current HEAD.

### `implement-task`

1. Read the work file. Take the first `[ ]` task. Resolve its effective contract (file-level, overridden by the task's `rigor:` line, ratchets raise-only).
2. **Dispatch by `execution`:** inline → steps 3–6; subagent → the implementation brief in §8, then resume at step 7.
3. Read only the files the task names, plus recon answers already in the file. Do not re-explore.
4. **New unknown surfaces mid-task?** Append it to Unknowns, dispatch `codebase-recon`, write the answer back. Do not guess, and do not go exploring inline.
5. If `tests: tdd`, follow `references/tdd-loop.md`. If `test-after`, tests land before the task is marked implemented.
6. Run only the tests covering this task.
7. Mark `[~]`, append one line to Log.
8. Dispatch review per `review` and `review_at`.
9. **Findings:** fix them, or record disagreement in the Log with reasoning. Re-review per `rereview`.
10. Commit and append the sha to the task's `commits:` list — implementation first, then one per round of fixes. Mark `[x]` once review passes.
11. No `[ ]` tasks left → full suite, lint/build, `status: done`.

No narration of process. A pass/fail line and a diff are the evidence.

### Choosing `execution`

Inline is the default and cheaper in the common case: no cold start, and the output is already where the next task needs it.

**Reach for `subagent` when:**
- subagents route to a cheaper or faster model
- the task generates high-volume output that would pollute main context (bulk codegen, large fixtures, wide mechanical refactors)
- several tasks touch disjoint files and can run in parallel
- the task is exploratory enough that its dead ends aren't worth keeping

**Stay inline when:**
- the task builds directly on the previous task's work
- the task is small, or the contract is `tdd` with tight cycles
- you want the working context available for the next task

The work file lowers the cost of *both* modes — hydration is a small precise payload rather than "go read the repo and reconstruct where we were." That's what makes subagent execution reasonable again rather than the default tax it used to be.

---

## 8. Fixed briefs

Composed by the skill from templates, never freehand. Loose briefs are exactly where capable subagents expand to fill ambiguity.

### Implementation (when `execution: subagent`)

```
Implement exactly one task.

WORK FILE: docs/work/<file>.md
YOUR TASK: task <N>

Read the work file first. Implement only what task <N> states, touching only
the files it names. The Intent section is context — do not expand scope to
satisfy it. Do not implement any other task. Do not refactor outside the
named files. Do not fix unrelated problems you notice — report them instead.

Follow the effective contract for task <N> (file-level rigor, overridden by
the task's own rigor line). If tests=tdd, work test-first: one cycle per
behavior, targeted test runs only.

When done, run only the tests covering this task. Do not commit.
Do not modify the work file.

Output exactly:
FILES CHANGED: <paths>
TESTS: <summary line from the targeted run>
NOTES: anything you could not do, or problems seen but not fixed. Omit if none.
No diff, no narration, no restatement of the task.
```

The orchestrator pulls the diff from git; echoing it back is duplication. The subagent doesn't touch the work file — the orchestrator owns state, so a failed or half-finished subagent can't corrupt it.

### Spec reviewer

```
You are checking a change against its stated intent. You did not write it.
Do not fix anything. Do not comment on code style or implementation quality —
a separate reviewer covers that.

INTENT: <Intent block>
TASK: <task line>
DIFF: <git diff for this task>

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

### Code reviewer

```
You are reviewing code you did not write. Do not fix anything.
Do not evaluate whether this is the right feature — a separate reviewer
covers intent.

TASK: <task line>
CONTRACT: tests=<...> triggers_fired=<...>
DIFF: <git diff for this task>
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

`review: spec+code` runs both in parallel; `review: code` runs the second only; `review: skip` runs neither.

**Re-review** (`rereview: always`, the default) runs the code reviewer over **the fix commit alone**, paired with the finding it was meant to address — not the whole task diff. The brief is the same, with `DIFF` set to `git show <fix commit>` and the original finding quoted above it. The spec reviewer re-runs only if addressing findings changed scope or touched a `Done when` criterion. `on-nontrivial` restores a judgement call where you'd rather have one; `never` is for throwaway work.

### Recon

```
Answer one question about this codebase. Do not modify anything.
Do not propose solutions or improvements.

QUESTION: <single question>
BUDGET: stop as soon as you can answer, or after ~15 tool calls.

Output: 150 words maximum. Cite file:line for every claim.
If you cannot answer, output UNKNOWN and name what you would need.
```

---

## 9. Supporting references

### `references/tdd-loop.md`

- **One cycle per behavior, not per assertion.** A behavior may carry several assertions in one test.
- Write the test, run **targeted only**, capture the failure line, not the run.
- Implement the minimum that passes.
- Run targeted, **capture the summary line only.** Never paste passing output into context.
- Refactor if warranted; re-run targeted.
- **One commit per task**, not per cycle. Full suite once, at the ship gate.

### `references/contract.md`

Contract schema, resolution order, escalation checklist, ratchet/lever rules. Loaded by `plan-work` always and by `implement-task` only when a task carries a `rigor:` override.

### `debug-rootcause`

**Mechanical trigger:** the same test or symptom fails twice, or a fix attempt fails. Patching stops there.

1. State the hypothesis in one sentence.
2. Identify the cheapest evidence that *discriminates* between this hypothesis and the next most likely one. Gather only that.
3. Confirm or discard. If discarded, move to the next hypothesis — do not accumulate speculative fixes.
4. Fix at the cause. Add a regression test that fails without the fix.
5. Record the cause in the Log, one line.

---

## 10. Walkthrough

**Turn 1.** You describe the double-posting bug. No work file, non-trivial → `plan-work` creates `docs/work/2026-08-09-posting-double-post.md`, `status: draft`, and starts asking: what does the batch key on, what happens to a partially-posted batch today, should a blocked run be visible in monitoring, what must not change. Two answers you don't have go to Open Questions.

**Turn 2 (new session, three days later).** File is read, state is `draft`, the brainstorm resumes where it stopped. Nothing was lost with the context.

**Turn 3.** Checklist fires on `money` and `concurrency` → contract escalates. Two `codebase-recon` subagents run in parallel; each greps freely and returns ~120 words with file:line. Main context gains ~250 tokens and never sees the search.

**Turn 4.** Three tasks drafted, each build-green. Task 1 gets `execution=subagent` — a migration plus repository plumbing, mechanical and self-contained. **Stop.**

**Turn 5.** You answer the last Open Question, reorder tasks 2 and 3, set `approved`. `base: 7f3a91c` is recorded. Under a minute, and it's the only risk judgment anyone makes.

**Turn 6.** Task 1 dispatches to an implementation subagent, which is handed a file path and a task number. It returns three lines. The orchestrator pulls the diff from git. Spec and code reviewers run in parallel — spec passes, code returns one finding: the migration isn't reversible. Implementation commits as `a1b2c3d`; the fix commits as `e4f5a6b`, and the code reviewer re-runs against that one commit plus the finding it addresses — a few dozen lines, not the whole task.

**Turns 7–8.** Tasks 2 and 3 run inline; task 3 builds directly on task 2. Task 3's code reviewer flags a swallowed exception as a symptom patch — a real catch, and the reason review keeps its subagents.

**Turn 9.** Full suite, build, `status: done`. Three commits, anchored, and a work file that explains every one of them.

Main context at the end: the work file, three diffs, ~six lines of test summaries. Not three implementation transcripts, not a re-read of the repo, not forty red/green cycles.

---

## 11. Mapping from superpowers

| Superpowers | Here |
|---|---|
| Brainstorming skill | Steps 1–2 of `plan-work`, persisted from turn one |
| Writing plans skill | Steps 3–5 of `plan-work`, same file |
| Subagent-driven implementation | A per-task knob, with a fixed pointer brief instead of a freehand one |
| Per-assertion RED/GREEN/REFACTOR | One cycle per behavior; `references/tdd-loop.md` |
| Verification before completion | Ship gate inside `implement-task` |
| Code review | Split into spec and code reviewers, both fresh subagents, fixed briefs |
| Systematic debugging | `debug-rootcause`, mechanically triggered |
| Ad-hoc exploration | `codebase-recon`, bounded and budgeted |

---

## 12. Build order

**Phase 1 — spine.** `dev-workflow`, `plan-work`, `implement-task`, `review-changes`, `codebase-recon`, plus `references/contract.md` and `references/tdd-loop.md`. `implement-task` ships inline-only, so the first measurements are clean. Recon ships in Phase 1 because `plan-work` depends on it.

**Phase 2 — support.** `debug-rootcause` and the subagent execution path.

**Phase 3 — measure.** Run 6–8 representative tasks under both workflows. Compare total tokens, rework rate, and **escaped defects** — the metric that decides this. Also worth A/B-ing here: pointer vs mirrored implementation briefs. If escapes hold flat and tokens drop, ship it. If escapes rise, tighten the escalation checklist before adding process back.

---

## 13. Known soft spots

Not blockers — the places this design is most likely to be wrong:

1. **Contract resolution is three-layered** (checklist → file → task). That's the largest policy surface in the design and the piece most likely to confuse a model mid-run. `references/contract.md` must state the resolution order plainly and first.
2. **`execution: subagent` reintroduces the failure mode this workflow exists to fix.** The fixed brief is the only guard, and it's untested. If subagent tasks still over-scope, tighten the brief before widening use of the knob.
3. **Task independence is assumed.** Inline execution is cheap because tasks resume cold from the work file. If tasks routinely need context that lived only in the previous task's working memory, either the breakdown is too coupled or the file isn't carrying enough.
4. **The work file can rot.** It's committed, so a stale `status: draft` file left on a branch will be found by a later session and treated as active. Needs a cleanup convention — probably archiving to `docs/work/done/` on completion.
