# Use cases

Scope: one-off requirements envisioning with DDD context mapping, in a local-first PWA with optional Hugging Face assistance and Markdown interchange.

**Actors**

- **Facilitator** — runs the session (primary actor for most use cases).
- **Domain expert / stakeholder** — contributes vision, constraints, terminology, rules.
- **Architect / developer** — reviews language, boundaries, and the context map.
- **Returning owner** — resumes, imports, exports, shares.
- **AI assistant** — Hugging Face model invoked explicitly; produces suggestions only.
- **Browser** — IndexedDB, service worker, file system/share APIs.

```mermaid
flowchart TB
  subgraph Prepare
    UC01[UC-01 Install and onboard]
    UC02[UC-02 Configure AI]
    UC03[UC-03 Create and manage sessions]
  end
  subgraph Envision
    UC04[UC-04 Vision, goals, stakeholders]
    UC05[UC-05 Features and on/off requirements]
  end
  subgraph Model
    UC06[UC-06 Ubiquitous language]
    UC07[UC-07 Bounded contexts]
    UC08[UC-08 Context map]
  end
  subgraph Deliver
    UC09[UC-09 Review, decide, generate]
    UC10[UC-10 Temporary persistence]
    UC11[UC-11 Markdown interchange]
  end
  UC03 --> UC04 --> UC05
  UC05 --> UC06 --> UC07 --> UC08
  UC05 --> UC09
  UC08 --> UC09
  UC09 --> UC11
  UC10 -.-> UC03
```

---

## UC-01 — Install and onboard

**Goal:** start using the app as an installed, offline-capable workspace with an honest explanation of where data lives.
**Primary actor:** Facilitator (first run). **Trigger:** first visit.
**Preconditions:** a supported browser; first load requires network.

**Main flow**

1. The app loads the shell from static hosting and caches it.
2. Onboarding explains: no account/server, local storage, direct-to-Hugging-Face AI calls on explicit action, and Markdown as the durable copy.
3. The user optionally installs the app to the home screen/desktop.
4. The user can verify offline behavior and open Settings later.

**Extensions**

- 2a. Install prompt unsupported (iOS) → show Add to Home Screen instructions.
- 2b. Storage blocked or quota exceeded → warn and offer export guidance.
- 2c. User declines onboarding → dismissible; reopenable from Help.

**Postconditions:** app usable offline; user informed; no account created.
**Stories:** US-101…US-104. **Contexts:** BC-11 PWA Shell, BC-09 Persistence.

---

## UC-02 — Configure AI assistance

**Goal:** connect Hugging Face and control exactly what leaves the device.
**Primary actor:** Facilitator. **Supporting:** AI assistant.
**Preconditions:** none; AI is optional.

**Main flow**

1. The user opens Data & AI settings and picks a mode: API, in-browser, or off.
2. API mode: paste a fine-grained token; validate it; optionally store it.
3. In-browser mode: pick a small model; download and cache it; confirm runtime (WebGPU/WASM).
4. The user maps tasks to models and runs a test prompt.
5. The user sets preview/redaction defaults for outgoing content.

**Extensions**

- 2a. Invalid/expired token → explain scopes, do not save.
- 2b. Provider blocks CORS → explain, suggest in-browser mode.
- 2c. Offline → API disabled; cached in-browser models may still work.
- 2d. Quota/rate limit → actionable error, retry policy, no data loss.

**Postconditions:** AI available with known limits, or manual mode confirmed.
**Stories:** US-201…US-205. **Contexts:** BC-07 AI Assistance.

---

## UC-03 — Create and manage a one-off session

**Goal:** start a time-boxed envisioning and be able to return to it.
**Primary actor:** Facilitator. **Trigger:** "New envisioning".
**Preconditions:** app loaded (offline is fine).

**Main flow**

1. The user enters title, optional vision seed, date, timebox, facilitator, participants.
2. The app assigns a local ID and opens the guided canvas.
3. The agenda proposes phases and durations.
4. Every change autosaves locally.
5. The user can later browse, resume, duplicate, archive, or delete sessions.

**Extensions**

- 1a. Title missing → blocked with inline validation.
- 3a. Timebox expires → gentle notice; editing continues.
- 5a. Delete → confirmation, export reminder, short undo.
- 5b. Abandoned draft → remains in the library.

**Postconditions:** session exists locally with a stable ID; nothing is sent anywhere.
**Stories:** US-301…US-304. **Contexts:** BC-01 Facilitation, BC-09 Persistence.

---

## UC-04 — Envision vision, goals, and stakeholders

