# System architecture

Clients request catalog and playback-related data through FastAPI routes. Service and repository layers mediate access to the SQLite catalog, populated through indexing. The native-client edge identifies source-level integration work; it does not represent a completed device test.

```mermaid
flowchart LR
  WEB["Web client"] --> API["FastAPI routes"]
  NATIVE["Native client sources — acceptance pending"] -.-> API
  API --> SVC["Services and repositories"]
  SVC --> DB["SQLite catalog"]
  SCAN["Media indexing"] --> DB
```

Solid arrows show conceptual application relationships. Dashed arrows identify optional or not independently accepted integrations. Arrows are not network-security guarantees.

## Boundaries

The default private remote repository and local integration candidate are distinct states. Native clients, codec behavior and real-device playback remain unverified in this review. Earlier test counts do not establish a streaming-service integration or rights to third-party media.

Original history and runtime data remain private. Historical media-rights and native-platform review items are not resolved by publishing documentation.

The full application source and configuration remain private. This documentation contains no endpoints, credentials or deployment bindings.
