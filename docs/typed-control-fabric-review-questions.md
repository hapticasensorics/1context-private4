# Typed Control Fabric Review Questions

Use this file during engineering review. The goal is not to approve everything.
The goal is to force every concept to defend itself.

## Architecture Questions

- Is the DSL truly needed, or could ordinary Python plus Pydantic models express
  the same intent more clearly?
- Which layer is currently doing too much?
- Is there any hidden state that is not represented as an event, artifact,
  evidence receipt, queue row, or persisted scope state?
- Which artifacts should be source of truth, and which are derived/cache?
- Which parts must survive process restart?
- Which parts must be portable into the public release boundary?

## DSL Questions

- Does each primitive have one job?
- Are `signal` and `guard` different enough to both exist?
- Should guards be executable predicates, named predicate references, or
  documentation only?
- Should `step` be allowed to mutate source, or should mutating work always be
  a guarded job with ownership?
- Should `parallel`, `retry`, and `timeout` belong in the DSL, or should they
  be queue/supervision policy only?
- Should `artifact` and `evidence` live in the state-machine language or in a
  separate contract package referenced by machines?

## Pydantic Questions

- Where should strict validation start: builder methods, `to_ir()`, loader, or
  production verification?
- Which boundaries should reject unknown fields?
- How should experimental fields be represented?
- Should schemas be generated into runtime only, or checked into plugin source?
- How do we version migrations for persisted payloads?
- Should route plans, queue items, and evidence receipts share base models?

## Agent Orchestration Questions

- What is the smallest contract needed to launch a hired agent?
- What is the smallest evidence receipt needed to trust a completed job?
- How should a job report `skip`, `forget`, `defer`, `no_change`, and
  `needs_wider_context`?
- Which failures are retryable?
- Where does dead-letter classification happen?
- How does an operator approval gate appear in the fabric?

## API Questions

- Does the authoring API read cleanly enough that a future agent can review it?
- Are there too many verbs?
- Are there too many ways to express the same transition?
- Should `Machine.to_ir()` ever return invalid IR?
- Should plugin-authored machine files be allowed to return raw dicts?
- Should all plugin machines import a versioned DSL module?

## Removal Candidates

- Raw dict machine definitions.
- Freeform guard expressions.
- Freeform signal expressions.
- Freeform action params.
- Silent normalization.
- Manual production checks superseded by model validators.
- Any status string that duplicates another layer's enum.

## Design Review Outcome

At the end of review, each item should be marked:

- keep
- keep but rename
- move to Pydantic
- move to ordinary Python
- move to agent prompt/job contract
- delete
- defer to spike

