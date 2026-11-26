# Architecture Decisions

High-level ADRs from the Scholara admissions platform. No source, secrets, or schemas.

## 1. NestJS JWT + AccessService over Client-Supplied IDs

**Decision.** Demo auth issues a Passport JWT carrying role and profile claims. Every student-scoped read/write resolves identity through a server-side `AccessService` — never by trusting a client-supplied student ID alone.

**Why.** Student, Guardian, Consultant, and CEO share APIs but different scopes. Guardians are linked and read-oriented; consultants must be assigned; students cannot pivot to another dossier.

**Consequence.** Frontend route guards improve UX only. Authorization lives in Nest guards + AccessService. Account switches clear token, query cache, and sockets so leftover caseload data cannot leak across roles.

## 2. Transactional Consultant Handover with Pessimistic-Write Locks

**Decision.** Caseload handover runs in a database transaction with a pessimistic-write lock on the student profile. Open calls and scheduled chat sessions are closed; pending requests are reassigned; conversation ownership moves with the assignment.

**Why.** Mid-handover races (live call still open, two consultants approving the same request) corrupt the demo and would corrupt production caseloads.

**Consequence.** Receiving consultants inherit applications, documents, and prior call history. Live collaboration channels for the previous assignee are terminated before ownership flips.

## 3. Groq UI Directives + Fail-Before-Persist Reliability

**Decision.** The assistant runs only through Nest → Groq. Role-scoped system prompts may emit UI directives such as `[[SCHEDULE_SESSION:CALL|CHAT|ANY]]`, which the SPA turns into a bounded booking wizard. Completions are requested before chat turns are written.

**Why.** Guardians must not book; consultants must not fake student bookings; the model must not claim “booked” before the wizard finishes. Groq latency, TPM spikes, and daily quotas are expected failure modes.

**Consequence.** Failed AI calls leave no orphan user messages. Deterministic short-circuits handle greetings and some case facts without burning quota. Booking is capped to a 10-day window on both client and API.

## 4. Private Supabase Storage with Short-Lived Signed URLs

**Decision.** Document bytes never go browser → Supabase directly. Nest uploads with the service role into a private `student-documents` bucket and issues ~10-minute signed download URLs after AccessService checks.

**Why.** Student documents are sensitive even in a synthetic demo. Long-lived or public object URLs defeat the RBAC model.

**Consequence.** Only students upload (missing/rejected slots). Consultants review with an audited decision trail. Service-role keys stay server-side; Vite never receives storage secrets.
