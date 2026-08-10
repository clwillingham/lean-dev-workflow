---
name: codebase-recon
description: Answers a bounded question about an unfamiliar codebase by dispatching a budgeted subagent that returns a short cited answer instead of a search transcript. Use whenever you need to know where something lives, whether a mechanism already exists, how something is wired, or what a caller expects — during planning, mid-implementation, or any time you are about to start grepping around a repository to answer a question.
---

# Codebase Recon

Delegated search. The subagent burns tens of thousands of tokens exploring; the calling context receives a few hundred with citations. This is the one place a subagent is unambiguously cheaper than doing the work inline.

## When to use it

Any time you are about to explore a repository to answer a question. Signals: "where is X handled", "does this already have Y", "what calls Z", "how is W configured", "is there an existing pattern for V".

**One question per dispatch.** Multiple unknowns mean multiple subagents, run in parallel.

## Writing the question

The brief is fixed; the question is yours. A good question is answerable and closed:

- Good — "Does `PostingBatch` have a uniqueness constraint or idempotency key?"
- Good — "Where is the retry policy for outbound HTTP configured?"
- Bad — "How does the posting system work?" (unbounded, invites an essay)
- Bad — "How should we make posting idempotent?" (asks for a solution, not a fact)

Recon answers questions about what **is**. It does not propose what **should be**.

## Brief

Use verbatim.

```
Answer one question about this codebase. Do not modify anything.
Do not propose solutions or improvements.

QUESTION: <single question>
BUDGET: stop as soon as you can answer, or after ~15 tool calls.

Output: 150 words maximum. Cite file:line for every claim.
If you cannot answer, output UNKNOWN and name what you would need.
```

The budget and word limit are the point. Capable models will keep exploring past the answer and will write a report about what they found. Both are pure cost.

## Handling the result

Write the answer where it will be reused — the **Unknowns** section of the work file, with its citations intact. An answer that stays only in context has to be bought again next session.

If the result is `UNKNOWN`, either refine the question and re-dispatch once, or promote it to an **Open Question** for the human. Do not go exploring inline to make up the difference.
