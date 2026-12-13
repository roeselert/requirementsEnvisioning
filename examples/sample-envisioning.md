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
  - name: "S. Patel"
    role: "Trust & Safety"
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

## Vision

For pet owners who travel or work long days, PawPal is a neighborhood pet-care marketplace that makes it easy to find, book, and trust a verified sitter for a single visit or a short series of visits. Unlike general classifieds, every provider is identity-checked and reviewed after each visit, and payment is protected until the visit is completed.

## Goals & Success Measures

| ID | Goal | Measure | Target | Primary |
|---|---|---|---|---|
| G-001 | Make booking trustworthy and fast | Median time from search to confirmed booking | ≤ 10 minutes | yes |
| G-002 | Build durable local supply | Verified sitters per active neighborhood | ≥ 20 within 90 days | no |

## Non-Goals

| ID | Non-goal | Rationale |
|---|---|---|
| NG-001 | Provider payroll and tax handling | Payments handles payouts; payroll is out of scope |
| NG-002 | Real-time chat | Transactional notifications are enough for MVP |

## Constraints & Assumptions

### Constraints

| ID | Type | Statement | Impact |
|---|---|---|---|
| C-001 | regulatory | Card data must never touch PawPal systems | Hosted fields and PSP tokenization only |
| C-002 | time | MVP must be usable for a two-hour workshop export | Markdown is the only durable artifact |

### Assumptions

| ID | Statement | Status | Owner |
|---|---|---|---|
| A-001 | Sitters respond to requests within 24 hours | unvalidated | Operations |
| A-002 | Owners will pay a deposit at confirmation | validated | Product |

## Stakeholders

| ID | Name/Role | Influence | Interest | Needs | Concerns |
|---|---|---|---|---|---|
| STK-001 | Pet owner | high | high | Fast, trustworthy booking | Sitter reliability, refunds |
| STK-002 | Sitter | high | high | Predictable requests and payouts | No-shows, payment delays |
| STK-003 | Trust & Safety | medium | high | Verified providers, auditable incidents | Fraud, off-platform contact |

## Features

| ID | Parent | Title | Description |
|---|---|---|---|
| FEAT-001 | — | Booking | Find, request, and confirm a visit |
| FEAT-002 | FEAT-001 | Availability search | Search verified sitters by date and neighborhood |
| FEAT-003 | FEAT-001 | Visit lifecycle | Request, accept/decline, complete, review |
| FEAT-004 | — | Payments | Deposit, capture, refund, payout |

## Requirements

| ID | Feature | Title | Statement | Type | Scope | Off reason | Priority | MVP | Contexts | Terms | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| REQ-001 | FEAT-002 | Search verified sitters | The system shall show verified sitters available for the requested date and neighborhood. | functional | on | — | must | yes | BC-002, BC-001 | UL-002 | agreed |
| REQ-002 | FEAT-003 | Request a visit | The system shall let an owner request a visit with date, time window, and care notes. | functional | on | — | must | yes | BC-001 | UL-001, UL-003 | agreed |
| REQ-003 | FEAT-003 | Respond within 24 hours | The system shall let a sitter accept or decline a request within 24 hours. | functional | on | — | must | yes | BC-001 | UL-001 | agreed |
| REQ-004 | FEAT-004 | Protect payment until completion | The system shall authorize a deposit at confirmation and capture it only after visit completion. | functional | on | — | must | yes | BC-003, BC-001 | UL-005 | agreed |
| REQ-005 | FEAT-001 | Recurring weekly visits | The system shall support weekly recurring visits for the same sitter. | functional | off | deferred | could | no | BC-001 | UL-001 | draft |
| REQ-006 | FEAT-001 | In-app video calls | The system shall provide in-app video calls between owner and sitter. | functional | off | out-of-scope | wont | no | — | — | draft |

## Non-Functional Requirements

