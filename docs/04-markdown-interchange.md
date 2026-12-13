# Markdown interchange format — v1

The Markdown file is the **durable contract** of the app. The app is an editor for this format: export is the backup, import is the restore, and Git is the history.

**Goals:** human-readable, diff-friendly, deterministic, lossless for canonical data, tolerant of unknown content, safe (no executable HTML).
**Non-goals:** preserving arbitrary layout/formatting, WYSIWYG fidelity, embedding binary assets.

## 1. File shape

- UTF-8, LF line endings, single trailing newline, `.md` extension.
- YAML front matter, then a fixed sequence of `##` sections.
- No raw HTML in canonical output. On import, HTML is escaped/sanitized and never executed.
- Unknown `##` sections are preserved verbatim in an appendix (best effort) and re-emitted.
- Default size limit: 5 MB and 10,000 rows per table (warn beyond, refuse above 20 MB).

## 2. Front matter

```yaml
---
envisioning: 1
id: ENV-20261213-a1b2
title: "PawPal — trusted pet care booking"
status: in-progress
created: 2026-12-13T09:00:00Z
updated: 2026-12-13T11:30:00Z
timebox_minutes: 120
facilitator: "A. Rivera"
participants:
  - name: "M. Chen"
    role: "Head of Operations"
  - name: "J. Okafor"
    role: "Lead Engineer"
ai:
  provider: huggingface
  mode: api
  assisted: true
  models:
    chat: "meta-llama/Llama-3.1-8B-Instruct"
    embeddings: "sentence-transformers/all-MiniLM-L6-v2"
retention: "temporary"
generator: "Envision 0.1"
---
```

| Key | Required | Type | Rules |
|---|---|---|---|
| `envisioning` | yes | integer | Schema major version; this spec is `1` |
| `id` | yes | string | `ENV-YYYYMMDD-xxxx`; stable; never reused |
| `title` | yes | string | 1–200 chars |
| `status` | no | enum | `draft`, `in-progress`, `parked`, `exported` (default `draft`) |
| `created` | yes | timestamp | ISO-8601 UTC, seconds precision, `Z` |
| `updated` | no | timestamp | Same format; excluded from round-trip byte equality when unchanged |
| `timebox_minutes` | no | integer | 15–480 |
| `facilitator` | no | string | |
| `participants` | no | list | Objects with `name` (required) and `role` |
| `ai` | no | object | `provider`, `mode` (`api`/`browser`/`off`), `assisted`, `models` |
| `retention` | no | enum | `temporary`, `keep` |
| `generator` | no | string | App name and version |

Unknown front-matter keys are preserved and re-emitted after the known keys.

## 3. Section order

All `##` headings are exact; order is fixed. Required sections must exist even when empty.

| # | Heading | Required | Notes |
|---|---|---|---|
| 1 | `## Vision` | yes | One or more paragraphs |
| 2 | `## Goals & Success Measures` | yes | Table |
| 3 | `## Non-Goals` | yes | Table |
| 4 | `## Constraints & Assumptions` | yes | Contains two `###` subsections |
| 5 | `## Stakeholders` | yes | Table |
| 6 | `## Features` | yes | Table |
| 7 | `## Requirements` | yes | Table, includes on/off |
| 8 | `## Non-Functional Requirements` | yes | Table |
| 9 | `## Ubiquitous Language` | yes | Table |
| 10 | `## Bounded Contexts` | yes | One `###` per context |
| 11 | `## Context Map` | yes | Table |
| 12 | `## Context Map Diagram` | yes | Generated Mermaid; ignored on import |
| 13 | `## Decisions` | yes | Table |
| 14 | `## Open Questions & Risks` | yes | Two `###` subsections |
| 15 | `## Generated User Stories` | no | Optional canonical section |
| 16 | `## AI Log` | no | Optional; omit by default (privacy) |
| 17 | `## Appendix: Preserved Unknown Sections` | no | Raw preserved content |

An empty section is rendered as `_None._` (or a header-only table for tables). Parsers accept `_None._`, blank content, and header-only tables as empty.

