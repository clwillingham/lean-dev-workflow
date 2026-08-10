---
name: plan-work
description: Creates and develops the work file for a code change — intent, open questions, unknowns, rigor contract, and task breakdown — and stops for human approval. Dispatched by dev-workflow when there is no active work file or when status is draft. Use directly when the user asks to plan, spec, scope, or think through a change before building it, or when resuming an unfinished plan.
---

# Plan Work

Produces a `docs/work/` file that a human approves. Writing implementation code during this skill is forbidden.

Read `dev-workflow/references/work-file.md` for the file structure and `dev-workflow/references/contract.md` for the contract before you start.

## Step 1: Create the file immediately

Before the intent is settled, before there are tasks. `docs/work/YYYY-MM-DD-slug.md`, `status: draft`, with the title and a one-line problem statement.

This is not bookkeeping. It means the conversation survives a dropped session — a later session reads the file, sees `draft`, and resumes the brainstorm where it stopped. Append to the file as you go rather than holding the discussion in context.

## Step 2: Interrogate the intent

**Ask clarifying questions in batches until the intent is genuinely pinned. There is no question budget.** These are the cheapest tokens in the workflow — every ambiguity resolved here is rework avoided later, and rework is where the cost actually lives.

Push on:

- **Boundaries.** What happens at the edges — empty input, concurrent callers, partial failure, the second time it runs?
- **Non-goals.** What must explicitly *not* change? Existing callers, current behavior someone depends on, performance characteristics?
- **Observability of done.** How would you know this worked? What would you check? If nobody can name a check, the requirement isn't pinned yet.
- **Production failure mode.** When this goes wrong in production, what does it look like, and who notices?
- **Existing behavior.** What does the system do today in this situation — is the current behavior wrong, or just undefined?

Write the answers into **Intent** as you get them. Anything the user defers goes into **Open Questions** and blocks approval.

`Done when` criteria must be observable. Rewrite vague answers into checkable ones before recording them.

## Step 3: Set the contract

Run the escalation checklist in `contract.md` against the change. Record `triggers_fired`. Write the resulting `rigor:` block into frontmatter.

You are pattern-matching against named categories, not estimating risk. If a category applies, it fires — even if the change feels small.

## Step 4: Resolve unknowns

List everything about the codebase you'd otherwise discover mid-implementation: where something lives, whether a mechanism already exists, what a caller expects, how something is configured.

Dispatch one `codebase-recon` subagent **per unknown, in parallel**. Write each answer back into **Unknowns** with its `file:line` citation.

Do not explore the codebase yourself. Recon exists so that tens of thousands of tokens of searching stay out of this context.

## Step 5: Break into tasks

- **One behavior per task.** If a task's description needs "and", it is probably two tasks.
- **Roughly ≤3 files each.**
- **Ordered so every task leaves the build green.** A task that leaves the repo uncompilable is scoped wrong.
- **Each names its files.** The implementer may touch only these.
- **Add a `rigor:` line only where it differs** from the file contract. Most tasks won't have one.

Tasks must be independently resumable — the work file plus the named files should be enough to implement a task from a cold context. If a task only makes sense in the shadow of the previous task's working memory, merge them or restate the dependency in the task line.

## Step 6: Stop

Print the contract and the task list. Say plainly that approval is needed.

**Do not set `status: approved` yourself.** A human does that, and on approval you record `base:` as the current HEAD. Approval is the one point where risk judgement happens, and it belongs to the human.

If Open Questions remain unanswered, say so and do not present the plan as ready.
