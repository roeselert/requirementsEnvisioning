# User stories

67 stories grouped by use case, with acceptance criteria. Stories are written from the user's perspective; system behavior lives in the acceptance criteria.

**Priority (MoSCoW):** `Must` = MVP · `Should` = important, can slip one slice · `Could` = valuable, not committed · `Won't` = explicitly excluded.
**Size:** `S` ≈ ≤1 day · `M` ≈ 2–3 days · `L` ≈ 4–5 days (for one experienced developer; refine in the team).
**App context:** the product's own bounded context that primarily owns the behavior (see [`03-context-map.md`](03-context-map.md)).

---

## UC-01 — Install and onboard

**Goal:** run the app as an installed, offline-capable, privacy-transparent workspace.

### US-101 — Install the app as a PWA
> **As a** facilitator, **I want** to install the app to my device **so that** it opens like a native tool and works without a browser tab.

**Priority:** Must · **Size:** S · **App context:** BC-11 PWA Shell

**Acceptance criteria**
- **Given** a supported browser and a successful first load, **when** install criteria are met, **then** the app offers a custom install prompt and an Install action in the menu.
- **Given** the installed app, **when** launched, **then** it opens standalone at the last route and core flows work offline.
- **Given** iOS Safari, **when** I open Help, **then** I see Add to Home Screen instructions.
- **Given** the manifest, **then** it defines name, short name, 192/512 + maskable icons, theme/background color, standalone display, scope, and start URL, and passes a Lighthouse installability audit.

### US-102 — Work offline after the first visit
> **As a** facilitator, **I want** the app to work without a network **so that** a workshop is never blocked by venue Wi-Fi.

**Priority:** Must · **Size:** M · **App context:** BC-11 PWA Shell / BC-09 Persistence

**Acceptance criteria**
- **Given** one successful online visit, **when** I reload offline, **then** the shell and previously loaded routes render from cache.
- **Given** offline, **when** I edit a session, **then** changes save locally and a persistent "Offline — saved locally" indicator is shown.
- **Given** offline, **when** I try an AI action that needs the network, **then** it is blocked with an explanation and no data is lost.
- **Given** a cached in-browser AI model, **when** offline, **then** features using that model remain available (best effort).

### US-103 — Understand the data flow on first run
> **As a** first-time user, **I want** a plain-language explanation of where my data goes **so that** I can trust the tool with sensitive workshop notes.

**Priority:** Must · **Size:** S · **App context:** BC-11 PWA Shell / BC-07 AI

**Acceptance criteria**
- **Given** first run, **when** onboarding completes, **then** it states: no account/server; data stays in this browser; AI calls happen only on explicit action and go directly to the configured Hugging Face endpoint; the Markdown export is the durable copy.
- **Given** each statement, **then** a link opens the relevant setting (storage, AI preview, export).
- **Given** I dismiss onboarding, **then** it never blocks usage and can be reopened from Help.

### US-104 — Receive app updates without losing data
> **As a** returning owner, **I want** updates to install safely **so that** new versions never risk my sessions.

**Priority:** Should · **Size:** S · **App context:** BC-11 PWA Shell / BC-09 Persistence

**Acceptance criteria**
- **Given** a waiting service worker, **when** I open or idle in the app, **then** a non-blocking "Update available" prompt shows version notes.
- **Given** I accept, **then** the app reloads, IndexedDB remains intact, and any migration takes a snapshot first.
- **Given** I decline, **then** the current version keeps working until the next launch.
- **Given** About, **then** app version and stored schema version are visible.

---

## UC-02 — Configure AI assistance

**Goal:** connect Hugging Face and control exactly what leaves the device.

### US-201 — Connect a Hugging Face token
> **As a** facilitator, **I want** to connect my Hugging Face account **so that** I can use larger models for envisioning support.

**Priority:** Must · **Size:** M · **App context:** BC-07 AI Assistance

**Acceptance criteria**
- **Given** Data & AI settings, **when** I paste a token and press Connect, **then** it is validated against the Hugging Face whoami endpoint and the account name is shown.
- **Given** "Remember on this device" is off, **then** the token exists only in memory for the tab session.
- **Given** a stored token, **then** it is masked (last four characters), never rendered in full, never exported or logged, and removable in one action.
- **Given** a 401/403, **then** a plain-language message explains fine-grained token scopes and links to token creation; nothing is saved.
- **Given** the settings screen, **then** a warning explains that any script or extension in this origin can read a stored token, and recommends a read-only token.

### US-202 — Choose AI mode and models
> **As a** facilitator, **I want** to choose between API and in-browser models per task **so that** I can balance quality, privacy, and offline use.

**Priority:** Must · **Size:** M · **App context:** BC-07 AI Assistance

**Acceptance criteria**
- **Given** AI settings, **when** I choose a mode, **then** the options are: Hugging Face API, In-browser (transformers.js), Off.
- **Given** API mode, **then** I can pick or type a chat/instruct model and an embedding model, with defaults per task.
- **Given** in-browser mode, **then** the app shows model size, runtime (WebGPU/WASM), download progress, and cache status.
- **Given** any mode, **when** I press Test, **then** a tiny prompt reports latency and output, or a specific error.
- **Given** I change models, **then** existing content is unaffected and subsequent tasks use the new mapping.

### US-203 — Work fully without AI
> **As a** privacy-conscious facilitator, **I want** every manual feature to work with AI disabled **so that** the tool is usable with no external calls at all.

**Priority:** Must · **Size:** S · **App context:** BC-07 AI Assistance

**Acceptance criteria**
- **Given** AI is off or unconfigured, **then** all envisioning, scoping, modeling, review, and export features remain usable.
- **Given** an AI-only affordance, **then** it is hidden or disabled with an "Enable AI in settings" tooltip, never broken.
- **Given** AI-generated content from an earlier session, **when** AI is disabled, **then** it remains readable and editable with provenance.
- **Given** first run, **then** onboarding does not require an AI setup.

### US-204 — Preview and redact outbound content
> **As a** facilitator, **I want** to see and trim exactly what will be sent to the model **so that** confidential workshop content stays controlled.