## 4. IDs

| Prefix | Entity | Example |
|---|---|---|
| `ENV` | Session | `ENV-20261213-a1b2` |
| `G` / `NG` | Goal / non-goal | `G-001`, `NG-001` |
| `C` / `A` | Constraint / assumption | `C-001`, `A-001` |
| `STK` | Stakeholder | `STK-001` |
| `FEAT` | Feature | `FEAT-001` |
| `REQ` | Requirement | `REQ-001` |
| `NFR` | Non-functional requirement | `NFR-001` |
| `UL` | Ubiquitous-language term | `UL-001` |
| `BC` | Bounded context | `BC-001` |
| `CM` | Context-map relationship | `CM-001` |
| `DEC` | Decision | `DEC-001` |
| `OQ` / `RISK` | Open question / risk | `OQ-001`, `RISK-001` |
| `US` | Generated user story | `US-001` |

Rules: zero-padded three digits; immutable; never reused after deletion; unique per file per prefix; natural sort everywhere. Import reports collisions; it never silently renumbers.

## 5. Tables

### 5.1 Goals / non-goals

```markdown
| ID | Goal | Measure | Target | Primary |
|---|---|---|---|---|
| G-001 | Increase repeat bookings | Repeat-booking rate | ≥ 40% within 90 days | yes |

| ID | Non-goal | Rationale |
|---|---|---|
| NG-001 | Provider payroll | Out of scope for MVP |
```

`Primary` is `yes`/`no`. At most one `yes` is recommended (warning).

### 5.2 Constraints & assumptions

```markdown
### Constraints
| ID | Type | Statement | Impact |
|---|---|---|---|
| C-001 | regulatory | Card data must stay with the PSP | Integration via hosted fields only |

### Assumptions
| ID | Statement | Status | Owner |
|---|---|---|---|
| A-001 | Sitters accept within 24h | unvalidated | Operations |
```

`Type`: `technical`, `regulatory`, `budget`, `time`, `organizational`.
`Status`: `unvalidated`, `validated`, `invalidated`.

### 5.3 Stakeholders

```markdown
| ID | Name/Role | Influence | Interest | Needs | Concerns |
|---|---|---|---|---|---|
| STK-001 | Pet owner | high | high | Trusted, fast booking | Sitter reliability |
```

`Influence`/`Interest`: `high`, `medium`, `low`.

### 5.4 Features

```markdown
| ID | Parent | Title | Description |
|---|---|---|---|
| FEAT-001 | — | Booking | Find and book a trusted sitter |
| FEAT-002 | FEAT-001 | Availability search | Search by date and neighborhood |
```

`Parent` is a `FEAT` ID or `—`. Cycles are errors.

### 5.5 Requirements (the on/off core)

```markdown
| ID | Feature | Title | Statement | Type | Scope | Off reason | Priority | MVP | Contexts | Terms | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| REQ-001 | FEAT-002 | Search verified sitters | The system shall show verified sitters available for the requested date and area. | functional | on | — | must | yes | BC-001 | UL-001, UL-002 | agreed |
| REQ-005 | FEAT-001 | Recurring bookings | The system shall support weekly recurring visits. | functional | off | deferred | could | no | BC-001 | UL-001 | draft |
```

`Type`: `functional`, `quality`, `constraint`.
`Scope`: `on` or `off`.
`Off reason`: `—` when on; otherwise `deferred`, `out-of-scope`, `not-now`, `rejected`.
`Priority`: `must`, `should`, `could`, `wont`.
`MVP`: `yes`/`no`; `yes` with scope `off` is a warning.
`Contexts`: comma-separated `BC` IDs, primary first.
`Terms`: comma-separated `UL` IDs.
`Status`: `draft`, `agreed`.

Off items are always exported by default in the same table, with `Scope=off` and an explicit `Off reason` — scope decisions are never lost. The app may offer a filtered "Off / parked" view, but canonical export keeps one deterministic table.

### 5.6 Non-functional requirements

