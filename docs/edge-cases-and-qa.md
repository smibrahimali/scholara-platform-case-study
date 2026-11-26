# Edge Cases & QA

Hardened behaviors verified in the Scholara demo platform. Synthetic data only.

| # | Edge case | Hardening |
|---|---|---|
| 1 | Auth 401 & account-switch residue | `clearClientSession` drops token, React Query cache, and tracked sockets on logout, 401, and successful login. |
| 2 | Role-home navigation safety | Consultants never mount student dashboard without `studentId`; CEO redirects to executive board; role mismatches bounce to role home. |
| 3 | WebRTC call-start races | Only consultants start from an **approved** request; rejects unapproved, already-started, or existing open calls; join required before signaling. |
| 4 | Chat/call schedule conflicts | Blocks duplicate pending/approved call requests and overlapping chat slots; shared **10-day** booking window on wizard and API. |
| 5 | Handover under load | Pessimistic-write transaction ends live sessions, reassigns pending schedules, and moves conversation ownership atomically. |
| 6 | Groq TPM / daily quota | Fail-before-persist; TPM backoff retries; non-retryable daily quota returns a clear service-unavailable path. |
| 7 | AI scheduling UX races | Wizard leave/replace confirms; dossier student switches reset local schedule UI without corrupting server threads. |
| 8 | Demo reset hygiene | Reseed rotates IDs — users must sign out/in; prospect FE/BE skins must match; login picker exposes core demo locals only. |