**Goal:** align on why, for whom, within which constraints, and what is explicitly not a goal.
**Primary actors:** Facilitator, domain experts/stakeholders.
**Preconditions:** an open session.

**Main flow**

1. Compose a vision statement from guided fields; edit freely.
2. Record goals with measures and targets, and non-goals with rationale.
3. Record constraints and assumptions (with validation status).
4. Capture stakeholders, influence/interest, needs, and concerns.
5. Log open questions and risks.
6. Optionally request an AI critique of the selected sections.

**Extensions**

- 6a. AI off/unconfigured → manual capture unaffected.
- 6b. Contradictory findings → create an open question or decision.
- 3a. Assumption invalidated → linked requirements are flagged for review.

**Postconditions:** shared direction and unknowns recorded, with IDs.
**Stories:** US-401…US-406. **Contexts:** BC-02 Canvas, BC-07 AI.

---

## UC-05 — Shape features and on/off requirements

**Goal:** turn the vision into a feature tree and requirements whose scope is explicitly on or off.
**Primary actors:** Facilitator, domain experts.
**Preconditions:** UC-04 at least partially complete (not enforced).

**Main flow**

1. Build a hierarchical feature tree.
2. Add requirements with stable IDs, statements, rationale, type, and source.
3. Toggle each requirement **on** (in scope) or **off** (deferred/out of scope/not now/rejected) with a reason.
4. Prioritize (MoSCoW) and mark MVP items.
5. Capture non-functional requirements with measurable targets.
6. Link requirements to bounded contexts and ubiquitous-language terms.
7. Optionally use AI for feature suggestions and gap/duplicate detection.

**Extensions**

- 3a. Batch toggle a filtered set or subtree → single undoable action.
- 3b. MVP marked off → conflict flagged, resolution required.
- 5a. NFR without metric → warning, not a blocker.
- 6a. On-scope requirement without a context → readiness warning.
- 7a. AI returns duplicates → marked, never auto-added.

**Postconditions:** explicit in/out scope, priorities, and trace links; off items preserved.
**Stories:** US-501…US-510. **Contexts:** BC-03 Requirements & Scope, BC-07 AI.

---

## UC-06 — Establish ubiquitous language

**Goal:** agree what words mean — globally and inside each bounded context.
**Primary actors:** Domain experts, facilitator.
**Preconditions:** some requirements or notes exist (not enforced).

**Main flow**

1. Add terms with definitions, aliases, examples, status, owner.
2. Link terms to bounded contexts and attach context-specific definitions.
3. Detect and resolve the same word meaning different things in different contexts.
4. Optionally extract candidate terms from pasted notes or session text.

**Extensions**

- 1a. Duplicate term name → warn and offer merge.
- 2a. Requirement uses a term whose definition differs in its context → flag with both definitions.
- 4a. AI off → manual entry unchanged.

**Postconditions:** glossary with context-specific meanings; ambiguous usage surfaced.
**Stories:** US-601…US-604. **Contexts:** BC-04 Language, BC-07 AI.

---

## UC-07 — Model bounded contexts

**Goal:** find credible boundaries and attach model elements and ownership.
**Primary actors:** Architect/developer, domain experts.
**Preconditions:** some requirements/terms exist (recommended).

**Main flow**

1. Create a bounded context canvas: name, purpose, responsibilities, out-of-scope, owner.
2. Sketch key concepts (entities, value objects, aggregates), domain events, and rules/invariants.
3. Assign requirements, NFRs, and terms to contexts.
4. Run health checks (missing owner/purpose, unassigned on-scope items).
5. Optionally ask AI for candidate contexts based on features and terms.

**Extensions**

- 1a. Duplicate name → blocked with link to existing context.
- 1b. Archive context with linked items → require reassignment or confirm unassignment.
- 5a. AI proposals → drafts only; existing contexts untouched.

**Postconditions:** candidate contexts with owners, sketches, and membership.
**Stories:** US-701…US-705. **Contexts:** BC-05 Context Catalog, BC-07 AI.

---

## UC-08 — Map context relationships

**Goal:** make integration patterns and team relationships explicit and reviewable.
**Primary actors:** Architect/developer, facilitator.
**Preconditions:** at least two bounded contexts (recommended).

**Main flow**

1. Add a relationship: source, target, DDD pattern, direction, communication style.
2. Fill pattern-specific details (ACL translation duties, OHS contract, shared kernel items, etc.).
3. Edit the map visually or as an equivalent table.
4. Validate: orphans, missing direction, duplicates, cycles, pattern conflicts.
5. Optionally request AI relationship suggestions with evidence.
6. Consult the inline pattern legend.

