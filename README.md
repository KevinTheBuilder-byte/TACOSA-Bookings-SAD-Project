# TACOSA Bookings — Systems Analysis & Design Documentation

Documentation repository for **TACOSA Bookings**, a South African travel and tourism booking platform designed to unify **accommodation reservations**, **attraction bookings**, **payments and commission tracking**, **reviews**, and **reporting**, paired with an **AI assistant** integrated via the **Groq API**[cite: 1, 2, 3].

> **Repository Scope:** This repository documents the **Systems Analysis & Design (SAD)** lifecycle, requirements, feasibility evaluation, process/use-case models, database schema evolution, and latest technical direction across project phases[cite: 1, 2, 3, 4]. Application source code is not included in this repository.

---

## Project Overview

TACOSA Bookings is scoped to streamline reservations for tourists in South Africa while supporting local hospitality and tourism businesses—including smaller accommodations, attractions, and cultural experiences—within a single platform[cite: 1, 2].

### Core System Capabilities
* **Tourist & Role Management:** Maintain tourist profiles, origin lookup data (`CountryOfOrigin`), and role responsibilities across tourists, system administrators, and accommodation/attraction management[cite: 2, 3, 4]
* **Accommodation & Attraction Bookings:** Manage availability/capacity, booking records (`Bookings`, `AccBookings`, `AttractionBookings`), and booking statuses[cite: 3, 4]
* **Transactions & Commission:** Record payments, payment methods/statuses, and platform commission (`10%–15%` noted in scope/analysis, modeled on `Transactions`)[cite: 2, 3, 4]
* **Reviews & Reporting:** Collect tourist reviews and generate period-based reporting insights (such as ratings over time and top-performing accommodations by time period)[cite: 2, 3]
* **AI Assistant (Groq API):** Supports user queries, trip planning, and booking assistance

---

## Latest Technical Direction

As the project progressed through analysis and design, the technical direction aligned around:
* **Application Layer:** C#, .NET Framework (Visual Studio)
* **Database:** Microsoft SQL Server[cite: 4, 5]
* **AI Integration:** Groq AI API
* **Version Control & Docs:** Git & GitHub

---

## Evolution Across Phases (What Changed)

Because requirements and design decisions evolved during the project, each stage is documented separately alongside a dedicated evolution log[cite: 1, 2, 3, 4]:

* **Phase 1 — Scope & Initial Proposal:** Defined background, problem statement, constraints, scope, goals, improvement opportunities, proposed schedule, initial resource/budget estimates, and internal roles[cite: 1].
* **Phase 2 — Requirements, Feasibility & Fact-Finding:** Expanded functional requirements (inputs, processing, outputs) and PIECES non-functional requirements, evaluated *As-Is*, *COTS (Booking.com-style)*, and *Custom TACOSA* candidates, documented use cases and process models, and summarized an early questionnaire (6 responses)[cite: 2].
* **Phase 3 & Latest Data Design — Process & Schema Refinement:** Refined scope, use cases, and process models, and evolved the physical SQL Server data model with a central `Bookings` entity (`BookingType`, `BookingStatus`), `AccBookings`, `AttractionBookings`, `Transactions` (including `Commission`), and `CountryOfOrigin`[cite: 3, 4].

---

## Documentation Index

* [`docs/01-phase1-scope-and-proposal.md`](docs/01-phase1-scope-and-proposal.md) — Phase 1 scope, constraints, goals, schedule & budget[cite: 1]
* [`docs/02-phase2-requirements-and-feasibility.md`](docs/02-phase2-requirements-and-feasibility.md) — Phase 2 functional/PIECES requirements, feasibility matrix & survey summary[cite: 2]
* [`docs/03-phase3-models-and-design.md`](docs/03-phase3-models-and-design.md) — Phase 3 use cases, process models & SQL Server ER model evolution[cite: 3, 4, 5]
* [`docs/04-system-evolution-log.md`](docs/04-system-evolution-log.md) — Summary of pivots, refinements & current assumptions[cite: 1, 2, 3, 4]
* `docs/assets/` — Exported diagrams, charts, and visuals

---

## Known Limitations & Future Improvements

* **No Source Code Included:** Code implementation is outside this documentation-only repository.
* **Simulated External Integrations:** Payment processing, external property/attraction management systems (PMS/channel managers), and production scale are modeled at the analysis/design level rather than backed by live production gateways[cite: 1, 2, 3].
* **Planned Enhancements:** Multi-language support (such as **isiZulu**, **Afrikaans**, and **Sotho**), mobile-friendly UI refinements, and bundled itinerary/package recommendations[cite: 1].