**Priority:** Should · **Size:** M · **App context:** BC-07 AI Assistance

**Acceptance criteria**
- **Given** I trigger an AI action, **when** preview is enabled, **then** I see endpoint, model, system prompt, and the content sections to be sent, with a token estimate.
- **Given** the preview, **then** I can deselect sections, redact selected text, or cancel before anything is sent.
- **Given** default settings, **then** only the minimum necessary context is sent, never the whole session.
- **Given** a sent request, **then** the local AI log records task, model, section names, token estimate, and time — never the token or full prompt.

### US-205 — Recover gracefully from AI failures
> **As a** facilitator, **I want** clear, safe handling of AI errors **so that** a failed call never corrupts or interrupts the workshop.

**Priority:** Must · **Size:** S · **App context:** BC-07 AI Assistance

**Acceptance criteria**
- **Given** a network error, 401, 403, 429, 5xx, timeout, or CORS failure, **then** a specific, actionable message appears and my input is preserved.
- **Given** a retryable error, **then** one automatic retry with backoff occurs; further retries are manual.
- **Given** a failed call, **then** no partial suggestion is applied and the session is unchanged.
- **Given** offline, **then** API actions are blocked with an offline notice and a cached in-browser fallback is offered when available.

---

## UC-03 — Create and manage a one-off session

**Goal:** start a time-boxed envisioning and be able to return to it.

### US-301 — Create a one-off envisioning
> **As a** facilitator, **I want** to start a session with a clear title and timebox **so that** the workshop has a container and an end state.

**Priority:** Must · **Size:** M · **App context:** BC-01 Workshop Facilitation

**Acceptance criteria**
- **Given** the library, **when** I create a session, **then** I provide a title (required), optional vision seed, date, timebox (default 120 min), facilitator, and participants.
- **Given** creation, **then** a local ID in the form `ENV-YYYYMMDD-xxxx` is assigned, status is `draft`, and the guided canvas opens.
- **Given** no network or AI configuration, **then** creation still succeeds.
- **Given** I leave immediately, **then** the session remains in the library as an autosaved draft.

### US-302 — Follow a timeboxed agenda
> **As a** facilitator, **I want** a suggested agenda with a timer **so that** the group converges instead of over-modeling.

**Priority:** Should · **Size:** M · **App context:** BC-01 Workshop Facilitation

**Acceptance criteria**
- **Given** a session, **when** I open the agenda, **then** I see Frame → Diverge → Decide → Model → Review & Export with durations summing to the timebox.
- **Given** a phase, **when** I start its timer, **then** it counts down with pause/resume; expiry shows a gentle notice and never blocks editing.
- **Given** I need to jump, **then** any section is directly reachable; the agenda is guidance, not a wizard.
- **Given** I reopen the session, **then** phase progress and remaining time persist.

### US-303 — Browse and resume sessions
> **As a** returning owner, **I want** to find and reopen my sessions **so that** I can continue or review a workshop.

**Priority:** Must · **Size:** M · **App context:** BC-01 Workshop Facilitation / BC-09 Persistence

**Acceptance criteria**
- **Given** sessions exist, **when** I open the library, **then** cards show title, status, last updated, on/off requirement counts, and context count, sorted by last updated.
- **Given** I search, **then** results filter by title, participant, term, and requirement text (local index).
- **Given** an empty library, **then** it offers "Create session" and "Import Markdown".
- **Given** I open a session, **then** the last view and scroll position are restored (best effort).

### US-304 — Duplicate, archive, and delete sessions
> **As a** facilitator, **I want** safe lifecycle actions **so that** I can branch a workshop or clean up without accidental loss.

**Priority:** Should · **Size:** S · **App context:** BC-01 Workshop Facilitation

**Acceptance criteria**
- **Given** a session, **when** I duplicate it, **then** a copy with a new ID, "(copy)" title suffix, draft status, identical content, and preserved AI provenance is created.
- **Given** archive, **then** the session leaves the default list, remains searchable under Archived, and is restorable.
- **Given** delete, **then** a confirmation explains it is local-only and offers export before deletion.
- **Given** deletion, **then** an undo toast is available for 10 seconds, after which data is removed from IndexedDB.

---

## UC-04 — Envision vision, goals, and stakeholders

**Goal:** align on why, for whom, within which constraints, and what is explicitly not a goal.

### US-401 — Write the vision statement
> **As a** facilitator, **I want** a guided vision template **so that** the group produces a concise, shared direction quickly.

**Priority:** Must · **Size:** S · **App context:** BC-02 Envisioning Canvas

**Acceptance criteria**
- **Given** the vision section, **when** I fill the guided fields (for / who / the / that / unlike / our product), **then** a one-paragraph statement is composed and remains freely editable.
- **Given** a vision, **then** it is included in exports and in AI context (subject to preview/redaction).
- **Given** an empty vision, **then** readiness flags it without blocking other work.
- **Given** long text, **then** a word count and a gentle length hint are shown.

### US-402 — Define goals, measures, and non-goals
> **As a** domain expert, **I want** goals with measurable targets and explicit non-goals **so that** success and exclusion are unambiguous.

**Priority:** Must · **Size:** M · **App context:** BC-02 Envisioning Canvas

**Acceptance criteria**
- **Given** a goal, **then** it captures goal, measure, target, and a primary flag, with ID `G-###`.
- **Given** a non-goal, **then** it captures statement and optional rationale, with ID `NG-###`.
- **Given** more than one primary goal, **then** a recommendation warning is shown.
- **Given** goals without measures, **then** readiness flags "untestable goals".

### US-403 — Record constraints and assumptions
> **As a** facilitator, **I want** constraints and assumptions with impact and status **so that** the team knows what bounds the solution and what might still be wrong.

**Priority:** Must · **Size:** M · **App context:** BC-02 Envisioning Canvas

**Acceptance criteria**
- **Given** a constraint, **then** it captures type (technical, regulatory, budget, time, organizational), statement, and impact, with ID `C-###`.
- **Given** an assumption, **then** it captures statement, validation status (unvalidated/validated/invalidated), and optional owner, with ID `A-###`.
- **Given** either, **then** it can be linked to requirements and decisions.
- **Given** an assumption is invalidated, **then** linked items are surfaced for review.

