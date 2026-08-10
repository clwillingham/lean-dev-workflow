# Work file structure

Path: `docs/work/YYYY-MM-DD-slug.md`, committed to the repo. Archived to `docs/work/done/` when complete.

The work file is the single source of truth. All state lives here, not in context. Any skill can resume cold by reading it.

## Full example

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
- [ ] Does any runbook assume the current double-post behavior?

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

## Sections

**Frontmatter** — `status` (`draft` / `approved` / `done`), `base` (HEAD at approval), and the `rigor` contract.

**Intent** — the spec. What and why. Human-owned, stable, survives replanning. Scales with the work: a small bugfix gets three bullets. `Done when` criteria must be *observable* — something a test or a command can check. "Works correctly" is not a criterion; "two concurrent runs produce one posting" is.

**Open Questions** — for the **human**. Unanswered ones block approval.

**Unknowns** — for the **codebase**. Answered by `codebase-recon`, each with a `file:line` citation. A living list: append new ones during implementation rather than guessing.

**Tasks** — the plan. One behavior per task, roughly ≤3 files each, ordered so every task leaves the build green.

```
- [ ] N. <what this task does>
      files: <paths this task may touch>
      rigor: <overrides, only where they differ from the file contract>
      commits: [<sha>, ...]
```

Markers: `[ ]` pending → `[~]` implemented, awaiting review → `[x]` reviewed and done.

**Log** — one line per event. Review verdicts, findings and their resolution, root causes found, and any disagreement with a reviewer along with the reasoning. Reviewers never see the Log; it exists for humans and for future sessions.

## Git anchoring

Diffs are reconstructed from git rather than carried in context.

- task 1 → `git diff <base>..<last commit of task 1>`
- task N → `git diff <last commit of task N-1>..<last commit of task N>`
- whole change → `git diff <base>..HEAD`
- a single fix → `git show <that commit>`

`commits` is a list because a task with review findings produces an implementation commit followed by one commit per round of fixes.
