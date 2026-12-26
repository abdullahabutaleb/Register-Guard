# RegisterGuard

**A bilingual academic planning workspace with a deterministic eligibility engine and a guarded AI Advisor.**

[Official team repository](https://github.com/loplop05/Register-Guard) · [v1.0.0 release](https://github.com/loplop05/Register-Guard/releases/tag/v1.0.0) · [Release CI](https://github.com/loplop05/Register-Guard/actions/runs/51992497020)

> This is Abdullah Abutaleb's personal edition of a five-person university project. The official team repository remains the source of record. This edition contains application source from release commit `9d178b5479549d9cc494d23180a41a8a61eccc51` and omits academic material whose redistribution has not been established. It grants no new software license.

## The problem

A course name alone does not tell a student which prerequisites have been recorded, whether an academic condition is unresolved, or how a change to a proposed plan affects the result. RegisterGuard brings the reviewed pilot catalog, course relationships, plan selections and explanations into one workspace. It is **planning advice**, not university registration, seat availability or an official academic decision.

The pilot concerns the AI specialization at Al-Zaytoonah University of Jordan. Use synthetic student histories when trying the application.

## What the application does

- Browse a 61-course pilot catalog and its recorded prerequisite relationships through the Course Tree, search and course details.
- Mark completed and desired courses, build a proposed plan and inspect per-course results.
- Compare courses and ask contextual questions in Arabic or English.
- Try hypothetical plan changes without silently changing the accepted student plan.
- Route supported Advisor requests through LangGraph, Catalog, Knowledge and deterministic Core tools. Core alone determines eligibility.
- Validate response content before presentation. Plan sharing requires consent. Conversation revisions, cancellation and isolation protect accepted state.
- Show source references only where their release and display policy permits them.

The personal source snapshot does not include the catalog files or private Knowledge runtime. [Setup and limitations](docs/setup/LOCAL_SETUP.md) explain the authorized external inputs needed for the full application.

## Product views

These are genuine UI captures stored in the official v1.0.0 source tree. They use the project's demonstration state. The Advisor captures show its interface, not a live model answer.

| Workspace | Course Tree |
| --- | --- |
| ![RegisterGuard overview](docs/assets/screenshots/overview-en.png) | ![Course Tree with recorded relationships](docs/assets/screenshots/course-tree-en.png) |
| Planner | Advisor |
| ![Proposed course planner](docs/assets/screenshots/planner-en.png) | ![Advisor interface](docs/assets/screenshots/advisor-en.png) |

[Landing](docs/assets/screenshots/landing-en.png) · [Completed courses](docs/assets/screenshots/completed-en.png) · [Arabic Advisor](docs/assets/screenshots/advisor-ar.png) · [Arabic mobile overview](docs/assets/screenshots/mobile-ar.png)

## How it works

```mermaid
flowchart LR
    UI[React workspace] --> API[FastAPI]
    API --> CAT[Reviewed Catalog]
    API --> CORE[Deterministic Core]
    API --> AGENT[LangGraph Advisor]
    AGENT --> CORE
    AGENT --> K[KnowledgeAPI]
    AGENT --> L[OpenAI Responses]
    K --> E[Authorized evidence runtime]
    CORE --> API
    AGENT --> API
```

Core returns `eligible`, `ineligible`, `already_completed` or `needs_review` according to its reviewed rules. Unknown or incomplete information cannot establish eligibility. The model helps understand and explain a request. It cannot override Core.

Read the [architecture and six workflow diagrams](docs/architecture/SYSTEM.md) for routing, response validation, retrieval and frontend integration.

## Technology

| Layer | Released implementation |
| --- | --- |
| UI | React 19, TypeScript, Vite 7, React Router 7, React Flow, Dagre |
| API | Python 3.11, FastAPI, Pydantic, Uvicorn |
| Advisor | LangGraph, OpenAI Responses API through LangChain |
| Academic rules | Deterministic Python Core and file-backed pilot Catalog |
| Knowledge | RG08 KnowledgeAPI, pinned private index and guarded evidence projection |
| Tests | pytest, Vitest, browser regression scripts |
| Packaging | Node 22 build and Python container image |

The released provider configuration names `gpt-6-luna`. Availability of that model and private runtime inputs depends on the authorized environment. The code contains historical evaluation utilities, but DeepSeek and Ollama are not production fallbacks.

## Run locally

See [local setup](docs/setup/LOCAL_SETUP.md). A normal source checkout can install dependencies and build the UI. Catalog-dependent requests require the approved external plan files. Grounded Advisor responses additionally require authorized private runtime artifacts and backend-only provider configuration. Do not add those materials to Git.

The static GitHub Pages course demo in the [official repository](https://github.com/loplop05/Register-Guard) is separate from the full backend application. This personal repository does not deploy a site.

## Verification

The **official team release**, at [CI run 51992497020](https://github.com/loplop05/Register-Guard/actions/runs/51992497020), reported **1,008 Python tests, 355 subtests and 118 frontend tests** on Linux. Its regression and container import jobs passed, along with lint, typecheck, production build, dependency checks and Python/npm security audits. These are team release results, not a new full-suite claim for this publication.

Synthetic or mocked tests, focused live diagnostics and independent academic source review have different evidentiary weight. The reported 92.5/100 Advisor diagnostic is a focused sample. It is not comprehensive academic certification.

## People and provenance

RegisterGuard was built by **Ammar Al-Haroun, Khaled Alzeer, Abdullah Abutaleb, Mohammad and Rakan**. Ammar led Core, shared architecture and integration. Khaled led academic data, Knowledge and several experience features. Abdullah worked on Agent, assigned curriculum screens, QA automation and evaluation. Mohammad's planned Planner and Results ownership later transferred to Ammar. Rakan held original QA responsibilities. Individual work, collaboration and review evidence are linked in [contributions](docs/contributions/TEAM.md).

The [official team repository](https://github.com/loplop05/Register-Guard) owns the original development history and v1.0.0 release. This repository is an attributed personal presentation of permitted source.

## Boundaries

Academic content publication remains `review_pending`. This edition excludes raw syllabi, PDF sources, Knowledge indexes, private evidence, protected evaluations and historical Git objects. Without separately authorized catalog files, the full catalog, Core and Advisor routes cannot run. Without approved Knowledge and provider inputs, grounded generation cannot run. These omissions are documented in the [publication manifest](docs/PUBLICATION_MANIFEST.md).

No software license has been granted by this repository. Bundled font notices remain with their font files.
