# Envision — local-first requirements envisioning with DDD context mapping

**Working title.** A browser-only (PWA) workspace for running a **one-off, time-boxed requirements envisioning** with **Domain-Driven Design context mapping**, assisted by **Hugging Face LLMs**, where the durable artifact is a **Markdown file**.

This repository currently contains the **requirements baseline**: use cases, user stories, the product's own DDD context map, and the Markdown interchange specification.

## 1. The idea

A team gets together once, for a two-hour workshop, to answer four questions:

1. Why are we building this, and for whom? (vision, goals, constraints, stakeholders)
2. What capabilities are in scope — and **on or off**? (feature tree, requirements, NFRs)
3. What language do we share, and where are the boundaries? (ubiquitous language, bounded contexts)
4. How do those boundaries relate? (context map with DDD patterns such as ACL, OHS, customer-supplier)

The app guides that conversation, uses an LLM to suggest and critique (never to decide), stores everything **only in the browser**, and exports a single Markdown file that can be re-imported, reviewed, and versioned in Git.

## 2. Interpretation of "on/off"

The brief says the app should create **"on off" requirements envisioning**. This package treats that as two reinforcing ideas and satisfies both:

- **One-off envisioning** — a lightweight, time-boxed workshop, not exhaustive upfront specification. The session has an agenda and an explicit end state ("good enough to decide and export").
- **On/off scope switches** — every requirement/NFR has a visible `on` / `off` switch with a reason (deferred, out of scope, not now, rejected). Scope is a first-class, reversible decision, not a deleted row. Off items never disappear: they are exported as decisions.
- The PWA also works **online and offline**; that is covered separately.

If "on off" meant only one of these, the other remains a low-cost, coherent feature.

## 3. Goals and non-goals

**Goals**

- Run a complete envisioning in one sitting, including DDD context mapping, without a backend or account.
- Make scope decisions explicit, reversible, and exportable.
- Use Hugging Face models for ideation, extraction, critique, and drafting — with human review and provenance on every suggestion.
- Produce a human-readable, diff-friendly Markdown file that round-trips losslessly.
- Be installable, offline-capable, accessible, and safe with user data.

**Non-goals**

- Replacing Jira, Confluence, or an ALM suite.
- Full tactical DDD design (aggregates beyond a sketch, repositories, code generation).
- Real-time multi-user editing or server-side sync (collaboration happens by sharing the Markdown file).
- Exhaustive requirements management, traceability to code, or test management.
- Hosting user data, telemetry, or accounts.

## 4. Personas

| Persona | Description | Main needs |
|---|---|---|
| **Facilitator** (PO, BA, tech lead) | Runs the one-off workshop | Agenda, fast capture, scope toggles, readiness check, export |
| **Domain expert / stakeholder** | Supplies business knowledge | Low-friction capture, clear language, sees decisions respected |
| **Architect / developer** | Consumes and challenges boundaries | Bounded contexts, context map patterns, exported stories |
| **Returning owner** | Resumes, imports, or iterates later | Local library, import/merge, round-trip fidelity |
| **AI assistant** (system actor) | Suggests, extracts, critiques, drafts | Explicit invocation, minimal context, structured output, review |
| **Browser** (system actor) | Stores, caches, installs, shares | IndexedDB, service worker, file APIs |

## 5. Product principles

1. **Local-first, no backend.** Static hosting only. Sessions live in IndexedDB; the token never leaves the browser except in calls to Hugging Face.
2. **AI advises, humans decide.** Nothing is auto-applied. Every AI result is a suggestion with provenance, reviewed in one inbox, and undoable.
3. **One-off, not exhaustive.** Depth is optional; the tool must be useful at 60 minutes and unfinished at 120.
4. **Markdown is the contract.** The file is the durable, portable, reviewable source of truth; the app is an editor for it.
5. **Scope is explicit.** Turning something off is a recorded decision, not a deletion.
6. **Boundaries before backlog.** Language and context boundaries are modeled early so requirements attach to real seams.
7. **Workshop-grade UI.** Keyboard-first, projector-friendly, readable at a distance, accessible.

## 6. Key constraints and decisions

| # | Decision | Consequence |
|---|---|---|
| D1 | No backend; deploy as static assets | GitHub Pages/Netlify/Cloudflare Pages; no auth, sync, or server secrets |
| D2 | Storage in IndexedDB (UI prefs in localStorage) | Temporary by nature; retention warnings and export reminders are mandatory |
| D3 | AI via Hugging Face from the browser | Token is user-supplied and visible to the origin; fine-grained read token, session-only option, no logging |
| D4 | Two AI modes: HF Inference Providers (API) and in-browser `transformers.js` | API gives larger models; in-browser gives offline/privacy and avoids CORS/provider risk |
| D5 | Markdown schema v1 with YAML front matter and tables | Deterministic, diff-friendly, round-trippable; unknown sections preserved |
| D6 | No telemetry by default | Diagnostics are local and user-exportable |
| D7 | Supported: latest 2 versions of Chromium, Firefox, Safari (desktop + mobile) | Install prompt on Chromium; iOS uses Add to Home Screen |
| D8 | Context mapping uses the classic Evans/Vernon pattern set | Partnership, Shared Kernel, Customer-Supplier, Conformist, ACL, OHS, Published Language, Separate Ways, Big Ball of Mud |

