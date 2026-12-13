# The product's own context map (DDD)

This document applies the same strategic design the app supports: **bounded contexts, ubiquitous language, and a context map with explicit patterns**. It is both an architecture aid and a self-check — the app should be able to express its own map.

## 1. Why model the app this way

The app has three very different kinds of change:

- **Domain modeling** (vision, requirements, language, boundaries) — evolves with workshop insight.
- **AI assistance** — evolves with providers, models, prompts, and safety rules.
- **Platform** (storage, PWA, Markdown) — evolves with browser APIs and file format versions.

Separating these limits blast radius: a provider change must not touch the requirements model; a Markdown schema change must not rewrite AI prompts; a UI update must not corrupt local data. The AI boundary is especially important: prompts and model quirks stay outside the domain model, and domain data crosses into AI only through curated, redactable snapshots.

## 2. Bounded contexts

| ID | Context | Owns | Explicitly not responsible for |
|---|---|---|---|
| **BC-01** | Workshop Facilitation | Session lifecycle, metadata, agenda/phases, participant list, progress, presentation mode | Domain content, storage, export |
| **BC-02** | Envisioning Canvas | Vision, goals/non-goals, constraints, assumptions, stakeholders, questions, risks | Requirements, contexts, decisions |
| **BC-03** | Requirements & Scope | Feature tree, requirements, NFRs, **on/off scope**, reasons, priorities, MVP, trace links | Term definitions, boundary decisions |
| **BC-04** | Ubiquitous Language | Terms, definitions, aliases, examples, context-specific variants, conflicts | The boundaries themselves |
| **BC-05** | Bounded Context Catalog | Context canvases, purpose, responsibilities, ownership, sketches (concepts/events/rules), membership | Relationship patterns, integrations |
| **BC-06** | Context Map | Relationships, DDD patterns, direction, pattern details, validation/smells | Context identity/ownership |
| **BC-07** | AI Assistance | Provider adapters, model mapping, prompt templates, preview/redaction, suggestion inbox, provenance, AI log | Any domain truth; it only proposes |
| **BC-08** | Review & Artifacts | Coverage dashboard, readiness, decisions, generated stories, executive summary | Canonical serialization |
| **BC-09** | Local Persistence | IndexedDB repositories, autosave, snapshots, tab lock, migrations, retention, wipe | Business meaning |
| **BC-10** | Markdown Interchange | Canonical serializer/parser, schema validation, merge/conflicts, unknown-section preservation | Storage, editing UI |
| **BC-11** | PWA Shell | Routing, install/update, service worker, theming, accessibility primitives, error boundary | Any domain or interchange rule |

### Ownership sketch

For a small team these are **modules**, not separate services. Ownership is conceptual: one person can own several contexts, but a change must enter through the context's published contract.

| Context | Suggested owner |
|---|---|
| BC-01, BC-02 | Product/facilitation lead |
| BC-03, BC-04, BC-05, BC-06 | Domain modeling lead |
| BC-07 | AI/integration engineer |
| BC-08, BC-10 | Requirements/quality engineer |
| BC-09, BC-11 | Frontend/platform engineer |

## 3. Context map

```mermaid
flowchart LR
  subgraph Modeling[Domain modeling]
    Canvas[BC-02 Envisioning Canvas]
    Req[BC-03 Requirements and Scope]
    UL[BC-04 Ubiquitous Language]
    BCat[BC-05 Bounded Context Catalog]
    CMap[BC-06 Context Map]
  end
  subgraph Workshop[Workshop support]
    Facil[BC-01 Facilitation]
    AI[BC-07 AI Assistance]
    Review[BC-08 Review and Artifacts]
  end
  subgraph Platform[Platform and interchange]
    Shell[BC-11 PWA Shell]
    Persist[BC-09 Local Persistence]
    MD[BC-10 Markdown Interchange]
  end

  Canvas -->|customer-supplier: vision, goals| Req
  Req <-->|partnership: terms and requirements| UL
  UL <-->|partnership: terms per boundary| BCat
  BCat -->|customer-supplier: context identities| CMap
  Req -->|published IDs| BCat
  Modeling -->|OHS: progress read model| Facil
  Modeling -->|OHS: review read models| Review
  CMap -->|customer-supplier| Review
  Review -->|customer-supplier| MD
  AI -.->|"OHS + published language: suggestions"| Modeling
  Modeling -.->|"ACL: curated snapshots"| AI
  Persist -->|OHS: repository ports| Modeling
  Persist -->|OHS: repository ports| Workshop
  MD -->|"ACL: untrusted import"| Persist
  Shell -.->|hosts| Modeling
  Shell -.->|hosts| Workshop
```

**Reading the map.** Solid arrows are model/data dependencies; dashed arrows are translation boundaries. `Modeling` and `Workshop` are diagram groupings, not contexts. The five modeling contexts never import AI or Markdown types directly.

## 4. Relationship rationale