```markdown
| ID | Title | Statement | Quality | Target | Measurement | Verification | Scope | Off reason | Contexts |
|---|---|---|---|---|---|---|---|---|---|
| NFR-001 | Payment security | No card data shall touch our systems. | security | Zero card data stored | PSP audit | Hosted-fields review | on | — | BC-003 |
```

`Quality`: `performance`, `security`, `usability`, `reliability`, `maintainability`, `compliance`, `other`.
A missing `Target` or `Measurement` produces a "not measurable" warning.

### 5.7 Ubiquitous language

```markdown
| ID | Term | Context | Definition | Aliases | Examples | Status |
|---|---|---|---|---|---|---|
| UL-002 | Provider | BC-002 | A verified sitter with a public profile. | Sitter | — | agreed |
| UL-004 | Provider | BC-003 | A payee receiving payouts. | Payee | — | agreed |
```

`Context`: a `BC` ID or `global`. The same term may appear once per context plus once globally.
`Status`: `proposed`, `agreed`, `deprecated`.

### 5.8 Bounded contexts

```markdown
### BC-001 · Booking
- **Purpose:** Own the visit lifecycle from search to completion.
- **Owner:** Booking squad
- **Status:** agreed
- **Responsibilities:** availability search; booking request; confirmation; cancellation
- **Out of scope:** provider vetting; payments; message delivery
- **Key concepts:** Entity: Booking, Visit; Value object: TimeWindow; Aggregate: Booking
- **Domain events:** BookingRequested; BookingConfirmed; VisitCompleted
- **Rules:** A booking is confirmed only after provider acceptance and deposit authorization.
- **Linked requirements:** REQ-001, REQ-002, REQ-003, REQ-004
- **Linked terms:** UL-001, UL-003
```

Labels are fixed (`Purpose`, `Owner`, `Status`, `Responsibilities`, `Out of scope`, `Key concepts`, `Domain events`, `Rules`, `Linked requirements`, `Linked terms`). Values are single-line; separate items with `;`. Missing labels are treated as empty. `Status`: `proposed`, `agreed`, `deprecated`.
Contexts are sorted by `BC` ID; labels are emitted in the order above.

### 5.9 Context map

```markdown
| ID | From | To | Pattern | Direction | Communication | Details |
|---|---|---|---|---|---|---|
| CM-001 | BC-002 | BC-001 | customer-supplier | upstream-to-downstream | events | Availability published on change |
| CM-004 | BC-003 | BC-002 | separate-ways | symmetric | other | No integration planned |
```

`Pattern`: `partnership`, `shared-kernel`, `customer-supplier`, `conformist`, `anticorruption-layer`, `open-host-service`, `published-language`, `separate-ways`, `big-ball-of-mud`.
`Direction`: `upstream-to-downstream`, `downstream-to-upstream`, `symmetric`.
Symmetric patterns require `symmetric`; directed patterns reject it. `Communication`: `rest`, `events`, `shared-data`, `other`. `From`/`To` must differ and reference existing contexts.

### 5.10 Decisions

```markdown
| ID | Decision | Status | Date | Rationale | Alternatives | Links |
|---|---|---|---|---|---|---|
| DEC-001 | Use a hosted PSP | accepted | 2026-12-13 | Avoid card-data scope | Build payments in-house | REQ-004, BC-003, UL-002 |
```

`Status`: `proposed`, `accepted`, `superseded`, `rejected`. `Links` is comma-separated known IDs.

### 5.11 Open questions and risks

```markdown
### Open Questions
| ID | Question | Owner | Status | Links |
|---|---|---|---|---|
| OQ-001 | What is the cancellation policy? | Operations | open | REQ-004 |

### Risks
| ID | Risk | Likelihood | Impact | Mitigation | Links |
|---|---|---|---|---|---|
| RISK-001 | Sitter supply is too thin at launch | medium | high | Seed 20 sitters | G-001 |
```

Question `Status`: `open`, `answered`, `parked`. Likelihood/Impact: `high`, `medium`, `low`.

### 5.12 Generated user stories (optional)

