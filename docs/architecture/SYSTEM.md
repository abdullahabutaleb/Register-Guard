# System architecture

These diagrams describe the released v1.0.0 implementation. Each arrow denotes a call or controlled data flow, not an academic prerequisite.

## 1. Application components

```mermaid
flowchart LR
  R[React UI] -->|Catalog and plan requests| A[FastAPI]
  R -->|Advisor JSON or NDJSON| A
  A --> C[Catalog]
  A --> D[Deterministic Core]
  A --> G[LangGraph Agent]
  G --> D
  G --> K[KnowledgeAPI]
  G --> P[OpenAI Responses]
  K --> I[Private pinned index]
  D -->|Decision and reasons| A
  G -->|Validated answer or fallback| A
```

There is no general-purpose database in the released API. Conversations and LangGraph checkpoints are held in process memory. The private Knowledge index is a separate file-backed runtime input.

## 2. Agent routing

```mermaid
flowchart TD
  Q[Student turn] --> U[Understand request]
  U --> R{Resolved intent and course?}
  R -->|Ambiguous or missing| F[Clarification or safe fallback]
  R -->|Catalog question| C[Catalog operations]
  R -->|Eligibility or planning| D[Core tool]
  R -->|Supported content| K[KnowledgeAPI]
  C --> V[Validate draft against trusted facts]
  D --> V
  K --> V
  V -->|Accepted| O[Student response]
  V -->|Rejected| F
```

The graph uses allowlisted tools and an in-memory checkpointer. The model does not set eligibility.

## 3. Advisor request and response

```mermaid
sequenceDiagram
  participant U as Browser
  participant A as FastAPI
  participant S as Conversation store
  participant G as Guidance or Agent
  U->>A: Message, optional plan consent and revision
  A->>A: Access, input, readiness and admission checks
  A->>S: Resolve accepted conversation revision
  A->>G: Current turn and permitted context
  G-->>A: Core-grounded result or safe fallback
  A-->>U: Validated JSON or NDJSON response
  U->>U: Accept valid revision only
```

Unvalidated model drafts and internal evidence stay outside public stream frames. Lost responses use the last accepted revision where recovery is valid.

## 4. Core eligibility

```mermaid
flowchart TD
  P[Requested course and synthetic plan] --> V[Validate IDs, Catalog and context]
  V --> R[Load recorded prerequisites and rules]
  R --> X{Coverage and conditions known?}
  X -->|No| N[needs_review]
  X -->|Yes| C{Already completed?}
  C -->|Yes| AC[already_completed]
  C -->|No| D{All required checks pass?}
  D -->|Yes| E[eligible]
  D -->|No| I[ineligible]
```

Only `src/core` returns the academic status. Unknown rule coverage never becomes a positive eligibility result.

## 5. Knowledge retrieval

```mermaid
flowchart TD
  Q[Supported course content question] --> A[KnowledgeAPI]
  A --> P[Pinned artifact and provenance checks]
  P --> R[Retrieve candidates]
  R --> V[Evidence and source validation]
  V --> G{Approved for display?}
  G -->|Yes| O[Allowlisted projection]
  G -->|No| H[Review response without private evidence]
```

The evaluated RG08 index, protected source projection and approved source policy are runtime dependencies. Candidate artifacts do not become public responses.

## 6. Frontend planning and API

```mermaid
flowchart LR
  T[Course Tree and details] --> S[Shared selection state]
  C[Completed courses] --> S
  S --> P[Planner]
  P -->|Synthetic plan| API[FastAPI eligibility endpoint]
  API --> CORE[Deterministic Core]
  CORE -->|Status and reasons| API
  API --> RES[Results screen]
  T -->|Explicit selected course| ADV[Advisor route]
  ADV -->|Consent-gated plan and context| API
```

The browser displays Core results through browser-safe API projections. Course IDs remain seven-character strings, including leading zeros.