**Known risk:** some Hugging Face inference providers may not send permissive CORS headers. The in-browser `transformers.js` mode is the guaranteed no-backend path; API mode must be validated per provider and fail with a clear message.

## 7. Scope by release slice

| Slice | Outcome | Use cases |
|---|---|---|
| **S1 — Shell & contract** | Installable PWA, create session, autosave, canonical Markdown export/import | US-101…104, 301…304, 1001…1005, 1101…1106 |
| **S2 — Envision & scope** | Vision, goals, stakeholders, feature tree, requirements, **on/off switches**, NFRs | UC-04, UC-05 |
| **S3 — Model** | Glossary, bounded context canvases, context map with patterns and diagram | UC-06, UC-07, UC-08 |
| **S4 — AI assist** | HF connection, previews/redaction, suggestions, critique, story/summary drafts, review inbox | UC-02, AI stories in UC-04/05/06/07/08/09 |
| **S5 — Review & polish** | Dashboard, decisions, readiness, accessibility/projector hardening | UC-09, cross-cutting |

"Must" stories are MVP scope; slices show a sensible build order rather than a strict dependency chain.

## 8. Documentation map

| Document | Contents |
|---|---|
| [`docs/01-use-cases.md`](docs/01-use-cases.md) | 11 use cases with actors, flows, extensions, postconditions |
| [`docs/02-user-stories.md`](docs/02-user-stories.md) | 67 user stories grouped by use case, with acceptance criteria |
| [`docs/03-context-map.md`](docs/03-context-map.md) | The product's own bounded contexts, context map, patterns, ubiquitous language |
| [`docs/04-markdown-interchange.md`](docs/04-markdown-interchange.md) | Markdown schema v1, validation, merge, round-trip guarantees |
| [`examples/sample-envisioning.md`](examples/sample-envisioning.md) | A complete exported session (fictional product) |

**Traceability**

| Use case | Stories | Product contexts |
|---|---|---|
| UC-01 Install & onboard | US-101…104 | BC-11 PWA Shell |
| UC-02 Configure AI | US-201…205 | BC-07 AI Assistance |
| UC-03 Sessions | US-301…304 | BC-01 Facilitation, BC-09 Persistence |
| UC-04 Vision & goals | US-401…406 | BC-02 Canvas, BC-07 |
| UC-05 Requirements & on/off | US-501…510 | BC-03 Requirements & Scope, BC-07 |
| UC-06 Ubiquitous language | US-601…604 | BC-04 Language |
| UC-07 Bounded contexts | US-701…705 | BC-05 Context Catalog |
| UC-08 Context map | US-801…806 | BC-06 Context Map |
| UC-09 Review & artifacts | US-901…906 | BC-08 Review & Artifacts, BC-07 |
| UC-10 Persistence | US-1001…1007 | BC-09 Persistence |
| UC-11 Markdown | US-1101…1106 | BC-10 Interchange |
| Cross-cutting | US-X01…X04 | BC-11, BC-09, BC-10 |

## 9. Suggested technical shape (non-binding)

- **UI:** React or Svelte + Vite, TypeScript, static adapter; Workbox service worker; `idb`; `zod` for schema validation.
- **Editor surfaces:** CodeMirror 6 for statement/notes; React Flow/Svelte Flow for the interactive context map, always paired with a table editor.
- **AI:** `@huggingface/inference` (OpenAI-compatible router) for API mode; `@huggingface/transformers` for in-browser mode; JSON-schema-validated structured output; streaming where supported.
- **Markdown:** `remark`/`unified` with a strict custom schema, YAML front matter, canonical serializer; property-based round-trip tests.
- **Quality:** Vitest + Playwright; axe-core; offline and import/export e2e suites; Lighthouse installability check.

## 10. Definition of done (all stories)

A story is done when it works offline where applicable, has automated tests for its acceptance criteria, passes accessibility checks for its surface, stores no secrets in exports or logs, and is reflected in the Markdown schema or documented as UI-only state.

## 11. Open questions

1. Should API mode be MVP, or is in-browser AI sufficient to ship AI without CORS/token risk?
2. Default retention for "temporary" sessions: 30 days? Prompt-on-close? Never auto-delete (recommended)?
3. Should off-scope items be included in the Markdown export by default? (Current decision: yes, in the requirements table with `Scope=off` and a reason.)
4. Do we need a minimal WebRTC/CRDT co-editing mode later, or is file-based collaboration enough?
5. Is a generated-story section part of the canonical schema, or an optional appendix? (Current decision: optional canonical section.)

## 12. Glossary

| Term | Meaning |
|---|---|
| **Envisioning session** | One local, time-boxed workshop document with all sections |
| **One-off** | Lightweight, non-exhaustive envisioning done once (or repeated deliberately) |
| **On/off** | Scope switch per requirement/NFR; off items stay recorded with a reason |
| **Requirement** | A testable statement of need, with a stable ID, scope, priority, and links |
| **Bounded context** | An explicit boundary within which a model and language are consistent |
| **Context map** | The set of relationships between bounded contexts, each labeled with a DDD pattern |
| **Suggestion** | AI output awaiting human accept/edit/reject, carrying model and prompt provenance |
| **Canonical export** | Deterministically ordered Markdown representing the whole session |
| **Readiness check** | Non-blocking review of gaps before export |
| **Snapshot** | Local saved copy used for crash recovery, migration, and merge safety |