### US-404 — Capture stakeholders and their needs
> **As a** facilitator, **I want** a stakeholder map **so that** requirements can be traced to real people and concerns.

**Priority:** Must · **Size:** M · **App context:** BC-02 Envisioning Canvas

**Acceptance criteria**
- **Given** a stakeholder, **then** it captures name/role, influence, interest, needs, and concerns, with ID `STK-###`.
- **Given** the list, **then** a power/interest matrix view can be toggled (read-only).
- **Given** a stakeholder, **then** it can be selected as the source of a requirement.
- **Given** export, **then** the stakeholder table is included.

### US-405 — Track open questions and risks
> **As a** facilitator, **I want** one register for unknowns and risks **so that** follow-ups are not lost when the workshop ends.

**Priority:** Should · **Size:** M · **App context:** BC-02 Envisioning Canvas

**Acceptance criteria**
- **Given** a question, **then** it captures text, owner, status (open/answered/parked), and links, with ID `OQ-###`.
- **Given** a risk, **then** it captures description, likelihood, impact, mitigation, and links, with ID `RISK-###`.
- **Given** answered questions, **then** they remain in the log and can be hidden by a filter.
- **Given** open items, **then** readiness counts them informationally.

### US-406 — Get an AI critique of vision and goals
> **As a** facilitator, **I want** structured critique of the vision and goals **so that** ambiguity and gaps are challenged before we commit.

**Priority:** Should · **Size:** M · **App context:** BC-07 AI Assistance

**Acceptance criteria**
- **Given** a vision and goals, **when** I run Critique, **then** only those sections are sent (after preview) and structured findings return: ambiguity, missing measure, contradiction, missing stakeholder.
- **Given** a finding, **then** I can apply it to the field, create an open question, or dismiss it; nothing is overwritten automatically.
- **Given** AI off or offline, **then** the action is unavailable with an explanation.
- **Given** an accepted finding, **then** model and timestamp are recorded as provenance.

## UC-05 — Shape features and on/off requirements

**Goal:** turn the vision into a feature tree and requirements whose scope is explicitly on or off.

### US-501 — Build a hierarchical feature tree
> **As a** facilitator, **I want** to organize capabilities as a tree **so that** the group can discuss structure before writing statements.

**Priority:** Must · **Size:** L · **App context:** BC-03 Requirements & Scope

**Acceptance criteria**
- **Given** the features section, **when** I add a feature, **then** it has title, description, and optional parent, with ID `FEAT-###`.
- **Given** a feature, **then** I can nest, reorder, indent/outdent, collapse, and expand via drag and keyboard commands.
- **Given** deleting a parent, **then** I choose to move children to the grandparent or delete the subtree, with a count preview.
- **Given** assistive technology, **then** the tree exposes tree semantics (level, expanded state) and full keyboard operation.

### US-502 — Write requirements with stable IDs
> **As a** domain expert, **I want** requirements with immutable IDs and clear statements **so that** we can reference them across conversations, contexts, and stories.

**Priority:** Must · **Size:** M · **App context:** BC-03 Requirements & Scope

**Acceptance criteria**
- **Given** a feature, **when** I add a requirement, **then** it captures title, statement ("The system shall…"), rationale, type, source stakeholder, status, and scope, with ID `REQ-###`.
- **Given** an ID, **then** it is immutable and never renumbered after deletion.
- **Given** an empty title or statement, **then** saving is blocked with inline validation.
- **Given** an import, **then** IDs are preserved; collisions are reported and never silently merged.

### US-503 — Toggle requirements on and off
> **As a** facilitator, **I want** to switch each requirement on or off with a reason **so that** scope is an explicit, reversible decision instead of a deleted row.

**Priority:** Must · **Size:** L · **App context:** BC-03 Requirements & Scope

**Acceptance criteria**
- **Given** a requirement is `on`, **when** I toggle it off, **then** it becomes `off`, is de-emphasized with an explicit label/icon, and leaves the in-scope counts.
- **Given** `off`, **then** I can record a reason (deferred, out of scope, not now, rejected) and a note; the item stays visible in the "Off / parked" view and in exports.
- **Given** any scope change, **then** counts, filters, readiness checks, and default AI context update immediately and autosave within one second.
- **Given** keyboard focus on a requirement, **when** I press Space, **then** scope toggles and the new state is announced to assistive technology.
- **Given** an accidental toggle, **then** undo restores the previous state and reason.
- **Given** export, **then** off items appear in the requirements table with `Scope=off` and their reason (unless excluded by options), so the decision is never lost.

### US-504 — Batch and keyboard scope control
> **As a** facilitator, **I want** to change scope for many items at once **so that** pruning a large tree does not require dozens of clicks.

**Priority:** Should · **Size:** M · **App context:** BC-03 Requirements & Scope

**Acceptance criteria**
- **Given** a filtered list or feature subtree, **when** I select multiple requirements, **then** I can set scope on/off in one action with a confirmation showing the count.
- **Given** a batch change, **then** one undo step reverts it.
- **Given** "select all in feature", **then** nested requirements are included and the count is shown before applying.
- **Given** keyboard-only use, **then** selection and batch actions are fully reachable.

### US-505 — Prioritize and mark MVP scope
> **As a** product owner, **I want** MoSCoW priorities and an MVP flag **so that** the on-scope set still has an ordering and a minimum viable subset.

**Priority:** Must · **Size:** M · **App context:** BC-03 Requirements & Scope

