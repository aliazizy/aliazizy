# Ali Azizi

**Forward Deployed AI Engineer | Python, TypeScript & C# | London**

I work with business users to turn complex workflows into useful software, from discovery and architecture through implementation, deployment and iteration. My background spans travel, wealth management, banking, transport and energy.

My current focus is reliable AI applications: agents with clear tool permissions, retrieval grounded in relevant data, measurable evaluations, and human review where decisions need accountability.

[LinkedIn](https://www.linkedin.com/in/ali-yengejeh/) · **Featured projects:** [LangGraph Quote Review](https://github.com/aliazizy/langgraph-quote-review) · [Governed Wealth Agents](https://github.com/aliazizy/governed-wealth-agents) · [Optima](https://github.com/aliazizy/optima-invoice-review) · [Nila](https://github.com/aliazizy/nila-learning-platform) · [Travel Route Intelligence](https://github.com/aliazizy/travel-route-intelligence)

[![Governed Wealth Agents — fictional family dashboard](https://raw.githubusercontent.com/aliazizy/governed-wealth-agents/main/docs/images/family-dashboard.jpg)](https://github.com/aliazizy/governed-wealth-agents)

*Featured preview: Governed Wealth Agents, using fictional demonstration data.*

## Production delivery

At **VOSAIO Travel**, I delivered production LangGraph workflows with retrieval over **1M+ historical records**. Across **5,000 held-out quotes**, more than **95% of predicted quotation totals were within ±5% of historical reference prices**.

## Selected work

### [Room Studio — Three.js hotel room](https://github.com/aliazizy/threejs-hotel-room)

An interactive cutaway hotel room built with Three.js, React and TypeScript: original procedural geometry, orbit/zoom controls, raycast object selection and adjustable lights and curtains.

- React state drives 3D materials, lights and curtain transformations, with keyboard-accessible HTML controls.
- Clearly labelled simulated temperature and power dashboard; no connected devices or production digital-twin claim.
- Seven simulation tests, production build and desktop/mobile browser verification, with screenshots and CI.

### [AIO Chat — SSE showcase](https://github.com/aliazizy/aio-chat-sse)

A React/TypeScript and FastAPI demonstration of real POST-based SSE: incremental replies, cancellation, saved partial text and visible failure states, with a local scripted provider and synthetic data. Includes an event inspector, screenshots, 24 API/parser tests and five real-HTTP transport checks.

### [LangGraph Quote Review](https://github.com/aliazizy/langgraph-quote-review)

A synthetic travel-quote workflow showing real LangGraph orchestration, SQLite checkpoints, bounded tools and human approval before saving a quote.

- Persisted review pauses and restart recovery using `interrupt` and `Command(resume=...)`.
- Server-side thread ownership, tenant-scoped rates, strict schemas and version-bound approval checks.
- Deterministic pricing, bounded retries and idempotent approval replay.
- **31/31 synthetic workflow checks passed**, with an executable results table and offline GitHub Actions checks. These measure workflow correctness, not live-model accuracy or the professional VOSAIO results above.

### [Family-office agents — governed specialist workflows](https://github.com/aliazizy/governed-wealth-agents)

A wealth-management demonstration with specialist agents, role-scoped records and human-reviewed change proposals.

- Node.js and Gemini native tool calling, with server-side permission checks.
- Portfolio, liquidity, compliance and coordinator reviews; bounded strategy tools backed by deterministic calculations.
- Persistent run history, tool traces, review queues and reproducible scenario snapshots.
- Approval rechecks permissions and current records before applying proposed changes.

### [Optima — invoice extraction and human review](https://github.com/aliazizy/optima-invoice-review)

A document-processing application that extracts an editable invoice draft and saves it only after submission.

- Python/FastAPI, Gemini structured extraction, Streamlit and a native Android client.
- Validation, decimal monetary fields, transactional SQLite storage and idempotent submissions.
- Explicit separation between extraction, user review and persistence; sample extraction mode for local demonstrations.
- Automated tests covering document formats, validation, persistence, filtering and retry conflicts.

### [Nila — governed learning workflows](https://github.com/aliazizy/nila-learning-platform)

A GCSE learning-platform prototype with separate pupil, guardian, educator and administrator workflows.

- React/TypeScript and Node/Express, with learner-scoped access and educator-owned resources.
- Flashcards, practice/exam assessments, classroom state and reviewed knowledge sources.
- Approval-only lexical retrieval, citation checks and human review of generated study materials.
- Eleven regression scripts, a disposable local demo and documented persistence limits.

### [Travel Route Intelligence](https://github.com/aliazizy/travel-route-intelligence)

An itinerary-to-map application that turns a travel brief into structured places, an ordered journey, route geometry and a reviewable timeline.

- Python/FastAPI backend with Pydantic contracts and React/TypeScript/Leaflet frontend.
- Implemented adapters for Azure OpenAI extraction, Google geocoding and OpenRouteService routing, alongside deterministic mock providers.
- Separate extraction, place resolution, deterministic sequencing and GeoJSON generation.
- Provider tests, visible warnings and a credential-free mock workflow.

### [UK Vacancy Market Explorer](https://github.com/aliazizy/uk-vacancy-market-explorer)

A standalone interactive dashboard exploring sector vacancy growth and lagged FTSE returns.

- Plain JavaScript and SVG charts with embedded aggregate data and no build step.
- Historical comparisons, scatter plots, saved audit evidence and reproducible arithmetic checks.
- Explicit treatment of publication timing, revised observations and uncertain forecast interpretation.

### [Word Games — interactive puzzles](https://github.com/aliazizy/word-games-suite)

Two React word games demonstrating frontend state modelling, deterministic scoring, saved progress and shareable challenges.

- React/TypeScript interfaces, pure game rules and a small Node.js API.
- **45 automated tests**, type checking and production build; screenshots and Node.js 22/24 CI.
- Original demonstration clues; no LLM runtime or live email calls are needed to explore the games.

### [RWM — governed wealth onboarding](https://github.com/aliazizy/rwm-onboarding-workflows)

An adviser/client onboarding pilot with reviewed document extraction, role-scoped case work and durable human-approved workflows.

- Python/FastAPI and Next.js/React/TypeScript, with PostgreSQL row-level security and guarded database commands.
- Versioned intake, evidence review, permission checks and revision-bound confirmations.
- Verified locally with **282 backend tests**, **29 frontend tests** and a production-build walkthrough using fictional accounts.
- Public source release under MIT; this is pilot engineering, not a production banking or regulatory-certification claim.

## Engineering approach

- **Use AI deliberately:** decide what benefits from a model and what should remain a deterministic rule or calculation.
- **Make state explicit:** persist workflow progress and distinguish drafts, confirmations, approvals and completed actions.
- **Design for failure:** timeouts, bounded retries, provider fallbacks where appropriate, idempotency and visible error states.
- **Evaluate behavior:** test ordinary journeys, edge cases, tool use, retrieval and failure paths; inspect traces and user feedback.
- **Keep authority in code:** validate schemas and enforce permissions at service/tool boundaries, with human approval for sensitive changes.
- **Own the whole slice:** API and data design, usable interfaces, deployment, documentation and support.

## Technical toolkit

| Area | Technologies |
| --- | --- |
| Backend and APIs | Python, FastAPI, C#/.NET, Node.js |
| Interfaces | React, TypeScript, Next.js |
| Applied AI | LangGraph, RAG, structured outputs, tool calling, evaluation and human review |
| Data and messaging | PostgreSQL, SQL Server, SQLite, Kafka, Azure Service Bus and Event Hubs |
| Cloud and delivery | Azure, AWS, selected GCP services, Terraform, Bicep, Docker and CI/CD |
| AI-assisted engineering | Claude Code and Codex, supported by code review and automated tests |

## Connect

I'm interested in hands-on forward deployed, applied AI and technical leadership work where engineering decisions make a measurable difference to users.

[Connect with me on LinkedIn](https://www.linkedin.com/in/ali-yengejeh/).

## Project scope and limitations

The figures above describe my professional VOSAIO work, not benchmark results from these portfolio projects. The public projects use their own documented implementations and sample data.

- **Room Studio:** new Three.js/WebGL portfolio study with synthetic room telemetry, not previous commercial 3D delivery or an engineering digital twin.
- **AIO Chat SSE:** local scripted-provider showcase, with demo session isolation; no live model, retrieval or production authentication claim.
- **LangGraph Quote Review:** synthetic data and a scripted policy by default; optional live model adapter is not endpoint-verified. No production authentication server or multi-worker execution claim.
- **Governed Wealth Agents:** a single-workspace demonstration with illustrative financial records; no trading or fund transfers.
- **Optima:** a local/trusted-use API without authentication; restrict access accordingly.
- **Nila:** fictional accounts and illustrative progress; no certification or measured learning-outcome claim.
- **Travel Route Intelligence:** live-provider output quality is not independently verified; persisted editing and production access controls remain future work.
- **RWM:** onboarding pilot with fictional screenshots; no connected banking/KYC service or production LangGraph runtime is claimed.
- **Word Games:** local demonstration; client-side answers are inspectable, with no authoritative leaderboard or anti-cheat guarantee.
- **Vacancy Market Explorer:** exploratory analysis with publication-timing caveats, not a validated hiring forecast.
