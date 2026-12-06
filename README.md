![Aura Flow — Engineering case study](assets/banner.svg)

# Aura Flow | AI Creative Studio

**Product engineering · asynchronous workflows · AI media orchestration**

[Explore Aura Flow](https://auraflow.kr/) · [Open the AI Studio](https://studio.auraflow.kr/) · [Engineering portfolio](https://vusky102.github.io/)

## Overview

Aura Flow brings multiple AI-assisted creative workflows into a unified web studio. Rather than treating every generation task as a separate application, the product provides purpose-built interfaces for image and motion generation, character references, lookbooks, product background removal and game assets.

The engineering challenge is to present a coherent creative experience while accommodating different kinds of generation workloads, maintaining application state and making generation costs visible before execution.

## Product capabilities

| Capability | User value |
| --- | --- |
| Character references | Reuse a saved character in supported creative workflows |
| Static and motion studios | Create images and video through dedicated interfaces |
| Pro Studio and Dance Motion | Access specialized video workflows |
| Lookbook, product isolation and game assets | Support different creative production tasks |
| Price preview | Review the generation cost before committing |

## Product preview

![Public Aura Flow Studio landing page, showing character references and creative workflow modes](assets/studio-public.png)

*Actual signed-out studio landing page, captured 6 December 2026. No generation job was submitted for this case study.*

## Architecture

The following is a simplified conceptual diagram of the documented application stack, not a production topology or an API contract.

```mermaid
flowchart LR
    U[Creator] --> S[Web studio]
    S --> A[FastAPI service]
    A <--> P[(PostgreSQL)]
    A --> Q[Redis / task queue]
    Q --> W[Celery workers]
    W --> M[AI media generation services]
    W -. Generation result .-> A
    A -. Status and result .-> S
```

| Layer | Technology |
| --- | --- |
| Application interface | Web studio and separate brand portal |
| Backend | Python 3.12, FastAPI |
| Background workloads | Celery, Redis |
| Persistent data | PostgreSQL |
| Infrastructure | Docker Compose |
| Delivery | GitHub Actions and documented release/recovery workflow |

## Engineering decisions

**Separate interactive requests from background work.** Media generation is not necessarily a short request-response operation. The documented stack separates API handling from background task processing using Celery and Redis.

**Unify the product experience, not every workflow.** Dedicated studio modes let different media tasks retain their own inputs and controls while sharing an application experience.

**Make cost visible.** The studio exposes price preview as part of the generation experience. Cost visibility is important when different media tasks have different resource requirements.

**Treat deployment as an engineering concern.** The project documents container-based execution, quality gates, health/revision verification and recovery procedures. This is intended to reduce release ambiguity rather than rely on manual deployment alone.

## Reliability and evaluation

The next public-safe demonstration should illustrate task lifecycle, retries, failure handling and reproducible tests with synthetic data. This case study does not assert specific retry guarantees, availability, latency, savings or benchmark results.

## Project status and scope

The product and studio were inspected on 6 December 2026. This repository is an engineering showcase, not the Aura Flow application source. The conceptual diagram summarizes major components; it omits provider-specific routing, operational configuration, credentials, user data and proprietary code.

## Author

**Son Vu (Lucas)** — Senior Software Engineer · Claude Certified Architect – Professional

[Portfolio](https://vusky102.github.io/) · [LinkedIn](https://www.linkedin.com/in/lucasvu102/)
