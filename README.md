# Lean Dev Workflow — Phase 1

Five skills implementing the workflow in `PROPOSAL.md`.

```
README.md
PROPOSAL.md            the design
skills/                 skills.sh layout — one directory per skill
  dev-workflow/          entry point / router — the only broad trigger
    SKILL.md
    references/
      work-file.md       work file structure + git anchoring
      contract.md        contract keys, resolution order, escalation checklist
      tdd-loop.md        compressed TDD cycle
  plan-work/             intent → contract → unknowns → tasks → STOP for approval
  implement-task/        one task, inline, then review, then commit
  review-changes/        spec + code reviewers, fresh subagents, fixed briefs
  codebase-recon/        budgeted delegated search
```

## Install via skills.sh

The `skills/` container follows the [skills.sh](https://skills.sh) layout, so
the set installs directly with the `skills` CLI:

```
# all five skills
npx skills add <owner>/<repo>

# a single skill
npx skills add <owner>/<repo>/plan-work
```

Shared references live under `dev-workflow/references/` and are referenced by
path from `plan-work` and `implement-task`. Installing the whole set keeps
those paths resolvable within the same skills directory. If your harness
cannot resolve cross-skill paths, either duplicate the two reference files
into each skill or collapse the set into a single skill with subcommands.

## Manual install

Copy each directory under `skills/` into your skills location.

## Making it mandatory

Installing makes the workflow *available*. To make it *required* in a repo,
add one line to CLAUDE.md:

```markdown
This repo uses the dev-workflow skill for all non-trivial code changes.
```

## Not yet built (Phase 2)

- `debug-rootcause` — mechanically triggered on the second failure of the
  same test or symptom
- `execution: subagent` — `implement-task` is inline-only for now, so the
  first measurements are clean

## Untested assumptions

1. Whether `dev-workflow` triggers reliably enough without the CLAUDE.md line.
2. Whether the escalation checklist fires on the right things — too eager and
   everything escalates to full rigor, too lax and defects escape.
3. Whether tasks really are independently resumable from the work file.
4. Whether reviewers respect "no praise, no summary" or pad anyway.
