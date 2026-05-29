# Typed Control Fabric Logical Intent

## First Principle

The control fabric is an accountability system for agentic memory work.

It does not decide what is meaningful. It decides what work is allowed, what
must be produced, what counts as proof, and how the system resumes.

## The One Sentence Model

```text
When durable facts change, configure bounded work, require evidence, and record
the state transition.
```

## Invariants

### 1. No Hidden Completion

An agent saying "done" is not enough.

Completion requires evidence. Evidence points to artifacts. Artifacts have
schemas, policies, and validators.

### 2. No Silent No-Ops

If the system does not launch work, the outcome must be typed:

- `skip`
- `forget`
- `defer`
- `no_change`
- `needs_approval`
- `needs_wider_context`
- `failure`

### 3. No Unowned Writes

Every mutating job must name what it owns.

Ownership can be a page, section, talk folder, concept page, generated surface,
or runtime artifact. The route plan must make that ownership visible before a
job starts.

### 4. No Stale Source Pretending To Be Fresh

Source freshness is a gate, not an assumption.

If imports are stale or source windows are incomplete, the fabric must record a
blocked/deferred state instead of producing confident synthesis.

### 5. No Hidden Parallelism

Parallel work must be declared as parallel work, with concurrency budget,
failure policy, and expected evidence.

### 6. No Global State Blob

State belongs to scopes:

- corpus
- page
- talk folder
- agent role
- cycle
- replay window
- reader surface

Scopes make restart and reconciliation possible.

### 7. No Meaning In Guards

Guards may check known facts. They should not contain curator judgment,
librarian judgment, biography judgment, or prompt-shaped reasoning.

Agents reason. Guards gate.

## Primitive Justification

| Primitive | Reason It Exists | Removal Test |
| --- | --- | --- |
| `Machine` | names a durable orchestration contract | remove if it does not version or compile |
| `Scope` | persists independent local state | remove if a global state would be clearer |
| `Clock` | names tick sources | remove if events alone explain activation |
| `Artifact` | declares durable things the system trusts | remove if no evidence can point to it |
| `Evidence` | names proof required to advance | remove if it cannot become a validator |
| `Signal` | turns facts into transition edges | remove if it is just prose |
| `Transition` | binds source state, event, target, and actions | remove if ordinary function order is enough |
| `Step` | names deterministic local work | remove if the step hides many unrelated writes |
| `Spawn` | launches bounded agent work | remove if an ordinary step owns it better |
| `Expect` | requires proof before advancement | remove if no consumer checks it |
| `Emit` | records durable facts for the next tick | remove if no reader consumes the event |
| `Parallel` | declares concurrent independent work | remove if work must be ordered |
| `Retry` | makes failure policy inspectable | remove if retry lives only in queue policy |
| `Timeout` | makes stuck work bounded | remove if supervision owns all timeout policy |

## What Belongs In Pydantic

Pydantic should enforce legal shape and legal references:

- machine ids
- scope names
- state names
- event kinds
- action kinds
- action payloads
- artifact schema names
- evidence references
- spawn job ids
- queue payloads
- supervision decisions
- transition execution records
- route rows
- result envelopes

Pydantic should not decide whether a concept is important, whether a biography
is good, or whether a curator's judgment is correct.

## What Belongs In Agents

Agents own judgment:

- synthesize history
- compare claims
- choose good prose
- propose wiki edits
- decide whether context is sufficient
- explain uncertainty
- produce artifacts under a contract

Agents do not own global truth. The fabric only trusts their artifacts after
validation.

## What Belongs In Ordinary Python

Ordinary Python owns deterministic mechanics:

- scanning files
- rendering wiki pages
- reading/writing JSON
- applying patches to sandboxed source
- hashing payloads
- selecting queued work
- enforcing locks

Those mechanics can be called by state-machine steps, but they should not
smuggle in invisible orchestration policy.

