# ZeePay architecture diagrams

These diagrams summarize the Event Sourcing and CQRS flow described in [ARCHITECTURE.md](../ARCHITECTURE.md). They document the repository's intended synchronous projection flow; they do not imply independent projection workers or a production deployment.

## Command and query paths

```mermaid
flowchart LR
  CLIENT["API client"] --> CMD["Command handler"]
  CLIENT --> QUERY["Query handler"]
  CMD --> VALIDATE["Zod validation"]
  VALIDATE --> AGG["Load and validate aggregate"]
  AGG --> EVENT["Append versioned event"]
  EVENT --> STORE[("MongoDB event store")]
  EVENT --> PROJ["Update read projections"]
  PROJ --> READ[("Balance / transaction read models")]
  QUERY --> READ
  READ --> RESPONSE["Query response"]
```

## Event replay

```mermaid
flowchart TD
  STORE[("Append-only event history")] --> ORDER["Read events in aggregate version order"]
  ORDER --> INIT["Create aggregate"]
  INIT --> APPLY["Apply each event"]
  APPLY --> STATE["Reconstructed aggregate state"]
```

## Consistency boundary

The command path validates a command, loads aggregate state from its event history, appends a new event with optimistic version control, and updates the relevant read projection within the transaction described by the implementation. Queries read from the projection rather than rebuilding the aggregate for every request.

## Concurrency and idempotency

- Aggregate versions are used to detect conflicting writes.
- Idempotency keys are intended to prevent duplicate command execution.
- Event replay reconstructs aggregate state from persisted history.

For exact collection fields, indexes, command names, and transaction behavior, use the source code and the detailed [architecture document](../ARCHITECTURE.md) as the source of truth.
