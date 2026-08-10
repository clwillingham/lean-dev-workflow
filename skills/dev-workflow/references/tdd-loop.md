# TDD loop

Applies when the effective contract says `tests: tdd`. The discipline is intact; the ceremony is not.

## Granularity

**One cycle per behavior, not per assertion.** A single test may carry several assertions about the same behavior. Do not run a separate red/green cycle for each one.

A behavior is something a caller could observe: "a conflicting claim returns without posting," not "the return value is not null."

## The cycle

1. **Write the test.** It must fail for the right reason — because the behavior is missing, not because of a typo or a missing import.
2. **Run targeted only.** `dotnet test --filter`, `vitest path/to/file`, `pytest path::test`. Never the full suite.
3. **Capture the failure line, not the run.** One line naming the test and the assertion.
4. **Implement the minimum that passes.** No speculative generality, no adjacent improvements.
5. **Run targeted. Capture the summary line only** — "12 passed". Never paste passing test output into context.
6. **Refactor if warranted**, then re-run targeted.

## Commits

**One commit per task, not per cycle.** Review findings produce additional commits; each sha goes onto the task's `commits:` list.

## The full suite

Runs **once**, at the ship gate, after the last task. Not between cycles, not between tasks.

## Test quality

The code reviewer checks whether each test would fail if the behavior were removed. Write tests that would.

Specifically, avoid:
- tests with no assertions
- assertions that restate the implementation rather than the requirement
- tests that pass against an empty implementation
- mocks asserted against themselves

## No narration

Do not announce phases. "Now writing a failing test," "entering GREEN," "the test now passes" — all of it is cost with no information. A failure line, a diff, and a summary line are the evidence.