**Acceptance criteria**
- **Given** a requirement, **then** I can set priority (Must/Should/Could/Won't) and an MVP flag.
- **Given** MVP is checked, **then** scope is forced on or the conflict is flagged, and Must is recommended.
- **Given** priority "Won't", **then** the app suggests switching scope off with user confirmation.
- **Given** the dashboard, **then** MVP counts by context and the priority distribution are visible.

### US-506 — Capture non-functional requirements
> **As an** architect, **I want** measurable quality requirements **so that** qualities are not lost among features.

**Priority:** Must · **Size:** M · **App context:** BC-03 Requirements & Scope

**Acceptance criteria**
- **Given** an NFR, **then** it captures quality attribute, target metric, measurement method, verification, scope, and context, with ID `NFR-###`.
- **Given** a template library, **then** performance, security, usability, reliability, and compliance templates prefill prompts.
- **Given** an NFR without a metric, **then** validation warns "not measurable".
- **Given** scope, **then** NFRs behave like requirements and export in their own table.

### US-507 — Trace requirements to contexts and terms
> **As an** architect, **I want** requirements linked to bounded contexts and shared terms **so that** boundaries and language are grounded in real needs.

**Priority:** Should · **Size:** M · **App context:** BC-03 Requirements & Scope / BC-05 Context Catalog

**Acceptance criteria**
- **Given** a requirement, **then** I can assign one primary context, additional collaborating contexts, and linked language terms.
- **Given** an on-scope requirement without a primary context, **then** a warning appears in health/readiness without blocking work.
- **Given** a linked term, **then** a context-definition mismatch is flagged (see US-602).
- **Given** a context page, **then** linked requirements, NFRs, and terms are listed with scope state.

### US-508 — Get AI feature suggestions
> **As a** facilitator, **I want** AI to propose candidate features from our vision **so that** the group starts from a broad set instead of a blank page.

**Priority:** Must · **Size:** L · **App context:** BC-07 AI Assistance

**Acceptance criteria**
- **Given** a vision, goals, and selected stakeholders, **when** I request suggestions, **then** the app previews the request and returns candidates with title, rationale, and suggested parent.
- **Given** candidates, **then** near-duplicates against existing features are marked, and I can accept, edit-then-accept, or reject each.
- **Given** acceptance, **then** features/requirements are created as drafts with scope `off` by default and provenance "AI".
- **Given** an AI failure, **then** the tree is untouched and the error is actionable.
- **Given** many candidates, **then** results are capped (default 20) and streamed as they arrive.

### US-509 — Detect gaps and duplicates with AI
> **As a** product owner, **I want** a gap analysis of the scoped requirements **so that** contradictions and blind spots surface before export.

**Priority:** Could · **Size:** M · **App context:** BC-07 AI Assistance

**Acceptance criteria**
- **Given** on-scope requirements, **when** I run gap analysis, **then** possible duplicates, vague terms, missing measures, and uncovered stakeholder needs are reported with evidence.
- **Given** a finding, **then** I can open the affected items side by side; no automatic edits occur.
- **Given** AI is off, **then** the check is unavailable with an explanation.

### US-510 — Filter, search, and focus
> **As a** facilitator, **I want** to filter and focus the requirement list **so that** the group can work on one slice at a time.

**Priority:** Should · **Size:** M · **App context:** BC-03 Requirements & Scope

**Acceptance criteria**
- **Given** the list, **then** I can combine filters by scope, priority, type, context, term, and text.
- **Given** active filters, **then** they are visible and clearable in one action.
- **Given** Focus mode, **then** only on-scope items show, with off items one toggle away.
- **Given** a filtered result, **then** counts reflect the filter and batch actions apply only to visible items.

## UC-06 — Establish ubiquitous language

**Goal:** agree what words mean — globally and inside each bounded context.

### US-601 — Maintain a glossary of terms
> **As a** domain expert, **I want** a shared glossary with definitions and examples **so that** the group uses the same words the same way.

**Priority:** Must · **Size:** M · **App context:** BC-04 Ubiquitous Language

**Acceptance criteria**
- **Given** the glossary, **when** I add a term, **then** it captures term, definition, aliases, examples, status (proposed/agreed/deprecated), and owner, with ID `UL-###`.
- **Given** a term used in requirements, **then** usage links are shown and navigable.
- **Given** duplicate term names, **then** the app warns and offers a merge.
- **Given** a term edit, **then** linked requirements show the updated definition inline.

### US-602 — Handle context-specific definitions and conflicts
> **As an** architect, **I want** the same word to carry a definition per bounded context **so that** hidden model differences become explicit.

**Priority:** Must · **Size:** L · **App context:** BC-04 Ubiquitous Language

**Acceptance criteria**
- **Given** a term, **then** I can add a context-specific definition per bounded context in addition to the global definition.
- **Given** the same term defined differently in two contexts, **then** both are shown side by side and marked "context-specific".
- **Given** a requirement in context A uses a term whose definition differs in context B, **then** a warning explains which definition applies and links to both.
- **Given** export, **then** the glossary table includes a context column and all variants.

### US-603 — Extract candidate terms from notes with AI
> **As a** facilitator, **I want** candidate terms extracted from workshop notes **so that** the glossary captures the group's language quickly.

**Priority:** Should · **Size:** M · **App context:** BC-07 AI Assistance

**Acceptance criteria**
- **Given** pasted notes or selected session text, **when** I extract terms, **then** the request is previewed and candidates return with definitions and evidence quotes.
- **Given** candidates, **then** I can accept, edit, merge into an existing term, or reject.
- **Given** duplicate candidates, **then** they are grouped, not duplicated.
- **Given** AI off or offline, **then** manual entry is unaffected.

### US-604 — Get AI definition and ambiguity checks
> **As an** architect, **I want** AI to challenge inconsistent usage **so that** language drift is found before it becomes a model conflict.

**Priority:** Could · **Size:** M · **App context:** BC-07 AI Assistance

**Acceptance criteria**
- **Given** the glossary and requirements, **when** I run an ambiguity check, **then** conflicting usage and missing definitions are listed with suggested canonical wording.
- **Given** a suggestion, **then** I can apply it to the glossary or create a decision/question.
- **Given** any result, **then** affected items are cited.

---

## UC-07 — Model bounded contexts

**Goal:** find credible boundaries and attach model elements and ownership.

### US-701 — Create a bounded context canvas
> **As an** architect, **I want** a lightweight canvas per bounded context **so that** purpose, responsibilities, and ownership are explicit.

**Priority:** Must · **Size:** L · **App context:** BC-05 Bounded Context Catalog

**Acceptance criteria**
- **Given** the contexts section, **when** I create a context, **then** it captures name (unique), purpose, in-scope responsibilities, out-of-scope notes, owner/team, and status, with ID `BC-###`.
- **Given** a duplicate name, **then** creation is blocked with a link to the existing context.
- **Given** a context, **then** I can edit or archive it; archiving requires reassigning linked items or confirming unassignment.
- **Given** the context list, **then** cards show owner, requirement count, and term count.

### US-702 — Sketch key concepts, rules, and events
> **As a** domain expert, **I want** to sketch the concepts and rules inside a boundary **so that** we can judge whether the boundary is coherent without doing full tactical design.

**Priority:** Must · **Size:** M · **App context:** BC-05 Bounded Context Catalog

**Acceptance criteria**
- **Given** a context canvas, **then** I can sketch entities, value objects, aggregates, domain events, and business rules/invariants as free text.
- **Given** a sketch item, **then** it has a name and optional description; IDs are not required (keeps envisioning light).
- **Given** any canvas, **then** a banner states it is a lightweight sketch, not a tactical design.
- **Given** export, **then** the sketch appears under its context.

### US-703 — Assign requirements and terms to contexts
> **As an** architect, **I want** to move requirements, NFRs, and terms into contexts **so that** each boundary owns a visible slice of the model.

**Priority:** Must · **Size:** M · **App context:** BC-05 Bounded Context Catalog

**Acceptance criteria**
- **Given** a context, **then** I can assign on-scope requirements, NFRs, and terms from searchable pickers.
- **Given** bulk assignment, **then** multiple items can be moved to a context in one action.
- **Given** an item already assigned elsewhere, **then** the app offers replace-primary or add-as-collaborator.
- **Given** a context page, **then** all linked items are listed with their scope state.

### US-704 — Get AI candidate contexts
> **As an** architect, **I want** AI to cluster features and terms into candidate boundaries **so that** we can compare our guesses with a data-driven view.

**Priority:** Should · **Size:** L · **App context:** BC-07 AI Assistance

**Acceptance criteria**
- **Given** on-scope requirements and glossary terms, **when** I request candidates, **then** the request is previewed and 2–6 proposals return with name, purpose, rationale, and member items.
- **Given** a proposal, **then** I can create it as a draft context with the listed members, or dismiss it.
- **Given** existing contexts, **then** proposals never modify or delete them.
- **Given** AI failure, **then** no changes occur.

### US-705 — Check context health
> **As a** facilitator, **I want** a health check on boundaries **so that** unowned or empty contexts are fixed before review.

**Priority:** Should · **Size:** M · **App context:** BC-05 Bounded Context Catalog / BC-08 Review

**Acceptance criteria**
- **Given** the context board, **when** I open health checks, **then** I see contexts without purpose/owner, on-scope requirements without a primary context, terms without a context, and contexts with no linked items.
- **Given** a finding, **then** clicking jumps to the item or an equivalent filter.
- **Given** results, **then** they are informational and included in readiness.
- **Given** no issues, **then** a clear success state is shown.

---

## UC-08 — Map context relationships

**Goal:** make integration patterns and team relationships explicit and reviewable.

### US-801 — Add a context relationship with a DDD pattern
> **As an** architect, **I want** every relationship labeled with a pattern and direction **so that** integration assumptions are visible and debatable.

**Priority:** Must · **Size:** L · **App context:** BC-06 Context Map

**Acceptance criteria**
- **Given** the map, **when** I add a relationship, **then** I choose source, target (must differ), pattern, direction (upstream/downstream or symmetric), and communication style (REST, events, shared data, other).
- **Given** pattern, **then** valid values are partnership, shared-kernel, customer-supplier, conformist, anticorruption-layer, open-host-service, published-language, separate-ways, and big-ball-of-mud.
- **Given** a symmetric pattern, **then** direction is fixed to symmetric.
- **Given** a duplicate source-target pair with the same pattern, **then** creation is blocked with a link to the existing relationship.
- **Given** a relationship, **then** it has ID `CM-###`, is editable, and deletion is undoable.

### US-802 — Fill pattern-specific details
> **As an** architect, **I want** fields tailored to each pattern **so that** an ACL or OHS is more than a label.

**Priority:** Must · **Size:** M · **App context:** BC-06 Context Map

**Acceptance criteria**
- **Given** a pattern, **then** conditional fields appear: ACL (protected model, translation duties), shared kernel (shared items, governance), OHS (contract, consumers), published language (format, schema location), partnership (cadence, joint decisions), customer-supplier (expectations, communication), separate ways (reason), big ball of mud (known issues).
- **Given** details, **then** they appear in export and the pattern legend.
- **Given** a pattern change, **then** existing details are preserved in notes and non-applicable fields are flagged.
- **Given** missing required detail for the chosen pattern, **then** a warning (not a blocker) is shown.

### US-803 — Edit the map visually and as a table
> **As a** facilitator, **I want** both a diagram and a table **so that** the room can see the map while keyboard and screen-reader users can edit it.

**Priority:** Must · **Size:** L · **App context:** BC-06 Context Map

**Acceptance criteria**
- **Given** the map, **then** nodes are bounded contexts and edges are relationships with pattern labels and arrows.
- **Given** drag-and-drop, **then** node positions persist per session, and an auto-layout action re-positions nodes.
- **Given** zoom/pan, **then** labels remain legible and a fit-to-screen action exists.
- **Given** keyboard or screen-reader use, **then** a table view exposes the same data and all actions; the diagram has a text alternative.
- **Given** changes elsewhere (context renamed/deleted), **then** the map updates and orphaned edges are flagged.

### US-804 — Get AI relationship suggestions
> **As an** architect, **I want** AI to propose relationships with evidence **so that** shared terms and dependencies we missed are surfaced.

**Priority:** Should · **Size:** L · **App context:** BC-07 AI Assistance

**Acceptance criteria**
- **Given** contexts, requirements, terms, and existing relationships, **when** I request suggestions, **then** proposed relationships return with pattern, direction, rationale, confidence, and evidence (shared terms/items).
- **Given** a suggestion duplicating an existing relationship, **then** it is marked existing and cannot be added twice.
- **Given** acceptance, **then** the relationship is created as `proposed` for review; rejection changes nothing.
- **Given** AI failure, **then** the map is untouched.

### US-805 — Validate the map and detect smells
> **As an** architect, **I want** automated consistency and smell checks **so that** the map is exportable and credible.

**Priority:** Should · **Size:** M · **App context:** BC-06 Context Map / BC-08 Review

**Acceptance criteria**
- **Given** the map, **when** I validate, **then** checks include contexts missing from the map, missing direction, self-relationships, duplicate pairs, pattern/direction conflicts, cycles (warning), and contexts without owner.
- **Given** a finding, **then** it links to the item and is included in readiness.
- **Given** no issues, **then** a success state is shown.
- **Given** validation, **then** it never blocks export; warnings surface in the export preview.

### US-806 — Learn patterns from an inline legend
> **As a** domain expert, **I want** plain-language explanations of DDD patterns **so that** I can participate in boundary decisions without knowing the book.

**Priority:** Should · **Size:** S · **App context:** BC-06 Context Map

**Acceptance criteria**
- **Given** the legend, **then** each pattern shows a one-line definition, when to use it, a canonical reference, and a current-session example when available.
- **Given** the legend, **then** it works offline.
- **Given** a relationship, **then** its pattern entry opens inline.
- **Given** export options, **then** a pattern legend appendix can be included.

## UC-09 — Review, decide, and generate artifacts

**Goal:** check completeness, record decisions, and produce communicable outputs.

### US-901 — See coverage and alignment
> **As a** facilitator, **I want** one dashboard of scope and mapping coverage **so that** I know what is decided and what is still loose.

**Priority:** Must · **Size:** M · **App context:** BC-08 Review & Artifacts

**Acceptance criteria**
- **Given** a session, **when** I open the dashboard, **then** I see on/off counts, MVP count, percentage of on-scope requirements with a primary context, contexts with/without owner, terms defined vs used, relationships by pattern, open questions/risks, and AI suggestion status.
- **Given** a metric, **then** clicking filters or navigates to the underlying items.
- **Given** no data, **then** each metric shows an empty-state hint.
- **Given** a metric label, **then** a tooltip explains its definition.

### US-902 — Record decisions
> **As a** facilitator, **I want** a decision log linked to the model **so that** the reasoning survives after the workshop.

**Priority:** Must · **Size:** M · **App context:** BC-08 Review & Artifacts

**Acceptance criteria**
- **Given** a decision, **then** it captures title, status (proposed/accepted/superseded/rejected), date, rationale, alternatives, and links, with ID `DEC-###`.
- **Given** a decision, **then** it can supersede another and the chain is visible.
- **Given** accepted decisions, **then** they are included in exports and readiness context.
- **Given** linked items, **then** they show "decided" informationally.

### US-903 — Review AI suggestions in one inbox
> **As a** facilitator, **I want** all AI suggestions in one review inbox **so that** nothing enters the model without human judgment.

**Priority:** Must · **Size:** L · **App context:** BC-07 AI Assistance

**Acceptance criteria**
- **Given** AI suggestions, **then** pending ones appear in an inbox with type, target, model, prompt version, timestamp, and preview.
- **Given** a suggestion, **then** I can accept, edit-then-accept, or reject; bulk actions require confirmation.
- **Given** acceptance, **then** it is applied with provenance and undo; nothing is auto-applied.
- **Given** rejection, **then** it remains in a collapsible audit log.
- **Given** a suggestion whose target was deleted, **then** it is marked stale and cannot be applied.

### US-904 — Draft user stories with AI
> **As a** product owner, **I want** draft stories per bounded context **so that** the exported envisioning is immediately usable by a delivery team.

**Priority:** Should · **Size:** L · **App context:** BC-07 AI Assistance / BC-08

**Acceptance criteria**
- **Given** selected on-scope requirements and a context, **when** I generate stories, **then** the request is previewed and drafts return with role, action, benefit, and 2–5 acceptance criteria.
- **Given** output, **then** it is schema-validated; invalid drafts show errors with retry and are never partially applied.
- **Given** a draft, **then** I can accept (stored under Generated stories with provenance), edit, or reject.
- **Given** export, **then** generated stories can be included or excluded and are always labeled AI-generated drafts.
- **Given** AI failure, **then** no story is added.

### US-905 — Generate an executive summary with AI
> **As a** facilitator, **I want** a concise summary of the envisioning **so that** stakeholders who missed the workshop get the essentials.

**Priority:** Should · **Size:** M · **App context:** BC-07 AI Assistance / BC-08

**Acceptance criteria**
- **Given** a session, **when** I generate a summary, **then** on-scope requirements, vision, goals, contexts, and decisions are used (after preview) to produce a short summary plus key risks/open questions.
- **Given** the summary, **then** it is editable, marked AI-generated, and versioned (regenerate creates a new version).
- **Given** export, **then** the summary can be included as a section.
- **Given** no AI, **then** the same field can be written manually.

### US-906 — Run a readiness check before export
> **As a** facilitator, **I want** a pre-export checklist **so that** known gaps are conscious choices rather than accidents.

**Priority:** Should · **Size:** M · **App context:** BC-08 Review & Artifacts

**Acceptance criteria**
- **Given** an export attempt, **when** readiness runs, **then** it reports missing vision, no on-scope requirements, MVP inconsistencies, unassigned on-scope requirements, contexts without purpose/owner, terms without definitions, unmapped contexts, and unresolved decisions.
- **Given** warnings, **then** I can fix and re-run or export anyway after acknowledging.
- **Given** schema errors, **then** export is blocked until fixed.
- **Given** completion, **then** the checklist is included in the export preview.

## UC-10 — Persist temporarily

**Goal:** never lose work during a one-off, without sync or a server.

### US-1001 — Autosave continuously
> **As a** facilitator, **I want** my edits saved automatically **so that** I never think about saving during a workshop.

**Priority:** Must · **Size:** L · **App context:** BC-09 Local Persistence

**Acceptance criteria**
- **Given** any edit, **then** it autosaves to IndexedDB after a short debounce (≤1s) without blocking typing.
- **Given** a save, **then** the indicator shows "Saving…" → "Saved HH:MM" or "Offline — saved locally".
- **Given** a save failure (quota/blocked), **then** a persistent error explains and offers export; unsaved changes stay in memory.
- **Given** two tabs, **then** a tab lock or warning prevents silent last-write-wins.

### US-1002 — Recover from a crash
> **As a** returning owner, **I want** the last good state restored **so that** a browser crash does not end the workshop.

**Priority:** Must · **Size:** M · **App context:** BC-09 Local Persistence

**Acceptance criteria**
- **Given** an unexpected close, **when** I reopen, **then** the last saved snapshot is restored and, if present, the latest unsaved draft is offered for recovery.
- **Given** recovery, **then** I can preview it before replacing current state.
- **Given** no recovery data, **then** no prompt appears.
- **Given** a recovery, **then** it is logged locally in diagnostics.

### US-1003 — Monitor storage health
> **As a** returning owner, **I want** to know how safe my local data is **so that** I export before the browser evicts it.

**Priority:** Should · **Size:** M · **App context:** BC-09 Local Persistence

**Acceptance criteria**
- **Given** startup, **then** the app requests persistent storage and shows whether storage is persistent or best-effort, with usage/estimate.
- **Given** low quota, **then** a warning recommends exporting.
- **Given** the browser cleared data, **then** the app explains on next launch that local sessions were removed (best effort).
- **Given** settings, **then** storage health is visible with a refresh action.

### US-1004 — Manage temporary retention
> **As a** facilitator, **I want** retention prompts rather than silent deletion **so that** "temporary" never means "surprising".

**Priority:** Should · **Size:** M · **App context:** BC-09 Local Persistence

**Acceptance criteria**
- **Given** sessions, **then** a configurable retention period (default 30 days since last edit) applies.
- **Given** a session nearing expiry, **then** a non-destructive banner offers export, extend, or archive; nothing is deleted without explicit confirmation.
- **Given** confirmed deletion, **then** it is logged locally and briefly undoable.
- **Given** export options, **then** retention metadata may be included in front matter.

### US-1005 — Wipe local data
> **As a** privacy-conscious user, **I want** a complete local wipe **so that** shared devices hold no workshop content or tokens.

**Priority:** Must · **Size:** S · **App context:** BC-09 Local Persistence

**Acceptance criteria**
- **Given** Data & AI settings, **when** I choose Delete all local data, **then** I must type a confirmation and am offered export first.
- **Given** confirmation, **then** sessions, settings, tokens, and cached models/options are removed with per-item choices.
- **Given** deletion, **then** the app returns to onboarding and reports what was removed.
- **Given** completion, **then** no residual copies remain in localStorage; preferences are reset.

### US-1006 — Undo and redo changes
> **As a** facilitator, **I want** reliable undo/redo **so that** fast workshop capture is forgiving.

**Priority:** Should · **Size:** M · **App context:** BC-09 Local Persistence / BC-11 Shell

**Acceptance criteria**
- **Given** edits, **then** undo/redo covers text, structure, scope toggles, links, and deletions in the current session.
- **Given** an accepted AI suggestion, **then** it is a single undoable step.
- **Given** a reload, **then** undo history may reset (documented) while saved state remains.
- **Given** shortcuts, **then** Ctrl/Cmd+Z and Shift+Ctrl/Cmd+Z work outside text inputs; inside inputs native undo applies.

### US-1007 — Migrate stored sessions across versions
> **As a** returning owner, **I want** schema upgrades to be safe **so that** updating the app never strands an old session.

**Priority:** Should · **Size:** M · **App context:** BC-09 Local Persistence

**Acceptance criteria**
- **Given** an older stored schema, **when** the app updates, **then** migration runs on a copy while the original is kept as a snapshot until success.
- **Given** migration failure, **then** the session opens read-only with export and a diagnostic message.
- **Given** success, **then** the schema version appears in About.
- **Given** an older Markdown import, **then** it is upgraded in memory and the changes are reported.

---

## UC-11 — Import and export Markdown

**Goal:** make Markdown the durable, portable, versionable contract.

### US-1101 — Export the envisioning as Markdown
> **As a** facilitator, **I want** one canonical Markdown file **so that** the workshop can live in Git, a wiki, or an email.

**Priority:** Must · **Size:** L · **App context:** BC-10 Markdown Interchange

**Acceptance criteria**
- **Given** a session, **when** I export, **then** a single UTF-8 Markdown file is generated with YAML front matter and all canonical sections in fixed order.
- **Given** lists/tables, **then** items are ordered deterministically by ID (natural sort) so diffs stay stable.
- **Given** a context map, **then** a generated Mermaid diagram block is included and clearly marked generated.
- **Given** export, **then** no token or secret is included; the AI log is opt-in.
- **Given** a filename, **then** the default `<slug>-<YYYY-MM-DD>.md` is editable before download.

### US-1102 — Choose export options and filename
> **As a** returning owner, **I want** to include or omit optional sections **so that** the file fits its audience.

**Priority:** Should · **Size:** S · **App context:** BC-10 Markdown Interchange

**Acceptance criteria**
- **Given** export options, **then** I can include/exclude off-scope requirements (default include), AI log (default exclude), generated stories (default include), pattern legend appendix (default exclude), and unknown sections.
- **Given** options, **then** a live preview shows the outline and size.
- **Given** a preference, **then** it is remembered locally per session.
- **Given** defaults, **then** they are safe (no secrets) and documented.

### US-1103 — Import a Markdown envisioning
> **As a** returning owner, **I want** to import a `.md` file into a new session **so that** a shared or archived envisioning can be resumed.

**Priority:** Must · **Size:** L · **App context:** BC-10 Markdown Interchange

**Acceptance criteria**
- **Given** a `.md` file, **when** I import, **then** front matter, schema version, required sections, IDs, enums, and references are validated and a summary (counts/warnings) is shown.
- **Given** a valid file, **then** I explicitly choose "Create new session" or cancel; nothing is written before confirmation.
- **Given** an invalid file, **then** errors cite line/field; partial import requires an explicit opt-in and attaches warnings.
- **Given** unknown sections, **then** they are preserved and re-emitted with a warning.
- **Given** HTML in the file, **then** it is sanitized/escaped and never executed.

### US-1104 — Merge an import with conflict resolution
> **As a** returning owner, **I want** to merge changes from a shared file **so that** parallel edits are combined deliberately.

**Priority:** Should · **Size:** L · **App context:** BC-10 Markdown Interchange

**Acceptance criteria**
- **Given** an import into an existing session, **then** items are matched by stable ID and a per-section diff (added/changed/unchanged) is shown.
- **Given** conflicts, **then** I resolve per item (keep local, take imported, merge safe fields) or apply a bulk rule; default is keep local.
- **Given** merge, **then** it is atomic, a snapshot is taken first, and no duplicate IDs are created.
- **Given** deletions, **then** they are not inferred (documented); replace mode is offered for that.
- **Given** completion, **then** a change summary with undo is shown.

### US-1105 — Guarantee round-trip fidelity
> **As a** returning owner, **I want** export → import → export to be stable **so that** the file is a trustworthy source of truth.

**Priority:** Must · **Size:** L · **App context:** BC-10 Markdown Interchange

**Acceptance criteria**
- **Given** any session, **then** `export → import → export` is byte-identical (excluding `updated` when unchanged).
- **Given** all canonical fields, **then** values (strings, enums, links, order) are restored exactly.
- **Given** unknown sections, **then** they survive the round trip verbatim.
- **Given** formatting normalization, **then** data is unchanged; a property-based test suite covers generated sessions.

### US-1106 — Save or share via the operating system
> **As a** facilitator, **I want** native save and share actions **so that** handing the file to the team is one step.

**Priority:** Should · **Size:** S · **App context:** BC-10 Markdown Interchange

**Acceptance criteria**
- **Given** export, **then** Download, Save to folder (File System Access API where available), and Share (Web Share API with file support where available) are offered.
- **Given** unsupported APIs, **then** the app falls back to download and clipboard copy.
- **Given** share, **then** the file is shared as Markdown with a sensible title.
- **Given** import, **then** drag-and-drop, file picker, and paste-Markdown are supported; paste opens a preview.

## Cross-cutting quality stories

These are platform-wide enablers rather than a use case. They are acceptance gates for every slice.

### US-X01 — Meet WCAG 2.2 AA
> **As a** participant with a disability, **I want** the workshop UI to be fully operable **so that** I can contribute on equal terms.

**Priority:** Must · **Size:** L · **App context:** BC-11 PWA Shell

**Acceptance criteria**
- All interactive elements are reachable and operable by keyboard with logical focus order and visible focus.
- WCAG 2.2 AA contrast, target sizes, labels, and error identification are met; on/off is never conveyed by color alone.
- Dynamic updates (AI results, saves, validation) are announced via live regions without being noisy.
- `prefers-reduced-motion` is respected; 200% zoom and 320px reflow work.
- Automated axe checks run in CI and a manual NVDA/VoiceOver pass is done each release.

### US-X02 — Work on tablet and projector
> **As a** facilitator, **I want** a layout that works on a tablet and a projector **so that** the room can follow the model.

**Priority:** Should · **Size:** M · **App context:** BC-11 PWA Shell

**Acceptance criteria**
- Core flows work from 320px to large projector displays without horizontal scrolling.
- Tablet layout uses collapsible navigation and touch targets ≥44px.
- Projector mode increases type scale, hides editing chrome, and supports next/previous section navigation.
- A print stylesheet produces a readable document from preview.

### US-X03 — Harden privacy and security
> **As a** facilitator, **I want** strict local privacy **so that** sensitive workshop content is not leaked by the tool.

**Priority:** Must · **Size:** M · **App context:** BC-11 PWA Shell / BC-07 / BC-10

**Acceptance criteria**
- Strict CSP, no inline scripts, and no third-party analytics/trackers by default.
- Imported Markdown is sanitized; links use `rel="noopener noreferrer"`; no raw HTML executes.
- The Hugging Face token is never logged, exported, or placed in URLs; it is masked in UI.
- Network calls go only to configured Hugging Face endpoints; an optional visible network log lists destinations.
- "Delete all local data" removes tokens and caches.

### US-X04 — Meet performance and offline budgets
> **As a** facilitator, **I want** the app to feel instant **so that** capture keeps up with the conversation.

**Priority:** Should · **Size:** M · **App context:** BC-11 PWA Shell / BC-09

**Acceptance criteria**
- The initial route is interactive in <2.5s on a mid-tier mobile over 4G (Lighthouse lab), with code-splitting for the map editor and AI.
- The app shell is precached; repeat offline launch is <1s to interactive on the same device.
- Lists virtualize beyond 500 items; typing stays responsive with 1,000 requirements.
- Autosave writes are debounced and never block the main thread for >50ms.

---

## Backlog summary

| Use case | Stories | Must | Should | Could |
|---|---|---|---|---|
| UC-01 Install & onboard | 4 | 3 | 1 | 0 |
| UC-02 Configure AI | 5 | 4 | 1 | 0 |
| UC-03 Sessions | 4 | 2 | 2 | 0 |
| UC-04 Vision & goals | 6 | 4 | 2 | 0 |
| UC-05 Requirements & on/off | 10 | 6 | 3 | 1 |
| UC-06 Language | 4 | 2 | 1 | 1 |
| UC-07 Contexts | 5 | 3 | 2 | 0 |
| UC-08 Context map | 6 | 3 | 3 | 0 |
| UC-09 Review & artifacts | 6 | 3 | 3 | 0 |
| UC-10 Persistence | 7 | 3 | 4 | 0 |
| UC-11 Markdown | 6 | 3 | 3 | 0 |
| Cross-cutting | 4 | 2 | 2 | 0 |
| **Total** | **67** | **38** | **27** | **2** |