| Relationship | Pattern | Rationale |
|---|---|---|
| Canvas → Requirements | **Customer-supplier** | Requirements realize the vision/goals; the canvas supplies stable goal IDs and statements. Requirements may add feedback, but the canvas model is upstream. |
| Requirements ↔ Ubiquitous Language | **Partnership** | Requirements reveal terms; terms sharpen requirements. Both teams evolve together and share review. |
| Language ↔ Context Catalog | **Partnership** | Terms are scoped per boundary; defining a boundary changes language and vice versa. |
| Context Catalog → Context Map | **Customer-supplier** | The map references context identities/owners; it never invents a context. |
| Requirements → Context Catalog | **Customer-supplier (published IDs)** | The catalog consumes stable requirement IDs for membership; it does not own requirement content. |
| Modeling → Facilitation | **Open Host Service (read model)** | Facilitation needs progress/status only, via a small published read model; it does not read domain internals. |
| Modeling → Review | **Open Host Service (read models)** | Review computes coverage and artifacts from published summaries, keeping aggregates encapsulated. |
| AI → Modeling | **Open Host Service + Published Language** | AI publishes a versioned suggestion schema. Modeling contexts consume it as proposals. |
| Modeling → AI | **Anticorruption Layer** | Domain snapshots are translated into minimal, redactable prompt payloads; provider quirks never leak into the model. |
| Persistence → all | **Open Host Service (repository ports)** | Persistence exposes typed repository contracts; domain code does not know IndexedDB. |
| Markdown → Persistence | **Anticorruption Layer** | Imported files are untrusted; parsing/validation translates them into safe domain commands. |
| Review → Markdown | **Customer-supplier** | Review decides what belongs in an artifact; Interchange owns canonical rendering. |
| Shell → all | **Separate Ways (infrastructure)** | Hosting, routing, and install concerns are orthogonal; only a thin shell contract is shared. |

## 5. Patterns the app lets users model

The product must support the same pattern set it uses. This table ties each pattern to its UI support and stories.

| Pattern | UI support | Stories |
|---|---|---|
| **Partnership** | Symmetric edge; cadence and joint-decision notes | US-801, US-802 |
| **Shared Kernel** | Symmetric edge; shared items and governance fields | US-801, US-802 |
| **Customer-Supplier** | Directed edge; expectations/communication fields | US-801, US-802 |
| **Conformist** | Directed edge; note on whose model is adopted | US-801 |
| **Anticorruption Layer** | Directed edge; protected model and translation duties | US-801, US-802 |
| **Open Host Service** | Directed edge; contract and consumers | US-801, US-802 |
| **Published Language** | Directed edge; format/schema location | US-801, US-802 |
| **Separate Ways** | Symmetric edge; reason for no integration | US-801, US-802 |
| **Big Ball of Mud** | Symmetric edge; known issues and containment plan | US-801, US-802 |

Validation adds: missing direction, self-loops, duplicate pairs, pattern/direction conflicts, cycles, orphaned contexts (US-805). The legend explains each pattern in-product (US-806).

## 6. Ubiquitous language (product)

| Term | Definition | Context |
|---|---|---|
| **Envisioning session** | The whole local workshop document: metadata, canvas, requirements, model, decisions | BC-01 |
| **One-off** | A deliberately lightweight, time-boxed envisioning rather than exhaustive specification | BC-01 |
| **Scope switch (on/off)** | The explicit state of a requirement/NFR: in scope (`on`) or not (`off`), with a reason | BC-03 |
| **Off reason** | `deferred`, `out-of-scope`, `not-now`, or `rejected`; always preserved in export | BC-03 |
| **Requirement** | A testable statement of need with a stable `REQ-###` ID, scope, priority, and links | BC-03 |
| **NFR** | A measurable quality requirement with metric and verification, ID `NFR-###` | BC-03 |
| **Term** | A word/phrase with a definition, optionally per bounded context, ID `UL-###` | BC-04 |
| **Bounded context** | An explicit boundary with a consistent model and language, ID `BC-###` | BC-05 |
| **Relationship** | A directed or symmetric link between contexts with a DDD pattern, ID `CM-###` | BC-06 |
| **Suggestion** | AI output in `proposed` state, carrying model/prompt provenance, never auto-applied | BC-07 |
| **Provenance** | Model, prompt version, time, and source of an AI-derived item | BC-07 |
| **Snapshot** | A local saved copy used for recovery, migration, and pre-merge safety | BC-09 |
| **Canonical export** | Deterministic Markdown with fixed section order and ID ordering | BC-10 |
| **Readiness check** | Non-blocking review of gaps and inconsistencies before export | BC-08 |

**Deliberate distinctions**

- **Off ≠ deleted.** Deletion removes data; off records a decision.
- **Suggestion ≠ content.** Until accepted, AI output is not part of the model.
- **Canonical export ≠ preview.** Only the canonical form is guaranteed round-trippable.
- **Context ≠ module.** In this app, contexts are user-modeled domain boundaries; the product's own BCs are an architecture lens.

## 7. Boundary rules (enforced in code review)

1. No domain context imports the AI SDK, prompt text, or provider types.
2. No domain context serializes itself; Markdown Interchange owns canonical form.
3. Imported Markdown enters only through validation and domain commands (ACL).
4. Persistence is behind repository ports; no IndexedDB calls in components.
5. Facilitation and Review read only published summaries, not internal stores.
6. Every AI request is built from a curated snapshot and produces structured, schema-validated suggestions.
7. Cross-context references use stable IDs (`REQ`, `UL`, `BC`, `CM`), never object references or display names.

## 8. Open modeling questions

- Should decisions live in Review & Artifacts or in a dedicated Decision Log context? Current choice keeps them with review because they are consumed by readiness and export.
- Should generated user stories be a separate context from Review? If story generation grows (templates, estimation), split it.
- Is the glossary truly separate from the context catalog? For now yes: terms have meaning independent of boundaries, and context-specific definitions depend on both.
- Should persistence publish domain events to decouple autosave? Likely unnecessary for a single-user PWA; repositories plus explicit save commands suffice.