| ID | Title | Statement | Quality | Target | Measurement | Verification | Scope | Off reason | Contexts |
|---|---|---|---|---|---|---|---|---|---|
| NFR-001 | No card data in scope | PawPal shall not store, process, or transmit raw card data. | security | Zero card data outside the PSP | PSP attestation and code audit | Hosted-fields review | on | — | BC-003 |
| NFR-002 | Timely confirmation notice | The owner shall be notified within one minute of a sitter decision. | performance | p95 ≤ 60 seconds | Event timestamps | Load test and production sampling | on | — | BC-004, BC-001 |

## Ubiquitous Language

| ID | Term | Context | Definition | Aliases | Examples | Status |
|---|---|---|---|---|---|---|
| UL-001 | Booking | global | The agreement to perform one or more visits at an agreed price. | Reservation | — | agreed |
| UL-002 | Provider | BC-002 | A verified sitter with a public profile and availability. | Sitter | — | agreed |
| UL-003 | Visit | BC-001 | A single scheduled care session within a booking. | Appointment | — | agreed |
| UL-004 | Provider | BC-003 | A payee receiving funds for completed visits. | Payee | — | agreed |
| UL-005 | Payout | BC-003 | The transfer of captured funds to a provider after completion. | Settlement | — | agreed |

## Bounded Contexts

### BC-001 · Booking
- **Purpose:** Own the visit lifecycle from search to completion and review.
- **Owner:** Booking squad
- **Status:** agreed
- **Responsibilities:** availability search; booking request; confirmation; cancellation policy; visit completion
- **Out of scope:** provider vetting; payment execution; notification delivery
- **Key concepts:** Entity: Booking, Visit; Value object: TimeWindow, Address; Aggregate: Booking
- **Domain events:** BookingRequested; BookingConfirmed; VisitCompleted; BookingCancelled
- **Rules:** A booking is confirmed only after provider acceptance and deposit authorization.
- **Linked requirements:** REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, NFR-002
- **Linked terms:** UL-001, UL-003

### BC-002 · Provider Directory
- **Purpose:** Own verified provider profiles, services, service areas, and availability.
- **Owner:** Supply squad
- **Status:** agreed
- **Responsibilities:** onboarding and vetting status; service catalog; availability windows; service areas
- **Out of scope:** booking lifecycle; payments; messaging
- **Key concepts:** Entity: Provider, AvailabilityWindow; Value object: ServiceArea, Verification; Event: ProviderVerified, AvailabilityPublished
- **Domain events:** ProviderVerified; AvailabilityPublished; ProviderSuspended
- **Rules:** Only verified providers with an active service area are searchable.
- **Linked requirements:** REQ-001
- **Linked terms:** UL-002

### BC-003 · Payments
- **Purpose:** Collect deposits, capture on completion, refund, and pay out without storing card data.
- **Owner:** Money squad
- **Status:** agreed
- **Responsibilities:** payment intents; deposit authorization; capture; refunds; payouts; PSP integration
- **Out of scope:** pricing rules; booking state; provider vetting
- **Key concepts:** Entity: Payment, Payout; Value object: Money, PaymentIntent; Event: DepositAuthorized, PaymentCaptured, PayoutSettled
- **Domain events:** DepositAuthorized; PaymentCaptured; RefundIssued; PayoutSettled
- **Rules:** Capture only after VisitCompleted; no raw card data outside the PSP.
- **Linked requirements:** REQ-004, NFR-001
- **Linked terms:** UL-004, UL-005

### BC-004 · Notifications
- **Purpose:** Deliver transactional notifications across email and push.
- **Owner:** Platform squad
- **Status:** agreed
- **Responsibilities:** templates; delivery; retries; opt-outs; delivery status
- **Out of scope:** business decisions about what to notify; booking state
- **Key concepts:** Entity: Notification; Value object: Channel, Template; Event: NotificationQueued, NotificationDelivered
- **Domain events:** NotificationQueued; NotificationDelivered; NotificationFailed
- **Rules:** Notifications are idempotent per event ID; opt-outs are honored per channel.
- **Linked requirements:** NFR-002
- **Linked terms:** —

