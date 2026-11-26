<p align="center">
  <img src="./assets/banner.svg" alt="Scholara Admissions Platform" width="100%" />
</p>

<p align="center">
  <strong>Multi-role university admissions ops — dossiers, private docs, Groq scheduling, and realtime calls.</strong>
</p>

<p align="center">
  <a href="https://scholara-jade-delta.vercel.app/">
    <img src="https://img.shields.io/badge/Live_Demo-0D1117?style=for-the-badge&logo=vercel&logoColor=E4E4E7" alt="Live Demo" />
  </a>
  &nbsp;
  <a href="https://github.com/smibrahimali">
    <img src="https://img.shields.io/badge/Back_to_Profile-161B22?style=for-the-badge&logo=github&logoColor=E4E4E7" alt="Back to Profile" />
  </a>
</p>

> **Confidentiality.** The Scholara source repository is private. This case study publishes architecture notes, engineering trade-offs, and screenshots from **seeded fictional demo data** only — no application source, secrets, or production schemas.

---

## The Problem & Workflow Shift

| Workflow | Fragmented Admissions Ops | Scholara Platform |
|---|---|---|
| **Role Coordination** | Email threads across four actors | JWT RBAC: Student, Guardian, Consultant, CEO |
| **AI-Assisted Booking** | Manual calendar ping-pong | Groq directives + 10-day bounded wizard |
| **Realtime Comms** | Separate chat/call apps | Socket.IO private chat + consultant-started WebRTC |
| **Docs & Applications** | Shared drives, opaque status | Private signed URLs + 12-step timelines |

---

## System Architecture

```mermaid
flowchart LR
  SPA["React 19 SPA<br/>4 Roles"]
  API["NestJS 11 API<br/>JWT + AccessService RBAC"]
  AI["Groq LLM + Whisper<br/>Role-scoped prompts · UI directives · transcripts"]
  RT["Socket.IO Gateways<br/>/messaging-realtime · /calls-realtime"]
  DATA["TypeORM → Supabase Postgres<br/>Private Storage · 10m Signed URLs"]

  SPA --> API
  API --> AI
  API --> RT
  API --> DATA
```

---

## 4 Architecture Pillars

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>JWT &amp; AccessService RBAC</h3>
      <p>Server resolves student scope from JWT — never client IDs.<br/>Read-only Guardian rules plus account-switch session resets.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Groq Assistant &amp; Bounded Booking</h3>
      <p>Role-scoped prompts emit <code>[[SCHEDULE_SESSION]]</code> into a 10-day wizard.<br/>Fail-before-persist keeps chat history clean under Groq errors.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Transactional Handover &amp; WebRTC</h3>
      <p>Pessimistic-write locks close live sessions and reassign caseloads.<br/>Consultant-only start guards block unapproved / double-started calls.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Private Storage &amp; 12-Step Dossier</h3>
      <p>Server-only Supabase Storage uploads; ~10-minute signed downloads.<br/>Audited consultant reviews on a twelve-step application timeline.</p>
    </td>
  </tr>
</table>

---

## Interface Walkthrough *(Mobile app · Seeded Demo Data)*

<p align="center"><em>Scholara is designed as a mobile admissions experience. Screens below are fixed-width phone frames (not stretched).</em></p>

<table width="100%">
  <tr>
    <td width="50%" valign="top" align="center">
      <img src="./screenshots/01-login-roles.png" alt="Demo login with role accounts" width="280" />
      <p><em>Demo JWT login picker across four seeded roles.</em></p>
    </td>
    <td width="50%" valign="top" align="center">
      <img src="./screenshots/02-student-dossier.png" alt="Student dossier dashboard" width="280" />
      <p><em>Student dossier: attention items, deadlines, multi-uni progress.</em></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <img src="./screenshots/03-consultant-desk.png" alt="Consultant work queue" width="280" />
      <p><em>Consultant desk queue with peeks and AI escalations.</em></p>
    </td>
    <td width="50%" valign="top" align="center">
      <img src="./screenshots/04-documents-review.png" alt="Document review workflow" width="280" />
      <p><em>Private docs with consultant approve or reject decisions.</em></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top" align="center">
      <img src="./screenshots/05-realtime-collaboration.png" alt="Realtime messaging or live call" width="280" />
      <p><em>Authenticated private chat or STUN-backed live WebRTC call.</em></p>
    </td>
  </tr>
</table>

---

## Stack & Engineering Rigor

<p align="center">
  <img src="https://img.shields.io/badge/React_19-0D1117?style=flat-square&logo=react&logoColor=E4E4E7" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite_6-161B22?style=flat-square&logo=vite&logoColor=E4E4E7" alt="Vite 6" />
  <img src="https://img.shields.io/badge/TypeScript-0D1117?style=flat-square&logo=typescript&logoColor=E4E4E7" alt="TypeScript" />
  <img src="https://img.shields.io/badge/TanStack_Query-161B22?style=flat-square&logo=reactquery&logoColor=E4E4E7" alt="TanStack Query" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-0D1117?style=flat-square&logo=tailwindcss&logoColor=E4E4E7" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/NestJS_11-161B22?style=flat-square&logo=nestjs&logoColor=E4E4E7" alt="NestJS 11" />
  <img src="https://img.shields.io/badge/TypeORM-0D1117?style=flat-square&logoColor=E4E4E7" alt="TypeORM" />
  <img src="https://img.shields.io/badge/PostgreSQL-161B22?style=flat-square&logo=postgresql&logoColor=E4E4E7" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Socket.IO-0D1117?style=flat-square&logo=socketdotio&logoColor=E4E4E7" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/WebRTC-161B22?style=flat-square&logoColor=E4E4E7" alt="WebRTC" />
  <img src="https://img.shields.io/badge/Supabase_Storage-0D1117?style=flat-square&logo=supabase&logoColor=E4E4E7" alt="Supabase Storage" />
  <img src="https://img.shields.io/badge/Groq_LLM-161B22?style=flat-square&logoColor=E4E4E7" alt="Groq LLM" />
  <img src="https://img.shields.io/badge/Vercel-0D1117?style=flat-square&logo=vercel&logoColor=E4E4E7" alt="Vercel" />
</p>

**Technical notes (honest):** Auth is NestJS Passport JWT — not Supabase Auth. Supabase provides PostgreSQL (TypeORM) and the private `student-documents` bucket. Messaging is authenticated private 1:1 chat with scheduled session controls (TLS + JWT + RBAC), not client-side E2E crypto. WebRTC signaling uses Socket.IO `/calls-realtime` with public STUN only.

---

## Deep Dive

- [Architecture Decisions](./docs/architecture-decisions.md)
- [Edge Cases & QA](./docs/edge-cases-and-qa.md)
