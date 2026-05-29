# Typed Control Fabric Review Packet

Status: design review draft  
Branch/worktree: `pydantic-control-fabric`  
Audience: Paul and implementation agents  

## Review Goal

Design the next version of the 1Context state-machine system before encoding
more behavior in code.

This packet exists so we can review the architecture, logical intent, and
authoring API one section at a time. The target is a system that is small,
inspectable, durable, and typed at every boundary.

## Decision To Review

1Context should keep a small Verilog-like control-fabric DSL as the authoring
language for orchestration intent.

1Context should add Pydantic as the typed ABI underneath that language. Pydantic
validates compiled IR, persisted runtime payloads, route plans, evidence
receipts, queue items, supervision decisions, and agent result envelopes.

The key design sentence:

```text
The DSL describes what may happen; Pydantic proves the description is legal.
```

## Review Files

- [Architecture](./typed-control-fabric-architecture.md)
- [Logical Intent](./typed-control-fabric-logical-intent.md)
- [API Design](./typed-control-fabric-api.md)
- [Open Review Questions](./typed-control-fabric-review-questions.md)
- [Architecture Diagram](./typed-control-fabric-architecture.mmd)
- [Lifecycle Diagram](./typed-control-fabric-lifecycle.mmd)
- [Typed Boundary Diagram](./typed-control-fabric-typed-boundaries.mmd)

## Review Order

1. Read the intent first. If the intent is wrong, the API should not be saved.
2. Review the architecture layers and delete any layer that does not earn its
   keep.
3. Review the API and ask whether each primitive has one obvious reason to
   exist.
4. Review the diagrams for missing boundaries, accidental hidden state, or
   overloaded concepts.
5. Only then start implementation.

## Non-Goals

- Do not replace agent reasoning with state-machine code.
- Do not make the DSL a general workflow engine.
- Do not let Pydantic become the orchestration language.
- Do not hide writes, retries, or source freshness inside helper functions that
  are invisible to the state-machine review surface.
- Do not preserve a concept only because it already exists in the prototype.

## Design Acceptance Bar

Every primitive must answer all five questions:

1. What invariant does it protect?
2. Who authors it?
3. Who consumes it?
4. What persisted artifact or event proves it happened?
5. Why does it belong here instead of in Pydantic, a prompt, or ordinary Python?

If a primitive cannot answer those questions, it should be removed or demoted.