```markdown
### US-001 · Sitter accepts a booking request
- **Context:** BC-001
- **Role:** verified sitter
- **Story:** As a verified sitter, I want to accept or decline a request within 24 hours, so that pet owners get a timely answer.
- **Acceptance criteria:**
  1. Given a pending request, when I accept, then the owner is notified and the deposit is captured.
  2. Given 24 hours without a response, when the window closes, then the request expires and the owner is notified.
- **Provenance:** model=meta-llama/Llama-3.1-8B-Instruct; prompt=stories@1; at=2026-12-13T11:00:00Z
```

Generated stories live only in this section; they are never mixed into `REQ` IDs. They are labeled AI-generated drafts, and export can exclude them.

### 5.13 AI log (optional)

```markdown
| At | Task | Model | Sections | Tokens (est.) | Outcome |
|---|---|---|---|---|---|
| 2026-12-13T10:40:00Z | critique.vision | meta-llama/Llama-3.1-8B-Instruct | Vision, Goals | 1,240 | 3 findings |
```

The log never contains the token or the full prompt. It is excluded by default.

## 6. Canonical serialization rules

1. Fixed front-matter key order; fixed section order; fixed table columns.
2. Rows sorted by ID using natural numeric order; context labels in fixed order.
3. Enums lowercased canonical values; booleans `yes`/`no`; empty cells `—`.
4. Timestamps ISO-8601 UTC with seconds and `Z`.
5. One blank line between sections; no trailing spaces; LF; single trailing newline.
6. Empty sections use `_None._` or a header-only table.
7. Mermaid is generated from the Context Map table and ignored on import.
8. Unknown sections are preserved verbatim in the appendix and re-emitted.
9. Canonical output contains no secrets and no raw HTML.

## 7. Validation

**Errors (block import/export as editable):** missing/invalid front matter or required section; unsupported major version; duplicate IDs; invalid enum; malformed table (column count mismatch); reference to a non-existent required entity in `From`/`To`; feature parent cycle; duplicate context name.

**Warnings (allow with acknowledgement):** broken optional links; MVP off; requirement without context; NFR without target; no primary goal or multiple primaries; context without owner/purpose; duplicate source-target-pattern relationship; cycle in the context map; unknown section preserved; unknown columns (ignored).

**Read-only fallback:** a newer major version opens in preview with an explanation; it cannot be edited or merged, but can be exported as-is.

## 8. Import modes and merge

| Mode | Behavior |
|---|---|
| **New** (default) | Validate, preview, create a new session with a new `ENV` ID unless the file ID is free and the user keeps it |
| **Merge** | Match by stable ID; per-section diff; resolve per item or bulk; default keep local |
| **Replace** | Replace the current session content after a snapshot and explicit confirmation |

Merge is **atomic**: all selected changes apply or none do. A snapshot is taken first. IDs are never duplicated. Deletions are **not inferred** in merge (v1 limitation); use Replace for that. Prompt/version and provenance of accepted items are preserved.

## 9. Round-trip guarantees

For any canonical session `S`: `import(export(S))` equals `S` for all canonical data, and `export(import(export(S)))` is byte-identical, excluding `updated` when no edit occurred.

Tested with: fixture files, generated/property-based sessions, unknown-section round trips, enum and ordering normalization, and malformed-file error reporting. Formatting may normalize (whitespace, column alignment) without changing data.

## 10. Versioning

- `envisioning: 1` is the current major.
- Additive changes (new optional columns/sections) stay within major 1; unknown columns are ignored and reported as warnings.
- Older files are upgraded in memory by migration adapters; the user sees what changed.
- A newer major is preview-only until the app supports it.

## 11. Security and privacy

- No raw HTML or scripts; imported links restricted to `http`, `https`, `mailto`.
- Front matter is parsed with a safe YAML parser (no custom tags, size-limited).
- The Hugging Face token is never written to Markdown, logs, or URLs.
- AI log is opt-in on export; the full prompt is never stored in the file.
- Share/download actions operate on the generated blob only; no upload occurs.