**Extensions**

- 1a. Same pair + same pattern exists → blocked with link to existing relationship.
- 1b. Symmetric pattern chosen → direction fixed to symmetric.
- 2a. Pattern changed → details preserved in notes; non-applicable fields flagged.
- 5a. AI suggestion duplicates an existing relationship → marked as existing.

**Postconditions:** a validated, exportable map (table + generated Mermaid) with rationale.
**Stories:** US-801…US-806. **Contexts:** BC-06 Context Map, BC-07 AI.

---

## UC-09 — Review, decide, and generate artifacts

**Goal:** check completeness, record decisions, and produce communicable outputs.
**Primary actors:** Facilitator, architect.
**Preconditions:** content exists in several sections.

**Main flow**

1. Open the dashboard: scope counts, mapping coverage, ownership, relationship mix, open items.
2. Resolve gaps via jump links.
3. Record decisions with rationale, alternatives, and links.
4. Review all pending AI suggestions in one inbox.
5. Optionally draft user stories per context and an executive summary with AI.
6. Run readiness checks; then export.

**Extensions**

- 2a. Unresolved warnings → export allowed after acknowledgement.
- 2b. Schema errors → export blocked.
- 4a. Suggestion target deleted → marked stale, cannot apply.
- 5a. Invalid AI output → shown as error with retry; never partially applied.

**Postconditions:** reviewable package and explicit decisions; ready for Markdown export.
**Stories:** US-901…US-906. **Contexts:** BC-08 Review & Artifacts, BC-01, BC-07.

---

## UC-10 — Persist temporarily

**Goal:** never lose work during a one-off, without sync or a server.
**Primary actor:** Browser. **Supporting:** Returning owner.
**Preconditions:** an open session.

**Main flow**

1. Every edit autosaves to IndexedDB after a short debounce.
2. Save state is visible (saving/saved/offline/failed).
3. On relaunch, the last session and view are restored.
4. After a crash, the latest snapshot or draft journal is offered for recovery.
5. Retention prompts encourage export/extend; deletion is never silent.
6. The user can wipe all local data, with export offered first.

**Extensions**

- 1a. Quota exceeded/blocked → persistent error with export action.
- 2a. Two tabs → tab lock/best-effort warning against lost updates.
- 4a. Migration fails → open read-only with export and diagnostics.

**Postconditions:** durable local state until exported or explicitly deleted.
**Stories:** US-1001…US-1007. **Contexts:** BC-09 Persistence.

---

## UC-11 — Import and export Markdown

**Goal:** make Markdown the durable, portable, versionable contract.
**Primary actors:** Returning owner, facilitator. **Supporting:** Markdown interchange.
**Preconditions:** a session to export, or a `.md` file to import.

**Main flow**

1. Export a canonical single-file Markdown document (front matter + fixed sections).
2. Choose optional sections (off items, AI log, generated stories, legend).
3. Import: validate schema version, sections, IDs, enums, references; preview counts/warnings.
4. Create a new session, or merge into an existing one with per-conflict resolution.
5. Verify round-trip fidelity: export → import → export is stable.
6. Save/share via download, File System Access API, or Web Share API.

**Extensions**

- 3a. Invalid file → line/field errors; no partial import unless explicitly chosen.
- 3b. Unknown sections → preserved verbatim and re-emitted.
- 3c. HTML/scripts in file → sanitized/escaped; never executed.
- 4a. Merge → atomic, snapshot first, default keep-local, no inferred deletions.
- 6a. Share APIs unsupported → download and clipboard fallback.

**Postconditions:** a re-importable file that preserves all canonical data and decisions.
**Stories:** US-1101…US-1106. **Contexts:** BC-10 Interchange, BC-09 Persistence.

---

## Use case → story → context summary

| Use case | Stories | Primary product contexts |
|---|---|---|
| UC-01 | US-101…104 | BC-11 |
| UC-02 | US-201…205 | BC-07 |
| UC-03 | US-301…304 | BC-01, BC-09 |
| UC-04 | US-401…406 | BC-02, BC-07 |
| UC-05 | US-501…510 | BC-03, BC-07 |
| UC-06 | US-601…604 | BC-04, BC-07 |
| UC-07 | US-701…705 | BC-05, BC-07 |
| UC-08 | US-801…806 | BC-06, BC-07 |
| UC-09 | US-901…906 | BC-08, BC-07 |
| UC-10 | US-1001…1007 | BC-09 |
| UC-11 | US-1101…1106 | BC-10, BC-09 |
