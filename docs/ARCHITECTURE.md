# Architecture

OpenQMS currently consists of a framework-neutral Python domain layer.

- `openqms.models` contains immutable audit, finding, and corrective-action entities.
- State changes return new objects; existing instances are not mutated.
- Lifecycle methods enforce basic workflow prerequisites.
- Evidence is represented by references/descriptions, not uploaded file content.

Persistence, authentication, authorization, API endpoints, document control, and audit logging are intentionally outside the current prototype.