## Context Map

| ID | From | To | Pattern | Direction | Communication | Details |
|---|---|---|---|---|---|---|
| CM-001 | BC-002 | BC-001 | customer-supplier | upstream-to-downstream | events | Availability and verification status published on change; Booking keeps a read model. |
| CM-002 | BC-003 | BC-001 | open-host-service | upstream-to-downstream | rest | Payments exposes a versioned payment-intent API; Booking never sees PSP types. |
| CM-003 | BC-001 | BC-004 | published-language | upstream-to-downstream | events | Booking publishes `BookingConfirmed` and `VisitCompleted` schemas consumed by Notifications. |
| CM-004 | BC-003 | BC-002 | separate-ways | symmetric | other | No direct integration; provider identity is referenced by ID only. |

## Context Map Diagram

```mermaid
%% generated by Envision from the Context Map table — do not edit by hand
flowchart LR
  BC002["BC-002 Provider Directory"] -->|"customer-supplier"| BC001["BC-001 Booking"]
  BC003["BC-003 Payments"] -->|"open-host-service"| BC001
  BC001 -->|"published-language"| BC004["BC-004 Notifications"]
  BC003 -.->|"separate-ways"| BC002
```

## Decisions

| ID | Decision | Status | Date | Rationale | Alternatives | Links |
|---|---|---|---|---|---|---|
| DEC-001 | Use a hosted PSP with hosted fields | accepted | 2026-12-13 | Removes card-data scope and accelerates launch | Build payments in-house | REQ-004, NFR-001, BC-003 |
| DEC-002 | No real-time chat in MVP | accepted | 2026-12-13 | Transactional notifications cover the coordination need | In-app messaging | NG-002, BC-004 |

## Open Questions & Risks

### Open Questions

| ID | Question | Owner | Status | Links |
|---|---|---|---|---|
| OQ-001 | What is the cancellation and refund policy? | Operations | open | REQ-004, UL-005 |
| OQ-002 | Are recurring visits worth the scheduling complexity now? | Product | parked | REQ-005 |

### Risks

| ID | Risk | Likelihood | Impact | Mitigation | Links |
|---|---|---|---|---|---|
| RISK-001 | Sitter supply is too thin at launch | medium | high | Seed 20 verified sitters per launch neighborhood | G-002 |
| RISK-002 | Sitters contact owners off-platform | medium | medium | Mask contact details until confirmation; monitor incidents | STK-003 |

## Generated User Stories

### US-001 · Sitter accepts a booking request
- **Context:** BC-001
- **Role:** verified sitter
- **Story:** As a verified sitter, I want to accept or decline a booking request within 24 hours, so that pet owners get a timely answer and I can manage my schedule.
- **Acceptance criteria:**
  1. Given a pending request, when I accept, then the owner is notified and the deposit is authorized.
  2. Given a pending request, when I decline, then the owner is notified with a reason and the request closes.
  3. Given 24 hours without a response, when the window closes, then the request expires and the owner is prompted to search again.
- **Provenance:** model=meta-llama/Llama-3.1-8B-Instruct; prompt=stories@1; at=2026-12-13T11:00:00Z

## AI Log

| At | Task | Model | Sections | Tokens (est.) | Outcome |
|---|---|---|---|---|---|
| 2026-12-13T10:15:00Z | critique.vision | meta-llama/Llama-3.1-8B-Instruct | Vision, Goals & Success Measures | 980 | 2 findings |
| 2026-12-13T10:40:00Z | extract.terms | sentence-transformers/all-MiniLM-L6-v2 | Requirements | 1,420 | 5 candidates |
| 2026-12-13T11:00:00Z | stories.draft | meta-llama/Llama-3.1-8B-Instruct | Requirements, BC-001 | 2,310 | 1 story |
